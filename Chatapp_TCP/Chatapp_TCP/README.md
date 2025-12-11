# Chat App TCP (Client & Server)

## Giới thiệu
Đây là ứng dụng chat thời gian thực sử dụng mô hình Socket TCP giữa Client và Server.
Ứng dụng hỗ trợ nhiều người dùng kết nối và trao đổi tin nhắn cùng lúc.

## Tính năng
✔ Kết nối TCP theo IP/Port  
✔ Xác thực người dùng với JSON {username, key}  
✔ Gửi tin nhắn văn bản thời gian thực  
✔ Broadcast đến toàn bộ client  
✔ Hiển thị danh sách người dùng đang online [USERLIST]  
✔ Gửi ảnh và tệp tin (<= 5MB)  
✔ Tin nhắn riêng (Private Message)  
✔ Xử lý client mất kết nối
✔ Ngắt kết nối client
✔ Giao diện Windows Forms

## Yêu cầu hệ thống
- Windows 10 trở lên  
- Visual Studio 2019 hoặc 2022
- .NET Framework 4.7.2 (hoặc tương đương)

## Cách chạy chương trình
1. Mở **Server.sln** → Build & Run (Start)
2. Giữ cửa sổ server chạy
3. Mở **Client.sln** → Build & Run (Start)
4. Nhập:
   - IP Server: `127.0.0.1`
   - Port: `9000` (hoặc port đã cấu hình)
   - Username + Key
5. Nhấn **Kết nối**
6. Gửi tin nhắn / ảnh / tệp để bắt đầu trò chuyện

## Tác giả
Nhóm 6
