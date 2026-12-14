# Giải mã Chi tiết Cheatsheet Linux & Bash

Tài liệu này dịch toàn bộ các ký hiệu viết tắt, cờ lệnh (flags) và cấu trúc khó hiểu trên bảng **Cheatsheet Linux** sang tiếng Việt dễ hiểu kèm ví dụ thực tế để bạn áp dụng ngay khi làm bài thi.

---

## Phần 1: Đọc file, Tìm kiếm & Đường ống (Pipe)

Đây là phần quan trọng nhất để xử lý dữ liệu văn bản, lọc log và thống kê.

### 1. Các ký hiệu điều hướng luồng dữ liệu (`>`, `>>`, `|`, `2>&1`)
Hãy tưởng tượng mỗi lệnh Linux có 2 vòi nước chảy ra: **Vòi kết quả đúng (`1` - stdout)** và **Vòi báo lỗi (`2` - stderr)**.

* `lệnh > file.txt`: Hứng vòi kết quả đổ vào file. **Xóa sạch nội dung cũ** của file rồi mới ghi. (Nếu đứng một mình `> file.txt` thì file bị làm rỗng).
* `lệnh >> file.txt`: Hứng vòi kết quả **nối thêm vào cuối** file (giữ nguyên nội dung cũ).
* `lệnh 2> file_loi.txt`: Chỉ hứng vòi báo lỗi đưa vào file.
* `lệnh 2>&1`: Gộp vòi báo lỗi (`2`) chảy chung vào vòi kết quả (`1`). Thường dùng chung với chuyển hướng: `lệnh > tat_ca.log 2>&1` (ghi cả kết quả lẫn lỗi vào cùng 1 file).
* `lệnh > /dev/null`: `/dev/null` là "hố đen" của Linux. Đổ vào đây nghĩa là vứt bỏ kết quả, không cho hiện lên màn hình.
* `lệnh_1 | lệnh_2` (Dấu Pipe): Lấy đầu ra của `lệnh_1` làm đầu vào cho `lệnh_2`.

### 2. Giải mã các lệnh xử lý chữ hay đi kèm nhau
* `wc -l < file.txt`: Đếm số dòng của file. 
  * *Mẹo:* Nếu viết `wc -l file.txt` (không có dấu `<`), nó sẽ in ra `15 file.txt` (kèm tên file). Dùng dấu `<` giúp chỉ lấy mỗi con số `15` để dễ ghép vào câu `echo`.
* `grep -v "từ_khóa"`: Cờ `-v` là **đảo ngược** (lấy những dòng KHÔNG chứa từ khóa). `-i` là không phân biệt hoa thường. `-c` là đếm số dòng khớp.
* `cut -d',' -f2 data.csv`: Cắt cột dữ liệu.
  * `-d','` (delimiter): Quy định dấu ngăn cách giữa các cột là dấu phẩy.
  * `-f2` (field): Lấy cột thứ 2 (đếm từ 1).
* `sort` và `uniq -c`: 
  * `sort -n`: Sắp xếp theo giá trị số học (nếu không có `-n`, số `10` sẽ đứng trước số `2` vì xếp theo bảng chữ cái).
  * `sort -r`: Sắp xếp giảm dần (từ lớn về bé).
  * `uniq -c`: Gộp các dòng giống nhau nằm cạnh nhau và đếm số lần xuất hiện. **Lưu ý:** `uniq` chỉ gộp được khi các dòng giống nhau đứng liền kề, nên bắt buộc phải chạy `sort` trước rồi mới `| uniq -c`.

**Ví dụ giải mã dòng cuối mục 2 trên Cheatsheet:**
```bash
cut -d',' -f3 diem.csv | sort | uniq -c | sort -rn
```
*Ý nghĩa từng khúc:* Lấy cột 3 file `diem.csv` $\rightarrow$ sắp xếp cho các điểm giống nhau đứng cạnh nhau $\rightarrow$ đếm xem mỗi mức điểm xuất hiện bao nhiêu lần $\rightarrow$ sắp xếp kết quả đếm theo số học giảm dần (điểm phổ biến nhất lên đầu).

---

## Phần 2: Giải mã mục Shell Script (Phần dễ rối nhất)

### 1. Bảng dịch các ký hiệu đặc biệt trong Bash

| Ký hiệu trên Cheatsheet | Tên gọi & Bản chất | Ví dụ minh họa |
| :--- | :--- | :--- |
| `set -euo pipefail` | "Áo giáp" bảo vệ script | `-e`: Lệnh nào lỗi là dừng script ngay.<br>`-u`: Gọi biến chưa khai báo là báo lỗi ngay.<br>`-o pipefail`: Lệnh ở giữa đường ống `|` lỗi cũng tính là lỗi. |
| `"$1"`, `"$2"` | Đối số dòng lệnh | Khi chạy `bash app.sh /tmp 50`, trong script `"$1"` là `/tmp`, `"$2"` là `50`. |
| `"${BIEN:-mac_dinh}"` | Giá trị dự phòng | `DIR="${1:-.}"` $\rightarrow$ Nếu người dùng có truyền `$1` thì lấy `$1`, nếu bỏ trống thì tự lấy dấu `.` (thư mục hiện tại). |
| `$(lệnh)` | Command Substitution | Chạy lệnh bên trong ngoặc rồi lấy kết quả văn bản thay thế vào vị trí đó. VD: `echo "Hôm nay: $(date)"`. |
| `"$BIEN"` vs `'$BIEN'` | Nháy kép vs Nháy đơn | Nháy kép `"..."` cho phép Bash dịch giá trị biến bên trong. Nháy đơn `'...'` giữ nguyên văn bản thô (in ra đúng chữ `$BIEN`). |
| `>&2` | Đẩy thông báo sang luồng lỗi | `echo "Sai tham số" >&2` $\rightarrow$ In câu báo lỗi vào đúng kênh `stderr` theo chuẩn Linux. |

### 2. Giải mã câu lệnh điều kiện `if [ ... ]`
Trên Cheatsheet có dòng:
```bash
if [ -f "$F" ]; then echo "có file"; else echo "không có" >&2; exit 1; fi
```
* **Quy tắc dấu cách bắt buộc:** Bên trong cặp ngoặc vuông `[` và `]` **phải có dấu cách** ở hai đầu (`[ -f "$F" ]`). Viết dính `[-f "$F"]` sẽ báo lỗi ngay lập tức.
* **Các phép thử thường gặp:**
  * `[ -f "$F" ]`: Kiểm tra `$F` có tồn tại và là **file thường** không.
  * `[ -d "$D" ]`: Kiểm tra `$D` có tồn tại và là **thư mục** không.
  * `[ -e "$X" ]`: Kiểm tra `$X` có tồn tại không (bất kể file hay thư mục).
  * `[ -z "$X" ]`: Kiểm tra chuỗi `$X` có bị **rỗng** không.
  * `[ ! -d "$D" ]`: Dấu `!` là **phủ định** (nếu `$D` KHÔNG phải là thư mục).
  * So sánh số dùng chữ: `-eq` (bằng), `-lt` (nhỏ hơn), `-gt` (lớn hơn). VD: `[ "$SO" -gt 10 ]`.

### 3. Biến `PATH` và Nén file `tar`
* `export PATH="<thư-mục>:$PATH"`: Khi bạn gõ một lệnh, Linux sẽ tìm file chạy của lệnh đó trong các thư mục liệt kê ở biến `PATH`. Câu lệnh này giúp nhét thêm `<thư-mục>` của bạn lên đầu danh sách ưu tiên tìm kiếm.
* `tar czf backup.tar.gz -C /duong/dan thu_muc_con`:
  * `c`: Create (tạo file nén).
  * `z`: Nén theo chuẩn gzip (`.gz`).
  * `f`: File (chỉ định tên file nén đầu ra ngay phía sau).
  * `-C /duong/dan`: Nhảy vào `/duong/dan` trước rồi mới nén `thu_muc_con` (giúp bên trong file nén không bị chứa cả cây thư mục dài ngoằng từ gốc).
  * Để xem danh sách file bên trong mà không giải nén: đổi `c` thành `t` (`tar tzf backup.tar.gz`).

---

## Phần 3: Quyền file (`chmod`)

Mỗi file có 3 nhóm quyền theo thứ tự: **Chủ sở hữu (u)** — **Nhóm (g)** — **Người khác (o)**.
Mỗi nhóm là tổng của 3 con số: **Đọc (`r` = 4)** + **Ghi (`w` = 2)** + **Chạy (`x` = 1)**.

* `755` (`rwxr-xr-x`): Chủ sở hữu toàn quyền (`4+2+1=7`), người khác chỉ được đọc và chạy (`4+1=5`). Dùng cho **file script (`.sh`) và thư mục**.
* `644` (`rw-r--r--`): Chủ sở hữu đọc/ghi (`4+2=6`), người khác chỉ đọc (`4`). Dùng cho **file văn bản, cấu hình, code**.
* `600` (`rw-------`): Chỉ chủ sở hữu được đọc/ghi, người khác cấm tuyệt đối (`0`). Bắt buộc dùng cho **khóa bí mật SSH (`id_ed25519`)**.

---

## Phần 4: Tiến trình, Cron & SSH

### 1. Quản lý tiến trình chạy ngầm
* `nohup python app.py > app.log 2>&1 &`:
  * `nohup`: Giúp chương trình không bị tắt khi bạn đóng cửa sổ terminal / ngắt kết nối SSH.
  * `&` ở cuối dòng: Đẩy lệnh xuống chạy ngầm để trả lại màn hình gõ lệnh cho bạn.
* `kill -15 <PID>` (SIGTERM): Yêu cầu tiến trình dừng lại một cách lịch sự (lưu dữ liệu rồi thoát).
* `kill -9 <PID>` (SIGKILL): Ép buộc giết chết tiến trình ngay lập tức khi nó bị treo cứng.

### 2. Đọc lịch chạy tự động `crontab`
Cấu trúc gồm **5 dấu sao** rồi tới lệnh: `[Phút] [Giờ] [Ngày] [Tháng] [Thứ] <lệnh>`
* Dấu `*` nghĩa là "mọi" (mọi phút, mọi giờ...).
* `*/10`: Cứ mỗi 10 đơn vị (VD: `*/10` ở cột phút là cứ 10 phút chạy 1 lần).
* **Ví dụ trên Cheatsheet:** `45 8 * * 1-5 /opt/app/bao-cao.sh`
  * Dịch từ trái sang phải: Phút `45`, Giờ `8`, mọi ngày, mọi tháng, từ Thứ Hai (`1`) đến Thứ Sáu (`5`) $\rightarrow$ Chạy script lúc **8:45 sáng các ngày từ Thứ 2 đến Thứ 6**.

### 3. File cấu hình tắt `~/.ssh/config`
Thay vì phải gõ dài dòng `ssh -i ~/.ssh/key_sv -p 2222 ubuntu@192.168.1.10`, bạn tạo cấu hình mẫu trên Cheatsheet thì sau này chỉ cần gõ ngắn gọn `ssh ten-gon`.
```text
Host ten-gon
    HostName 192.168.1.10
    User ubuntu
    Port 2222
    IdentityFile ~/.ssh/key_sv
```