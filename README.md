# Real-Time Smart Control System

Hệ thống điều khiển thông minh thời gian thực sử dụng CAN Bus và FreeRTOS

## Thông tin nhóm

**Môn học:** Hệ thống thời gian thực  
**Giảng viên hướng dẫn:** TS. Đào Duy Tuấn

**Thành viên:**
- Trương Văn An
- Nguyễn Thị Ánh Nhi

## 1. Mô tả dự án

Hệ thống giám sát và điều khiển môi trường thông minh sử dụng giao thức CAN Bus để truyền thông giữa hai vi điều khiển:
- **ESP32-C3**: Thu thập dữ liệu cảm biến và giao tiếp với Blynk IoT
- **STM32F103C8T6 (Blue Pill)**: Điều khiển thiết bị đầu ra (quạt, đèn) và gửi trạng thái

## 2. Tính năng chính

### Chế độ hoạt động
- **Chế độ tự động**: Điều khiển dựa trên ngưỡng cảm biến
  - Quạt: Bật khi nhiệt độ > 29°C hoặc độ ẩm < 70%
  - Đèn: Bật khi ánh sáng > 2000
- **Chế độ thủ công**: Điều khiển từ xa qua Blynk App

### Giao tiếp
- CAN Bus 125kbps giữa ESP32 và STM32
- WiFi và Blynk IoT để điều khiển từ xa
- Hiển thị thông tin trên OLED 128x64

### Tính năng nâng cao
- Hẹn giờ bật/tắt thiết bị từ Blynk
- Giám sát thời gian thực
- Tự động chuyển đổi chế độ khi mất kết nối

## 3. Phần cứng

### ESP32-C3 (Send Node)
- **MCU**: ESP32-C3
- **Cảm biến**: 
  - DHT22 (nhiệt độ, độ ẩm)
  - LM393 (ánh sáng)
- **Giao tiếp**: 
  - MCP2515 CAN Controller
  - OLED SSD1306 (I2C)
  - WiFi onboard

### STM32F103C8T6 (Receive Node)
- **MCU**: STM32 Blue Pill
- **Điều khiển**: 
  - Relay quạt (PB12)
  - Relay đèn (PB13)
- **Giao tiếp**: MCP2515 CAN Controller

## 4. Kiến trúc hệ thống

```
┌──────────────┐          CAN Bus          ┌───────────────────┐
│   ESP32-C3   │ ◄───────(125kbps)───────► │   STM32F103C8T6   │
│              │                           │                   │
│ - DHT22      │   ID 0x036: Sensor Data   │ - Fan Relay       │
│ - LM393      │   ID 0x037: Status Data   │ - LED Relay       │
│ - OLED       │                           │                   │
│ - WiFi       │                           │                   │
└──────┬───────┘                           └───────────────────┘
       │
       │ WiFi
       │
┌──────▼───────┐
│   Blynk IoT  │
│              │
│ - Remote     │
│ - Timer      │
│ - Monitor    │
└──────────────┘
```

## 5. FreeRTOS Tasks

### ESP32-C3 Tasks
| Task              | Priority | Period | Chức năng                 |
|-------------------|----------|--------|---------------------------|
| `blynkTask`       | 3        | 1000ms | Kết nối Blynk, xử lý lệnh |
| `canTransmitTask` | 2        | 300ms  | Gửi dữ liệu qua CAN       |
| `canReceiveTask`  | 2        | 500ms  | Nhận trạng thái từ STM32  |
| `sensorTask`      | 1        | 2000ms | Đọc cảm biến              |
| `displayTask`     | 1        | 500ms  | Cập nhật OLED             |

### STM32 Tasks
| Task             | Priority | Period | Chức năng              |
|------------------|----------|--------|------------------------|
| `canReceiveTask` | 3        | 500ms  | Nhận dữ liệu từ ESP32  |
| `controlTask`    | 2        | 300ms  | Điều khiển relay       |
| `statusSendTask` | 1        | 300ms  | Gửi trạng thái qua CAN |

## 6. CAN Bus Protocol

### Message 0x036: Sensor Data & Relay Commands
```
Byte 0-1: Temperature (x10, int16)
Byte 2-3: Humidity (x10, int16)
Byte 4-5: Light Level (int16)
Byte 6:   Bit 0: Fan Command
          Bit 1: LED Command
          Bit 7: Blynk Connected
Byte 7:   Reserved
```

### Message 0x037: Status Data
```
Byte 0:   Bit 0: Fan Status
          Bit 1: LED Status
          Bit 2: Manual Override
Byte 1-2: Current Temperature (x10, int16)
Byte 3-4: Current Humidity (x10, int16)
Byte 5-6: Current Light Level (int16)
Byte 7:   Reserved
```

## 7. Cài đặt và sử dụng

### Yêu cầu phần mềm
- Arduino IDE hoặc PlatformIO
- STM32 Core (STM32duino)
- ESP32 Core

### Thư viện cần thiết
#### ESP32-C3:
```
- WiFi (built-in)
- Blynk (>= 1.0.0)
- Adafruit_SSD1306
- Adafruit_GFX
- DHT sensor library
- MCP2515
```

#### STM32F103C8T6:
```
- MapleFreeRTOS900
- MCP2515
- SPI (built-in)
```

### Cấu hình Blynk
1. Tạo template mới trên Blynk Console
2. Thêm các widget:
   - V0: Switch (Fan Control)
   - V1: Switch (LED Control)
   - V2: Slider (Fan Timer, 0-3600s)
   - V3: Slider (LED Timer, 0-3600s)
3. Cập nhật thông tin trong `Send.ino`:
```cpp
#define BLYNK_TEMPLATE_ID "YOUR_TEMPLATE_ID"
#define BLYNK_TEMPLATE_NAME "YOUR_TEMPLATE_NAME"
char auth[] = "YOUR_AUTH_TOKEN";
char ssid[] = "YOUR_WIFI_SSID";
char pass[] = "YOUR_WIFI_PASSWORD";
```

### Upload code
1. **ESP32-C3**: Mở `Send.ino`, chọn board "ESP32-C3 Dev Module", upload
2. **STM32F103C8T6**: Mở `Receive.ino`, chọn board "Generic STM32F1 series", upload

### Kết nối phần cứng
```
ESP32-C3  MCP2515              STM32F103C8T6  MCP2515
SCK       (6)     ──────────── PA5
MOSI      (7)     ──────────── PA7
MISO      (2)     ──────────── PA6
CS        (10)    ──────────── PA4
CAN_H             ────┬─────── CAN_H
CAN_L             ────┴─────── CAN_L
```

## 8. Demo

Xem video demo: [DEMO.mp4](./DEMO.mp4)

## 9. Ghi chú kỹ thuật

### Đồng bộ dữ liệu
- Sử dụng **Mutex** để bảo vệ shared data
- **Queue** để truyền dữ liệu giữa các task
- Task delays để tránh CPU starvation

### Xử lý mất kết nối
- Tự động chuyển sang chế độ AUTO khi:
  - Mất kết nối Blynk > 5s
  - Không nhận được CAN message từ ESP32

### Tối ưu hiệu suất
- Priority scheduling phù hợp
- Periodic tasks với `vTaskDelayUntil()`
- Stack size được điều chỉnh theo nhu cầu

## 10. Known Issues

- Cần thêm timeout xử lý khi CAN bus bị lỗi
- Chưa có xử lý lỗi đọc cảm biến DHT22
- WiFi reconnect có thể mất thời gian

## 11. Phát triển tương lai

- [ ] Thêm logging lên SD card
- [ ] Cảnh báo qua Telegram
- [ ] Web server local
- [ ] Lưu lịch sử dữ liệu
- [ ] PID control cho quạt

## 12. Tham khảo

- [FreeRTOS Documentation](https://www.freertos.org/Documentation/RTOS_book.html)
- [Blynk Documentation](https://docs.blynk.io/)
- [MCP2515 CAN Controller](https://www.microchip.com/wwwproducts/en/MCP2515)
