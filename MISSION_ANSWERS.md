# Day 14 Lab - Mission Answers

## Part 1: Localhost vs Production

### Exercise 1.1: Anti-patterns found

_(chưa làm)_

### Exercise 1.3: Comparison table

| Feature | Develop | Production | Why Important? |
| ------- | ------- | ---------- | -------------- |
|         |         |            |                |

## Part 2: Docker

### Exercise 2.1: Dockerfile questions

_(chưa làm)_

### Exercise 2.3: Image size comparison

- Develop: [X] MB
- Production: [Y] MB
- Difference: [Z]%

## Part 3: Cloud Deployment

### Exercise 3.1 / 3.2: Deployment

- URL: _(chưa deploy)_
- Screenshot: _(chưa có)_

### So sánh `railway.toml` và `render.yaml`

_(chưa làm)_

### Exercise 3.3: Cloud Run pipeline

_(chưa làm)_

## Part 4: API Security

### Exercise 4.1-4.3: Test results

_(chưa làm)_

### Exercise 4.4: Cost guard implementation

_(chưa làm)_

## Part 5: Scaling & Reliability

### Exercise 5.1-5.5: Implementation notes

_(chưa làm)_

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
