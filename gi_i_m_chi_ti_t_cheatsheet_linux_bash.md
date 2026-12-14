# Giải mã Chi tiết Cheatsheet Linux & Bash

Tài liệu này dịch toàn bộ các ký hiệu viết tắt, cờ lệnh (flags) và cấu trúc khó hiểu trên bảng **Cheatsheet Linux** sang tiếng Việt dễ hiểu kèm ví dụ thực tế để bạn áp dụng ngay khi làm bài thi.

---

## Quy ước đọc cú pháp trên Cheatsheet
* `< >` (ngoặc nhọn): Chỗ bạn phải tự thay bằng giá trị thật của bài (ví dụ `<file>` $\rightarrow$ `app.log`). **Tuyệt đối không gõ dấu `<` và `>` vào lệnh**, nếu gõ Bash sẽ hiểu nhầm thành lệnh ghi/đọc file.
* `[ ]` (ngoặc vuông): Tham số tùy chọn, có thể bỏ qua mà lệnh vẫn chạy bình thường.

---

## Phần 1: File và thư mục

### 1. Di chuyển & Kiểm tra vị trí
* `pwd`: In ra đường dẫn tuyệt đối của thư mục bạn đang đứng hiện tại.
* `ls -la`: Liệt kê chi tiết (`-l`: xem quyền, kích thước, ngày sửa) tất cả file, bao gồm cả file ẩn bắt đầu bằng dấu `.` (`-a`, ví dụ `.env`, `.gitignore`).
* `cd <thư-mục>`: Chuyển sang thư mục khác.
  * `cd ~`: Nhảy nhanh về thư mục nhà (`$HOME`).
  * `cd ..`: Lùi ra thư mục cha bên ngoài 1 cấp.
  * `cd -`: Nhảy ngược lại thư mục bạn vừa đứng ngay trước đó.

### 2. Tạo, Sao chép, Di chuyển & Xóa
* `mkdir -p <a>/<b>/<c>`: Tạo cùng lúc nhiều tầng thư mục lồng nhau (`a` chứa `b`, `b` chứa `c`). Cờ `-p` (parents) giúp **tự tạo các thư mục cha nếu chưa có** và **không báo lỗi nếu thư mục đã tồn tại sẵn** (rất hay dùng trong script để chạy lại nhiều lần không bị chết).
* `cp <nguồn> <đích>`: Sao chép file. Muốn sao chép **cả thư mục** bắt buộc phải thêm cờ `-r` (đệ quy): `cp -r <thư-mục> <đích>`.
* `mv <cũ> <mới>`: Di chuyển file/thư mục sang chỗ khác hoặc đổi tên (nếu cùng nằm một thư mục). Khác với `cp`, `mv` di chuyển được cả thư mục mà **không cần `-r`**.
  * *Lưu ý chung cho `cp` và `mv`:* Nếu `<đích>` là một thư mục đã có sẵn, nguồn sẽ được đưa **vào bên trong** `<đích>`. Nếu `<đích>` chưa có, nó sẽ tạo bản sao hoặc đổi tên thành đúng `<đích>`.
* `rm <file>`: Xóa vĩnh viễn file (không có thùng rác).
  * `rm -r <thư-mục>`: Xóa cả thư mục và toàn bộ file bên trong.
  * `rm -rf <đích>`: Thêm cờ `-f` (force) để ép xóa mà **không hỏi xác nhận** và **không báo lỗi nếu file/thư mục đó không tồn tại**.
* `touch <file>`: Tạo một file rỗng mới (hoặc cập nhật thời gian sửa đổi nếu file đã tồn tại).

### 3. Tìm kiếm & Kiểm tra dung lượng
* `find <nơi-tìm> [điều-kiện]`: Quét đệ quy mọi thư mục con bên trong `<nơi-tìm>` (dùng `.` nếu tìm từ thư mục hiện tại, hoặc `"$1"` nếu tìm theo tham số truyền vào). Có thể ghép nhiều điều kiện trên cùng một dòng:
  * `-type f`: Chỉ lấy file thường (`-type d` là chỉ lấy thư mục).
  * `-name "*.py"`: Lọc theo tên. **Luôn bọc mẫu trong ngoặc kép** để tránh shell tự bung dấu `*` ở thư mục hiện tại.
  * `-size +10M`: Lọc file lớn hơn 10 MB (`+` là lớn hơn, `-` là nhỏ hơn; đơn vị `M` và `G` phải viết **HOA**, `k` và `c` viết thường).
* `du -sh <thư-mục>`: Tính tổng dung lượng (`-s`: summary) của **một thư mục cụ thể** theo đơn vị dễ đọc MB/GB (`-h`: human-readable).
* `df -h`: Kiểm tra dung lượng trống còn lại của **toàn bộ các ổ đĩa/phân vùng** trên máy.

### 4. Đường dẫn tuyệt đối và tương đối
* **Đường dẫn tuyệt đối:** Bắt đầu bằng dấu `/` (ví dụ `/home/sv/ai-api/app.log` hoặc dùng biến `"$HOME/ai-api"`). Đứng ở bất kỳ đâu trên máy gọi cũng trỏ đúng tới một chỗ duy nhất.
* **Đường dẫn tương đối:** Không bắt đầu bằng `/` (ví dụ `logs/app.log`, `./script.sh`). Luôn tính từ thư mục hiện tại (`pwd`), nên dễ lỗi nếu chạy script từ chỗ khác (như `cron`).

---

## Phần 2: Đọc file, Tìm kiếm & Đường ống (Pipe)

### 1. Xem nội dung file
* `cat <file>`: In toàn bộ nội dung file ra màn hình (cũng dùng để nối nhiều file: `cat f1 f2 > gop.txt`).
* `head -n 5 <file>`: Xem **5 dòng đầu tiên** của file.
* `tail -n 5 <file>`: Xem **5 dòng cuối cùng** của file.
  * `tail -n +2 <file>`: Có dấu `+` nghĩa là in **từ dòng số 2 trở đi tới hết file** (mẹo kinh điển để bỏ dòng tiêu đề đầu tiên của file CSV).
  * `tail -f <file>`: Theo dõi file log theo thời gian thực (có dòng mới ghi vào là hiện lên ngay).

### 2. Các ký hiệu điều hướng luồng dữ liệu (`>`, `>>`, `|`, `2>&1`)
Mỗi lệnh Linux có 2 luồng xuất dữ liệu: **Luồng kết quả đúng (`1` - stdout)** và **Luồng báo lỗi (`2` - stderr)**.
* `lệnh > file.txt`: Ghi kết quả vào file. **Xóa sạch nội dung cũ** của file rồi mới ghi. (Nếu đứng một mình `> file.txt` thì file bị làm rỗng nhưng vẫn giữ nguyên file).
* `lệnh >> file.txt`: **Ghi nối thêm** kết quả vào cuối file (giữ nguyên nội dung cũ).
* `lệnh 2> loi.txt`: Chỉ ghi thông báo lỗi vào file `loi.txt`.
* `lệnh > out.txt 2>&1`: Gộp luồng lỗi (`2`) chảy chung vào luồng kết quả (`1`) để lưu tất cả vào cùng một file.
* `lệnh > /dev/null` (hoặc `2>/dev/null`): Đổ kết quả (hoặc lỗi) vào "hố đen" để vứt bỏ, không hiện ra màn hình.
* `lệnh_1 | lệnh_2` (Pipe): Lấy đầu ra của `lệnh_1` làm đầu vào cho `lệnh_2`.

### 3. Lọc, Cắt cột, Sắp xếp & Thống kê
* `wc -l < file.txt`: Đếm số dòng của file. Dùng dấu `<` giúp chỉ in ra **mỗi con số** (ví dụ `15`) thay vì `15 file.txt`, rất tiện để ghép vào chuỗi `echo`.
* `grep "mẫu" <file>`: Lọc ra các dòng chứa `"mẫu"`.
  * `-i`: Không phân biệt chữ hoa/thường.
  * `-v`: Đảo ngược — lấy các dòng **KHÔNG** chứa mẫu.
  * `-c`: Chỉ đếm xem có bao nhiêu dòng khớp.
  * `-E`: Dùng biểu thức chính quy mở rộng (ví dụ `grep -E "ERROR|WARN" app.log`).
* `cut -d',' -f2 data.csv`: Cắt lấy cột dữ liệu.
  * `-d','` (delimiter): Quy định dấu ngăn cách cột là dấu phẩy.
  * `-f2` (field): Lấy cột thứ 2 (`-f2-` có dấu gạch ngang phía sau nghĩa là lấy từ cột 2 tới hết dòng).
* `sort`: Sắp xếp các dòng theo thứ tự tăng dần.
  * `-n`: Sắp xếp theo giá trị số học (để số `2` đứng trước số `10`).
  * `-r`: Sắp xếp giảm dần (từ lớn về bé).
  * `-u`: Xóa các dòng trùng lặp sau khi sắp xếp.
  * `-t',' -k2`: Chia cột theo dấu `,` (`-t`) và sắp xếp dựa trên cột thứ 2 (`-k2`).
* `uniq -c`: Gộp các dòng giống nhau nằm cạnh nhau và đếm số lần lặp. **Bắt buộc phải chạy `sort` trước rồi mới `| uniq -c`** vì `uniq` chỉ gộp được các dòng đứng liền kề.

**Giải mã chuỗi ví dụ trên Cheatsheet:**
```bash
cut -d',' -f3 diem.csv | sort | uniq -c | sort -rn
```
1. `cut -d',' -f3 diem.csv`: Lấy toàn bộ giá trị ở cột thứ 3 của file `diem.csv`.
2. `| sort`: Gom các điểm giống nhau về đứng cạnh nhau.
3. `| uniq -c`: Đếm xem mỗi mức điểm xuất hiện bao nhiêu lần.
4. `| sort -rn`: Sắp xếp số lần đếm giảm dần (`-r`) theo giá trị số (`-n`) để đưa mức điểm phổ biến nhất lên đầu.

---

## Phần 3: Quyền file (`chmod`)

Một bộ quyền gồm 3 nhóm đối tượng theo thứ tự: **Chủ sở hữu (u)** $\rightarrow$ **Nhóm (g)** $\rightarrow$ **Người khác (o)**.
Mỗi nhóm cộng dồn giá trị từ 3 quyền cơ bản: **Đọc `r` = 4**, **Ghi `w` = 2**, **Thực thi `x` = 1**.

* `chmod 755 <file>`: `7` (`4+2+1` = `rwx`) cho chủ sở hữu; `5` (`4+0+1` = `r-x`) cho nhóm và người khác. Dùng cho file script `.sh` hoặc thư mục.
* `chmod 644 <file>`: `6` (`4+2` = `rw-`) cho chủ sở hữu; `4` (`r--`) cho nhóm và người khác. Dùng cho file cấu hình, văn bản thông thường.
* `chmod 600 <file>`: Chỉ chủ sở hữu được đọc/ghi (`rw-`), tất cả người khác bị chặn hoàn toàn (`---`). Bắt buộc dùng cho khóa bí mật SSH (`id_ed25519`) hoặc file chứa mật khẩu `.env`.
* `chmod +x <file>`: Cấp thêm quyền chạy cho tất cả mọi người mà không làm thay đổi các quyền đọc/ghi hiện có.
* `chmod -R 755 <thư-mục>`: Cấp quyền đệ quy (`-R`) cho thư mục và toàn bộ file con bên trong.
* `stat -c "%a %n" <file>`: In quyền hiện tại của file dưới dạng 3 chữ số (ví dụ `755 run.sh`) để kiểm tra nhanh trong script.

---

## Phần 4: Shell Script (`.sh`)

### 1. Khung chuẩn đầu mỗi file script
```bash
#!/usr/bin/env bash
set -euo pipefail
```
* `#!/usr/bin/env bash` (Shebang): Báo cho hệ thống dùng trình thông dịch `bash` để chạy file này.
* `set -euo pipefail`: Bộ 3 chế độ an toàn:
  * `-e`: Có bất kỳ lệnh nào báo lỗi là dừng script ngay lập tức, không chạy bừa tiếp.
  * `-u`: Dùng nhầm biến chưa được gán giá trị sẽ báo lỗi ngay thay vì coi như chuỗi rỗng.
  * `-o pipefail`: Nếu một lệnh nằm giữa đường ống `|` bị lỗi, cả chuỗi ống đó bị tính là lỗi.

### 2. Biến, Ngoặc kép & Tham số dòng lệnh
* **Gán biến:** `THU_MUC="$HOME/du-an"` — **Tuyệt đối không có dấu cách** quanh dấu `=`.
* **Gọi biến:** Luôn bọc trong ngoặc kép `"$THU_MUC"` để không bị tách sai nếu đường dẫn chứa khoảng trắng.
  * Nháy kép `"$BIEN"`: Thay thế `$BIEN` bằng giá trị thật của nó.
  * Nháy đơn `'$BIEN'`: Giữ nguyên văn bản thô `$BIEN`, không thay giá trị.
* **Lấy kết quả của lệnh gán vào biến/chuỗi:** Dùng cú pháp `$(...)`, ví dụ:
  * `NGAY=$(date +%Y%m%d-%H%M)`
  * `echo "Số dòng: $(wc -l < data.txt)"`
* **Đối số dòng lệnh:** Khi chạy `bash script.sh tham_so_1 tham_so_2`, bên trong script tự nhận:
  * `"$1"`: Giá trị `tham_so_1`
  * `"$2"`: Giá trị `tham_so_2`
  * `"${1:-mac-dinh}"`: Nếu `$1` không được truyền hoặc rỗng, tự động lấy giá trị `mac-dinh` thay thế.

### 3. Điều kiện kiểm tra (`if`) & Vòng lặp (`for`)
* Cấu trúc kiểm tra:
  ```bash
  if [ -f "$F" ]; then
      echo "Có file"
  else
      echo "Không có" >&2
      exit 1
  fi
  ```
  *(Lưu ý: Bên trong `[ ... ]` bắt buộc phải có dấu cách sau `[` và trước `]`. `>&2` dùng để đẩy thông báo lỗi sang luồng lỗi chuẩn; `exit 1` thoát script và báo mã lỗi `1` thay vì `0` thành công).*
* Các phép thử hay dùng trong `[ ]`:
  * `-f "$F"`: Là file thường và có tồn tại.
  * `-d "$D"`: Là thư mục và có tồn tại.
  * `-e "$X"`: Tồn tại (không phân biệt file hay thư mục).
  * `-z "$X"`: Chuỗi bị rỗng (độ dài bằng 0).
  * `!`: Phủ định (ví dụ `[ ! -d "$D" ]` nghĩa là "nếu thư mục `$D` **không** tồn tại").
  * `=`: So sánh bằng giữa 2 chuỗi; `-eq`, `-lt`, `-gt`: So sánh bằng, nhỏ hơn, lớn hơn giữa 2 số nguyên.
* Vòng lặp duyệt file:
  ```bash
  for f in *.log; do
      echo "$f"
  done
  ```

### 4. Biến `PATH`, Chạy script & Nén file
* `export PATH="<thư-mục>:$PATH"`: Thêm `<thư-mục>` vào đầu danh sách tìm kiếm lệnh của hệ thống. Dùng `which <lệnh>` để kiểm tra xem lệnh đó đang được gọi từ file nào.
* `bash script.sh` vs `source script.sh`:
  * `bash script.sh` (hoặc `./script.sh` sau khi `chmod +x`): Mở một tiến trình con chạy script rồi tắt; biến môi trường bên trong script không ảnh hưởng ra ngoài.
  * `source script.sh`: Chạy trực tiếp trong cửa sổ terminal hiện tại (bắt buộc dùng khi kích hoạt môi trường ảo: `source .venv/bin/activate`).
* `tar czf <file>.tar.gz -C <thư-mục> .`: Nén thư mục thành file `.tar.gz`. Cờ `-C <thư-mục>` giúp chuyển vào bên trong thư mục đó trước rồi mới nén dấu `.` (toàn bộ ruột bên trong), tránh việc giải nén ra bị lồng thêm các tầng thư mục cha. Xem danh sách file bên trong gói nén mà không giải nén: `tar tzf <file>.tar.gz`.

---

## Phần 5: Tiến trình, Dịch vụ, Cron & SSH

### 1. Quản lý tiến trình & Môi trường
* `ps aux | grep <tên>`: Xem các tiến trình đang chạy và lọc theo tên.
* `kill -15 <PID>` (SIGTERM): Yêu cầu tiến trình dừng lại một cách an toàn (dọn dẹp xong mới tắt). `kill -9 <PID>` (SIGKILL): Ép tắt ngay lập tức khi tiến trình bị treo cứng.
* `nohup <lệnh> > file.log 2>&1 &`: Dấu `&` đẩy lệnh chạy ngầm dưới nền; `nohup` giữ cho lệnh tiếp tục sống ngay cả khi bạn đóng cửa sổ SSH/terminal.
* `CUDA_VISIBLE_DEVICES=0 python train.py`: Gán biến môi trường tạm thời **chỉ áp dụng cho duy nhất lệnh đứng ngay sau nó** (chỉ định dùng GPU số 0).
* `systemctl status|start|stop|restart|enable <dịch-vụ>`: Quản lý dịch vụ hệ thống (`enable` là tự khởi động cùng máy). Đọc log dịch vụ bằng `journalctl -u <dịch-vụ> -n 50`.

### 2. Lập lịch tự động (`crontab`)
Cấu trúc một dòng cron gồm **5 cột thời gian** + **lệnh cần chạy**:
```text
*  *  *  *  *  <lệnh>
│  │  │  │  └── Thứ trong tuần (0-7, Chủ nhật là 0 hoặc 7; 1-5 là Thứ Hai đến Thứ Sáu)
│  │  │  └───── Tháng (1-12)
│  │  └──────── Ngày trong tháng (1-31)
│  └─────────── Giờ (0-23)
└────────────── Phút (0-59)
```
* `*`: Mọi giá trị.
* `*/10`: Bước nhảy mỗi 10 đơn vị (ví dụ `*/10` ở cột phút là cứ 10 phút chạy 1 lần).
* *Ví dụ trên Cheatsheet:* `45 6 * * 1 /opt/app/bao-cao.sh` $\rightarrow$ Chạy lúc **6 giờ 45 phút sáng mỗi Thứ Hai**.

### 3. Kết nối & Truyền file từ xa (`SSH`, `SCP`, `RSYNC`)
* `ssh -i <file-khóa> <user>@<máy>`: Đăng nhập máy chủ từ xa bằng khóa riêng tư.
* `scp -r <thư-mục> <user>@<máy>:<đích>`: Copy thư mục qua mạng (chú ý `scp` dùng cờ `-P` viết **hoa** nếu cần chỉ định cổng, khác với `ssh` dùng `-p` thường).
* `rsync -avz nguồn/ đích`: Đồng bộ dữ liệu thông minh (chỉ truyền phần thay đổi).
  * **Mẹo dấu `/` cực kỳ quan trọng:** `nguồn/` (có dấu `/` ở cuối) nghĩa là chỉ đồng bộ **ruột bên trong** thư mục `nguồn` vào `đích`; còn `nguồn` (không có dấu `/`) nghĩa là copy **cả thư mục `nguồn`** vào nằm bên trong `đích`.
* `~/.ssh/config`: File cấu hình viết tắt thông tin kết nối SSH để chỉ cần gõ `ssh ten-gon` thay vì gõ lại cả địa chỉ IP, user và đường dẫn file khóa.