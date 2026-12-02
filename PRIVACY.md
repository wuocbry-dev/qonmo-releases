# Quyền riêng tư của Qonmo

Qonmo chạy **hoàn toàn trên máy bạn**. Không có tài khoản, không có thống kê, không có quảng cáo.

## Qonmo lưu gì trên máy bạn
Trong thư mục cài đặt của bạn (`%APPDATA%\Qonmo` trên Windows, `~/.config/qonmo` trên Ubuntu):

| File | Nội dung |
|---|---|
| `settings.json` | Lựa chọn của bạn (giao diện, bật / tắt tính năng, game bạn thêm). Nếu bạn nhập key AI thì key nằm ở đây: **trên Windows được mã hoá bằng DPAPI** (chỉ tài khoản Windows của bạn giải mã được), trên Ubuntu file chỉ chủ máy đọc được (quyền 600). |
| `blackbox.csv` | "Hộp đen": tình trạng máy theo thời gian (RAM, swap, CPU, GPU, nhiệt độ, pin, tên game đang chạy, tên app ăn RAM nhất). Chỉ nằm trên máy bạn, tự giới hạn dung lượng. Tắt được bằng ô "Hộp đen" ở trang Sức khoẻ. |
| `history.csv` | Lịch sử cho biểu đồ ở trang Tối ưu: mỗi phút 1 dòng (RAM / CPU / GPU trung bình, nhiệt độ GPU, tên game, tên app ăn RAM nhất), giữ 7 ngày. Chỉ nằm trên máy bạn; ghi cùng "Hộp đen" (tắt được). |
| `qonmo.log` | Nhật ký lỗi kỹ thuật của app (tự xoay vòng). Không chứa key hay nội dung câu hỏi AI. |

Xoá thư mục đó là xoá sạch mọi thứ Qonmo đã lưu.

## Qonmo gửi gì ra ngoài
**Mặc định: không gửi gì.** Chỉ có các trường hợp sau, đều do bạn chủ động bật / bấm:

1. **Trợ lý AI (Qonmo)**: chỉ khi bạn tự nhập key và bấm hỏi. Lần đầu app hỏi đồng ý rõ ràng. Qonmo gửi tới **máy chủ AI mà bạn tự cấu hình**:
   - Có gửi: tên CPU / card đồ hoạ, dung lượng RAM, % sử dụng, kết quả kiểm tra, **tên** các chương trình đang chạy hoặc đang giữ port (khi Qonmo cần xem), và câu bạn hỏi.
   - Không gửi: tên người dùng, tên máy, đường dẫn thư mục, địa chỉ mạng, số serial, nội dung file.
   - Máy chủ AI là bên thứ ba do bạn chọn; hãy đọc chính sách của họ. Dùng key / máy chủ nào là quyền và trách nhiệm của bạn.
   - Chọn **AI chạy trên máy (Ollama)** thì dữ liệu **không rời khỏi máy bạn**.
2. **Kiểm tra bản mới** (chỉ khi người phát hành cấu hình địa chỉ): tải 1 file JSON nhỏ, không gửi thông tin nào về máy hay người dùng. Bấm "Cập nhật ngay" thì tải thêm file cài đặt (kiểm tra mã SHA256 trước khi chạy).
3. **Báo động qua Telegram** (tắt sẵn): gửi tới **bot Telegram của chính bạn**: tiêu đề cảnh báo, % RAM / nhiệt độ, tên app liên quan, tên máy nếu bạn tự đặt. Mã bot lưu mã hoá như key AI.
4. **Kiểm tra mạng** (khi bạn bấm 📶): gửi gói ping tới server game đang chơi và tới 1.1.1.1 (Cloudflare) để đo độ trễ. Không gửi dữ liệu nào khác.

## Quyền hạn
- Nếu bạn bật **Khởi động cùng Windows / Ubuntu**, Qonmo ghi 1 mục tự chạy cho riêng tài khoản của bạn (Windows: `HKCU\...\Run`, Ubuntu: `~/.config/autostart/qonmo.desktop`). Bỏ tick hoặc gỡ app là xoá.
- Qonmo chỉ **đọc** thông tin hệ thống để hiển thị và chẩn đoán.
- Qonmo chỉ **tắt, tạm dừng, thu nhỏ bộ nhớ hay đổi độ ưu tiên** chương trình khi bạn bấm đồng ý, hoặc khi bạn bật chế độ "Tự bảo vệ" (có thể tắt bất cứ lúc nào) và chỉ với những chương trình xếp mức "an toàn để tắt". Mọi việc tự làm đều được ghi trong "📒 Nhật ký".
- Qonmo không bao giờ tắt tiến trình hệ thống, Windows Defender hay tường lửa, và không sửa registry.
