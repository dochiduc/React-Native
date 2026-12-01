# BÁO CÁO BÀI TẬP - ALERTAPP (BÀI 03)

## 1. Thông tin bài nộp
* **Tên bài nộp:** AlertApp (Bài 03 - Expo Alert & Dialog)
* **Link ứng dụng từ Expo:** https://snack.expo.dev/@grondwalker/allertapp
* **Chủ đề:** Bảng điều khiển xử lý thông báo và xác nhận thao tác
* **Kỹ thuật chính:** React Native (`SafeAreaView`, `View`, `Text`, `Pressable`, `Modal`, `StyleSheet`, `StatusBar`), quản lý trạng thái bằng `useState`, cập nhật kết quả lựa chọn theo thời gian thực

---

## 2. Chức năng của từng file code

### 🧩 Mô tả chức năng từng file
* **`App.js`**: Render giao diện chính gồm tiêu đề, bộ đếm số lượt chọn, banner trạng thái khi kết thúc phiên làm việc, nhóm 3 nút thao tác (`Lưu thông tin`, `Xóa dữ liệu`, `Thoát`), khung hiển thị kết quả lựa chọn của người dùng và hộp thoại xác nhận (`Modal`) xử lý các phương án (`Lưu thành công`, `Đồng ý`, `Hủy bỏ`, `Kết thúc`, `Ở lại`).

---

## 3. Hình ảnh sự thay đổi giao diện của các thành phần trong component và các component

> **Hướng dẫn chèn ảnh:** Chạy **AlertApp** trên Expo Snack, chụp ảnh từng trạng thái thay đổi giao diện của các thành phần bên trong component và các component, sau đó chèn đường dẫn ảnh (ví dụ `./images/...`) vào cột **Ảnh minh họa**.

| STT | Component / Thành phần bên trong component | Trạng thái & sự thay đổi giao diện cần chụp | Ảnh minh họa |
| :-: | --- | --- | --- |
| 1 | Màn hình chính (`Header`, `ButtonGroup`, `ResultCard`) | Trạng thái ban đầu với tông đỏ – đen, 3 nút (`Lưu thông tin`, `Xóa dữ liệu`, `Thoát`) và thẻ `KẾT QUẢ LỰA CHỌN` hiển thị trạng thái chờ thao tác. | <img width="392" height="590" alt="image" src="https://github.com/user-attachments/assets/c58a6078-dab0-4dc2-a425-5c9185a8ca75" /> |
| 2 | Hộp thoại `Modal` & `ResultCard` (Khi nhấn `Lưu thông tin`) | Nhấn `Lưu thông tin` để mở hộp thoại xác nhận, sau đó chọn `Lưu thành công` để thấy `ResultCard` đổi sang tông xanh thành công và tăng `Lượt chọn`. | <img width="399" height="595" alt="image" src="https://github.com/user-attachments/assets/5b099f36-9540-47d1-b1f0-26aa16aa631a" /> <img width="391" height="141" alt="image" src="https://github.com/user-attachments/assets/f4581891-e2f7-4568-b446-6e34a069b5c6" /> |
| 3 | Hộp thoại `Modal` (Khi nhấn `Xóa dữ liệu` — `Hủy bỏ`) | Nhấn `Xóa dữ liệu` để mở hộp thoại xác nhận `Hủy bỏ` / `Đồng ý`, chọn `Hủy bỏ` và chụp `ResultCard` hiển thị trạng thái cảnh báo vàng. | <img width="398" height="589" alt="image" src="https://github.com/user-attachments/assets/cf50f064-f2c4-4a90-a84e-73bf9000101f" /> <img width="404" height="142" alt="image" src="https://github.com/user-attachments/assets/2dce2d60-5bef-4018-a846-49fb6d60bf23" /> |
| 4 | Hộp thoại `Modal` (Khi nhấn `Xóa dữ liệu` — `Đồng ý`) | Nhấn `Xóa dữ liệu` và chọn `Đồng ý`, chụp `ResultCard` đổi sang trạng thái xác nhận xóa dữ liệu. | <img width="392" height="132" alt="image" src="https://github.com/user-attachments/assets/ab42d9fe-ad5e-47f3-ac1f-bb3cc94a903c" /> |
| 5 | `EndedBanner` & `ResultCard` (Khi nhấn `Thoát` — `Kết thúc` / `Ở lại`) | Nhấn `Thoát`, thử chọn `Ở lại` hoặc `Kết thúc` để thấy banner `PHIÊN LÀM VIỆC ĐÃ KẾT THÚC` (kèm nút `Bắt đầu phiên mới`) và kết quả cập nhật trên `ResultCard`. | <img width="399" height="590" alt="image" src="https://github.com/user-attachments/assets/5a5ae105-1542-498c-ab0b-0de0688f9e61" /> <img width="395" height="513" alt="image" src="https://github.com/user-attachments/assets/5f0a934f-cbea-48ea-89fa-4ddfa639e7a4" />
 |
