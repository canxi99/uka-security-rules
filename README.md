# Mẫu GitHub Public Repo cho UKA Security

1. Tạo một **Public Repository** trên GitHub (ví dụ `duongit/uka-rules`).
2. Upload toàn bộ file trong thư mục này lên nhánh `main` của repo (và thêm file ảnh cảnh báo của bạn vào `assets/warning.png`).
3. Mở **UKA Security Admin** -> tab **Cập nhật Online (GitHub)**:
   - Tích chọn **Bật tự động kiểm tra và đồng bộ từ GitHub Public Repo**.
   - Nhập ngắn gọn `ten-github-cua-ban/ten-repo` (ví dụ `duongit/uka-rules`).
   - Nhấn **Kiểm tra & Cập nhật ngay**.
4. Mỗi khi bạn muốn cập nhật từ khóa/web/ảnh/link mới trên GitHub:
   - Sửa các file trong `lists/*.txt` hoặc thay `assets/warning.png`.
   - Nếu muốn chuyển hướng sang một đường link web khi chặn, sửa trong `manifest.json`:
     ```json
     "blockAction": {
       "mode": "redirect",
       "redirectUrl": "https://trang-thong-bao-cua-ban.com"
     }
     ```
   - Tăng số `"version"` trong `manifest.json` thêm `+1` (ví dụ `1` -> `2`) rồi nhấn **Commit**. Tất cả máy tính sẽ tự tải về sau đúng chu kỳ đã cài.
