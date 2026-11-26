# Deployment Information

## Public URL

https://agent-production-bd06a9ae.up.railway.app

## Platform

Railway — project `day14-agent`, deploy thư mục `06-lab-complete/` (agent Part 6) bằng `railway up`.

| Service | Nguồn | Ghi chú |
| --- | --- | --- |
| `agent` | `06-lab-complete/Dockerfile` (multi-stage, `python:3.11-slim`) | Config theo `06-lab-complete/railway.toml`: `builder = "DOCKERFILE"`, `healthcheckPath = "/health"`, restart `ON_FAILURE` |
| `Redis` | Railway Redis database | Agent kết nối qua biến `REDIS_URL` tham chiếu tới service này |

Các bước đã chạy (trong `06-lab-complete/`):

```bash
railway login
railway init --name day14-agent
railway add --database redis
railway add --service agent            # kèm các biến ở mục "Environment Variables Set"
railway up --service agent --ci
railway domain --service agent
```

## Test Commands

Đặt `BASE` là URL public và `AGENT_API_KEY` là key đã đặt trên Railway. Mỗi lệnh chỉ in mã HTTP nên không lộ key.

```bash
BASE=https://agent-production-bd06a9ae.up.railway.app

curl -sS -o /dev/null -w '%{http_code}\n' "$BASE/health"     # 200
curl -sS -o /dev/null -w '%{http_code}\n' "$BASE/ready"      # 200
curl -sS -o /dev/null -w '%{http_code}\n' -X POST "$BASE/ask" -H 'Content-Type: application/json' -d '{"question":"Hello"}'   # 401
curl -sS -o /dev/null -w '%{http_code}\n' -X POST "$BASE/ask" -H 'Content-Type: application/json' -H "X-API-Key: $AGENT_API_KEY" -d '{"question":"Hello"}'   # 200
```

Kết quả chạy:

```text
200
200
401
200
```

### Health Check

```bash
curl https://agent-production-bd06a9ae.up.railway.app/health
# {"status":"ok","environment":"production"}

curl https://agent-production-bd06a9ae.up.railway.app/ready
# {"status":"ready","redis":"ok"}
```

### API Test (with authentication)

```bash
curl -X POST https://agent-production-bd06a9ae.up.railway.app/ask \
  -H "X-API-Key: $AGENT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"question": "What is deployment?"}'
# {"question":"What is deployment?","answer":"Deployment là quá trình đưa code từ máy bạn lên server để người khác dùng được.","usage":{"input_tokens":4,"output_tokens":19,"cost_usd":1.2e-05}}
```

### Script chấm

```text
$ python check_production_ready.py --static-only --public-url https://agent-production-bd06a9ae.up.railway.app
✅ 12. Public URL ready (Railway / Render config)
     ✅ Public URL: GET https://agent-production-bd06a9ae.up.railway.app/health → 200
```

## Environment Variables Set

Đặt trên service `agent` của Railway, không ghi trong code hay trong git:

- `AGENT_API_KEY` — secret, sinh ngẫu nhiên (`secrets.token_urlsafe(32)`)
- `REDIS_URL` — `${{Redis.REDIS_URL}}` (tham chiếu tới service Redis của Railway)
- `ENVIRONMENT=production`
- `RATE_LIMIT_PER_MINUTE=10`
- `DAILY_BUDGET_USD=1.0`
- `MONTHLY_BUDGET_USD=10.0`
- `LOG_LEVEL=INFO`
- `PORT` — Railway tự cấp; `CMD` trong Dockerfile lắng nghe `${PORT:-8000}`

## Screenshots

- [Deployment dashboard](screenshots/dashboard.png)
- [Service running](screenshots/running.png)
- [Test results](screenshots/test.png)
