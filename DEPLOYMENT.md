# คู่มือการ Deploy Grader Application

## ตัวเลือกการ Deploy

### 1. Railway (แนะนำ - ง่ายที่สุด)

**ข้อดี:**
- ง่ายต่อการ setup
- รองรับ Docker
- มี database และ storage ให้
- ฟรีสำหรับการใช้งานเบื้องต้น

**วิธีการ:**
1. สร้างบัญชี Railway
2. ไปที่ Settings > Secrets ใน GitHub repository
3. เพิ่ม `RAILWAY_TOKEN` (หาได้จาก Railway dashboard)
4. เปิดใช้งาน workflow `deploy-railway.yml`

### 2. Heroku

**ข้อดี:**
- ใช้งานง่าย
- มี add-ons มากมาย
- รองรับ PostgreSQL

**ข้อเสีย:**
- ต้องจ่ายเงินสำหรับ production
- จำกัดการใช้งานฟรี

**วิธีการ:**
1. สร้างบัญชี Heroku
2. สร้าง app ใหม่
3. เพิ่ม secrets ใน GitHub:
   - `HEROKU_API_KEY`
   - `HEROKU_APP_NAME`
   - `HEROKU_EMAIL`
4. เปิดใช้งาน workflow `deploy-heroku.yml`

### 3. Docker + VPS/Cloud Provider

**ข้อดี:**
- ควบคุมได้เต็มที่
- ราคาถูก
- ใช้ได้กับ cloud provider ใดก็ได้

**ข้อเสีย:**
- ต้องจัดการ server เอง
- ซับซ้อนกว่า

**วิธีการ:**
1. สร้าง VPS (DigitalOcean, Linode, AWS EC2, etc.)
2. ติดตั้ง Docker
3. เพิ่ม secrets ใน GitHub:
   - `VPS_HOST`
   - `VPS_USERNAME`
   - `VPS_SSH_KEY`
   - `VPS_PORT`
4. เปิดใช้งาน workflow `deploy-vps.yml`

### 4. Docker Hub + Manual Deploy

**ข้อดี:**
- ใช้ Docker image ได้ทุกที่
- ควบคุมการ deploy ได้

**วิธีการ:**
1. สร้างบัญชี Docker Hub
2. เพิ่ม secrets ใน GitHub:
   - `DOCKER_USERNAME`
   - `DOCKER_PASSWORD`
3. เปิดใช้งาน workflow `deploy-docker.yml`
4. Deploy image ไปยัง server ที่ต้องการ

## การตั้งค่า Environment Variables

### สำหรับ Production
```bash
# Database (ถ้าใช้ PostgreSQL)
DATABASE_URL=postgresql://user:password@host:port/database

# Security
SECRET_KEY=your-secret-key-here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# File Storage
UPLOAD_DIR=/app/data
```

### สำหรับ Development
```bash
# ใช้ SQLite (default)
# ไม่ต้องตั้งค่าเพิ่มเติม
```

## การตั้งค่า Server (สำหรับ VPS)

### 1. ติดตั้ง Dependencies
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install docker.io docker-compose git

# CentOS/RHEL
sudo yum install docker git
sudo systemctl start docker
sudo systemctl enable docker
```

### 2. Clone Repository
```bash
git clone https://github.com/yourusername/grader.git
cd grader/grader
```

### 3. Build และ Run
```bash
# Build Docker image
docker build -t grader .

# Run container
docker run -d \
  --name grader-app \
  -p 8000:8000 \
  -v $(pwd)/data:/app/data \
  grader
```

### 4. ตั้งค่า Reverse Proxy (Nginx)
```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## การแก้ไขปัญหา

### 1. Build Error
- ตรวจสอบ Dockerfile
- ตรวจสอบ requirements.txt
- ตรวจสอบ Python version

### 2. Runtime Error
- ตรวจสอบ logs: `docker logs grader-app`
- ตรวจสอบ environment variables
- ตรวจสอบ file permissions

### 3. Database Error
- ตรวจสอบ database connection
- ตรวจสอบ migration
- ตรวจสอบ file permissions สำหรับ SQLite

## การ Backup

### 1. Database
```bash
# SQLite
cp grader.db grader_backup_$(date +%Y%m%d).db

# PostgreSQL
pg_dump $DATABASE_URL > backup_$(date +%Y%m%d).sql
```

### 2. Files
```bash
# Backup data directory
tar -czf data_backup_$(date +%Y%m%d).tar.gz data/
```

## การ Monitor

### 1. Health Check
```bash
curl http://localhost:8000/health
```

### 2. Logs
```bash
# Docker
docker logs grader-app -f

# System
journalctl -u grader -f
```

## การอัปเดต

### 1. Auto Deploy (GitHub Actions)
- Push code ไปยัง main branch
- GitHub Actions จะ deploy อัตโนมัติ

### 2. Manual Deploy
```bash
git pull origin main
docker-compose down
docker-compose up -d --build
```
