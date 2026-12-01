# BÁO CÁO BÀI TẬP - BỘ CÔNG CỤ VĂN BẢN (CLIPBOARD & KEYBOARD API)

## 1. Thông tin bài nộp
* **Tên bài nộp:** ClipboardApp (Bộ Công Cụ Văn Bản - Expo Clipboard & Keyboard API)
* **Link ứng dụng từ Expo:** https://snack.expo.dev/@grondwalker/clipboardapp
* **Thư viện / API sử dụng:** `expo-clipboard` (`Clipboard.setStringAsync`, `Clipboard.getStringAsync`), React Native `Keyboard` (`Keyboard.dismiss()`), `TextInput`, `Pressable`, `SafeAreaView`, `StyleSheet`
* **Phong cách giao diện:** Tông màu đỏ – đen kết hợp các thẻ trạng thái phản hồi theo từng thao tác

---

## 2. Chức năng của từng file code

### 🧩 Mô tả chức năng từng file
* **`App.js`**: Quản lý toàn bộ state (`inputText`, `pastedText`, `lastCopiedText`, `statusMessage`, `statusType`) và render giao diện tông đỏ – đen gồm:
  * **Header & Bộ đếm ký tự tổng quan:** Hiển thị nhãn API, tổng số ký tự đang nhập và tiêu đề ứng dụng.
  * **Ô nhập nội dung văn bản (`TextInput`):** Cho phép nhập văn bản nhiều dòng, đếm số ký tự theo thời gian thực và đổi viền đỏ khi phát hiện lỗi chưa nhập nội dung.
  * **Nhóm 3 nút chức năng (`Sao chép`, `Dán`, `Xóa`):**
    * **Sao chép:** Gọi `Keyboard.dismiss()` để tự động ẩn bàn phím, kiểm tra ô nhập trống/chỉ có khoảng trắng, ghi dữ liệu qua `Clipboard.setStringAsync` (kèm lưu dự phòng `lastCopiedText` khi chạy trên Web bị chặn quyền Clipboard) và cập nhật trạng thái.
    * **Dán:** Đọc nội dung từ `Clipboard.getStringAsync` (hoặc dữ liệu dự phòng `lastCopiedText` nếu trình duyệt Web chặn đọc Clipboard), hiển thị nội dung lên vùng `NỘI DUNG ĐÃ DÁN TỪ CLIPBOARD` và báo trạng thái.
    * **Xóa:** Làm sạch nội dung đang nhập, đặt lại bộ đếm ký tự về `0`, xóa nội dung đã dán và cập nhật trạng thái.
  * **Vùng hiển thị nội dung đã dán & Thẻ trạng thái:** Hiển thị văn bản được dán, số ký tự đã dán và thông báo phản hồi/kiểm tra lỗi rõ ràng trên giao diện.

---

## 3. Hình ảnh sự thay đổi giao diện của các thành phần trong component và các component

> **Hướng dẫn chèn ảnh:** Chạy ứng dụng trên Expo Snack, chụp ảnh từng trạng thái thay đổi giao diện của các thành phần bên trong component và các component, sau đó chèn đường dẫn ảnh (ví dụ `./images/...`) vào cột **Ảnh minh họa**.

| STT | Component / Thành phần bên trong component | Trạng thái & sự thay đổi giao diện cần chụp | Ảnh minh họa |
| :-: | --- | --- | --- |
| 1 | `TextInput` & Bộ đếm ký tự (`charCount`) | Nhập văn bản vào ô `NỘI DUNG VĂN BẢN` và chụp sự thay đổi của `Số ký tự` / badge ký tự tăng theo thời gian thực cùng nội dung hiển thị trong ô. | <img width="407" height="613" alt="image" src="https://github.com/user-attachments/assets/858f05c2-ad64-4cb9-9701-662dc30a9e3b" /> |
| 2 | `StatusCard` & `TextInput` (Khi bấm `Sao chép` lúc ô trống) | Để ô nhập trống rồi nhấn `Sao chép`, chụp viền `TextInput` chuyển đỏ và `TRẠNG THÁI THAO TÁC` hiển thị cảnh báo chưa có nội dung. | <img width="414" height="639" alt="image" src="https://github.com/user-attachments/assets/aeb9d933-d1a9-4e8e-b559-8dece0081476" /> |
| 3 | `StatusCard` & Bàn phím (Khi bấm `Sao chép` có nội dung) | Nhập nội dung khi đang mở bàn phím rồi nhấn `Sao chép`, chụp trạng thái bàn phím tự động ẩn (`Keyboard.dismiss()`) và `TRẠNG THÁI THAO TÁC` báo sao chép thành công. | <img width="418" height="586" alt="image" src="https://github.com/user-attachments/assets/71baddab-d633-4f10-b3d7-61516240b7e9" /> |
| 4 | `PastedCard` (`pastedText` & `pastedLength`) | Nhấn nút `Dán` và chụp vùng `NỘI DUNG ĐÃ DÁN TỪ CLIPBOARD` hiển thị nội dung được dán cùng số ký tự tương ứng. | <img width="407" height="230" alt="image" src="https://github.com/user-attachments/assets/631351e5-b09d-4f28-a641-c3939a1445d6" /> |
| 5 | `TextInput`, `PastedCard` & `StatusCard` (Khi bấm `Xóa`) | Nhấn nút `Xóa` và chụp trạng thái ô nhập được làm sạch, bộ đếm về `0 ký tự`, vùng nội dung đã dán trở về trống và thông báo xác nhận đã xóa. | <img width="407" height="631" alt="image" src="https://github.com/user-attachments/assets/813fc164-cc35-4af6-830d-d5a81d1a7c0c" />
 |
