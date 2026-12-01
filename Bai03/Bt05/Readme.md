# BÁO CÁO BÀI TẬP - DEVICESTATEAPP

## 1. Link ứng dụng từ Expo
* **Tên bài nộp:** `DeviceStateApp`
* **Link ứng dụng từ Expo:** https://snack.expo.dev/@grondwalker/devicestateapp
* **Thư viện & API sử dụng:** React Native `AppState` (`AppState.currentState`, `AppState.addEventListener`, `subscription.remove()`), `@react-native-community/netinfo` (`NetInfo.fetch`, `NetInfo.addEventListener`, `unsubscribe()`), React Hooks (`useState`, `useEffect`, `useRef`), `SafeAreaView`, `ScrollView`, `View`, `Text`, `StyleSheet`, `StatusBar`
* **Phong cách giao diện:** Tông màu đỏ – đen kết hợp thẻ trạng thái kết nối mạng màu xanh khi có mạng và màu đỏ khi mất kết nối

---

## 2. Các hình ảnh sự thay đổi giao diện của các thành phần trong component và các component

| STT | Component / Thành phần bên trong component | Trạng thái & sự thay đổi giao diện cần chụp | Ảnh minh họa |
| :-: | --- | --- | --- |
| 1 | Thẻ `AppState` (`appStateValue`, `appStateHint`) & `HeaderCard` | Trạng thái ứng dụng mở ở màn hình chính (`ACTIVE`), hiển thị nhãn `AUTO SYNC` và mô tả đang hoạt động ở foreground. | <img width="373" height="247" alt="image" src="https://github.com/user-attachments/assets/1f32ae64-b508-4b61-8e67-ea461058ed9d" /> |
| 2 | Thẻ `NetworkCard` khi có kết nối mạng (`networkOnline`, `pillOnline`) | Khi có mạng: khung `TRẠNG THÁI KẾT NỐI MẠNG` chuyển sang tông **màu xanh**, huy hiệu `ONLINE`, hiển thị `Có kết nối mạng` và loại kết nối (`wifi` / `cellular` / `ethernet`). | <img width="858" height="1908" alt="image" src="https://github.com/user-attachments/assets/0acef4a7-3999-4644-adf2-c6b391820207" /> |
| 3 | Thẻ `NetworkCard` khi mất kết nối mạng (`networkOffline`, `pillOffline`) | Khi ngắt mạng / offline: khung `TRẠNG THÁI KẾT NỐI MẠNG` chuyển sang tông **màu đỏ**, huy hiệu `OFFLINE`, hiển thị `Mất kết nối mạng` và loại kết nối (`none` / trạng thái tương ứng). | <img width="371" height="786" alt="image" src="https://github.com/user-attachments/assets/b2355777-1fa6-4fc7-98b6-61717876625c" /> |
| 4 | Cụm mốc thời gian `TimingRow` (`CHUYỂN BACKGROUND`, `QUAY LẠI FOREGROUND`) | Chuyển ứng dụng sang nền (`background`) rồi mở lại (`foreground`): thời điểm `CHUYỂN BACKGROUND` và `QUAY LẠI FOREGROUND` cập nhật giờ phút giây tương ứng. | <img width="319" height="223" alt="image" src="https://github.com/user-attachments/assets/238b420f-4bba-4feb-93d5-1479f5948b16" /> <img width="307" height="217" alt="image" src="https://github.com/user-attachments/assets/b25b452d-d65e-4696-a07e-bd1f4aaf610c" /> |
| 5 | Danh sách lịch sử `EventList` (`#1` đến `#5`, `dotOnline` / `dotOffline` / `dotBackground` / `dotForeground`) | Sau khi phát sinh nhiều sự kiện mạng và vòng đời ứng dụng: danh sách hiển thị tối đa **5 sự kiện gần nhất**, mỗi mục có chấm màu phân loại, nhãn sự kiện, thời gian và nội dung chi tiết. | <img width="299" height="456" alt="image" src="https://github.com/user-attachments/assets/8c5db737-0014-438f-a532-645bb9009496" /> |

---

## 3. Chức năng của từng file code

### 📁 Cấu trúc thư mục dự án
* `App.js`
*(Nếu bạn tách thêm component như `AppStateCard.js`, `NetworkStatusCard.js`, `LifecycleTimingCard.js` hoặc `EventHistoryCard.js`, hãy bổ sung tên file tương ứng vào danh sách dưới đây)*

### 🧩 Mô tả chức năng từng file
* **`App.js`**: Quản lý trạng thái hoạt động hiện tại của ứng dụng (`appState`), trạng thái và loại kết nối mạng (`isConnected`, `connectionType`), mốc thời gian chuyển sang nền và quay lại màn hình chính (`lastBackgroundAt`, `lastForegroundAt`), cùng danh sách tối đa 5 sự kiện gần nhất (`events`):
  * **Theo dõi vòng đời ứng dụng (`AppState`):** Lắng nghe sự kiện `'change'` để cập nhật trạng thái hiện tại, ghi nhận thời điểm chuyển sang `background` và thời điểm quay lại `foreground` (`active`).
  * **Theo dõi kết nối mạng (`NetInfo`):** Gọi `NetInfo.fetch()` khi khởi tạo và đăng ký `NetInfo.addEventListener()` để tự động cập nhật tình trạng có mạng/mất mạng cùng loại kết nối, đổi giao diện thẻ kết nối sang màu xanh khi có mạng và màu đỏ khi mất kết nối.
  * **Lịch sử 5 sự kiện gần nhất (`pushEvent`):** Thêm sự kiện mới lên đầu danh sách và cắt giữ tối đa `5` bản ghi gần nhất.
  * **Dọn dẹp listener khi unmount (`useEffect` cleanup):** Gọi `appStateSubscription.remove()` và `netInfoUnsubscribe()` khi Component bị unmount để tránh rò rỉ bộ nhớ và cập nhật chồng chéo.
