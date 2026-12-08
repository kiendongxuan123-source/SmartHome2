# SmartHome HVAC App (Android APK)

Ứng dụng điều khiển hệ thống điều hòa không khí thông minh cho căn hộ 100m² (Phòng khách, 2 Phòng ngủ, Phòng bếp, Phòng tắm), kết nối qua giao thức **MQTT over WebSockets (WSS)** tới **EMQX Cloud** và tự động đóng gói thành file `.apk` bằng **Capacitor + GitHub Actions**.

## Tính năng mới cập nhật (v1.1.0)
- **Phòng ngủ 1 & 2:** Bổ sung đầy đủ 4 chế độ điều hòa (`Cool`, `Dry`, `Fan`, `Auto`) ngay dưới thanh nhiệt độ cài đặt.
- **Phòng bếp:** Bổ sung thanh cài đặt nhiệt độ (`16–30°C`) và 4 chế độ (`Cool`, `Dry`, `Fan`, `Auto`) cho điều hòa phòng bếp.
- **Lập lịch hẹn giờ cho từng phòng:** Mỗi tab phòng đều tích hợp khối lập lịch gồm thanh chỉnh nhiệt độ + 4 chế độ (`Cool`, `Dry`, `Fan`, `Auto`) đặt song song với ô chọn giờ (`HH:MM`) và công tắc bật/tắt lịch.
- **Phòng khách:** Hiển thị thêm nhiệt độ ngoài trời (`outTemp`) từ Open-Meteo API phục vụ chế độ chống sốc nhiệt.

## Cách đẩy lên GitHub để tự động xuất file `.apk`

```bash
cd smarthome-app
git init
git add .
git commit -m "Cap nhat giao dien che do dieu hoa va lap lich"
git branch -M main
git remote add origin git@github.com:<TEN_TAI_KHOAN>/<TEN_REPO>.git
git push -u origin main
```

Sau khi push:
1. Vào tab **Actions** trên GitHub, chờ workflow **Build Android APK** chạy xong (khoảng 2–3 phút).
2. Bấm vào lần chạy có dấu tích xanh, kéo xuống mục **Artifacts** và tải **`SmartHome-HVAC-APK`**.
3. Giải nén lấy file `app-debug.apk` chép vào điện thoại Android để cài đặt.

## Cấu trúc Topic MQTT chuẩn

### Dữ liệu ESP32 Gateway gửi lên App (`Subscribe`)
- `smarthome/living/status`  -> `{"temp":26.5,"hum":62,"outTemp":34.5,"pir":1,"door":0,"ac":1,"setTemp":25,"mode":"cool"}`
- `smarthome/bed1/status`    -> `{"temp":25.0,"hum":60,"pir":1,"door":0,"ac":1,"setTemp":25,"mode":"cool","sleep":1}`
- `smarthome/bed2/status`    -> `{"temp":27.2,"hum":64,"pir":0,"door":0,"ac":0,"setTemp":26,"mode":"cool","sleep":0}`
- `smarthome/kitchen/status` -> `{"temp":31.5,"hum":55,"pir":1,"gas":0,"fan":0,"mist":0,"ac":0,"setTemp":26,"mode":"cool"}`
- `smarthome/bath/status`    -> `{"temp":28.0,"hum":82,"pir":1,"fan":1}`

### Lệnh App gửi xuống ESP32 Gateway (`Publish`, QoS 1)
- `smarthome/living/cmd`   -> `{"ac":1,"setTemp":25,"mode":"cool","auto":1,"schedule":{"enabled":1,"time":"18:00","temp":26,"mode":"cool"}}`
- `smarthome/bed1/cmd`     -> `{"ac":1,"setTemp":25,"mode":"cool","sleep":1,"schedule":{"enabled":1,"time":"22:00","temp":25,"mode":"cool"}}`
- `smarthome/bed2/cmd`     -> `{"ac":0,"setTemp":26,"mode":"auto","sleep":0,"schedule":{"enabled":0,"time":"22:30","temp":26,"mode":"auto"}}`
- `smarthome/kitchen/cmd`  -> `{"fan":1,"mist":0,"ac":1,"setTemp":26,"mode":"cool","schedule":{"enabled":1,"time":"17:30","temp":26,"mode":"cool"}}`
- `smarthome/bath/cmd`     -> `{"fan":1,"schedule":{"enabled":0,"time":"19:00","temp":26,"mode":"auto"}}`

## Cấu hình MQTT trực tiếp trên App
Mở ứng dụng trên điện thoại, bấm biểu tượng **Cài đặt (⚙️)** ở góc trên bên phải để nhập địa chỉ **EMQX Broker Host**, **Port (8884)**, **Username** và **Password** mà không cần biên dịch lại file `.apk`.
