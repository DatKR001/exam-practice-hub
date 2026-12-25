# 🎯 Exam Practice Hub (v3.0 — Modular • Smart Review)

> **Trang web trực tuyến:** [https://datkr001.github.io/exam-practice-hub/](https://datkr001.github.io/exam-practice-hub/)

Ứng dụng web ôn tập trắc nghiệm tương tác đa môn (kiến trúc tách dữ liệu JSON động), hỗ trợ **Ôn trọng tâm (Smart Review)**, **Thi thử bấm giờ**, **Thẩm định & dịch nghĩa chi tiết**, và **Đồng bộ tiến độ đa thiết bị qua Firebase Realtime Database**.

---

## ✨ Tính năng chính (v3.0)

- **🧩 Kiến trúc Modular JSON:** Khung giao diện (`index.html`) tách biệt hoàn toàn với kho câu hỏi (`data/catalog.json` & `data/<ma_mon>.json`). Thêm môn học mới không cần chỉnh sửa code ứng dụng.
- **🎯 Ôn trọng tâm (Smart Review):** Gom tự động toàn bộ câu làm sai và câu đánh dấu ⭐ để ôn tập nước rút trước giờ thi.
- **⏱️ Chế độ Thi thử (Mock Exam):** Chọn đề ngẫu nhiên 30 hoặc 50 câu, đồng hồ đếm ngược, hỗ trợ copy-paste, đồng bộ thảo luận theo từng câu và tự động tính lại điểm khi cập nhật đáp án gốc.
- **📖 Bản dịch & Thẩm định đáp án:** Hiển thị rõ trạng thái đối chiếu (`MATCH` / `CONFLICT` / `AMBIGUOUS` / `UNVERIFIED`), dịch đủ cả câu dẫn lẫn 4 phương án A/B/C/D và cho phép phản biện với AI Mentor.
- **☁️ Đồng bộ Cloud cô lập theo tài khoản:** Đăng nhập Google qua Firebase Auth, gộp tiến độ an toàn (`Union Merge`) trong cùng tài khoản và bảo toàn thao tác reset câu hỏi bằng `resetTimestamps`.
- **🎨 Giao diện Dark Mode chuẩn WCAG AA:** Hệ Design Tokens (`:root`) đạt độ tương phản `>= 4.5:1`, tối ưu cho cả desktop, laptop màn hình nhỏ (`1280x760`) và điện thoại.

---

## 📂 Cấu trúc Repository

```text
.
├── index.html          # Khung ứng dụng web chính (tải dữ liệu động)
├── README.md           # Tài liệu giới thiệu & hướng dẫn nhanh
└── data/
    ├── catalog.json    # Danh mục các môn học đang kích hoạt
    └── det101c.json    # Kho câu hỏi chuẩn JSON (môn hiện tại)
```

---

## ➕ Cách thêm môn học mới

1. Đặt file dữ liệu JSON chuẩn của môn mới vào `data/<ma_mon>.json`.
2. Thêm một mục mới vào danh sách `subjects` trong `data/catalog.json` (khai báo `id`, `code`, `name`, `desc`, `icon`, `dataFile`, `questionCount`).
3. Chạy kiểm thử tự động (`py test_suite.py`) và đồng bộ bản offline (`py sync_all.py`) ở thư mục dự án cha trước khi push lên `main`.
