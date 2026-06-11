# Bypass Microsoft Account (Windows 11 OOBE)

Script PowerShell bỏ qua yêu cầu đăng nhập tài khoản Microsoft bắt buộc khi cài đặt Windows 11

## 🚀 Hướng dẫn sử dụng

Khi đang ở màn hình cài đặt Windows 11 (OOBE) - tại bước yêu cầu kết nối mạng hoặc bắt buộc đăng nhập tài khoản Microsoft:

**Bước 1: Mở Command Prompt**
- Nhấn tổ hợp phím `Shift + F10` (trên một số laptop cần nhấn `Shift + Fn + F10`).
- Một cửa sổ Command Prompt (màu đen) sẽ hiện ra.

**Bước 2: Chuyển sang PowerShell**
- Gõ lệnh sau và nhấn `Enter`:
  ```cmd
  powershell



**Bước 3: Chạy lệnh Bypass**

* Bạn cần **đảm bảo máy tính đang được kết nối Internet** ở bước này.
* Copy hoặc gõ chính xác dòng lệnh sau và nhấn `Enter`:
```powershell
irm https://raw.githubusercontent.com/truongvanthong/bypass_microsoft/main/bypass.ps1 | iex

```



**Bước 4: Ngắt kết nối mạng và tạo tài khoản Local**

* Script sẽ tự động thêm key Registry cần thiết và **khởi động lại máy**.
* Ngay khi máy vừa khởi động lại lên màn hình chọn mạng, **BẮT BUỘC NGẮT KẾT NỐI INTERNET** (Rút dây cáp LAN hoặc không kết nối Wi-Fi).
* Chọn tùy chọn **"I don't have internet"** (Tôi không có internet) vừa xuất hiện trên màn hình.
* Chọn tiếp **"Continue with limited setup"** (Tiếp tục với cài đặt giới hạn).
* Tiến hành đặt tên cho tài khoản Local và vào thẳng màn hình Desktop!

---

## ⚙️ Công cụ này hoạt động như thế nào?

Cú pháp `irm ... | iex` sử dụng PowerShell để tải và thực thi trực tiếp đoạn mã nguồn trên RAM mà không cần lưu file vào ổ cứng.

Nội dung của file `bypass.ps1` bao gồm:

```powershell
reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\OOBE /v BypassNRO /t REG_DWORD /d 1 /f
shutdown /r /t 0

```

* Lệnh 1: Can thiệp vào Registry `OOBE`, thêm một giá trị `DWORD 32-bit` tên là `BypassNRO` và gán giá trị bằng `1` để ép Windows hiển thị tùy chọn bỏ qua mạng.
* Lệnh 2: Khởi động lại máy tính ngay lập tức (`/r` = restart, `/t 0` = thời gian chờ 0 giây).

---

## 📌 Lưu ý

Phương pháp này yêu cầu máy tính phải có kết nối mạng tạm thời để tải script từ GitHub. Nếu bạn đang ở môi trường hoàn toàn không có Internet, bạn có thể dùng lệnh có sẵn của Windows thay thế: gõ trực tiếp `OOBE\BYPASSNRO` vào Command Prompt.

```cmd
OOBE\BYPASSNRO
```