<br>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo/banner-dark.svg">
    <img src="logo/banner-light.svg" alt="onReMini" width="440">
  </picture>
</p>
<p align="center">
  <a href="https://star-history.com/#nguyenkieuthinh/onReMini&Date"><img src="https://img.shields.io/github/stars/nguyenkieuthinh/onReMini?style=for-the-badge&logo=github&logoColor=white&label=Star&labelColor=6322d6&color=9b6bff" alt="Stars"></a>
  <a href="https://github.com/nguyenkieuthinh/onReMini/releases/latest"><img src="https://img.shields.io/github/v/release/nguyenkieuthinh/onReMini?include_prereleases&style=for-the-badge&logo=android&logoColor=white&label=APK&labelColor=6322d6&color=9b6bff" alt="APK"></a>
</p>

<hr>

<p align="center">
  <img src="icons/1-android-11.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;<b>Android&nbsp;11+</b> &nbsp;&nbsp;&nbsp;
  <img src="icons/2-arm-x86.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;<b>ARM&nbsp;/&nbsp;x86</b> &nbsp;&nbsp;&nbsp;
  <img src="icons/3-50mb.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;<b>~23&nbsp;MB</b> &nbsp;&nbsp;&nbsp;
  <img src="icons/4-khong-can-root.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;<b>Không&nbsp;cần&nbsp;root</b>
</p>

<p align="center">
  <img src="icons/5-game-jar.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Game&nbsp;Java&nbsp;(.jar) &nbsp;&nbsp;&nbsp;
  <img src="icons/6-chay-nen.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Chạy&nbsp;nền &nbsp;&nbsp;&nbsp;
  <img src="icons/7-cua-so-mini.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Cửa&nbsp;sổ&nbsp;mini &nbsp;&nbsp;&nbsp;
  <img src="icons/8-the-thong-bao.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Thẻ&nbsp;thông&nbsp;báo &nbsp;&nbsp;&nbsp;
  <img src="icons/9-giu-ket-noi.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Giữ&nbsp;kết&nbsp;nối
</p>

<p align="center"><img src="icons/10-dang-phat-trien.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Đang&nbsp;phát&nbsp;triển &nbsp;&nbsp;&nbsp; Dựa trên <a href="https://github.com/nikita36078/J2ME-Loader">J2ME Loader</a> (Apache 2.0)</p>

<hr>

<p align="center">
  <img src="images/preview.webp" alt="Thẻ thông báo của onReMini" width="640"><br>
  <sub>Thẻ thông báo khi game chạy nền (hình minh họa)</sub>
</p>

## Giới thiệu

**onReMini** là ứng dụng chạy game và phần mềm Java (`.jar`) trên Android.

Thông thường, thoát ra màn hình chính là game Java dừng lại. Với onReMini, game **vẫn chạy tiếp**: thu nhỏ thành cửa sổ mini khi bạn mở ứng dụng khác, hoặc chạy nền khi tắt màn hình. Từ thẻ thông báo, bạn xem được thời gian đã chạy, tạm dừng hoặc thoát game.

Bạn tự chọn game được chạy nền bao lâu, có dùng cửa sổ mini hay không, và có chạy khi tắt màn hình hay không.

Ứng dụng đang được phát triển, tải bản beta ở mục [Releases](https://github.com/nguyenkieuthinh/onReMini/releases/latest). onReMini không kèm sẵn game, bạn dùng file `.jar` của mình.

## Hàm sử dụng

| Hàm | Lớp | Công dụng |
|---|---|---|
| `onResume()` | `MicroActivity` | Chạy game, khởi động dịch vụ nền |
| `onPause()` | `MicroActivity` | Thoát ra mà không dừng game |
| `createPictureInPictureParams()` | `MicroActivity` | Tạo cửa sổ mini |
| `setMidletPaused()` | `MicroActivity` | Tạm dừng, chạy tiếp game |
| `update()` | `KeepAliveService` | Giữ game sống, đếm thời gian chạy |
| `tick()` | `KeepAliveService` | Mỗi giây kiểm tra giới hạn giờ, màn hình, cài đặt |
| `createNotification()` | `KeepAliveService` | Tạo thẻ thông báo |
| `exit()` | `KeepAliveService` | Thoát game |
| `setPlaying()` | `SilentSound` | Phát âm thanh im lặng để máy không đóng băng game |

<br>

<p align="center">
  <sub><a href="LICENSE-MIT">MIT</a> or <a href="LICENSE-GPL-3.0">GPL-3.0</a> (logo)</sub>
</p>
