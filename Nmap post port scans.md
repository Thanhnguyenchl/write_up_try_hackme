# Nmap post port scans

## Task 2

phát hiện các service của các port

- `-sV`: nhận diện dịch vụ và phiên bản trên các cổng mở.
- `--version-intensity <0-9>`: mức thăm dò, mặc định `7`. Mức cao thử nhiều probe hơn, thường chậm hơn.
- `--version-all`: tương đương `--version-intensity 9`, mức thăm dò cao nhất; không có nghĩa là quét mọi cổng.

Ví dụ (thay IP bằng máy lab):

```bash
nmap -sV --version-all -p 22,80,443 192.168.56.10
```

Lưu ý: `--version-intensity` dùng **hai dấu gạch ngang**.

Tham khảo: [Tài liệu Nmap](https://nmap.org/book/man-version-detection.html).

## Task 3 Phát hiện OS từ nmap

- `-sS`: quét cổng TCP bằng SYN, không hoàn tất bắt tay TCP. SYN/ACK → `open`, RST → `closed`, không phản hồi sau các lần thử hoặc nhận lỗi ICMP phù hợp → `filtered`.
- `-O`: nhận diện hệ điều hành dựa trên đặc điểm phản hồi TCP/IP. Chữ `O` viết hoa, không phải số `0`.

Ví dụ trên Linux (thay IP bằng máy lab):

```bash
sudo nmap -sS -O 192.168.56.10
```

Lưu ý: cần quyền gửi gói tin raw (thường là root/Administrator). Nhận diện OS hiệu quả hơn khi tìm được ít nhất một cổng TCP mở và một cổng TCP đóng; kết quả có thể chưa chính xác. SYN scan vẫn có thể bị hệ thống giám sát phát hiện.

Tham khảo: [SYN scan](https://nmap.org/book/synscan.html), [OS detection](https://nmap.org/book/man-os-detection.html).

## Task 4 Nmap Scripting Engine (NSE)

NSE là bộ máy chạy script Lua của Nmap, giúp tự động tìm hiểu sâu và kiểm tra dịch vụ.

- **Cơ chế:** với script kiểm tra dịch vụ, Nmap tìm cổng/dịch vụ → xét điều kiện chạy của script được chọn → script gửi yêu cầu, phân tích phản hồi → in kết quả. Nhiều script có thể chạy đồng thời; một số chạy trước/sau quét hoặc ở mức máy chủ.
- **Làm được gì:** lấy thông tin web, chứng chỉ TLS, liệt kê tài nguyên SMB, kiểm tra cấu hình và một số lỗ hổng; khả năng cụ thể tùy script.
- **Đầu ra:** thông tin hoặc kết quả kiểm tra theo tên script, thường nằm dưới cổng tương ứng. Mục đích là bổ sung bằng chứng để quyết định bước kiểm tra tiếp theo, không tự khẳng định mọi lỗ hổng đều khai thác được.
- **Dùng khi nào:** thường sau khi tìm được cổng mở và nhận diện dịch vụ, để thu thập thêm thông tin hoặc kiểm tra một vấn đề cụ thể.

Cách dùng (thay IP bằng máy lab):

```bash
nmap -sV -sC 192.168.56.10
nmap -sV -p 80 --script http-title 192.168.56.10
```

`-sC` chạy nhóm script mặc định (`--script default`); `--script http-title` chọn riêng script lấy tiêu đề trang web.

Đầu ra minh họa:

```text
80/tcp open  http
|_http-title: Lab Portal
```

Kết quả cho biết tiêu đề trang là `Lab Portal`, chưa phải phát hiện lỗ hổng. Nhóm mặc định không gồm tất cả script; các script thuộc nhóm `brute`, `dos`, `intrusive` có thể gây tác động lớn hơn, cần chọn theo mục tiêu kiểm thử.

Tham khảo: [NSE](https://nmap.org/book/nse.html), [cách dùng](https://nmap.org/book/nse-usage.html), [http-title](https://nmap.org/nsedoc/scripts/http-title.html).
