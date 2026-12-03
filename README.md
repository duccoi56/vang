# XAU/USD & SJC Radar v2 (Web App Tích sản Vàng PWA)

Ứng dụng web phân tích, dự báo giá vàng đa khung (**D1 / W1**), biểu đồ **Nến Nhật (Candlestick)** kèm Mây Ichimoku 2 màu & Vùng Mua/Bán/Giá vốn, sổ tay giá vốn tách biệt **Nhẫn 9999 & SJC** (hỗ trợ Mua/Bán, sao lưu JSON/CSV), cảnh báo mốc giá, đèn tín hiệu tích sản (Góp cố định VNĐ & Góp trượt lạm phát) và **Kiểm thử Smart DCA vs DCA Đều 10 năm** — sẵn sàng cài đặt ra màn hình chính (PWA) trên iPhone, Android và máy tính.

## Điểm mới ở phiên bản v2

- **Chuẩn hóa thuật toán & toán học tài chính:**
  - Sửa lỗi chấm điểm MA khi giá bứt phá trên EMA50 & SMA200 trước Golden Cross; hợp nhất lõi chấm điểm giữa phân tích trực tiếp và Backtest.
  - Chuẩn hóa **ATR(14) theo Wilder's RMA**, phát hiện **Phân kỳ RSI theo Pivot đỉnh/đáy thực**, loại bỏ khoảng trống RSI 72–76 và đảm bảo vùng giá Mua/Bán/Cắt lỗ không bao giờ bị đảo ngược.
  - Sửa công thức sức mua thực tế DCA và bổ sung chế độ chuyển đổi nhanh **Góp cố định VNĐ/tháng** vs **Góp tăng theo lạm phát**.
  - Sổ tay giá vốn tách riêng tồn kho & lãi/lỗ của **Nhẫn 9999** và **Vàng miếng SJC**, hỗ trợ lệnh **Mua & Bán**, tự lưu mọi cấu hình vào trình duyệt (`localStorage`) và **Sao lưu/Khôi phục JSON, Xuất CSV**.
- **Giao diện PWA & Biểu đồ nâng cấp:**
  - Thanh điều hướng cạnh dưới (**Bottom Navigation Bar**) tối ưu cho điện thoại + nút **Sửa nhanh giá SJC/Nhẫn** ngay tại Tab 1.
  - Biểu đồ **Nến Nhật (OHLC)** / Đường giá, **Mây Ichimoku Xanh/Đỏ thực**, hiển thị trực tiếp **Vùng Mua/Chốt lời/Cắt lỗ & đường Giá vốn cá nhân**.
  - **Cảnh báo mốc giá** (XAU/USD, SJC, Nhẫn 9999) với thông báo trong ứng dụng & trình duyệt (Web Notification).
  - **Kiểm thử Smart DCA vs DCA Đều vs Mua & Giữ**, bổ sung Profit Factor, Lãi/Lỗ trung bình, thời gian giữ lệnh và dự phòng API `data-api.binance.vision`.
  - Vá toàn bộ lỗi hiển thị Light Mode, chống giật biểu đồ khi cập nhật 15 giây, và nâng cấp `sw.js` Network-First.

## Cách đưa lên GitHub Pages (miễn phí trong 2 phút)

1. Giải nén tệp `vang-radar-github-pwa-v2.zip`.
2. Tạo một repository mới (Public) trên GitHub (ví dụ: `vang-radar`) hoặc mở repository cũ của bạn.
3. Chọn **Add file → Upload files**, kéo thả toàn bộ các tệp bên trong thư mục (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon.svg`, `README.md`) lên và nhấn **Commit changes**.
4. Vào **Settings → Pages** → mục **Branch** chọn `main` và `/ (root)` → nhấn **Save**.
5. Đợi khoảng 1 phút, GitHub sẽ cấp đường dẫn dạng `https://<ten-tai-khoan>.github.io/vang-radar/`.

## Cách cài ra Màn hình chính điện thoại

- **iPhone / iPad (Safari):** Mở đường dẫn GitHub Pages bằng Safari → chạm nút **Chia sẻ (↑)** → chọn **Thêm vào MH chính (Add to Home Screen)** → nhấn **Thêm**.
- **Android / Máy tính (Chrome, Edge):** Bấm nút **Cài ứng dụng** ngay trong hộp thoại **Màn hình chính** của ứng dụng (hỗ trợ cài 1 chạm), hoặc mở menu **⋮** → chọn **Cài đặt ứng dụng**.
