# In This Town — render trên mây (GitHub Actions)

Phim dọc 1080x1920 kiểu "Ở thị trấn này, ...": thị trấn khối 3D (Three.js),
giọng đọc tiếng Việt, phụ đề từng chữ, đoạn kết chọn A/B.
Mã nguồn gốc: harishram5900/in-this-town (MIT — xem `LICENSE`).

## Cách làm phim mới (trên điện thoại, qua GitHub)

1. Mở file `story.json` trên GitHub (nút bút chì — sửa ngay trên web).
   Mỗi dòng gồm `shot` (town, hero, folks, dog, boss, glow, choice) và `text`
   (lời dẫn). Giữ nguyên cấu trúc JSON.
2. Vào tab **Actions** → **Render In This Town** → **Run workflow**.
   Chọn phụ kiện (vương miện crown, mũ phớt tophat, kính shades, bóng balloon)
   và giọng đọc (nam NamMinh / nữ HoàiMy), bấm nút xanh.
3. Đợi vài phút, mở lần chạy mới nhất → mục **Artifacts** → tải
   `in-this-town-video` (trong đó có `in_this_town.mp4`).

Giọng mặc định trong `story.json`: `vi-VN-NamMinhNeural`.

## Chạy tay (máy tính)

```bash
pip install edge-tts   # cần Python 3.10+, Node 22+, FFmpeg
npx --yes hyperframes@0.9.49 browser ensure
python3 make.py story.json out   # kết quả: out/in_this_town.mp4
```
