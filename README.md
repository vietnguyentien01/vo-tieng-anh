# Vở tiếng Anh

Trang luyện tiếng Anh cho người Việt: 3.000 từ vựng (A1-B2) chia thành 301 bài, 115 điểm ngữ pháp với 460 câu luyện, cùng các bài tạo từ câu mẫu của 3.000 từ.
Làm sai thì trang hiện phần ngữ pháp, chú thích liên quan, và phải sửa đúng mới sang câu mới.

## Chạy trên máy

```bash
python3 -m http.server 8000
```

Mở http://localhost:8000. Trang là HTML, CSS và JavaScript thuần, không cần build.

## Tệp dữ liệu

| Tệp | Nội dung |
| --- | --- |
| `words.json` | mã, từ, phiên âm, loại từ, nghĩa, câu mẫu, cấp, chủ đề |
| `grammar.json` | nhóm, tên, khi nào dùng, công thức, ví dụ, lỗi hay gặp, các điểm liên quan |
| `exercises.json` | câu luyện ngữ pháp, từng cặp sửa câu và điền từ; 170 câu đầu theo thứ tự `grammar.json`, các câu sau ghi tên điểm ngữ pháp ở cột 4; các đáp án cách nhau bằng `^` |
| `glossary.json` | chú thích ký hiệu và từ loại |

Các bài ngữ pháp được dựng trong `buildLes()`. Giữ nguyên mã bài cũ và chỉ thêm điểm mới vào cuối tệp để không lệch tiến độ đã lưu.

Tiến độ học lưu trong trình duyệt. Khi đăng nhập Google, tiến độ tự đồng bộ qua Firebase (Firestore, đường dẫn `users/{uid}/p/*`).
Cấu hình Firebase trong `index.html` là công khai theo thiết kế; quyền đọc ghi do `firestore.rules` quyết định: mỗi người chỉ truy cập dữ liệu của mình.

## Nguồn và giấy phép

`words.json` dựa trên `oxford3000.csv` của dự án [VocabUp](https://github.com/11a4phanxuanduong-prog/vocab-flashcard) (CC BY-SA 4.0), phiên âm gốc từ [thichhoc-dict](https://github.com/thichhoc-org/thichhoc-dict) (CC BY-SA 4.0). Dữ liệu đã được chỉnh sửa và tiếp tục theo [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.vi).
