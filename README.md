# Vở tiếng Anh

Trang luyện tiếng Anh cho người Việt: 3.000 từ vựng (A1-B2) chia thành 301 bài, 85 điểm ngữ pháp và 170 câu luyện ngữ pháp.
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
| `exercises.json` | hai câu luyện cho mỗi điểm ngữ pháp, theo cùng thứ tự; các đáp án cách nhau bằng `^` |
| `glossary.json` | chú thích ký hiệu và từ loại |

Cứ 5 điểm ngữ pháp là một bài. Khi thêm bài, thêm mã mới vào `LID` trong `index.html` và giữ nguyên các mã cũ để không lệch tiến độ đã lưu.

Tiến độ học lưu trong trình duyệt. Khi đăng nhập Google, tiến độ tự đồng bộ qua Firebase (Firestore, đường dẫn `users/{uid}/p/*`).
Cấu hình Firebase trong `index.html` là công khai theo thiết kế; quyền đọc ghi do `firestore.rules` quyết định: mỗi người chỉ truy cập dữ liệu của mình.

## Nguồn và giấy phép

`words.json` dựa trên `oxford3000.csv` của dự án [VocabUp](https://github.com/11a4phanxuanduong-prog/vocab-flashcard) (CC BY-SA 4.0), phiên âm gốc từ [thichhoc-dict](https://github.com/thichhoc-org/thichhoc-dict) (CC BY-SA 4.0). Dữ liệu đã được chỉnh sửa và tiếp tục theo [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.vi).
