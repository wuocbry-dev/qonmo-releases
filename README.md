<p align="center"><img src="logo.png" alt="Qonmo" width="128"></p>

# Qonmo · bản cài đặt

Đây là nơi phát hành **file cài đặt** của Qonmo cho Windows và Ubuntu. Repo này chỉ chứa bản đã đóng gói, không có mã nguồn.

Qonmo giúp máy gọn và mượt: xem port đang mở, tiết kiệm RAM, chế độ chơi game, kiểm tra sức khoẻ máy, tự bảo vệ máy khỏi bị đứng, kèm thú cưng và trợ lý AI tuỳ chọn.

## Tải về

Vào **[Releases](../../releases/latest)** và chọn file phù hợp:

| File | Dùng cho |
|---|---|
| `Qonmo-Setup-<phiên bản>.exe` | **Windows, nên dùng.** Trình cài đặt, có lối tắt Start Menu và gỡ cài đặt. Bản này **tự cập nhật** khi có bản mới. |
| `Qonmo.exe` | Windows, bản chạy ngay không cần cài (portable). Có bản mới thì app báo và mở trang tải. |
| `qonmo_<phiên bản>_amd64.deb` | Ubuntu 22.04 trở lên: `sudo apt install ./qonmo_<phiên bản>_amd64.deb` |
| `SHA256SUMS.txt` | Mã kiểm tra để chắc chắn file tải về không bị sửa. |

## Cập nhật

Qonmo tự kiểm tra bản mới lúc mở app và mỗi 12 giờ, bằng cách đọc trang Releases này. Bản cài bằng trình cài đặt trên Windows có nút **Cập nhật ngay**: tải file cài, kiểm tra mã SHA256 (sai là huỷ) rồi cài đè, giữ nguyên cài đặt của bạn. Việc kiểm tra chỉ là 1 yêu cầu đọc tới GitHub, không gửi thông tin gì về máy hay người dùng.

## Kiểm tra file tải về

Windows (PowerShell):
```powershell
Get-FileHash .\Qonmo-Setup-3.4.0.exe -Algorithm SHA256
```
Ubuntu:
```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```
Mã in ra phải trùng với dòng tương ứng trong `SHA256SUMS.txt`.

## Lưu ý

- File chưa được ký số nên Windows SmartScreen có thể cảnh báo lần đầu. Hãy chỉ tải từ trang này và đối chiếu mã SHA256.
- Qonmo có thể tắt chương trình đang chạy khi bạn đồng ý hoặc khi bật "Tự bảo vệ"; luôn lưu việc trước. Phần mềm được cung cấp "như hiện có", không bảo hành (xem [LICENSE](LICENSE)).
- Quyền riêng tư: xem [PRIVACY.md](PRIVACY.md).
