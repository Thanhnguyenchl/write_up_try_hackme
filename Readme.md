# Windows Privilege Escalation

## Task 3 Harversting Passwords from Usual Spot

### 1. Unattended Windows Installations (Cài đặt tự động)

Mục đích: Khi admin cài Windows cho hàng loạt máy, họ dùng Windows Deployment Services để triển khai 1 image chung qua mạng. Kiểu cài này gọi là “unattended” vì không cần tương tác người dùng, nhưng nó cần một tài khoản admin để setup ban đầu — và tài khoản đó có thể bị lưu lại trên máy.

Nơi cần kiểm tra: các file `Unattend.xml`, `sysprep.inf`, `sysprep.xml` trong `C:\`, `C:\Windows\Panther\`, `C:\Windows\system32\sysprep\`.

Ý nghĩa/bài học: Trong các file này đôi khi có khối `<Credentials>` chứa thẳng Username, Domain và Password của Administrator. → Automation tiện lợi nhưng hay để lại “dấu vết” mật khẩu.

### 2. PowerShell History

Mục đích: Mỗi khi user chạy lệnh trong PowerShell, nó được lưu vào một file lịch sử để tiện gõ lại lệnh cũ.

Cách khai thác:

```bat
type %userprofile%\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadline\ConsoleHost_history.txt
```

Lệnh này chỉ chạy được trong `cmd.exe`; muốn đọc từ PowerShell phải thay `%userprofile%` bằng `$Env:userprofile`.

Bài học: Nếu ai đó lỡ gõ mật khẩu ngay trên dòng lệnh, nó sẽ nằm nguyên trong file lịch sử này. → Đây chính là câu hỏi đầu tiên: mật khẩu của `julia.jones` là `ZuperCkretPa5z`. Không bao giờ nhập password dạng plaintext vào command line.

### 3. Saved Windows Credentials (Credential Manager)

Mục đích: Windows cho phép dùng credential của user khác và lưu lại chúng trên hệ thống.

Cách khai thác:

`cmdkey /list` → liệt kê credential đã lưu; bạn không thấy mật khẩu thật, nhưng nếu thấy credential đáng thử, có thể dùng nó với lệnh runas kèm tùy chọn `/savecred`.
`runas /savecred /user:mike.katz cmd.exe` → mở shell dưới danh nghĩa user đó mà không cần biết mật khẩu (vì nó đã được lưu sẵn).

Bài học: Đây là kỹ thuật “mượn” credential đã lưu. Nhiệm vụ yêu cầu bạn spawn shell cho `mike.katz` rồi lấy flag trên Desktop của ông ta.

### 4. IIS Configuration (web.config)

Mục đích: IIS là web server mặc định của Windows; cấu hình website lưu trong file `web.config` và có thể chứa mật khẩu database hoặc cơ chế xác thực.

Cách khai thác:

```bat
type C:\...\web.config | findstr connectionString
```

Đây là cách nhanh để tìm connection string của database trong file.
