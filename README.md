# FoodRescue Web

Trang giới thiệu: [FoodRescue](https://baon5824.github.io/foodrescue/). Liên kết tới mục Android: [Ứng dụng FoodRescue](https://baon5824.github.io/foodrescue/#tai-ung-dung).

Khi chuyển sang tên miền riêng, cập nhật các URL tuyệt đối trong `dist/index.html` (canonical, og:url, og:image) và hai liên kết trên.

Website giới thiệu FoodRescue bằng tiếng Việt, dùng HTML, CSS và JavaScript. Trang dùng ảnh chụp ứng dụng thật và ảnh sinh viên đã ghép giao diện FoodRescue lên ba điện thoại. Thông tin APK và loại bản dựng được khai báo trong `dist/release.json`.

## Chạy trên máy

Cần Node.js 20 trở lên. Không cần cài thư viện.

```sh
npm run dev
```

Mở `http://127.0.0.1:4173`. Mã nguồn tĩnh nằm trong `dist/`. Chạy `npm run check` để kiểm tra tài nguyên, anchor, hộp thoại, metadata APK và cú pháp JavaScript.

## Deploy từ GitHub

GitHub Pages xuất bản từ thư mục gốc của nhánh `main` trong [repo triển khai công khai](https://github.com/Baon5824/foodrescue). Sau khi chạy `npm run check`, đồng bộ các tệp website dùng trong `dist/` vào repo đó, giữ `.nojekyll`, rồi push lên `main`. Khi phát hành Android, đồng bộ cả `release.json`.

Repo có cấu hình cho Vercel và Netlify. Import repository trên dịch vụ bạn chọn, giữ thư mục gốc của repo, dùng lệnh build `npm run build` và thư mục xuất bản `dist`. Website không cần biến môi trường hoặc database.

`vercel.json` và `netlify.toml` đã khai báo thư mục xuất bản. GitHub Actions chạy kiểm tra khi push hoặc tạo pull request. Workflow này kiểm tra mã nguồn; nó không tự đăng ký tài khoản hosting hoặc bật một deployment.

Có thể triển khai bằng dịch vụ lưu trữ tĩnh khác bằng cách xuất bản nội dung `dist/`. File `.openai/hosting.json` giữ định danh bản Sites riêng của dự án, không chứa khóa truy cập.

## Đưa APK lên website

1. Chuẩn bị APK phát hành và kiểm tra trên thiết bị Android thực tế. Kiểm tra API của app truy cập được bên ngoài máy phát triển.
2. Upload APK lên nơi cung cấp URL HTTPS tải trực tiếp mà người dùng có thể truy cập. GitHub Release của repository private yêu cầu đăng nhập; không dùng link đó làm bản tải công khai.
3. Cập nhật `dist/release.json`: đặt `available` thành `true`, điền `version`, `apkUrl`, `size` và `minAndroid` theo đúng bản phát hành. Các trường `publishedAt` và `sha256` dành cho ghi nhận bản phát hành.
4. Chạy `npm run check`, push và deploy lại.

Khi metadata hợp lệ, nút “Tải APK cho Android” dẫn tới tệp đã khai báo. Đặt `channel` thành `debug` cho bản thử nghiệm. Nếu metadata chưa có hoặc không tải được, liên kết mặc định mở danh sách phiên bản trên GitHub Releases. Không đưa khóa ký, mật khẩu hoặc cấu hình môi trường bí mật vào repo.

APK được loại khỏi Git bằng `.gitignore`. Nếu muốn phục vụ APK cùng website, đặt trong `dist/downloads/` và chủ động điều chỉnh quy tắc ignore, giới hạn file của hosting và quy trình upload. URL trong metadata dùng dạng `./downloads/foodrescue.apk`.

## Giao diện và nội dung

- `dist/index.html`: nội dung và các phần trên trang.
- `dist/styles.css`: màu sắc, bố cục responsive, chuyển động và chế độ giảm chuyển động.
- `dist/app.js`: menu mobile, ba bước hướng dẫn, FAQ, dialog và trạng thái APK.
- `dist/assets/`: tài nguyên ảnh và biểu tượng.
- `docs/image-edit.md`: nguồn ảnh và prompt ghép màn hình.

Trang hỗ trợ bàn phím, focus rõ ràng, Escape để đóng dialog, điều hướng tab hướng dẫn bằng phím mũi tên và `prefers-reduced-motion`. Ảnh sinh viên có chú thích là ảnh ghép minh họa. Các cửa hàng, giá và số hộp trong ảnh chụp app là dữ liệu minh họa, không phải danh sách cửa hàng đang hoạt động.

Google Fonts cung cấp phông Be Vietnam Pro; khi không tải được, trang dùng Arial. Website không có công cụ analytics, quảng cáo hoặc biểu mẫu thu thập dữ liệu.

## Kiểm tra đã thực hiện

- `npm run check`: kiểm tra liên kết nội bộ, tài nguyên, ID, dialog, metadata APK và cú pháp JavaScript.
- Trình duyệt: giao diện desktop 1440 px và mobile 390 px; ảnh tải đầy đủ, không tràn ngang ở kích thước đã kiểm tra.
- Tương tác: chọn bước và đổi ảnh app, phím mũi tên, menu mobile, dialog APK/hướng dẫn cài đặt, Escape, FAQ chỉ mở một câu.
- Không thấy lỗi JavaScript trong console khi thực hiện các thao tác trên.

APK và giao dịch trong ứng dụng không nằm trong phạm vi kiểm tra website này.
