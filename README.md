# Hướng Dẫn Cài Đặt Remote Package Installer (RPI) & Cài Game `.pkg` Cho PS4 Qua Mạng (Không Cần USB / Ổ Đĩa)

Tài liệu này tổng hợp quy trình từng bước để đưa ứng dụng **Remote Package Installer (RPI)** lên PS4 đã jailbreak (GoldHEN) khi **cả 2 cổng USB và ổ đĩa đều hỏng**, sau đó sử dụng **Remote-Package-Installer-NG** trên máy tính để cài game `.pkg` trực tiếp qua mạng Wi-Fi / LAN.

---

## 1. Yêu cầu chuẩn bị

* **Trên PS4:**
  * Đã kích hoạt jailbreak (**GoldHEN**).
  * Kết nối chung một mạng Wi-Fi hoặc mạng nội bộ với máy tính (nếu dùng Wi-Fi, ưu tiên băng tần **5 GHz** và đặt PS4 gần router).
  * Ghi lại địa chỉ IP của PS4: Vào **Settings -> Network -> View Connection Status** (ví dụ: `10.10.30.80`).
* **Trên Máy tính (Windows):**
  * Ghi lại địa chỉ IP của máy tính (cùng lớp mạng với PS4, ví dụ: `10.10.30.114`).
  * Tạo sẵn thư mục làm việc tên ngắn gọn, **không dấu, không ký tự đặc biệt** (ví dụ: `D:\PS4_Setup`).
  * Tải sẵn 2 công cụ vào máy tính:
    1. File cài đặt của **Remote Package Installer** dạng `.pkg` (ví dụ: `PS4_FLTZ00003_v1.02.pkg`).
    2. Phần mềm **Remote-Package-Installer-NG** (tải bản cài đặt sẵn cho Windows từ mục **Releases** trên GitHub `AldySan/Remote-Package-Installer-NG`).

---

## 2. Giai đoạn 1: Đưa ứng dụng Remote Package Installer (RPI) lên PS4 qua FTP (Chỉ làm 1 lần)

Vì cổng USB đã hỏng, ta sử dụng tính năng **FTP Server** tích hợp sẵn trong GoldHEN để chép file cài đặt RPI (`~4 MB`) từ máy tính sang ổ cứng của PS4 qua mạng.

### Bước 1: Bật FTP Server trên PS4 *(Thao tác trên PS4)*
1. Trên màn hình chính PS4, vào **Settings -> GoldHEN -> Servers Settings**.
2. Di chuyển xuống dòng **Enable FTP Server** (*Listening on port 2121*) và nhấn nút **X** trên tay cầm để tích chọn bật lên.
3. Giữ nguyên màn hình này trên PS4.

### Bước 2: Chép file `PS4_FLTZ00003_v1.02.pkg` vào PS4 *(Thao tác trên Máy tính)*
1. Trên máy tính, mở **File Explorer** (cửa sổ quản lý thư mục Windows).
2. Bấm vào thanh địa chỉ phía trên cùng, gõ chính xác địa chỉ FTP của PS4 theo cú pháp:
   ```text
   ftp://<IP-của-PS4>:2121
   ```
   *(Ví dụ: `ftp://10.10.30.80:2121`)* rồi nhấn **Enter**.
3. Cửa sổ thư mục hệ thống của PS4 sẽ hiện ra. Mở thư mục có tên **`data`**.
   > **Cảnh báo:** Chỉ thao tác bên trong thư mục **`/data`**. Tuyệt đối không xóa, sửa hoặc đổi tên bất kỳ thư mục hệ thống nào khác (như `/system`, `/update`, `/preinst`).
4. Copy file `PS4_FLTZ00003_v1.02.pkg` từ `D:\PS4_Setup` và dán vào bên trong thư mục **`data`** trên PS4.

### Bước 3: Cài đặt Remote Package Installer *(Thao tác trên PS4)*
1. Trên PS4, vào **Settings -> GoldHEN -> Package Installer** (hoặc **Debug Settings -> Game -> Package Installer**).
2. Chuyển nguồn quét file sang bộ nhớ trong (`/data` hoặc HDD nếu bản GoldHEN hỗ trợ quét ổ cứng trong).
3. Chọn file `PS4_FLTZ00003_v1.02.pkg` và nhấn nút **X** để tiến hành cài đặt.
4. Khi cài xong 100%, quay ra màn hình chính PS4 kiểm tra sẽ thấy biểu tượng ứng dụng **Remote Package Installer**.
5. *(Tùy chọn)* Quay lại **Servers Settings** và tắt **Enable FTP Server** nếu không còn dùng tới.

---

## 3. Giai đoạn 2: Cài game `.pkg` từ Máy tính sang PS4 bằng Remote-Package-Installer-NG

Sau khi đã có biểu tượng **Remote Package Installer** trên màn hình chính PS4, mỗi lần cài game mới bạn thực hiện theo 4 bước sau:

### Bước 1: Mở ứng dụng nhận gói trên PS4 *(Thao tác trên PS4)*
1. Tắt chế độ tự động ngủ/tắt máy để tránh rớt Wi-Fi khi cài game nặng: Vào **Settings -> Power Save Settings -> Set Time Until PS4 Turns Off -> Do Not Turn Off**.
2. Tại màn hình chính PS4, mở ứng dụng **Remote Package Installer** và giữ nguyên màn hình chờ (không bấm nút PS thoát ra ngoài).

### Bước 2: Kiểm tra cổng `12800` đã thông suốt chưa *(Thao tác trên Máy tính)*
1. Mở **PowerShell** trên Windows.
2. Chạy lệnh kiểm tra kết nối tới cổng `12800` của PS4:
   ```powershell
   Test-NetConnection <IP-của-PS4> -Port 12800
   ```
   *(Ví dụ: `Test-NetConnection 10.10.30.80 -Port 12800`)*
3. Khi thấy dòng cuối báo **`TcpTestSucceeded : True`** nghĩa là PS4 đã sẵn sàng nhận game.

### Bước 3: Cấu hình Remote-Package-Installer-NG *(Thao tác trên Máy tính)*
1. Đặt các file `.pkg` của game vào thư mục tên **không dấu, không ký tự đặc biệt** (ví dụ: `D:\Game_PS4\`). Nên đổi tên file gọn gàng, không dấu.
2. Mở phần mềm **Remote-Package-Installer-NG** trên máy tính.
3. Nếu bảng **Windows Security Alert** (Firewall) hiện lên, tích chọn cả 2 ô **Private networks** và **Public networks** -> bấm **Allow access**.
4. Nhập địa chỉ IP của PS4 (ví dụ `10.10.30.80`) để kết nối. Khi thấy chấm xanh **`Remote Package Installer (10.10.30.80:12800)`** và **`File server`** sáng xanh là kết nối thành công.
5. *(Khuyên dùng)* Bấm nút **Check File Server** ở góc phải để đảm bảo PS4 kết nối ngược lại được máy chủ chia sẻ file của PC.

### Bước 4: Đẩy file game và theo dõi tiến trình *(Thao tác trên Máy tính & PS4)*
1. Bấm **Add PKG files...** (hoặc kéo thả file `.pkg`) vào phần mềm.
   > **Thứ tự chuẩn:** Luôn gửi file **Base Game** (file game gốc dung lượng lớn nhất) trước, cài xong mới gửi tiếp file **Update** và **DLC**.
2. Bấm nút **Start queue** để bắt đầu truyền dữ liệu.
3. Trên góc trên bên trái màn hình TV của PS4 sẽ hiện thông báo **Added to Downloads** (Đã thêm vào mục Tải xuống).

---

## 4. Lưu ý quan trọng khi cài game dung lượng lớn qua Wi-Fi

* **Hiện tượng PlayGo (Chia gói khởi đầu):** Với game nặng (ví dụ 40,5 GB), thanh tải ngoài màn hình PS4 ban đầu có thể chỉ hiện khoảng **10–11 GB** (gói dữ liệu khởi đầu để vào chơi trước), phần dung lượng còn lại sẽ tiếp tục tải ngầm ở chế độ nền.
* **Cách kiểm tra dung lượng tải tổng thực tế trên PS4:** Tại màn hình chính PS4, di chuyển vệt sáng vào biểu tượng game -> bấm nút **Options** trên tay cầm -> chọn **Information** -> xem dòng **Download Status** để biết tiến độ đủ của cả file (ví dụ `40.5 GB`).
* **Không tắt phần mềm sớm:** Tuyệt đối **không tắt** Remote-Package-Installer-NG và không cho máy tính rơi vào chế độ Sleep cho đến khi mục **Download Status** trên PS4 báo **Completed** đủ 100% dung lượng gốc.
* **Không dùng FTP để chép game nặng:** Chỉ dùng FTP cho các file nhỏ như app RPI (`4 MB`). Chép game vài chục GB qua FTP bằng Wi-Fi rất chậm, dễ đứt giữa chừng và tốn gấp đôi dung lượng trống trên ổ cứng PS4.