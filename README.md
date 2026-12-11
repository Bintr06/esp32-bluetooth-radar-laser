# ESP32 Bluetooth Radar & Laser

Hệ thống radar siêu âm quét góc 2D và định hướng laser sử dụng vi điều khiển **ESP32 DevKit V1**, cảm biến siêu âm **HC-SR04**, cảm biến nhiệt độ – độ ẩm **DHT11**, **2 động cơ servo SG90**, mô-đun **laser đỏ KY-008**, còi **Active Buzzer**, màn hình **LCD 1602 I2C** và giao tiếp điều khiển/giám sát qua **Bluetooth Classic** (`ESP32_Radar_BT`)[cite: 1, 2].

## Tính năng chính
- **Quét & đo khoảng cách không chặn (`millis()`):** Servo quét góc trong dải `25° – 155°` (bước `3°`, chu kỳ `45 ms`, chờ ổn định `18 ms` trước khi đo), bù trễ cơ khí theo chiều quét `±1.5°` và tính vận tốc truyền âm theo nhiệt độ – độ ẩm từ DHT11[cite: 2].
- **Gom cụm, lọc nhiễu & vòng đời mục tiêu:** Gom các điểm đo gần mục tiêu hiện có (`±25°`, `±12 cm`), áp dụng bộ lọc 2 lần đo liên tiếp khớp nhau (`±12°`, `±6 cm`) để xác nhận mục tiêu mới (`T001 – T004`), quản lý trạng thái `NEW` / `TRACKING` / `LOST` (`1500 ms`) và tự xóa sau `3000 ms`[cite: 2].
- **Bù lệch thị sai (Parallax) cho Laser:** Quy đổi tọa độ mục tiêu sang mặt phẳng `(x, y)` để bù khoảng cách đặt lệch `2.5 cm` theo trục `+Y` giữa radar và laser, tính góc quay qua `atan2` kèm tinh chỉnh góc lắp đặt (`LASER_TRIM_DEG`)[cite: 2].
- **Điều khiển & giám sát qua Bluetooth Classic:** Gửi gói trạng thái JSON `RADAR_UPDATE` định kỳ `150 ms` và nhận lệnh điều khiển kết thúc bằng `\n` hoặc `\r`[cite: 2].

## Sơ đồ kết nối & nguồn cấp
- **HC-SR04:** `TRIG` -> `GPIO 5`, `ECHO` -> `GPIO 17` qua cầu chia áp điện trở `1kΩ / 2.2kΩ` xuống `GND`[cite: 1, 2]
- **DHT11:** `DATA` -> `GPIO 4`, `VCC` -> `3.3V`, `GND` -> `GND`[cite: 1, 2]
- **Servo quét (1):** `GPIO 18` (`25° – 155°`)[cite: 1, 2]
- **Servo aim laser (2):** `GPIO 19` (góc nghỉ `90°`, dải `0° – 180°`)[cite: 2]
- **Laser KY-008:** `GPIO 23`[cite: 1, 2]
- **Active Buzzer:** `GPIO 16` (`+` nối `GPIO 16`, `-` nối `GND`)[cite: 2]
- **LCD 1602 I2C:** `SDA` -> `GPIO 21`, `SCL` -> `GPIO 22` (tự động dò địa chỉ I2C khi khởi động)[cite: 1, 2]
- **Nguồn cấp:** Cấp nguồn phụ riêng cho 2 servo và laser; nối chung `GND` giữa nguồn phụ, ESP32 và toàn bộ mạch[cite: 2].

## Giao thức lệnh Bluetooth Classic (`ESP32_Radar_BT`)
Mỗi lệnh gửi dạng văn bản, kết thúc bằng `\n` hoặc `\r`:
- **Chế độ vận hành:** `AUTO`, `MANUAL`[cite: 2]
- **Chọn mục tiêu:** `NEAREST`, `NEWEST`, `SELECT <ID>` (ví dụ `SELECT T001`)[cite: 2]
- **Quét & cự ly:** `SCAN ON`, `SCAN OFF`, `RANGE <10..400>` (mặc định `20 cm`)[cite: 2]
- **Điều khiển trực tiếp & kiểm tra:** `AIM <0..180>`, `LASER ON`, `LASER OFF`, `BEEP`, `STATUS`, `PING`[cite: 2]

## Cách hoạt động
- **Đa nhiệm không chặn (`millis()`):** Chương trình điều phối song song việc quét góc, đo khoảng cách, đọc cảm biến môi trường, quản lý mục tiêu, cập nhật LCD và giao tiếp Bluetooth mà không dùng `delay()` làm đứng hình.
- **Đo khoảng cách bù môi trường:** DHT11 cập nhật nhiệt độ và độ ẩm mỗi `2500 ms` để tính vận tốc âm thanh thực tế, kết hợp đo xung siêu âm HC-SR04 (chờ ổn định `18 ms` sau mỗi bước quét `3°` mỗi `45 ms`, bù trễ chiều quét `±1.5°`).
- **Phát hiện, theo dõi & bù thị sai:** Các điểm đo trong tầm cấu hình (mặc định `20 cm`) được gom cụm (`±25°`, `±12 cm`) hoặc lọc 2 lần đo liên tiếp (`±12°`, `±6 cm`) để tạo mục tiêu (`T001–T004`), theo dõi qua các trạng thái `NEW` / `TRACKING` / `LOST` (`2000 ms`) và tự xóa sau `5000 ms`. Hệ thống quy đổi tọa độ sang mặt phẳng `(x, y)` để trừ độ lệch `2.5 cm` theo trục `+Y` và tính góc quay chuẩn cho servo laser.
- **Giám sát & điều khiển:** Trạng thái hệ thống và danh sách mục tiêu được gửi dưới dạng JSON (`RADAR_UPDATE`) mỗi `150 ms` qua `ESP32_Radar_BT`, đồng thời hiển thị thông số chính trên LCD 1602 I2C mỗi `200 ms`[cite: 2].
