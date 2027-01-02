<p align="center"><img src="docs/hero.png" alt="Constellation, thanh ứng dụng sống động cho Windows"></p>

<p align="center"><a href="README.md">English</a> · <b>Tiếng Việt</b></p>

# Constellation

Thanh ứng dụng sống động cho Windows 10 và 11. Constellation thay cho taskbar Windows, hoặc nằm cạnh nó: nền kính với ánh sáng chuyển động, cửa sổ gom theo ứng dụng, và một người bạn nhỏ sống ngay trên thanh, đủ cả 12 con giáp.

<p align="center"><img src="docs/ho-nay.gif" alt="Hổ Này đang đi" width="232"> <img src="docs/chuot-mit.gif" alt="Chuột Mít đang đi" width="232"><br><img src="docs/friends.gif" alt="Mười hai nhân vật" width="720"></p>

## Có gì

- **Ứng dụng theo cụm.** Trình duyệt kèm hồ sơ, ứng dụng hằng ngày, liên lạc và AI. Kéo để sắp xếp, chuột phải có đủ lệnh như taskbar Windows, rê chuột để xem trước cửa sổ.
- **Nhạc và video trong tầm tay.** Rê chuột vào cột phần cứng để xem bài đang phát trên YouTube trong trình duyệt hay Spotify, lùi, tạm dừng hoặc chuyển bài.
- **Nhìn là biết.** Số tin chưa đọc, tiến độ tải, CPU, RAM, GPU kèm nhiệt độ, mạng, âm thanh, pin, và ứng dụng nào đang dùng micro.
- **Hạn mức AI.** Vòng tròn cho biết gói ChatGPT/Codex, Claude hay Antigravity còn bao nhiêu. Xem [docs/limits.md](docs/limits.md).
- **Bạn nhỏ có tính cách riêng.** Hổ Này thích lăn lộn. Chuột Mít nhát và mê phô mai. Trâu Mầm điềm đạm, quẩy lúa. Mèo Mơ rình con trỏ chuột. Rồng Mây cưỡi mây, phun lửa. Rắn Sim cầm kính lúp soi manh mối. Ngựa Gió nhảy rào. Dê Bông thấy gì chồng lên là leo. Khỉ Bắp đu cửa sổ. Gà Nắng gáy và rung chuông báo giờ. Cún Đốm đuổi bóng. Heo Bơ ăn, lăn và ngủ trên quả bơ. Chọn một bạn, hoặc để nhân vật theo con giáp của năm. Chọn được cách gọi là anh hay chị. Bạn nào cũng báo tin nhắn mới và nhấc lên được bằng chuột. Bấm vào để nói chuyện với trợ lý bạn chọn trên Chrome: Claude Duet, hoặc trợ lý cá nhân của bạn trong ChatGPT (dots).
- **Nhiều màn hình.** Tự nhận các màn hình đang cắm, vẽ thành sơ đồ trong Cài đặt; chọn riêng cạnh dưới mỗi màn hiện gì.
- **Hai thứ tiếng,** Việt và Anh, có giao diện sáng và tối.

## Cài đặt

1. Tải `Constellation-Setup.exe` ở mục [Releases](https://github.com/dvhii/Constellation-Windows-Taskbar/releases/latest).
2. Mở tệp và bấm **Cài đặt**. Không cần quyền quản trị.

Bộ cài chưa có chứng chỉ ký số trả phí nên Windows có thể báo *“Windows protected your PC”*. Nếu tin nơi gửi tệp, chọn **More info → Run anyway**.

Để gỡ: **Settings → Apps → Installed apps → Constellation → Uninstall** của Windows.

**Ctrl+Alt+B** hiện lại taskbar Windows bất cứ lúc nào. Nếu Constellation dừng đột ngột, taskbar Windows tự trở lại.

## Quyền riêng tư

Constellation không có tài khoản, không quảng cáo, không thu thập dữ liệu và không tự kết nối mạng. Để vẽ thanh, ứng dụng đọc ngay trên máy: tiêu đề cửa sổ, số thông báo, ứng dụng nào đang dùng micro, bài hát hay video đang phát (chỉ khi mở thẻ phần cứng), và nếu máy có Claude Code thì đọc phần cuối của phiên làm việc gần nhất để báo khi xong việc. Những thứ này không được lưu lại hay gửi đi đâu. Khi nói chuyện với nhân vật, ứng dụng mở trang của trợ lý bạn chọn (Claude Duet hoặc ChatGPT) trong Chrome, dùng tài khoản của chính bạn ở đó, và bấm nút nói chuyện giúp. Không cần khóa API. Cài đặt và nhật ký lỗi nằm trong `%LOCALAPPDATA%\Constellation`. Trang web và công cụ dòng lệnh chính thức của các dịch vụ AI chỉ kết nối tới dịch vụ của chúng khi bạn dùng tính năng đó.

## Yêu cầu

Windows 10 (bản 1903 trở lên) hoặc Windows 11, 64-bit, không phải cài thêm gì. Thanh dùng ước tính 20–30 MB RAM với một màn hình, khoảng 60 MB với ba màn hình (theo Task Manager), CPU trung bình khoảng 0,3%, nên máy 8 GB là đủ; nếu bộ xử lý yếu, chọn **… → Giao diện → Ánh sáng đứng yên**. Nói chuyện với trợ lý cần Google Chrome và tài khoản của trợ lý đó (Claude hoặc ChatGPT; dots cần gói ChatGPT Plus trở lên).

## Giấy phép

Bản quyền © 2026 Hiệp (DvHi). Giữ toàn bộ quyền.

Được dùng miễn phí và gửi cho người khác bản nguyên vẹn. Việc bán, sửa đổi hoặc dùng lại phần mềm, mã nguồn, logo hay các nhân vật cần có văn bản đồng ý. Xem [LICENSE](LICENSE). Thành phần của bên khác nằm trong [THIRD-PARTY.md](THIRD-PARTY.md).

Constellation là phần mềm độc lập, không do Microsoft, OpenAI, Anthropic hay Google làm ra hoặc xác nhận.
