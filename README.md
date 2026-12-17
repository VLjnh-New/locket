# Locket Assets (`VLjnh-New/locket`)

Kho chứa toàn bộ ảnh tĩnh (khung Photobooth, icon bảng chọn, widget, sticker) tách riêng khỏi repo mã nguồn `ProjectMemoria` để giữ src gọn nhẹ.

## Cấu trúc

- `frames/` — 40 ảnh PNG khung viền & Photobooth
- `icons/` — 40 icon 160x160 cho bảng chọn filter
- `widget/` — ảnh widget & khung hằng ngày (`daily/`)
- `stickers/` — sticker dự phòng cho AI filter (`stk_*`)
- `assets-manifest.json` — danh sách path, dung lượng và SHA-256

## Dùng với ProjectMemoria

Đặt trong `ProjectMemoria/dns-mitm/.env`:
```env
ASSETS_REPO=VLjnh-New/locket
```
Server và lệnh `npm run build` / `npm test` sẽ tự tải ảnh về qua jsDelivr / GitHub raw.

