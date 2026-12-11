# TAKI VIDEO PLAYER — bản cài đặt

Trình phát video chạy trên máy cho Windows, macOS và Linux: phụ đề tiếng Việt, xem tiếp đúng chỗ đang dừng, chế độ học tập để tìm lời thoại và ghi chú ngay trên video. Không cần tài khoản, không quảng cáo, không gọi mạng khi mở và phát tệp.

![Trình phát với chế độ học tập](anh/03-trinh-phat-chinh.jpg)

## ⬇️ Tải về

**[Tải bản mới nhất](https://github.com/TakiAcademy-AI/taki-video-player-releases/releases/latest)**, rồi chọn tệp ở mục **Assets**:

| Máy | Tệp |
|---|---|
| Windows 10/11 (64-bit) | `TAKI-VIDEO-PLAYER-Setup-<phiên bản>-x64.exe` |
| macOS, máy chip Apple (M1–M4) | `TAKI-VIDEO-PLAYER-<phiên bản>-mac-arm64.dmg` |
| macOS, máy Intel | `TAKI-VIDEO-PLAYER-<phiên bản>-mac-x64.dmg` |
| Ubuntu, Debian, Linux Mint | `taki-video-player_<phiên bản>_amd64.deb` |
| Các bản Linux khác | `TAKI-VIDEO-PLAYER-<phiên bản>-x86_64.AppImage` |

Không biết máy Mac dùng chip gì: menu Apple → **About This Mac**, dòng **Chip** ghi "Apple M…" thì tải bản arm64, ghi "Intel" thì tải bản x64.

## Ảnh chụp ứng dụng

| | |
|---|---|
| [![Trang đầu](anh/01-trang-dau.jpg)](anh/01-trang-dau.jpg) **Trang đầu**: mở video, thư mục, video mẫu | [![Mở thư mục khoá học](anh/02-mo-thu-muc-hang-doi.jpg)](anh/02-mo-thu-muc-hang-doi.jpg) **Mở cả thư mục khoá học**, tự sắp theo số bài |
| [![Tua có ảnh xem trước](anh/04-tua-xem-truoc.jpg)](anh/04-tua-xem-truoc.jpg) **Tua có ảnh xem trước** và tên chương | [![Phụ đề](anh/06-chon-phu-de-va-dong-bo.jpg)](anh/06-chon-phu-de-va-dong-bo.jpg) **Phụ đề**: nhúng hoặc tệp rời, chỉnh lệch giờ, song ngữ |
| [![Sửa lỗi dấu tiếng Việt](anh/07-bang-ma-tieng-viet.jpg)](anh/07-bang-ma-tieng-viet.jpg) **Sửa lỗi dấu tiếng Việt** trong phụ đề | [![Tìm lời thoại](anh/11-hoc-tap-tim-loi-thoai.jpg)](anh/11-hoc-tap-tim-loi-thoai.jpg) **Tìm lời thoại** rồi nhảy đúng câu |
| [![Ghi chú, bookmark, lặp A–B](anh/12-ghi-chu-bookmark-ab.jpg)](anh/12-ghi-chu-bookmark-ab.jpg) **Ghi chú, bookmark, lặp đoạn A–B** | [![Xem tiếp](anh/17-xem-tiep.jpg)](anh/17-xem-tiep.jpg) **Xem tiếp** đúng chỗ đang dừng |
| [![Giao diện sáng](anh/33-giao-dien-sang.jpg)](anh/33-giao-dien-sang.jpg) **Giao diện sáng** | |

## Cài đặt trên Windows

1. Mở tệp `.exe` vừa tải. Không cần quyền quản trị.
2. Bộ cài chưa ký số nên Windows hiện "Windows protected your PC": bấm **More info** rồi **Run anyway**.
3. Làm theo các bước của trình cài (giao diện tiếng Việt). Bước cuối có thể chọn mở ứng dụng ngay.

Muốn đặt làm trình phát mặc định: **Settings → Apps → Default apps → TAKI VIDEO PLAYER**. Ứng dụng không tự giành quyền trình phát mặc định.

Gỡ cài đặt: **Settings → Apps → Installed apps → TAKI VIDEO PLAYER → Uninstall**. Mặc định giữ lại lịch sử, ghi chú và cài đặt. Video của bạn không bao giờ bị xoá.

## Cài đặt trên macOS

Bản macOS chưa được Apple ký nên cần mở khoá một lần trong Terminal.

1. Mở tệp `.dmg` vừa tải, kéo **TAKI VIDEO PLAYER** vào thư mục **Applications** trong cửa sổ hiện ra, rồi đẩy đĩa ra (Eject).
2. Mở **Terminal** (bấm `⌘ Space`, gõ "Terminal"), chạy lệnh:

```bash
xattr -cr "/Applications/TAKI VIDEO PLAYER.app"
```

3. Mở ứng dụng từ Launchpad hoặc thư mục Applications. Nếu macOS vẫn chặn: vào **System Settings → Privacy & Security**, kéo xuống, bấm **Open Anyway**.

Gặp thông báo "TAKI VIDEO PLAYER is damaged and can't be opened" hay "Apple could not verify…" là do chưa chạy bước 2, không phải tệp bị hỏng.

## Cài đặt trên Linux

- Ubuntu, Debian, Linux Mint: `sudo apt install ./taki-video-player_<phiên bản>_amd64.deb`
- Bản Linux khác: cho phép chạy tệp AppImage (`chmod +x TAKI-VIDEO-PLAYER-*.AppImage`) rồi mở nó.
- Ubuntu không cài sẵn ffmpeg. Muốn xem chương video, chọn phụ đề nhúng và track âm thanh trong tệp MKV/MP4, cài thêm rồi mở lại ứng dụng: `sudo apt install ffmpeg`. Thiếu ffmpeg thì ứng dụng vẫn phát video và báo rõ phần nào cần ffmpeg.

## Tuỳ chọn: ffmpeg

Không có ffmpeg ứng dụng vẫn phát video bình thường. Cài thêm ffmpeg thì có chương video, chọn được track âm thanh và phụ đề nhúng, xem được thông tin kỹ thuật của tệp. Trên Ubuntu, Debian: `sudo apt install ffmpeg`. Trên Windows: `winget install Gyan.FFmpeg`. Trên Mac: `brew install ffmpeg`, rồi mở ứng dụng bằng lệnh `open -a "TAKI VIDEO PLAYER"` để ứng dụng tìm thấy ffmpeg.

## Kiểm tra tệp tải về

Mỗi bản phát hành kèm tệp `SHA256SUMS.txt`. Trên Windows, mở PowerShell ở thư mục chứa tệp vừa tải rồi chạy:

```powershell
Get-FileHash .\TAKI-VIDEO-PLAYER-Setup-1.1.1-x64.exe -Algorithm SHA256
```

Trên macOS, Linux: `shasum -a 256 <tên tệp>`. Kết quả phải trùng với dòng tương ứng trong `SHA256SUMS.txt`.

## Thành phần bên thứ ba

Ứng dụng dựng trên Electron, dùng phông Noto Sans (SIL OFL) và bộ icon Lucide (ISC).
