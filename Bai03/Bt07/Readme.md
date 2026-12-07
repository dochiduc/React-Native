# BÁO CÁO BÀI TẬP - GPSAPP

## 1. Link ứng dụng từ Expo
* **Tên bài nộp:** `GPSApp`
* **Link ứng dụng từ Expo:** https://snack.expo.dev/@grondwalker/gpsapp
* **Thư viện & API sử dụng:** `expo-location` (`requestForegroundPermissionsAsync`, `getForegroundPermissionsAsync`, `getCurrentPositionAsync`, `watchPositionAsync`, `Accuracy`), `@react-native-async-storage/async-storage`, React Native `AppState`, `expo-clipboard`, `Alert`, `Modal`, `Linking`, `SafeAreaView`, `ScrollView`, `StyleSheet`
* **Phong cách giao diện:** Tông màu đỏ – đen kết hợp điểm nhấn vàng gold (`#fbbf24`) cho thông số quãng đường, độ chính xác và các thao tác nổi bật

---

## 2. Các hình ảnh sự thay đổi giao diện của các thành phần trong component và các component

| STT | Component / Thành phần bên trong component | Trạng thái & sự thay đổi giao diện cần chụp | Ảnh minh họa |
| :-: | --- | --- | --- |
| 1 | `DeniedCard` (`retryBtn`, `settingsBtn`) & `StatusCard` (`statusError`) | Khi người dùng từ chối quyền truy cập vị trí: khung cảnh báo đỏ `QUYỀN TRUY CẬP VỊ TRÍ BỊ TỪ CHỐI` xuất hiện cùng nút **Cấp quyền vị trí** và **Mở Cài đặt** (trên mobile), đồng thời `StatusCard` báo lỗi quyền vị trí. | <img width="318" height="379" alt="image" src="https://github.com/user-attachments/assets/3816378f-49de-47eb-a733-e1bce1ea4c61" /> |
| 2 | Thẻ `VỊ TRÍ HIỆN TẠI` (`coordGrid`, `coordValue`, `coordValueGold`) & `HeaderCard` (`goldTag`) | Khi đã cấp quyền và bắt đầu hành trình: `goldTag` chuyển sang `ĐANG CHẠY`, các ô tọa độ (`VĨ ĐỘ`, `KINH ĐỘ`, `ĐỘ CHÍNH XÁC`, `THỜI GIAN GHI NHẬN`) hiển thị giá trị trực tiếp. | <img width="315" height="223" alt="image" src="https://github.com/user-attachments/assets/93980eb1-e1c3-4503-adbd-3b574b8b896b" /> |
| 3 | Thẻ `HÀNH TRÌNH & TỔNG QUÃNG ĐƯỜNG` (`distanceValue`, `endBtn`, `startBtn`) | Trong khi di chuyển khi ứng dụng đang hoạt động: `TỔNG QUÃNG ĐƯỜNG` và số điểm ghi nhận tăng dần theo tọa độ mới; nút chuyển từ **Bắt đầu hành trình** sang **Kết thúc hành trình**. | <img width="335" height="188" alt="image" src="https://github.com/user-attachments/assets/28b4877e-2f2d-43bc-a31c-b7efe249f9ef" /> |
| 4 | Thẻ `LỊCH SỬ HÀNH TRÌNH` (`historyList`, `historyItem`) & `Modal` xóa lịch sử | Sau khi nhấn **Kết thúc hành trình**: bản ghi hành trình mới xuất hiện trong `LỊCH SỬ HÀNH TRÌNH` và được lưu trên thiết bị; thử mở `Modal` xác nhận xóa toàn bộ lịch sử. | <img width="321" height="345" alt="image" src="https://github.com/user-attachments/assets/7b858fe8-150f-4e0e-9277-1e10d49acb9d" /> |
| 5 | Nút `Sao chép chia sẻ` / `Sao chép hành trình này` & `StatusCard` (`statusSuccess`) | Nhấn sao chép thông tin hành trình hiện tại hoặc một mục lịch sử: nội dung được copy vào Clipboard và `StatusCard` chuyển sang tông xanh báo đã sao chép thành công. | <img width="317" height="182" alt="image" src="https://github.com/user-attachments/assets/64a20f24-4c53-4381-b568-62cf04dcb7ca" /> |

---

## 3. Chức năng của từng file code

### 📁 Cấu trúc thư mục dự án
* `App.js`
*(Nếu bạn tách thêm component như `CurrentLocationCard.js`, `TripControlCard.js`, `TripHistoryCard.js` hoặc `PermissionDeniedBanner.js`, hãy bổ sung tên file tương ứng vào danh sách dưới đây)*

### 🧩 Mô tả chức năng từng file
* **`App.js`**: Quản lý toàn bộ trạng thái ứng dụng (`permissionStatus`, `currentLocation`, `isTracking`, `appState`, `totalDistanceKm`, `pointCount`, `tripStartTime`, `history`, `clearModalVisible`, `status`) và tích hợp các API:
  * **Quyền vị trí & xử lý từ chối (`expo-location`, `Alert`, `Linking`):** Yêu cầu quyền vị trí foreground, lấy vị trí hiện tại và hiển thị cảnh báo kèm nút xin cấp lại quyền hoặc mở Cài đặt khi quyền bị từ chối.
  * **Theo dõi vị trí & tính tổng quãng đường (`watchPositionAsync`, `AppState`, công thức Haversine):** Lắng nghe thay đổi tọa độ khi hành trình đang chạy và ứng dụng ở trạng thái `active`, tính khoảng cách giữa các điểm liên tiếp (kèm lọc nhiễu đứng yên cơ bản) để cộng dồn vào tổng quãng đường.
  * **Bắt đầu / Kết thúc & lưu lịch sử (`AsyncStorage`):** Khởi tạo phiên hành trình mới khi bắt đầu; dừng watcher, ghi nhận thời điểm kết thúc và lưu lịch sử hành trình bền vững vào `AsyncStorage` khi kết thúc.
  * **Sao chép chia sẻ (`expo-clipboard`):** Định dạng chi tiết thông tin hành trình hiện tại hoặc từng hành trình trong lịch sử và sao chép vào Clipboard để chia sẻ.
