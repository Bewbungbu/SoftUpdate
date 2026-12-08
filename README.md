<div align="center">
  <img src="docs/screenshots/logo.png" alt="SoftUpdate Logo" width="96" height="96" />
  <h1>SoftUpdate</h1>
  <p>
    <strong>Bộ công cụ quản lý, cập nhật phần mềm (Winget GUI), dọn dẹp, tinh chỉnh và sửa chữa toàn diện cho Windows 10 / 11</strong>
  </p>

  <p>
    <a href="https://github.com/Bewbungbu/SoftUpdate/releases">
      <img src="https://img.shields.io/badge/Version-v2.0.7-22c55e?style=for-the-badge" alt="Version v2.0.7" />
    </a>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10 / 11" />
    <img src="https://img.shields.io/badge/UI-PySide6%20(Qt6)-41CD52?style=for-the-badge&logo=qt&logoColor=white" alt="PySide6" />
    <a href="https://github.com/Bewbungbu/SoftUpdate/releases">
      <img src="https://img.shields.io/github/downloads/Bewbungbu/SoftUpdate/total?style=for-the-badge&color=3b82f6&label=Downloads" alt="GitHub Downloads" />
    </a>
  </p>

  <p>
    <a href="#giới-thiệu">Giới thiệu</a> •
    <a href="#tính-năng-chính">Tính năng chính</a> •
    <a href="#điểm-mới-ở-v207">Điểm mới v2.0.7</a> •
    <a href="#cài-đặt--sử-dụng">Cài đặt & Sử dụng</a> •
    <a href="#tùy-chỉnh--cấu-hình">Cấu hình</a> •
    <a href="#tác-giả">Tác giả</a>
  </p>
</div>

---

## Giới thiệu

**SoftUpdate** là ứng dụng tiện ích hệ thống tất-cả-trong-một (All-in-One) dành cho **Windows 10 & Windows 11**, được thiết kế gọn nhẹ, hiện đại với giao diện Tối/Sáng và hỗ trợ song ngữ **Tiếng Việt / Tiếng Anh**.

Thay vì phải cài nhiều phần mềm rời rạc hoặc gõ lệnh thủ công, SoftUpdate tích hợp trọn bộ **8 phân hệ cốt lõi** trong một cửa sổ duy nhất:

1. **Tổng quan (Dashboard)** — Theo dõi phần cứng & hiệu suất thời gian thực.
2. **Cập nhật phần mềm** — Quét & nâng cấp hàng loạt ứng dụng qua lõi `winget` của Microsoft.
3. **Gỡ cài đặt phần mềm** — Gỡ tiêu chuẩn & Gỡ tận gốc sạch tệp rác, Registry, dịch vụ thừa.
4. **Bloatware** — Gỡ bỏ & khôi phục ứng dụng UWP / Microsoft Store cài sẵn.
5. **Dọn dẹp hệ thống** — Bộ máy chuẩn `Winapp2.ini` phân tích chi tiết tệp & Registry trước khi xóa.
6. **Khởi động (Startup)** — Kiểm soát ứng dụng chạy cùng Windows kèm đo **CPU / RAM / Ổ đĩa / Mạng** thời gian thực & sắp xếp theo cột.
7. **Tinh chỉnh Windows** — 65 tinh chỉnh tối ưu hiệu năng, bảo mật, chơi game & giao diện Windows 10/11 (hỗ trợ sao lưu/khôi phục Snapshot HKCU).
8. **Sửa chữa Windows** — 12 công cụ chẩn đoán & khắc phục lỗi Windows một chạm.

![Giao diện Tổng quan SoftUpdate v2.0.7](docs/screenshots/01_dashboard.png)

---

## Điểm mới ở v2.0.7

- **Đo nhiệt độ & công suất CPU theo thời gian thực (tùy chọn PawnIO WHQL):**
  - Bổ sung tùy chọn **Hiển thị nhiệt độ & công suất CPU (PawnIO)** trong *Cài đặt* (mặc định tắt — khi tắt sẽ ẩn hoàn toàn để giữ ứng dụng gọn nhẹ).
  - Hỗ trợ tải và cài đặt tự động trình điều khiển mã nguồn mở **PawnIO** (ký số Microsoft WHQL) trực tiếp từ GitHub chính thức (kèm xác thực chữ ký số Authenticode) cùng module `IntelMSR` / `AMDFamily17` cho CPU Intel & AMD Ryzen.
  - Hiển thị nhiệt độ (`°C`) và công suất tiêu thụ (`W`) ngay trong vòng CPU trên Dashboard, đồng bộ trực quan với vòng GPU.
- **Tooltip thông số chi tiết phần cứng cho CPU & GPU (đồng bộ với RAM):**
  - Rê chuột vào tên **CPU** hiển thị Hãng sản xuất, Bộ xử lý, Nhân/Luồng, Xung nhịp cơ bản, Xung nhịp tối đa (khi bật PawnIO), Bộ nhớ đệm L2/L3 và Kiến trúc.
  - Rê chuột vào tên **GPU** hiển thị Hãng sản xuất, Loại iGPU/dGPU, VRAM, Phiên bản & ngày Driver, Giao tiếp PCIe & TDP, Xung tối đa GPU/VRAM và Độ phân giải màn hình (tự cập nhật khi chuyển đổi nhiều GPU).
- **Sửa lỗi nâng cấp bộ cài & cải thiện hộp thoại tải cập nhật:**
  - Bộ cài Windows tự động dọn sạch khóa Gỡ cài đặt cũ (`SoftUpdate_is1` từ `<= v2.0.5`) khi nâng cấp lên bản mới để không bị tách thành 2 mục trong Gỡ cài đặt (giữ nguyên toàn bộ cài đặt, Snapshot và tác vụ khởi động).
  - Đồng bộ giao diện Dark/Light và căn giữa số `%` trên cửa sổ tiến trình tải cập nhật OTA & PawnIO; khắc phục lỗi cửa sổ tiến trình còn đè lên hộp thoại thông báo hoàn tất.

---

### Điểm nổi bật từ v2.0.6

- **Tab Khởi động (Startup) giám sát tài nguyên thời gian thực chuẩn Task Manager:**
  - Hiển thị trực tiếp **CPU, RAM, Ổ đĩa, Mạng** của từng ứng dụng khởi động đang chạy và **tổng % tài nguyên** riêng của nhóm ứng dụng khởi động trên tiêu đề cột.
  - Hỗ trợ **lọc & sắp xếp tăng/giảm** ngay trên 4 cột tài nguyên (*Cao → Thấp*, *Thấp → Cao*, *Mặc định A-Z*).
- **Nâng cấp lớn cho Tab Tinh chỉnh Windows (65 tinh chỉnh):**
  - Bổ sung **sao lưu & khôi phục Snapshot cục bộ** (lưu trọn cả nhánh `HKCU` mà Windows System Restore không bao phủ) song song với System Restore Point.
  - Sửa và hoàn thiện nhiều tinh chỉnh hệ thống (`Tối ưu đồ họa DirectX`, `Copilot & Recall`, `Pause Updates 2036`, `Take Ownership`, `Power Plans` đa ngôn ngữ, dọn sạch Policy khi tắt để không để lại thông báo *"Được quản lý bởi tổ chức"*).
  - Nâng cấp **Tắt theo dõi từ NVIDIA** (hỗ trợ cả NVIDIA App mới mà không gây treo ứng dụng) và thêm mới **Tắt theo dõi từ AMD** (giữ nguyên Adrenalin UI, Crash Defender và FreeSync), kèm phân loại tooltip trạng thái `Không có sẵn` rõ ràng theo hãng.
- **Gia cố bảo mật, độ ổn định & bộ cài:**
  - Chặn duyệt/xóa qua symlink & NTFS Junction ở Dọn dẹp hệ thống & Gỡ tận gốc; chuẩn hóa quét/dọn Thùng rác qua Shell API; không đụng Event Log `Security`.
  - Siết bảo mật cập nhật OTA (xác thực đường dẫn repo, chuyển hướng HTTPS, SemVer và tải nguyên tử `.part`); khắc phục triệt để xung đột đa luồng và vòng đời thoát ứng dụng.
  - Nâng cấp bộ cài Windows x64: nhúng đầy đủ PE Version Info, `AppMutex` tự đóng bản chạy khay hệ thống khi nâng cấp/gỡ bỏ và dọn sạch tác vụ khởi động khi gỡ cài đặt.
  - Hoàn thiện hiển thị Light/Dark Mode, song ngữ VI/EN và bố cục thẻ tóm tắt Tab Dọn dẹp.

---

## Tính năng chính

### 1. Tổng quan hệ thống (Dashboard)
- Theo dõi trực quan **CPU** (tùy chọn hiển thị nhiệt độ & công suất `W` qua PawnIO WHQL), **RAM**, **GPU** (hỗ trợ chuyển đổi nhiều GPU, hiển thị nhiệt độ, công suất, VRAM), **Lưu lượng mạng** (Download / Upload / Ping) và **Ổ đĩa nội bộ** theo thời gian thực.
- Rê chuột vào nhãn tên **CPU, RAM, GPU** để xem tooltip thông số phần cứng chi tiết (Nhân/Luồng, Xung cơ bản & tối đa, Cache L2/L3, chuẩn DDR/MHz/Kênh RAM, Driver/PCIe/TDP/Xung tối đa GPU).
- Tự động tạm dừng luồng giám sát và giải phóng RAM khi ẩn xuống khay hệ thống hoặc chuyển sang tab khác.

---

### 2. Cập nhật phần mềm (Winget GUI)
- Quét nhanh và nâng cấp hàng loạt (**Cập nhật tất cả** / **Cập nhật đã chọn**) bằng lõi `winget` chính chủ của Microsoft.
- **Bảo vệ ứng dụng đang chạy:** Quét tiến trình đang mở (hỗ trợ cả ứng dụng Win32 lẫn gói MSIX `WindowsApps`) và cho phép chọn *Đóng & Cập nhật* (đóng êm trước, ép đóng khay sau), *Vẫn cập nhật* hoặc *Hủy*.
- **Hậu kiểm cài ngầm & Timeout thông minh:** Không cắt nhầm bộ cài dung lượng lớn đang tải, chờ bộ cài tách tiến trình hoàn tất và hiển thị lý do chi tiết qua tooltip nếu xảy ra lỗi.
- Hỗ trợ **Danh sách bỏ qua (Ignore List)** và **Lịch quét tự động** định kỳ (Hàng ngày / Hàng tuần / Hàng tháng).

![Tab Cập nhật phần mềm](docs/screenshots/02_software_updates.png)

---

### 3. Gỡ cài đặt phần mềm (Uninstaller)
- Quét đầy đủ phần mềm cài đặt trên hệ thống kèm biểu tượng gốc, nhà phát hành, dung lượng ước tính và ngày cài đặt; tìm kiếm nhanh hỗ trợ tiếng Việt không dấu.
- **Gỡ tiêu chuẩn** hoặc **Gỡ tận gốc (Force Uninstall):** Tự động dò và liệt kê chi tiết tệp/thư mục tàn dư, khóa Registry, dịch vụ nền và tác vụ định kỳ để người dùng kiểm tra trước khi xóa sạch.

![Tab Gỡ cài đặt phần mềm](docs/screenshots/03_uninstall.png)

---

### 4. Quản lý Bloatware (WinApps)
- Liệt kê các ứng dụng UWP / Microsoft Store cài sẵn với bộ lọc nhanh (**Tất cả** / **Ứng dụng Microsoft** / **Bên thứ ba**).
- Gắn nhãn phân loại và mức độ an toàn (**An toàn** / **Cảnh báo**) giúp tránh gỡ nhầm thành phần hệ thống lõi.
- Hỗ trợ **Khôi phục ứng dụng** mặc định đã gỡ khi cần thiết.

![Tab Bloatware](docs/screenshots/04_bloatware.png)

---

### 5. Dọn dẹp hệ thống (System Cleaner)
- Động cơ quét tương thích chuẩn **`Winapp2.ini`** với hàng trăm quy tắc dọn dẹp theo danh mục (Windows, Trình duyệt, Ứng dụng, Trò chơi, Đa phương tiện, Tiện ích...).
- Tìm kiếm nhanh danh mục, thao tác chọn mặc định an toàn, phân tích dung lượng có thể giải phóng và **xem chi tiết từng tệp / khóa Registry** trước khi quyết định xóa.

![Tab Dọn dẹp hệ thống](docs/screenshots/05_cleaner.png)

---

### 6. Quản lý Khởi động (Startup Manager)
- Tổng hợp toàn bộ mục khởi động cùng Windows từ **Registry (Hệ thống & Cá nhân)**, **Thư mục Startup**, **Ứng dụng Windows (MSIX)** và **Tác vụ lập lịch (Task Scheduler)**.
- Bật/tắt tức thì bằng công tắc gạt, xem rõ nhà phát triển, vị trí lưu và đường dẫn thực thi đầy đủ.

![Tab Khởi động](docs/screenshots/06_startup.png)

---

### 7. Tinh chỉnh Windows (65 tinh chỉnh)
- Chia làm 2 phân khu **Chung (21 mục)** và **Windows (44 mục, gồm các mục chuyên biệt Windows 10 / 11)** trên 10 nhóm: *Hệ thống, Ổ đĩa, Quyền riêng tư, Ứng dụng, Chơi game, Chế độ nguồn, Cập nhật Windows, Thanh tác vụ, Mở rộng, Tinh chỉnh nâng cao*.
- Phân cấp 3 mức rủi ro trực quan bằng chấm màu (🟢 **An toàn** · 🟠 **Tùy nhu cầu** · 🔴 **Cẩn trọng**) kèm tooltip mô tả chi tiết cho từng mục.
- Tích hợp sẵn **Sao lưu (System Restore + Snapshot HKCU/HKLM)**, **Khôi phục (Snapshot / System Restore)** và **Mặc định (Đặt lại chuẩn gốc Windows 10/11)**.

![Tab Tinh chỉnh Windows](docs/screenshots/07_tweaks.png)

---

### 8. Sửa chữa Windows (12 công cụ một chạm)
Tích hợp 12 tác vụ xử lý các sự cố Windows thường gặp kèm khung **Nhật ký thực thi** trực tiếp:

| # | Công cụ sửa chữa | Công dụng chính |
| :-: | :--- | :--- |
| 1 | **Quét DISM & SFC** | Kiểm tra và phục hồi tệp hệ thống & ảnh đĩa Windows bị hỏng |
| 2 | **Sửa lỗi đăng nhập profile (`.bak`)** | Khắc phục lỗi *We can't sign in to your account* do profile bị kẹt `.bak` |
| 3 | **Sửa lỗi truy cập SMB Guest** | Kích hoạt chia sẻ file LAN/NAS không cần mật khẩu *(dùng trên mạng nội bộ tin cậy)* |
| 4 | **Sửa lỗi Icon/Thumbnail** | Xóa bộ nhớ đệm icon & ảnh thu nhỏ bị trắng hoặc hiển thị sai |
| 5 | **Sửa lỗi màn hình xanh `NETIO.SYS`** | Đặt lại cấu hình mạng khắc phục xung đột driver gây BSOD |
| 6 | **Tắt BitLocker (Giải mã toàn bộ ổ)** | Ngừng mã hóa và giải mã tất cả phân vùng nội bộ kèm tiến độ `%` |
| 7 | **Sửa lỗi xem trước File** | Kích hoạt lại Thumbnail & Preview Pane trong File Explorer |
| 8 | **Sửa lỗi Thanh tìm kiếm** | Khởi động lại `SearchUI` và xây dựng lại chỉ mục Windows Search |
| 9 | **Sửa lỗi Font chữ & ClearType** | Xóa Font Cache và khôi phục thiết lập làm mịn chữ ClearType chuẩn |
| 10 | **Sửa lỗi Windows Update** | Reset các dịch vụ & thư mục bộ nhớ đệm cập nhật Windows |
| 11 | **Sửa lỗi Mạng (IP/DNS/Winsock)** | Làm mới địa chỉ IP, xóa DNS Cache và khôi phục Winsock |
| 12 | **Sửa lỗi Windows Store** | Xóa cache Microsoft Store (`wsreset`) và đăng ký lại gói Store |

![Tab Sửa chữa Windows](docs/screenshots/08_repair.png)

---

## Yêu cầu hệ thống

- **Hệ điều hành:** Windows 10 (64-bit) hoặc Windows 11 (64-bit).
- **Quyền thực thi:** Quyền Quản trị viên (**Administrator / UAC**) để thực hiện các tác vụ cập nhật, gỡ phần mềm, tinh chỉnh Registry/Dịch vụ và sửa chữa hệ thống.
- **Microsoft Winget (App Installer):** Cài sẵn trên Windows 11 và hầu hết bản Windows 10 hiện đại (cần cho tab *Cập nhật phần mềm*).

---

## Cài đặt & Sử dụng

### Cách 1: Cài đặt nhanh bằng bộ cài (Khuyên dùng)
1. Truy cập mục **[Releases](https://github.com/Bewbungbu/SoftUpdate/releases/latest)** và tải tệp **`SoftUpdate_Setup_v2.0.7.exe`**.
2. Chạy trình cài đặt và làm theo hướng dẫn trên màn hình.
3. Mở **SoftUpdate** từ Desktop hoặc Start Menu (xác nhận UAC khi được hỏi).

### Cách 2: Cập nhật tự động (OTA) từ phiên bản cũ
- **Tự động thông báo:** SoftUpdate tự kiểm tra phiên bản mới trên GitHub ngay sau khi khởi động và định kỳ mỗi **30 phút** (kể cả khi chạy ngầm dưới khay hệ thống). Khi có bản mới, ứng dụng sẽ tự hiển thị hộp thoại thông báo kèm chi tiết thay đổi để bạn bấm **Tải và Cập nhật** ngay.
- **Kiểm tra thủ công bất cứ lúc nào:** Mở **Cài đặt** (biểu tượng bánh răng góc dưới bên trái) → bấm **Cập nhật** trong mục *Thông tin phần mềm* (hữu ích khi trước đó bạn chọn *Để sau*).
- Khi xác nhận nâng cấp, SoftUpdate tự động tải bộ cài từ GitHub, **xác thực mã băm SHA-256** và khởi chạy cài đặt an toàn.

---

## Tùy chỉnh & Cấu hình

Ở góc dưới thanh điều hướng bên trái có 3 nút điều khiển nhanh:
- **Chuyển giao diện (`🌙` / `☀️` / `💻`):** Chuyển đổi tức thì giữa **Tối (Dark)**, **Sáng (Light)** và **Theo hệ thống (System)**.
- **Đổi ngôn ngữ (`VI` / `EN`):** Chuyển đổi song ngữ **Tiếng Việt ↔ Tiếng Anh** toàn bộ ứng dụng không cần khởi động lại.
- **Cài đặt (`⚙`):**
  - Bật/tắt **Khởi động cùng Windows** (qua Task Scheduler, chạy ngầm không bật UAC lặp lại).
  - Bật/tắt **Thu gọn xuống khay hệ thống (System Tray)**.
  - Thiết lập **Lịch quét tự động** (*Hàng ngày* / *Hàng tuần* / *Hàng tháng* / *Tắt*).
  - Bật/tắt **Hiển thị nhiệt độ & công suất CPU (PawnIO)** (tùy chọn cài driver WHQL chính thức để đo `°C`, `W` và xung Turbo tối đa của CPU).
  - Kiểm tra **Cập nhật ứng dụng (OTA)** trực tiếp từ GitHub.

> [!TIP]
> Nhấn tổ hợp phím **`Ctrl + Shift + L`** bất cứ lúc nào để mở cửa sổ **Nhật ký hoạt động (Logs)** phục vụ kiểm tra chi tiết quá trình cập nhật, dọn dẹp hoặc sửa lỗi.

![Giao diện Sáng và Hộp thoại Cài đặt hệ thống](docs/screenshots/09_settings_light.png)

---

## Tác giả

Phát triển và duy trì bởi **[Bewbungbu](https://www.facebook.com/dangpham0695)**.

- **GitHub:** [https://github.com/Bewbungbu/SoftUpdate](https://github.com/Bewbungbu/SoftUpdate)
- **Facebook:** [https://www.facebook.com/dangpham0695](https://www.facebook.com/dangpham0695)
- **Báo lỗi & Góp ý tính năng:** [GitHub Issues](https://github.com/Bewbungbu/SoftUpdate/issues)

---

<div align="center">
  <sub>Nếu thấy <strong>SoftUpdate</strong> hữu ích, hãy tặng dự án một ⭐ <strong>Star</strong> trên GitHub nhé!</sub>
</div>
