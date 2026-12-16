# Block Puzzle (Bản Điện Thoại · Cắt Vô Hạn ∞)

Game xếp khối 3D đã được tối ưu giao diện điện thoại, hỗ trợ tiếng Việt và mở khóa **số lần cắt bằng kéo vô hạn (∞)**.

## Tính năng đã cập nhật
- **Cắt vô hạn (∞)**: Kéo cắt khả dụng ở mọi màn chơi (kể cả Màn 1), không giới hạn số lần cắt, có thể cắt tiếp các mảnh lớn hơn 1 ô.
- **Giao diện tối ưu cho điện thoại**: Thanh công cụ dưới vừa tầm ngón tay cái, nút bấm lớn ≥ 44px, hỗ trợ `100dvh` & safe-area cho tai thỏ/thanh điều hướng, hỗ trợ thêm vào Màn hình chính (PWA).
- **Hỗ trợ tiếng Việt** (tự động theo trình duyệt, hoặc đổi trong phần Ngôn ngữ).

## Cách đưa lên GitHub Pages để chơi trên điện thoại

1. Tạo một repository mới (Public) trên GitHub, ví dụ `block-puzzle`.
2. Mở terminal tại thư mục `d:\game\block-puzzle-main` và đẩy code lên:
   ```bash
   git remote add origin https://github.com/<TEN_GITHUB_CUA_BAN>/block-puzzle.git
   git push -u origin main
   ```
3. Trên GitHub, vào **Settings → Pages**:
   - Mục **Source**: chọn **GitHub Actions** (hoặc **Deploy from a branch** → chọn `main` và `/ (root)`).
4. Chờ khoảng 30 giây, mở link `https://<TEN_GITHUB_CUA_BAN>.github.io/block-puzzle/` trên điện thoại và chơi!
