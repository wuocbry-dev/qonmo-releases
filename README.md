<p align="center"><img src="logo.png" alt="Qonmo" width="112"></p>

<h1 align="center">Qonmo</h1>

<p align="center">Giúp máy chạy gọn và mượt, kèm trợ lý AI và điều khiển từ xa. Cho Windows và Ubuntu.</p>

<p align="center"><a href="../../releases/latest"><b>Tải bản mới nhất</b></a></p>

![Trang Nhà của Qonmo](images/nha.png)

## Làm được gì

| Phần | Dùng để |
|---|---|
| **Máy** | Dọn RAM, xem gì đang chiếm ổ đĩa, tìm file trùng, sao lưu sang ổ khác |
| **Chơi game** | Chế độ chơi game một nút, tìm lý do giật, so FPS trước và sau khi đổi cài đặt |
| **Dự án** | Chạy cả dự án một nút, xem Git, hỏi AI ngay trong nhật ký khi bị lỗi, quản lý port |
| **Công cụ** | Mở lại bộ app đúng chỗ, lịch sử copy, lấy chữ từ ảnh và dịch, nén ảnh, PDF |
| **Trợ lý AI** | Dùng key của bạn, hỏi và ra lệnh bằng lời |
| **Từ xa** | Telegram, Discord, Zalo, xem và điều khiển màn hình trên điện thoại |

![Trang Dự án](images/du-an.png)
![Trang Công cụ](images/cong-cu.png)

<sub>Ảnh dùng dữ liệu mẫu.</sub>

## Chọn file nào

| File | Dùng cho |
|---|---|
| `Qonmo-Setup-<phiên bản>.exe` | **Windows, nên dùng.** Có nút cập nhật ngay trong app |
| `Qonmo.exe` | Windows, chạy ngay không cần cài |
| `qonmo_<phiên bản>_amd64.deb` | Ubuntu 22.04 trở lên: `sudo apt install ./qonmo_<phiên bản>_amd64.deb` |
| `SHA256SUMS.txt` | Mã để kiểm tra file tải về |

## Cập nhật

Qonmo tự xem có bản mới lúc mở app và mỗi 12 giờ. Bấm **Cập nhật ngay** là app tải file, kiểm tra mã SHA256 rồi cài đè, cài đặt của bạn giữ nguyên. Bản Ubuntu và bản chạy ngay thì mở trang tải.

## Lưu ý

- File chưa được ký số nên Windows có thể cảnh báo ở lần mở đầu. Chỉ tải từ trang này và đối chiếu mã: `Get-FileHash <file> -Algorithm SHA256`.
- Qonmo có thể tắt chương trình khi bạn đồng ý hoặc khi bật "Tự bảo vệ", nên hãy lưu việc trước. Phần mềm cung cấp "như hiện có", không bảo hành ([LICENSE](LICENSE)).
- Qonmo gửi gì và lưu gì: [PRIVACY.md](PRIVACY.md).

Repo này chỉ chứa file cài, không có mã nguồn.
