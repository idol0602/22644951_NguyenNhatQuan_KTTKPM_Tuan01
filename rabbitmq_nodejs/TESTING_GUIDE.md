# Hướng Dẫn Test RabbitMQ NodeJS Project

**Sinh viên:** Nguyễn Nhất Quân  
**MSSV:** 22644951  
**Môn học:** Kiến Trúc & Thiết Kế Phần Mềm - Lab 01

---

## 📋 Mục Lục

1. [Chuẩn Bị Môi Trường](#1-chuẩn-bị-môi-trường)
2. [Khởi Động Hệ Thống](#2-khởi-động-hệ-thống)
3. [Test Cases Cơ Bản (Basic Producer/Consumer)](#3-test-cases-cơ-bản)
4. [Test Cases Dead Letter Queue (DLQ)](#4-test-cases-dead-letter-queue)
5. [Test Cases Nâng Cao](#5-test-cases-nâng-cao)
6. [Xử Lý Lỗi Thường Gặp](#6-xử-lý-lỗi-thường-gặp)

---

## 1. Chuẩn Bị Môi Trường

### Yêu cầu hệ thống
- Docker Desktop đã được cài đặt và đang chạy
- Git Bash hoặc PowerShell
- Công cụ test API: curl, Postman, hoặc Insomnia

### Kiểm tra Docker
```powershell
docker --version
docker-compose --version
```

---

## 2. Khởi Động Hệ Thống

### Bước 1: Di chuyển đến thư mục project
```powershell
cd "c:\Users\Admin\Desktop\Lab_Kiến Trúc\Tuan1\NguyenNhatQuan_22644951_Lab01_KTTKPM\rabbitmq_nodejs"
```

### Bước 2: Build và chạy các containers
```powershell
docker-compose up --build
```

### Bước 3: Kiểm tra các containers đang chạy
```powershell
docker ps
```

**Kết quả mong đợi:** 3 containers đang chạy:
- `rabbitmq` (ports: 5672, 15672)
- `producer` (port: 3000)
- `consumer`

### Bước 4: Truy cập RabbitMQ Management Console
- URL: http://localhost:15672
- Username: `user`
- Password: `password`

---

## 3. Test Cases Cơ Bản

### TC-01: Gửi message thành công

**Mô tả:** Gửi một message hợp lệ qua Producer API

**Thực hiện:**
```powershell
curl -X POST http://localhost:3000/send `
  -H "Content-Type: application/json" `
  -d '{\"message\":\"Order #1001 created\"}'
```

**Hoặc với Git Bash:**
```bash
curl -X POST http://localhost:3000/send \
  -H "Content-Type: application/json" \
  -d '{"message":"Order #1001 created"}'
```

**Kết quả mong đợi:**
```json
{
  "status": "sent",
  "dataSent": {
    "message": "Order #1001 created",
    "timestamp": "2026-01-24T13:00:00.000Z"
  }
}
```

**Kiểm tra logs Consumer:**
```powershell
docker logs consumer
```

**Log mong đợi:**
```
Processing: {"message":"Order #1001 created","timestamp":"..."}
```

---

### TC-02: Gửi message không có trường message

**Mô tả:** Gửi request thiếu trường `message` bắt buộc

**Thực hiện:**
```powershell
curl -X POST http://localhost:3000/send `
  -H "Content-Type: application/json" `
  -d '{\"orderId\":\"ORD-001\"}'
```

**Kết quả mong đợi:**
- HTTP Status: `400 Bad Request`
```json
{
  "error": "message is required"
}
```

---

### TC-03: Gửi request với body rỗng

**Mô tả:** Gửi request không có body

**Thực hiện:**
```powershell
curl -X POST http://localhost:3000/send `
  -H "Content-Type: application/json" `
  -d '{}'
```

**Kết quả mong đợi:**
- HTTP Status: `400 Bad Request`
```json
{
  "error": "message is required"
}
```

---

### TC-04: Gửi nhiều messages liên tiếp

**Mô tả:** Kiểm tra khả năng xử lý nhiều message

**Thực hiện:**
```powershell
for ($i = 1; $i -le 5; $i++) {
  curl -X POST http://localhost:3000/send `
    -H "Content-Type: application/json" `
    -d "{`\"message`\":`\"Order #$i sent`\"}"
  Start-Sleep -Milliseconds 100
}
```

**Kết quả mong đợi:**
- Tất cả 5 requests đều trả về status "sent"
- Consumer logs hiển thị 5 messages được xử lý tuần tự

---

### TC-05: Kiểm tra message persistence

**Mô tả:** Đảm bảo message không bị mất khi RabbitMQ restart

**Các bước:**

1. **Gửi message:**
```powershell
curl -X POST http://localhost:3000/send `
  -H "Content-Type: application/json" `
  -d '{\"message\":\"Persistent message test\"}'
```

2. **Dừng consumer:**
```powershell
docker stop consumer
```

3. **Gửi thêm message:**
```powershell
curl -X POST http://localhost:3000/send `
  -H "Content-Type: application/json" `
  -d '{\"message\":\"Message during consumer down\"}'
```

4. **Kiểm tra queue trong RabbitMQ Management:**
- Truy cập http://localhost:15672
- Vào tab Queues → `order_queue`
- Xác nhận có message đang chờ

5. **Khởi động lại consumer:**
```powershell
docker start consumer
```

6. **Kiểm tra logs:**
```powershell
docker logs consumer --tail 20
```

**Kết quả mong đợi:** Message được xử lý sau khi consumer khởi động lại

---

## 4. Test Cases Dead Letter Queue

> **Lưu ý:** Để test DLQ, cần sử dụng `producer_dlq.js` và `consumer_dlq.js`

### Cấu hình để sử dụng DLQ

Sửa `Dockerfile` trong thư mục `producer`:
```dockerfile
CMD ["node", "producer_dlq.js"]
```

Sửa `Dockerfile` trong thư mục `consumer`:
```dockerfile
CMD ["node", "consumer_dlq.js"]  
```

Rebuild containers:
```powershell
docker-compose down
docker-compose up --build
```

---

### TC-06: Message thành công với DLQ enabled

**Mô tả:** Gửi message hợp lệ với đầy đủ orderId

**Thực hiện:**
```powershell
curl -X POST http://localhost:3000/send `
  -H "Content-Type: application/json" `
  -d '{\"message\":\"Order created\", \"orderId\":\"ORD-1001\"}'
```

**Kết quả mong đợi:**
```json
{
  "status": "sent",
  "dataSent": {
    "message": "Order created",
    "orderId": "ORD-1001",
    "timestamp": "..."
  }
}
```

**Consumer logs:**
```
Processing: {"message":"Order created","orderId":"ORD-1001",...}
Process success
```

---

### TC-07: Message bị reject và gửi vào DLQ

**Mô tả:** Gửi message thiếu orderId để trigger DLQ

**Thực hiện:**
```powershell
curl -X POST http://localhost:3000/send `
  -H "Content-Type: application/json" `
  -d '{\"message\":\"Order without ID\"}'
```

**Kiểm tra Consumer logs:**
```powershell
docker logs consumer --tail 10
```

**Log mong đợi:**
```
Processing: {"message":"Order without ID",...}
Send to DLQ
```

**Kiểm tra DLQ trong RabbitMQ Management:**
1. Truy cập http://localhost:15672
2. Vào tab **Queues**
3. Click vào `order_queue.dlq`
4. Xác nhận message đã được chuyển vào DLQ

---

### TC-08: Nhiều messages - một số thành công, một số vào DLQ

**Mô tả:** Gửi hỗn hợp messages để kiểm tra routing logic

**Thực hiện:**
```powershell
# Message 1: Thành công (có orderId)
curl -X POST http://localhost:3000/send `
  -H "Content-Type: application/json" `
  -d '{\"message\":\"Order 1\", \"orderId\":\"ORD-001\"}'

# Message 2: Vào DLQ (thiếu orderId)
curl -X POST http://localhost:3000/send `
  -H "Content-Type: application/json" `
  -d '{\"message\":\"Order 2\"}'

# Message 3: Thành công (có orderId)
curl -X POST http://localhost:3000/send `
  -H "Content-Type: application/json" `
  -d '{\"message\":\"Order 3\", \"orderId\":\"ORD-003\"}'
```

**Kết quả mong đợi:**
- Message 1, 3: Xử lý thành công
- Message 2: Chuyển vào DLQ

---

## 5. Test Cases Nâng Cao

### TC-09: Test khi RabbitMQ chưa sẵn sàng

**Mô tả:** Producer và Consumer phải tự động retry kết nối

**Các bước:**

1. **Dừng tất cả containers:**
```powershell
docker-compose down
```

2. **Chỉ khởi động producer (RabbitMQ chưa có):**
```powershell
docker-compose up producer
```

3. **Quan sát logs:**
```
Waiting for RabbitMQ...
Waiting for RabbitMQ...
```

4. **Mở terminal mới, khởi động RabbitMQ:**
```powershell
docker-compose up rabbitmq
```

5. **Quan sát producer logs tự động kết nối:**
```
Producer connected to RabbitMQ
Producer API listening on port 3000
```

---

### TC-10: Test xử lý đồng thời (Concurrency)

**Mô tả:** Gửi nhiều requests đồng thời

**Thực hiện (với PowerShell):**
```powershell
$jobs = @()
for ($i = 1; $i -le 10; $i++) {
  $jobs += Start-Job -ScriptBlock {
    param($num)
    curl -X POST http://localhost:3000/send `
      -H "Content-Type: application/json" `
      -d "{`\"message`\":`\"Concurrent Order #$num`\"}"
  } -ArgumentList $i
}
$jobs | Wait-Job | Receive-Job
```

**Kết quả mong đợi:**
- Tất cả requests đều thành công
- Consumer xử lý tuần tự tất cả messages

---

### TC-11: Kiểm tra nội dung message trong RabbitMQ Management

**Mô tả:** Xem chi tiết message trong queue

**Các bước:**
1. Dừng consumer: `docker stop consumer`
2. Gửi message test
3. Truy cập http://localhost:15672
4. Queues → `order_queue` → Get Message(s)
5. Cài đặt: Ack Mode = `Nack message requeue true`, Messages = `1`
6. Click **Get Message(s)**

**Kết quả mong đợi:** Hiển thị nội dung message với payload JSON đầy đủ

---

## 6. Xử Lý Lỗi Thường Gặp

### Lỗi 1: Connection refused khi gọi API

**Nguyên nhân:** Producer chưa sẵn sàng

**Giải pháp:**
```powershell
docker logs producer
# Chờ thấy: "Producer API listening on port 3000"
```

---

### Lỗi 2: Message không được Consumer xử lý

**Nguyên nhân:** Consumer chưa kết nối hoặc đã crash

**Giải pháp:**
```powershell
docker logs consumer
docker restart consumer
```

---

### Lỗi 3: Port 3000 hoặc 15672 đã được sử dụng

**Giải pháp:**
```powershell
# Kiểm tra process đang dùng port
netstat -ano | findstr :3000

# Dừng tất cả containers và chạy lại
docker-compose down
docker-compose up --build
```

---

### Lỗi 4: Docker build fails

**Giải pháp:**
```powershell
# Xóa cache và rebuild
docker-compose down
docker system prune -f
docker-compose up --build
```

---

## 📊 Bảng Tổng Kết Test Cases

| Test ID | Mô tả | Loại | Kết quả mong đợi |
|---------|-------|------|------------------|
| TC-01 | Gửi message thành công | Positive | Status 200, message gửi thành công |
| TC-02 | Thiếu trường message | Negative | Status 400, error message |
| TC-03 | Body rỗng | Negative | Status 400, error message |
| TC-04 | Gửi nhiều messages | Performance | Tất cả thành công |
| TC-05 | Message persistence | Reliability | Message không mất |
| TC-06 | DLQ - Message thành công | Positive | Process success |
| TC-07 | DLQ - Message reject | Negative | Chuyển vào DLQ |
| TC-08 | DLQ - Hỗn hợp | Integration | Routing đúng |
| TC-09 | Retry kết nối | Resilience | Auto-reconnect |
| TC-10 | Xử lý đồng thời | Performance | Tất cả thành công |
| TC-11 | Kiểm tra Management UI | Verification | Xem được message |

---

## ✅ Checklist Hoàn Thành Test

- [ ] Tất cả containers đang chạy
- [ ] TC-01 đến TC-05: Test cơ bản PASS
- [ ] Cấu hình DLQ mode
- [ ] TC-06 đến TC-08: Test DLQ PASS
- [ ] TC-09 đến TC-11: Test nâng cao PASS
- [ ] Chụp screenshots kết quả test
- [ ] Ghi nhận các lỗi phát sinh (nếu có)

---

*Tài liệu được tạo ngày: 24/01/2026*
