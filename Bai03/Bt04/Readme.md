# BÁO CÁO BÀI TẬP - QUẢN LÝ HỒ SƠ SINH VIÊN (ASYNCSTORAGE API)

## 1. Thông tin bài nộp
* **Tên bài nộp:** AsyncStorageStudentApp (Bài 03 - AsyncStorage API)
* **Link ứng dụng từ Expo:** https://snack.expo.dev/@grondwalker/profileapp
* **Thư viện / API sử dụng:** `@react-native-async-storage/async-storage` (`AsyncStorage.setItem`, `AsyncStorage.getItem`, `AsyncStorage.removeItem`), React Hooks (`useState`, `useEffect`), `SafeAreaView`, `ScrollView`, `TextInput`, `Pressable`, `Modal`, `ActivityIndicator`, `StyleSheet`
* **Phong cách giao diện:** Tông màu đỏ – đen kết hợp các thẻ phản hồi trạng thái theo từng thao tác

---

## 2. Chức năng của từng file code

### 📁 Cấu trúc thư mục dự án
* `App.js`

### 🧩 Mô tả chức năng từng file
* **`App.js`**: Quản lý toàn bộ state (`form`, `savedProfile`, `isEditing`, `isLoading`, `deleteModalVisible`, `errors`, `feedback`) và điều phối luồng lưu trữ dữ liệu qua `AsyncStorage`:
  * **Tự động đọc dữ liệu khi khởi chạy (`useEffect`):** Gọi `AsyncStorage.getItem(STORAGE_KEY)` khi mở ứng dụng để tự động khôi phục và hiển thị hồ sơ sinh viên đã lưu trước đó.
  * **Form nhập liệu & kiểm tra bắt buộc (`validateForm`):** Bao gồm 5 trường **Mã sinh viên**, **Họ tên**, **Lớp**, **Email**, **Sở thích**; kiểm tra các trường bắt buộc và định dạng email trước khi lưu hoặc cập nhật, hiển thị thông báo lỗi đỏ ngay dưới từng ô nhập.
  * **Lưu mới & Cập nhật hồ sơ (`handleSaveOrUpdate`, `handleStartEdit`, `handleCancelEdit`):** Ghi dữ liệu JSON bằng `AsyncStorage.setItem`, hỗ trợ nạp hồ sơ hiện có lên form để chỉnh sửa và cập nhật lại.
  * **Xóa hồ sơ kèm hộp thoại xác nhận (`handleRequestDelete`, `handleConfirmDelete`, `Modal`):** Mở `Modal` xác nhận trước khi xóa; chỉ khi người dùng nhấn **Xác nhận xóa** mới gọi `AsyncStorage.removeItem(STORAGE_KEY)` và làm mới giao diện.

---

## 3. Hình ảnh sự thay đổi giao diện của các thành phần trong component và các component

> **Hướng dẫn chèn ảnh:** Chạy ứng dụng trên Expo Snack, thực hiện lần lượt các thao tác nhập liệu, kiểm tra lỗi, lưu mới, mở lại ứng dụng, cập nhật và xóa hồ sơ, chụp ảnh sự thay đổi giao diện của các thành phần bên trong component và các component, sau đó chèn đường dẫn ảnh (ví dụ `./images/...`) vào cột **Ảnh minh họa**.

| STT | Component / Thành phần bên trong component | Trạng thái & sự thay đổi giao diện cần chụp | Ảnh minh họa |
| :-: | --- | --- | --- |
| 1 | `FormCard` (`TextInput`, `inputError`, `errorText`) & `FeedbackCard` | Bấm **Lưu hồ sơ** khi còn ô trống hoặc sai định dạng email: viền ô nhập đổi đỏ, dòng lỗi xuất hiện dưới trường tương ứng và `FeedbackCard` chuyển sang tông đỏ cảnh báo. | <img width="408" height="793" alt="image" src="https://github.com/user-attachments/assets/70a594aa-e69f-48ee-8039-d8d18ee366df" /> |
| 2 | `ProfileCard` (`profileBody`) & `HeaderCard` (`modeTag`) | Nhập đủ 5 trường và bấm **Lưu hồ sơ**: thẻ `HỒ SƠ ĐÃ LƯU` hiển thị đầy đủ thông tin sinh viên, `modeTag` chuyển sang `ĐÃ CÓ HỒ SƠ` và `FeedbackCard` báo lưu thành công. | <img width="408" height="236" alt="image" src="https://github.com/user-attachments/assets/1195bcf9-d166-4079-a4c0-a2dc3e598fd0" /> <img width="408" height="316" alt="image" src="https://github.com/user-attachments/assets/e644ea79-28f7-4a18-b0e7-f8ed61741344" /> |
| 3 | `FormCard` (`CẬP NHẬT HỒ SƠ SINH VIÊN`, `cancelBtn`) & `ProfileCard` | Nhấn **Cập nhật** trên hồ sơ đã lưu để nạp dữ liệu lên form, chỉnh sửa nội dung rồi bấm **Cập nhật hồ sơ** để thấy thông tin trên `HỒ SƠ ĐÃ LƯU` thay đổi. | <img width="391" height="777" alt="image" src="https://github.com/user-attachments/assets/7de7a9dd-d68c-43b5-9ca0-89fc14421a7f" /> <img width="392" height="237" alt="image" src="https://github.com/user-attachments/assets/a91ad3d2-6cd5-40d4-bae0-9fc37fc5614b" /> |
| 4 | `Modal` xác nhận xóa (`modalBox`, `modalConfirmBtn`) & `ProfileCard` | Nhấn **Xóa hồ sơ** để mở hộp thoại xác nhận trước khi xóa; chụp hộp thoại xác nhận và trạng thái `ProfileCard` trở về trống sau khi nhấn **Xác nhận xóa**. | <img width="381" height="255" alt="image" src="https://github.com/user-attachments/assets/273e3347-cc07-4f5f-9e3e-afe30ca14645" /> <img width="387" height="89" alt="image" src="https://github.com/user-attachments/assets/d92cde28-3b3f-426d-9fbe-682e9a9c337f" /> |
