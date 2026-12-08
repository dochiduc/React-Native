# StudentApp — Quản Lý Lớp Học & Sinh Viên (`expo-sqlite`)

**StudentApp** là ứng dụng di động xây dựng bằng **React Native (Expo)** kết hợp **`expo-sqlite`** cho Bài 4 (*Cơ sở dữ liệu và lưu trữ trên thiết bị di động*). Cơ sở dữ liệu thiết kế theo mô hình quan hệ một–nhiều giữa bảng `classes` (`id`, `name`) và bảng `students` (`id`, `class_id`, `code`, `fullname`, `email`, `phone`, `score`), tách biệt lớp xử lý dữ liệu (`database.js`) khỏi giao diện (`App.js`).

## 1. Link Ứng Dụng Từ Expo & Thông Tin Dự Án

* **Tên ứng dụng:** `StudentApp`
* **Link ứng dụng trên Expo Snack:** https://snack.expo.dev/@grondwalker/studentapp
* **Thư viện sử dụng:** `expo-sqlite` (`openDatabaseAsync`, `execAsync`, `runAsync`, `getFirstAsync`, `getAllAsync`)

## 2. Chức Năng Của Từng File Code

```text
StudentApp/
├── App.js          # Giao diện người dùng, quản lý state, validate dữ liệu, lọc/sắp xếp và hộp thoại xác nhận Modal
├── database.js     # Module SQLite: khởi tạo bảng 1-N, truy vấn tham số hóa ?, thống kê, seed 3 lớp & 21 sinh viên
├── package.json    # Khai báo các gói phụ thuộc (expo-sqlite, react-native-paper, @expo/vector-icons, Expo/RN)
├── app.json        # Cấu hình tên ứng dụng, màn hình chờ, biểu tượng và thông số nền tảng
└── README.md       # Tài liệu mô tả dự án, chức năng mã nguồn và hình ảnh thay đổi giao diện
```

* **`database.js`:** Đảm nhiệm toàn bộ thao tác cơ sở dữ liệu tách biệt khỏi UI: mở cơ sở dữ liệu `school_manager_v1.db`, bật `PRAGMA foreign_keys = ON`, tạo bảng `classes` và `students` có khóa ngoại `ON DELETE CASCADE`; cung cấp CRUD cho lớp học (`getAllClasses`, `addClass`, `updateClass`, `deleteClass`), thống kê sĩ số và điểm trung bình từng lớp bằng `GROUP BY` / `AVG` (`getClassStatistics`), kiểm tra trùng mã sinh viên (`isDuplicateStudentCode`), truy vấn tìm kiếm/lọc/sắp xếp có tham số `?` (`queryStudents`), CRUD cho sinh viên (`addStudent`, `updateStudent`, `deleteStudent`) và nạp bộ dữ liệu kiểm thử 3 lớp + 21 sinh viên (`seedTestData`), kèm lưu trữ dự phòng khi chạy trên môi trường xem trước không mở được native SQLite.
* **`App.js`:** Đảm nhiệm lớp giao diện và luồng tương tác người dùng trong component chính `App`: gọi các hàm bất đồng bộ từ `database.js`, tối ưu hiệu năng hiển thị bằng `FlatList`, `useMemo` (`headerElement`) và `useCallback` (`renderStudentItem`) để giữ focus ô nhập liệu; kiểm tra đầu vào (không rỗng, không trùng mã SV, đúng định dạng email/SĐT, điểm `0–10`), hỗ trợ tìm kiếm theo mã/họ tên, lọc theo lớp, sắp xếp theo họ tên hoặc điểm (`Tăng dần ↑` / `Giảm dần ↓`), hiển thị thẻ thống kê tương tác và mở `<Modal>` xác nhận trước khi xóa.
* **`package.json`:** Lưu danh sách thư viện và phiên bản tương thích của dự án (`expo-sqlite`, `react-native-paper`, `@expo/vector-icons`, v.v.).
* **`app.json`:** Cấu hình metadata của ứng dụng Expo như tên hiển thị, hướng màn hình, biểu tượng và ảnh khởi động.

## 3. Sự Thay Đổi Giao Diện Của Các Thành Phần Trong Component & Các Component

* **Vùng bao & `FlatList` (`SafeAreaView`, `StatusBar`, `FlatList`):** Giữ nền tối `#09090b`, tự tính khoảng đệm trên (`topInset`) theo `StatusBar` trên Android, render header qua `ListHeaderComponent`, từng sinh viên qua `renderStudentItem` và trạng thái trống qua `ListEmptyComponent`.
* **Component/khối tiêu đề (`heroCard`):** Đổi nội dung huy hiệu trạng thái động cơ sở dữ liệu (`EXPO-SQLITE • 1–N` hoặc `SQLITE FALLBACK • 1–N`) và huy hiệu tổng quan (`badgeGold`: `X LỚP • Y SV`) sau mỗi lần thêm/xóa lớp, sinh viên hoặc nạp dữ liệu mẫu.
* **Khối thông báo trạng thái (`bannerBox`):** Thay đổi màu nền, viền và chữ (`bannerText`) theo kết quả thao tác: xanh ngọc khi kết nối/lưu/nạp mẫu thành công, hổ phách khi xóa bản ghi, đỏ khi lỗi hoặc vi phạm kiểm tra đầu vào.
* **Khối quản lý lớp học (`card` lớp & `classListWrap`):** Chuyển tiêu đề sang `SỬA LỚP HỌC`, hiển thị nút **Hủy**, đổ tên lớp vào `TextInput` và đổi nút sang **Cập nhật** khi sửa lớp; danh sách lớp bên dưới hiển thị từng `classChipItem` với nút **Sửa** và **Xóa**.
* **Khối thống kê từng lớp (`statsGrid`, `statCard`):** Cập nhật sĩ số (`student_count`) và điểm trung bình (`avg_score`) của từng lớp; khi chạm vào thẻ lớp để bật/tắt lọc, thẻ chuyển sang kiểu `statCardActive` (nền đỏ sẫm, viền vàng gold `#fbbf24`).
* **Khối biểu mẫu sinh viên (`selectChip`, các `TextInput`, `primaryBtn`):** Đánh dấu lớp đang chọn bằng `selectChipActive`; khi bấm **Sửa** trên thẻ sinh viên, tiêu đề đổi thành `SỬA SINH VIÊN (#id)`, hiện nút **Hủy sửa**, điền sẵn dữ liệu và đổi nút chính thành **Lưu cập nhật sinh viên**.
* **Khối tìm kiếm, lọc & sắp xếp:** Khi nhập mã/họ tên vào `searchText`, chọn chip lớp hoặc đổi tiêu chí (`Họ tên` / `Điểm`) và chiều sắp xếp (`Tăng dần ↑` / `Giảm dần ↓`), danh sách `FlatList` và số đếm `(N SV)` cập nhật ngay lập tức.
* **Thẻ sinh viên (`studentCard`) & trạng thái rỗng (`emptyCard`):** Mỗi `studentCard` hiển thị mã SV (`studentCode`), tên lớp (`classBadge`), họ tên (`studentFullname`), điểm (`studentScore`), email, SĐT và nút **Sửa** / **Xóa**; khi không có bản ghi khớp điều kiện, `emptyCard` hiển thị thông báo rỗng.
* **Component hộp thoại xác nhận (`<Modal>` -> `modalCard`):** Khi bấm **Xóa** lớp hoặc **Xóa** sinh viên, `modalCard` hiện lên giữa màn hình với thông điệp cảnh báo và hai nút **Hủy** / **Xóa lớp** (hoặc **Xóa**).

## 4. Hình Ảnh Sự Thay Đổi Giao Diện

* **Khởi tạo & nạp 3 lớp, 21 sinh viên — thống kê sĩ số và điểm trung bình:** `![Khởi tạo dữ liệu và thống kê lớp]` — Hiển thị tổng số lớp/sinh viên trên `heroCard`, thông báo trạng thái và các thẻ thống kê sĩ số + điểm trung bình từng lớp.
<img width="336" height="622" alt="image" src="https://github.com/user-attachments/assets/4f038f14-37fb-4412-96c6-23c69ffbcdcf" />

* **Thêm/sửa sinh viên & kiểm tra dữ liệu đầu vào (báo lỗi trùng mã SV / sai định dạng):** `![Biểu mẫu sinh viên và thông báo lỗi]` — Minh họa trạng thái chọn lớp, nhập thông tin sinh viên và `bannerBox` báo lỗi khi trùng mã sinh viên hoặc nhập sai định dạng.
<img width="355" height="61" alt="image" src="https://github.com/user-attachments/assets/5efbb96b-784a-4b16-beb6-4e173a85e115" />

* **Tìm kiếm theo mã/họ tên, lọc theo lớp & sắp xếp theo điểm/họ tên:** `![Tìm kiếm lọc và sắp xếp danh sách]` — Minh họa sự thay đổi của `FlatList` và số đếm `(N SV)` khi tìm kiếm, lọc theo lớp và đổi chiều sắp xếp tăng/giảm dần.
<img width="338" height="626" alt="image" src="https://github.com/user-attachments/assets/38575183-b585-46a7-947b-dd6c996787c2" />
