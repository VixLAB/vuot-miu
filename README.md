# 🐾 Vuốt Miu

Web app tạo hiệu ứng lông chó mèo trên ảnh: tải ảnh lên, tô vùng, lông mọc ra, rồi vuốt lông bằng chuột hoặc ngón tay.
Toàn bộ nằm trong một file `index.html` (HTML + WebGL2), không cần server hay thư viện ngoài, ảnh không rời khỏi máy người dùng.

## Cách dùng
1. Bấm **📷 Tải ảnh lên** (hoặc kéo thả, hoặc Ctrl+V dán ảnh).
2. **🖌️ Tô vùng** lên thân con vật. Thả chuột ra là lông mọc. Dùng **🧽 Xóa** để bỏ phần tô lấn ra nền.
   **🛡️ Né mắt mũi**: chỉnh cỡ cọ cho vòng tròn vừa bao quanh mắt (hoặc mũi), rồi bấm 1 lần vào giữa. App tự tìm vùng cùng màu và chừa ra, lông không mọc vào đó kể cả khi tô đè. Kéo chuột để tô thêm vùng né bằng tay.
3. **📐 Chiều sâu** (tuỳ chọn): kéo mũi tên từ chỗ gần máy ảnh đến chỗ xa. Lông, độ to sợi và bàn tay vuốt to dần về phía gần, nhỏ dần về phía xa. Chỉnh mức bằng thanh **Phối cảnh gần/xa**, bấm 1 cái để bỏ.
4. Chỉnh độ dài, mật độ, độ to sợi, hướng lông, độ rối, độ xoăn, độ bóng.
5. Chọn **✋ Vuốt**, giữ chuột rồi kéo để vuốt lông. Thả ra, lông bật lại. Vuốt ngược chiều để lông dựng lên.
6. **⬇️ Lưu ảnh PNG** để tải ảnh về.

Phím tắt: `B` tô, `E` xóa, `N` né mắt mũi, `D` chiều sâu, `P` vuốt, `Ctrl+Z` hoàn tác.

## Đưa lên GitHub Pages (không cần cài gì)
1. Vào https://github.com/new, đặt tên repo, ví dụ `vuot-miu`, chọn **Public**, bấm **Create repository**.
2. Trong repo mới, bấm **uploading an existing file**, kéo `index.html` (và `README.md`) vào, bấm **Commit changes**.
3. Vào **Settings → Pages**. Ở **Source** chọn **Deploy from a branch**, branch **main**, thư mục **/(root)**, bấm **Save**.
4. Đợi 1–2 phút, app chạy ở `https://<tên-tài-khoản>.github.io/vuot-miu/`.

## Ghi chú kỹ thuật
- Mỗi sợi lông là một dải tam giác vẽ bằng WebGL2 instancing (tối đa 240.000 sợi), màu lấy từ ảnh tại chân lông.
- Vuốt lông được mô phỏng bằng một lưới lò xo có giảm chấn: lông bị tay đè thì nằm rạp theo hướng kéo, thả ra thì bật lại và hơi nảy.
- Ảnh lớn được thu nhỏ về tối đa 1600 px cạnh dài.
- Cần trình duyệt hỗ trợ WebGL2: Chrome, Edge, Firefox, Safari 15+.
