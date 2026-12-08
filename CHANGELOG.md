# Thay đổi

## 1.1.4 — 2026-12-08

- Quét phụ đề: nhận được phụ đề nằm lệch trái/phải theo người nói (hay gặp ở phim hoạt hình AI Trung Quốc), trước đây bị sót nhiều câu.
- Nghe giọng nói: sửa lỗi dừng giữa chừng với thông báo "UnicodeDecodeError" ở một số video tiếng Trung.
- Dòng tiến trình không còn hiện ký tự lạ "�" khi có chữ Hán.

[Tải về](https://github.com/Himz-Hung/studio-cua-tao-releases/releases/download/v1.1.4/StudioCuaTao-1.1.4-arm64.dmg)

## 1.1.3 — 2026-12-03

- Sửa lỗi quét phụ đề bị dừng với thông báo "expected non-empty vector" ở một số video (chữ trắng trên nền gần một màu).
- Chọn đích "Chỉ file .srt": các bước chỉ còn tới Xuất .srt, không còn nút gắn chữ vào video; xuất xong hiện thẻ "Đã xuất file .srt" kèm nút mở thư mục để kéo vào CapCut.

[Tải về](https://github.com/Himz-Hung/studio-cua-tao-releases/releases/download/v1.1.3/StudioCuaTao-1.1.3-arm64.dmg)

## 1.1.2 — 2026-12-03

- Vietsub: màn đầu hỏi "Muốn làm tới đâu?" — Video vietsub, Chỉ file .srt (để kéo vào CapCut) hoặc Chỉ chữ gốc; app và Claude dừng đúng bước đã chọn, đổi được giữa chừng.
- Nút "Chỉ làm .srt": dịch nốt rồi xuất file phụ đề, mở sẵn thư mục để kéo vào CapCut.
- Tẩy phụ đề font nét mảnh không còn sót nửa chữ.
- Khi bước kiểm nghi còn sót chữ: hiện ảnh các khung bị nghi để xem tận mắt, có nút "Vẫn gắn chữ" (không phải tẩy lại từ đầu).
- Quét lại cùng video giữ nguyên bản dịch đã làm.

[Tải về](https://github.com/Himz-Hung/studio-cua-tao-releases/releases/download/v1.1.2/StudioCuaTao-1.1.2-arm64.dmg)

## 1.1.1 — 2026-12-03

- Vietsub đọc được phụ đề font viết tay / thư pháp (phim cổ trang…): đọc đủ chữ hơn hẳn, tẩy / che phủ trọn câu.
- Tự dò thêm những câu phụ đề bị sót trên nền rối (song cửa, lá cây…) và gộp câu bị tách đôi.
- Nghe giọng nói: tên nhân vật bị nghe thành nhiều chữ đồng âm giờ được gom về một cách viết; lưu bảng tên riêng là chữ gốc tự sửa theo bảng.
- Bỏ câu ma trên đoạn nhạc mở đầu.
- Claude dịch có hồn hơn: đọc hết câu chuyện trước, chọn giọng và xưng hô theo thể loại (cổ trang, hiện đại, vlog…), thêm cảm xúc, đọc lại như người xem.
- Nút "Trau chuốt bản dịch" ở màn soát: nhờ Claude đọc lại và làm câu mượt hơn.
- Lần đầu quét / nghe sau khi cập nhật, app tự cài thêm bộ đọc chữ mới (khoảng 40 MB, cần mạng).

[Tải về](https://github.com/Himz-Hung/studio-cua-tao-releases/releases/download/v1.1.1/StudioCuaTao-1.1.1-arm64.dmg)

## 1.1.0 — 2026-12-03

- Vietsub nghe giọng nói: làm phụ đề cho video không có chữ in sẵn — tự tách nhạc nền, nhận ra tiếng nói (Trung, Hàn, Nhật, Anh…) và từng người nói.
- Đặt tên người nói và chọn hiện tên hoặc màu chữ theo người trên phụ đề; có "Chỉ dịch người này" để giữ lời một người.
- Video đã có phụ đề gốc: app tự nhận ra, đặt chữ Việt ngay phía trên hoặc che phụ đề gốc đi.
- Màn soát: lọc câu máy nghe chưa chắc, lọc theo người nói, bảng tên riêng để dịch tên nhân vật thống nhất.
- Bấm mốc giờ của một câu để xem đúng khúc đó trong video, có chữ Việt hiện thử trên hình.
- Tự thêm câu phụ đề vào một đoạn bất kỳ: chọn đoạn ngay trên video bằng thanh thời gian.
- Lật ngang video khi xuất (như soi gương), chữ Việt vẫn xuôi.
- Che chữ cũ bằng nền (kính mờ, hộp màu, dải ngang) thay cho tẩy — nhanh hơn nhiều; hộp chọn có ảnh xem thử.
- Xuất thêm file phụ đề rời .srt.
- Quét phụ đề nhanh hơn, không còn đứng ở 2%; báo rõ khi video không có phụ đề in sẵn.
- Xuất video đỡ nóng máy hơn; máy không ngủ giữa chừng khi đang chạy.
- Hiện thời gian từng bước và tổng thời gian xử lý mỗi video.

[Tải về](https://github.com/Himz-Hung/studio-cua-tao-releases/releases/download/v1.1.0/StudioCuaTao-1.1.0-arm64.dmg)

## 1.0.0 — 2026-11-30

- Mở app là một ô chat: nói với Claude việc cần làm, Claude mở đúng mục và làm cùng bạn.
- Vietsub: tẩy phụ đề cứng trong video và gắn phụ đề tiếng Việt, kiểm từng khung hình.
- Làm phim ngắn: Claude làm đạo diễn; hình, giọng, nhạc lấy qua trình duyệt hoặc Claude vẽ bằng code — không cần key API.
- Dựng clip theo nhạc: Claude tự soạn và xuất video từ footage của bạn.
- Trí nhớ: Claude học từ góp ý của bạn (luôn hỏi trước khi ghi nhớ), xem và sửa ở màn Trí nhớ.
- Kiểm tra máy, hướng dẫn cài đặt, giao diện sáng/tối, thông báo khi việc dài xong, sao lưu và gửi báo lỗi.
- App tự báo khi có bản mới.

[Tải về](https://github.com/Himz-Hung/studio-cua-tao-releases/releases/download/v1.0.0/StudioCuaTao-1.0.0-arm64.dmg)
