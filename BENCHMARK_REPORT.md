# Benchmark & Observability Report — Day 14

> Mọi con số lấy từ report JSON trong `reports/` (copy từ `06-lab-complete/benchmark-observability/develop/reports/`) và CSV / screenshot thật, không ước lượng.

**Họ tên:** Nguyen Trong Nghia (2A202603835)
**Ngày chạy:** 2026-11-26
**Môi trường:** Laptop Intel Core i7-1185G7 (4 nhân / 8 luồng), 16 GB RAM, Windows 11 + WSL2 Ubuntu 26.04 (8 vCPU, ~7.6 GB RAM cho WSL), Python 3.11.18. Agent và `load_test.py` chạy cùng một máy, agent là **1 process uvicorn** (`python app.py`).

---

## 1. SLO của agent

| SLI | SLO | Lý do chọn ngưỡng này |
|---|---|---|
| p95 latency `/ask` | < 500 ms | LLM mock mất ~120–180 ms + retrieval ~20 ms, nên p95 bình thường ~220 ms (bảng 2.1, concurrency 1–10). 500 ms chừa hơn 2 lần khoảng trống cho jitter mà vẫn đủ nhanh cho chat; dùng p95 để 95% người dùng được đảm bảo, không bị average che mất request chậm. Trùng ngưỡng mặc định của `load_test.py`. |
| Error rate `/ask` | < 2 % | Upstream LLM tự lỗi ~1% (`MOCK_ERROR_RATE=0.01`, đo được 0.33–1.33%). Đặt 2% để lỗi upstream bình thường không vi phạm SLO, nhưng lỗi tăng gấp đôi trở lên (sự cố thật) thì vi phạm. |
| Accuracy trên golden dataset | ≥ 85 % | v2 ban đầu đạt 91.3%; 85% cho phép sai tối đa 3/23 câu. Đây cũng là ngưỡng của job CI `.github/workflows/eval.yml`, kèm điều kiện không có câu nào regression so với baseline. |

---

## 2. Benchmark hiệu năng (develop, `load_test.py`)

### 2.1 Concurrency vs latency (agent v2)

`python load_test.py --url http://localhost:8002 --requests 300 --concurrency <c> --out reports/load_v2_c<c>.json`

| Concurrency | RPS | p50 (ms) | p95 (ms) | p99 (ms) | Error rate | SLO |
|---|---|---|---|---|---|---|
| 1 | 4.48 | 188.5 | 221.2 | 1685.4 | 0.33% (1× 503) | ✅ PASS |
| 10 | 38.96 | 192.0 | 219.5 | 1670.5 | 0.67% (2× 503) | ✅ PASS |
| 50 | 87.58 | 278.9 | 1426.9 | 2261.1 | 0.33% (1× 503) | ❌ FAIL (p95) |
| 100 | 40.64 | 1383.6 | 5444.5 | 5833.9 | 1.33% (4× 503) | ❌ FAIL (p95) |

**Nhận xét:** RPS chỉ tăng gần tuyến tính ở mức thấp, sau đó bão hoà rồi giảm:

- **1 → 10:** RPS tăng 8.7 lần (4.48 → 38.96), p50 gần như không đổi (188.5 → 192.0 ms). Theo Little's Law, RPS ≈ concurrency / latency: 10 / ~0.225 s ≈ 44 req/s, khớp với số đo. Agent còn dư sức, mỗi request chỉ chờ LLM (`asyncio.sleep`), không chờ nhau.
- **10 → 50:** RPS chỉ tăng 2.25 lần (lẽ ra ~5 lần nếu tuyến tính, tức ~220 req/s), còn p50 tăng 188 → 279 ms và p95 vọt lên 1426.9 ms. Request bắt đầu **xếp hàng**: thời gian tăng thêm là thời gian chờ, không phải thời gian LLM.
- **50 → 100:** RPS **giảm** còn 40.64 và p50 lên 1.38 s. Mình chạy lại mức 100 một lần (không lưu file) để kiểm tra và được 49.35 req/s, p95 3898.8 ms, nên đây không phải đo nhầm.

Nguyên nhân nhiều khả năng: agent chỉ có **1 process uvicorn = 1 event loop chạy trên 1 nhân CPU**. Phần chờ LLM là async nên không tốn CPU, nhưng mỗi request vẫn tốn CPU cho parse JSON, validate pydantic, ghi metrics và log JSON; `load_test.py` cũng chạy trên cùng máy và tranh CPU. Khi event loop bị bận, thêm concurrency chỉ làm hàng đợi dài ra (latency tăng) và còn tốn thêm chi phí quản lý 100 kết nối, nên throughput đi xuống. Error rate không đổi theo tải (0.33–1.33%) vì lỗi do mock LLM bơm ngẫu nhiên (~1%), không phải do quá tải. Muốn tăng RPS phải scale ngang (nhiều worker / instance sau load balancer), không phải tăng concurrency của một instance.

### 2.2 Tail latency

Agent v2 khởi động lại với từng giá trị `MOCK_SLOW_RATE` (request "slow" bị cộng thêm 1500 ms), mỗi lần chạy `--requests 300 --concurrency 20`.

| `MOCK_SLOW_RATE` | avg (ms) | p95 (ms) | p99 (ms) |
|---|---|---|---|
| 0 | 193.4 | 227.6 | 247.0 |
| 0.03 (mặc định) | 237.9 | 230.1 | 1686.8 |
| 0.1 | 352.0 | 1693.7 | 1722.2 |

File: `reports/load_v2_slow_0.json`, `reports/load_v2_slow_0.03.json`, `reports/load_v2_slow_0.1.json`.

**Nhận xét:** **p99 nhạy nhất.**

- Từ 0 lên 3% request chậm: p99 tăng gần 7 lần (247.0 → 1686.8 ms), trong khi avg chỉ tăng 23% (193.4 → 237.9 ms), còn p95 gần như không đổi (227.6 → 230.1 ms), vì 3% request chậm nằm hoàn toàn trong 5% đuôi mà p95 bỏ qua.
- Lên 10%: số request chậm vượt quá 5%, nên p95 cũng nhảy lên 1693.7 ms (vi phạm SLO 500 ms), trong khi avg mới 352 ms. Nếu nhìn avg thì vẫn thấy "dưới 500 ms, ổn".

Vì sao SLO không nên đặt theo average:

- Average trộn ít request rất chậm với rất nhiều request nhanh, nên số trung bình trông vẫn ổn trong khi 3–10% người dùng phải chờ gần 1.7 giây.
- Avg còn có thể **giảm** khi có lỗi: request lỗi trả về sớm hơn và không được tính vào latency.
- Percentile trả lời đúng câu hỏi "bao nhiêu % người dùng được phục vụ nhanh hơn X ms". p95 / p99 phản ánh trải nghiệm của phần đuôi, cũng là nhóm người dùng hay phàn nàn nhất. Hệ thống có fan-out nhiều call thì gần như mọi request đều chạm phải đuôi, nên đuôi càng quan trọng.

---

## 3. Benchmark chất lượng (develop, `eval/run_eval.py`)

| Chỉ số | Agent v1 | Agent v2 | Agent v2 (sau khi sửa KB) |
|---|---|---|---|
| Accuracy | 4.3% (1/23) | 91.3% (21/23) | 100.0% (23/23) |
| Avg tokens / câu | 57.5 | 109.1 | 115.9 |
| Tổng cost (USD) | 0.000410 | 0.000762 | 0.000810 |
| Cost / câu đúng (USD) | 0.00040995 | 0.00003627 | 0.00003521 |
| Latency p50 / p95 (ms) | 164.2 / 191.5 | 192.7 / 214.3 | 195.8 / 210.4 |
| Quality gate | FAIL (accuracy < 80%) | PASS (≥ 80%, 0 regression so với v1) | PASS (`--min-accuracy 1.0`, 0 regression so với v2) |

File: `reports/eval_v1.json`, `reports/eval_v2.json` (`--baseline reports/eval_v1.json`), `reports/eval_v2_fixed.json` (`--baseline reports/eval_v2.json --min-accuracy 1.0`).

**Những câu v2 trả lời sai ban đầu và cách bạn sửa:**

| ID | Keyword bị thiếu | Bạn đã sửa gì |
|---|---|---|
| security-02 ("JWT khác gì API key trong xác thực?") | `token`, `hết hạn`, `chữ ký` | Retrieval không tìm được tài liệu nào nên agent trả câu generic. Thêm vào `KNOWLEDGE_BASE` một tài liệu với từ khoá kích hoạt `["jwt", "api key"]`, nội dung so sánh API key (chuỗi cố định, không tự hết hạn) với JWT (token có chữ ký số, chứa user và thời điểm hết hạn, server chỉ cần xác minh chữ ký). |
| scaling-03 ("Kubernetes HPA scale dựa trên những chỉ số nào?") | `cpu`, `memory`, `custom metrics` | Thêm tài liệu với từ khoá `["hpa", "kubernetes", "autoscal"]`: HPA tăng giảm số pod theo CPU, memory hoặc custom metrics (RPS, độ dài hàng đợi, latency). |

Không sửa `golden_dataset.jsonl`. Từ khoá kích hoạt chỉ dùng những từ riêng của hai câu hỏi này: retrieval lấy tài liệu có nhiều từ khoá khớp nhất (top-1), nên nếu thêm từ chung như `token` (đã có ở tài liệu cost) thì có thể "cướp" câu `cost-01` và gây regression. Eval cuối báo **2 câu cải thiện, 0 regression**. Phần sửa được chép sang `production/utils/mock_llm.py` để stack Docker cũng dùng KB mới.

**Nhận xét về trade-off chất lượng / chi phí / latency giữa v1 và v2:**

- **Chất lượng:** v2 thêm bước retrieval (RAG) nên accuracy tăng từ 4.3% lên 91.3% (+87 điểm %, 20 câu cải thiện, 0 regression). v1 chỉ trả lời đúng câu "Deploy nghĩa là gì?" nhờ câu trả lời cứng.
- **Chi phí:** v2 đưa tài liệu vào prompt nên tốn gần gấp đôi token (57.5 → 109.1 / câu) và tổng cost tăng 86% (0.000410 → 0.000762 USD). Nhưng **cost / câu đúng giảm ~11 lần** (0.00040995 → 0.00003627 USD), vì v1 tốn tiền cho 22 câu trả lời sai vô dụng. Đây là lý do so sánh hai phiên bản theo "cost / câu đúng" chứ không theo "cost / câu".
- **Latency:** p95 tăng 22.8 ms (191.5 → 214.3 ms), do bước retrieval (~20 ms) và prompt dài hơn (mock cộng 0.2 ms / token input). Vẫn nằm xa dưới SLO 500 ms.
- **Sau khi sửa KB:** thêm 6.8 token / câu và 0.000048 USD tổng, đổi lại accuracy 100%. Kết luận: v2 đáng tiền hơn hẳn; chi phí tăng tuyệt đối nhỏ so với giá trị của câu trả lời đúng.

---

## 4. Observability stack (production)

Stack chạy bằng `docker compose -p k5-day14-observability up -d --build` trong `06-lab-complete/benchmark-observability/production/` (Docker Desktop 29.9.3, 8 CPU / 7.6 GB). `promtool test rules /p/alert_rules_test.yml` → `SUCCESS`.

**Sửa lỗi trước khi chạy được:** container agent restart liên tục với `ModuleNotFoundError: No module named 'uvicorn'`. Dockerfile tạo user `agent` với `HOME=/app` (`useradd -d /app`) nhưng copy package vào `/home/agent/.local`, nên Python tìm user site-packages ở `/app/.local` và không thấy. Đã thêm `ENV PYTHONUSERBASE=/home/agent/.local` vào `production/Dockerfile`.

### 4.0 Exercise 7.4 — đọc dashboard khi có tải

Locust 30 users, 2 instance agent, số đọc từ Prometheus (cùng câu PromQL với panel Grafana):

| Chỉ số | Giá trị |
|---|---|
| Traffic `/ask` | 18.38 req/s (instance `.7`: 9.255, instance `.8`: 9.127) |
| Error rate `/ask` | 1.68% |
| p50 / avg / p95 / p99 `/ask` | 175 ms / 239 ms / 295 ms / 1851 ms |
| Tokens/s | input 1401, output 734 |

1. **p95 và avg:** p95 = 295 ms, avg = 239 ms, chỉ cách nhau ~56 ms, nghĩa là 95% request khá đồng đều quanh ~200 ms. Nhưng p99 = 1851 ms: khoảng 3% request bị chậm thêm ~1.5 s (`MOCK_SLOW_RATE=0.03`) nằm ngoài p95. Khoảng cách avg ↔ p99 lớn mới là dấu hiệu tail latency; avg gần p95 không có nghĩa là hệ thống không có request chậm.
2. **Requests/s theo instance:** 9.255 vs 9.127 req/s, chênh nhau ~1.4%, nên Nginx chia gần như đều (round-robin). Lúc pause 1 instance (thí nghiệm D) thì instance còn lại gánh 3.57 req/s, instance bị pause tụt về 0.89 (rồi mất khỏi scrape).
3. **Input tokens/s > output tokens/s** (1401 vs 734): prompt gửi cho LLM gồm system prompt + tài liệu retrieve được (v2) + câu hỏi, còn output chỉ là câu trả lời ngắn. Thí nghiệm E (v1, không retrieval) làm input tokens/s giảm còn 233 → phần lớn input token đến từ context RAG.
4. **`curl http://localhost:8080/metrics`** → `HTTP/1.1 404 Not Found`. Nginx chặn `location = /metrics { return 404; }`: metrics lộ thông tin nội bộ (route, lưu lượng, version, model) nên không public. Prometheus vẫn scrape được vì gọi thẳng `agent:8000/metrics` trong mạng Docker nội bộ, không đi qua Nginx.

### 4.1 Screenshot

- [x] Dashboard Grafana khi đang có tải: [`screenshots/grafana-dashboard.png`](screenshots/grafana-dashboard.png)
- [x] Một trace chậm trong Jaeger: [`screenshots/jaeger-slow-trace.png`](screenshots/jaeger-slow-trace.png)
- [x] Một trace lỗi trong Jaeger (có event `exception`): [`screenshots/jaeger-error-trace.png`](screenshots/jaeger-error-trace.png)
- [x] Trang Alerts của Prometheus với ≥ 2 alert đang **firing**: [`screenshots/prometheus-alert-firing.png`](screenshots/prometheus-alert-firing.png)

### 4.2 Thí nghiệm "phá hệ thống"

**Điều kiện:** tải nền Locust **10 users** (không phải 30). Lý do: đo với 30 users thì `sum(rate(llm_cost_usd_total[5m])) * 3600` = 4.20 USD/giờ, đã vượt ngưỡng 2 USD/giờ của `LLMCostBurnRateHigh` nên alert này firing sẵn khi chưa đổi gì, không đo được thí nghiệm C. Với 10 users, baseline đo được: 6.04 req/s, error rate 0.90%, p95 293 ms, p99 1762 ms, cost 0.17 USD/giờ, cả 4 alert `inactive`.

Mỗi thí nghiệm đổi biến môi trường rồi `docker compose up -d` để tạo lại agent (T0 = lúc agent đã tạo lại / lúc `docker pause`); xong thì trả cấu hình về mặc định và chờ alert về `inactive` trước thí nghiệm sau. Thời điểm **pending** lấy từ `activeAt` mà Prometheus ghi cho alert (`/api/v1/rules`), thời điểm **firing** = `activeAt` + `for`. Script cũng hỏi trạng thái mỗi ~5 s; thời điểm script *thấy* firing trễ hơn vài giây và được ghi trong ngoặc.

| # | Thay đổi | Alert nào firing | Thời gian từ lúc đổi → firing | Panel nào phản ánh rõ nhất |
|---|---|---|---|---|
| A | `MOCK_ERROR_RATE=0.2` (T0 18:22:53) | `AgentHighErrorRate` | pending sau 19 s (18:23:12) → **firing sau 79 s** (`for: 1m`; script thấy lúc 85 s) | Error rate: 0.90% → **18.8%**; latency không đổi (p95 288 ms) |
| B | `MOCK_SLOW_RATE=0.3` (T0 18:25:16) | `AgentHighLatencyP95` | pending sau 21 s (18:25:37) → **firing sau 141 s** (`for: 2m`; script thấy lúc 147 s) | p95 293 → **1906 ms**, p99 1981 ms, nhưng avg chỉ 593 ms; RPS giảm 6.04 → 4.93 vì user chờ lâu hơn |
| C | `LLM_MODEL=mock-llm-large` (T0 18:33:02) | `LLMCostBurnRateHigh` | pending sau 55 s (18:33:57) → **firing sau 175 s** (`for: 2m`; script thấy lúc 179 s) | Cost USD/giờ 0.17 → **6.71**; p50 187 → 411 ms (model chậm hơn 2.5 lần) |
| D | `docker pause k5-day14-observability-agent-1` (T0 18:28:40) | `AgentInstanceDown` | pending sau 7 s (18:28:47) → **firing sau 37 s** (`for: 30s`; script thấy lúc 42 s) | `up{instance=".7"}` = 0, panel Instances up giảm; Nginx log có **12 lần 504** nhưng error rate của agent vẫn **0.41%** (xanh) |
| E | `AGENT_VERSION=v1` (T0 18:29:27) | **Không có** (theo dõi 3 phút) | — | Tokens/s: input 469 → 233, output 247 → 126; `agent_info` version = v1; p95 thậm chí giảm 293 → 199 ms; error rate 1.96% |

Nhận xét:

- **Thời gian tới firing ≈ thời gian để cửa sổ `rate()` phản ánh sự cố + `for`.** A: `rate[1m]` cần ~20 s mới vượt 5% → pending, cộng `for: 1m` → 79 s. C chậm nhất vì `rate[5m]` cần gom đủ dữ liệu mới vượt 2 USD/giờ (55 s), cộng `for: 2m`. D nhanh nhất: scrape timeout (10 s) là `up = 0`, rồi chỉ chờ `for: 30s`.
- **D:** đúng như README, request bị kẹt ở instance pause trả **504 từ Nginx** sau `proxy_read_timeout 10s` (mình đo một request mất 10.02 s), nhưng agent không bao giờ xử lý xong request đó nên metric của agent không đếm. Dashboard agent vẫn xanh, chỉ `AgentInstanceDown` (dựa trên `up`) bắt được.
- Ảnh `prometheus-alert-firing.png` chụp lúc bật A + B cùng lúc (`MOCK_ERROR_RATE=0.2 MOCK_SLOW_RATE=0.3`), nên `AgentHighErrorRate` và `AgentHighLatencyP95` cùng firing. Lần bật A + B đầu tiên (T0 18:36:09) đo được: `AgentHighErrorRate` pending 18:36:32 → firing 18:37:32 (83 s), `AgentHighLatencyP95` pending 18:36:37 → firing 18:38:37 (148 s), khớp với A và B chạy riêng. Trong ảnh còn thấy `LLMCostBurnRateHigh` firing: lúc chụp, traffic đã tăng lên ~20 req/s (panel Traffic và "Requests/s theo status code" trong `grafana-dashboard.png`, tăng từ khoảng 19:22), nên cost vượt 2 USD/giờ, đúng như quan sát ở điều kiện 30 users phía trên.

**Thí nghiệm E không làm alert nào firing. Bạn sẽ phát hiện loại sự cố này trong production bằng cách nào?**

v1 trả lời nhanh hơn, ít lỗi hơn, rẻ hơn, nên mọi metric hạ tầng trông **tốt hơn**, nhưng accuracy thực tế giảm từ 91.3% xuống 4.3% (mục 3). Metric hạ tầng chỉ đo "có trả lời không, nhanh không", không đo "trả lời có đúng không". Cách phát hiện:

1. **Chặn trước khi deploy:** chạy eval golden dataset trong CI (`.github/workflows/eval.yml`) với `--baseline`; v1 sẽ fail quality gate (accuracy < 85%, 20 câu regression) nên không được deploy.
2. **Giám sát chất lượng khi đang chạy:** chạy eval định kỳ (synthetic) trên production và đẩy accuracy thành metric, alert khi giảm; theo dõi proxy metric như **retrieval hit ratio** (v1 = 0), tỉ lệ câu trả lời generic / fallback, độ dài câu trả lời, và feedback người dùng (thumbs down).
3. **Alert theo phiên bản:** `agent_info{version}` đổi bất thường hoặc tokens/s giảm đột ngột ~50% khi traffic không đổi là tín hiệu cần kiểm tra; deploy dạng canary và so sánh chất lượng giữa 2 version trước khi chuyển hết traffic.

### 4.3 Debug bằng trace

Trace chậm nhất (tìm trong Jaeger, service `observable-agent`, operation `POST /ask`, lọc `duration ≥ 2s`), xảy ra lúc benchmark 1 instance (100 users):

- `trace_id`: `9226397409ad967bf3f5d2f2b6b43c2f`
- Tổng thời gian: **2906.6 ms**
- Span chiếm nhiều thời gian nhất: **`chat mock-llm-small` (1783.1 ms, 61.3%)**

```text
POST /ask                       2906.6 ms (100.0%)
└── agent.run                   1991.5 ms ( 68.5%)
    ├── agent.retrieve_context   208.0 ms (  7.2%)   retrieval.documents=1
    └── chat mock-llm-small     1783.1 ms ( 61.3%)   input_tokens=95, output_tokens=55
```

- Dòng log tương ứng (grep theo `trace_id`):

```json
{"ts": "2026-11-26T10:17:27.809908+00:00", "level": "INFO", "service": "observable-agent", "instance": "ee2f409f9a0c", "event": "llm_call", "trace_id": "9226397409ad967bf3f5d2f2b6b43c2f", "span_id": "02fb3b5661aac306", "request_id": "891a6a62d8f6", "model": "mock-llm-small", "agent_version": "v2", "input_tokens": 95, "output_tokens": 55, "cost_usd": 4.7e-05, "llm_ms": 1665.8}
{"ts": "2026-11-26T10:17:27.911349+00:00", "level": "INFO", "service": "observable-agent", "instance": "ee2f409f9a0c", "event": "http_request", "trace_id": "9226397409ad967bf3f5d2f2b6b43c2f", "span_id": "02fb3b5661aac306", "request_id": "891a6a62d8f6", "method": "POST", "route": "/ask", "status": 200, "ms": 2895.9}
```

**Phân tích:** LLM là span lớn nhất (mock cộng 1500 ms "slow request", log ghi `llm_ms=1665.8`), nhưng trace còn cho thấy 2 điều mà metric không nói:

1. **~915 ms (31.5%) nằm ngoài `agent.run`**: request đã tới server nhưng phải chờ trước khi handler bắt đầu chạy.
2. **Retrieval mất 208 ms** thay vì ~20 ms bình thường, và span LLM (1783 ms) dài hơn `llm_ms` trong log (1666 ms) ~117 ms.

Cả 3 dấu hiệu đều là **event loop của instance duy nhất bị nghẽn**: container giới hạn 0.5 CPU phải phục vụ 100 users nên các coroutine chờ lâu hơn thời gian sleep thật. So sánh: trace chậm nhất lúc tải bình thường (`be1a6eb533e357bc24fd2f245fdbfaa0`, 2 instance) chỉ 1722.6 ms, trong đó LLM chiếm 98.3% và retrieval 25.5 ms, gần như không có thời gian chờ.

**Trace lỗi** (`2200fb12f16e83c11dbf411b1a13c274`, 97.7 ms): span `chat mock-llm-small` và `agent.run` có status ERROR, event `exception`: `utils.mock_llm.LLMError: Upstream LLM error: 503 Service Unavailable (mock)`. Log cùng `trace_id`:

```json
{"ts": "2026-11-26T10:22:19.898665+00:00", "level": "INFO", "service": "observable-agent", "instance": "ee2f409f9a0c", "event": "llm_error", "trace_id": "2200fb12f16e83c11dbf411b1a13c274", "span_id": "b6339423847a8e9b", "request_id": "e76806d13d52", "error": "Upstream LLM error: 503 Service Unavailable (mock)"}
```

---

## 5. Benchmark scaling (production, Locust headless, 100 users, 2 phút)

`docker compose -p k5-day14-observability run --rm locust -f /mnt/locust/locustfile.py --host http://nginx --headless -u 100 -r 10 -t 2m --csv /mnt/results/scale_<n>`. Số liệu dòng `POST /ask` trong `benchmark-results/scale_1_stats.csv` và `scale_3_stats.csv`:

| Số instance | RPS | p50 (ms) | p95 (ms) | p99 (ms) | Failures |
|---|---|---|---|---|---|
| 1 | 58.10 | 200 | 430 | 2200 | 70 / 6876 (1.02%), tất cả 503 |
| 3 | 60.07 | 190 | 250 | 1700 | 69 / 7135 (0.97%), tất cả 503 |

(Dòng Aggregated, gồm cả `/health`: 63.87 → 66.14 req/s; max `/ask` 4159 → 1775 ms.)

**Giải thích kết quả:**

- **Scale có cải thiện p95: 430 → 250 ms (−42%)**, max 4159 → 1775 ms. Với 1 instance (giới hạn 0.5 CPU), lúc cao điểm request phải xếp hàng trong event loop (trace 4.3 cho thấy ~915 ms chờ); 3 instance chia tải nên hết xếp hàng.
- **RPS gần như không đổi (58.1 → 60.1)** vì giới hạn nằm ở **bộ tạo tải**, không phải server: Locust là mô hình "đóng", mỗi user chờ 0.5–2 s (trung bình 1.25 s) giữa các request, nên 100 users chỉ tạo tối đa ~100 / (1.25 + ~0.25) ≈ 66 req/s — đúng bằng số đo (66.14 aggregated). Muốn đo throughput tối đa phải tăng số user hoặc bỏ `wait_time`.
- **Nút thắt còn lại là LLM upstream:** p99 vẫn 1700 ms với 3 instance vì ~3% request bị mock LLM làm chậm thêm 1500 ms; failures ~1% là 503 do LLM upstream lỗi ngẫu nhiên, không đổi khi scale. Thêm instance agent không làm LLM nhanh hơn. Muốn giảm tail phải xử lý ở tầng LLM: timeout + retry/hedged request, cache câu trả lời, model nhỏ/nhanh hơn, streaming để giảm thời gian chờ cảm nhận.

---

## 6. Kết luận

- 3 điều bạn học được về benchmark & observability:
  1. **Percentile mới là SLO, average thì không.** 3% request chậm làm p99 tăng gần 7 lần mà avg chỉ tăng 23% (mục 2.2); ở benchmark scaling, avg/p50 gần như giống nhau giữa 1 và 3 instance, chỉ p95/max cho thấy hệ thống 1 instance bị nghẽn.
  2. **Metric, trace, log bổ sung cho nhau.** Metric cho biết *có* vấn đề (p95 tăng, alert firing), trace chỉ ra *ở đâu* (LLM chiếm 61%, nhưng còn ~915 ms chờ ngoài handler), log cùng `trace_id` cho chi tiết (`llm_ms`, token, cost, lỗi). Và mỗi tầng chỉ thấy những gì nó xử lý: 504 của Nginx không xuất hiện trong metric agent.
  3. **Chất lượng phải đo riêng.** Đổi sang v1 làm accuracy rơi từ 91.3% xuống 4.3% mà không alert hạ tầng nào kêu, dashboard còn "đẹp" hơn. Eval golden dataset + quality gate trong CI là lớp bảo vệ bắt buộc; "cost / câu đúng" là cách so phiên bản đúng hơn "cost / câu".
- Nếu đưa agent này lên production thật, bạn sẽ thêm metric / alert nào nữa?
  - **Chất lượng:** metric accuracy từ eval định kỳ, retrieval hit ratio, tỉ lệ câu trả lời fallback/generic, feedback người dùng; alert khi giảm so với baseline.
  - **Tầng ngoài agent:** metric/alert ở Nginx (tỉ lệ 5xx, 504, upstream response time) và synthetic check `/ask` từ bên ngoài, để bắt lỗi như thí nghiệm D.
  - **SLO dạng error budget burn rate** (multi-window, vd 1h + 5m) thay cho ngưỡng cố định, để giảm báo động giả và báo sớm khi đốt budget nhanh.
  - **Cost:** budget theo ngày/tháng và theo user (giống cost guard Part 6), alert khi dự báo vượt budget; cost alert nên tính theo **cost / request** hoặc so với baseline, vì ngưỡng tuyệt đối $2/giờ đã bị vượt chỉ do traffic tăng (30 users) dù không có gì bất thường.
  - **Saturation:** CPU/memory của container, độ trễ event loop, độ dài hàng đợi request (trace 4.3 cho thấy nghẽn trước khi metric latency của LLM phản ánh), cùng alert LLM upstream error rate và LLM p95 tách riêng khỏi HTTP p95.
