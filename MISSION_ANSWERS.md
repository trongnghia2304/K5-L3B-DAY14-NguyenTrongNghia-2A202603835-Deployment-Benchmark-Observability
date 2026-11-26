# Day 14 Lab - Mission Answers

## Part 1: Localhost vs Production

### Exercise 1.1: Anti-patterns found

Trong `01-localhost-vs-production/develop/app.py`:

1. **Hard-code secret** (dòng 17–18): `OPENAI_API_KEY = "sk-hardcoded-..."` và `DATABASE_URL` chứa `admin:password123`. Push lên GitHub là lộ key, và muốn đổi key phải sửa code rồi deploy lại.
2. **Log ra secret** (dòng 34): `print(f"[DEBUG] Using key: {OPENAI_API_KEY}")`. Khi chạy thật, log in ra nguyên key: `[DEBUG] Using key: sk-hardcoded-fake-key-never-do-this`.
3. **Dùng `print()` thay cho logging** (dòng 33, 38): không có level, không có timestamp, không phải JSON nên log aggregator không parse được. Dòng 38 còn in toàn bộ câu trả lời của LLM ra log.
4. **Config cứng trong code** (dòng 21–22): `DEBUG = True`, `MAX_TOKENS = 500`. Muốn đổi giữa dev/staging/prod phải sửa code.
5. **Không có health check** (dòng 42): gọi `GET /health` trả **404**, nên platform không biết lúc nào agent chết để restart.
6. **Bind `localhost` và port cố định** (dòng 51–52): `host="localhost"` khiến app không nhận kết nối từ ngoài container; `port=8000` bỏ qua biến `PORT` mà Railway/Render cấp.
7. **`reload=True`** (dòng 53): bật chế độ theo dõi file của debug ngay trong production (log có dòng `Started reloader process ... using WatchFiles`).
8. **Không xử lý shutdown**: không có lifespan để đóng kết nối hay chờ request đang chạy.

### Exercise 1.2: Kết quả gọi bản develop

```text
$ curl -X POST "http://localhost:8000/ask?question=Hello"
HTTP/1.1 200 OK
{"answer":"Đây là câu trả lời từ AI agent (mock). Trong production, đây sẽ là response từ OpenAI/Anthropic."}

$ curl -X POST http://localhost:8000/ask -H "Content-Type: application/json" -d '{"question": "Hello"}'
HTTP/1.1 422 Unprocessable Entity
{"detail":[{"type":"missing","loc":["query","question"],"msg":"Field required","input":null}]}

$ curl http://localhost:8000/health
HTTP/1.1 404 Not Found
```

Bản develop chỉ nhận `question` qua query string; gửi JSON thì bị 422. App "chạy được" nhưng log server in cả secret ra:

```text
[DEBUG] Got question: Hello
[DEBUG] Using key: sk-hardcoded-fake-key-never-do-this
```

### Exercise 1.3: Comparison table

Kết quả chạy bản production: `GET /health` → `{"status":"ok","uptime_seconds":0.9,...}`, `GET /ready` → `{"ready":true}`, `POST /ask` (JSON) → 200.

| Feature | Develop | Production | Why Important? |
| ------- | ------- | ---------- | -------------- |
| Config | Hard-code trong code (`DEBUG = True`, key, DB URL) | Đọc env qua `config.py` (`os.getenv`), có `.env.example` | Cùng một image chạy được ở dev/staging/prod chỉ bằng cách đổi env; secret không nằm trong git |
| Secrets | `sk-...` và `password123` trong code, còn in ra log | `OPENAI_API_KEY`, `AGENT_API_KEY` từ env; `validate()` báo lỗi nếu thiếu `AGENT_API_KEY` khi `ENVIRONMENT=production` | Lộ key = mất tiền / bị chiếm tài khoản; fail fast tốt hơn chạy mà không có auth |
| Health check | Không có (`/health` → 404) | `/health` (liveness, có uptime) và `/ready` (readiness, 503 khi chưa sẵn sàng) | Platform cần biết khi nào restart container và khi nào được route traffic vào |
| Logging | `print()`, in cả secret | `logging` định dạng JSON, chỉ log độ dài câu hỏi, không log secret | Log aggregator parse được; không rò rỉ dữ liệu |
| Shutdown | Đột ngột, không có lifespan | `lifespan` + handler SIGTERM, uvicorn chờ request đang chạy | Deploy / scale down không cắt ngang request của user |
| Host / Port | `localhost:8000` cố định | `HOST=0.0.0.0`, `PORT` từ env | Container và cloud platform cần bind `0.0.0.0` và port do platform cấp |
| Reload | `reload=True` luôn bật | Chỉ bật khi `DEBUG=true` | Reloader tốn tài nguyên và không ổn định trong production |
| Input | `question` qua query | Body JSON, thiếu `question` → 422 có thông báo | API rõ ràng, validate được |

**Quan sát thêm khi chạy bản production:** log thực tế chỉ có dòng `WARNING:root:OPENAI_API_KEY not set — using mock LLM` theo định dạng mặc định, không có dòng JSON nào của app. Nguyên nhân: `from config import settings` (dòng 24) gọi `logging.warning()` trong `validate()` **trước** `logging.basicConfig(...)` (dòng 28). `logging.warning()` tự cấu hình root logger với level WARNING, nên `basicConfig` sau đó không còn tác dụng và mọi log INFO dạng JSON bị bỏ. Muốn log JSON hoạt động phải cấu hình logging trước khi import `config`.

## Part 2: Docker

### Exercise 2.1: Dockerfile questions

Trong `02-docker/develop/Dockerfile`:

1. **Base image:** `python:3.11`, bản Python đầy đủ (Debian kèm build tools), nên image rất nặng.
2. **Working directory:** `/app` (`WORKDIR /app`).
3. **Tại sao `COPY requirements.txt` trước:** Docker cache theo từng layer. Copy `requirements.txt` rồi `pip install` trước khi copy code, thì khi chỉ sửa `app.py`, layer cài dependency vẫn dùng lại cache, build lại chỉ mất vài giây. Nếu `COPY . .` trước thì mỗi lần sửa code là `pip install` chạy lại từ đầu.
4. **CMD vs ENTRYPOINT:** `CMD` là lệnh / tham số mặc định, bị ghi đè hoàn toàn khi `docker run image <lệnh khác>`. `ENTRYPOINT` là chương trình luôn được chạy; tham số của `docker run` (hoặc `CMD`) được nối vào sau nó, và chỉ đổi được bằng `--entrypoint`. Ở đây dùng `CMD ["python", "app.py"]` (exec form) nên `python` là PID 1 và nhận được SIGTERM.

### Exercise 2.2: Build và run

```text
$ docker build -f 02-docker/develop/Dockerfile -t my-agent:develop .
$ docker run -p 8000:8000 my-agent:develop
$ curl -X POST "http://localhost:8000/ask?question=What%20is%20Docker%3F"
HTTP/1.1 200 OK
{"answer":"Container là cách đóng gói app để chạy ở mọi nơi. Build once, run anywhere!"}
$ curl http://localhost:8000/health
{"status":"ok","uptime_seconds":0.3,"container":true}
```

### Exercise 2.3: Multi-stage build và image size comparison

- **Stage 1 (`builder`):** từ `python:3.11-slim`, cài `gcc`, `libpq-dev`, rồi `pip install --user` vào `/root/.local`. Stage này chỉ để build, không được deploy.
- **Stage 2 (`runtime`):** image `python:3.11-slim` mới, chỉ copy `/root/.local` (các package đã cài) từ builder và source code; tạo user `appuser` (non-root), thêm `HEALTHCHECK`, chạy `uvicorn` với 2 worker.
- **Tại sao nhỏ hơn:** base `slim` thay cho bản đầy đủ, và `gcc`, header, apt cache, pip cache nằm lại ở stage builder, không có trong image cuối.

```text
$ docker images my-agent
IMAGE               ID             DISK USAGE   CONTENT SIZE
my-agent:advanced   698bebc9f4ed        240MB         57.4MB
my-agent:develop    c675547684dc       1.67GB          426MB
```

- Develop: **1,667.8 MB** (1,667,783,880 bytes, `docker image inspect`)
- Production: **239.8 MB** (239,815,483 bytes)
- Difference: production nhỏ hơn **85.6%** (giảm 1,428 MB)

### Exercise 2.4: Docker Compose stack

```text
                 :80 / :443
   client ───────────────────► nginx (nginx:alpine)
                                  │  reverse proxy, rate limit 10 r/s/IP,
                                  │  security headers
                                  ▼  http://agent:8000
                               agent (build từ 02-docker/production/Dockerfile)
                                  │  không expose port ra host
                     ┌────────────┴─────────────┐
                     ▼                          ▼
          redis:7-alpine (:6379)      qdrant/qdrant:v1.9.0 (:6333)
          session, rate limit         vector DB cho RAG
          volume redis_data           volume qdrant_data

   Tất cả nằm trong bridge network "internal"; gọi nhau bằng tên service (Docker DNS).
```

- **Services được start:** `redis`, `qdrant`, `agent`, `nginx`. Agent chỉ start sau khi `redis` và `qdrant` healthy (`depends_on: condition: service_healthy`).
- **Cách giao tiếp:** chỉ Nginx mở port ra host (80, 443). Nginx `proxy_pass` tới upstream `agent:8000`; agent gọi `redis://redis:6379/0` và `http://qdrant:6333` qua tên service.

```text
$ docker compose -p k5-day14-docker ps
SERVICE   IMAGE                   STATUS                            PORTS
agent     k5-day14-docker-agent   Up 4 seconds (health: starting)   8000/tcp
nginx     nginx:alpine            Up 4 seconds                      0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp
qdrant    qdrant/qdrant:v1.9.0    Up 16 seconds (healthy)           6333-6334/tcp
redis     redis:7-alpine          Up 15 seconds (healthy)           6379/tcp

$ curl -i http://localhost/health
HTTP/1.1 200 OK
Server: nginx
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
{"status":"ok","uptime_seconds":2.1,"version":"2.0.0","timestamp":"2026-11-26T08:54:20.326705"}

$ curl -i http://localhost/ask -X POST -H "Content-Type: application/json" -d '{"question": "Explain microservices"}'
HTTP/1.1 200 OK
Server: nginx
{"answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé."}

$ curl http://localhost:8000/health    # gọi thẳng agent
000                                     # không kết nối được: agent không expose port
```

Response có header `Server: nginx` và các security header do Nginx thêm, chứng tỏ request đi qua Nginx. **Lỗi quan sát được trong log agent:** dòng `{"time":"...","level":"INFO","msg":"{"event": "request", "q_len": 21}"}` **không phải JSON hợp lệ**, vì format string bọc `%(message)s` trong dấu nháy, còn message lại là một chuỗi JSON có dấu nháy bên trong. Cần một `Formatter` dùng `json.dumps` cho cả dòng (như Part 6).

## Part 3: Cloud Deployment

### Exercise 3.1: Railway deployment

Deploy agent Part 6 (`06-lab-complete/`) lên Railway, kèm Redis của Railway. Chi tiết trong [DEPLOYMENT.md](DEPLOYMENT.md).

- URL: https://agent-production-bd06a9ae.up.railway.app
- Screenshot: [dashboard](screenshots/dashboard.png), [running](screenshots/running.png), [test](screenshots/test.png)

4 lệnh tự kiểm ở CP6:

```text
GET  /health                    → 200   {"status":"ok","environment":"production"}
GET  /ready                     → 200   {"status":"ready","redis":"ok"}
POST /ask (không có X-API-Key)  → 401
POST /ask (có X-API-Key)        → 200
```

### So sánh `railway.toml` và `render.yaml`

Hai file trong `06-lab-complete/` cùng deploy một Dockerfile, nhưng khác nhau ở phạm vi:

| | `railway.toml` | `render.yaml` |
| --- | --- | --- |
| Loại file | Config **một service** (TOML) | **Blueprint** mô tả cả hạ tầng (YAML) |
| Build | `builder = "DOCKERFILE"`, `dockerfilePath` | `runtime: docker`, `rootDir`, `dockerfilePath`, `dockerContext` |
| Health check | `healthcheckPath = "/health"`, `healthcheckTimeout` | `healthCheckPath: /health` |
| Restart | `restartPolicyType = "ON_FAILURE"`, tối đa 3 lần | Render tự restart, không cấu hình trong file |
| Redis | Không khai báo; tạo Redis riêng trên Railway rồi đặt `REDIS_URL` bằng `railway variables` | Khai báo luôn service `type: keyvalue` và nối `REDIS_URL` bằng `fromService ... property: connectionString` |
| Secret / env | Không có trong file; đặt trên dashboard hoặc CLI | Khai báo trong file; giá trị secret không ghi ra (`AGENT_API_KEY` dùng `sync: false` → nhập trên dashboard) |
| Vị trí | Chạy `railway up` ngay trong `06-lab-complete/` | Blueprint đọc từ repo GitHub, nên cần `rootDir: 06-lab-complete` |

**Vì sao khác:** Railway coi mỗi service là một đơn vị cấu hình riêng, phần hạ tầng (Redis, biến) làm qua dashboard/CLI. Render Blueprint theo hướng infrastructure-as-code: một file mô tả cả web service, Redis và cách nối biến môi trường giữa chúng, nên phải khai báo nhiều hơn nhưng tái tạo được toàn bộ stack từ git. Cả hai đều để app lắng nghe theo `PORT` do platform cấp (CMD trong Dockerfile dùng `${PORT:-8000}`).

### Exercise 3.3: Cloud Run pipeline

`cloudbuild.yaml` (Cloud Build, chạy khi push lên GitHub) gồm 4 bước nối tiếp nhau bằng `waitFor`:

1. **test:** trong `python:3.11-slim`, cài `requirements.txt` + `pytest` và chạy `pytest tests/`; test fail thì dừng pipeline.
2. **build:** `docker build`, tag image `gcr.io/$PROJECT_ID/ai-agent:$COMMIT_SHA` và `:latest`, dùng `--cache-from :latest` để tận dụng layer cache.
3. **push:** đẩy cả hai tag lên Container Registry.
4. **deploy:** `gcloud run deploy ai-agent` với image theo `$COMMIT_SHA` (truy ngược được commit), region `asia-southeast1`, 1–10 instance (min 1 để tránh cold start), 512Mi / 1 CPU, `OPENAI_API_KEY` lấy từ Secret Manager.

`service.yaml` là cấu hình Knative tương đương: autoscale tối đa 80 request đồng thời mỗi instance, `livenessProbe` gọi `/health`, `startupProbe` gọi `/ready`, `AGENT_API_KEY` và `OPENAI_API_KEY` lấy qua `secretKeyRef`.

## Part 4: API Security

### Exercise 4.1: API key authentication (develop)

- **API key được check ở đâu:** hàm `verify_api_key` (dòng 39–54), đọc header `X-API-Key` bằng `APIKeyHeader`, gắn vào `/ask` qua `Depends(verify_api_key)`.
- **Sai key thì sao:** thiếu key → **401**, sai key → **403** `Invalid API key.`
- **Rotate key:** key đọc từ env `AGENT_API_KEY`, nên đổi giá trị env rồi restart là xong, không phải sửa code. Muốn không bị gián đoạn thì cho phép cùng lúc hai key (cũ và mới) trong một khoảng thời gian, chuyển client sang key mới, rồi bỏ key cũ.

```text
$ AGENT_API_KEY=secret-key-123 python app.py

$ curl -i http://localhost:8000/ask -X POST -H "Content-Type: application/json" -d '{"question": "Hello"}'
HTTP/1.1 401 Unauthorized
{"detail":"Missing API key. Include header: X-API-Key: <your-key>"}

$ curl -i http://localhost:8000/ask -X POST -H "X-API-Key: wrong-key" -H "Content-Type: application/json" -d '{"question": "Hello"}'
HTTP/1.1 403 Forbidden
{"detail":"Invalid API key."}

$ curl -i http://localhost:8000/ask -X POST -H "X-API-Key: ***" -H "Content-Type: application/json" -d '{"question": "Hello"}'
HTTP/1.1 200 OK
{"question":"Hello","answer":"Đây là câu trả lời từ AI agent (mock). Trong production, đây sẽ là response từ OpenAI/Anthropic."}
```

### Exercise 4.2: JWT authentication (production)

JWT flow: `POST /auth/token` kiểm tra username/password trong `DEMO_USERS`, rồi `create_token` ký payload `{sub, role, iat, exp}` bằng HS256 với `JWT_SECRET` (hết hạn sau 60 phút). Mỗi request gửi `Authorization: Bearer <token>`; `verify_token` kiểm chữ ký và hạn, lấy `username`, `role` từ token mà không cần tra DB. Thiếu token → 401, token hết hạn → 401, token sai → 403.

```text
$ curl -i http://localhost:8000/auth/token -X POST -H "Content-Type: application/json" -d '{"username": "student", "password": "demo123"}'
HTTP/1.1 200 OK
{"access_token":"eyJ***MASKED***","token_type":"bearer","expires_in_minutes":60,"hint":"Include in header: Authorization: Bearer eyJ***MASKED***"}

$ curl -i http://localhost:8000/ask -X POST -H "Content-Type: application/json" -d '{"question": "Explain JWT"}'
HTTP/1.1 401 Unauthorized
www-authenticate: Bearer
{"detail":"Authentication required. Include: Authorization: Bearer <token>"}

$ curl -i http://localhost:8000/ask -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"question": "Explain JWT"}'
HTTP/1.1 200 OK
x-content-type-options: nosniff
x-frame-options: DENY
{"question":"Explain JWT","answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé.","usage":{"requests_remaining":9,"budget_remaining_usd":1.6e-05}}
```

### Exercise 4.3: Rate limiting

- **Algorithm:** sliding window log. Mỗi user có một `deque` timestamp; mỗi request xoá timestamp cũ hơn 60 giây rồi đếm.
- **Limit:** user thường 10 request / 60 giây (`rate_limiter_user`), admin 100 request / 60 giây (`rate_limiter_admin`).
- **Bypass cho admin:** không bỏ hẳn giới hạn mà chọn limiter theo `role` trong JWT: `role == "admin"` (tài khoản `teacher`) dùng limiter 100 req/phút.

Vòng lặp 20 request với token của `student` (request đầu tiên đã dùng ở bài 4.2, nên còn 9 lượt):

```text
Request  1 -> 200  {... "usage":{"requests_remaining":8, ...}}
Request  2 -> 200  {... "usage":{"requests_remaining":7, ...}}
...
Request  9 -> 200
Request 10 -> 429  {"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}
...
Request 20 -> 429  {"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}

$ curl -i http://localhost:8000/ask -X POST -H "Authorization: Bearer $TOKEN" ...   # request 21
HTTP/1.1 429 Too Many Requests
x-ratelimit-limit: 10
x-ratelimit-remaining: 0
retry-after: 59
{"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}
```

Đúng 10 request thành công trong 60 giây, request thứ 11 bị 429 kèm `Retry-After`.

### Exercise 4.4: Cost guard implementation

**Bản mẫu `04-api-gateway/production/cost_guard.py`:** lưu `UsageRecord` trong dict in-memory theo user và theo ngày; `check_budget` trả **402** khi user đạt $1/ngày, **503** khi tổng toàn hệ thống đạt $10/ngày, cảnh báo ở 80%. Sau 10 request, `GET /me/usage` cho `{"requests":10,"input_tokens":40,"output_tokens":296,"cost_usd":0.000184,...}`.

Hai điểm yếu thấy được khi chạy:

1. State nằm trong RAM → mất khi restart, và mỗi instance có budget riêng (3 instance = 3 lần budget).
2. Response ghi `"budget_remaining_usd": 1.6e-05` nhưng giá trị thực ra là số tiền **đã tiêu** (`usage.total_cost_usd`), không phải số còn lại.

**Cách làm trong Part 6 (`06-lab-complete/app/cost_guard.py`):** chuyển state sang Redis để mọi worker và instance dùng chung.

- Chi phí mỗi request = `input_tokens/1000 × $0.00015 + output_tokens/1000 × $0.0006` (giá gpt-4o-mini; mock không trả usage nên ước lượng ~4 ký tự / token).
- `record_cost` cộng dồn bằng `INCRBYFLOAT` vào hai key `cost:daily:YYYY-MM-DD` và `cost:monthly:YYYY-MM` trong một transaction, kèm `EXPIRE` (2 ngày / 32 ngày) để tự reset khi sang ngày, sang tháng mới.
- `check_budget` gọi **trước** khi gọi LLM: đọc hai key bằng `MGET`, vượt `DAILY_BUDGET_USD` hoặc `MONTHLY_BUDGET_USD` → **402**. Redis lỗi → **503** (fail closed, không cho gọi LLM khi không đếm được tiền).

## Part 5: Scaling & Reliability

### Exercise 5.1: Health checks

- **Liveness `/health`:** "process còn sống không?". Trả 200 kèm uptime, version, kiểm tra memory (`psutil`, `degraded` khi > 90%). Platform dùng nó để quyết định **restart** container.
- **Readiness `/ready`:** "có nhận traffic được chưa?". Trả 503 khi `_is_ready = False` (đang khởi động hoặc đang shutdown). Load balancer dùng nó để quyết định **có route request vào** instance hay không, không restart.
- Hai cái phải tách nhau: nếu `/health` cũng phụ thuộc Redis, thì khi Redis chết, platform sẽ restart toàn bộ agent liên tục dù agent không có lỗi gì (Part 6 làm đúng điều này: `/health` luôn 200, `/ready` 503 khi mất Redis).

```text
$ curl -i http://localhost:8000/health
HTTP/1.1 200 OK
{"status":"ok","uptime_seconds":1.4,"version":"1.0.0","environment":"development","timestamp":"2026-11-26T08:55:36.152198+00:00","checks":{"memory":{"status":"ok","used_percent":14.7}}}

$ curl -i http://localhost:8000/ready
HTTP/1.1 200 OK
{"ready":true,"in_flight_requests":1}
```

### Exercise 5.2: Graceful shutdown

Gửi một request rồi `kill -TERM` process ngay sau 50 ms:

```text
in-flight request result:
{"answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé."}  [HTTP 200, 3.020234s]
process exit code: 0

INFO:     Shutting down
INFO:     127.0.0.1:43486 - "POST /ask?question=Long%20task HTTP/1.1" 200 OK
INFO:     Waiting for application shutdown.
2026-11-26 15:55:39,290 INFO 🔄 Graceful shutdown initiated...
2026-11-26 15:55:39,290 INFO ✅ Shutdown complete
INFO:     Application shutdown complete.
INFO:     Finished server process [2762]
```

Request đang chạy vẫn hoàn thành với 200, process thoát với exit code 0. Thứ tự log cho thấy uvicorn ngừng nhận kết nối mới (`Shutting down`), chờ request xong, rồi mới chạy phần shutdown của `lifespan`. Handler `handle_sigterm` tự đăng ký trong file chỉ log được ở cuối cùng, vì khi server chạy, uvicorn thay bằng handler riêng của nó và chỉ trả lại handler cũ lúc thoát. Việc graceful thực chất do uvicorn làm.

### Exercise 5.3: Stateless design

`05-scaling-reliability/production/app.py` lưu session và conversation history trong Redis (`session:<id>`, `SETEX` TTL 1 giờ, giữ tối đa 20 message) thay vì dict trong RAM. Khi có nhiều instance, mỗi instance có RAM riêng: request 1 vào instance A lưu history ở A, request 2 vào instance B sẽ không thấy gì. Đưa state ra Redis thì instance nào cũng đọc được, và kill hay thêm instance không mất dữ liệu. (Code có fallback sang dict in-memory nếu không kết nối được Redis, và in cảnh báo "not scalable".)

### Exercise 5.4: Load balancing

```text
$ docker compose -p k5-day14-scaling up -d --build --scale agent=3
NAME                       STATUS
k5-day14-scaling-agent-1   Up 8 seconds (healthy)
k5-day14-scaling-agent-2   Up 7 seconds (healthy)
k5-day14-scaling-agent-3   Up 7 seconds (healthy)
k5-day14-scaling-nginx-1   Up 7 seconds
k5-day14-scaling-redis-1   Up 18 seconds (healthy)

$ for i in {1..10}; do curl http://localhost:8080/chat -X POST -H "Content-Type: application/json" -d '{"question": "Request '$i'"}'; done
Request 1 -> HTTP 200 | X-Served-By: 172.19.0.4:8000 | "served_by":"instance-c0e94f"
Request 2 -> HTTP 200 | X-Served-By: 172.19.0.5:8000 | "served_by":"instance-a04ec0"
Request 3 -> HTTP 200 | X-Served-By: 172.19.0.3:8000 | "served_by":"instance-b22aaf"
Request 4 -> HTTP 200 | X-Served-By: 172.19.0.4:8000 | "served_by":"instance-c0e94f"
...
Request 10 -> HTTP 200 | X-Served-By: 172.19.0.4:8000 | "served_by":"instance-c0e94f"

$ docker compose -p k5-day14-scaling logs agent | grep "POST /chat"   # đếm theo instance
      3 agent-1
      4 agent-2
      3 agent-3
```

Nginx phân phối round-robin qua 3 instance (3 / 4 / 3 request). Tên `agent` trong `upstream` được Docker DNS phân giải ra IP của cả 3 container.

**Lưu ý khi chạy lần đầu:** nếu gửi request ngay lúc các agent còn `health: starting`, Nginx trả lỗi (header `X-Served-By: agent_cluster` thay vì IP), vì Nginx không chờ healthcheck của agent (`depends_on` không có `condition: service_healthy`). Phải đợi cả 3 agent `(healthy)` rồi mới test.

**Kill 1 instance** (`docker stop k5-day14-scaling-agent-1`): 6 request tiếp theo đều 200, xen kẽ giữa 2 instance còn lại (`instance-ac1036`, `instance-a2ea99`). Nginx tự chuyển traffic sang instance còn sống nhờ `proxy_next_upstream error timeout http_503`.

### Exercise 5.5: Test stateless

```text
$ python test_stateless.py
Session ID: 51d270dc-ebde-4940-8644-c487a682e784

Request 1: [instance-ac1036]   Q: What is Docker?
Request 2: [instance-a2ea99]   Q: Why do we need containers?
Request 3: [instance-d50cbd]   Q: What is Kubernetes?
Request 4: [instance-ac1036]   Q: How does load balancing work?
Request 5: [instance-a2ea99]   Q: What is Redis used for?
------------------------------------------------------------
Total requests: 5
Instances used: {'instance-a2ea99', 'instance-d50cbd', 'instance-ac1036'}
✅ All requests served despite different instances!

--- Conversation History ---
Total messages: 10
✅ Session history preserved across all instances via Redis!
```

**Giải thích:** 5 câu hỏi cùng một `session_id` được 3 instance khác nhau xử lý, nhưng history vẫn đủ 10 message (5 user + 5 assistant) theo đúng thứ tự. Mỗi instance đọc history từ Redis, nối thêm message rồi ghi lại, nên không instance nào giữ state riêng. Nếu state nằm trong RAM, history chỉ có những message mà instance trả lời request `GET /history` từng xử lý. Script không tự tắt instance nào; bước kill instance ở Exercise 5.4 là mình tự làm thêm.

## Part 6: Final Project — `check_production_ready.py`

Chạy đầy đủ (có Docker, không dùng `--static-only` / `--skip-docker`) trong `06-lab-complete/`, trên WSL2 Ubuntu với Python 3.11 và Docker 29.9.3:

```text
================================================================
  📋 Checklist Deliverable
     ✅ Dockerfile (multi-stage, < 500 MB)
     ✅ docker-compose.yml (agent + redis)
     ✅ .dockerignore
     ✅ Health check endpoint (GET /health)
     ✅ Readiness endpoint (GET /ready)
     ✅ API Key authentication
     ✅ Rate limiting
     ✅ Cost guard
     ✅ Config từ environment variables
     ✅ Structured logging
     ✅ Graceful shutdown
     ✅ Public URL ready (Railway / Render config)
----------------------------------------------------------------
  Result: 12/12 tiêu chí đạt · 43/43 checks passed
  🎉 PASS 12/12 — PRODUCTION READY! Deploy nào!
================================================================
```

Một số chi tiết từ output đầy đủ:

- Docker: build image thành công trong 39s, image **273 MB**, `docker stop` thoát với exit code 0 sau 0.8s.
- Rate limit: 429 sau 5 request thành công (`RATE_LIMIT_PER_MINUTE=5`); restart agent vẫn bị 429 (state nằm trong Redis).
- Cost guard: 402 ở request thứ 1 với budget 0.000001 USD.
- Readiness: Redis mất kết nối → `/ready` 503, `/health` vẫn 200.
- Graceful shutdown: SIGTERM lúc đang có request → request vẫn 200, process thoát với exit code 0.
- Logging: 17 dòng log JSON hợp lệ.

## AI log

| # | Hỏi gì | Nhận gì | Tự sửa / tự kiểm tra thế nào |
| - | ------ | ------- | ---------------------------- |
| 1 | Nhờ Claude Code đọc đề (README, RULES, CHECKPOINTS, SUBMISSION, RUBRIC) và tóm tắt yêu cầu cho lớp K5 | Bản tóm tắt các checkpoint, điểm, file cần nộp và các luật | Đối chiếu lại với RUBRIC.md và SUBMISSION.md |
| 2 | **Part 6:** nhờ Claude Code gợi ý các TODO trong `06-lab-complete/` | Gợi ý code cho `app/config.py`, `auth.py`, `redis_client.py`, `rate_limiter.py` (sliding window bằng Redis sorted set), `cost_guard.py` (cộng dồn cost theo ngày/tháng trong Redis), `main.py` (log JSON, `/health`, `/ready`, lifespan), cùng `Dockerfile` multi-stage, `docker-compose.yml`, `.dockerignore`, `.env.example`, `railway.toml`, `render.yaml` | Tự đổi điều kiện so sánh budget trong `cost_guard.py` (`>=` → `>`). Cài WSL2 Ubuntu + Python 3.11 (uv), sửa quyền Docker trong WSL, tự chạy `python check_production_ready.py` bản đầy đủ → `PASS 12/12` (dán ở mục Part 6) |
| 3 | **Part 6 — môi trường:** hỏi cách sửa lỗi `ensurepip`, lỗi `docker.sock: permission denied`, popup "WSL integration unexpectedly stopped" của Docker Desktop | Hướng dẫn dùng uv tạo venv Python 3.11 (Ubuntu 26.04 chỉ có 3.14, `pydantic==2.9.0` không có wheel), thêm user vào nhóm `docker`, bật lại WSL integration / cập nhật Docker Desktop | Tự làm từng bước trong terminal Ubuntu, kiểm tra bằng `docker info` và `python -c "import os; print(os.name)"` → `posix` |
| 4 | **Part 1, 2, 4, 5:** nhờ Claude Code chạy các ví dụ có sẵn trong WSL và viết câu trả lời | Output thật của các lệnh `curl`, `docker build`, `docker images`, `docker compose`, `test_stateless.py`; câu trả lời và bảng so sánh trong các mục Part 1–5 | Mọi output và số đo (kích thước image 1,667.8 MB / 239.8 MB, mã HTTP 401/403/200/429, kết quả round-robin, `test_stateless.py`) lấy từ lệnh chạy trên máy mình. AI tìm thêm 3 lỗi trong code mẫu (log JSON của Part 1 production không xuất hiện, dòng log không phải JSON hợp lệ ở Part 2, `budget_remaining_usd` thực ra là số tiền đã tiêu ở Part 4) |
| 5 | **Part 3 (CP6):** nhờ Claude Code deploy agent Part 6 lên Railway | Các lệnh `railway init`, `railway add --database redis`, `railway add --service agent` kèm biến môi trường, `railway up`, `railway domain`; file `DEPLOYMENT.md`, `.railwayignore`; phần so sánh `railway.toml` / `render.yaml` và mô tả pipeline Cloud Run (Exercise 3.3) | Tự đăng nhập Railway (`railway login`). Key đầu tiên bị CLI in ra màn hình nên đã đổi key mới, key chỉ nằm trong `06-lab-complete/.env` (đã `.gitignore`). Tự chạy 4 lệnh tự kiểm CP6 → 200/200/401/200 và `check_production_ready.py --public-url` → ✅ Public URL. Tự chụp 3 ảnh `dashboard.png`, `running.png`, `test.png` |
| 6 | **Part 7 Bước 1 (CP7):** nhờ Claude Code chạy load test, eval và sửa knowledge base | Metric `agent_question_length_chars` (Exercise 7.1); 7 file `load_v2_*.json`; `eval_v1/v2/v2_fixed.json`; 2 tài liệu JWT, HPA thêm vào `KNOWLEDGE_BASE` (không sửa `golden_dataset.jsonl`); job CI `.github/workflows/eval.yml`; mục 1–3 của `BENCHMARK_REPORT.md` | Số trong báo cáo đối chiếu với các file JSON trong `reports/`. Eval cuối: 23/23, 0 regression, `Quality gate ✅ PASS`. Job CI chưa chạy thử trên GitHub Actions |
| 7 | **Part 7 Bước 2 (CP8):** nhờ Claude Code chạy stack Prometheus/Grafana/Jaeger/Locust, benchmark scaling và thí nghiệm alert | Sửa lỗi `production/Dockerfile` (thiếu `PYTHONUSERBASE` → agent không khởi động được); CSV `scale_1`, `scale_3`; trace chậm/lỗi lấy từ Jaeger API kèm dòng log cùng `trace_id`; thời gian firing của 5 thí nghiệm A–E (đo bằng `activeAt` của Prometheus); mục 4–6 của `BENCHMARK_REPORT.md` | Tự chụp 4 ảnh Part 7 (Grafana, trace chậm, trace lỗi, trang Alerts có 2 alert firing) và đối chiếu trace_id / số liệu trên ảnh với báo cáo. Có 1 lần script thí nghiệm bị lỗi đường dẫn và chạy ngầm song song; đã dừng, đối chiếu mốc thời gian và xác nhận không làm sai các số đo |
