# BÁO CÁO BÀI TẬP - OFFLINENOTEAPP

## 1. Link ứng dụng từ Expo
* **Tên bài nộp:** `OfflineNoteApp`
* **Link ứng dụng từ Expo:** https://snack.expo.dev/@grondwalker/offlinenoteapp
* **Thư viện & API sử dụng:** `@react-native-async-storage/async-storage`, `expo-clipboard`, React Native `AppState`, `Keyboard`, `PanResponder`, `Alert`, `Modal`, `Animated`, `SafeAreaView`, `ScrollView`, `StyleSheet`
* **Phong cách giao diện:** Tông màu đỏ – đen kết hợp thẻ trạng thái phản hồi theo từng thao tác và điểm nhấn sao quan trọng

---

## 2. Các hình ảnh sự thay đổi giao diện của các thành phần trong component và các component

| STT | Component / Thành phần bên trong component | Trạng thái & sự thay đổi giao diện cần chụp | Ảnh minh họa |
| :-: | --- | --- | --- |
| 1 | `FormCard` (`title`, `content`, `catChip`, `starToggle`) & `ListSection` | Thêm ghi chú mới với tiêu đề, nội dung, phân loại (`Học tập`, `Mô hình`, `Công việc`, `Phim`, `Khác`) và trạng thái quan trọng, chụp thẻ ghi chú mới xuất hiện trong danh sách và bộ đếm tăng lên. | <img width="395" height="512" alt="image" src="https://github.com/user-attachments/assets/59122cb2-3067-4806-b8a1-09da7e2ea81b" /> |
| 2 | `FormCard` (`SỬA GHI CHÚ`, `Lưu cập nhật`) & `FilterCard` (`searchQuery`, `filterPill`) | Nhấn **Sửa** để nạp ghi chú lên form và cập nhật, hoặc nhập từ khóa tìm kiếm / chọn chip phân loại (`Tất cả`, `Quan trọng`, theo từng danh mục) để thấy danh sách lọc theo điều kiện. | <img width="394" height="154" alt="image" src="https://github.com/user-attachments/assets/ca14b663-9855-4f7b-8d78-790300e98dfa" /> |
| 3 | `SwipeableNoteCard` (`PanResponder`, `underlayRight` / `underlayLeft`, `starBadge`) & `Modal` / `Alert` xóa | Vuốt sang phải để bật/tắt `★ QUAN TRỌNG` (viền thẻ vàng/đánh dấu đổi trạng thái); vuốt sang trái hoặc nhấn **Xóa** để mở hộp thoại xác nhận trước khi xóa và thấy thẻ biến mất sau khi xác nhận. | <img width="378" height="262" alt="image" src="https://github.com/user-attachments/assets/0b2f7bd5-0809-45e5-b693-0e695ffee154" /> |

---

## 3. Chức năng của từng file code

### 📁 Cấu trúc thư mục dự án
* `components/SwipeableNoteCard.js`
* `App.js`

### 🧩 Mô tả chức năng từng file
* **`components/SwipeableNoteCard.js`**: Component thẻ ghi chú hỗ trợ cử chỉ vuốt bằng `PanResponder` và `Animated.Value`:
  * **Vuốt sang phải (`dx >= SWIPE_THRESHOLD`):** Kéo thẻ về bên phải trên nền chỉ dẫn `★ QUAN TRỌNG` và gọi `onToggleImportant(note.id)` để đánh dấu hoặc bỏ đánh dấu quan trọng.
  * **Vuốt sang trái (`dx <= -SWIPE_THRESHOLD`):** Kéo thẻ về bên trái trên nền chỉ dẫn `XÓA GHI CHÚ` và gọi `onRequestDelete(note)` để mở hộp thoại xác nhận xóa.
  * **Các nút thao tác nhanh & hiển thị nội dung:** Hiển thị phân loại, huy hiệu sao quan trọng, thời gian cập nhật, tiêu đề, nội dung ghi chú cùng các nút `Bỏ sao / Đánh dấu`, `Sao chép`, `Sửa` và `Xóa`.
* **`App.js`**: Quản lý toàn bộ trạng thái ứng dụng (`notes`, `title`, `content`, `category`, `important`, `editingId`, `searchQuery`, `activeFilter`, `noteToDelete`, `lastClipboardText`, `status`) và tích hợp các API:
  * **`AsyncStorage`:** Khởi tạo và lưu trữ bền vững danh sách ghi chú (`NOTES_STORAGE_KEY`) cũng như bản nháp đang soạn (`DRAFT_STORAGE_KEY`) để dữ liệu không bị mất khi đóng ứng dụng.
  * **`AppState`:** Lắng nghe thay đổi trạng thái ứng dụng để tự động lưu bản nháp khi chuyển xuống `background` / `inactive` và thông báo khi quay lại `active`, đồng thời hủy listener khi unmount.
  * **`Clipboard` & `Keyboard`:** Sao chép tiêu đề và nội dung ghi chú vào Clipboard kèm gọi `Keyboard.dismiss()`, hỗ trợ dán nội dung từ Clipboard vào ô soạn thảo (kèm cơ chế dự phòng khi Web chặn đọc Clipboard).
  * **Tìm kiếm, phân loại & xác nhận xóa (`Alert` / `Modal`):** Lọc danh sách ghi chú theo phân loại và từ khóa tìm kiếm; hiển thị `Alert.alert` trên native và `Modal` xác nhận trên Web trước khi xóa ghi chú.
