# 🎵 Nhật Ký Âm Nhạc Gia Đình

Dự án tự động sáng tác ca khúc gia đình mỗi ngày lúc **07:00 sáng (giờ Việt Nam)** bằng **GitHub Actions** và **Gemini API**, lưu trữ bài hát dưới dạng `.json` và `.md`, hiển thị qua **GitHub Pages** và gửi thông báo qua **Telegram**.

## Cấu trúc thư mục
- `.github/workflows/daily_song.yml`: Lịch chạy tự động hằng ngày và đẩy bài hát mới lên repository.
- `scripts/generate_song.py`: Tạo nội dung bài hát theo cấu trúc chuẩn, cập nhật `songs/index.json` và gửi tin nhắn Telegram.
- `index.html`: Giao diện web xem bài hát trên điện thoại/máy tính, hỗ trợ tìm kiếm, nghe đọc lời, sao chép prompt và tải file `.md`.
- `songs/`: Lưu trữ các bài hát theo từng ngày.

## Cấu hình GitHub Secrets
1. `GEMINI_API_KEY` (bắt buộc)
2. `TELEGRAM_BOT_TOKEN` (tùy chọn)
3. `TELEGRAM_CHAT_ID` (tùy chọn)
