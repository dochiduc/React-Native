# BÁO CÁO BÀI TẬP - SHOPPINGAPP

## 1. Thông tin bài nộp
* **Tên bài nộp:** ShoppingApp
* **Link ứng dụng từ Expo:** https://snack.expo.dev/@grondwalker/shoppingapp
* **Chủ đề sản phẩm:** 8 sản phẩm mô hình lắp ráp (Gunpla, Figure 1/12) và dụng cụ/phụ kiện build & trưng bày
* **Kiến trúc & kỹ thuật:** React Native, quản lý trạng thái tập trung (`Provider`, `useDispatch`, `useSelector`, `cartReducer`, actions & selectors), điều hướng nhiều màn hình (`ProductList`, `ProductDetail`, `Cart`, `Checkout`), `FlatList`, `ScrollView`, `TextInput`, `Pressable`

---

## 2. Chức năng của từng file code

### 📁 Cấu trúc thư mục dự án
* `App.js`
* `data/products.js`
* `store/store.js`
* `store/cartSlice.js`
* `components/ProductCard.js`
* `components/ProductDetail.js`
* `components/CartItem.js`
* `components/CartBadge.js`
* `components/CartSummary.js`
* `screens/ProductListScreen.js`
* `screens/ProductDetailScreen.js`
* `screens/CartScreen.js`
* `screens/CheckoutScreen.js`

### 🧩 Mô tả chức năng từng file
* **`App.js`**: Bọc toàn bộ ứng dụng trong `Provider`, quản lý ngăn xếp điều hướng (`navigate`, `goBack`, `popToTop`, `setOptions`) và render các màn hình `ProductListScreen`, `ProductDetailScreen`, `CartScreen`, `CheckoutScreen`.
* **`data/products.js`**: Chứa mảng 8 sản phẩm mô hình và dụng cụ/phụ kiện kèm ảnh, giá, tồn kho, mô tả, thông số nổi bật và hàm định dạng tiền tệ `formatVND`.
* **`store/store.js`**: Khởi tạo state gốc và context store, cung cấp `Provider`, `useDispatch` và `useSelector` để chia sẻ dữ liệu giỏ hàng xuyên suốt các màn hình.
* **`store/cartSlice.js`**: Định nghĩa reducer và các action (`addToCart`, `increaseQty`, `decreaseQty`, `removeFromCart`, `clearCart`) cùng các selector tự động tính danh sách giỏ hàng, tổng số lượng và tổng tiền.
* **`components/CartBadge.js`**: Hiển thị biểu tượng giỏ hàng và số lượng sản phẩm hiện tại từ store (`selectTotalQuantity`), nhấn vào để mở màn hình giỏ hàng.
* **`components/ProductCard.js`**: Hiển thị từng thẻ sản phẩm (ảnh thu nhỏ, danh mục, tồn kho, tên, giá) cùng nút xem `Chi tiết` và nút `+ Thêm giỏ`.
* **`components/ProductDetail.js`**: Trình bày chi tiết sản phẩm (ảnh lớn, danh mục, tồn kho, giá, mô tả, danh sách thông số nổi bật) và nút `Thêm vào giỏ hàng` / `Xem giỏ hàng ngay`.
* **`components/CartItem.js`**: Hiển thị từng dòng sản phẩm trong giỏ (ảnh, tên, đơn giá, thành tiền theo dòng) và các thành phần điều khiển tăng (`+`), giảm (`-`) số lượng và `Xóa` sản phẩm.
* **`components/CartSummary.js`**: Tự động hiển thị tổng số lượng sản phẩm và tổng tiền tạm tính từ store (`selectTotalQuantity`, `selectTotalAmount`) cùng nút `Tiến hành thanh toán`.
* **`screens/ProductListScreen.js`**: Màn hình danh sách 8 sản phẩm kèm bộ lọc danh mục (`Tất cả`, `Gunpla`, `Figure 1/12`, `Build & Base`), `CartBadge` và danh sách `ProductCard`.
* **`screens/ProductDetailScreen.js`**: Màn hình chi tiết sản phẩm nhận tham số từ màn hình danh sách, gắn `CartBadge` lên thanh tiêu đề và kết nối hành động thêm vào giỏ.
* **`screens/CartScreen.js`**: Màn hình giỏ hàng hiển thị danh sách `CartItem` (hoặc trạng thái giỏ trống), `CartSummary` và điều hướng sang màn hình thanh toán.
* **`screens/CheckoutScreen.js`**: Màn hình thanh toán giả lập cho phép nhập thông tin người nhận/địa chỉ, xem `CartSummary`, đặt hàng để làm mới giỏ hàng và hiển thị thông báo đặt hàng thành công.

---

## 3. Hình ảnh sự thay đổi giao diện của các thành phần trong component và các component

| STT | Component / Thành phần bên trong component | Trạng thái & sự thay đổi giao diện cần chụp | Ảnh minh họa |
| :-: | --- | --- | --- |
| 1 | `ProductListScreen` & `ProductCard` | Danh sách 8 sản phẩm mô hình hiển thị ban đầu; thử nhấn chip lọc danh mục (`Gunpla`, `Figure 1/12`, `Build & Base`) và trạng thái nhấn (`pressed`) trên `ProductCard`. | <img width="518" height="789" alt="image" src="https://github.com/user-attachments/assets/a3f0c4e2-61a7-42d1-a097-4e071869d3ea" /> |
| 2 | `CartBadge` (Trong `ProductListScreen` / `ProductDetailScreen`) | Nhấn `+ Thêm giỏ` trên `ProductCard` hoặc `Thêm vào giỏ hàng` trong `ProductDetail` để thấy số đếm trên `CartBadge` tăng lên và giữ nguyên khi chuyển màn hình. | <img width="270" height="75" alt="image" src="https://github.com/user-attachments/assets/a59fdaa8-d239-4503-a7ba-7d8c596ba36a" /> <img width="229" height="72" alt="image" src="https://github.com/user-attachments/assets/ed5825dc-a8bb-44a5-8e78-5dc68479dee5" /> |
| 3 | `ProductDetailScreen` & `ProductDetail` | Mở màn hình chi tiết của một sản phẩm mô hình, kiểm tra ảnh lớn, mô tả, thông số nổi bật và nút thêm vào giỏ / xem giỏ hàng. | <img width="519" height="795" alt="image" src="https://github.com/user-attachments/assets/a2726a49-e09c-482e-92e3-44a9e24c2ec1" /> |
| 4 | `CartScreen` & `CartItem` (Các nút `+`, `-`, `Xóa` & thành tiền) | Vào giỏ hàng, nhấn nút `+` hoặc `-` để thấy số lượng và `Thành tiền` trên `CartItem` thay đổi, hoặc nhấn `Xóa` để loại bỏ sản phẩm khỏi giỏ. | <img width="522" height="226" alt="image" src="https://github.com/user-attachments/assets/b3f6cff4-495e-43d7-a8dd-1b8c52e0da50" /> |
| 5 | `CartSummary` (Tổng số lượng & Tổng tiền) | Đối chiếu `CartSummary` khi thêm, tăng/giảm hoặc xóa sản phẩm để thấy `Tổng số lượng sản phẩm` và `Tổng tiền tạm tính` cập nhật tự động. | <img width="520" height="564" alt="image" src="https://github.com/user-attachments/assets/48865384-d2f1-40a7-ba0a-272b8b5e7594" /> |
| 6 | `CheckoutScreen` (Form thanh toán & Thông báo thành công) | Nhấn `Tiến hành thanh toán`, nhập thông tin người nhận/địa chỉ và nhấn đặt hàng để thấy giao diện chuyển sang thông báo **Đặt hàng thành công!** cùng `CartBadge` về `0`. | <img width="523" height="493" alt="image" src="https://github.com/user-attachments/assets/d4cf6718-ed33-4d15-85da-12d87f6379e2" /> <img width="521" height="470" alt="image" src="https://github.com/user-attachments/assets/78f68c71-a4c5-45c5-9204-1a01112dc59a" /> |
