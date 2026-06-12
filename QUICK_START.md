# ⚡ Bắt Đầu Nhanh — Làm Quen Trong 5 Phút

> Vào thẳng lab mà không cần đọc hết mọi thứ trước

---

## 🎯 Mục tiêu

Deploy AI agent đầu tiên của bạn lên cloud trong dưới 30 phút.

---

## ✅ Kiểm tra prerequisites

Chạy các command này để xác nhận bạn đã sẵn sàng:

```bash
# Kiểm tra Python
python3 --version
# Cần là 3.11 hoặc cao hơn

# Kiểm tra Docker
docker --version
docker compose version

# Kiểm tra Git
git --version
```

Nếu command nào fail, hãy install tool còn thiếu trước.

---

## 🚀 Fast Track (30 phút)

### Step 1: Clone & Setup (2 phút)

```bash
# Đi tới project
cd day12_ha-tang-cloud_va_deployment

# Kiểm tra structure
ls
# Cần thấy: 01-localhost-vs-production, 02-docker, etc.
```

### Step 2: Run Basic Example (3 phút)

```bash
cd 01-localhost-vs-production/develop
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Trong terminal khác:
```bash
curl -X POST "http://localhost:8000/ask?question=Hello"
```

**Kỳ vọng:** Bạn nhận được response! 🎉

**Stop server:** Nhấn `Ctrl+C`

### Step 3: Docker Basics (5 phút)

```bash
# Build phải chạy từ project root, không chạy trong 02-docker/develop
# Nếu đang ở 02-docker/develop, command này sẽ đưa bạn về project root
cd ../..

# Build image
docker build -f 02-docker/develop/Dockerfile -t my-agent .

# Run container
docker run -p 8000:8000 my-agent
```

Test lại:
```bash
curl -X POST "http://localhost:8000/ask?question=What%20is%20Docker%3F"
```

**Kỳ vọng:** Cùng response, nhưng bây giờ chạy trong container! 🐳

**Stop:** `Ctrl+C` hoặc `docker stop <container-id>`

### Step 4: Deploy to Cloud (10 phút)

```bash
cd 03-cloud-deployment/railway

# Install Railway CLI vào user folder để tránh lỗi EACCES trên Ubuntu/Linux
mkdir -p ~/.npm-global
npm config set prefix ~/.npm-global
export PATH="$HOME/.npm-global/bin:$PATH"
npm i -g @railway/cli

# Login (mở browser)
railway login

# Initialize project
railway init

# Deploy!
railway up

# Lấy URL của bạn
railway domain
```

**Kỳ vọng:** Bạn nhận được một public URL như `https://your-agent.railway.app`

Test URL đó:
```bash
curl https://your-agent.railway.app/ask -X POST \
  -H "Content-Type: application/json" \
  -d '{"question": "Am I on the cloud?"}'
```

**Kỳ vọng:** Response từ cloud! 🌐

### Step 5: Add Security (10 phút)

```bash
cd ../../04-api-gateway/develop

# Set API key
export AGENT_API_KEY="my-secret-key"

# Run
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Test khi không có key (phải fail):
```bash
curl -X POST "http://localhost:8000/ask?question=Hello"
# Expected: 401 Unauthorized
```

Test khi có key (phải chạy được):
```bash
curl -X POST "http://localhost:8000/ask?question=Hello" \
  -H "X-API-Key: my-secret-key"
# Expected: 200 OK
```

---

## 🎓 Bạn vừa làm gì

1. ✅ Chạy một AI agent local
2. ✅ Containerize bằng Docker
3. ✅ Deploy lên cloud
4. ✅ Thêm API key authentication

**Chúc mừng!** Bạn đã hoàn thành phần basics. 🎉

---

## 📚 Bước tiếp theo

Bây giờ bạn đã thấy hệ thống chạy được, hãy đi sâu hơn:

### Option A: Theo Full Lab (Recommended)

Đọc [CODE_LAB.md](CODE_LAB.md) để xem giải thích chi tiết và exercises.

**Thời gian:** 3-4 giờ

**Kết quả:** Hiểu sâu + kỹ năng production-ready

### Option B: Nhảy thẳng tới Final Project

Đi thẳng tới Part 6 và build from scratch.

```bash
cd 06-lab-complete
cat README.md
```

**Thời gian:** 1-2 giờ

**Kết quả:** Production agent chạy được

### Option C: Explore Examples

Duyệt qua các folder `develop/` và `production/` trong từng section.

**Thời gian:** 1 giờ

**Kết quả:** Thấy các pattern và approach khác nhau

---

## 🆘 Bị kẹt?

### Lỗi thường gặp

**"Port already in use"**
```bash
# Kill process on port 8000
lsof -ti:8000 | xargs kill -9
```

**"Docker daemon not running"**
```bash
# macOS: Open Docker Desktop app
# Linux: sudo systemctl start docker
```

**"railway: command not found"**
```bash
# Install Railway CLI
mkdir -p ~/.npm-global
npm config set prefix ~/.npm-global
export PATH="$HOME/.npm-global/bin:$PATH"
npm i -g @railway/cli

# Or with Homebrew (macOS)
brew install railway
```

**"EACCES: permission denied" khi `npm i -g`**
```bash
# npm global đang trỏ tới /usr/local nhưng user hiện tại không có quyền ghi
# Cài global packages vào folder của user:
mkdir -p ~/.npm-global
npm config set prefix ~/.npm-global
export PATH="$HOME/.npm-global/bin:$PATH"
npm i -g @railway/cli

# Để PATH còn hiệu lực ở terminal mới:
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

**"Module not found"**
```bash
# Tạo và activate virtual environment trước
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies vào .venv
python -m pip install -r requirements.txt
```

**"externally-managed-environment" hoặc PEP 668**
```bash
# Đừng install trực tiếp vào system Python trên Ubuntu/Debian mới
# Hãy dùng virtual environment:
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### Cần trợ giúp

1. Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
2. Search error message trên Google
3. Hỏi instructor hoặc classmates
4. Check [QUICK_REFERENCE.md](QUICK_REFERENCE.md) để xem commands

---

## 📖 Documentation Map

```
BẮT ĐẦU Ở ĐÂY
    ↓
QUICK_START.md (bạn đang ở đây)
    ↓
    ├─→ Muốn full tutorial? → CODE_LAB.md
    ├─→ Cần commands? → QUICK_REFERENCE.md
    ├─→ Gặp error? → TROUBLESHOOTING.md
    └─→ Cần motivation? → LEARNING_PATH.md
```

---

## 💡 Pro Tips

### Tip 1: Dùng nhiều Terminal

```
Terminal 1: Run server
Terminal 2: Test with curl
Terminal 3: Xem logs
```

### Tip 2: Luôn mở Docker Desktop

Docker commands sẽ không chạy nếu Docker Desktop đang đóng.

### Tip 3: Lưu lại commands của bạn

Tạo file `commands.sh` chứa các command bạn dùng thường xuyên:

```bash
#!/bin/bash
# Commands hữu ích của tôi

# Build and run
alias build="docker build -t my-agent ."
alias run="docker run -p 8000:8000 my-agent"

# Test
alias test="curl http://localhost:8000/health"
```

### Tip 4: Dùng .env files

Thay vì export variables:
```bash
export API_KEY=secret
export PORT=8000
```

Tạo file `.env`:
```
API_KEY=secret
PORT=8000
```

Sau đó load file:
```bash
source .env
# or
export $(cat .env | xargs)
```

---

## 🎯 Success Checklist

Sau Quick Start, bạn nên có thể:

- [ ] Run Python app local
- [ ] Build Docker image
- [ ] Run Docker container
- [ ] Deploy to Railway
- [ ] Access public URL
- [ ] Add API authentication
- [ ] Test with curl

Nếu bạn đã tick hết các box, bạn đã sẵn sàng cho full lab! 🚀

---

## 🏃 Speed Run Challenge

Bạn nghĩ mình nhanh? Thử challenge này:

**Challenge:** Deploy một secured agent lên cloud trong 15 phút.

**Luật:**
1. Bắt đầu from scratch
2. Phải có Docker
3. Phải có authentication
4. Phải có public URL
5. Phải chạy được khi test

**Bảng xếp hạng:**
- 🥇 < 10 phút: Deployment Master
- 🥈 10-15 phút: Speed Demon
- 🥉 15-20 phút: Quick Learner
- 📚 > 20 phút: Tiếp tục luyện tập!

---

## 🎓 Learning Modes

Chọn style của bạn:

### 🐢 Turtle Mode (Recommended cho beginners)
- Đọc kỹ mọi thứ
- Làm tất cả exercises
- Hiểu trước khi chuyển tiếp
- **Time:** 4 giờ
- **Retention:** Cao

### 🐇 Rabbit Mode (Dành cho experienced developers)
- Đọc lướt documentation
- Run examples
- Nhảy tới final project
- **Time:** 1.5 giờ
- **Retention:** Trung bình

### 🚀 Rocket Mode (Dành cho experts)
- Chỉ đọc requirements
- Build from scratch
- Reference docs khi bị kẹt
- **Time:** 1 giờ
- **Retention:** Cao (nếu bạn thành công)

---

## 📊 Progress Tracking

Đánh dấu progress của bạn:

```
Day 12 Lab Progress
═══════════════════

Quick Start
├─ [✓] Run local agent
├─ [✓] Docker basics
├─ [✓] Deploy to cloud
└─ [✓] Add security

Full Lab
├─ [ ] Part 1: Localhost vs Production
├─ [ ] Part 2: Docker
├─ [ ] Part 3: Cloud Deployment
├─ [ ] Part 4: API Security
├─ [ ] Part 5: Scaling & Reliability
└─ [ ] Part 6: Final Project

Status: 4/10 complete (40%)
```

---

## 🎉 Celebrate Small Wins

- ✅ First successful curl? → Bạn là tester rồi!
- ✅ First Docker build? → Bạn đã biết containerize!
- ✅ First deployment? → Bạn là cloud engineer rồi!
- ✅ First secured API? → Bạn là security expert!

Mỗi bước đều đáng giá. Tiếp tục nhé! 💪

---

## 🔗 Quick Links

- **Full Lab:** [CODE_LAB.md](CODE_LAB.md)
- **Commands:** [QUICK_REFERENCE.md](QUICK_REFERENCE.md)
- **Errors:** [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
- **Motivation:** [LEARNING_PATH.md](LEARNING_PATH.md)
- **Grading:** [INSTRUCTOR_GUIDE.md](INSTRUCTOR_GUIDE.md) (cho instructors)

---

**Sẵn sàng đi tiếp? Mở [CODE_LAB.md](CODE_LAB.md) và đi sâu hơn! 🏊**
