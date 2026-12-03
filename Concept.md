# Web Application Pentest Checklist — White-box & Gray-box

> Khung tham chiếu: **OWASP WSTG v4.2** (mã test `WSTG-xxxx-yy`), **OWASP Top 10:2025**, **OWASP ASVS 4.0.3/5.0**, **OWASP API Security Top 10:2023**.
> Cách dùng: đánh dấu `[x]` khi đã test, ghi chú kết quả / evidence ngay dưới mục. Cột **WB** = áp dụng mạnh cho white-box (có source), **GB** = gray-box (có tài khoản / tài liệu, không có source).

---

## 0. Pre-engagement & chuẩn bị

- [ ] Scope rõ ràng: domain, subdomain, IP, API, mobile backend, môi trường (prod/staging/UAT)
- [ ] Rules of Engagement: khung giờ test, rate limit, có được DoS/brute-force không, có được tạo dữ liệu thật không
- [ ] Văn bản ủy quyền (authorization letter) đã ký
- [ ] Tài khoản test cho **từng role** (anonymous, user, user B cùng role, admin, tenant khác…) — tối thiểu 2 tài khoản / role để test IDOR
- [ ] Tài liệu nhận được: API spec (OpenAPI/Swagger, Postman collection), sơ đồ kiến trúc, luồng nghiệp vụ
- [ ] **White-box:** quyền đọc source code (repo, branch/commit cụ thể), file cấu hình, Dockerfile/IaC, danh sách dependency
- [ ] Kênh liên lạc khẩn cấp khi phát hiện lỗi critical / làm sập dịch vụ
- [ ] Chuẩn bị môi trường: Burp project riêng, ghi log toàn bộ traffic, đồng bộ thời gian

**Tool:** Burp Suite Pro / Caido, Postman CLI (import collection để chạy lại request), Obsidian/CherryTree/Notion để ghi chú.

---

## 1. White-box: Source Code Review (chỉ có ở white-box)

### 1.1 Tổng quan codebase
- [ ] Xác định ngôn ngữ, framework, phiên bản (Spring, Laravel, Django, Express, ASP.NET…)
- [ ] Vẽ lại kiến trúc: entry point (routes/controllers), middleware, service, data layer
- [ ] Liệt kê toàn bộ route/endpoint từ code → đối chiếu với những gì thấy trên giao diện (tìm endpoint ẩn)
- [ ] Xác định cơ chế auth/authz trung tâm (middleware, decorator, filter, annotation `@PreAuthorize`…)
- [ ] Tìm các endpoint **không** đi qua middleware auth

### 1.2 SAST & tìm sink nguy hiểm
- [ ] Chạy SAST tự động, sau đó triage thủ công (loại false positive)
- [ ] Trace **source → sink** cho các sink nguy hiểm:
  - SQL: raw query, string concat, `$queryRaw`, `.raw()`, `execute(f"...")`
  - OS command: `exec`, `system`, `Runtime.exec`, `child_process`, `subprocess(shell=True)`
  - File: `open`, `readFile`, `include/require`, path join với input người dùng
  - Deserialization: `pickle`, `ObjectInputStream`, `BinaryFormatter`, `unserialize`, `yaml.load`
  - Template: render template từ chuỗi người dùng (SSTI)
  - HTTP client: `requests.get(user_url)`, `fetch`, `HttpClient` (SSRF)
  - XML parser có bật external entity (XXE)
  - `eval`, `Function()`, reflection, dynamic class loading
  - Redirect: `redirect(user_input)`
- [ ] Kiểm tra hàm sanitize/validate tự viết — có bypass được không

**Tool:** Semgrep (rule `p/owasp-top-ten`, `p/secrets`), CodeQL, SonarQube, Bandit (Python), Brakeman (Rails), gosec (Go), SpotBugs + FindSecBugs (Java), Security Code Scan (.NET), NodeJsScan / ESLint security plugin, Psalm/PHPStan (PHP).

### 1.3 Secrets & cấu hình trong repo
- [ ] Hardcoded credential, API key, JWT secret, private key, connection string
- [ ] Lịch sử git (secret đã xóa nhưng còn trong commit cũ)
- [ ] File `.env`, `appsettings.json`, `application.yml`, `settings.py` (DEBUG=True?)
- [ ] Dockerfile, docker-compose, Kubernetes manifest, Terraform: chạy root, mount nhạy cảm, secret dạng plain text

**Tool:** Gitleaks, TruffleHog, detect-secrets, Checkov / tfsec / KICS (IaC), Trivy (config + image), Hadolint.

### 1.4 Dependency / Supply chain (Top 10:2025 A03)
- [ ] Liệt kê dependency + phiên bản, tìm CVE đã biết
- [ ] Kiểm tra lock file, dependency không còn maintain, typosquatting
- [ ] Kiểm tra CI/CD pipeline: secret trong pipeline, ai được push lên nhánh deploy, artifact có ký không
- [ ] Sinh SBOM

**Tool:** OWASP Dependency-Check, Snyk, Trivy, Grype + Syft (SBOM), `npm audit`, `pip-audit`, `composer audit`, OSV-Scanner, Retire.js (JS phía client).

---

## 2. Information Gathering — `WSTG-INFO`

| ID | Hạng mục | WB | GB |
|---|---|:-:|:-:|
| INFO-01 | Search engine discovery / thông tin rò rỉ | | ✔ |
| INFO-02 | Fingerprint web server | ✔ | ✔ |
| INFO-03 | Metafile (`robots.txt`, `sitemap.xml`, `security.txt`, `.well-known/`) | | ✔ |
| INFO-04 | Liệt kê ứng dụng trên cùng server (vhost, port) | | ✔ |
| INFO-05 | Comment, metadata trong HTML/JS | ✔ | ✔ |
| INFO-06 | Xác định entry point (param, header, cookie, body) | ✔ | ✔ |
| INFO-07 | Map luồng thực thi (execution path) | ✔ | ✔ |
| INFO-08 | Fingerprint framework | ✔ | ✔ |
| INFO-09 | Fingerprint ứng dụng (CMS, version) | ✔ | ✔ |
| INFO-10 | Map kiến trúc (WAF, CDN, LB, reverse proxy) | ✔ | ✔ |

- [ ] Subdomain enumeration (passive + active)
- [ ] Port scan & service detection
- [ ] Crawl toàn bộ app với **từng role** (đăng nhập đủ các role)
- [ ] Tìm endpoint ẩn trong file JS (API path, key, internal URL)
- [ ] Tìm Swagger/OpenAPI, GraphQL endpoint (`/swagger`, `/api-docs`, `/v3/api-docs`, `/graphql`)
- [ ] Wayback Machine / URL lịch sử
- [ ] Phát hiện WAF

**Tool:** Subfinder, Amass, assetfinder, httpx, Nmap, naabu, WhatWeb, Wappalyzer, wafw00f, Katana, gau, waybackurls, LinkFinder, JSluice/xnLinkFinder, Burp crawler, Google dorks, Shodan/Censys.

---

## 3. Configuration & Deployment Management — `WSTG-CONF`  *(Top 10:2025 A02)*

- [ ] **CONF-01** Cấu hình hạ tầng mạng (port thừa, admin interface lộ ra ngoài)
- [ ] **CONF-02** Cấu hình nền tảng ứng dụng (debug mode, default page, sample app)
- [ ] **CONF-03** Xử lý phần mở rộng file (`.bak`, `.old`, `.inc`, `.config`)
- [ ] **CONF-04** File backup / file không tham chiếu (`.git/`, `.svn/`, `.DS_Store`, `backup.zip`, `.env`)
- [ ] **CONF-05** Liệt kê giao diện quản trị (`/admin`, `/manager`, `/actuator`, `/console`, `/phpmyadmin`)
- [ ] **CONF-06** HTTP method (PUT, DELETE, TRACE, method override `X-HTTP-Method-Override`)
- [ ] **CONF-07** HSTS
- [ ] **CONF-08** RIA cross-domain policy (`crossdomain.xml`, `clientaccesspolicy.xml`)
- [ ] **CONF-09** Quyền file (white-box: kiểm tra trên server/container)
- [ ] **CONF-10** Subdomain takeover
- [ ] **CONF-11** Cloud storage (S3 bucket, Azure Blob, GCS public/ghi được)
- [ ] **CONF-12** Content Security Policy
- [ ] **CONF-13** Path confusion / web cache deception
- [ ] Security headers: `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`
- [ ] CORS: `Access-Control-Allow-Origin` phản chiếu origin + `Allow-Credentials: true`
- [ ] Spring Boot Actuator / Laravel debug / Django debug / ASP.NET trace.axd lộ ra

**Tool:** Nuclei (templates exposures/misconfig), ffuf / feroxbuster / dirsearch (wordlist SecLists), Nikto, testssl.sh, git-dumper, Subjack / nuclei takeover templates, S3Scanner / cloud_enum, CSP Evaluator, Corsy, Burp extension "Additional CORS Checks".

---

## 4. Identity Management — `WSTG-IDNT`

- [ ] **IDNT-01** Định nghĩa role — ma trận role ↔ chức năng (white-box: lấy từ code)
- [ ] **IDNT-02** Quy trình đăng ký: có tự gán role qua param ẩn không (`role=admin`, `isAdmin=true`) — mass assignment
- [ ] **IDNT-03** Quy trình cấp phát tài khoản (ai tạo được user, tạo user role cao hơn mình?)
- [ ] **IDNT-04** Account enumeration (khác biệt response/thời gian ở login, register, forgot password)
- [ ] **IDNT-05** Chính sách username yếu / đoán được

**Tool:** Burp Intruder / Turbo Intruder, ffuf, Burp Comparer (so sánh response), Param Miner / Arjun (tìm param ẩn).

---

## 5. Authentication — `WSTG-ATHN`  *(Top 10:2025 A07)*

- [ ] **ATHN-01** Credential truyền qua kênh mã hóa (HTTPS toàn bộ, không có mixed content)
- [ ] **ATHN-02** Credential mặc định (admin/admin, tài khoản seed trong code)
- [ ] **ATHN-03** Cơ chế lockout / rate limit (bypass bằng `X-Forwarded-For`, đổi case username, thêm khoảng trắng)
- [ ] **ATHN-04** Bypass authentication (truy cập trực tiếp trang sau login, sửa response, forced browsing)
- [ ] **ATHN-05** Chức năng "Remember me" (token có đoán được, có hết hạn không)
- [ ] **ATHN-06** Cache trình duyệt (`Cache-Control: no-store` trên trang nhạy cảm)
- [ ] **ATHN-07** Chính sách mật khẩu
- [ ] **ATHN-08** Câu hỏi bảo mật
- [ ] **ATHN-09** Đổi / reset mật khẩu:
  - Token reset có đoán được, dùng lại được, có hết hạn không
  - Host header injection trong link reset
  - Đổi mật khẩu không yêu cầu mật khẩu cũ
  - Response trả về token / gửi token cho email do attacker kiểm soát (param pollution `email=a@x.com&email=b@y.com`)
- [ ] **ATHN-10** Kênh xác thực phụ yếu hơn (mobile API, API cũ `/v1/`)
- [ ] **ATHN-11** MFA: bypass bằng cách bỏ qua bước OTP, brute-force OTP, OTP dùng lại, OTP trả trong response
- [ ] OAuth2 / OIDC: `redirect_uri` lỏng, thiếu `state` (CSRF), thiếu PKCE, implicit flow, account linking takeover
- [ ] SAML: XML Signature Wrapping, bỏ chữ ký, comment injection trong NameID
- [ ] **White-box:** thuật toán hash mật khẩu (bcrypt/argon2/scrypt — không phải MD5/SHA1), so sánh chuỗi constant-time

**Tool:** Burp Intruder / Turbo Intruder, Hydra (khi được phép brute-force), Burp extension "SAML Raider", "AuthMatrix", "Autorize", jwt_tool, EsPReSSO (OAuth/SAML).

---

## 6. Authorization — `WSTG-ATHZ`  *(Top 10:2025 A01 — thường là nơi gray-box tìm được nhiều lỗi nhất)*

- [ ] **ATHZ-01** Directory traversal / file include (`../`, encode `%2e%2e%2f`, `..%252f`, `....//`)
- [ ] **ATHZ-02** Bypass phân quyền:
  - Vertical: user thường gọi API admin
  - Horizontal: user A truy cập tài nguyên user B
  - Bypass bằng đổi method, thêm `/`, `;`, `%2f`, đổi case path, header `X-Original-URL` / `X-Rewrite-URL`
- [ ] **ATHZ-03** Leo thang đặc quyền (sửa `role`, `userId`, `tenantId` trong request/JWT)
- [ ] **ATHZ-04** IDOR — test trên **mọi** ID: path, query, body, header, cookie, ID trong file export, GraphQL node ID
- [ ] **ATHZ-05** OAuth weaknesses (scope, token của client khác)
- [ ] Multi-tenant: dữ liệu tenant A lộ sang tenant B
- [ ] Function-level: nút bị ẩn trên UI nhưng API vẫn cho gọi
- [ ] **White-box:** rà từng controller xem có check ownership (`where user_id = current_user`) hay chỉ check "đã đăng nhập"

**Tool:** Burp **Autorize** (gold standard cho gray-box), AuthMatrix, Auth Analyzer, Burp "403 Bypasser", ffuf, Postman CLI (chạy cùng collection với token của các role khác nhau để so sánh kết quả).

---

## 7. Session Management — `WSTG-SESS`

- [ ] **SESS-01** Cơ chế session: entropy token, có đoán được không
- [ ] **SESS-02** Thuộc tính cookie: `Secure`, `HttpOnly`, `SameSite`, `Domain`, `Path`, prefix `__Host-`
- [ ] **SESS-03** Session fixation (session ID có đổi sau login không)
- [ ] **SESS-04** Lộ biến session (token trong URL, log, Referer)
- [ ] **SESS-05** CSRF (thiếu token, token không gắn với session, chấp nhận khi bỏ token, đổi method GET, content-type `text/plain`)
- [ ] **SESS-06** Logout có hủy session phía server không
- [ ] **SESS-07** Session timeout (idle & absolute)
- [ ] **SESS-08** Session puzzling (biến session dùng lẫn giữa các luồng)
- [ ] **SESS-09** Session hijacking
- [ ] **SESS-10** JWT:
  - `alg: none`, đổi RS256 → HS256 (key confusion)
  - Secret yếu (crack offline)
  - Không kiểm tra chữ ký / `exp`
  - Injection qua `kid`, `jku`, `x5u`
  - Token còn hiệu lực sau logout / đổi mật khẩu
- [ ] **SESS-11** Concurrent session (đăng nhập nhiều nơi, có thu hồi được không)

**Tool:** Burp Sequencer, jwt_tool, Burp extension "JWT Editor", hashcat (`-m 16500` crack JWT HS256), Burp "CSRF PoC generator".

---

## 8. Input Validation — `WSTG-INPV`  *(Top 10:2025 A05 Injection)*

### 8.1 Client-side injection
- [ ] **INPV-01** Reflected XSS
- [ ] **INPV-02** Stored XSS (kiểm tra cả nơi hiển thị khác: admin panel, email, PDF export)
- [ ] DOM XSS (xem mục 11)
- [ ] **INPV-11** Code injection
- [ ] HTML injection / dangling markup

### 8.2 Server-side injection
- [ ] **INPV-05** SQL Injection (error-based, union, boolean/time-based blind, second-order, ORDER BY / LIMIT injection)
- [ ] NoSQL Injection (`{"$ne": null}`, `$where`, `$regex`)
- [ ] **INPV-06** LDAP Injection
- [ ] **INPV-07** XML Injection / **XXE** (upload file DOCX/SVG/XLSX cũng là vector XXE)
- [ ] **INPV-08** SSI Injection
- [ ] **INPV-09** XPath Injection
- [ ] **INPV-10** IMAP/SMTP Injection (header injection trong form liên hệ)
- [ ] **INPV-12** OS Command Injection
- [ ] **INPV-13** Format string
- [ ] **INPV-18** SSTI (`{{7*7}}`, `${7*7}`, `<%= 7*7 %>`, `#{7*7}`)
- [ ] **INPV-19** SSRF (webhook, import URL, PDF generator, avatar URL; bypass bằng redirect, DNS rebinding, IPv6, decimal IP; target cloud metadata `169.254.169.254`)
- [ ] Insecure deserialization (Java, .NET, PHP, Python pickle, Node `node-serialize`)
- [ ] Prototype pollution (Node.js — server & client)
- [ ] Expression Language injection (Spring EL, OGNL)
- [ ] Log injection / Log4Shell-style JNDI

### 8.3 HTTP-level
- [ ] **INPV-03** HTTP verb tampering
- [ ] **INPV-04** HTTP Parameter Pollution
- [ ] **INPV-15** HTTP Splitting / Smuggling (CL.TE, TE.CL, H2.CL)
- [ ] **INPV-16** HTTP incoming requests (monitor request ra ngoài)
- [ ] **INPV-17** Host header injection (password reset poisoning, cache poisoning)
- [ ] Web cache poisoning (unkeyed header)
- [ ] Open redirect
- [ ] CRLF injection
- [ ] Mass assignment / Over-posting (thêm field `role`, `balance`, `isVerified` vào body)

### 8.4 File upload
- [ ] Upload file thực thi (webshell `.php`, `.jsp`, `.aspx`) — bypass extension (`.pHp`, `.php5`, `.phtml`, double extension, null byte), bypass content-type, magic bytes
- [ ] Upload SVG/HTML → stored XSS
- [ ] Path traversal trong tên file (`../../`)
- [ ] Zip slip, zip bomb, ImageMagick/ExifTool exploits
- [ ] File được lưu ở đâu, có phục vụ cùng domain không, có scan malware không

**Tool:** Burp Scanner + Burp **Collaborator** (OOB), sqlmap, ghauri, NoSQLMap, commix (command injection), tplmap / SSTImap, Dalfox / XSStrike (XSS), XXEinjector, ysoserial / ysoserial.net / PHPGGC (deserialization), SSRFmap, interactsh (OOB), Burp "HTTP Request Smuggler", smuggler.py, Burp "Param Miner" (cache poisoning, param ẩn), Upload Scanner (Burp extension), Fuxploider, Nuclei.

---

## 9. Error Handling — `WSTG-ERRH`  *(Top 10:2025 A10 Mishandling of Exceptional Conditions)*

- [ ] **ERRH-01** Error message lộ thông tin (stack trace, version, đường dẫn, câu SQL)
- [ ] **ERRH-02** Stack trace
- [ ] Gửi input bất thường: kiểu dữ liệu sai, mảng thay cho chuỗi, JSON lỗi, giá trị cực lớn/âm, Unicode, null
- [ ] App có "fail open" khi exception không (ví dụ lỗi ở bước check quyền → vẫn cho qua)
- [ ] **White-box:** tìm `catch` rỗng, `catch` trả về `true`, exception handler toàn cục có in chi tiết ra client không

**Tool:** Burp Intruder với payload fuzzing (SecLists `Fuzzing/`), ffuf, Semgrep rule cho empty catch.

---

## 10. Cryptography — `WSTG-CRYP`  *(Top 10:2025 A04)*

- [ ] **CRYP-01** TLS yếu: protocol cũ (SSLv3, TLS 1.0/1.1), cipher yếu, cert hết hạn/sai, thiếu HSTS
- [ ] **CRYP-02** Padding oracle
- [ ] **CRYP-03** Dữ liệu nhạy cảm truyền qua kênh không mã hóa
- [ ] **CRYP-04** Thuật toán mã hóa yếu (MD5, SHA1, DES, ECB mode, IV cố định)
- [ ] Dữ liệu nhạy cảm trong response thừa (PII, hash mật khẩu trả về trong API)
- [ ] **White-box:** key/IV hardcode, `Math.random()`/`rand()` dùng cho token bảo mật, tự chế crypto

**Tool:** testssl.sh, sslyze, Nmap `ssl-enum-ciphers`, PadBuster, Burp extension "Padding Oracle Hunter", CyberChef, Semgrep crypto rules.

---

## 11. Business Logic — `WSTG-BUSL`  *(Top 10:2025 A06 Insecure Design — scanner gần như không tìm được, phải test tay)*

- [ ] **BUSL-01** Validate dữ liệu nghiệp vụ (số lượng âm, giá 0, giảm giá > 100%)
- [ ] **BUSL-02** Giả mạo request (sửa giá, sửa ID sản phẩm trong giỏ hàng)
- [ ] **BUSL-03** Kiểm tra tính toàn vẹn (dữ liệu client gửi lên mà server tin tưởng)
- [ ] **BUSL-04** Process timing
- [ ] **BUSL-05** Giới hạn số lần dùng chức năng (dùng voucher nhiều lần, vote nhiều lần)
- [ ] **BUSL-06** Bỏ qua bước trong workflow (nhảy thẳng từ giỏ hàng → xác nhận thanh toán)
- [ ] **BUSL-07** Chống lạm dụng (spam OTP/SMS, tạo tài khoản hàng loạt)
- [ ] **BUSL-08** Upload file loại không mong đợi
- [ ] **BUSL-09** Upload file độc hại
- [ ] **Race condition**: rút tiền / dùng voucher / chuyển khoản đồng thời (single-packet attack)
- [ ] Integer overflow / làm tròn số trong tính tiền
- [ ] **White-box:** đọc luồng thanh toán / chuyển tiền / cấp quyền trong code, tìm chỗ thiếu transaction/lock

**Tool:** Burp Repeater (send group in parallel), **Turbo Intruder** (race condition), Burp "Logger++", Postman CLI (chạy lại chuỗi request nghiệp vụ theo thứ tự / bỏ bước).

---

## 12. Client-side — `WSTG-CLNT`

- [ ] **CLNT-01** DOM-based XSS (source: `location.hash`, `postMessage`, `document.referrer`; sink: `innerHTML`, `eval`, `document.write`)
- [ ] **CLNT-02** JavaScript execution
- [ ] **CLNT-03** HTML injection
- [ ] **CLNT-04** Client-side URL redirect
- [ ] **CLNT-05** CSS injection
- [ ] **CLNT-06** Client-side resource manipulation
- [ ] **CLNT-07** CORS
- [ ] **CLNT-08** Cross-site flashing (legacy)
- [ ] **CLNT-09** Clickjacking
- [ ] **CLNT-10** WebSocket (CSWSH — Cross-Site WebSocket Hijacking, auth trên WS, injection qua message)
- [ ] **CLNT-11** Web messaging (`postMessage` không kiểm tra origin)
- [ ] **CLNT-12** Browser storage (token/PII trong `localStorage`, `sessionStorage`, IndexedDB)
- [ ] **CLNT-13** Cross-site script inclusion (XSSI)
- [ ] **CLNT-14** Reverse tabnabbing
- [ ] Source map (`.js.map`) bị public → lộ source frontend
- [ ] Thư viện JS lỗi thời

**Tool:** Burp **DOM Invader**, Chrome DevTools, Retire.js, sourcemapper / unwebpack-sourcemap, Burp Clickbandit, Postmessage-tracker extension.

---

## 13. API Testing — `WSTG-APIT` + **OWASP API Security Top 10:2023**

- [ ] **API1** BOLA — Broken Object Level Authorization (= IDOR trên API)
- [ ] **API2** Broken Authentication (API key trong URL, token không hết hạn)
- [ ] **API3** Broken Object Property Level Authorization (excessive data exposure + mass assignment)
- [ ] **API4** Unrestricted Resource Consumption (không rate limit, `limit=999999`, upload lớn)
- [ ] **API5** Broken Function Level Authorization
- [ ] **API6** Unrestricted Access to Sensitive Business Flows
- [ ] **API7** SSRF
- [ ] **API8** Security Misconfiguration
- [ ] **API9** Improper Inventory Management (API version cũ `/v1/` còn sống, môi trường dev/staging public)
- [ ] **API10** Unsafe Consumption of APIs (tin tưởng dữ liệu từ API bên thứ ba)
- [ ] GraphQL: introspection bật, batching attack (brute-force OTP trong 1 request), query depth/DoS, field suggestion lộ schema, IDOR qua node ID
- [ ] REST: thử content-type khác (JSON → XML để thử XXE), đổi method, version cũ
- [ ] gRPC / WebSocket nếu có

**Tool:** Postman CLI (import OpenAPI → collection, chạy test lặp lại theo role), Burp + extension "OpenAPI Parser" / "InQL" (GraphQL), graphql-cop, GraphQL Voyager, Clairvoyance (khôi phục schema khi tắt introspection), Kiterunner (brute-force API route), Arjun, ZAP API scan, Nuclei.

---

## 14. Logging & Monitoring  *(Top 10:2025 A09 — chủ yếu white-box / phỏng vấn)*

- [ ] Sự kiện quan trọng có được log: login thành công/thất bại, đổi quyền, đổi mật khẩu, thao tác admin
- [ ] Log có chứa dữ liệu nhạy cảm không (mật khẩu, token, số thẻ)
- [ ] Log injection (CRLF, giả mạo dòng log)
- [ ] Có cảnh báo khi bị brute-force / scan không (hỏi blue team sau khi test)

**Tool:** Review code thủ công, Semgrep rule phát hiện log dữ liệu nhạy cảm.

---

## 15. Mapping nhanh OWASP Top 10:2025 → Mục checklist

| OWASP Top 10:2025 | Mục trong checklist |
|---|---|
| A01 Broken Access Control | §6, §13 (API1, API3, API5), CONF-11, INPV-19 (SSRF) |
| A02 Security Misconfiguration | §3, §1.3 |
| A03 Software Supply Chain Failures | §1.4, §12 (thư viện JS) |
| A04 Cryptographic Failures | §10, SESS-02 |
| A05 Injection | §8 |
| A06 Insecure Design | §11 |
| A07 Authentication Failures | §4, §5, SESS-10 |
| A08 Software or Data Integrity Failures | Deserialization (§8.2), CI/CD (§1.4), SRI cho script CDN |
| A09 Security Logging & Alerting Failures | §14 |
| A10 Mishandling of Exceptional Conditions | §9 |

---

## 16. So sánh cách tiếp cận White-box vs Gray-box

| Khía cạnh | White-box | Gray-box |
|---|---|---|
| Đầu vào | Source code, config, tài khoản, tài liệu | Tài khoản các role, tài liệu API, kiến trúc sơ bộ |
| Thế mạnh | Tìm lỗi sâu: logic, crypto, deserialization, secret, endpoint ẩn | Mô phỏng attacker có tài khoản (insider / user đã đăng ký) |
| Trọng tâm | SAST + review thủ công source→sink, sau đó **xác nhận bằng dynamic test** | Access control (IDOR, privilege escalation), business logic, injection |
| Tool chủ lực | Semgrep, CodeQL, SonarQube, Gitleaks, Trivy, Dependency-Check | Burp Suite (Autorize, Param Miner, Turbo Intruder), Nuclei, ffuf, sqlmap |
| Nguyên tắc | Mọi finding từ SAST phải có PoC dynamic hoặc lý giải rõ data flow | Mọi request quan trọng phải được replay với token của role/tài khoản khác |

---

## 17. Reporting

- [ ] Mỗi finding gồm: tiêu đề, mức độ (**CVSS v4.0** hoặc OWASP Risk Rating), mã WSTG / CWE / OWASP Top 10, endpoint bị ảnh hưởng, các bước tái hiện, request/response làm bằng chứng, ảnh chụp, tác động, khuyến nghị khắc phục (white-box: chỉ ra **file:dòng** và đề xuất patch)
- [ ] Executive summary cho cấp quản lý
- [ ] Danh sách những gì đã test nhưng **không** phát hiện lỗi (coverage)
- [ ] Dọn dẹp: xóa webshell, tài khoản test, dữ liệu đã tạo
- [ ] Retest sau khi khắc phục

**Tool:** Ghostwriter, PwnDoc, SysReptor, Dradis, CVSS calculator (FIRST.org).

---

## Phụ lục: Bộ tool tối thiểu nên cài

| Nhóm | Tool |
|---|---|
| Proxy | Burp Suite Pro (+ Autorize, Param Miner, Turbo Intruder, JWT Editor, Logger++, HTTP Request Smuggler, InQL, DOM Invader, Collaborator) / OWASP ZAP / Caido |
| Recon | Subfinder, Amass, httpx, Nmap, Katana, gau, WhatWeb, wafw00f |
| Fuzzing / content discovery | ffuf, feroxbuster, Arjun, Kiterunner, SecLists |
| Scanner | Nuclei, Nikto, Burp Scanner |
| Exploit chuyên biệt | sqlmap, ghauri, commix, SSTImap, Dalfox, jwt_tool, ysoserial, PHPGGC, SSRFmap, interactsh |
| SAST / SCA / Secret | Semgrep, CodeQL, SonarQube, Gitleaks, TruffleHog, Trivy, OWASP Dependency-Check, OSV-Scanner |
| API | Postman CLI, graphql-cop, Clairvoyance |
| TLS | testssl.sh, sslyze |
| Wordlist | SecLists, Assetnote wordlists, PayloadsAllTheThings, HackTricks (tham khảo) |
