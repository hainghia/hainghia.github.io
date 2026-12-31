# AGENTS.md — `projects/hainghia.github.io/command`

## Export CV PDF

- `just resume-pdf` xuất riêng bản EN từ `src/resume/index.html` bằng Python API của WeasyPrint 68.0; không cần trình duyệt, Playwright hoặc server HTTP.
- Mặc định ghi `exports/resume/hainghia-cv-en.pdf` dưới project, bị gitignore; có thể truyền đường dẫn PDF khác. Đường dẫn tương đối tính từ project kể cả khi gọi wrapper ở root monorepo.
- Tham số thứ hai là file HTML dùng thay CV mặc định: `just resume-pdf <file.pdf> <file.html>`. Bản CV không muốn công khai thì đặt ngoài `src/`, vì mdBook đưa mọi file trong đó lên trang web.
- Giữ CSS bản in của HTML, bổ sung khổ A4. Nút print và chuyển ngôn ngữ được ẩn qua `.no-print`.
- CSS riêng cho PDF dùng cỡ chữ 10pt và block thay các flex column lồng nhau để tránh layout quá chậm trong WeasyPrint. Phần đầu giữ sidebar 1/3 và summary 2/3 bằng float + margin; phần kinh nghiệm trở lại toàn chiều rộng. Không sửa HTML website.
- Lưới hai cột của mục 04 dùng `minmax(0, 1fr)` trong CSS riêng cho PDF. Với `1fr`, WeasyPrint giãn cột theo thẻ `span 2` nên cột phải tràn khổ giấy và mất chữ. Test chỉ đọc văn bản nên không bắt được lỗi này: sau khi sửa bố cục phải mở PDF xem trang cuối.
- Khi export, URL ảnh `https://hainghia.github.io/images/` (kể cả dấu slash kép) được ánh xạ về `src/images/` có sẵn; HTML nguồn không bị sửa, quá trình render không tải ảnh qua mạng.
- `uv` tải dependency vào môi trường tách biệt qua `--no-project --with`, không sửa manifest/lock cũ của project. Máy cần Pango và font hệ thống; Ubuntu dùng `libpango-1.0-0`, `libpangoft2-1.0-0`; macOS dùng `brew install pango`.
- Nguồn cài đặt: https://doc.courtbouillon.org/weasyprint/v68.0/first_steps.html

> **Vai trò:** _(chưa mô tả — điền tay/AI; vùng này sync-safe)_

<!-- TREE:AUTO:BEGIN -->
- **Loại:** Just automation
- **Recipe (1):** `resume-pdf` — Xuất CV EN PDF
- **Thư mục con:** common, github, mdbook
- **File:** export_resume.py
- **Bối cảnh:** [`projects/hainghia.github.io/AGENTS.md`](../AGENTS.md)
<!-- TREE:AUTO:END -->
