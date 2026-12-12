# iMuse AI

Phần mềm làm **video và ảnh hàng loạt** bằng tài khoản Muse cho **Windows** và **Mac** (chip Apple và chip Intel). Miễn phí, làm cho người Việt.

Dán danh sách prompt, iMuse chia việc cho nhiều tài khoản chạy song song, tự tải video về máy, giữ nguyên mặt nhân vật qua mọi cảnh và
ghép thành phim. Có thêm Workflow kéo thả, Clone video bằng link, Lồng tiếng lại, **Sửa video bằng câu lệnh**, **kiểm chất lượng tự
động**, **Kết nối AI Agent** (Claude, Cursor, Codex, n8n… gọi thẳng iMuse) và **Phim từ ảnh** — Muse không cho tạo video thì vẫn ra
phim từ ảnh Muse vẽ.

![Màn hình Tạo video của iMuse AI](anh/tao-video.jpg)

## ⬇️ Tải về

| Máy của bạn | Tải bộ cài |
|---|---|
| 🪟 **Windows 10 / 11** (64-bit) | [**⬇️ Tải iMuse cho Windows**](https://github.com/dienmoc86/iMuse-releases/releases/latest/download/iMuse-Setup.exe) · iMuse-Setup.exe · khoảng 180 MB |
| 🍎 **Mac chip Apple** (M1 trở lên, macOS 14 Sonoma trở lên) | [**⬇️ Tải iMuse cho Mac**](https://github.com/dienmoc86/iMuse-releases/releases/latest/download/iMuse-Mac.dmg) · iMuse-Mac.dmg · khoảng 225 MB |
| 💻 **Mac chip Intel** (macOS 13.4 Ventura trở lên) | [**⬇️ Tải iMuse cho Mac Intel**](https://github.com/dienmoc86/iMuse-releases/releases/latest/download/iMuse-Mac-Intel.dmg) · iMuse-Mac-Intel.dmg · khoảng 220 MB |

Không biết Mac của mình chip gì: bấm quả táo  ở góc trên bên trái màn hình → **Giới thiệu về máy Mac này**. Thấy dòng **Chip** (Apple M1, M2, M3…)
là chip Apple; thấy dòng **Bộ xử lý** (Intel Core i5, i7…) là chip Intel.

Mọi phiên bản và ghi chú thay đổi: mục [Releases](https://github.com/dienmoc86/iMuse-releases/releases).

**Bản hiện có:** Windows và Mac chip Apple **1.4.2** (12/12/2026) — sửa lỗi Muse làm xong video rồi mà iMuse cứ ghi «Muse đang làm», bắt làm lại rồi
báo lỗi (Muse vừa đổi trang web); **đang dùng bản cũ thì nên tải lại và cài đè ngay**. Từ 1.4.1 (Windows và Mac chip Apple) chạy song song **tới 50 tài khoản** và tự đổi tài khoản
khi Muse chặn video ở một vài tài khoản (xem bên dưới). Từ 1.4.0 (Windows và Mac chip Apple) có **Phim từ
ảnh** và **VPN của iMuse**. Mac chip Intel: **1.3.1** (01/12/2026), chưa có
phần sửa của 1.4.2. Bản 1.3.1 sửa lỗi của 1.3.0: trang *Lồng tiếng lại* báo
«Application error» khi mở dự án đã xuất video từ bản 1.1.x — đang dùng 1.3.0 thì tải lại và cài đè (Mac: kéo vào Applications,
chọn **Thay thế**).

**Máy cần có:** Windows 10/11 64-bit, Mac chip Apple (M1 trở lên) chạy macOS 14 Sonoma trở lên, hoặc Mac chip Intel chạy macOS 13.4
Ventura trở lên;
một trình duyệt nhân Chromium (Windows: [Google Chrome](https://www.google.com/chrome/), Edge có sẵn trong Windows, Brave, Cốc Cốc…,
hoặc tải Chromium riêng ngay trong iMuse; Mac: [Google Chrome](https://www.google.com/chrome/)), RAM 8 GB trở lên (mỗi tài khoản chạy
cùng lúc là một cửa sổ trình duyệt, tốn khoảng 0,5–1 GB RAM; máy 16 GB chạy thoải mái 4–6 tài khoản).

### Cài đặt trên Windows

1. Chạy file `iMuse-Setup.exe`, bấm **Tiếp tục** qua các trang rồi bấm **Cài đặt**. Bộ cài ghi sẵn máy cần có gì, cách kích hoạt và
   dữ liệu lưu ở đâu. Cài cho riêng tài khoản Windows đang dùng, không cần quyền quản trị.
2. Nếu Windows hiện bảng xanh *"Windows đã bảo vệ máy tính của bạn"*: bấm **Thông tin bổ sung** → **Vẫn chạy**.
3. Mở **iMuse AI** ở màn hình nền hoặc menu Start. Cửa sổ iMuse mở toàn màn hình, vài giây là vào được.
4. **Tắt hẳn:** menu Start → **Tắt iMuse**. Đóng cửa sổ thì iMuse vẫn chạy ngầm để làm nốt các video trong hàng đợi.

### Cài đặt trên Mac

1. Mở file `iMuse-Mac.dmg` (Mac chip Intel: `iMuse-Mac-Intel.dmg`), kéo biểu tượng **iMuse AI** thả vào thư mục **Applications** ngay bên cạnh, rồi đẩy ổ đĩa *iMuse AI* ra.
2. Mở **iMuse AI** trong Launchpad (hoặc Finder → Applications).
3. Lần đầu mở, macOS báo *"Apple không thể xác minh iMuse AI…"*: bấm **Xong** (đừng bấm *Chuyển vào Thùng rác*), mở
   **Cài đặt hệ thống → Quyền riêng tư & Bảo mật**, kéo xuống dưới cùng, ở dòng *"iMuse AI đã bị chặn…"* bấm **Vẫn mở** → nhập mật
   khẩu máy → **Mở**. Chỉ làm một lần, từ lần sau bấm đúp là mở.
4. **Tắt hẳn:** bấm đúp **iMuse AI** lần nữa → chọn **Tắt iMuse**. Đóng cửa sổ thì iMuse vẫn chạy ngầm để làm nốt hàng đợi.

Dữ liệu trên Mac (video, nhân vật, tài khoản, key) nằm ở `~/Library/Application Support/iMuse`.

### Kích hoạt (một lần cho mỗi máy — miễn phí)

iMuse miễn phí, key kích hoạt cũng miễn phí. Nếu có ai thu tiền bạn để cài iMuse thì đó không phải là tác giả.

1. Lần đầu mở, iMuse hiện màn hình **Kích hoạt iMuse AI** có **mã máy** (32 ký tự) của bạn. Bấm **Mở bot @Kichhoatkey_bot**:
   Telegram mở bot với mã máy điền sẵn. (Hoặc bấm **Chép** rồi tự gửi mã máy cho [@Kichhoatkey_bot](https://t.me/Kichhoatkey_bot).)
2. Trong Telegram bấm **📨 Yêu cầu kích hoạt**. Lần đầu, bot hỏi một câu xác minh ngắn — trả lời xong là bot gửi key.
3. Bot gửi **key kích hoạt** ngay trong Telegram, thường chỉ vài giây — chép key, dán vào ô *Dán key kích hoạt* trong iMuse rồi bấm
   **Kích hoạt**.

Key dùng **365 ngày**, mỗi tài khoản Telegram được cấp key ngay cho **2 máy**; máy thứ 3 trở lên hoặc gia hạn thì chờ tác giả duyệt. Xem hạn và gia hạn: *Cài đặt → Bản quyền iMuse*. Cài lại hay
cập nhật iMuse trên cùng máy **không cần** key mới. iMuse báo *"Key này dành cho máy khác"*: gửi cho bot mã máy đang hiện trên màn
Kích hoạt của **chính máy này**.

**Cập nhật:** tải bộ cài mới ở trên rồi cài đè lên bản cũ (Mac: kéo bản mới vào Applications → chọn **Thay thế**). Video, nhân vật, tài khoản và key kích hoạt được giữ nguyên.

## Bắt đầu trong 4 bước

1. **Thêm tài khoản Muse** — trang *Tài khoản Muse* → *Thêm tài khoản*: dán cookie nhiều tài khoản một lần, hoặc *Đăng nhập tay* trong
   cửa sổ trình duyệt riêng. Mỗi tài khoản dùng được mạng máy / VPN hoặc một proxy riêng; bấm *Kiểm tra IP* để xem tài khoản đang ra mạng
   bằng IP nước nào. Đặt số tài khoản chạy cùng lúc ở ô *Chạy song song* (Windows và Mac chip Apple tối đa 50 — iMuse ghi mức nên dùng theo RAM của
   máy; bản Mac chip Intel tối đa 12).
2. **Thêm khoá Gemini (miễn phí)** — *Cài đặt* → *AI viết kịch bản*, lấy khoá ở [aistudio.google.com](https://aistudio.google.com/apikey).
   Khoá dùng cho Trợ lý kịch bản, Shopee AFF, Clone Video, Lồng tiếng lại và AI nhìn ảnh nhân vật. Muse không cần khoá này để làm video.
3. **Tạo nhân vật** — trang *Nhân vật* → thêm ảnh chính diện. Prompt nhắc đúng tên nhân vật (VD: *Linh mặc áo dài trắng…*) là iMuse
   gửi kèm ảnh để Muse giữ nguyên khuôn mặt, tóc, dáng người.
4. **Tạo video** — trang *Tạo video*: chọn phong cách, khung hình, mỗi dòng prompt một video → **Tạo & chạy**. Bấm một dòng trong hàng
   đợi để xem, tải xuống, tạo lại hoặc chỉnh sửa.

Hướng dẫn đầy đủ từng mục: trang **Hướng dẫn** trong app; trên Windows còn có menu Start → **Hướng dẫn sử dụng iMuse** (mở bằng
trình duyệt, đọc được cả khi không có mạng).

## iMuse làm được gì

### Tạo video & ảnh hàng loạt, nhiều tài khoản chạy song song

- Mỗi dòng prompt một video hoặc một ảnh; hàng đợi chạy nền, tự tải kết quả về máy; lọc, tìm, tạo lại mục lỗi, tải cả lô thành `.zip`.
- Tới **50 tài khoản làm cùng lúc** (Windows và Mac chip Apple từ 1.4.1; Mac chip Intel tới 12): iMuse gợi ý số nên chạy theo RAM và số nhân của máy, máy
  cạn RAM thì tự tạm ngừng mở thêm. Tài khoản hết lượt, bị đăng xuất, quá giờ hay Muse trục trặc là tự chuyển sang tài khoản khác.
- **Chọn trình duyệt chạy Muse** (bản Windows): Chrome, Edge, Brave, Cốc Cốc, Opera, Vivaldi… iMuse tự dò; thêm bản portable theo đường
  dẫn, hoặc tải **Chromium riêng** một lần bấm. Mỗi tài khoản một trình duyệt riêng, đổi không phải đăng nhập lại. Cửa sổ khi chạy:
  hiện, thu nhỏ hoặc **ẩn hẳn** (không chiếm thanh tác vụ).
- **Giữ nguyên nhân vật** bằng ảnh mẫu, **20 phong cách** (điện ảnh, hoạt hình 3D, cổ trang, thú cưng…), 12 kiểu chuyển động máy quay,
  ảnh tham chiếu `@image1`, `@image2`.
- **Duyệt ảnh trước**: vẽ ảnh xem trước (lượt ảnh rẻ), ưng ảnh nào mới làm video từ ảnh đó. Video hỏng không tính lượt và tự làm lại.
- Trang **Chi phí & hiệu quả**: nhập giá mua tài khoản + proxy để biết giá mỗi video và tài khoản nào làm hiệu quả.
- **Xem trước khi chạy** *(từ 1.3.0)*: trước khi chạy một lô, iMuse báo số lượt sẽ tốn, thời gian ước tính và chia việc cho tài khoản
  làm ổn định hơn; lô từ 20 mục có một mục chạy thăm dò trước, hỏng thì dừng cả lô kèm lý do thay vì đốt lượt.
- **Kiểm chất lượng tự động (QC)** *(từ 1.3.0)*: mỗi video / ảnh làm xong được đo thời lượng, độ to âm thanh, khung đen, đứng hình,
  điểm giống mặt so với ảnh mẫu → **Đạt / Cảnh báo / Không đạt** kèm lý do. Kiểm giống mặt là tuỳ chọn (tải mô hình khoảng 38 MB
  một lần, chạy ngay trên máy).
- **Hồ sơ nhân vật** *(từ 1.3.0)*: ngoài ảnh chính diện, thêm **ảnh góc** (tự nạp hoặc để iMuse tự vẽ, mỗi ảnh tốn 1 lượt ảnh) gửi
  kèm khi tạo, và **khoá trang phục theo từng dự án** để nhân vật mặc đúng một bộ suốt phim.
- **Phim liền mạch** *(từ 1.3.0)*: câu chuyện đủ cảnh thì tự ghép phim; chọn **chuyển cảnh mềm** (hình và tiếng hoà vào nhau 1 giây,
  đầu cuối mờ dần) hoặc cắt thẳng. Làm lại một cảnh thì thẻ câu chuyện báo phim đã cũ.
- **Chi phí theo dự án** *(từ 1.3.0)*: biết mỗi dự án tốn bao nhiêu, xuất CSV theo dự án / tài khoản / ngày.

### Phim từ ảnh — khi Muse không cho làm video (Windows và Mac chip Apple, từ 1.4.0)

Muse có lúc từ chối tạo **video** (báo *«không khả dụng ở khu vực / quốc gia của bạn»*) nhưng vẫn vẽ **ảnh**. Khi đó câu chuyện vẫn ra
phim: *Trợ lý kịch bản* → tab **Câu chuyện & phim** → khối **Phim từ ảnh** trên thẻ câu chuyện.

1. **Vẽ ảnh cho N cảnh** — Muse vẽ một ảnh cho mỗi cảnh, giữ đúng nhân vật theo hồ sơ. Mỗi cảnh tốn **1 lượt ảnh**, không tốn lượt video.
2. **Dựng phim từ ảnh** — iMuse cho ảnh chuyển động theo kiểu máy quay của cảnh (đẩy vào, lia ngang, kéo lên…), đọc câu thoại bằng
   giọng Việt (tự chọn giọng nam / nữ theo nhân vật, hoặc chọn giọng Edge, giọng iCast, cả giọng nhân bản), chèn **phụ đề tiếng Việt**
   và ghép phim theo kiểu chuyển cảnh bạn chọn. Dựng phim không tốn lượt.
3. **Tải phim** hoặc **Tải từng cảnh (.zip)** để đăng lẻ. Cảnh nào đã có video Muse thì phim dùng luôn video đó; ảnh một cảnh chưa ưng
   thì bấm vào ảnh → *Tạo lại* rồi dựng lại.

Đây là ảnh chuyển động nhẹ (zoom, lia), nhân vật không cử động như video Muse.

![Phim từ ảnh: Muse vẽ ảnh từng cảnh, iMuse dựng phim có giọng đọc và phụ đề](anh/phim-tu-anh.jpg)

### VPN của iMuse (Windows và Mac chip Apple, từ 1.4.0)

Trang *Tài khoản Muse* → **VPN của iMuse** → chọn file cấu hình WireGuard (`.conf`) do nhà cung cấp VPN của bạn cấp → bật công tắc.
iMuse nối VPN ngay trong phần mềm, báo IP và nước đang ra mạng, và **chỉ cho cửa sổ Muse đi qua** (các tài khoản không có proxy riêng) —
mạng của cả máy không đổi, không cần quyền quản trị. VPN không nối được thì cửa sổ Muse bị giữ lại chứ không lén ra mạng máy. Khoá
trong file được lưu mã hoá trên máy; lần đầu bật, iMuse tải bộ chạy VPN khoảng 4 MB.

Lưu ý: Muse có thể chặn theo khu vực **đăng ký của tài khoản** chứ không theo IP — khi đó bật VPN vẫn bị báo không khả dụng; dùng tài
khoản đăng ký ở nước Muse đã mở, hoặc làm Phim từ ảnh. Đừng bật / tắt VPN liên tục: tài khoản đổi nước qua lại dễ bị soát lại đăng nhập.

### Workflow bảng node — kéo thả là có phim

Kéo các khối **Nhân vật · Ảnh tham chiếu · Tạo ảnh · Tạo video · Ghép phim** lên bảng rồi nối dây: cảnh sau mở đầu bằng khung cuối cảnh
trước. Bấm **Chạy tất cả** là các khối chạy song song trên nhiều tài khoản, đủ cảnh tự ghép phim. Có mẫu dựng sẵn và nút **AI dựng** từ
một câu ý tưởng.

![Workflow bảng node](anh/workflow.jpg)

### Clone Video bằng link — làm bản gần giống với nhân vật khác

Dán link **TikTok, YouTube (cả Shorts), Facebook, Instagram…** hoặc chọn file trên máy. iMuse tự tải video về, AI xem cả hình lẫn tiếng,
tách từng cảnh (hình ảnh, lời thoại, chữ trên hình, âm thanh). Sau đó dựng lại y hệt, biến tấu nội dung, hoặc bấm **Làm phiên bản mới**
để đổi sang **nhân vật khác** hoặc **bối cảnh khác** mà vẫn giữ nhịp và thời lượng từng cảnh.

*Từ 1.3.0:* mỗi cảnh có ảnh đại diện và mốc giây để duyệt, cảnh nào không cần thì bấm **Tạm bỏ cảnh**; bản phân tích tự
lưu, hôm sau mở lại làm tiếp; «phiên bản mới» lưu thành bản riêng, không đè bản gốc.

![Clone Video](anh/clone-video.jpg)

### Lồng tiếng lại — giữ hình, đổi giọng

AI **tách giọng nói khỏi nhạc nền** ngay trên máy, chép lời từng câu kèm thời gian, dịch sang tiếng Việt / tiếng Anh hoặc viết lại theo
ý bạn, đọc bằng **giọng khác** (giọng Edge miễn phí; giọng VieNeu và giọng nhân bản khi máy có mở iCast) rồi ghép vào đúng video, giữ
nguyên nhạc nền gốc. Muốn thay người trong một cảnh: AI xem hình viết prompt, Muse dựng lại cảnh đó với nhân vật của bạn; hoặc chèn ảnh.

*Từ 1.3.0:* giọng mới được **khớp độ dài từng câu** (nhanh / chậm trong khoảng 10 %, không cắt cụt), câu quá dài thì
gợi ý rút gọn; có **từ điển phát âm** cho tên riêng, từ viết tắt và chọn **sắc thái đọc** cho từng câu.

![Lồng tiếng lại](anh/long-tieng.jpg)

### Trợ lý kịch bản & Shopee AFF Video

- Gõ ý tưởng, chọn skill → AI chia cảnh, khoá nhân vật, viết prompt (kho **2.590 prompt**, 22 skill tiếng Việt). Video dài 5–20 phút cho
  YouTube theo dàn ý.
- Dán link Shopee / TikTok Shop hoặc ảnh sản phẩm → AI viết 3 cảnh chốt đơn kèm caption bán hàng.

### Thư viện của tôi (từ 1.3.0)

Nơi giữ đồ nghề riêng của bạn: **prompt** hay dùng (xếp danh mục, gắn thẻ, ghim, tìm nhanh, nhập / xuất CSV), **phong cách** và **kiểu
máy quay** tự đặt, **mẫu workflow** riêng. Xuất tất cả thành một gói `.imuse-pack.json` để chép sang máy khác hoặc chia sẻ cho người
cùng làm.

### Sửa video bằng câu lệnh (từ 1.3.0)

Có video rồi mà muốn đổi một chỗ? Bấm một video đã xong → **Sửa bằng câu lệnh**, gõ muốn đổi gì — *«đổi nền thành bãi biển lúc hoàng
hôn»*, *«thay áo thành áo dài đỏ»*, *«bỏ chữ trên hình»*. Muse dựng lại video theo yêu cầu và trả về một **video mới**, bản gốc giữ
nguyên: người, trang phục, bối cảnh bạn không nhắc tới được giữ, còn chuyển động và góc mặt có thể khác bản gốc đôi chút. Video quay
sẵn trên máy cũng sửa được: trang *Tạo video* → **Sửa video có sẵn** → kéo file MP4 / MOV / WEBM vào (tối đa 3 phút, file nặng iMuse tự
nén). Mỗi lần sửa tốn 1 lượt video.

### Kết nối AI Agent (MCP & API) (từ 1.3.0)

Cho **Claude Code, Claude Desktop, Cursor, Codex, VS Code, n8n…** tự tạo ảnh / video bằng tài khoản Muse ngay trong lúc làm dự án.

1. iMuse → **Cài đặt → Kết nối AI Agent** → bật công tắc.
2. Chọn ứng dụng của bạn rồi bấm **Chép** đoạn cấu hình.
   - **Claude Code, Cursor, VS Code:** nối bằng **mã ghép 6 số** — không phải chép khoá. Ứng dụng tự mở trang
     *«… muốn kết nối với iMuse»*, gõ mã 6 số đang hiện trong iMuse rồi bấm **Cho phép kết nối**.
   - **Claude Desktop, Codex, n8n:** chọn **Dán khoá API**, đoạn cấu hình đã có sẵn khoá.
3. Nói với agent, ví dụ: *«Dùng iMuse tạo 3 ảnh logo quán cà phê tỉ lệ 1:1 rồi lưu vào thư mục assets của dự án»*.

Agent có 10 lệnh: tình trạng, tạo ảnh, tạo video, ảnh thành video, nối tiếp video, sửa video bằng câu lệnh, xem kết quả (chép file
thẳng vào dự án), danh sách, ghép phim, dừng. Việc agent gửi chạy chung hàng đợi của iMuse — vẫn **song song nhiều tài khoản** — và
tính vào lượt Muse như khi bấm tay.

An toàn: chỉ chạy trên máy bạn (127.0.0.1); mỗi ứng dụng một khoá riêng, có **giới hạn video / ảnh mỗi ngày** (mặc định 30 / 100, tự
sửa được) để agent lỡ chạy lặp cũng không đốt hết lượt; **tạm khoá** hoặc xoá từng ứng dụng bất cứ lúc nào; mục **Agent vừa làm gì**
ghi lại từng lệnh. n8n gọi qua REST (`POST http://127.0.0.1:8095/api/agent/v1/tools/<lệnh>`).

## Mẹo

- Mỗi prompt một hành động chính vừa với thời lượng (8 giây ≈ 2–3 nhịp). Lời thoại 18–22 từ mỗi cảnh, viết dạng `Linh says: "…"`.
- Không yêu cầu Muse viết chữ lên hình — dễ sai chính tả; thêm chữ sau bằng phần mềm dựng.
- Hàng đợi tự tạm dừng khi mọi tài khoản hết lượt; các mục vẫn giữ nguyên, thêm tài khoản rồi bấm *Chạy tiếp*.
- Lần đầu dùng **Lồng tiếng lại**, iMuse tải mô hình tách giọng khoảng 65 MB (cần mạng, chỉ tải một lần).
- Link TikTok báo bị chặn: bật VPN rồi thử lại, hoặc tải video về máy rồi chọn file.
- Muse báo *«không khả dụng ở khu vực / quốc gia của bạn»* khi tạo video: đó là Muse chặn theo khu vực, không phải lỗi trình duyệt hay
  iMuse. Muse chặn theo **từng tài khoản** (cùng một mạng, có tài khoản vẫn làm được): từ 1.4.1 (Windows và Mac chip Apple) iMuse tự chuyển mục
  sang tài khoản khác và tạm không giao video cho tài khoản bị chặn trong 24 giờ (cột *Video* ghi *«chặn khu vực»*). Hết tài khoản làm
  được thì dùng VPN / proxy ở nước Muse đã mở, tài khoản đăng ký ở nước đã mở, hoặc làm **Phim từ ảnh**.
- Trên trang Muse đã có video mà iMuse vẫn ghi *«Muse đang làm»* rồi báo lỗi: bạn đang dùng bản cũ — tải **1.4.2** (Windows, Mac chip
  Apple) và cài đè; bản Mac chip Intel chưa có phần sửa này.
  Trước khi bấm *Thử lại* các cảnh lỗi cũ (tốn thêm lượt), mở cửa sổ Muse xem video đã có trong khung chat chưa.
- Muse đôi khi hỏi lại thay vì làm (kể cả hỏi *«người trong ảnh đã đồng ý cho dùng hình chưa»*): bấm *Thử lại* — tài khoản khác thường
  làm ngay (từ 1.3.0 iMuse tự làm lại một lần rồi mới báo). iMuse không trả lời thay bạn: chỉ dùng ảnh người thật khi họ đã đồng ý.
- AI Agent (Claude, Cursor…) nối vào iMuse **đang mở** — mở iMuse trước rồi mới gọi.
- Thanh **Nhật ký** ở đáy ghi mọi việc iMuse đang làm — bấm *Sao chép* khi cần báo lỗi.

## Tác giả

**Mr. Điện** — góp ý, báo lỗi, muốn thêm tính năng: nhắn qua [Facebook](https://www.facebook.com/dienmoc86) ·
Kênh [YouTube](https://www.youtube.com/@aiconnhangheo)

Thấy iMuse hữu ích thì bấm **Mời cà phê** ở thanh bên trái trong app để ủng hộ tác giả.

---

Repo này chỉ chứa bộ cài và hướng dẫn, không có mã nguồn. iMuse là phần mềm độc lập, không liên kết với Muse; bạn tự chịu trách nhiệm
tuân thủ điều khoản của Muse và chỉ clone / lồng tiếng video mà bạn có quyền sử dụng. iMuse có kèm [FFmpeg](https://ffmpeg.org)
(giấy phép GPL), dùng [yt-dlp](https://github.com/yt-dlp/yt-dlp), [ONNX Runtime](https://onnxruntime.ai) và mô hình tách giọng
UVR-MDX-NET của dự án [Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui). Kiểm giống mặt dùng mô hình YuNet
và SFace của [OpenCV Zoo](https://github.com/opencv/opencv_zoo), chỉ tải về khi bạn bật.
