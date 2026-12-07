# NotebookApp — Quản Lý Ghi Chú Lưu Tệp JSON (`expo-file-system`)

Ứng dụng di động **NotebookApp** xây dựng bằng **React Native (Expo)** với thư viện **`expo-file-system`** (`expo-file-system/legacy`), hỗ trợ thêm, sửa, xóa và tìm kiếm ghi chú (mã, tiêu đề, nội dung, danh mục, ngày cập nhật), hiển thị danh sách bằng `FlatList`, đọc/ghi tệp `notes.json` khi khởi động, sao lưu ra `notes_backup.json` và khôi phục dữ liệu có hộp thoại xác nhận bằng `Modal`, xử lý an toàn khi tệp không tồn tại hoặc dữ liệu JSON không hợp lệ.

## 1. Thông Tin Bài Nộp & Liên Kết Expo

* **Tên ứng dụng / bài nộp:** `NotebookApp`
* **Chủ đề:** Bài 4 — Cơ sở dữ liệu và lưu trữ trên thiết bị di động
* **Link ứng dụng trên Expo Snack:** https://snack.expo.dev/@grondwalker/notebookapp

## 2. Chức Năng Của Từng File Code

```text
NotebookApp/
├── App.js          # Mã nguồn chính xử lý CRUD, tìm kiếm, thống kê, đọc/ghi notes.json, sao lưu/khôi phục và giao diện
├── package.json    # Khai báo dependencies (expo-file-system, react-native-paper, @expo/vector-icons, Expo/RN)
├── app.json        # Cấu hình tên ứng dụng, biểu tượng, màn hình chờ và thiết lập nền tảng
└── README.md       # Tài liệu mô tả bài nộp, chức năng mã nguồn và minh họa giao diện
```

* **`App.js`:** Chứa component gốc `App` cùng các hàm hỗ trợ tạo mã ghi chú (`createNoteId`), định dạng ngày giờ cập nhật (`formatDateTime`), chuẩn hóa & kiểm tra tính hợp lệ của dữ liệu JSON (`normalizeNotes`), và lớp đọc/ghi tệp `notes.json` và `notes_backup.json` (kèm cơ chế dự phòng an toàn khi môi trường Snack chưa sẵn sàng module native). Component quản lý đầy đủ thêm/sửa/xóa ghi chú, tìm kiếm theo mã/tiêu đề/nội dung/danh mục, lọc và thống kê số lượng theo từng danh mục, hiển thị danh sách qua `FlatList`, bật hộp thoại xác nhận bằng `<Modal>` trước khi xóa hoặc khôi phục bản sao lưu, đồng thời tự khởi tạo hoặc phục hồi an toàn nếu `notes.json` chưa tồn tại, rỗng hoặc hỏng cấu trúc.
* **`package.json`:** Quản lý các gói phụ thuộc của dự án, trong đó có `expo-file-system` (phiên bản tương thích SDK 58.0.0) cùng các thư viện giao diện và biểu tượng đi kèm.
* **`app.json`:** Định nghĩa thông tin cấu hình của ứng dụng Expo như tên hiển thị, hướng màn hình, ảnh biểu tượng và màn hình khởi động.

## 3. Sự Thay Đổi Giao Diện Của Các Thành Phần Trong Component & Các Component

Khi người dùng tương tác, thêm/sửa/xóa ghi chú, tìm kiếm, sao lưu hoặc khôi phục dữ liệu trong `App.js`, từng thành phần và thành phần con bên trong thay đổi trực quan như sau:

* **Vùng bao & thanh trạng thái (`SafeAreaView`, `StatusBar`, `FlatList`):** Giữ nền tối `#09090b` chủ đạo, tự điều chỉnh khoảng đệm trên (`topInset`) theo chiều cao `StatusBar` trên Android và cuộn danh sách qua `FlatList` (`renderHeader`, `renderNoteItem`, `ListEmptyComponent`).
* **Khối tiêu đề (`heroCard`):** Cập nhật huy hiệu `badgeGold` (`TỔNG: N`) theo tổng số ghi chú hiện có và điều chỉnh kích thước chữ `heroTitle` trên màn hình nhỏ (`isCompact`).
* **Khối trạng thái tệp (`statusBox`):** Đổi màu nền, đường viền và chữ `statusText` theo trạng thái thao tác (`notes.json` chưa tồn tại/đã tạo mới, đã đọc thành công, đã lưu/cập nhật, đã sao lưu, đã khôi phục, hoặc báo lỗi dữ liệu không hợp lệ).
* **Khối thống kê theo danh mục (`sectionCard` thống kê & `statsGrid`):** Mỗi ô `statItem` hiển thị tên danh mục (`statCatName`) và số lượng ghi chú (`statCount`) cập nhật theo thời gian thực; khi chạm chọn để lọc, ô chuyển sang viền vàng gold `#fbbf24` và nền đỏ sẫm (`statItemActive`).
* **Khối biểu mẫu thêm / sửa ghi chú (`TextInput` tiêu đề & nội dung, nhóm `chip`, nút `primaryBtn`):** Khi bấm **Sửa** trên một ghi chú, tiêu đề đổi thành `SỬA GHI CHÚ (<mã>)`, hiện nút **Hủy sửa**, điền sẵn dữ liệu của ghi chú vào ô nhập và đổi nhãn nút chính thành **Lưu cập nhật ghi chú**; sau khi lưu hoặc hủy sửa, biểu mẫu quay về trạng thái thêm mới.
* **Khối sao lưu, khôi phục & xóa hết (`actionRow`):** Khi đã có bản sao lưu `notes_backup.json`, nút **Khôi phục** hiển thị dấu `✓` và tăng độ rõ nét (`!hasBackup` giảm opacity); khi bấm **Xóa hết**, danh sách ghi chú và bộ đếm danh mục trở về `0`.
* **Khối tìm kiếm & bộ lọc (`searchQuery`, `smallFilterChip`):** Khi nhập từ khóa tìm kiếm hoặc chọn danh mục lọc, `FlatList` lọc tức thì các thẻ ghi chú khớp điều kiện và cập nhật số lượng `DANH SÁCH GHI CHÚ (x/y)`.
* **Từng thẻ ghi chú (`renderNoteItem` -> `noteCard`) & trạng thái rỗng (`emptyCard`):** Mỗi `noteCard` hiển thị mã `id` (`noteCode`), danh mục (`noteCatTag`), tiêu đề (`noteTitle`), nội dung (`noteContent`), ngày cập nhật (`noteDate`) và hai nút **Sửa** / **Xóa**; khi không có ghi chú hoặc không có kết quả khớp lọc, `emptyCard` hiển thị thông báo tương ứng.
* **Hộp thoại xác nhận (`<Modal>` -> `modalCard`):** Khi bấm **Xóa**, **Xóa hết** hoặc **Khôi phục**, lớp phủ `modalBackdrop` và thẻ `modalCard` bật lên với tiêu đề, nội dung cảnh báo và hai nút **Hủy** / **Xác nhận** (hoặc **Xóa**, **Xóa tất cả**, **Khôi phục**).

## 4. Hình Ảnh Minh Họa Sự Thay Đổi Giao Diện

* **Giao diện khởi tạo / đọc `notes.json` & thống kê danh mục:** `![Giao diện chính và thống kê danh mục]` — Hiển thị khối tiêu đề Đỏ – Đen – Vàng Gold, trạng thái tệp `notes.json`, bộ đếm theo từng danh mục và danh sách ghi chú bằng `FlatList`.
<img width="430" height="791" alt="image" src="https://github.com/user-attachments/assets/f533742c-2ca9-4fb5-949d-3656dc6e2ed8" />

* **Thêm mới, chỉnh sửa ghi chú & cập nhật số lượng theo danh mục:** `![Thêm và sửa ghi chú]` — Minh họa biểu mẫu nhập liệu, nút chọn danh mục đang kích hoạt, chế độ sửa ghi chú và sự thay đổi số lượng ghi chú trên các thẻ thống kê.
<img width="423" height="697" alt="image" src="https://github.com/user-attachments/assets/020da1fd-2f0a-4204-b79f-ecced7ed10af" />

* **Tìm kiếm & lọc ghi chú theo danh mục:** `![Tìm kiếm và lọc ghi chú]` — Hiển thị kết quả lọc danh sách theo từ khóa hoặc danh mục và bộ đếm `(x/y)` trên `FlatList`.
<img width="427" height="440" alt="image" src="https://github.com/user-attachments/assets/071507f2-5998-4fdf-98fc-2d03a01a46fe" />

* **Sao lưu, hộp thoại xác nhận `<Modal>` & khôi phục dữ liệu:** `![Hộp thoại xác nhận và khôi phục dữ liệu]` — Minh họa trạng thái sau khi sao lưu `notes_backup.json`, hộp thoại `<Modal>` xác nhận trước khi xóa/khôi phục và danh sách ghi chú được phục hồi đầy đủ sau khi xóa dữ liệu.
<img width="440" height="804" alt="image" src="https://github.com/user-attachments/assets/cca37dda-a2aa-4504-8440-5da0ffec92d1" />
