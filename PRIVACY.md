# Quyền riêng tư của Qonmo

Qonmo chạy **hoàn toàn trên máy bạn**. Không có tài khoản, không có thống kê, không có quảng cáo.

## Qonmo lưu gì trên máy bạn
Trong thư mục cài đặt của bạn (`%APPDATA%\Qonmo` trên Windows, `~/.config/qonmo` trên Ubuntu):

| File | Nội dung |
|---|---|
| `settings.json` | Lựa chọn của bạn (giao diện, bật / tắt tính năng, game bạn thêm). Nếu bạn nhập key AI thì key nằm ở đây: **trên Windows được mã hoá bằng DPAPI** (chỉ tài khoản Windows của bạn giải mã được), trên Ubuntu file chỉ chủ máy đọc được (quyền 600). Link lịch và mật khẩu ứng dụng email (nếu bạn nối) cũng nằm ở đây và được giữ như key AI; báo cáo lỗi che các mục này. |
| `blackbox.csv` | "Hộp đen": tình trạng máy theo thời gian (RAM, swap, CPU, GPU, nhiệt độ, pin, tên game đang chạy, tên app ăn RAM nhất). Chỉ nằm trên máy bạn, tự giới hạn dung lượng. Tắt được bằng ô "Hộp đen" ở trang Sức khoẻ. |
| `history.csv` | Lịch sử cho biểu đồ ở Máy → Lịch sử: mỗi phút 1 dòng (RAM / CPU / GPU trung bình, nhiệt độ GPU, tên game, tên app ăn RAM nhất), giữ 7 ngày. Chỉ nằm trên máy bạn; ghi cùng "Hộp đen" (tắt được). |
| `ai\recall.db` | Kho trí nhớ của trợ lý AI: các đoạn trò chuyện, việc đã làm, việc code, và nội dung thư mục ghi chú bạn tự thêm. Mật khẩu, mã, link được giấu trước khi lưu. Xem, xoá từng đoạn hoặc tắt ở Cài đặt → Trợ lý AI. |
| `ai\reminders.json` | Việc bạn nhờ AI nhắc và việc theo giờ: nội dung, giờ, cách lặp, và 40 việc vừa nhắc gần nhất (để bấm nhắc lại). Xem, huỷ ở Cài đặt → Trợ lý AI → Nhắc việc và việc theo giờ, hoặc nhắn `/nhac`. Tới giờ, nội dung việc đó được gửi cho AI để viết lời nhắc hoặc tra cứu |
| `applog\*.json` | Nhật ký dùng app (**tắt sẵn**, bật ở Cài đặt → Trợ lý AI): mỗi ngày 1 file, chỉ có tên app và giờ dùng, giữ 30 ngày. Không ghi tiêu đề cửa sổ, trang web hay chữ đã gõ. Có nút xoá. |
| `clipboard.json` | Lịch sử copy (**tắt sẵn**, bật ở Công cụ → Lịch sử copy): chữ bạn đã copy, mã hoá bằng DPAPI trên Windows, tối đa 300 mục trong 30 ngày, mục đã ghim giữ tới khi bạn xoá. Bỏ qua thứ trình quản lý mật khẩu đánh dấu và thứ trông như mật khẩu, key, mã OTP, số thẻ. Trợ lý AI không đọc. |
| `projects\` | Dự án nào đang chạy và những gì dự án in ra màn hình (nhật ký), để xem lại khi có lỗi. |
| `savepoints\` | Điểm lưu của dự án (chỉ khi bạn bấm Lưu điểm, hoặc Claude Code lưu khi bạn đã nối): bản chép code, file `.env` (mã hoá bằng DPAPI trên Windows) và **dữ liệu của database, không mã hoá**. Chỉ nằm trên máy bạn. Xoá từng điểm ở trang của dự án. |
| `changes.json` | Máy vừa đổi gì: tên và số bản của app, driver, mục khởi động, dịch vụ tự chạy, bản Windows, ngày đổi. Mỗi ngày 1 lần, giữ 90 ngày. Tắt ở Máy → Lịch sử → Máy vừa đổi gì. |
| `fps.json`, `drives.json` | FPS trung bình từng ván kèm mốc bạn đánh dấu; dung lượng trống của từng ổ, mỗi ngày 1 dòng, giữ 120 ngày. |
| `settings.json` (thêm) | Không gian làm việc đã lưu (tên app, tiêu đề cửa sổ, vị trí), mẫu câu trả lời, thư mục cần sao lưu. |
| `ai\app_how.json` | Các bước đã làm được trong từng app (tên nút đã bấm, phím tắt) và câu bạn đã nhờ, để lần sau làm nhanh hơn. Không có chữ AI đã gõ vào app. |
| `qonmo.log` | Nhật ký lỗi kỹ thuật của app (tự xoay vòng). Không chứa key hay nội dung câu hỏi AI. |

Xoá thư mục đó là xoá sạch mọi thứ Qonmo đã lưu, trừ **bản sao lưu**: nếu bạn bật Sao lưu, bản sao nằm trong thư mục `Qonmo Backup` ở ổ bạn chọn, không đặt mật khẩu, và không gửi đi đâu.

## Qonmo gửi gì ra ngoài
**Mặc định: không gửi gì.** Chỉ có các trường hợp sau, đều do bạn chủ động bật / bấm:

1. **Trợ lý AI (Qonmo)**: chỉ khi bạn tự nhập key và bấm hỏi. Lần đầu app hỏi đồng ý rõ ràng. Qonmo gửi tới **máy chủ AI mà bạn tự cấu hình**:
   - Có gửi: tên CPU / card đồ hoạ, dung lượng RAM, % sử dụng, kết quả kiểm tra, **tên** các chương trình đang chạy hoặc đang giữ port (khi Qonmo cần xem), và câu bạn hỏi.
   - Không gửi: tên người dùng, tên máy, đường dẫn thư mục, địa chỉ mạng, số serial, nội dung file (trừ file bạn tự đưa cho AI đọc, xem dòng dưới).
   - Ảnh, PDF, Word, file chữ bạn **gửi kèm câu hỏi** (Telegram, Discord, Zalo) hoặc gắn vào khung chat trong app: cả file được gửi cho AI để trả lời, giữ trong RAM tối đa 30 phút để hỏi tiếp, không lưu bản sao trên máy. Trí nhớ chỉ ghi tên file và câu trả lời. File gửi không kèm câu hỏi thì chỉ lưu vào máy; hỏi về nó ngay sau đó ("ảnh này là gì") thì mới gửi cho AI.
   - Trí nhớ của trợ lý (tắt được): mỗi câu hỏi kèm vài đoạn chuyện cũ liên quan nhất; các đoạn trò chuyện và việc đã làm được gửi thêm 1 lần để AI viết từ khoá tìm kiếm. File trong thư mục ghi chú chỉ gửi vài đoạn khi bạn hỏi chuyện liên quan.
   - **Lịch, email, GitHub** (tắt sẵn, bật từng thứ ở Cài đặt → Trợ lý AI): khi bạn hỏi chuyện liên quan hoặc tới giờ 1 việc bạn đã hẹn, phần cần thiết được gửi cho AI để trả lời: sự kiện trong khoảng ngày được hỏi; người gửi, tiêu đề, ngày của tối đa 25 thư và nội dung của vài thư AI cần đọc; tình trạng repo, issue, PR, commit, đoạn nhật ký build có lỗi. Mã xác nhận, mật khẩu, key và link được giấu trước (link chỉ còn tên miền). Bộ giấu mã dựa vào các từ hay đi kèm, nên có thể sót với cách viết lạ. File đính kèm không được tải lên cho AI, chỉ có tên file.
   - **Trong các app** (khi bạn cho trợ lý AI dùng máy): mỗi app hỏi bạn 1 lần. Đồng ý rồi thì tên nút, ô nhập, chữ đang hiện và ảnh cửa sổ của **app đó** được gửi cho AI để làm việc bạn nhờ, tối đa 10 phút. Ô mật khẩu không bao giờ được đọc. App ngân hàng, app giữ mật khẩu và bảo mật Windows bị chặn hẳn.
   - Hỏi "mình dùng app nào": tên app và giờ dùng được gửi cho AI để trả lời.
   - Máy chủ AI là bên thứ ba do bạn chọn; hãy đọc chính sách của họ. Dùng key / máy chủ nào là quyền và trách nhiệm của bạn.
   - Chọn **AI chạy trên máy (Ollama)** thì dữ liệu **không rời khỏi máy bạn**.
2. **Kiểm tra bản mới** (lúc mở app và mỗi 12 giờ, tắt được bằng `check_updates: false` trong file cài đặt): đọc trang bản phát hành công khai trên GitHub (`wuocbry-dev/qonmo-releases`). Đây chỉ là 1 yêu cầu đọc; GitHub thấy địa chỉ IP như khi bạn mở 1 trang web, Qonmo không gửi thông tin nào về máy hay người dùng. Bấm "Cập nhật ngay" thì tải thêm file cài đặt (kiểm tra mã SHA256 trước khi chạy).
3. **Báo động qua Telegram** (tắt sẵn): gửi tới **bot Telegram của chính bạn**: tiêu đề cảnh báo, % RAM / nhiệt độ, tên app liên quan, tên máy nếu bạn tự đặt. Mã bot lưu mã hoá như key AI.
4. **Kiểm tra mạng** (khi bạn bấm 📶): gửi gói ping tới server game đang chơi và tới 1.1.1.1 (Cloudflare) để đo độ trễ. Không gửi dữ liệu nào khác.

5. **Lịch, email, GitHub** (tắt sẵn): Qonmo nối thẳng từ máy bạn tới nơi giữ dữ liệu của bạn, chỉ để đọc: tải link iCal bạn dán, đăng nhập máy chủ thư bằng mật khẩu ứng dụng (IMAP có mã hoá, mở hộp thư ở chế độ chỉ xem), hỏi GitHub bằng GitHub CLI đã đăng nhập trên máy. Không đi qua máy chủ nào của Qonmo. Thư và lịch chỉ nằm trong RAM, không lưu bản sao; câu trả lời của AI thì nằm trong lịch sử trò chuyện và trí nhớ như mọi câu khác.

6. **Tìm nhạc** (khi bạn nhờ mở 1 bài): Qonmo gửi tên bài tới trang tìm kiếm của YouTube, như khi bạn tự tìm, rồi mở bài đó bằng trình duyệt của bạn.

7. **Công cụ và Dự án** (chỉ khi bạn bấm): *Đọc bằng AI* gửi vùng ảnh bạn khoanh, *Dịch* gửi đoạn chữ trong ô, *Hỏi AI* về một lỗi gửi đoạn lỗi đã che key và tên người dùng; *Hỏi AI* dưới nhật ký dự án gửi phần cuối nhật ký, tên các phần, cổng đang dùng và vài dòng code quanh chỗ lỗi nhắc tới, cũng che key, mật khẩu, tên người dùng trước (lần đầu app hỏi đồng ý). Tất cả tới máy chủ AI bạn cấu hình. Đọc nhanh, khám dự án, tìm file trùng và sao lưu chạy trên máy, không gửi gì.

8. **Tra lỗi bảo mật của thư viện** (chỉ khi bạn bấm, lần đầu có hỏi): Qonmo gửi **tên và số bản** các thư viện trong file khoá tới OSV.dev. Không gửi tên dự án, đường dẫn, code hay key. Thư viện của kho riêng không được gửi.

9. **Nối với Claude Code** (tắt sẵn, bật ở Dự án → Theo dõi): Qonmo mở một cổng chỉ nghe trong máy, có mã bí mật ghi ở `~/.qonmo/bridge.json`. Claude Code đọc được tên, đường dẫn, cổng và nhật ký dự án (đã che key, mật khẩu); những gì nó đọc được gửi tới Anthropic như mọi nội dung khác bạn dùng trong Claude Code.

10. **Trợ lý AI xem "máy vừa đổi gì"**: khi bạn hỏi vì sao máy chậm, giật hay sập, tên các app, driver vừa đổi và giờ máy sập được gửi cho AI để trả lời.

## Quyền hạn
- Nếu bạn bật **Khởi động cùng Windows / Ubuntu**, Qonmo ghi 1 mục tự chạy cho riêng tài khoản của bạn (Windows: `HKCU\...\Run`, Ubuntu: `~/.config/autostart/qonmo.desktop`). Bỏ tick hoặc gỡ app là xoá.
- Qonmo chỉ **đọc** thông tin hệ thống để hiển thị và chẩn đoán.
- Qonmo chỉ **tắt, tạm dừng, thu nhỏ bộ nhớ hay đổi độ ưu tiên** chương trình khi bạn bấm đồng ý, hoặc khi bạn bật chế độ "Tự bảo vệ" (có thể tắt bất cứ lúc nào) và chỉ với những chương trình xếp mức "an toàn để tắt". Mọi việc tự làm đều được ghi trong "📒 Nhật ký".
- Qonmo không bao giờ tắt tiến trình hệ thống, Windows Defender hay tường lửa, và không sửa registry.
