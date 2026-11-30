# Quy trình clone website bằng HTTrack – Hướng dẫn đầy đủ từ A đến Z

*Phiên bản tài liệu: 22/11/2026 · Công cụ: HTTrack Website Copier (httrack.com) · Áp dụng chính: WinHTTrack trên Windows, kèm lệnh cho Linux/macOS*

> **Lưu ý trước khi bắt đầu:** HTTrack chỉ tải về **phần giao diện công khai (HTML, CSS, JS, ảnh, font, file tải xuống)** mà trình duyệt nhìn thấy. Nó **không** lấy được mã nguồn phía máy chủ (PHP, Node, database, logic đăng nhập, thanh toán...). Phần rủi ro pháp lý nằm ở **mục cuối cùng (Phần 12)** – hãy đọc trước khi dùng kết quả clone vào bất kỳ mục đích nào ngoài học tập/offline cá nhân.

---

## Phần 1. Tổng quan nhanh

| Câu hỏi | Trả lời |
| --- | --- |
| HTTrack là gì? | Phần mềm miễn phí, mã nguồn mở (GPL) để “hút” (mirror) một website về máy, giữ nguyên cấu trúc thư mục và viết lại link thành link nội bộ để duyệt offline. |
| Dùng để làm gì? | Sao lưu website của chính bạn; lưu tài liệu để đọc offline; nghiên cứu cấu trúc HTML/CSS của site được phép tham khảo; lưu trữ site sắp đóng cửa (khi có quyền). |
| Làm tốt với | Website tĩnh, landing page, blog, tài liệu, site WordPress giao diện thông thường. |
| Làm kém/không làm được với | Web app dựng bằng JavaScript (React, Vue, Next, Angular render phía client), nội dung cần đăng nhập, nội dung tải bằng API/AJAX/lazy-load, video streaming, form gửi dữ liệu, giỏ hàng, thanh toán. |
| Giấy phép phần mềm | GPL – dùng miễn phí, nhưng **giấy phép của HTTrack không cấp quyền gì đối với nội dung của website bạn tải**. |

---

## Phần 2. Checklist chuẩn bị TRƯỚC khi clone

Làm đủ 6 bước dưới đây trước khi bấm bất cứ nút nào:

1. **Xác định quyền:** site là của bạn, của khách hàng đã ký hợp đồng cho phép, hay có giấy phép mở (MIT, CC-BY...)? Nếu không thuộc các trường hợp trên, chỉ nên dùng để xem offline cá nhân/nghiên cứu và đọc kỹ Phần 12.
2. **Đọc `robots.txt`:** mở `https://ten-mien.com/robots.txt` trên trình duyệt. Nếu có dòng `Disallow:` cho khu vực bạn định tải, hoặc cấm bot hoàn toàn, đó là tín hiệu rõ ràng chủ site không muốn bị thu thập tự động.
3. **Đọc Điều khoản sử dụng (Terms of Service)** của site: tìm các cụm “scraping”, “crawling”, “automated access”, “copy”.
4. **Ước lượng dung lượng và số trang** (xem Phần 8) để đặt giới hạn hợp lý, tránh tải cả chục GB hoặc làm quá tải máy chủ người ta.
5. **Chuẩn bị ổ đĩa:** còn trống ít nhất **gấp 2–3 lần** dung lượng ước lượng (vì có cache `hts-cache`).
6. **Chọn giờ chạy hợp lý:** ngoài giờ cao điểm của site, và đặt tốc độ thấp (Phần 5) để không gây quá tải.

---

## Phần 3. Tải và cài đặt HTTrack

### 3.1. Windows (WinHTTrack)

1. Vào **https://www.httrack.com** → mục **Download**.
2. Chọn bản **WinHTTrack Website Copier** dạng installer (`httrack_x64-3.49.x.exe` cho Windows 64-bit; có bản 32-bit nếu máy cũ). Chỉ tải từ trang chính thức `httrack.com` để tránh bản giả mạo chứa mã độc.
3. Chạy file `.exe` → **Next** → chọn *I accept the agreement* → **Next** → giữ thư mục cài đặt mặc định (`C:\Program Files\WinHTTrack`) → **Next** → **Install** → **Finish**.
4. Mở từ Start Menu: **WinHTTrack Website Copier**.
5. Đổi ngôn ngữ (tùy chọn): menu **Options → Language preference** (hoặc **Preferences → Language**) → chọn *Tiếng Việt* nếu có. Tài liệu này dùng nhãn tiếng Anh vì ổn định nhất; tên nút có thể khác chữ đôi chút giữa các phiên bản.

### 3.2. Linux

```
sudo apt update
sudo apt install httrack webhttrack
```

- `httrack`: chạy bằng dòng lệnh.
- `webhttrack`: giao diện web (mở trình duyệt, các bước giống WinHTTrack).

### 3.3. macOS

```
brew install httrack
```

Chạy bằng lệnh `httrack` trong Terminal (xem Phần 9).

---

## Phần 4. Quy trình WinHTTrack từng màn hình (chi tiết nút bấm và điền gì)

### Bước 1 – Màn hình Welcome

- Mở WinHTTrack, hiện hộp thoại chào mừng.
- Bấm **Next >>** để tạo project mới.

### Bước 2 – Đặt tên project và thư mục lưu

| Ô | Điền gì | Ví dụ |
| --- | --- | --- |
| **New project name** | Tên không dấu, không khoảng trắng đặc biệt | `demo-site-2026` |
| **Project category** | Tùy chọn, để nhóm project | `ThamKhao` |
| **Base path** | Thư mục gốc chứa các project | `D:\HTTrack` (mặc định `C:\My Web Sites`) |

- Bấm **Next >>**.
- Kết quả sẽ nằm ở: `Base path\Tên project\tên-miền\index.html`.

### Bước 3 – Chọn hành động và nhập địa chỉ web

1. Ô **Action** (danh sách xổ xuống), chọn:
   - **Download web site(s)** – tải mới (chọn mặc định này lần đầu).
   - **Download web site(s) + questions** – vừa tải vừa hỏi khi gặp tình huống lạ.
   - **Get separated files** – chỉ tải các file chỉ định.
   - **Download all sites in pages (multiple mirror)** – nhiều site trong một trang danh sách.
   - **Test links in pages (bookmark test)** – chỉ kiểm tra link có sống không.
   - **Continue interrupted download** – tiếp tục bản tải bị ngắt.
   - **Update existing download** – cập nhật bản đã tải trước đó.
2. Ô **Web Addresses: (URL)**: gõ hoặc dán địa chỉ, ví dụ `https://example.com/`. Nhiều địa chỉ: mỗi địa chỉ một dòng, hoặc bấm **Add URL...** để thêm.
3. Bấm **Add URL...** nếu cần:
   - Ô URL: dán địa chỉ.
   - **Login / Password**: chỉ điền khi site dùng xác thực cơ bản (HTTP Basic Auth) và bạn **có quyền** truy cập. HTTrack không xử lý đăng nhập bằng form hiện đại tốt.
   - Bấm **OK**.
4. Nút **Load URL(s) from a text file**: nạp danh sách URL từ file `.txt` (mỗi dòng một URL).
5. Bấm **Set options...** để vào cấu hình chi tiết (xem Phần 5). **Bước này rất quan trọng, đừng bỏ qua.**
6. Bấm **Next >>**.

### Bước 4 – Màn hình xác nhận trước khi chạy

Có các hộp kiểm:

| Tùy chọn | Ý nghĩa | Khuyến nghị |
| --- | --- | --- |
| **Save settings only, do not launch download now** | Chỉ lưu cấu hình, chưa tải | Bật nếu muốn kiểm tra lại cấu hình trước |
| **Disconnect when finished** | Ngắt mạng khi xong | Tùy |
| **Shutdown PC when finished** | Tắt máy khi xong | Bật nếu tải qua đêm |

- Bấm **Finish** để bắt đầu tải. (Nếu muốn sửa gì, bấm **<< Back**.)

### Bước 5 – Theo dõi quá trình tải

Cửa sổ tiến trình hiển thị: số **bytes saved**, **links scanned**, **time**, **transfer rate**, **files written/updated**, **active connections**, **errors**, kèm danh sách file đang tải.

Các nút thường gặp:

- **Cancel**: dừng hẳn và đóng (có hỏi xác nhận).
- **Pause**: tạm dừng.
- **Skip**: bỏ qua file/liên kết đang tải (khi một file quá lớn hoặc bị treo).
- **Hide**: ẩn cửa sổ xuống thanh tác vụ, tiếp tục chạy ngầm.

### Bước 6 – Hoàn tất

- Hiện thông báo **Mirror finished** (tải xong).
- Bấm **Browse Mirrored Website** để mở bản clone trong trình duyệt, hoặc **View log file** để xem nhật ký, rồi **Finish**.
- Hoặc mở thủ công file `index.html` trong thư mục project.

---

## Phần 5. Chi tiết cửa sổ “Set options...” (các tab cấu hình)

Trong màn hình ở Bước 3 bấm **Set options...** sẽ có các tab. Đây là phần quyết định chất lượng bản clone và độ “lịch sự” với máy chủ.

### 5.1. Tab **Scan Rules** (lọc file được tải/bỏ qua)

- Các hộp kiểm nhanh theo loại file: *Images (gif, jpg, png...)*, *Archives (zip, rar...)*, *Documents*, *Audio/Video*... Bật loại bạn **muốn tải**.
- Ô nhập luật (filter), mỗi dòng một luật:
  - `+` = cho phép; `-` = loại trừ; `*` = ký tự đại diện.

Ví dụ luật hữu ích:

```
+*.css +*.js +*.png +*.jpg +*.jpeg +*.gif +*.svg +*.webp +*.woff +*.woff2
-*.zip -*.rar -*.mp4 -*.avi -*.pdf
-*/wp-admin/* -*/wp-login.php*
-*facebook.com* -*google-analytics.com* -*doubleclick.net*
```

- Muốn lấy cả CDN chứa ảnh/font của site, thêm luật cho phép tên miền CDN, ví dụ `+cdn.example.com/*` hoặc `+fonts.gstatic.com/*`.

### 5.2. Tab **Limits** (giới hạn – dùng để kiểm soát dung lượng)

| Ô | Ý nghĩa | Giá trị gợi ý |
| --- | --- | --- |
| **Maximum mirror depth** | Độ sâu link tính từ trang gốc | `3`–`5` cho site nhỏ; `1`–`2` nếu chỉ lấy vài trang |
| **Maximum external depth** | Độ sâu khi đi ra site khác | `0` (không đi ra ngoài) |
| **Max size of any non-HTML file** | Giới hạn mỗi file không phải HTML | `5000000` (≈5 MB) |
| **Max size of HTML file** | Giới hạn mỗi file HTML | `2000000` (≈2 MB) |
| **Maximum overall size that can be uploaded/scanned** | Tổng dung lượng tối đa của cả lần tải | Đặt theo ước lượng, ví dụ `200000000` (≈200 MB) |
| **Max transfer rate (bytes/second)** | Tốc độ tối đa | `100000`–`250000` (≈100–250 KB/s) để nhẹ máy chủ |
| **Maximum connections/second** | Số kết nối mới mỗi giây | `1`–`2` |
| **Maximum number of links** | Tổng số liên kết tối đa | Ví dụ `5000` |
| **Maximum mirror time** | Thời gian tối đa (giây) | Ví dụ `3600` |

> Đây là **cách an toàn nhất để chặn tải “tràn”**: luôn đặt *Maximum overall size* và *Max transfer rate*.

### 5.3. Tab **Flow control**

| Ô | Gợi ý |
| --- | --- |
| **Number of connections** | `2`–`4` (mặc định 8 là hơi “nặng tay” với site nhỏ) |
| **Timeout** | `30` giây |
| **Retries** | `2`–`3` |
| **Minimum transfer rate / Abandon slow links** | Bật nếu mạng yếu |

### 5.4. Tab **Links**

- **Attempt to detect all links (even in unknown JavaScript/tags)**: bật để HTTrack cố bắt thêm link nằm trong JS. Có thể kéo thêm file không cần thiết, nhưng bản clone đầy đủ hơn.
- **Get HTML files first**: ưu tiên tải HTML trước ảnh, giúp ước lượng cấu trúc nhanh.
- **Test all links (even forbidden ones)**: **nên tắt**, tránh dò các link bị cấm.

### 5.5. Tab **Build** (cách đặt tên và cấu trúc thư mục)

- **Local structure type**: để mặc định (*Default site structure*) để giữ nguyên cấu trúc giống site gốc – thuận tiện nhất khi muốn mở bằng web server cục bộ.
- **No external pages**, **No error pages**: có thể bật để gọn hơn.
- **Hide passwords**, **Hide query strings**: bật để tên file sạch hơn và không lộ thông tin nhạy cảm.
- **Do not purge old files**: bật khi cập nhật để không xóa file cũ.

### 5.5b. Tab **Spider**

| Ô | Gợi ý |
| --- | --- |
| **Accept cookies** | Bật |
| **Check document type** | `If unknown (except /)` |
| **Parse Java files** | Tắt nếu site không dùng Java applet |
| **Follow robots.txt** | `Always` / `Strictly` – **nên giữ tuân thủ**. Chọn *Never* là bỏ qua cấm đoán của chủ site và làm tăng rủi ro pháp lý/kỹ thuật (có thể bị khóa IP) |
| **Browser Identity (User-Agent)** | Dùng chuỗi trình duyệt rõ ràng; tránh giả mạo bot của công cụ tìm kiếm |

### 5.6. Tab **Experts Only**

- **Primary scan rule**: `Store all files` (mặc định). Chọn `Just scan` để quét liên kết mà **không lưu file** (dùng để thăm dò, xem Phần 8).
- **Travel mode** (đi theo thư mục): `Stay on the same directory` / `Can go down only` / `Can go up only` / `Both up & down`.
- **Global travel mode** (phạm vi tên miền):
  - `Stay on the same address` – **an toàn nhất, chỉ đúng tên miền gốc**.
  - `Stay on the same domain` – gồm cả subdomain.
  - `Stay on the same top-level domain` – cả `.com` khác.
  - `Go everywhere on the web` – **tuyệt đối tránh**: sẽ lan sang cả internet, tải vô hạn.
- **Rewrite links**: giữ mặc định để HTTrack viết lại liên kết nội bộ thành đường dẫn tương đối.

### 5.7. Các tab khác

- **Proxy**: điền khi mạng bắt buộc qua proxy.
- **Log, Index, Cache**: bật *Create log files* (để xem lỗi và thống kê), *Make an index*. Cache `hts-cache` cho phép tiếp tục/cập nhật sau này.
- **MIME Types**: ánh xạ loại file đặc biệt (thường để trống).

Sau khi chỉnh xong bấm **OK**.

---

## Phần 6. Ba cấu hình mẫu để chọn nhanh

### Mẫu A – Landing page / site tĩnh nhỏ (1–30 trang)

- URL: trang chủ.
- Depth: `3`; External depth: `0`; Global travel mode: *Same address*.
- Max overall size: `100000000` (100 MB); Max rate: `200000`; Connections: `4`.
- Scan rules: cho phép css, js, ảnh, font; chặn video lớn, zip.

### Mẫu B – Blog/tài liệu nhiều trang (vài trăm trang)

- Depth: `5`–`6`; Max links: `5000`; Max overall: `500 MB`.
- Connections: `2`–`3`; Max rate: `100000`; Retries `3`.
- Chặn các khu vực không cần: `-*/tag/* -*/author/* -*?replytocom=*`.

### Mẫu C – Chỉ lấy 1 trang đơn lẻ (để tham khảo cấu trúc)

- URL: đúng trang cần lấy.
- Depth: `1`; Travel mode: *Stay on the same directory*.
- Scan rules cho phép css/js/ảnh/font; chặn mọi thứ khác.

---

## Phần 7. Xem kết quả và kiểm tra bản clone

1. Mở thư mục project: `Base path\Tên project\`.
   - `index.html` (ở gốc project) – trang liệt kê các site đã tải.
   - Thư mục `tên-miền\` – nội dung site, mở `index.html` trong đó.
   - `hts-log.txt` – nhật ký (xem lỗi, link hỏng).
   - `hts-cache\` – dữ liệu cache để Continue/Update.
2. **Mở bằng trình duyệt**: bấm đúp `index.html`. Link tương đối thường chạy được khi mở trực tiếp file.
3. **Mở bằng web server cục bộ** (khuyến nghị, nhất là khi site dùng đường dẫn tuyệt đối `/assets/...`):
   - Có Python: mở Terminal/CMD trong thư mục site rồi chạy `python -m http.server 8080`, sau đó vào `http://localhost:8080`.
   - Hoặc dùng Live Server (VS Code), XAMPP, Laragon.
4. **Kiểm tra chéo**: so sánh giao diện với site gốc, bấm thử menu, kiểm tra ảnh, font, hiệu ứng.
5. **Đọc `hts-log.txt`**: tìm `Error`, `404`, `403`, `Too Many Requests`, `robots.txt` để biết file nào thiếu.

---

## Phần 8. Cách xem và ước lượng dung lượng clone (trước – trong – sau)

HTTrack **không có nút “tính dung lượng trước”** tuyệt đối chính xác, nên cần kết hợp nhiều cách.

### 8.1. Ước lượng TRƯỚC khi tải

| Cách | Làm thế nào | Cho biết gì |
| --- | --- | --- |
| **Sitemap** | Mở `https://ten-mien.com/sitemap.xml` (hoặc `/sitemap_index.xml`) và đếm số `<url>` | Số trang tối đa |
| **Google `site:`** | Gõ `site:ten-mien.com` trên Google | Số trang đã lập chỉ mục (ước lượng thô) |
| **DevTools của trình duyệt** | Mở một trang → `F12` → tab **Network** → tick *Disable cache* → tải lại → xem dòng cuối “**x MB transferred / y MB resources**” | Dung lượng **1 trang điển hình** (gồm cả ảnh, JS, CSS) |
| **Công thức** | `Tổng ≈ số trang × dung lượng trang điển hình × 0,5` | Hệ số 0,5 vì ảnh, CSS, JS dùng chung giữa các trang nên không bị tải lặp |

Ví dụ: 200 trang × 3 MB × 0,5 ≈ **300 MB**. Nếu trang có nhiều ảnh lớn hoặc video, cộng thêm.

### 8.2. “Chạy thử” để thăm dò (dry run)

1. Trong **Set options → Experts Only**, đặt **Primary scan rule = `Just scan`**.
2. Đặt **Limits → Maximum number of links** vừa phải, ví dụ `2000`.
3. Chạy. HTTrack chỉ quét liên kết để lập bản đồ, **không lưu file** về máy.
4. Mở `hts-log.txt` và nhìn số liên kết/tệp phát hiện được để ước lượng quy mô site.
5. Sau đó đổi lại **Store all files** và chạy tải thật.

> Cách này cho biết **số lượng liên kết** khá tốt, nhưng **kích thước byte** chỉ gần đúng. Dùng kèm công thức ở 8.1.

### 8.3. Theo dõi TRONG LÚC tải

Trên cửa sổ tiến trình:

- **Bytes saved**: dung lượng đã lưu (cập nhật liên tục).
- **Links scanned**: dạng `đã quét / tổng phát hiện (+đang chờ)`. Tổng này tăng dần khi HTTrack phát hiện thêm liên kết, nên dùng để ước lượng tiến độ.
- **Transfer rate**: tốc độ hiện tại.
- **Files written / Files updated / Errors**: số file đã ghi, đã cập nhật, lỗi.

**Cách phòng vệ dung lượng:** đã đặt **Maximum overall size** ở Phần 5.2 thì HTTrack sẽ tự dừng khi chạm trần. Nếu thấy *Bytes saved* tăng nhanh bất thường (ví dụ vượt 1 GB), bấm **Cancel** rồi siết lại filter.

### 8.4. Kiểm tra SAU khi tải

- **Chuột phải thư mục project → Properties** (Windows) hoặc `du -sh thu-muc` (Linux/macOS) để xem dung lượng thực.
- Cuối `hts-log.txt` có dòng tổng kết (số liên kết quét, số file ghi, tổng byte, tốc độ trung bình, số lỗi).
- Muốn giảm dung lượng: xóa thư mục `hts-cache` (mất khả năng Continue/Update), loại bỏ video/zip, nén ảnh.

---

## Phần 9. Dùng HTTrack bằng dòng lệnh (CLI)

Cú pháp cơ bản:

```
httrack "https://example.com/" -O "D:/HTTrack/demo" "+*.example.com/*" -v
```

Bản “lịch sự” đầy đủ hơn:

```
httrack "https://example.com/" -O "D:/HTTrack/demo" \
  "+*.example.com/*" "-*/wp-admin/*" \
  -r4 -c3 -A150000 -%c2 -m5000000 -M300000000 -s2 -v
```

| Tham số | Ý nghĩa |
| --- | --- |
| `-O <thư mục>` | Thư mục lưu project |
| `"+mẫu"` / `"-mẫu"` | Luật cho phép/loại trừ (giống Scan Rules) |
| `-r4` | Độ sâu tối đa 4 |
| `-c3` | 3 kết nối đồng thời |
| `-A150000` | Tốc độ tối đa ≈150 KB/s |
| `-%c2` | Tối đa 2 kết nối mới mỗi giây |
| `-m5000000` | Giới hạn mỗi file không phải HTML ≈5 MB |
| `-M300000000` | Tổng dung lượng tối đa ≈300 MB |
| `-s2` | Luôn tuân thủ `robots.txt` (0 = bỏ qua, 1 = nếu không chắc, 2 = luôn) |
| `-p0` | Chỉ quét, không lưu file (chạy thử) |
| `-v` | Hiển thị chi tiết |
| `--update` / `--continue` | Cập nhật / tiếp tục bản trước (chạy lại trong cùng thư mục `-O`) |

Dùng `httrack --help` để xem toàn bộ tham số của phiên bản đang cài.

---

## Phần 10. Xử lý lỗi thường gặp

| Triệu chứng | Nguyên nhân thường gặp | Cách xử lý |
| --- | --- | --- |
| Chỉ tải được 1 trang `index.html` trắng | Site dựng bằng JavaScript (SPA) | HTTrack không render JS. Thử *Links → Attempt to detect all links*, hoặc dùng công cụ khác (SingleFile, trình duyệt headless) |
| Lỗi `403 Forbidden` / `Mirror error` | Máy chủ chặn bot/chặn User-Agent | Giảm tốc độ, giảm kết nối; **không** giả mạo bot công cụ tìm kiếm; xem lại quyền của bạn. Nếu bị chặn có chủ ý thì nên dừng |
| `Too many requests / 429` | Tải quá nhanh | Giảm `-c`, `-A`, `-%c`; chạy lại sau vài giờ |
| Hình ảnh, font mất | Nằm ở tên miền CDN khác | Thêm luật `+cdn.example.com/*` hoặc nâng *External depth* nhẹ |
| Giao diện vỡ khi mở file trực tiếp | Dùng đường dẫn tuyệt đối `/assets/...` | Chạy bằng web server cục bộ (Phần 7, mục 3) |
| Link trỏ về site gốc | Link bị viết thành tuyệt đối/ngoài phạm vi | Xem lại *Travel mode*, *Scan rules*, hoặc tìm-và-thay thế trong thư mục clone |
| Tải mãi không dừng | Lỗi vòng lặp URL, lịch/calendar vô hạn, tham số tìm kiếm | Đặt *Max links*, *Max time*, loại trừ `-*?*` hoặc `-*calendar*` |
| Dung lượng quá lớn | Video/ảnh gốc nặng | Tăng bộ lọc loại trừ; đặt *Max size of any non-HTML file* |
| Tải bị ngắt giữa chừng | Mất mạng/tắt máy | Chạy lại, chọn **Continue interrupted download** trong cùng project |

---

## Phần 11. Quy trình khuyến nghị tổng hợp (bản rút gọn để làm theo)

1. **Xác định quyền** sử dụng nội dung → đọc `robots.txt` và Terms.
2. **Ước lượng dung lượng** (sitemap + DevTools + công thức) → đặt trần dung lượng.
3. Cài WinHTTrack từ `httrack.com`.
4. **New project**: đặt tên, Base path → **Next**.
5. Action = *Download web site(s)* → dán URL → **Set options...**.
6. Cấu hình: Limits (depth, tổng dung lượng, tốc độ), Flow control (2–4 kết nối), Scan rules, Spider (*Follow robots.txt = Always*), Experts (*Same address*).
7. (Tùy chọn) Chạy thử bằng *Just scan*.
8. Chạy thật → **Finish** → theo dõi *Bytes saved*, *Links scanned*, *Errors*.
9. **Browse Mirrored Website**, đọc `hts-log.txt`, so sánh với site gốc.
10. Chạy bằng web server cục bộ để kiểm tra đầy đủ; sao lưu thư mục project.
11. Nếu định dùng lại phần nào: **dừng lại và đọc Phần 12**.

---

## Phần 12. Rủi ro pháp lý khi clone một website tìm thấy trên Google

> **Miễn trừ:** Đây là thông tin tham khảo tổng quát, không phải tư vấn pháp lý. Pháp luật sở hữu trí tuệ ở Việt Nam đã được cập nhật (Luật Sở hữu trí tuệ sửa đổi năm 2025) và đang có nhiều văn bản hướng dẫn mới; hãy xác minh lại văn bản hiện hành hoặc hỏi luật sư trước khi sử dụng bản clone cho mục đích thương mại.

### 12.1. Nguyên tắc cốt lõi

- **Xuất hiện trên Google không có nghĩa là miễn phí hay được phép sao chép.** Google chỉ lập chỉ mục để người dùng *xem*, không cấp quyền *sao chép, sửa, phân phối, bán lại*.
- Nội dung website thường được bảo hộ **quyền tác giả tự động** ngay khi được tạo ra, không cần đăng ký: văn bản, hình ảnh, thiết kế giao diện, bố cục, mã HTML/CSS/JS, video, nhạc, font có bản quyền, logo.
- **Clone để xem offline cho riêng mình** ít rủi ro hơn nhiều so với **đăng lại, chỉnh sửa, bán, cho khách hàng dùng, hoặc chạy như một website công khai**. Rủi ro tăng mạnh theo mức độ công khai và mục đích thương mại.

### 12.2. Các nhóm rủi ro chính

| Nhóm rủi ro | Mô tả | Mức độ thường gặp |
| --- | --- | --- |
| **Vi phạm quyền tác giả (dân sự)** | Sao chép, đăng lại nội dung/thiết kế/mã nguồn khi chưa được phép. Chủ thể quyền có thể yêu cầu gỡ bỏ, xin lỗi công khai, bồi thường thiệt hại hoặc hoàn trả lợi nhuận thu được. | Cao nếu công khai hoặc kinh doanh |
| **Xử phạt hành chính** | Có thể bị phạt tiền, buộc gỡ bỏ, tịch thu tang vật/phương tiện vi phạm theo nghị định xử phạt hành chính về sở hữu trí tuệ hiện hành (ví dụ Nghị định 341/2025 được báo chí pháp lý nhắc đến). | Trung bình |
| **Trách nhiệm hình sự (Điều 225 BLHS)** | Cố ý sao chép hoặc phân phối tác phẩm đến công chúng **nhằm mục đích thương mại** mà không được phép; theo các bài phân tích pháp lý, ngưỡng cấu thành bắt đầu từ thu lợi bất chính khoảng **50 triệu đồng** (hoặc các mức thiệt hại/giá trị hàng vi phạm tương ứng), và khung nặng hơn khi có tổ chức, nhiều lần, thu lợi từ khoảng 300 triệu đồng trở lên hoặc thiệt hại rất lớn. Pháp nhân thương mại cũng có thể là chủ thể. | Thấp với người dùng cá nhân, nhưng **thực tế đang bị siết chặt** (năm 2026 đã có đợt cao điểm của Chính phủ/Bộ Công an và nhiều vụ khởi tố về xâm phạm quyền tác giả) |
| **Xâm phạm nhãn hiệu (Điều 226 BLHS và dân sự/hành chính)** | Dùng logo, tên thương hiệu, nhận diện của người khác khiến khách hàng nhầm lẫn; bán hàng hóa/dịch vụ mang dấu hiệu giả mạo. | Cao nếu giữ nguyên tên/logo thương hiệu gốc |
| **Cạnh tranh không lành mạnh / lừa dối** | Clone giao diện và nội dung của đối thủ để gây nhầm lẫn, hoặc dựng site giả mạo thương hiệu/ngân hàng (có thể bị coi là lừa đảo, **nghiêm trọng hơn nhiều**). | Cao |
| **Vi phạm Điều khoản sử dụng, `robots.txt`** | Bị coi là vi phạm hợp đồng sử dụng; bị chặn IP, khóa tài khoản, gửi thư cảnh báo hoặc khởi kiện dân sự. Bỏ qua `robots.txt` làm tăng lập luận “cố ý”. | Trung bình |
| **Truy cập trái phép / gây quá tải hệ thống** | Vượt rào xác thực, lách chặn, hoặc tải ồ ạt khiến máy chủ chậm/sập có thể bị coi là truy cập trái phép hoặc gây ảnh hưởng hệ thống. | Thấp–Trung bình; tăng nếu cố tình lách chặn |
| **Dữ liệu cá nhân** | Trang chứa tên, ảnh, số điện thoại, email, đánh giá của khách hàng… nếu đăng lại có thể vi phạm quy định bảo vệ dữ liệu cá nhân (Việt Nam và các luật nước ngoài như GDPR nếu liên quan người dùng EU). | Trung bình |
| **Gỡ bỏ theo thông báo quốc tế (DMCA...)** | Chủ site/chủ bản quyền gửi yêu cầu gỡ tới nhà cung cấp hosting, Cloudflare, Google, mạng xã hội, cơ quan đăng ký tên miền; site clone có thể bị gỡ, tên miền bị đình chỉ, tài khoản hosting bị khóa. | Rất thường gặp |
| **Giấy phép của thành phần bên thứ ba** | Plugin, theme, font, ảnh stock, thư viện JS trong site gốc có giấy phép riêng (GPL, thương mại, cấm phân phối lại). Clone và phân phối lại có thể vi phạm nhiều giấy phép cùng lúc. | Trung bình–Cao với theme/plugin trả phí |

### 12.3. Tình huống sử dụng và mức rủi ro

| Mục đích | Mức rủi ro | Ghi chú |
| --- | --- | --- |
| Clone **site của chính bạn** hoặc site khách hàng đã ký hợp đồng cho phép | Thấp | Nên có văn bản xác nhận quyền |
| Clone site có giấy phép mở (MIT, CC-BY, CC0…) | Thấp | Tuân thủ điều kiện ghi công, giữ nguyên thông báo bản quyền |
| Lưu offline để đọc cá nhân, không đăng lại | Thấp–Trung bình | Vẫn nên tôn trọng `robots.txt`, giảm tốc độ tải |
| Nghiên cứu cấu trúc rồi **tự viết lại** nội dung, mã nguồn, thiết kế, hình ảnh | Thấp–Trung bình | Chỉ học ý tưởng, không giữ lại nội dung/mã gốc; đây là cách an toàn nhất để “lấy cảm hứng” |
| Đăng lại công khai bản clone (dù miễn phí) | **Cao** | Sao chép/phân phối đến công chúng |
| **Đổi tên/logo rồi bán lại, cho thuê, giao cho khách như sản phẩm của mình** | **Rất cao** | Rủi ro dân sự, hành chính, thậm chí hình sự nếu có thu lợi đáng kể; đổi logo không xóa được vi phạm quyền tác giả |
| Giả mạo thương hiệu/dịch vụ (ngân hàng, thương mại điện tử…) | **Nghiêm trọng** | Có thể cấu thành tội phạm lừa đảo, không chỉ là vi phạm bản quyền |
| Bỏ qua `robots.txt`, lách chặn, giả User-Agent, tải ồ ạt | Cao | Làm xấu đi vị thế pháp lý nếu xảy ra tranh chấp |

### 12.4. Cách giảm rủi ro (checklist)

- [ ] Có **giấy phép/văn bản đồng ý** của chủ sở hữu, hoặc nội dung thuộc giấy phép mở và bạn tuân thủ điều kiện.
- [ ] Đã đọc **Terms of Service** và `robots.txt`; HTTrack đặt *Follow robots.txt = Always*.
- [ ] Giới hạn tốc độ, số kết nối, dung lượng để **không gây quá tải** máy chủ.
- [ ] **Không** dùng nguyên văn nội dung, hình ảnh, logo, tên thương hiệu, mã nguồn của người khác trong sản phẩm của mình.
- [ ] Nếu làm sản phẩm thương mại: **tự thiết kế lại, tự viết nội dung, dùng ảnh/font có giấy phép**; chỉ tham khảo bố cục chung.
- [ ] Xóa mã theo dõi (analytics, pixel quảng cáo), form liên hệ và key API của chủ site gốc khỏi bản clone nếu có dùng vào mục đích hợp lệ.
- [ ] Không lưu/đăng lại dữ liệu cá nhân của người khác.
- [ ] Lưu lại bằng chứng quyền sử dụng (email đồng ý, hợp đồng, giấy phép).
- [ ] Nhận được thông báo gỡ bỏ (takedown)? **Gỡ ngay** và liên hệ luật sư; không tranh cãi công khai.
- [ ] Dự án có giá trị thương mại hoặc đối tượng là thương hiệu lớn: **hỏi luật sư sở hữu trí tuệ trước khi triển khai**.

### 12.5. Kết luận

HTTrack là công cụ hợp pháp; **rủi ro nằm ở cách bạn dùng nội dung đã tải**. Dùng cho site của bạn, site được phép, hoặc để lưu xem offline là mức an toàn nhất. Đăng lại, đổi nhãn rồi bán, hoặc giả mạo thương hiệu là những hành vi có rủi ro pháp lý cao và có thể bị gỡ bỏ, bồi thường, xử phạt hoặc truy cứu trách nhiệm hình sự tùy quy mô.
