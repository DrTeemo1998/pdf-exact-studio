# Hướng dẫn triển khai cho Muse (GitHub Pages)

## Mục tiêu
Đẩy toàn bộ thư mục dự án này lên một repository GitHub mới (hoặc repo cá nhân), bật **GitHub Pages** và gửi lại link web sử dụng trực tiếp cho người dùng.

## Danh sách file cần đẩy lên nhánh `main` (thư mục gốc `/`)
- `index.html`
- `manifest.json`
- `.nojekyll`
- `README.md`

## Các bước thực hiện đề xuất cho Muse
1. Tạo repository GitHub (ví dụ: `pdf-exact-studio`, có thể để Public để dùng GitHub Pages miễn phí).
2. Khởi tạo git và đẩy toàn bộ file lên nhánh `main`:
   ```bash
   git init
   git branch -M main
   git add index.html manifest.json .nojekyll README.md
   git commit -m "Deploy PDF Exact Studio (PDF to Word & Excel)"
   git remote add origin https://github.com/<GITHUB_USERNAME>/pdf-exact-studio.git
   git push -u origin main
   ```
3. Bật GitHub Pages trong **Settings → Pages**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `/ (root)`
4. Chờ 1–2 phút để GitHub Pages build xong và gửi link truy cập cho người dùng:
   `https://<GITHUB_USERNAME>.github.io/pdf-exact-studio/`
