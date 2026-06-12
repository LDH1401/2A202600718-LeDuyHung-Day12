# Solution - Day 12 Code Lab Parts 1-5

> File này trả lời các bài trong `CODE_LAB.md` từ Part 1 đến Part 5, dựa trên code hiện tại trong repo.

---

## Part 1: Localhost vs Production

### Exercise 1.1: Anti-patterns trong `01-localhost-vs-production/develop/app.py`

1. Hardcoded secrets:
   `OPENAI_API_KEY` và `DATABASE_URL` được ghi trực tiếp trong source code.
2. Không có config management:
   `DEBUG`, `MAX_TOKENS`, `host`, `port` đều hardcode, không đọc từ environment variables.
3. Log không an toàn:
   App dùng `print()` và còn in cả `OPENAI_API_KEY` ra console.
4. Không có health check:
   Không có `/health`, nên cloud platform không biết app còn sống hay cần restart.
5. Bind vào `localhost`:
   `host="localhost"` chỉ phù hợp local, không phù hợp container/cloud.
6. Port cố định:
   `port=8000` không đọc từ `PORT`, trong khi Railway/Render thường inject port qua env var.
7. Debug reload bật cứng:
   `reload=True` phù hợp development nhưng không nên dùng production.
8. Không có graceful shutdown:
   App không quản lý startup/shutdown lifecycle, không cleanup khi nhận `SIGTERM`.

### Exercise 1.2: Chạy basic version

Command đúng trên Ubuntu/Python 3.12:

```bash
cd 01-localhost-vs-production/develop
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Test:

```bash
curl -X POST "http://localhost:8000/ask?question=hello"
```

Quan sát:

- App chạy được và trả mock response.
- Nhưng app chưa production-ready vì secret bị hardcode, log lộ secret, không có health check, không đọc config từ env vars, và chỉ bind local.

### Exercise 1.3: So sánh basic với production

| Feature | Basic / Develop | Advanced / Production | Tại sao quan trọng? |
|---------|------------------|-----------------------|---------------------|
| Config | Hardcode trong `app.py` | Đọc từ env vars qua `config.py` | Dễ đổi cấu hình giữa local, staging, production mà không sửa code. |
| Secrets | Secret nằm trong code | Secret đọc từ env vars, `.env.example` chỉ là template | Tránh lộ key khi push GitHub hoặc khi xem cloud logs. |
| Port | Cố định `8000` | Đọc từ `PORT` env var | Cloud platform thường cấp port động. |
| Host | `localhost` | `0.0.0.0` | Container/cloud cần nhận traffic từ bên ngoài process. |
| Health check | Không có | Có `GET /health` | Platform/monitoring biết app còn sống hay không. |
| Readiness | Không có | Có `GET /ready` | Load balancer chỉ route traffic khi app đã sẵn sàng. |
| Logging | `print()` text thường, có log secret | Structured JSON logging, không log secret | Dễ parse/search logs và an toàn hơn. |
| Input | Query parameter `question` | JSON body `{"question": "..."}` | JSON body phù hợp production API và dễ mở rộng schema. |
| Error handling | Thiếu validation rõ ràng | Trả `422` khi thiếu `question` | Client nhận lỗi rõ ràng, dễ debug. |
| Shutdown | Đột ngột | FastAPI lifespan + `SIGTERM` handler | Giảm rủi ro mất request khi restart/deploy. |
| CORS | Không cấu hình | Cấu hình qua `ALLOWED_ORIGINS` | Kiểm soát frontend nào được gọi API. |

### Checkpoint 1

- [x] Hiểu tại sao hardcode secrets là nguy hiểm.
- [x] Biết cách dùng environment variables.
- [x] Hiểu vai trò của health check endpoint.
- [x] Biết graceful shutdown là gì.

---

## Part 2: Docker Containerization

### Exercise 2.1: Dockerfile cơ bản

File: `02-docker/develop/Dockerfile`

1. Base image là gì?

   Base image là:

   ```dockerfile
   FROM python:3.11
   ```

   Đây là Python distribution đầy đủ, khá lớn, phù hợp học Docker cơ bản nhưng image size cao.

2. Working directory là gì?

   ```dockerfile
   WORKDIR /app
   ```

   Code và dependencies trong container được đặt/chạy tại `/app`.

3. Tại sao `COPY requirements.txt` trước?

   Để tận dụng Docker layer cache. Nếu chỉ sửa `app.py` mà `requirements.txt` không đổi, Docker có thể reuse layer `pip install`, build nhanh hơn.

4. `CMD` vs `ENTRYPOINT` khác nhau thế nào?

   - `CMD`: command mặc định khi container start, dễ override bằng command sau image name.
   - `ENTRYPOINT`: command chính cố định hơn, thường dùng khi image giống executable.
   - Trong lab dùng:

     ```dockerfile
     CMD ["python", "app.py"]
     ```

     nghĩa là container mặc định chạy `python app.py`.

### Exercise 2.2: Build và run basic container

Vì Dockerfile copy path dạng `02-docker/develop/...`, build phải chạy từ project root:

```bash
cd /media/le-duy-hung/code/lab12/batch02-day12_cloud_infras_and_deployment
docker build -f 02-docker/develop/Dockerfile -t my-agent:develop .
docker run -p 8000:8000 my-agent:develop
```

Code hiện tại của `02-docker/develop/app.py` nhận `question` qua query parameter, nên test đúng là:

```bash
curl -X POST "http://localhost:8000/ask?question=What%20is%20Docker%3F"
```

Image size quan sát được trên máy hiện tại:

```text
my-agent:latest 1.15GB
```

Lý do image lớn: dùng base image `python:3.11` full, không phải `python:3.11-slim`, và single-stage build giữ lại toàn bộ runtime lớn.

### Exercise 2.3: Multi-stage build

File: `02-docker/production/Dockerfile`

Stage 1 - `builder`:

- Dùng `python:3.11-slim AS builder`.
- Cài build tools như `gcc`, `libpq-dev`.
- Cài Python dependencies bằng:

  ```dockerfile
  RUN pip install --no-cache-dir --user -r requirements.txt
  ```

- Dependencies được đặt trong `/root/.local` để copy sang runtime stage.

Stage 2 - `runtime`:

- Dùng `python:3.11-slim AS runtime`.
- Tạo non-root user `appuser`.
- Copy dependencies từ builder:

  ```dockerfile
  COPY --from=builder /root/.local /home/appuser/.local
  ```

- Copy source code và `utils/mock_llm.py`.
- Chạy bằng non-root user.
- Có Docker `HEALTHCHECK`.
- Start bằng `uvicorn`.

Tại sao image nhỏ hơn?

- Runtime stage không giữ lại build tools như `gcc`.
- Không giữ apt cache và build artifacts.
- Dùng `python:3.11-slim` thay vì `python:3.11` full.
- Chỉ copy đúng dependencies và code cần chạy.

Build command đúng từ project root:

```bash
docker build -f 02-docker/production/Dockerfile -t my-agent:advanced .
docker images | grep my-agent
```

### Exercise 2.4: Docker Compose stack

File: `02-docker/production/docker-compose.yml`

Services được start:

1. `agent`
   FastAPI AI agent, chạy app production.
2. `redis`
   Cache/session/rate limiting store.
3. `qdrant`
   Vector database cho RAG.
4. `nginx`
   Reverse proxy và load balancer, expose cổng `80` và `443`.

Architecture diagram:

```text
Client
  |
  v
Nginx :80/:443
  |
  v
Agent :8000
  |\
  | \__ Redis :6379
  |
  \____ Qdrant :6333
```

Communication:

- Client chỉ gọi Nginx.
- Nginx proxy request tới `agent:8000`.
- Agent dùng Redis qua `redis://redis:6379/0`.
- Agent dùng Qdrant qua `http://qdrant:6333`.
- Các service nằm trong internal Docker network, không expose trực tiếp ra ngoài trừ Nginx.

Nginx config có thêm:

- Round-robin upstream tới `agent:8000`.
- Rate limiting `10r/s` theo IP.
- Security headers.
- `/health` không bị rate limit.

Test:

```bash
curl http://localhost/health
curl http://localhost/ask -X POST \
  -H "Content-Type: application/json" \
  -d '{"question": "Explain microservices"}'
```

### Checkpoint 2

- [x] Hiểu cấu trúc Dockerfile.
- [x] Biết lợi ích của multi-stage builds.
- [x] Hiểu Docker Compose orchestration.
- [x] Biết cách debug container bằng `docker logs`, `docker exec`, `docker inspect`.

---

## Part 3: Cloud Deployment

### Exercise 3.1: Railway deployment

Folder: `03-cloud-deployment/railway`

Cài Railway CLI trên Ubuntu/Linux không dùng `sudo`:

```bash
mkdir -p ~/.npm-global
npm config set prefix ~/.npm-global
export PATH="$HOME/.npm-global/bin:$PATH"
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bashrc
npm i -g @railway/cli
```

Deploy:

```bash
cd 03-cloud-deployment/railway
railway login
railway init
railway variables set PORT=8000
railway variables set AGENT_API_KEY=my-secret-key
railway up
railway domain
```

Public URL được dùng trong lab:

```text
https://lab12-production-bc24.up.railway.app
```

Test command:

```bash
curl https://lab12-production-bc24.up.railway.app/health

curl https://lab12-production-bc24.up.railway.app/ask -X POST \
  -H "Content-Type: application/json" \
  -d '{"question": "Am I on the cloud?"}'
```

Kết quả kiểm tra hiện tại:

```text
HTTP/2 404
{"status":"error","code":404,"message":"Application not found", ...}
```

Kết luận: command test đúng, nhưng domain Railway hiện tại đang không trỏ tới app đang chạy hoặc app/deployment đã bị xóa/tắt. Cần chạy lại `railway up` và lấy lại domain bằng `railway domain` trước khi nộp.

### Exercise 3.2: So sánh `render.yaml` với `railway.toml`

| Tiêu chí | Railway `railway.toml` | Render `render.yaml` |
|----------|-------------------------|-----------------------|
| Mục tiêu | Config deploy cho Railway service | Blueprint Infrastructure as Code cho Render |
| Build | `builder = "NIXPACKS"` auto-detect Python | `buildCommand: pip install -r requirements.txt` |
| Start command | `uvicorn app:app --host 0.0.0.0 --port $PORT` | Cũng dùng `uvicorn app:app --host 0.0.0.0 --port $PORT` |
| Health check | `healthcheckPath = "/health"` | `healthCheckPath: /health` |
| Restart | Có `restartPolicyType = "ON_FAILURE"` | Render tự quản lý web service lifecycle |
| Env vars | Set qua Railway Dashboard/CLI | Khai báo trong `envVars`, secret có thể `sync: false` hoặc `generateValue` |
| Extra services | Không khai báo Redis trong file này | Có khai báo Redis service `agent-cache` |
| Region/plan | Không ghi rõ trong file | Có `region: singapore`, `plan: free` |
| Auto deploy | Phụ thuộc Railway project settings | Có `autoDeploy: true` |

Kết luận:

- Railway config ngắn hơn, phù hợp deploy nhanh MVP.
- Render blueprint mô tả nhiều infrastructure hơn, gồm cả web service và Redis.

### Exercise 3.3: GCP Cloud Run CI/CD

File `cloudbuild.yaml` mô tả pipeline:

1. `test`
   Dùng `python:3.11-slim`, cài requirements và chạy `pytest`.
2. `build`
   Build Docker image với tag `$COMMIT_SHA` và `latest`.
3. `push`
   Push image lên `gcr.io/$PROJECT_ID/ai-agent`.
4. `deploy`
   Deploy image lên Cloud Run bằng `gcloud run deploy`.

File `service.yaml` mô tả Cloud Run service:

- Public ingress.
- Min scale `1`, max scale `10`.
- Concurrency `80`.
- Timeout `60s`.
- CPU/memory limits.
- Env vars và secrets từ Secret Manager.
- `livenessProbe` trỏ `/health`.
- `startupProbe` trỏ `/ready`.

### Checkpoint 3

- [x] Biết flow deploy Railway.
- [x] Biết public URL cần test bằng `/health` và `/ask`.
- [x] Hiểu cách set environment variables trên cloud.
- [x] Biết Railway/Render/Cloud Run khác nhau ở mức config và automation.

---

## Part 4: API Security

### Exercise 4.1: API Key authentication

File: `04-api-gateway/develop/app.py`

API key được check ở đâu?

- Header được định nghĩa tại:

  ```python
  api_key_header = APIKeyHeader(name="X-API-Key", auto_error=False)
  ```

- Logic check nằm trong dependency:

  ```python
  def verify_api_key(api_key: str = Security(api_key_header)) -> str:
  ```

- Endpoint `/ask` bắt buộc gọi dependency:

  ```python
  _key: str = Depends(verify_api_key)
  ```

Điều gì xảy ra nếu sai key?

- Không có key: trả `401 Missing API key`.
- Sai key: trả `403 Invalid API key`.
- Đúng key: endpoint `/ask` xử lý request.

Làm sao rotate key?

1. Đổi env var `AGENT_API_KEY`.
2. Restart/redeploy service.
3. Cập nhật key mới cho client.
4. Không hardcode key vào source code.

Command test đúng với code hiện tại:

```bash
cd 04-api-gateway/develop
AGENT_API_KEY=my-secret-key python app.py

# Không có key -> 401
curl -X POST "http://localhost:8000/ask?question=Hello"

# Có key -> 200
curl -X POST "http://localhost:8000/ask?question=Hello" \
  -H "X-API-Key: my-secret-key"
```

### Exercise 4.2: JWT authentication

Files:

- `04-api-gateway/production/auth.py`
- `04-api-gateway/production/app.py`

JWT flow:

1. User gửi username/password tới `/auth/token`.
2. Server gọi `authenticate_user`.
3. Nếu hợp lệ, server tạo JWT bằng `create_token`.
4. Client gửi token trong header:

   ```text
   Authorization: Bearer <token>
   ```

5. Endpoint protected gọi `verify_token`.
6. Server decode JWT, lấy `username` và `role`.

Demo users trong code hiện tại:

```text
student / demo123  -> role user
teacher / teach456 -> role admin
```

Lấy token:

```bash
cd 04-api-gateway/production
python app.py

curl http://localhost:8000/auth/token -X POST \
  -H "Content-Type: application/json" \
  -d '{"username": "student", "password": "demo123"}'
```

Dùng token:

```bash
TOKEN="<access_token>"

curl http://localhost:8000/ask -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"question": "Explain JWT"}'
```

Lỗi auth:

- Thiếu token: `401 Authentication required`.
- Token expired: `401 Token expired`.
- Token invalid: `403 Invalid token`.

### Exercise 4.3: Rate limiting

File: `04-api-gateway/production/rate_limiter.py`

Algorithm:

- Sliding Window Counter.
- Mỗi user có một `deque` chứa timestamp request.
- Mỗi lần check sẽ xóa timestamp cũ nằm ngoài window.
- Nếu số request còn trong window vượt limit thì trả `429`.

Limit:

```python
rate_limiter_user = RateLimiter(max_requests=10, window_seconds=60)
rate_limiter_admin = RateLimiter(max_requests=100, window_seconds=60)
```

Nghĩa là:

- User thường: 10 requests/phút.
- Admin: 100 requests/phút.

Bypass hoặc tăng limit cho admin:

- Không bypass hoàn toàn, nhưng admin dùng limiter riêng có limit cao hơn.
- Role được lấy từ JWT:

  ```python
  limiter = rate_limiter_admin if role == "admin" else rate_limiter_user
  ```

Khi hit limit:

- HTTP status: `429 Too Many Requests`.
- Response có `limit`, `window_seconds`, `retry_after_seconds`.
- Header có `Retry-After`, `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`.

Test:

```bash
for i in {1..20}; do
  curl http://localhost:8000/ask -X POST \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"question": "Test '"$i"'"}'
  echo ""
done
```

### Exercise 4.4: Cost guard

File hiện tại: `04-api-gateway/production/cost_guard.py`

Implementation hiện tại dùng in-memory demo:

- Budget per user: `$1/ngày`.
- Global budget: `$10/ngày`.
- Warning khi user dùng `80%` budget.
- Tính cost dựa trên input/output token estimate.
- Vượt user budget: trả `402 Payment Required`.
- Vượt global budget: trả `503 Service temporarily unavailable`.

Các function chính:

- `check_budget(user_id)`: kiểm tra trước khi gọi LLM.
- `record_usage(user_id, input_tokens, output_tokens)`: ghi nhận usage sau khi gọi LLM.
- `get_usage(user_id)`: xem usage hiện tại.

Redis-based solution theo yêu cầu codelab:

```python
import redis
from datetime import datetime

r = redis.Redis()

def check_budget(user_id: str, estimated_cost: float) -> bool:
    month_key = datetime.now().strftime("%Y-%m")
    key = f"budget:{user_id}:{month_key}"

    current = float(r.get(key) or 0)
    if current + estimated_cost > 10:
        return False

    r.incrbyfloat(key, estimated_cost)
    r.expire(key, 32 * 24 * 3600)
    return True
```

Giải thích:

- Key theo user + tháng nên budget reset theo tháng.
- `incrbyfloat` update spending atomic hơn so với get rồi set.
- `expire` đảm bảo data cũ tự hết hạn.
- Production nên dùng Redis/DB thay vì in-memory để scale nhiều instances.

### Checkpoint 4

- [x] Hiểu API key authentication.
- [x] Hiểu JWT flow.
- [x] Hiểu sliding window rate limiting.
- [x] Hiểu cost guard và vì sao production nên lưu usage trong Redis/DB.

---

## Part 5: Scaling & Reliability

### Exercise 5.1: Health checks

File: `05-scaling-reliability/develop/app.py`

Endpoint `/health`:

- Là liveness probe.
- Trả status tổng thể, uptime, version, environment, timestamp.
- Có check memory nếu package `psutil` có sẵn.
- Nếu process còn sống và dependency cơ bản ổn, trả status `ok`.

Ví dụ response:

```json
{
  "status": "ok",
  "uptime_seconds": 12.3,
  "version": "1.0.0",
  "environment": "development",
  "timestamp": "...",
  "checks": {
    "memory": {
      "status": "ok"
    }
  }
}
```

Endpoint `/ready`:

- Là readiness probe.
- Nếu app chưa ready hoặc đang shutdown thì trả `503`.
- Nếu sẵn sàng nhận traffic thì trả:

```json
{
  "ready": true,
  "in_flight_requests": 0
}
```

Ý nghĩa:

- `/health`: container còn sống không?
- `/ready`: instance có nên nhận request mới không?

### Exercise 5.2: Graceful shutdown

File: `05-scaling-reliability/develop/app.py`

Implementation hiện tại:

1. Dùng FastAPI lifespan để quản lý startup/shutdown.
2. Startup:
   - Load model/dependencies giả lập.
   - Set `_is_ready = True`.
3. Middleware `track_requests` đếm `_in_flight_requests`.
4. Shutdown:
   - Set `_is_ready = False`.
   - Chờ request đang xử lý hoàn thành tối đa 30 giây.
5. Signal handler:
   - Catch `SIGTERM` và `SIGINT`.
   - Log signal, để Uvicorn xử lý graceful shutdown.
6. Uvicorn config:

   ```python
   timeout_graceful_shutdown=30
   ```

Test:

```bash
python app.py &
PID=$!

curl -X POST "http://localhost:8000/ask?question=Long%20task" &
kill -TERM $PID
```

Kỳ vọng:

- App ngừng nhận request mới.
- Request đang chạy được hoàn thành nếu còn trong timeout.
- Log có graceful shutdown message.

### Exercise 5.3: Stateless design

File: `05-scaling-reliability/production/app.py`

Anti-pattern:

```python
conversation_history = {}
```

Vấn đề:

- Khi scale nhiều instances, mỗi instance có memory riêng.
- Request 1 vào instance A, request 2 vào instance B thì instance B không thấy history.

Implementation đúng trong repo:

- Session state được lưu qua Redis nếu Redis available.
- Nếu Redis không available thì fallback in-memory chỉ để demo, không scalable.

Các function chính:

```python
save_session(session_id, data, ttl_seconds=3600)
load_session(session_id)
append_to_history(session_id, role, content)
```

Behavior:

- Session có TTL 3600 giây.
- Conversation history giữ tối đa 20 messages.
- Mỗi response trả `served_by` để thấy request được xử lý bởi instance nào.
- Endpoint `/chat/{session_id}/history` đọc lại history từ shared store.

### Exercise 5.4: Load balancing

Files:

- `05-scaling-reliability/production/docker-compose.yml`
- `05-scaling-reliability/production/nginx.conf`

Architecture:

```text
Client
  |
  v
Nginx :8080
  |
  v
Agent replicas :8000
  |
  v
Redis :6379
```

Services:

1. `agent`
   FastAPI app, scale lên nhiều replicas.
2. `redis`
   Shared state/session store.
3. `nginx`
   Load balancer, expose `8080:80`.

Nginx:

- Upstream `agent_cluster`.
- Docker DNS `agent` round-robin tới các containers agent.
- `proxy_next_upstream` chuyển request sang instance khác nếu lỗi/timeout/503.
- Header `X-Served-By` giúp quan sát upstream.

Command:

```bash
cd 05-scaling-reliability/production
docker compose up --scale agent=3
```

Test:

```bash
for i in {1..10}; do
  curl http://localhost:8080/chat -X POST \
    -H "Content-Type: application/json" \
    -d '{"question": "Request '"$i"'"}'
  echo ""
done

docker compose logs agent
```

### Exercise 5.5: Test stateless

File: `05-scaling-reliability/production/test_stateless.py`

Script làm gì?

1. Gửi request đầu tiên tới `/chat` để tạo `session_id`.
2. Gửi tiếp 4 requests với cùng `session_id`.
3. In `served_by` để xem request có thể đi qua nhiều instances.
4. Gọi `/chat/{session_id}/history`.
5. Kiểm tra history vẫn còn đầy đủ.

Command:

```bash
cd 05-scaling-reliability/production
python test_stateless.py
```

Kỳ vọng:

- Nếu stack scale nhiều agents, `instances_seen` có thể có nhiều instance.
- History có đủ user/assistant messages.
- Session không mất dù request được serve bởi instance khác, vì state nằm trong Redis.

### Checkpoint 5

- [x] Hiểu health và readiness checks.
- [x] Hiểu graceful shutdown.
- [x] Hiểu stateless design với Redis.
- [x] Hiểu load balancing với Nginx.
- [x] Hiểu cách test stateless behavior.

---

## Tổng Kết Parts 1-5

| Part | Chủ đề | Kết quả |
|------|--------|---------|
| 1 | Localhost vs Production | Nhận diện anti-patterns và so sánh 12-factor app |
| 2 | Docker | Hiểu Dockerfile, multi-stage, Docker Compose |
| 3 | Cloud Deployment | Biết deploy Railway/Render/Cloud Run và test public URL |
| 4 | API Security | Hiểu API key, JWT, rate limiting, cost guard |
| 5 | Scaling & Reliability | Hiểu health checks, graceful shutdown, stateless Redis, Nginx load balancing |

