# Domio — CTF Writeup

> **Ứng dụng mục tiêu:** NexusCorp Portal  
> **Hệ điều hành:** Linux (Ubuntu)  
> **Chuỗi khai thác:** Thu thập thông tin → dò mật khẩu → IDOR → Blind XSS → API/JWT → đọc cấu hình → SSH → leo thang đặc quyền qua cron.

## 1. Tổng quan

Bài lab bắt đầu từ một cổng thông tin nội bộ có danh sách nhân sự công khai. Từ những username thu thập được, mình tìm được một tài khoản có mật khẩu yếu, khai thác API để đọc hồ sơ người dùng khác, rồi tiếp tục tiếp cận phiên quản trị thông qua chức năng tạo ticket hỗ trợ.

Sau đó, mình sử dụng API đọc file để lấy cấu hình ứng dụng, tìm được thông tin xác thực dùng được cho SSH và tiếp tục kiểm tra hệ thống. Điểm cuối của chuỗi khai thác là một script có quyền ghi cho nhóm `devops` nhưng được cron thực thi dưới quyền `root`.

| Thông tin                                   | Giá trị                            |
| ------------------------------------------- | ---------------------------------- |
| IP trong kết quả Nmap ban đầu               | `10.48.148.183`                    |
| IP dùng trong các bước khai thác web        | `10.48.135.56`                     |
| Web                                         | HTTP, cổng `80` — NexusCorp Portal |
| Truy cập từ xa                              | SSH, cổng `22`                     |
| Tài khoản web tìm được                      | `robert.wilson`                    |
| Tài khoản quản trị web                      | `laura.hayes`                      |
| Tài khoản hệ thống được ghi nhận ở bước sau | `devops`                           |

> Ghi chép sử dụng hai địa chỉ IP khác nhau ở các giai đoạn. Khi làm lại bài, cần thay bằng IP hiện tại của máy lab.

## 2. Trinh sát dịch vụ

Quét phiên bản dịch vụ và chạy các script mặc định của Nmap:

```bash
nmap -sV -sC 10.48.148.183
```

Kết quả:

```text
Starting Nmap 7.99 ( https://nmap.org ) at 2026-11-11 23:20 -0500
Nmap scan report for 10.48.148.183
Host is up (0.12s latency).
Not shown: 998 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13.16 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey:
|   256 78:45:ed:ba:72:b8:30:e0:1d:ab:d4:3f:3a:c7:68:d2 (ECDSA)
|_  256 33:aa:0a:db:b5:e7:53:01:38:48:ca:be:0f:6d:e5:3f (ED25519)
80/tcp open  http    Apache httpd 2.4.58 ((Ubuntu))
|_http-title: NexusCorp Portal
|_http-server-header: Apache/2.4.58 (Ubuntu)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 34.70 seconds
```

Hai cổng được phát hiện là `80` và `22`. Mình bắt đầu với ứng dụng web để tìm thông tin tài khoản; SSH là hướng truy cập tiếp theo nếu thu được thông tin xác thực phù hợp.

## 3. Thu thập thông tin từ ứng dụng web

### 3.1. Các đường dẫn đã ghi nhận

```text
http://10.48.135.56/
http://10.48.135.56/static/style.css
http://10.48.135.56/team.php
http://10.48.135.56/forgot.php
```

Trang danh sách nhân sự cung cấp họ tên, chức danh, bộ phận và email. Ban đầu, mình dự định dùng các thông tin này để kiểm tra chức năng quên mật khẩu tại `forgot.php`; ghi chép chưa có kết quả khai thác chức năng đó.

### 3.2. Danh sách nhân sự

Phần đứng trước `@nexus.corp` trong email được dùng làm danh sách username để kiểm tra đăng nhập.

| Họ tên        | Chức danh                 | Bộ phận              | Email                    | Username        |
| ------------- | ------------------------- | -------------------- | ------------------------ | --------------- |
| Laura Hayes   | Chief Information Officer | Executive Leadership | laura.hayes@nexus.corp   | `laura.hayes`   |
| Michael Chen  | Lead Security Engineer    | Information Security | michael.chen@nexus.corp  | `michael.chen`  |
| Sarah Johnson | Senior Software Engineer  | Engineering          | sarah.johnson@nexus.corp | `sarah.johnson` |
| Robert Wilson | DevOps Engineer           | Infrastructure       | robert.wilson@nexus.corp | `robert.wilson` |
| Emma Taylor   | Product Manager           | Product              | emma.taylor@nexus.corp   | `emma.taylor`   |
| David Brown   | Full Stack Developer      | Engineering          | david.brown@nexus.corp   | `david.brown`   |
| James Wright  | Systems Administrator     | Infrastructure       | james.wright@nexus.corp  | `james.wright`  |

## 4. Truy cập ban đầu — mật khẩu yếu

Khi thử đăng nhập bằng tài khoản `laura.hayes`, mình không thấy hệ thống chặn các lần nhập sai liên tiếp trong quá trình kiểm tra. Từ đó, mình dùng Hydra để dò mật khẩu với danh sách username đã thu thập.

Kết quả được lưu lại:

```text
[80][http-post-form] host: 10.48.135.56   login: robert.wilson   password: password
```

| Username        | Password   |
| --------------- | ---------- |
| `robert.wilson` | `password` |

Mình đăng nhập thành công vào ứng dụng bằng tài khoản này. Câu lệnh Hydra đầy đủ chưa được lưu trong ghi chép.

## 5. Flag 1 — IDOR tại API hồ sơ người dùng

### 5.1. Xác định endpoint

Sau khi đăng nhập, chức năng **My Profile API** dẫn đến đường dẫn:

```http
GET /api/users/profile.php?id=4
```

URL đầy đủ:

```text
http://10.48.135.56/api/users/profile.php?id=4
```

Phản hồi trả về hồ sơ của `robert.wilson`:

```json
{
  "id": 4,
  "username": "robert.wilson",
  "email": "robert.wilson@nexus.corp",
  "role": "user",
  "notes": ""
}
```

### 5.2. Thay đổi tham số `id`

Giữ nguyên phiên đăng nhập của Robert và đổi `id=4` thành `id=1`:

```http
GET /api/users/profile.php?id=1
```

API trả về hồ sơ của Laura:

```json
{
  "id": 1,
  "username": "laura.hayes",
  "email": "laura.hayes@nexus.corp",
  "role": "admin",
  "notes": "THM{1d0r_h0r1z0nt4l_4cc3ss_fl4g1}"
}
```

Việc thay đổi ID cho phép đọc dữ liệu của người dùng khác bằng cùng một phiên đăng nhập. Đây là bằng chứng của lỗi **IDOR (Insecure Direct Object Reference)** tại endpoint hồ sơ.

**Flag 1:**

```text
THM{1d0r_h0r1z0nt4l_4cc3ss_fl4g1}
```

### 5.3. Thông tin các tài khoản còn lại

Tiếp tục thay đổi ID, mình thu được các hồ sơ sau:

```json
[
  {
    "id": 2,
    "username": "michael.chen",
    "email": "michael.chen@nexus.corp",
    "role": "user",
    "notes": ""
  },
  {
    "id": 3,
    "username": "sarah.johnson",
    "email": "sarah.johnson@nexus.corp",
    "role": "user",
    "notes": ""
  },
  {
    "id": 5,
    "username": "emma.taylor",
    "email": "emma.taylor@nexus.corp",
    "role": "user",
    "notes": "Q3 migration notes: infra review pending approval"
  },
  {
    "id": 6,
    "username": "david.brown",
    "email": "david.brown@nexus.corp",
    "role": "user",
    "notes": ""
  },
  {
    "id": 7,
    "username": "james.wright",
    "email": "james.wright@nexus.corp",
    "role": "user",
    "notes": ""
  }
]
```

*Các phản hồi riêng lẻ được gom thành một mảng để dễ đọc.*

## 6. Flag 2 — Blind XSS trong ticket hỗ trợ

Tiếp tục kiểm tra ứng dụng, mình thấy phần **Support** cho phép tạo ticket để quản trị viên xử lý. Theo kết quả thử nghiệm đã ghi lại, nội dung ticket có thể thực thi JavaScript khi được quản trị viên xem, tạo thành lỗ hổng **Blind XSS**.

Chuỗi khai thác được ghi nhận:

1. Tạo ticket chứa script khai thác.
2. Khi quản trị viên xem ticket, script được thực thi trong phiên của họ.
3. Thu được cookie phiên từ lần thực thi đó.
4. Sử dụng cookie để truy cập ứng dụng với phiên của `laura.hayes`.
5. Truy cập `/admin` và lấy flag thứ hai.

**Kết quả:** Đã ghi nhận việc truy cập được trang quản trị và lấy Flag 2. Payload, request tạo ticket, cookie và giá trị flag chưa được lưu trong tài liệu gốc.

## 7. API/JWT — đọc cấu hình ứng dụng

### 7.1. Kiểm tra quyền trong token

Từ phiên của `laura.hayes`, mình lấy token qua chức năng API token rồi dùng token đó với API xem file. API vẫn yêu cầu quyền quản trị; khi giải mã token, claim `role` đang có giá trị `user`.

Theo ghi chép, mình đã nhờ AI hỗ trợ kiểm tra token và thay đổi `role` thành `admin`, sau đó tiếp tục thử API đọc file. Tài liệu chưa lưu token, thuật toán ký hoặc cách tạo chữ ký, nên chưa đủ bằng chứng để mô tả chính xác cơ chế xử lý JWT bị khai thác.

### 7.2. Đọc `config.php`

Lần đầu thử đọc `/opt/flag3.txt`, API báo chỉ cho phép đọc file trong thư mục:

```text
/var/www/html
```

Sau khi tham khảo các vị trí cấu hình thường gặp trong thư mục web, mình thử đọc `config.php` và nhận được nội dung:

```php
<?php
define('DB_HOST', 'localhost');
define('DB_NAME', 'nexusdb');
define('DB_USER', 'app_user');
define('DB_PASS', 'D3v0ps!2024');
define('JWT_SECRET', 'nexus_jwt_s3cr3t_2024');
define('APP_SECRET', 'nexus_app_k3y_2024');

function get_db() {
    $pdo = new PDO('mysql:host='.DB_HOST.';dbname='.DB_NAME, DB_USER, DB_PASS);
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    return $pdo;
}
?>
```

Các thông tin đáng chú ý:

| Khóa cấu hình | Giá trị                 |
| ------------- | ----------------------- |
| `DB_HOST`     | `localhost`             |
| `DB_NAME`     | `nexusdb`               |
| `DB_USER`     | `app_user`              |
| `DB_PASS`     | `D3v0ps!2024`           |
| `JWT_SECRET`  | `nexus_jwt_s3cr3t_2024` |
| `APP_SECRET`  | `nexus_app_k3y_2024`    |

Việc đọc được file cấu hình làm lộ thông tin xác thực cơ sở dữ liệu và các secret của ứng dụng.

## 8. SSH — Flag 3 và Flag 4

### 8.1. Truy cập hệ thống qua SSH

Sau khi lấy được thông tin cấu hình, mình thử dùng thông tin xác thực thu được để đăng nhập SSH và thành công. Ở các bước kiểm tra hệ thống tiếp theo, tài khoản được ghi nhận là `devops`.

> File cấu hình khai báo `DB_USER=app_user`, trong khi ghi chép sau SSH nhắc đến `devops`. Câu lệnh SSH và cặp username/password đăng nhập thành công chưa được lưu, nên cần bổ sung để xác định rõ bước chuyển này.

### 8.2. Flag 3 — `/opt/flag3.txt`

Sau khi có quyền truy cập hệ thống, mình đọc được file flag trong `/opt`:

```text
/opt/flag3.txt
```

**Kết quả:** Đã ghi nhận lấy được Flag 3; giá trị flag chưa được lưu.

### 8.3. Flag 4 — `user.txt`

Trong thư mục home của `devops`, mình tìm thấy và đọc được file:

```text
/home/devops/user.txt
```

**Kết quả:** Đã ghi nhận lấy được Flag 4; giá trị flag chưa được lưu.

## 9. Leo thang đặc quyền — script được cron chạy bằng root

Tài khoản hiện tại không thể chuyển sang root bằng `sudo su`, nên mình tiếp tục kiểm tra các tác vụ chạy tự động và quyền ghi trên những file liên quan.

### 9.1. Xác định tài khoản hiện tại

Dòng tương ứng trong `/etc/passwd`:

```text
devops:x:1001:1001::/home/devops:/bin/bash
```

| Thuộc tính | Giá trị        |
| ---------- | -------------- |
| Username   | `devops`       |
| UID        | `1001`         |
| GID chính  | `1001`         |
| Home       | `/home/devops` |
| Shell      | `/bin/bash`    |

### 9.2. Kiểm tra quyền của `health_report.sh`

Script được xác định trong ghi chép:

```text
/opt/monitoring/health_report.sh
```

Dòng phân quyền từ kết quả `ls -la`:

```text
-rwxrwxr-- 1 root devops    78 Nov 13 02:07 health_report.sh
```

| Đối tượng          | Quyền | Ý nghĩa              |
| ------------------ | ----- | -------------------- |
| Chủ sở hữu: `root` | `rwx` | Đọc, ghi và thực thi |
| Nhóm: `devops`     | `rwx` | Đọc, ghi và thực thi |
| Người dùng khác    | `r--` | Chỉ đọc              |

Điểm quan trọng là **nhóm `devops` có quyền ghi lên script**. Vì vậy, tài khoản thuộc nhóm này có thể sửa nội dung file dù chủ sở hữu là `root`.

### 9.3. Vì sao script này dẫn đến quyền root?

Theo ghi chép, cron gọi script trên mỗi phút dưới quyền `root`. Hai điều kiện kết hợp tạo thành đường leo thang đặc quyền:

1. Tài khoản `devops` có thể sửa nội dung `health_report.sh`.
2. Cron thực thi nội dung của script bằng quyền `root`.

Khi cron chạy, lệnh trong script được thực thi bằng quyền của tài khoản chạy tác vụ. Việc script do một user khác chỉnh sửa không làm giảm quyền thực thi của cron.

Ghi chép cho biết script đã được thay bằng lệnh reverse shell sử dụng `nc`, và nội dung sửa đổi đã được kiểm tra qua `cat health_report.sh`. Tuy nhiên, payload, bằng chứng lịch cron, kết quả xác nhận phiên root và giá trị flag cuối chưa được lưu lại.

Đây là trường hợp **Insecure Cron Job / Writable Script**: một tác vụ đặc quyền thực thi file mà tài khoản ít quyền hơn có thể chỉnh sửa. Khi rà soát tiến trình, có thể dùng công cụ như `pspy64` để quan sát tác vụ tự động; tài liệu hiện tại chưa lưu đầu ra của công cụ này.

## 10. Tổng hợp kết quả và phần cần bổ sung

| Mốc                    | Vị trí / kỹ thuật                             | Kết quả đã ghi nhận                                               |
| ---------------------- | --------------------------------------------- | ----------------------------------------------------------------- |
| Truy cập web           | Mật khẩu yếu                                  | `robert.wilson:password`                                          |
| Flag 1                 | IDOR tại `/api/users/profile.php?id=1`        | `THM{1d0r_h0r1z0nt4l_4cc3ss_fl4g1}`                               |
| Flag 2                 | Blind XSS → phiên quản trị → `/admin`         | Đã lấy; chưa lưu giá trị                                          |
| Thông tin cấu hình     | API đọc `config.php`                          | Thông tin DB, JWT secret và app secret                            |
| Flag 3                 | `/opt/flag3.txt`                              | Đã lấy; chưa lưu giá trị                                          |
| Flag 4                 | `/home/devops/user.txt`                       | Đã lấy; chưa lưu giá trị                                          |
| Quyền root / flag cuối | Script có quyền ghi, được cron chạy bằng root | Đã ghi nhận sửa script; cần bổ sung bằng chứng phiên root và flag |
