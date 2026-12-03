# Protocols and Servers 2

## Task 1

Đọc hiểu cơ chế

## Task 2 Sniffing Attack

**Sniffing (nghe lén lưu lượng mạng)** là việc bắt và phân tích các gói tin. Nếu dữ liệu được truyền dưới dạng **cleartext (không mã hóa)**, người bắt được lưu lượng có thể đọc nội dung, bao gồm tên đăng nhập, mật khẩu hoặc email.

Sniffing vẫn có giá trị trong pentest nội bộ khi gặp hệ thống cũ, thiết bị IoT, dịch vụ không bắt buộc TLS hoặc kết nối nội bộ chưa được mã hóa. Bắt được gói tin không đồng nghĩa với đọc được dữ liệu đã mã hóa bằng TLS.

**Công cụ thường dùng:**

- **Tcpdump:** bắt gói tin bằng dòng lệnh, phù hợp với Linux và máy chủ.
- **Wireshark:** phân tích gói tin bằng giao diện đồ họa, hỗ trợ lọc và xem luồng trao đổi.
- **Tshark:** công cụ dòng lệnh dùng cùng bộ phân tích giao thức với Wireshark, phù hợp cho tự động hóa.
- Công cụ bổ sung: **tcpflow** ghép luồng TCP, **ngrep** tìm chuỗi trong lưu lượng, **NetworkMiner** trích xuất dữ liệu từ bản bắt gói tin.

**Điều kiện của lab:** máy bắt gói phải nhìn thấy lưu lượng giữa máy khách và máy chủ. Có thể bắt trực tiếp trên một đầu kết nối, tại cổng giám sát được cấu hình port mirroring hoặc tại vị trí MITM trong lab. Chỉ cùng mạng LAN và có quyền quản trị chưa đủ để thấy toàn bộ lưu lượng của máy khác qua switch.

**Ví dụ: bắt thông tin đăng nhập POP3**

POP3 dùng để lấy email từ máy chủ, mặc định sử dụng TCP port `110`. Nếu máy khách gửi lệnh `USER` và `PASS` trước khi có lớp mã hóa, thông tin đăng nhập có thể bị đọc trực tiếp.

Lệnh trong bài:

```bash
sudo tcpdump port 110 -A
```

| Thành phần | Ý nghĩa                                                                                |
| ---------- | -------------------------------------------------------------------------------------- |
| `sudo`     | Cấp quyền nâng cao để bắt gói tin; quyền cần thiết tùy cấu hình hệ thống.              |
| `tcpdump`  | Công cụ bắt và hiển thị gói tin.                                                       |
| `port 110` | Lọc gói có cổng nguồn hoặc cổng đích là `110`, nên có thể thấy cả hai chiều.           |
| `-A`       | Hiển thị dữ liệu dưới dạng ASCII để đọc văn bản cleartext; không có chức năng giải mã. |

**Các bước thực hành:**

1. Liệt kê giao diện mạng:

   ```bash
   sudo tcpdump -D
   ```

2. Bắt lưu lượng trên giao diện phù hợp, ví dụ `eth0`:

   ```bash
   sudo tcpdump -i eth0 -nn -A 'tcp port 110'
   ```

   Thay `eth0` bằng giao diện thực tế. `-nn` giữ địa chỉ IP và cổng ở dạng số.

3. Thực hiện thao tác đăng nhập hoặc kiểm tra email theo đề lab trong khi đang bắt gói.
4. Tìm `USER` và `PASS`; nhấn `Ctrl+C` để dừng.

Đoạn trao đổi minh họa đã lược bỏ tiêu đề gói tin, dùng tài khoản giả:

```text
Server → Client: +OK Lab POP3 service ready
Client → Server: USER labuser
Server → Client: +OK Send password
Client → Server: PASS DemoPass123
Server → Client: +OK Mailbox opened
```

Ở đây, tên đăng nhập là `labuser`, mật khẩu là `DemoPass123`. Người quan sát đọc được chúng vì chúng được gửi không mã hóa, không phải vì công cụ đã bẻ khóa mật khẩu.

**Nếu chưa thấy thông tin đăng nhập:** kiểm tra giao diện mạng, vị trí bắt lưu lượng, thời điểm bắt và cổng dịch vụ. Bắt sau khi đăng nhập sẽ bỏ lỡ thông tin xác thực. POP3 trên port `110` có thể nâng cấp sang TLS bằng `STLS`; POP3S trên port `995` dùng TLS ngay từ đầu. Khi thông tin đăng nhập nằm trong TLS, `-A` không thể tự đọc mật khẩu gốc. MITM cũng không tự động phá được TLS được thiết lập và xác thực đúng.

Tham khảo: [tcpdump](https://raw.githubusercontent.com/the-tcpdump-group/tcpdump/master/tcpdump.1.in), [POP3 — RFC 1939](https://www.rfc-editor.org/rfc/rfc1939), [TLS cho POP3 — RFC 2595](https://www.rfc-editor.org/rfc/rfc2595), [TLS cho truy cập email — RFC 8314](https://www.rfc-editor.org/rfc/rfc8314.html).

Cơ bản hiểu các kiểu tấn công thôi không có gì lắm
