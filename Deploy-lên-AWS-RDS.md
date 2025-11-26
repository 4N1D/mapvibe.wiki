🚀 Step-by-Step Deploy lên AWS RDS:
Bước 1: Tạo RDS Instance trên AWS Console

Vào: https://console.aws.amazon.com/rds

Click "Create database"
Chọn: - Engine: PostgreSQL - Version: 15 (hoặc mới nhất) - Template: Free tier (nếu dùng free) - DB instance identifier: mapvibe-db - Master username: postgres - Master password: (set password mạnh) - Public accessibility: Yes (để local có thể kết nối)
Click "Create database" (chờ ~5-10 phút)


Bước 2: Lấy RDS Endpoint
Khi tạo xong: Endpoint: mapvibe-db.c2qxkl5m1234.us-east-1.rds.amazonaws.com Port: 5432

Bước 3: Update .env file
DB_HOST=mapvibe-db.c2qxkl5m1234.us-east-1.rds.amazonaws.com DB_PORT=5432 DB_USER=postgres DB_PASSWORD=your_password_here DB_NAME=mapvibe_db

Bước 4: Chạy Migration
cd packages/database bun run migrate

Bước 5: Update codegen (tùy chọn)
Nếu cần update types: bun run codegen

🔒 Security Tips:


✅ Tạo Security Group - Chỉ cho phép inbound từ IP của bạn

✅ Disable public access - Khi deploy production (API server sẽ access)

✅ Use Secrets Manager - Store password an toàn


Bạn muốn tôi giúp setup RDS security group hoặc cách connect từ API server không? 🔐
