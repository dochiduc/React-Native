# SettingsApp — Bài Thực Hành 4: Cơ Sở Dữ Liệu Và Lưu Trữ Trên Thiết Bị Di Động

Ứng dụng di động **SettingsApp** được xây dựng bằng **React Native (Expo)** với thư viện **`@react-native-async-storage/async-storage`**, cho phép quản lý thông tin cá nhân, tùy chỉnh ngôn ngữ, cỡ chữ, chế độ hiển thị sáng/tối, bật/tắt thông báo bằng `Switch`, lưu và tự động khôi phục toàn bộ cấu hình khi mở lại ứng dụng, đồng thời hỗ trợ đặt lại cài đặt mặc định có hộp thoại xác nhận ổn định trên mọi nền tảng.

## 1. Thông Tin Bài Nộp & Liên Kết Expo

* **Tên bài nộp:** `SettingsApp`
* **Chủ đề:** Bài 4 — Cơ sở dữ liệu và lưu trữ trên thiết bị di động
* **Thư viện lưu trữ chính:** `@react-native-async-storage/async-storage` (khóa lưu trữ: `@walker_settings_app_v1`)
* **Link ứng dụng trên Expo Snack:** `https://snack.expo.dev/@grondwalker/settingsapp?platform=android` *(cập nhật link Snack thực tế của bạn nếu đổi tên/slug trên Expo)*
* **Link dự án / trang quản trị Expo:** `https://expo.dev/accounts/grondwalker/projects`

## 2. Cấu Trúc Thư Mục & Chức Năng Các File Code

```text
SettingsApp/
├── App.js          # Mã nguồn chính chứa toàn bộ state, logic AsyncStorage, Modal xác nhận và giao diện
├── package.json    # Khai báo dependencies (@react-native-async-storage/async-storage, Expo, React Native)
├── app.json        # Cấu hình tên ứng dụng, icon, splash screen và thông tin gói Android/iOS
└── README.md       # Tài liệu mô tả bài nộp, chức năng mã nguồn và minh họa giao diện
```
App.js: Thành phần gốc App quản lý state cấu hình mặc định (fullName, email, language, fontSize, theme, notificationsEnabled), tự động đọc và khôi phục dữ liệu từ AsyncStorage khi khởi chạy (useEffect), kiểm tra hợp lệ email và ghi cấu hình bằng AsyncStorage.setItem / AsyncStorage.getItem theo khóa @walker_settings_app_v1, hiển thị hộp thoại xác nhận bằng <Modal> (thay cho Alert.alert để chạy ổn định cả trên Android, iOS lẫn bản xem trước web của Expo Snack) trước khi khôi phục mặc định, đồng thời cập nhật đồng bộ đa ngôn ngữ (COPY), hệ số cỡ chữ (FONT_SCALE_MAP) và bảng màu Sáng/Tối (palette).

package.json: Khai báo danh sách gói phụ thuộc của dự án, nổi bật là @react-native-async-storage/async-storage cùng các thư viện React Native và Expo.

app.json: Cấu hình metadata của ứng dụng Expo gồm tên hiển thị, định hướng màn hình, biểu tượng, màn hình chờ và thiết lập cho nền tảng di động.

## 3. Sự Thay Đổi Giao Diện Của Các Thành Phần Trong Component & Các Component
Khi người dùng thao tác hoặc lưu/khôi phục cấu hình trong App.js, từng thành phần và thành phần con bên trong thay đổi trực quan như sau:

* Vùng bao & thanh trạng thái (SafeAreaView, StatusBar, ScrollView): Đổi nền toàn trang giữa tông Đen (#09090b) ở chế độ Tối và Xám sáng (#f8fafc) ở chế độ Sáng; tự điều chỉnh khoảng đệm phía trên theo chiều cao StatusBar trên Android để nội dung không bị che khuất.

* Header (headerCard): Cập nhật tức thì nội dung Việt/Anh cho huy hiệu badge, nhãn trạng thái goldPill, tiêu đề headerTitle và mô tả headerSubtitle; đồng thời đổi nhãn VI/EN • SMALL/MEDIUM/LARGE và phóng/thu cỡ chữ theo scale.

* Thẻ trạng thái (statusCard): Thay đổi màu nền, màu viền và màu chữ (statusText) theo từng trạng thái thao tác (khôi phục/lưu thành công, vừa đặt lại mặc định, hoặc báo lỗi dữ liệu/lưu trữ).

* Khối Thông tin cá nhân (card #1): Cập nhật màu nền, đường viền, màu chữ và cỡ chữ của nhãn (fullNameLabel, emailLabel) cùng hai ô nhập TextInput (Họ và tên, Email) theo chế độ Sáng/Tối và fontSize.

* Khối Ngôn ngữ, Cỡ chữ & Giao diện (card #2): Các nút Pressable (Tiếng Việt / English, Nhỏ / Vừa / Lớn, Tối / Sáng) đổi sang nền đỏ (#b91c1c), viền vàng gold (#fbbf24) và chữ trắng khi được chọn; chọn chế độ Sáng/Tối đổi toàn bộ giao diện, chọn Cỡ chữ đổi cỡ chữ toàn app, chọn Ngôn ngữ đổi toàn bộ nhãn.

* Khối Tùy chọn thông báo (card #3): Khi gạt Switch, trạng thái bật/tắt cập nhật màu trackColor/thumbColor, đổi dòng mô tả notifOnDesc / notifOffDesc và đồng bộ trạng thái thông báo ở khối xem trước.

* Khối Xem trước cấu hình (summaryBox): Các dòng tóm tắt summaryLine (Họ tên, Email, Ngôn ngữ, Cỡ chữ, Giao diện, Thông báo) cập nhật theo giá trị hiện tại và co giãn cỡ chữ theo scale.

* Khối Nút thao tác & Modal xác nhận (actionStack, <Modal>): Nút Lưu cấu hình lưu dữ liệu xuống AsyncStorage; khi bấm Khôi phục mặc định, modalCard hiện lên giữa màn hình với hai nút Hủy và Đặt lại, nếu xác nhận sẽ đưa toàn bộ cấu hình và giao diện về mặc định ban đầu.

## 4. Hình Ảnh Minh Họa Sự Thay Đổi Giao Diện
* Giao diện chế độ Tối (Dark Mode) mặc định & cỡ chữ Vừa: ![Giao diện chế độ Tối mặc định] — Hiển thị nền tối, thẻ nổi bật với tông đỏ và vàng gold, các nhóm chọn ngôn ngữ/cỡ chữ/giao diện và công tắc thông báo.
<img width="397" height="797" alt="image" src="https://github.com/user-attachments/assets/508c3376-4e03-4e9b-8195-33bb0acefc72" />

* Thay đổi chế độ Sáng (Light Mode), Cỡ chữ Lớn & Ngôn ngữ: ![Giao diện chế độ Sáng và cỡ chữ Lớn] — Minh họa sự thay đổi đồng bộ của nền ứng dụng, các thẻ View, TextInput, nút chọn, dòng xem trước cấu hình và kích thước chữ khi chuyển sang chế độ Sáng (Light) và cỡ chữ Lớn (Large).
<img width="400" height="790" alt="image" src="https://github.com/user-attachments/assets/badbb0fc-98fe-410e-8adf-49fefe7818fc" />

* Hộp thoại xác nhận khi bấm "Khôi phục mặc định" (<Modal>): ![Hộp thoại xác nhận khôi phục mặc định] — Hiển thị modalCard xác nhận trước khi đặt lại cấu hình để chọn Hủy hoặc Đặt lại.
<img width="408" height="209" alt="image" src="https://github.com/user-attachments/assets/2b5b33b3-cbaa-49bd-a63e-0e536dc68d60" />
