# 🚀 Công Cụ Cài Đặt & Cập Nhật Phần Mềm Tự Động (Chuẩn Ninite)

Giải pháp cài đặt nhanh hàng loạt phần mềm thiết yếu cho máy tính mới cài lại Windows mà **không cần mở trình duyệt web**, không quảng cáo, không phần mềm rác đi kèm. Mọi ứng dụng đều được tải trực tiếp từ kho lưu trữ chính chủ thông qua công cụ **Winget** của Microsoft.

---

## ⚡ Lệnh Chạy Nhanh (PowerShell)

1. Nhấn phím **Windows**, gõ từ khóa `PowerShell` (hoặc `Terminal`).
2. Nhấp chuột phải vào ứng dụng và chọn **Run as Administrator** (Chạy với quyền Quản trị viên).
3. Dán chính xác câu lệnh bên dưới vào cửa sổ và nhấn **Enter**:

```powershell
irm https://raw.githubusercontent.com/anhduytan2000-netizen/tai-app-khong-co-trinh-duyet/main/dowloadapp | iex
```

---

## 📖 Hướng Dẫn Sử Dụng

Sau khi menu danh sách 50 phần mềm hiển thị, bạn chỉ cần nhập lựa chọn tương ứng và nhấn **Enter**:

* **Cài nhiều phần mềm cùng lúc:** Nhập số thứ tự của các ứng dụng, ngăn cách nhau bằng dấu phẩy.
  * *Ví dụ:* Nhập `1,7,19,22` để tự động cài đồng thời **Brave**, **Zalo PC**, **NanaZip** và **EVKey**.
* **Cài nhanh bộ cơ bản (`A`):** Nhập chữ `A` để tự động cài đặt trọn bộ 5 ứng dụng thiết yếu nhất gồm: *Brave Browser, VLC Media Player, NanaZip, EVKey và Free Download Manager (FDM)*.
* **Cập nhật toàn bộ ứng dụng (`U`):** Nhập chữ `U` để hệ thống tự động quét và nâng cấp tất cả phần mềm hiện có trên máy tính lên phiên bản mới nhất.
* **Thoát công cụ (`0`):** Nhập số `0` hoặc nhấn **Enter** để đóng chương trình.

---

## 📦 Danh Sách 50 Phần Mềm Hỗ Trợ

| Nhóm ứng dụng | Các phần mềm tích hợp (Kèm số thứ tự) |
| :--- | :--- |
| **1. Trình duyệt Web** | `1.` Brave Browser • `2.` Mozilla Firefox • `3.` Google Chrome • `4.` Cốc Cốc • `5.` Microsoft Edge • `6.` Vivaldi |
| **2. Nhắn tin & Họp** | `7.` Zalo PC • `8.` Telegram Desktop • `9.` Discord • `10.` Zoom Workplace • `11.` WhatsApp • `12.` Mozilla Thunderbird |
| **3. Giải trí & Media** | `13.` VLC Media Player • `14.` K-Lite Codec Pack Full • `15.` Spotify • `16.` OBS Studio • `17.` Audacity • `18.` HandBrake |
| **4. Giải nén & Bộ gõ** | `19.` NanaZip • `20.` 7-Zip • `21.` WinRAR • `22.` EVKey (Gõ tiếng Việt) |
| **5. Văn phòng & PDF** | `23.` LibreOffice • `24.` ONLYOFFICE Desktop • `25.` Foxit PDF Reader • `26.` SumatraPDF • `27.` PDF24 Creator |
| **6. Đồ họa & Chụp ảnh** | `28.` Paint.NET • `29.` GIMP • `30.` Krita • `31.` Inkscape • `32.` ShareX • `33.` Greenshot |
| **7. Tiện ích hệ thống** | `34.` Revo Uninstaller Free • `35.` Everything • `36.` WizTree • `37.` Free Download Manager (FDM) • `38.` LocalSend • `39.` Microsoft PowerToys • `40.` CPU-Z • `41.` RustDesk • `42.` qBittorrent |
| **8. Thư viện nền tảng** | `43.` VC++ Redistributable 2015-2022 • `44.` .NET Desktop Runtime 8 • `45.` Java Runtime (Adoptium JRE 21) |
| **9. Công cụ lập trình** | `46.` Visual Studio Code • `47.` Notepad++ • `48.` Git • `49.` Python 3.12 • `50.` Node.js LTS |

---

## ⚠️ Lưu Ý Quan Trọng

* **Yêu cầu quyền Administrator:** Luôn mở PowerShell dưới quyền quản trị viên để quá trình cài đặt im lặng (`--silent`) diễn ra liền mạch, không bị gián đoạn bởi bảng hỏi quyền UAC của Windows.
* **Khả năng tương thích Windows:** Hoạt động tốt nhất trên **Windows 10 (phiên bản 1809 trở lên)** và **Windows 11** đã tích hợp sẵn trình quản lý gói `winget`. Đối với các bản Windows rút gọn (như Windows 10/11 IoT LTSC) chưa cài sẵn *App Installer (Winget)*, bạn cần cài đặt gói Winget trước khi chạy lệnh.
* **Kết nối mạng & Tiến trình:** Giữ kết nối Internet ổn định và không tắt cửa sổ PowerShell ngang chừng cho đến khi màn hình hiển thị thông báo màu xanh **"Hoàn tất cài đặt các ứng dụng đã chọn!"**.
* **Hiển thị font chữ:** Trên một số bản Windows 10 cũ chưa bật chuẩn UTF-8, tiếng Việt có dấu trên menu có thể bị lỗi hiển thị ký tự; bạn vẫn có thể nhập số thứ tự (`1` - `50`) hoặc phím tắt (`A`, `U`, `0`) để sử dụng bình thường.
