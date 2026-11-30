# BÁO CÁO BÀI TẬP - FLASHCARDAPP

## 1. Thông tin bài nộp
* **Tên bài nộp:** FlashCardApp
* **Link ứng dụng từ Expo:** https://snack.expo.dev/@grondwalker/flashcardapp
* **Chủ đề bộ từ vựng:** Cơ khí & Chế tạo (10 từ) — Điện tử & Vi mạch (10 từ)
* **Kỹ thuật chính:** React Native `Animated` API (`Animated.timing`, `Animated.spring`, `Animated.parallel`, `interpolate`), `useState`, `useEffect`, `useRef`, `Pressable`, `ScrollView`

---

## 2. Chức năng của từng file code

### 📁 Cấu trúc thư mục dự án
* `App.js`
* `data/decks.js`
* `components/DeckCard.js`
* `components/Flashcard.js`
* `components/ProgressBar.js`
* `components/StudyControls.js`
* `components/ResultSummary.js`
* `screens/DeckSelectScreen.js`
* `screens/StudyScreen.js`

### 🧩 Mô tả chức năng từng file
* **`App.js`**: Quản lý trạng thái bộ từ vựng đang được chọn (`selectedDeck`) và chuyển đổi giữa màn hình chọn bộ từ vựng (`DeckSelectScreen`) và màn hình học thẻ (`StudyScreen`).
* **`data/decks.js`**: Lưu trữ dữ liệu các bộ từ vựng (`VOCAB_DECKS`), gồm 2 bộ từ chủ đề *Mechanical & Fabrication* (10 từ) và *Electronics & Circuitry* (10 từ), mỗi thẻ có từ tiếng Anh, phiên âm, nghĩa tiếng Việt và câu ví dụ.
* **`components/DeckCard.js`**: Hiển thị thẻ chọn từng bộ từ vựng (nhãn chủ đề, số lượng thẻ, tên bộ, mô tả ngắn) và xử lý sự kiện chạm để bắt đầu học.
* **`components/Flashcard.js`**: Hiển thị thẻ từ vựng và tạo hiệu ứng lật mượt bằng `Animated.timing` giữa mặt trước (từ tiếng Anh, phiên âm, câu ví dụ) và mặt sau (nghĩa tiếng Việt), đồng thời hiển thị trạng thái ghi nhớ hiện tại của thẻ.
* **`components/ProgressBar.js`**: Hiển thị tiến độ theo dạng `x/10 thẻ`, số thẻ đã nhớ và thanh tiến độ chạy động bằng `Animated.timing`.
* **`components/StudyControls.js`**: Cung cấp các nút tương tác `"Cần ôn tập"`, `"Đã nhớ"`, `"← Quay lại"` và `"Tiếp theo →"` (hoặc `"Hoàn thành ✓"` ở thẻ cuối).
* **`components/ResultSummary.js`**: Hiển thị màn hình tổng kết với hiệu ứng xuất hiện bằng `Animated.spring` và `Animated.timing` khi học hết bộ từ, thống kê tổng thẻ / đã nhớ / cần ôn tập và cung cấp nút học lại hoặc đổi bộ từ.
* **`screens/DeckSelectScreen.js`**: Màn hình chọn bộ từ vựng với phần giới thiệu đầu trang và danh sách các `DeckCard`.
* **`screens/StudyScreen.js`**: Điều phối toàn bộ phiên học của một bộ từ (chỉ số thẻ hiện tại, trạng thái lật thẻ, đánh dấu `Đã nhớ` / `Cần ôn tập`, chuyển thẻ và chuyển sang `ResultSummary` khi hoàn thành).

---

## 3. Hình ảnh sự thay đổi giao diện của các component và màn hình

> **Hướng dẫn chèn ảnh:** Chạy **FlashCardApp** trên Expo, chụp ảnh các trạng thái thay đổi giao diện thực tế và chèn đường dẫn ảnh (ví dụ `./images/...`) vào cột **Ảnh minh họa**.

| STT | Thành phần / Màn hình / Component | Trạng thái & sự thay đổi giao diện cần chụp | Ảnh minh họa |
| :-: | --- | --- | --- |
| 1 | `DeckSelectScreen` & `DeckCard` | Giao diện màn hình chọn bộ từ vựng hiển thị 2 bộ từ *Cơ khí* (10 thẻ) và *Điện tử* (10 thẻ), kèm trạng thái nhấn (`pressed`) trên `DeckCard`. | <img width="395" height="793" alt="image" src="https://github.com/user-attachments/assets/d7cbfbf3-d362-444c-aec4-028677a6f61f" /> |
| 2 | `ProgressBar` & `Flashcard` (Mặt trước) | Khi vào học bộ từ (ví dụ thẻ `3/10 thẻ`), `ProgressBar` cập nhật tiến độ `3/10 thẻ` và thanh chạy; `Flashcard` hiển thị mặt trước (từ tiếng Anh, phiên âm, ví dụ). | <img width="396" height="794" alt="image" src="https://github.com/user-attachments/assets/4508a6c3-9a23-4f22-91bc-66066e63d041" /> |
| 3 | `Flashcard` (Hiệu ứng lật sang mặt sau) | Nhấn vào thẻ để kích hoạt hiệu ứng lật động (`Animated`) chuyển sang mặt sau hiển thị nghĩa tiếng Việt và từ gốc. | <img width="398" height="796" alt="image" src="https://github.com/user-attachments/assets/bd9a6e98-56e4-4e6b-b8e5-33af005a7c8b" /> |
| 4 | `ResultSummary` (Hiệu ứng hoàn thành bộ từ) | Học hết 10/10 thẻ để kích hoạt hiệu ứng hoàn thành (`Animated.spring` + `Animated.timing`), hiển thị bảng thống kê và nút học lại / đổi bộ từ. | <img width="394" height="796" alt="image" src="https://github.com/user-attachments/assets/f3096949-a02c-4d61-ae85-5a512196c19f" /> |
