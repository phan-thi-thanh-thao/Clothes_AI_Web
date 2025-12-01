# 🛍️ Clothes AI - E-commerce với AI Image Search

Hệ thống bán quần áo trực tuyến tích hợp tìm kiếm bằng hình ảnh sử dụng AI (CLIP model).

## 🚀 Quick Start

### Option 1: Docker (Recommended - Chạy toàn bộ hệ thống)

```powershell
# Khởi động tất cả services (Backend NestJS + AI Backend + Frontend + Database)
docker-compose up -d --build

# Kiểm tra trạng thái
docker-compose ps

# Xem logs
docker-compose logs -f
```

**Đợi 10-15 phút cho lần build đầu tiên**, sau đó truy cập:
- Frontend: http://localhost:5173
- Backend API: http://localhost:3000/api
- AI Backend: http://localhost:5001/api

**Test AI Search:**
```powershell
.\test-ai-search.ps1
```

📖 Chi tiết: Xem [DOCKER_README.md](DOCKER_README.md)

### Option 2: Local Development

**Terminal 1 - Database:**
```powershell
docker-compose up postgres -d
```

**Terminal 2 - AI Backend:**
```powershell
cd backend_ai
pip install -r requirements.txt
python app.py
```

**Terminal 3 - Backend:**
```powershell
cd clothes-ai-backend
npm install
npx prisma generate
npx prisma migrate deploy
npm run start:dev
```

**Terminal 4 - Frontend:**
```powershell
cd Clothes_AI
npm install
npm run dev
```

## 🌐 Access

- **Frontend**: http://localhost:5173
- **API Docs**: http://localhost:3000/api/docs
- **Login**: admin@admin.com / password123

## 📁 Structure

```
Clothes_AI/
├── clothes-ai-backend/      # NestJS Backend (TypeScript)
├── backend_ai/              # Python AI Backend (Flask + CLIP)
├── Clothes_AI/              # React Frontend (Vite)
├── ohno.sql                 # Database schema (17 tables)
└── docker-compose.yml       # Docker configuration
```

## 🛠️ Tech Stack

- **Frontend**: React 19 + Vite + TailwindCSS
- **Backend**: NestJS + TypeScript + Prisma
- **AI**: Python + Flask + CLIP + YOLO
- **Database**: PostgreSQL + pgvector

## 📝 Environment Variables

Copy `.env.example` to `.env` and update:

```env
DATABASE_URL=postgresql://clothes_ai_user:clothes_ai_password@localhost:5432/clothes_ai
JWT_ACCESS_SECRET=your-secret-key
JWT_REFRESH_SECRET=your-refresh-key
```

## 🐛 Troubleshooting

```powershell
# Reset database
docker-compose down -v
docker-compose up postgres -d

# Rebuild backend
cd clothes-ai-backend
npm run build

# Check logs
docker-compose logs -f
```

## 📞 Support

- Check logs: `docker-compose logs -f`
- Rebuild: `docker-compose up --build`
- Reset: `docker-compose down -v`
"# Clothes_AI_Web" 
