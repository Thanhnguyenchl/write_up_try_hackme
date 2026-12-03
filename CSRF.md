Task 2

# CSRF (Cross-Site Request Forgery)

## CSRF là gì?

CSRF (giả mạo yêu cầu liên trang) là một lỗ hổng bảo mật. Kẻ tấn công lừa trình duyệt của người dùng thực hiện một hành động mà người dùng không muốn, trên một trang web đáng tin cậy mà người dùng **đang đăng nhập**. Cách này hoạt động được vì trình duyệt **tự động gửi kèm cookie (thông tin xác thực)** với mọi request tới domain đó. Nhờ vậy kẻ tấn công có thể giả mạo và gửi request trái phép dưới danh nghĩa người dùng, thông qua chính trình duyệt của họ. Trang web của kẻ tấn công có thể chứa form HTML hoặc mã JavaScript để gửi request tới ứng dụng web mục tiêu.

## Chu trình CSRF (3 giai đoạn)

1. Kẻ tấn công **đã biết định dạng request** mà ứng dụng dùng cho một chức năng cụ thể, rồi gửi một link độc hại cho nạn nhân.
2. Nạn nhân đang đăng nhập trên trang (cookie được gửi tự động) và **tương tác với link**: click, rê chuột qua (mouse over) hoặc một hành động bất kỳ.
3. Ứng dụng web **thiếu biện pháp bảo vệ**, nên không phân biệt được request thật của người dùng với request giả mạo.

## Tác động của CSRF

CSRF không trực tiếp làm lộ dữ liệu người dùng, nhưng vẫn gây hại bằng cách **đổi mật khẩu, đổi email, thực hiện giao dịch tài chính**. Các rủi ro gồm:

- **Truy cập trái phép:** kẻ tấn công điều khiển được hành động của người dùng, có thể gây mất tiền, tổn hại danh tiếng và rắc rối pháp lý.
- **Lợi dụng lòng tin:** CSRF khai thác việc website tin tưởng request đến từ người dùng của nó.
- **Khai thác âm thầm:** chỉ cần hành vi bình thường của trình duyệt, không cần malware. Nạn nhân thường không biết mình bị tấn công nên có thể bị khai thác lặp lại.

---

## Những điểm cần rút ra (góc nhìn pentest)

### 1. Bản chất

Server chỉ dựa vào cookie session để xác thực, và trình duyệt luôn tự gửi cookie đó. Vì vậy request do trang của kẻ tấn công kích hoạt trông giống hệt request thật.

### 2. Ba điều kiện để CSRF khả thi

| Điều kiện | Ý nghĩa |
|---|---|
| Có **hành động đáng giá** | Đổi mật khẩu/email, chuyển tiền, thêm admin… |
| Xác thực **chỉ bằng cookie** | Không dùng header tùy chỉnh hay token trong request |
| **Không có tham số khó đoán** | Kẻ tấn công biết hết các tham số cần gửi (ví dụ không yêu cầu nhập mật khẩu cũ) |

### 3. Giới hạn của CSRF

Kẻ tấn công **gửi được request nhưng không đọc được response**, vì Same-Origin Policy chặn. Do đó CSRF dùng để *thay đổi trạng thái*, không dùng để đánh cắp dữ liệu.

### 4. Khi kiểm thử cần kiểm tra

- Request quan trọng có **CSRF token** không? Token có được server kiểm tra thật không (thử xóa token, để trống, dùng token của user khác)?
- Cookie có thuộc tính **SameSite** (Lax/Strict) không?
- Server có kiểm tra header **Origin/Referer** không?
- Có hành động nào thay đổi trạng thái chạy bằng **GET** không? Nếu có, chỉ cần `<img src="...">` là khai thác được.
- Đổi phương thức POST sang GET, hoặc đổi Content-Type, có còn được chấp nhận không?

### 5. Cách phòng chống

- Dùng anti-CSRF token ngẫu nhiên, gắn với từng session.
- Đặt cookie `SameSite=Lax` hoặc `Strict`.
- Kiểm tra header Origin/Referer.
- Yêu cầu xác thực lại (mật khẩu cũ, OTP) cho hành động nhạy cảm.
- Không dùng GET cho các thao tác thay đổi dữ liệu.

### 6. Ví dụ PoC kinh điển (form tự submit)

```html
<form action="https://target.com/change-email" method="POST">
  <input type="hidden" name="email" value="attacker@evil.com">
</form>
<script>document.forms[0].submit();</script>
```

---

Task 3

# Các loại CSRF

## 1. Traditional CSRF (CSRF truyền thống)

CSRF truyền thống thường nhắm vào các **hành động thay đổi trạng thái được thực hiện bằng cách submit form**. Nạn nhân bị lừa submit một form mà không biết dữ liệu đi kèm (cookie, tham số URL…). Trình duyệt của nạn nhân gửi HTTP request tới form của ứng dụng web nơi nạn nhân đã đăng nhập. Các form bị nhắm tới thường dùng để chuyển tiền, sửa thông tin tài khoản hoặc đổi địa chỉ email.

**Ví dụ (ngân hàng):**
1. Nạn nhân đang đăng nhập vào website ngân hàng. Kẻ tấn công tạo một link độc hại và gửi qua email cho nạn nhân.
2. Nạn nhân mở email trên **cùng trình duyệt** đó.
3. Khi click, link độc hại khiến trình duyệt của nạn nhân tự động chuyển tiền sang tài khoản của kẻ tấn công.

## 2. XMLHttpRequest CSRF (CSRF bất đồng bộ)

Loại này xảy ra khi thao tác được kích hoạt **mà không cần một chu trình tải trang đầy đủ**. Đây là kiểu điển hình của các web app hiện đại, vốn dùng giao tiếp bất đồng bộ với server (qua **XMLHttpRequest** hoặc **Fetch API**) và JavaScript để tạo giao diện động. Cuộc tấn công dùng lời gọi bất đồng bộ thay cho submit form, nhưng vẫn khai thác cùng một mối quan hệ tin cậy giữa người dùng và dịch vụ.

**Ví dụ:** một web email cho phép đổi cài đặt mà không reload trang. Nếu ứng dụng có lỗ hổng CSRF, hacker có thể tạo một request bất đồng bộ giả (thường là POST) để sửa cài đặt email của nạn nhân, **chuyển tiếp toàn bộ thư tới địa chỉ của kẻ tấn công**.

**Các bước tấn công:**
1. Nạn nhân đăng nhập vào `mailbox.thm`, session được lưu trong cookie của trình duyệt.
2. Kẻ tấn công dụ nạn nhân mở một trang độc hại chứa script có thể gửi request tới `mailbox.thm`.
3. Script trên trang độc hại gọi AJAX tới `mailbox.thm/api/updateEmail` (bằng XMLHttpRequest hoặc Fetch) để sửa cài đặt chuyển tiếp email.
4. Trình duyệt của nạn nhân tự gửi kèm session cookie của `mailbox.thm` trong request AJAX.
5. `mailbox.thm` nhận request và, nếu không có cơ chế chống CSRF, sẽ thay đổi cài đặt của nạn nhân.

## 3. Flash-based CSRF

Đây là kỹ thuật tấn công CSRF bằng cách **lợi dụng lỗ hổng trong các thành phần của Adobe Flash Player**. Flash từng cho phép tạo nội dung tương tác, phát video và hoạt ảnh phức tạp, nhưng các lỗ hổng bảo mật của nó (đặc biệt là những lỗi dùng được cho CSRF) ngày càng đáng lo. Khi HTML5 phát triển và lỗ hổng ngày càng nhiều, Adobe **chính thức ngừng hỗ trợ Flash Player vào ngày 31/12/2020**.

Dù Flash không còn được hỗ trợ, chủ đề này vẫn đáng tìm hiểu, đặc biệt với các **hệ thống cũ (legacy)** vẫn dùng công nghệ lỗi thời. Cách tấn công điển hình: kẻ tấn công đặt một file Flash độc hại (`.swf`) trên website của mình, file này gửi request trái phép tới các website khác.

---

## Những điểm cần rút ra (Task 3)

| Loại | Cách gửi request | Ghi chú khi pentest |
|---|---|---|
| Traditional | `<form>` tự submit, link, `<img>` (nếu là GET) | Dễ khai thác nhất; form HTML không bị CORS chặn |
| XHR / Fetch | `fetch()` / `XMLHttpRequest` với cờ gửi kèm cookie | Phụ thuộc vào CORS và Content-Type (xem bên dưới) |
| Flash | File `.swf` độc hại | Chỉ còn liên quan tới hệ thống legacy; từng dựa vào `crossdomain.xml` cấu hình lỏng lẻo |

**Mấu chốt với XHR/Fetch CSRF: "simple request" và preflight**

- Request cross-origin là **simple request** (không cần preflight) khi dùng GET/POST/HEAD, không có header tùy chỉnh, và Content-Type là một trong: `application/x-www-form-urlencoded`, `multipart/form-data`, `text/plain`. Loại này **được gửi đi ngay**, kèm cookie, nên CSRF khả thi.
- Nếu API yêu cầu `Content-Type: application/json` hoặc header tùy chỉnh, trình duyệt sẽ gửi **preflight (OPTIONS)** trước. Server không cho phép origin của kẻ tấn công thì request thật **không được gửi**.
- Khi test: kiểm tra xem server có chấp nhận body JSON gửi dưới `Content-Type: text/plain` hay không — nếu có thì API JSON vẫn có thể bị CSRF.
- Nếu server phản chiếu `Access-Control-Allow-Origin` cho origin bất kỳ kèm `Access-Control-Allow-Credentials: true` thì đó là lỗi CORS misconfiguration (nặng hơn CSRF, vì còn đọc được response).
- Cookie `SameSite=Lax` (mặc định trên Chrome) chặn cookie trong request POST/fetch cross-site, nên cần kiểm tra thuộc tính cookie trước khi kết luận.

**Khác biệt phòng thủ:** form truyền thống không bị Same-Origin Policy chặn khi *gửi* nên cần CSRF token làm tuyến phòng thủ chính; còn XHR/Fetch tới API JSON lại được CORS + preflight bảo vệ một phần. Khi viết báo cáo, chỉ rõ endpoint nào thuộc loại nào để khuyến nghị đúng biện pháp.

---

Task 4

# Khai thác qua link/ảnh ẩn (Hidden Link/Image) — Lab MyBank

## Tổng quan

Đây là kỹ thuật kín đáo: kẻ tấn công **chèn một ảnh 0x0 pixel hoặc một link gần như vô hình** vào trang web. Thuộc tính `src` của ảnh (hoặc `href` của link) được đặt thành URL đích để thực hiện một hành động thay cho người dùng mà họ không hề hay biết. Nó lợi dụng việc **trình duyệt tự gửi kèm thông tin xác thực như cookie**.

```html
<!-- Trên website của kẻ tấn công -->
<a href="https://mybank.thm/transfer.php" target="_blank">Click Here</a>
<!-- Nạn nhân mở trang này trong khi vẫn đang đăng nhập ngân hàng -->
```

Kỹ thuật này dựa vào **session đang đăng nhập** kết hợp **social engineering**: người dùng vô tình thực hiện thao tác trên một website khác trong khi vẫn còn login.

## Kịch bản tấn công hoạt động thế nào

- VM mô phỏng máy của **Josh** — một nhà môi giới tài chính, dùng Chrome để xem mail (`http://mailbox.thm:8081`) và đăng nhập ngân hàng (`http://mybank.thm:8080`). Do làm nhiều giao dịch mỗi ngày, anh **luôn để tài khoản đăng nhập sẵn** trong trình duyệt.
- Kẻ tấn công biết Josh dùng `mybank.thm:8080` và tài khoản luôn mở.
- Kẻ tấn công **cũng có tài khoản tại chính ngân hàng đó**, nên hắn tự đăng nhập để dò lỗ hổng có thể dùng để chuyển tiền về tài khoản mình. (Trong lab, có thể đăng nhập bằng user/pass `GB82MYBANK5698` để xem góc nhìn kẻ tấn công và đọc source client-side.)
- Khi dò, hắn phát hiện app **không gửi thêm tham số bảo vệ nào** khi chuyển tiền. Form xử lý chuyển tiền chỉ gồm `to_account` và `amount`:

```html
<form action="transfer.php" method="post">
    <input type="text"   name="to_account" required>
    <input type="number" name="amount"     required>
    <button type="submit">Transfer</button>
</form>
```

- Vì form không có tham số khó đoán, kẻ tấn công soạn một email lừa đảo ("Bạn trúng chuyến đi Dubai, click để nhận thưởng") với một link trỏ thẳng tới trang chuyển tiền đã nhồi sẵn tham số:

```html
<a href="http://mybank.thm:8080/dashboard.php?to_account=GB82MYBANK5698&amount=1000" target="_blank">Click Here to Redeem</a>
```

- Khi Josh (nạn nhân) mở mail ở `mailbox.thm:8081` và click vào link, trình duyệt gửi request chuyển tiền **kèm cookie session còn hiệu lực** → tiền được chuyển tự động sang tài khoản kẻ tấn công.

**Mắt xích còn thiếu:** mọi validation (định dạng số tài khoản, số tiền…) đều đúng, **nhưng server không kiểm tra request có đến từ người dùng hợp lệ hay không**.

## Vá lỗ hổng (Securing the Breach)

- **Góc pentester / red team:** phải kiểm thử từng tham số request và response của form.
- **Góc lập trình viên:** đảm bảo mỗi request gửi lên server mang theo **một token duy nhất** để server biết thao tác đến từ nguồn hợp lệ.
- Đội IT ngân hàng thêm **CSRF token** vào mỗi request — một input ẩn `csrf_token` gửi kèm form:

```html
<input type="hidden" name="csrf_token" value="<?php echo $_COOKIE['csrf-token']; ?>">
```

- Phía server sẽ **xác minh token** trong mỗi request; thiếu hoặc sai token thì từ chối. Sau khi vá, click vào link trong email của kẻ tấn công **không còn chuyển được tiền** vì request thiếu CSRF token hợp lệ.

---

## Những điểm cần rút ra (Task 4)

1. **Chỉ cần một link/ảnh là đủ.** CSRF không cần form phức tạp — một thẻ `<a>` hay `<img src=...>` trỏ tới endpoint nhạy cảm cũng kích hoạt hành động, vì cookie được gửi tự động. Ảnh 0x0 pixel load ngầm ngay khi trang mở, không cần nạn nhân click.
2. **Endpoint nhận lệnh đổi trạng thái qua GET là cờ đỏ lớn.** Ở đây `dashboard.php?to_account=...&amount=...` chuyển tiền bằng tham số URL → nhồi thẳng vào `href`/`src` được. Khi test, luôn thử xem thao tác POST có chạy được bằng GET không.
3. **Nguyên nhân gốc = thiếu kiểm tra nguồn gốc request**, không phải thiếu validate dữ liệu. Dữ liệu hợp lệ vẫn bị khai thác. Đây là điểm cần nhấn mạnh trong báo cáo.
4. **Social engineering là bước kích hoạt.** Kẻ tấn công chỉ cần biết email nạn nhân + biết nạn nhân hay để session mở. Phòng thủ kỹ thuật (token) quan trọng hơn trông chờ người dùng không click.
5. **Lưu ý về cách lab đặt CSRF token:** lab lấy token từ `$_COOKIE['csrf-token']` và so với token trong form. Đây là mẫu **"Double Submit Cookie"**. Khi pentest cần kiểm tra: token có thực sự ngẫu nhiên và gắn với session không, hay chỉ cần trùng giữa cookie và form (nếu kẻ tấn công set được cookie qua subdomain thì vẫn có thể bypass).
6. **Khi test CSRF token thật:** thử (a) xóa tham số token, (b) để token rỗng, (c) dùng token của phiên/người dùng khác, (d) đổi POST→GET. Nếu bất kỳ cách nào vẫn thành công thì token chưa bảo vệ đúng.

---

Task 5

# Bypass Double Submit Cookie — Lab MyBank (đổi mật khẩu)

## Tổng quan

Thiếu CSRF token thì app ngân hàng dễ bị khai thác; thêm token vào thì an toàn hơn nhiều. **CSRF token** là một giá trị duy nhất, khó đoán, gắn với session của người dùng để đảm bảo mỗi request đến từ nguồn hợp lệ.

Một cách triển khai phổ biến là **Double Submit Cookie**: giá trị token được đặt vừa trong **cookie**, vừa trong một **input ẩn của form**. Khi nhận request, server so hai giá trị này — khớp thì chấp nhận, không khớp thì từ chối.

## Cơ chế hoạt động (Double Submit Cookie)

1. **Sinh token:** khi người dùng đăng nhập/mở session, server tạo một CSRF token duy nhất, gửi về trình duyệt **cả dưới dạng cookie** (`CSRF-Token`) **lẫn nhúng vào input ẩn** của form.
2. **Người dùng thao tác:** điền form (ví dụ chuyển tiền) — form đã kèm token ẩn.
3. **Submit:** hai bản sao token được gửi lên server — một trong cookie, một trong form data.
4. **Server xác thực:** so token trong cookie với token trong form data. Khớp → xử lý; không khớp → từ chối.

## Các kịch bản có thể bị bypass

Dù hiệu quả, Double Submit Cookie vẫn có nhiều cách bị vượt qua:

- **Session Cookie Hijacking (MitM):** nếu token không được cách ly/bảo vệ đúng với session, kẻ tấn công có thể lấy token qua malware, nghe lén mạng…
- **Phá vỡ Same-Origin Policy (subdomain do kẻ tấn công kiểm soát):** lợi dụng lỗ hổng trình duyệt hoặc dụ nạn nhân gửi request qua subdomain được phép set cookie cho domain cha.
- **Khai thác XSS:** nếu app dính XSS, kẻ tấn công đọc token từ cookie hoặc từ trang, rồi tự tạo request hợp lệ.
- **Đoán / can thiệp quá trình sinh token:** nếu token sinh không an toàn, dễ đoán hoặc can thiệp được.
- **Subdomain Cookie Injection:** tiêm cookie vào trình duyệt nạn nhân từ một subdomain liên quan, khiến hệ thống CSRF của domain chính tưởng là hợp lệ.

Lab này **chain 2 kịch bản**: *reverse-engineer token* + *tiêm cookie qua subdomain do kẻ tấn công kiểm soát*.

## Diễn biến tấn công

- Sau khi đã chuyển được tiền của Josh (Task 4), kẻ tấn công tham lam hơn, muốn **chiếm hẳn tài khoản** → cần đổi mật khẩu của Josh.
- Form đổi mật khẩu của `mybank.thm` **có bảo vệ bằng CSRF token** (input ẩn `csrf_token` lấy từ `$_COOKIE['csrf-token']`).
- Kẻ tấn công mở **Inspect → cookies**, thấy 2 cookie: `csrf-token` và `PHPSESSID`.
  - `PHPSESSID` do PHP sinh ngẫu nhiên, khó reverse để hijack session.
  - Nhưng `csrf-token` thì khả nghi — hắn đưa chuỗi vào **CyberChef** và phát hiện token chỉ là **Base64 của chính số tài khoản ngân hàng của hắn**. → Token **dễ đoán**, không an toàn.

## Chuẩn bị payload

- Kẻ tấn công gửi email lừa đảo ("Phát hiện đăng nhập đáng ngờ, hãy đổi mật khẩu") tới Josh.
- Link trỏ tới **subdomain do kẻ tấn công kiểm soát** (`attacker.mybank.thm`) chứa form đổi mật khẩu giống hệt form ngân hàng, nhưng:
  - `action` trỏ về `http://mybank.thm:8080/changepassword.php` (domain thật).
  - Các field (mật khẩu mới, token) đã điền sẵn; `csrf_token` = **Base64 số tài khoản của Josh** (token tự chế theo quy luật đã reverse được).
  - Có `<script>` tự động click submit → form gửi đi ngay khi nạn nhân mở trang.
- Trang của kẻ tấn công còn **set cookie `csrf-token`** cho **domain cha** `mybank.thm`, nhờ đó cookie này được gửi kèm khi form submit về domain chính:

```php
setcookie('csrf-token', base64_encode("GB82MYBANK5699"), [
    'expires'  => time() + (365*24*60*60),
    'path'     => '/',
    'domain'   => 'mybank.thm',   // set cho domain cha từ subdomain
    'secure'   => false,
    'httponly' => false,
    'samesite' => 'Lax'
]);
```

- Phía server, kiểm tra chỉ là so sánh giá trị đã giải mã của token form với token cookie:

```php
if (base64_decode($_POST["csrf_token"]) == base64_decode($_COOKIE['csrf-token'])) {
    // ... cập nhật mật khẩu
}
```

- Vì kẻ tấn công **tự đặt cả hai giá trị cho khớp nhau** (và request đến từ phiên đã đăng nhập của Josh), server coi là hợp lệ → **đổi mật khẩu thành công**.

**Mắt xích còn thiếu:** server xác thực người dùng đúng, nhưng **CSRF token quá dễ đoán** (chỉ là Base64 số tài khoản), nên kẻ tấn công dựng được request giả hoàn chỉnh.

## Vá lỗ hổng

- **Góc pentester/red team:** kiểm thử toàn bộ luồng request/response, soi kỹ tham số để tìm token dễ đoán và input không hợp lệ, đọc kỹ JavaScript phía client.
- **Góc lập trình viên:** đảm bảo thuật toán sinh token tạo ra giá trị **cực kỳ ngẫu nhiên và khó đoán**.
- Sau khi đội IT cập nhật thuật toán sinh token (ngẫu nhiên, không đoán được), **payload cũ không còn hiệu lực**.

---

## Những điểm cần rút ra (Task 5)

1. **Token "có" không bằng token "tốt".** Có CSRF token vẫn vô dụng nếu token **dễ đoán/có thể đảo ngược**. Ở đây token chỉ là `base64(số tài khoản)` — lộ ngay khi giải mã. Token phải ngẫu nhiên, đủ entropy, gắn với session và không suy ra được từ dữ liệu người dùng.
2. **Double Submit Cookie dựa trên giả định "kẻ tấn công không set được cookie".** Giả định đó sụp đổ khi kẻ tấn công kiểm soát một **subdomain** có quyền set cookie cho **domain cha** (`domain=mybank.thm`). Đây là điểm yếu kiến trúc, không chỉ là lỗi code.
3. **Luôn giải mã/giải nén token khi test.** Thử Base64, hex, JWT, dấu thời gian… bằng CyberChef. Nếu token decode ra thông tin có nghĩa (ID, số tài khoản, username) thì nó dự đoán được → báo cáo ngay.
4. **Chuỗi tấn công (chaining):** lab kết hợp *token dễ đoán* + *subdomain cookie injection* + *social engineering* + *auto-submit form*. Một mình mỗi lỗi có thể nhẹ, nhưng ghép lại thành chiếm tài khoản hoàn chỉnh.
5. **Cấu hình cookie là tín hiệu cần kiểm tra:** `httponly=false` (JS đọc được), `secure=false` (gửi qua HTTP), `samesite=Lax`, và quan trọng nhất là **phạm vi `domain`**. Cookie đặt cho domain cha từ subdomain là cờ đỏ.
6. **Khuyến nghị chuẩn:** sinh token ngẫu nhiên phía server và **lưu/so khớp với session phía server** (stateful), thay vì chỉ so cookie với form (Double Submit thuần). Kết hợp `SameSite=Strict`, cô lập subdomain, và `HttpOnly` cho cookie session.

---

Task 6

# SameSite Cookie — phòng thủ và cách bypass (Lax)

## Tổng quan

**SameSite** là một thuộc tính của cookie kiểm soát khi nào cookie được gửi kèm trong **request cross-site**. Dùng đúng, nó là lá chắn đáng tin chống rò rỉ dữ liệu cross-origin, CSRF và hỗ trợ chống XSS. Thuộc tính có **3 giá trị**: `Strict`, `Lax`, `None`.

| Giá trị | Khi nào cookie được gửi | Mức bảo vệ |
|---|---|---|
| **Strict** | Chỉ khi request đến từ **cùng site** đã đặt cookie (first-party) | Cao nhất — chặn CSRF triệt để |
| **Lax** | First-party + **top-level navigation** với method an toàn (GET, HEAD, OPTIONS). **Không** gửi với POST cross-origin | Trung bình |
| **None** | Cả first-party lẫn cross-site. **Bắt buộc kèm `Secure`** (chỉ qua HTTPS) | Thấp nhất |

- **Lax** giống "hàng xóm thân thiện": chặn cookie trong POST cross-origin (giảm một số CSRF), nhưng **vẫn gửi trong GET** do site ngoài khởi tạo → rủi ro nếu cookie chứa dữ liệu nhạy cảm.
- **Strict** giống "vệ sĩ cảnh giác": cô lập hoàn toàn giữa các origin.
- **None** giống "kẻ đi khắp nơi": tiện cho nhúng iframe/third-party nhưng rủi ro nhất, buộc phải `Secure`.

## Màn khai thác Lax (logout CSRF)

- Mục tiêu của kẻ tấn công: **đăng xuất Josh** khỏi tài khoản để anh không giao dịch được nữa (mật khẩu đã bị đổi ở Task 5, nên bị logout là mất quyền luôn).
- Có một cookie `logout` được đặt khi đăng nhập, cấu hình **`SameSite=Lax`** → sẽ được gửi trong top-level navigation và GET.
- Server kiểm tra giá trị cookie `logout`; nếu khớp thì hủy session, đăng xuất người dùng:

```php
if($_COOKIE["logout"] == "xxxxxxx"){
    foreach ($cookieNames as $cookieName) {
        session_destroy();
        // ...
    }
}
```

- Vì là `Lax`, chỉ cần một **GET top-level** là cookie được gửi kèm. Kẻ tấn công gửi email ("Khảo sát trúng Ferrari") với link:

```html
<a href="https://mybank.thm:8080/logout.php" target="_blank">Survey Link!</a>
```

- Josh click → GET tới `logout.php`, cookie `logout` (Lax) được gửi → **Josh bị đăng xuất** và không đăng nhập lại được.

**Mắt xích còn thiếu:** lập trình viên không cân nhắc thuộc tính SameSite. Nếu đặt **`Strict`** thay vì `Lax`, cookie đã **không được gửi** trong request cross-site và tránh được tấn công.

## Lax + POST — Chaining the Exploit (ngoại lệ 2 phút của Chrome)

- Màn trên chỉ chạy với **GET**. Với **POST** thì sao?
- Mặc định mới của Chrome: cookie **không có** thuộc tính SameSite được coi là `Lax`. **Nhưng** có một ngoại lệ:

  > Chrome vẫn gửi cookie (set không kèm SameSite) trong request **POST top-level cross-site** nếu cookie được **đặt/sửa trong vòng 2 phút gần nhất**.

  Tức là cookie vừa được server set/modify sẽ hành xử như `SameSite=None` trong **2 phút đầu**, sau đó mới thành `Lax`.

- **Mục tiêu:** đổi giá trị cookie `isBanned` khi nạn nhân click link độc. Server kiểm tra:

```php
if (!isset($_COOKIE['isBanned'])) { /* báo lỗi, exit */ }
if (isset($_POST['isBanned'])) {
    $status = $_POST['isBanned'];
    // set cookie isBanned = $status
}
```

- Server **yêu cầu phải có cookie `isBanned`** trong request như một lớp chống CSRF. Nếu request cross-site thông thường, cookie này **không được gửi** → nhận lỗi "isBanned cookie not found".

- **Cách bypass:** lợi dụng cửa sổ 2 phút. Cookie `isBanned` được cập nhật ở **2 thời điểm**: lúc login và lúc logout. Kẻ tấn công **chain**: trước tiên mở `logout.php` (làm cookie `isBanned` được cập nhật lại → reset đồng hồ 2 phút), rồi ngay sau đó POST tới `index.php`:

```html
<script>
function launchAttackSuccess(){
  let win = window.open("http://mybank.thm:8080/logout.php", '');
  setTimeout(function(){ win.close(); bank.submit() }, 1000);
}
</script>
<form style="display:none" name="bank" method="post" action="http://mybank.thm:8080/index.php">
  <input name="isBanned" value="true">
  <input type="submit">
</form>
```

- Vì cookie vừa được cập nhật (dưới 2 phút), Chrome **gửi kèm** nó trong POST cross-site → request qua được lớp kiểm tra và **giá trị `isBanned` bị thay đổi**.

---

## Những điểm cần rút ra (Task 6)

1. **SameSite=Lax KHÔNG chặn được GET cross-site.** Mọi thao tác đổi trạng thái chạy bằng GET (như `logout.php`) vẫn bị CSRF dù cookie là Lax. Chỉ `Strict` mới chặn cả top-level GET.
2. **Khuyến nghị cookie nhạy cảm dùng `SameSite=Strict`.** Lax chỉ là "trung bình"; với cookie điều khiển session/logout/trạng thái, phải Strict. Luôn kiểm tra từng thuộc tính cookie khi pentest.
3. **Lỗ hổng ngoại lệ "Lax+POST 2 phút" của Chrome:** cookie set **không có** thuộc tính SameSite được gửi trong POST cross-site **trong 2 phút đầu**. Luôn kiểm tra cookie nào thiếu SameSite — nó mở cửa sổ CSRF cho cả POST.
4. **Reset cửa sổ thời gian bằng chaining.** Kẻ tấn công không chờ đúng 2 phút — họ **kích hoạt một hành động cập nhật lại cookie** (login/logout) để reset đồng hồ, rồi mới gửi POST. Đây là mẹo chaining cần nhận ra khi phân tích.
5. **`window.open` + `setTimeout` để điều phối nhiều bước.** Payload mở tab logout trước, đóng, rồi submit form — cho thấy CSRF có thể gồm nhiều request có thứ tự, không chỉ một request đơn.
6. **Phòng thủ:** đặt SameSite tường minh (`Strict` cho cookie nhạy cảm), không dùng GET cho thao tác đổi trạng thái, và **không dựa vào "có mặt cookie" làm lớp chống CSRF** — vì browser có thể gửi cookie đó trong cửa sổ 2 phút. Dùng CSRF token thực sự thay thế.

---

Task 7

# Các kỹ thuật khai thác CSRF nâng cao

## 1. XMLHttpRequest Exploitation (CSRF qua AJAX)

Trong ngữ cảnh AJAX, CSRF là việc khiến trình duyệt của nạn nhân **âm thầm gửi request** tới một site mà họ đang đăng nhập, gây ra hành động ngoài ý muốn. Điểm quan trọng: CSRF **vẫn thành công ngay cả khi AJAX chịu ràng buộc Same-Origin Policy (SOP)** — vì SOP chặn việc *đọc response* cross-origin, chứ không ngăn request *được gửi đi* kèm cookie.

Ví dụ script gửi POST bất đồng bộ để đổi mật khẩu/email trên `mybank.thm`:

```html
<script>
    var xhr = new XMLHttpRequest();
    xhr.open('POST', 'http://mybank.thm/updatepassword', true);
    xhr.setRequestHeader("X-Requested-With", "XMLHttpRequest");
    xhr.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded');
    xhr.onreadystatechange = function () {
        if (xhr.readyState === XMLHttpRequest.DONE && xhr.status === 200) {
            alert("Action executed!");
        }
    };
    xhr.send('action=execute&parameter=value');
</script>
```

Script này gửi dữ liệu form kèm header tùy chỉnh. Toàn bộ quá trình diễn ra **liền mạch** vì request chạy bằng JavaScript/AJAX, nạn nhân không thấy gì.

## 2. Bypass Same-Origin Policy (SOP) & CORS

Lợi dụng cấu hình CORS sai để gửi request CSRF cross-origin. Với CORS đúng, chỉ các origin được công nhận mới gửi được request nhất định. Nhưng **cấu hình CORS lỏng lẻo** cho phép kẻ tấn công vượt qua giới hạn — nhất là khi server tin các origin kẻ tấn công kiểm soát, hoặc khi credentials được gửi kèm trong request cross-origin.

```php
<?php
header('Access-Control-Allow-Origin: *');  // Cho phép mọi origin — CẤU HÌNH NGUY HIỂM
// ... code cập nhật email
?>
```

- `Access-Control-Allow-Origin: *` cho phép request từ **bất kỳ origin nào**, và không có cơ chế chống CSRF → dễ bị khai thác.
- Dùng `*` chỉ hợp lý cho **public API hoặc CDN**; vẫn phải cân nhắc kỹ bảo mật và cấu hình `Access-Control-Allow-Credentials` đúng để chỉ gửi credentials tới origin tin cậy.
- **Lưu ý quan trọng:** không thể dùng đồng thời `Access-Control-Allow-Origin: *` **và** `Access-Control-Allow-Credentials: true` — đặc tả CORS cấm vì lý do bảo mật.

## 3. Referer Header Bypass

Header **Referer** chứa URL của trang người dùng vừa rời khỏi trước khi gửi request hiện tại. Một số website chống CSRF bằng cách **chỉ chấp nhận request nếu Referer khớp domain** của mình.

Tuy nhiên, dùng Referer làm **biện pháp chống CSRF độc lập là yếu**, vì header này có thể bị **sửa hoặc loại bỏ** do: extension người dùng cài, công cụ bảo vệ quyền riêng tư, hoặc thẻ meta chỉ thị trình duyệt bỏ Referer. Khi Referer vắng mặt, nếu server "fail-open" (cho qua khi không có Referer) thì hàng rào này sụp đổ.

---

## Những điểm cần rút ra (Task 7)

1. **SOP không cứu bạn khỏi CSRF.** SOP/CORS chỉ chặn kẻ tấn công **đọc response**, không chặn request **gửi đi kèm cookie**. Hành động đổi trạng thái (đổi mật khẩu, đổi email) vẫn thực thi. Đây là hiểu lầm phổ biến cần nhớ.
2. **Header tùy chỉnh như `X-Requested-With` mới là rào thật.** Nếu server **bắt buộc** có header này, AJAX cross-origin sẽ kích hoạt preflight và bị chặn → đó mới là lớp chống CSRF. Khi test, kiểm tra server có thực sự validate header hay chỉ trông chờ nó tồn tại.
3. **CORS misconfiguration cần soi kỹ:** `Access-Control-Allow-Origin: *` kèm endpoint đổi trạng thái không có token = lỗ hổng. Nguy hiểm hơn nếu server **phản chiếu origin bất kỳ** + `Allow-Credentials: true` (lúc đó đọc được cả response). Nhớ: `*` và `Allow-Credentials: true` không đi chung được.
4. **Đừng dựa vào Referer để chống CSRF.** Referer dễ bị gỡ/sửa; kiểm tra xem server xử lý thế nào khi **Referer rỗng** — nếu "fail-open" (cho qua) thì bypass bằng cách ép trình duyệt bỏ Referer (vd thẻ `<meta name="referrer" content="no-referrer">`).
5. **Khi pentest một endpoint AJAX/JSON:** thử (a) đổi `Content-Type` về dạng "simple" (`text/plain`, `x-www-form-urlencoded`) để tránh preflight; (b) bỏ header tùy chỉnh xem còn chạy không; (c) kiểm tra phản hồi CORS với origin lạ; (d) gửi request thiếu/giả Referer.
6. **Phòng thủ đúng = CSRF token + SameSite, không phải SOP/Referer/header đơn lẻ.** Các cơ chế trên chỉ là lớp phụ; token ngẫu nhiên gắn session và `SameSite=Strict` mới là hàng rào chính.

---

Task 8

# Giảm thiểu & Khuyến nghị (Mitigation)

CSRF đóng vai trò quan trọng với pentester: cho phép mô phỏng tấn công khiến người dùng vô tình thực hiện hành động trái phép trên website tin cậy. Qua đó pentester đánh giá được hiệu quả phòng thủ chống request giả, phát hiện lỗ hổng trong quản lý session, và kiểm tra độ vững của các biện pháp anti-CSRF.

## Dành cho Pentester / Red Teamer

- **CSRF Testing:** chủ động test lỗ hổng CSRF bằng cách cố thực hiện hành động trái phép qua request bị thao túng, và đánh giá hiệu quả của các cơ chế bảo vệ đang có.
- **Boundary Validation:** đánh giá cơ chế kiểm tra của ứng dụng — đảm bảo input người dùng được validate đúng, và anti-CSRF token **có mặt + được xác minh đúng** để ngăn giả mạo request.
- **Security Headers Analysis:** kiểm tra sự hiện diện và hiệu quả của các security header (CORS, Referer…) để tăng cường bảo mật tổng thể và chặn nhiều vector tấn công, gồm cả CSRF.
- **Session Management Testing:** soi cơ chế quản lý session — đảm bảo session token được sinh, truyền và xác minh an toàn để ngăn truy cập/hành động trái phép.
- **CSRF Exploitation Scenarios:** thử nhiều kịch bản khai thác (nhúng request độc trong thẻ `<img>`, lợi dụng endpoint tin cậy…) để phát hiện điểm yếu và cải thiện biện pháp bảo vệ.

## Dành cho Secure Coder (lập trình viên)

- **Anti-CSRF Tokens:** gắn token anti-CSRF vào mỗi form/request; chỉ chấp nhận request có token **hợp lệ và khó đoán**.
- **SameSite Cookie Attribute:** đặt `SameSite` = `Strict` hoặc `Lax` để kiểm soát khi nào cookie được gửi trong request cross-site, giảm rủi ro CSRF.
- **Referrer Policy:** áp dụng referrer policy chặt, giới hạn thông tin lộ ra trong header Referer và đảm bảo request đến từ nguồn tin cậy.
- **Content Security Policy (CSP):** dùng CSP để định nghĩa và thực thi nguồn nội dung tin cậy, giảm rủi ro chèn script độc vào trang.
- **Double-Submit Cookie Pattern:** triển khai mẫu double-submit an toàn — token lưu cả trong cookie lẫn tham số request, server so khớp hai giá trị để xác thực.
- **Implement CAPTCHAs:** thêm CAPTCHA làm lớp phòng thủ bổ sung, đặc biệt ở các bước xác thực, submit form và tạo tài khoản.

---

## Những điểm cần rút ra (Task 8)

1. **Phòng thủ phải nhiều lớp (defense in depth).** Không cơ chế đơn lẻ nào đủ: kết hợp **anti-CSRF token + SameSite + CSP + Referrer Policy + CAPTCHA** cho các hành động nhạy cảm.
2. **Hai tuyến chính:** (a) **token ngẫu nhiên, khó đoán, gắn session** và được **server xác minh thật**; (b) **`SameSite=Strict`** cho cookie nhạy cảm. Đây là hai hàng rào mạnh nhất, các biện pháp còn lại là bổ trợ.
3. **Checklist pentest CSRF (gói lại từ cả room):** test request đổi trạng thái, kiểm tra token (có mặt/xác minh/ngẫu nhiên/gắn session), phân tích security header (CORS, Referer), soi session management, và thử các kịch bản `<img>`/GET/subdomain/CORS.
4. **CAPTCHA & re-authentication** hữu ích cho hành động rủi ro cao (đổi mật khẩu, chuyển tiền, tạo tài khoản) — buộc có tương tác người thật mà request giả không làm được.
5. **Boundary validation ≠ anti-CSRF.** Validate dữ liệu đúng vẫn không chặn CSRF (xem Task 4): phải kiểm tra **nguồn gốc request**, không chỉ nội dung. Hai việc khác nhau, cần làm cả hai.
6. **Góc nhìn báo cáo:** với mỗi endpoint nhạy cảm, ghi rõ nó đang thiếu lớp nào (token? SameSite? xác minh nguồn?) và khuyến nghị cụ thể, thay vì chỉ nói chung "thêm chống CSRF".