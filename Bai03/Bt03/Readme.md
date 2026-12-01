# BÁO CÁO BÀI TẬP - DIMENSIONS API (TUYỂN TẬP TÁC PHẨM ĐIỆN ẢNH)

## 1. Thông tin bài nộp
* **Tên bài nộp:** DimensionsMovieApp (Bài 03 - Dimensions API & Responsive Movie Grid)
* **Link ứng dụng từ Expo:** [Dán link ứng dụng Expo Snack của bạn tại đây, ví dụ https://snack.expo.dev/@grondwalker/screenapp]
* **API & kỹ thuật sử dụng:** React Native `useWindowDimensions()`, `SafeAreaView`, `ScrollView`, `View`, `Text`, `Image`, `Pressable`, `StyleSheet`, `StatusBar`
* **Chủ đề & phong cách giao diện:** Danh sách 6 tác phẩm điện ảnh, tông màu **đỏ chủ đạo** kết hợp điểm nhấn **vàng gold (`#fbbf24`)** và **đen (`#09090b`, `#141417`)**

---

## 2. Chức năng của từng file code

### 📁 Cấu trúc thư mục dự án
* `data/movies.js`
* `components/MovieCard.js`
* `App.js`

### 🧩 Mô tả chức năng từng file
* **`data/movies.js`**: Khai báo mảng dữ liệu `MOVIE_PRODUCTS` gồm 6 tác phẩm điện ảnh (`id`, `code`, `name`, `category`, `price`, `tag`, `image`) và hàm tiện ích `formatVND()` định dạng giá tiền theo chuẩn Việt Nam.
* **`components/MovieCard.js`**: Component thẻ tác phẩm điện ảnh riêng biệt, nhận `item`, `cardWidth`, `compact` và `onPress`. Khung ảnh (`posterFrame`) sử dụng `overflow: 'hidden'` và `resizeMode="contain"` (kèm nút chuyển đổi `Trọn khung` / `Phủ đầy`) để hình ảnh nằm trọn vẹn trong ô thẻ, tự điều chỉnh chiều cao theo độ rộng thẻ và hiển thị nhãn thể loại, tên phim, giá cùng nút chọn.
* **`App.js`**: Sử dụng hook `useWindowDimensions()` để lấy `width` và `height` thời gian thực, xác định chế độ **Ngang (`Landscape`)** hay **Dọc (`Portrait`)**, tự động chia **1 cột** (`width < 520`), **2 cột** (`520 <= width < 860`) hoặc **3 cột** (`width >= 860`), nhóm 6 thẻ thành từng hàng và cập nhật thanh thông tin phim được chọn khi nhấn vào thẻ.

---

## 3. Hình ảnh sự thay đổi giao diện của các thành phần trong component và các component

> **Hướng dẫn chèn ảnh:** Chạy ứng dụng trên Expo Snack, thay đổi kích thước vùng hiển thị / xoay màn hình hoặc tương tác trên thẻ phim, chụp ảnh từng trạng thái thay đổi giao diện của các thành phần trong component và các component, sau đó chèn đường dẫn ảnh (ví dụ `./images/...`) vào cột **Ảnh minh họa**.

| STT | Component / Thành phần bên trong component | Trạng thái & sự thay đổi giao diện cần chụp | Ảnh minh họa |
| :-: | --- | --- | --- |
| 1 | `HeaderCard` (`infoGrid`, `goldTag`) & Grid (1 cột) | Vùng hiển thị hẹp (`width < 520px`, chế độ `Dọc / Portrait`): hiển thị kích thước rộng/cao, nhãn `1 CỘT` và 6 thẻ `MovieCard` xếp thành 1 cột. | <img width="323" height="795" alt="image" src="https://github.com/user-attachments/assets/39a3970a-ba0c-434f-a350-ea80ca794365" /> |
| 2 | `HeaderCard` & Grid (2 cột) | Vùng hiển thị trung bình (`520px <= width < 860px`): kích thước cập nhật tự động, nhãn đổi sang `2 CỘT` và danh sách 6 thẻ `MovieCard` sắp xếp theo lưới 2 cột. | <img width="570" height="791" alt="image" src="https://github.com/user-attachments/assets/051b81f1-edb7-4d63-a20a-9819ff908de3" /> |
| 3 | `HeaderCard` (`infoValueGold`) & Grid (3 cột) | Vùng hiển thị rộng / chế độ `Ngang (Landscape)` (`width >= 860px`): chế độ hiển thị chuyển sang `Ngang (Landscape)`, nhãn `3 CỘT` và 6 thẻ `MovieCard` chia thành 3 cột. | <img width="869" height="763" alt="image" src="https://github.com/user-attachments/assets/1ed127b9-59a2-43aa-b013-682c4d734f0e" /> |
| 4 | `MovieCard` (`cardPressed`) & `SelectedCard` (`App.js`) | Nhấn chọn một thẻ `MovieCard`: viền thẻ đổi sang vàng gold (`#fbbf24`) và thanh `SelectedCard` trên `App.js` xuất hiện hiển thị tên cùng giá tác phẩm điện ảnh đang chọn. | <img width="866" height="542" alt="image" src="https://github.com/user-attachments/assets/29ea5bce-6331-4d13-adee-2e055edc90c5" /> |
