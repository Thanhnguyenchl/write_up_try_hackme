# SQL Injection Introduction

## Task 2

Kiến thức SQL chính cần nhớ (cú pháp MySQL):

- **Comment:** `-- ` (có khoảng trắng) hoặc `#` bỏ phần còn lại của dòng; `/* ... */` chú thích một đoạn. Trong SQLi, dùng để bỏ phần truy vấn dư.
- **UNION:** gộp kết quả các `SELECT`; phải cùng số cột và có kiểu dữ liệu tương thích. Dùng trong Union-Based SQLi.
- **LIKE:** tìm theo mẫu; `%` khớp 0 hoặc nhiều ký tự, `_` khớp một ký tự. Có thể dùng để dò dữ liệu trong Blind SQLi.
- **LIMIT offset, count:** bỏ `offset` hàng, lấy tối đa `count` hàng; ví dụ `LIMIT 2,1` lấy hàng thứ 3. Dùng `ORDER BY` để ổn định thứ tự.
- **CONCAT():** nối các giá trị trong một hàng. **GROUP_CONCAT():** gom giá trị nhiều hàng thành một chuỗi, có giới hạn độ dài.
- **information_schema:** tra cấu trúc database; `.tables` cho tên bảng, `.columns` cho tên cột. Trong MySQL, `table_schema` là tên database; thông tin thấy được tùy quyền.
- **Hệ quản trị:** cú pháp và hàm khác nhau giữa MySQL, PostgreSQL, MSSQL, SQLite, Oracle; cần xác định trước khi áp dụng.

## Task 3

**SQL Injection (SQLi)** xảy ra khi ứng dụng nối input vào câu SQL khiến dữ liệu người dùng được hiểu thành mã lệnh, làm thay đổi logic truy vấn.

Ví dụ: URL `/article?id=1` được dùng để tạo truy vấn lấy bài viết công khai:

```sql
SELECT * FROM articles WHERE id = 1 AND public = 1;
```

Nếu ứng dụng nối trực tiếp tham số `id`, input `1 OR 1=1-- -` có thể tạo thành:

```sql
SELECT * FROM articles WHERE id = 1 OR 1=1-- - AND public = 1;
```

`1=1` luôn đúng; `-- ` bỏ điều kiện `public = 1` trên cùng dòng. Database trả về mọi bài viết, kể cả bài riêng tư; ứng dụng hiển thị bao nhiêu còn tùy cách xử lý kết quả. MySQL cần khoảng trắng sau `--`.

**Ba kiểu SQLi — phân biệt theo cách nhận thông tin:**

| Kiểu            | Cơ chế và kết quả nhận được                                                                                                                                                                                                     | Thường dùng khi                                                                                |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **In-Band**     | Nhận trực tiếp qua phản hồi web. **Error-Based:** thông báo lỗi tiết lộ thông tin database. **Union-Based:** dùng `UNION SELECT` để đưa dữ liệu truy vấn khác lên trang.                                                        | Trang hiển thị dữ liệu hoặc lỗi SQL hữu ích.                                                   |
| **Blind**       | Không thấy trực tiếp dữ liệu/lỗi chi tiết, phải suy luận. **Boolean-Based:** so sánh nội dung hoặc hành vi khi điều kiện đúng/sai. **Time-Based:** tạo độ trễ có điều kiện (MySQL có `SLEEP()`) rồi so sánh thời gian phản hồi. | Dữ liệu không hiển thị nhưng có tín hiệu gián tiếp có thể lặp lại.                             |
| **Out-of-Band** | Nhận qua kênh khác, ví dụ yêu cầu DNS/HTTP do máy chủ database phát ra tới nơi giám sát.                                                                                                                                        | Kênh web khó quan sát; database phải hỗ trợ thao tác phù hợp, đủ quyền và có kết nối ra ngoài. |

**Authentication Bypass** là mục tiêu vượt qua đăng nhập bằng thay đổi logic SQL. Thành công/thất bại có thể là tín hiệu Boolean, nhưng bypass không phải một nhóm ngang hàng với ba kiểu trên.

**Nhận biết ban đầu:**

- Kiểm tra tham số URL, form, cookie và HTTP header nếu chúng được đưa vào truy vấn.
- Thử ký tự `'`, `"` hoặc điều kiện đúng/sai như `OR 1=1` và `OR 1=2` trong ngữ cảnh phù hợp; so sánh lỗi, nội dung và thời gian phản hồi.
- Một lỗi, phản hồi khác hoặc lần trả lời chậm chưa đủ xác nhận SQLi. Cần thử đối chứng và lặp lại; không có lỗi hiển thị cũng chưa loại trừ SQLi.

Ghi nhớ: **In-Band = đọc trực tiếp; Blind = suy luận; Out-of-Band = nhận qua kênh khác.**

## Task 4

**In-Band SQLi:** gửi input và nhận kết quả qua cùng kênh web; dữ liệu hoặc lỗi xuất hiện ngay trong phản hồi trang.

- **Error-Based:** tận dụng thông báo lỗi database để tìm hiểu cấu trúc truy vấn hoặc lấy dữ liệu qua lỗi. Thử `'` có thể gây lỗi cú pháp, nhưng một lỗi đơn lẻ chưa đủ khẳng định SQLi hay cách input được đặt trong truy vấn.
- **Union-Based:** thêm `UNION SELECT` để gộp dữ liệu từ truy vấn khác vào kết quả hiển thị. Chỉ đọc được dữ liệu mà tài khoản database có quyền truy cập.

**Quy trình Union-Based trong lab MySQL:** các ví dụ dưới giả định `id` là số, được nối trực tiếp vào SQL. Nếu input nằm trong chuỗi, phải xử lý dấu nháy phù hợp. `-- -` chứa khoảng trắng bắt buộc sau `--` và bỏ phần SQL còn dư trên dòng.

1. **Tìm số cột của kết quả truy vấn gốc:** tăng số giá trị trong `UNION SELECT` đến khi truy vấn hợp lệ. Ví dụ:

   ```sql
   1 UNION SELECT 1-- -
   1 UNION SELECT 1,2-- -
   1 UNION SELECT 1,2,3-- -
   ```

   Nếu dòng cuối hoạt động thì kết quả truy vấn gốc có **3 cột**, không có nghĩa bảng chỉ có 3 cột. Kiểu dữ liệu cũng phải tương thích; có thể dùng `NULL` thay số để giảm lỗi kiểu.

2. **Tìm cột hiển thị:** thử `0 UNION SELECT 1,2,3-- -`. Chọn ID không tồn tại để truy vấn gốc trả về rỗng (`0` không phải lúc nào cũng rỗng). Nếu thấy số `3`, dùng vị trí thứ 3 để hiển thị dữ liệu; cần kiểm tra nó nhận được chuỗi.

3. **Lấy tên database hiện tại:**

   ```sql
   0 UNION SELECT 1,2,database()-- -
   ```

4. **Liệt kê bảng trong database hiện tại:**

   ```sql
   0 UNION SELECT 1,2,group_concat(table_name) FROM information_schema.tables WHERE table_schema=database()-- -
   ```

5. **Liệt kê cột của bảng cần kiểm tra:** thay `target_table` bằng tên bảng tìm được. Lọc cả database để tránh nhầm bảng trùng tên.

   ```sql
   0 UNION SELECT 1,2,group_concat(column_name) FROM information_schema.columns WHERE table_schema=database() AND table_name='target_table'-- -
   ```

6. **Đọc dữ liệu lab:** thay tên bảng/cột bằng cấu trúc thực tế.

   ```sql
   0 UNION SELECT 1,2,group_concat(username,':',password SEPARATOR '<br>') FROM target_table-- -
   ```

   Kết quả dạng `username:password`; `GROUP_CONCAT()` có thể bị cắt theo giới hạn độ dài. Cột `password` cũng có thể chứa hash, không phải mật khẩu gốc.

Ghi nhớ: **số cột → cột hiển thị → database → bảng → cột → dữ liệu**. Trong Level 1 của Task 9 được mô tả trong bài, dùng ô **SQL Query** để quan sát input thay đổi câu SQL.

## Task 5

**Blind SQLi — Authentication Bypass (vượt đăng nhập)**

Không thấy dữ liệu/lỗi SQL trực tiếp; chỉ suy luận qua hành vi như đăng nhập thành công hay thất bại. Authentication Bypass là mục tiêu thay đổi logic xác thực; trong ví dụ này, trạng thái đăng nhập là tín hiệu quan sát.

**Cơ chế trong lab:** ứng dụng nối input vào SQL và cho đăng nhập nếu truy vấn trả về ít nhất một hàng:

```sql
SELECT * FROM users WHERE username='bob' AND password='secret123' LIMIT 1;
```

Nhập username `' OR 1=1-- -` và mật khẩu bất kỳ khiến truy vấn thành:

```sql
SELECT * FROM users WHERE username='' OR 1=1-- -' AND password='anything' LIMIT 1;
```

- `'` đóng chuỗi username; `OR 1=1` làm điều kiện luôn đúng.
- `-- ` bỏ phần kiểm tra mật khẩu và `LIMIT 1` trên cùng dòng. MySQL cần khoảng trắng sau `--`; dấu `;` không cần thiết ở đây.
- Nếu bảng có dữ liệu, truy vấn trả về các hàng. Bypass thành công khi ứng dụng dựa vào việc có hàng để chấp nhận đăng nhập.
- Nếu ứng dụng lấy hàng đầu tiên, tài khoản được chọn phụ thuộc kết quả; không bảo đảm là admin, nhất là khi không có `ORDER BY`.

**Nhắm tài khoản cụ thể:** username `admin'-- -` giữ điều kiện `username='admin'` và bỏ điều kiện mật khẩu. Chỉ có tác dụng nếu tài khoản tồn tại và logic đăng nhập dễ lỗi như trên.

**Biến thể:** MySQL có thể dùng `' OR 1=1#`. Payload phải phù hợp dấu nháy và cấu trúc truy vấn; kiểm tra cả username lẫn password vì vị trí dễ lỗi có thể khác nhau.

Trong Level 2 của Task 9 được mô tả trong bài, quan sát ô **SQL Query** để thấy input thay đổi truy vấn. So sánh với đăng nhập sai thông thường và xác nhận phiên đăng nhập thực sự, thay vì chỉ dựa vào chuyển trang.

## Task 6
