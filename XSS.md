Task 2

## Tóm tắt

- **XSS** = chèn script độc hại để nó chạy trên trình duyệt của **người dùng khác** (tấn công phía client).
- **SOP**: origin = **protocol + hostname + port**. Khác một trong ba là khác origin, và script không đọc được dữ liệu của nhau.
- **XSS lách được SOP** vì script chạy **ngay trong origin của trang bị lỗi**, nên có toàn quyền như code của trang (đọc cookie, DOM, gửi request...).
- **Hàm JS hay dùng**:
  - `alert()`: chứng minh XSS (PoC)
  - `console.log()`: debug
  - `btoa()` / `atob()`: mã hóa / giải mã Base64, giúp né khoảng trắng và ký tự đặc biệt
  - `document.cookie`: mục tiêu đánh cắp phổ biến
- **3 loại XSS**:
  - **Reflected**: input trả ngược lại ngay (vd: ô tìm kiếm)
  - **Stored**: lưu trong DB, ảnh hưởng mọi người xem (vd: review sản phẩm), nguy hiểm nhất
  - **DOM-based**: xảy ra hoàn toàn phía client, không qua server, ít gặp nhất

## Cần lưu ý

- **Payload phụ thuộc trình duyệt**: chạy trên Chrome chưa chắc chạy trên Firefox/Safari, nên hãy test trên trình duyệt giống của nạn nhân.
- **Phím tắt mở Console**: Firefox `Ctrl+Shift+K`, Chrome `Ctrl+Shift+J`, Safari `Cmd+Opt+J`.
- **Mẹo nhớ**: Reflected: bật lại ngay. Stored: nằm trong DB. DOM: chỉ ở trình duyệt.


Task 3

## Tóm tắt

- **XSS nguy hiểm vì khai thác lòng tin** của người dùng vào một website hợp pháp: nạn nhân chạy script độc hại mà không hề biết.
- **Nguyên nhân gây ra XSS**:
  - **Thiếu kiểm tra và làm sạch input** (input validation/sanitization): dữ liệu người dùng nhập được đưa thẳng vào HTML động.
  - **Thiếu mã hóa output** (output encoding), là **nguyên nhân hàng đầu**:
    - HTML: phải encode `<`, `>`, `"`, `'`, `&`
    - JavaScript: phải escape `'`, `"`, `\`
  - **Cấu hình security header sai**: CSP (Content Security Policy) quá lỏng, hoặc dùng `unsafe-inline` / `unsafe-eval`.
  - **Framework/ngôn ngữ cũ**: không có cơ chế chống XSS hoặc còn lỗi chưa vá. Framework hiện đại tự động escape.
  - **Thư viện bên thứ ba**: có thể mang XSS vào dù code chính của app an toàn.
- **Hậu quả của XSS**:
  - **Session hijacking**: đánh cắp session cookie để mạo danh nạn nhân.
  - **Phishing / đánh cắp thông tin đăng nhập**: hiện form login giả (vd: hộp thoại giả yêu cầu kết nối ví crypto).
  - **Social engineering**: pop-up/alert trông hợp lệ để dụ người dùng bấm link độc.
  - **Thay đổi nội dung / deface**: sửa giao diện trang, làm hại uy tín công ty.
  - **Đánh cắp dữ liệu** (data exfiltration): lấy mọi thông tin hiển thị trên trình duyệt (dữ liệu cá nhân, tài chính).
  - **Cài malware**: phát tán malware qua drive-by download.

## Cần lưu ý

- **Input validation và output encoding là hai lớp khác nhau**, cần làm cả hai. Riêng output encoding sai là lý do phổ biến nhất gây XSS.
- **Ký tự cần nhớ**: HTML là `< > " ' &`, JavaScript là `' " \`.
- **Khi pentest, kiểm tra header CSP**: nếu thấy `unsafe-inline` hoặc `unsafe-eval` thì khả năng khai thác XSS cao hơn.
- **Đừng bỏ qua thư viện bên thứ ba** và framework cũ khi tìm XSS.
- **Mục tiêu khai thác phổ biến nhất** là `document.cookie`, dùng để chiếm session.


Task 4

## Tóm tắt

- **Reflected XSS**: script độc hại được **phản chiếu lại** trình duyệt người dùng, thường qua **URL được chế sẵn** hoặc form submit.
- **Kịch bản tấn công**: kẻ tấn công nhúng script vào URL rồi gửi cho nạn nhân. Nạn nhân bấm vào link, và script chạy trên trình duyệt của họ.
- **Dấu hiệu lỗi điển hình**: trang kết quả tìm kiếm hiển thị **nguyên văn** từ khóa người dùng nhập.
- **Payload PoC**: `?q=<script>alert(document.cookie)</script>`. Nếu hiện alert chứa cookie thì trang bị lỗi.
- **Cách sửa**: sanitize hoặc HTML-encode input trước khi đưa ra trang, vd `<script>` thành `&lt;script&gt;`.

### Code lỗi và cách sửa theo ngôn ngữ

| Ngôn ngữ | Lấy tham số `q` | Code lỗi | Cách sửa |
|---|---|---|---|
| PHP | `$_GET['q']` | `echo` thẳng ra HTML | `htmlspecialchars()` |
| Node.js (Express) | `req.query.q` | `res.send()` nối chuỗi thẳng | `sanitizeHtml()` (thư viện `sanitize-html`) hoặc `escapeHtml()` |
| Python (Flask) | `request.args.get("q")` | `return f"...{query}"` | `html.escape()` (alias của `markupsafe.escape()`) |
| C# (ASP.NET) | `Request.QueryString["q"]` | `Response.Write()` nối chuỗi thẳng | `HttpUtility.HtmlEncode()` |

## Cần lưu ý

- **Bản chất lỗi luôn giống nhau**: lấy input từ URL rồi **đưa thẳng vào response** mà không sanitize/escape.
- **Tìm lỗi thì khó, sửa thì dễ**: chỉ cần encode output.
- **Sanitize khác escape**:
  - **Sanitize** (`sanitizeHtml()`): **xóa** các thẻ/thuộc tính nguy hiểm như `<script>`.
  - **Escape/Encode** (`htmlspecialchars()`, `escapeHtml()`, `html.escape()`, `HtmlEncode()`): **chuyển** ký tự `< > & " '` thành HTML entity, nên script hiển thị như chữ thường và không chạy.
- **URL chứa payload trông vô hại** với người dùng bình thường, vì vậy Reflected XSS thường đi kèm phishing (gửi link).
- **Khi pentest**: thử chèn payload vào mọi tham số được hiển thị lại trên trang (ô tìm kiếm, thông báo lỗi, tham số URL...).


Task 5

## Tóm tắt

- **Mục tiêu**: copyparty (file server) bản lỗi, dính Reflected XSS **CVE-2023-38501** (đã vá ở bản 1.8.7).
- **Payload**: `?k304=y%0D%0A%0D%0A%3Cimg+src%3Dcopyparty+onerror%3Dalert(1)%3E`
- **Sau khi URL-decode**:

  ```
  ?k304=y\r\n\r\n<img src=copyparty onerror=alert(1)>
  ```

### Giải mã từng phần

| Đoạn encode | Giải mã | Ý nghĩa |
|---|---|---|
| `k304=y` | `k304=y` | Tham số hợp lệ của copyparty, server ghi giá trị này vào header `Set-Cookie` |
| `%0D%0A` | `\r\n` (CRLF) | Xuống dòng trong HTTP |
| `%0D%0A%0D%0A` | `\r\n\r\n` | Hai lần CRLF đánh dấu **hết phần header, bắt đầu phần body** |
| `%3C` / `%3E` | `<` / `>` | Mở/đóng thẻ HTML |
| `+` | dấu cách | Dấu cách trong query string |
| `%3D` | `=` | Dấu bằng |

### Vì sao payload chạy được

1. Server lấy giá trị `k304` và **đưa thẳng vào header** `Set-Cookie` mà không lọc ký tự CRLF (đây là lỗi **CRLF injection**).
2. Chuỗi `\r\n\r\n` làm trình duyệt hiểu là **header đã kết thúc**, nên phần phía sau bị coi là **nội dung HTML** của trang (HTTP response splitting).
3. Phần body bị chèn là `<img src=copyparty onerror=alert(1)>`:
   - `src=copyparty` không phải ảnh hợp lệ, nên tải ảnh **chắc chắn lỗi**.
   - Lỗi tải ảnh kích hoạt `onerror`, và `alert(1)` chạy.
4. Script chạy trong origin của copyparty nên có thể đọc cookie hoặc thao tác thay người dùng (như Task 2 đã nói về SOP).

## Cần lưu ý

- **Reflected XSS không chỉ nằm trong HTML body**: input bị phản chiếu vào **HTTP header** cũng nguy hiểm nếu không lọc `\r\n`.
- **`%0D%0A` = CRLF**: khi thấy tham số được ghi vào header (cookie, redirect `Location`...), thử chèn `%0D%0A`.
- **`<img src=x onerror=...>`** là payload kinh điển thay cho `<script>`: ngắn, không cần thẻ đóng, và hay qua được bộ lọc chỉ chặn chữ `script`.
- **Luôn URL-encode payload** khi đặt vào URL, nếu không các ký tự đặc biệt sẽ bị trình duyệt/server hiểu sai.
- **Kiểm tra version** của phần mềm mục tiêu, rồi tra CVE và exploit có sẵn (Exploit-DB, GitHub advisory) trước khi tự viết payload.


Task 6

## Tóm tắt

- **Stored XSS (Persistent XSS)**: input của người dùng được **lưu vào DB**, sau đó được nhúng vào trang web hiển thị cho **người dùng khác** mà không sanitize/escape.
- **Nơi hay gặp**: bình luận, bài viết forum, review sản phẩm, thông tin profile.
- **Kịch bản**: kẻ tấn công đăng comment chứa script. Mỗi người mở trang xem comment đó đều bị script chạy trên trình duyệt (đánh cắp cookie, thực hiện hành động thay người dùng...).
- **Cách phòng chống**:
  - **Validate và sanitize input**: đặt quy tắc chặt (vd: username chỉ chữ và số, tuổi chỉ số nguyên).
  - **Escape output**: encode `<`, `>`, `&`... khi hiển thị trong HTML.
  - **Encode theo ngữ cảnh**: trong HTML dùng HTML encoding, trong JavaScript dùng JavaScript encoding, trong URL dùng URL encoding (percent-encoding).
  - **Phòng thủ nhiều lớp** (defence in depth): luôn validate phía server, không chỉ dựa vào validate phía client.

### Code lỗi và cách sửa theo ngôn ngữ

| Ngôn ngữ | Code lỗi | Sửa XSS (khi hiển thị) | Sửa SQLi (khi lưu, ngoài phạm vi room) |
|---|---|---|---|
| PHP | `echo $row['comment']` | `htmlspecialchars()` | `mysqli_real_escape_string()` |
| Node.js | `` html += `<li>${comment}</li>` `` | `sanitizeHtml()` (giữ thẻ an toàn như `<b>`, `<i>`, xóa `<script>`...) | |
| Python (Flask) | `'<div>' + c.content + '</div>'` | `markupsafe.escape()` | |
| C# (ASP.NET) | `Response.Write(reader["Comment"])` | `HttpUtility.HtmlEncode()` | Parameterized query: `Parameters.AddWithValue()` |

## Cần lưu ý

- **Khác Reflected ở chỗ**: không cần dụ nạn nhân bấm link. Script nằm sẵn trong DB và **tự chạy với mọi người xem trang**, nên phạm vi ảnh hưởng rộng hơn.
- **Escape ở bước hiển thị (output)** là chỗ chặn XSS chính. Dữ liệu có thể lưu nguyên văn trong DB, miễn là được escape trước khi gửi ra trình duyệt.
- **Code lưu comment thường dính cả SQL injection**: nối chuỗi thẳng vào câu SQL. Cách sửa chuẩn là parameterized query.
- **Bảng HTML entity cần nhớ**: `&` thành `&amp;`, `<` thành `&lt;`, `>` thành `&gt;`, `'` thành `&#39;`, `"` thành `&quot;`.
- **Khi pentest**: thử chèn payload vào mọi chỗ dữ liệu được lưu và hiển thị lại cho người khác (comment, tên hiển thị, profile, tiêu đề bài viết...). Sau đó mở trang bằng tài khoản khác để kiểm tra script có chạy không.
- **Lưu ý về code "đã sửa" của Flask** trong bài:
  - `from flask import escape` đã bị đánh dấu deprecated từ Flask 2.3 và bị xóa ở Flask 3.0, nên chỉ dùng `from markupsafe import escape`.
  - `escape()` không escape `{{ }}`, mà nội dung vẫn được đưa vào `render_template_string()`, nên vẫn có nguy cơ **SSTI** (Server-Side Template Injection). Cách an toàn hơn là dùng template có sẵn với `{{ c.content }}` (Jinja2 tự escape).


Task 7

## Tóm tắt

- **Mục tiêu**: Hospital Management System bản cũ, dính Stored XSS **CVE-2021-38757**. Chỗ lỗi nằm ở `contact.php`.
- **Nguyên nhân**: trường message (`txtMsg`) từ form Contact được lưu thẳng vào bảng `contact` trong DB mà **không sanitize**.
- **Đường đi của lỗi**: khách gửi form Contact → dữ liệu lưu vào DB → Receptionist (admin) đăng nhập và xem tin nhắn → nội dung được render mà không escape nên script chạy trên trình duyệt của họ.
- **Điểm mấu chốt**: người gửi form **không cần đăng nhập**, nhưng payload lại chạy trên phiên của **tài khoản quyền cao hơn** (lễ tân/admin) khi họ mở trang quản lý tin nhắn.

## Cần lưu ý

- **Đây là kiểu Blind XSS**: kẻ tấn công không tự thấy nơi payload chạy (trang admin), nên để kiểm chứng thực tế người ta thường dùng payload gọi về server của mình thay vì chỉ `alert()`.
- **Nguy hiểm vì chênh lệch quyền**: input từ người ẩn danh nhưng được hiển thị cho admin, nên XSS ở đây có thể dẫn tới chiếm phiên quản trị.
- **Code lỗi kép**: `$_POST[...]` được nối thẳng vào câu SQL `insert`, nên trang vừa dính Stored XSS vừa dính **SQL injection**. Khi đánh giá cần thử cả 4 trường (name, email, phone, message).
- **Bài học phòng chống**:
  - Escape khi hiển thị: bọc dữ liệu bằng `htmlspecialchars()` trước khi echo ra trang admin.
  - Chống SQLi: dùng prepared statement / parameterized query thay vì nối chuỗi.
  - Mọi input hiển thị cho người khác (kể cả nội bộ) đều phải coi là không tin cậy.


Task 8

## Tóm tắt

- **DOM-based XSS**: lỗ hổng xảy ra **hoàn toàn trong trình duyệt**, dữ liệu không đi lên server rồi quay lại. JavaScript phía client lấy input (vd từ URL) và chèn vào trang một cách không an toàn.
- **Ngày càng hiếm**: vì trình duyệt hiện đại đã tăng cường bảo mật, DOM-based XSS khó khai thác hơn nhiều so với Reflected/Stored.
- **DOM (Document Object Model)** là gì:
  - Giao diện lập trình biểu diễn trang web dưới dạng **cây** (tree) các node.
  - Cho phép dùng JavaScript truy cập và thay đổi các phần của trang.
  - Xem cây DOM: mở Developer Tools, tab **Inspector** (Firefox: `Ctrl + Shift + I`).
  - Thao tác bằng JS: `document.createElement()` tạo phần tử, `element.append()` thêm con.
- **Ví dụ trang tĩnh bị lỗi**: JS lấy `?name=` từ URL rồi `document.write("Hello, " + name)`.
  - Nhập `?name=<script>alert("XSS")</script>` → script được thêm vào cây DOM và chạy.
  - **Server không đóng vai trò gì**, lỗi nằm ở `document.write()` chèn input thẳng vào DOM.
- **Cách sửa**: không dùng `document.write()` với input; thay bằng `textContent` (không render HTML) và/hoặc escape input bằng `encodeURIComponent()`.

## Cần lưu ý

- **Khác Reflected/Stored ở chỗ**: payload có thể **không bao giờ được gửi lên server**. Phần sau dấu `#` (fragment) trong URL không gửi lên server, nên log phía server có thể không thấy gì.
- **Nguồn (source) và đích (sink)**:
  - **Source** = nơi lấy dữ liệu người dùng: `location.search`, `location.hash`, `document.URL`, `URLSearchParams`...
  - **Sink** = nơi dữ liệu được ghi ra nguy hiểm: `document.write()`, `innerHTML`, `eval()`, `element.outerHTML`...
  - Lỗi xảy ra khi source chảy vào sink mà không được làm sạch.
- **Sink an toàn vs nguy hiểm**: `textContent` an toàn (hiển thị dạng chữ, không chạy HTML); `innerHTML` / `document.write()` nguy hiểm (render HTML).
- **`encodeURIComponent()` không phải cách escape HTML đúng** cho mọi ngữ cảnh — nó dành cho URL. Cách an toàn chính trong ví dụ là dùng `textContent`. Khi cần chèn HTML thì dùng hàm escape HTML đúng.
- **Khi pentest**: tìm đoạn JS đọc URL (`location.*`) rồi ghi vào DOM; thử payload qua tham số URL và cả qua fragment `#`.


Task 9

## Tóm tắt

- **Ngữ cảnh (context) quyết định payload**: phải biết input rơi vào đâu để thoát ra đúng cách. Có 3 ngữ cảnh chính:

| Ngữ cảnh | Vị trí | Payload mẫu |
|---|---|---|
| Giữa các thẻ HTML | `<div>HERE</div>` | `<script>alert(document.cookie)</script>` |
| Bên trong một thẻ HTML (thuộc tính) | `<input value="HERE">` | `"><script>alert(document.cookie)</script>` (đóng thuộc tính + thẻ trước) |
| Bên trong JavaScript có sẵn | `var x = "HERE";` | `';alert(document.cookie)//` (đóng chuỗi, chạy lệnh, comment phần còn lại) |

- **Nguyên tắc**: trước tiên **thoát khỏi ngữ cảnh hiện tại** (đóng thuộc tính bằng `">`, đóng script bằng `</script>`, đóng chuỗi bằng `'` + `;` + `//`), rồi mới chèn script của mình.

### Evasion (né bộ lọc)

- **Thư viện payload**: XSS Payload List, và **Tiny XSS Payloads** khi bị giới hạn độ dài.
- **Chèn ký tự điều khiển** để cắt vụn payload, né bộ lọc dựa trên blocklist:

| Ký tự | Tên | Hex |
|---|---|---|
| Tab ngang | Horizontal Tab (TAB) | `9` → `&#x09;` |
| Xuống dòng | Line Feed (LF) | `A` → `&#x0A;` |
| Về đầu dòng | Carriage Return (CR) | `D` → `&#x0D;` |

- Ví dụ cắt chữ `javascript` để qua bộ lọc: `<IMG SRC="jav&#x09;ascript:alert('XSS');">` (trình duyệt vẫn hiểu là `javascript` nhưng bộ lọc thì không).

## Cần lưu ý

- **Luôn xác định context trước khi viết payload** — đây là yếu tố quyết định payload chạy hay không.
- **Dấu chỉ dẫn context**: nếu payload lọt vào trong `value="..."` thì cần `">`; nếu lọt vào giữa `<script>...</script>` thì cần `'` và `//`.
- **`&#x09;` = Tab ngang (Horizontal Tab)** — đây là đáp án câu hỏi của task.
- **Né blocklist bằng ký tự điều khiển**: trình duyệt bỏ qua TAB/LF/CR nằm giữa từ khóa (như `javascript:`), nhưng bộ lọc khớp chuỗi thì bị đánh lừa.
- **Có hàng trăm kỹ thuật evasion**, tùy mức bảo mật của mục tiêu, thường phải thử sai nhiều lần (trial and error).
- Tham khảo **XSS Filter Evasion Cheat Sheet** để có thêm biến thể.
 