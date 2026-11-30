# Thay đổi

## 1.0.0 — 2026-11-30

- phát hành: script không vỡ khi lệnh in thẳng ra màn hình (stdio inherit trả null)
- trí nhớ: 80 đề xuất nạp sẵn theo mục/kiểu (không nội dung riêng tư); bản cài chỉ kèm tài liệu đã làm sạch (KIEN-THUC-VIDEO.md); quét chặn rò rỉ khi build
- đợt 11: bàn giao — bản build tự chứa (Python/OCR/hchrome/docs/bộ mẫu, ký ad-hoc), màn chào 3 bước, Kiểm tra máy + hướng dẫn chị Thảo, Có bản mới (nhánh prod repo bản cài), logo táo cuộn phim, sáng/tối, Cài đặt (dữ liệu, mức tự làm, thông báo, thư mục), lớp phủ no-drag
- scripts: check-layers biết gói cli và các subpath mới của core
- docs: PLAN đợt 6–10, VIETSUB, EDIT, BAI-HOC, nghiên cứu trí nhớ agent, CLAUDE.md trạng thái
- desktop/e2e: dot7/dot9/dot10 + bài chạy thật (real-*), bộ mẫu Vietsub/Dựng video cho bài hướng dẫn
- desktop/renderer: mở app là ô chat Claude, thanh trái theo mục, Vietsub, Dựng video, thẻ xin quyền/hỏi/ghi nhớ, màn Trí nhớ, bài hướng dẫn có ví dụ, thống kê token, khoá API + Nhờ Claude
- desktop/main: đợt 6–10 — trợ lý Claude Code qua MCP (công cụ, xin quyền, thống kê token), trình duyệt hchrome, khoá API, Vietsub/Dựng video, trí nhớ, dựng cảnh bằng code, edit_write, tên Studio của Táo
- cli: lệnh himz (new/info/apply/import/fit/shoot/assemble/edit/sub) + tools/hardsub (LaMa, OCR Apple Vision, kiểm mọi khung)
- providers: hãng none/local (làm phim không key), none nhận ảnh tham chiếu (khoá API dùng trình duyệt)
- core: đợt 6–10 — edit (himz edit), hardsub (tẩy sub cứng dùng chung CLI/app), memory (trí nhớ theo mục/kiểu, BM25 tiếng Việt, nhật ký chỉ ghi thêm), bất biến v3
- docs: CLAUDE.md — đợt 5 đã commit
- docs: rà soát 2026-11-25 (AUDIT, đợt 5 xong), UI-UX khớp token/kích thước hiện tại, BACKLOG sau đợt 5, PROJECT-FORMAT final
- desktop: đợt 5 — hoàn tác không kẹt, mở phim tuần tự, ghi atomic tmp riêng, key thêm sau không cần mở lại phim; panel không ghi nhầm shot, thẻ đúng job, chat không render lại theo token, error boundary, banner theo mã lỗi, ≈ ? $ khi chưa rõ giá, a11y
- core: đợt 5 — lưu hồi lại sau lần ghi lỗi, huỷ video không gửi lên hãng, đóng phim giữ việc resume, ghép phim theo dõi + huỷ được + gỡ kẹt ASSEMBLING, mức chi giữ chỗ job đang chạy + token Đạo diễn, hãng chưa khai giá luôn hỏi xác nhận, set_shots theo luật sửa tay, SRT khớp bản ghép
- providers: đợt 5 — lỗi luôn là ProviderError, che bí mật không che mã lỗi, mã quota cho 402, câu trả lời bị cắt là lỗi, model tự gõ không bị thay, huỷ video qua signal, fal/Runway/Gemini sửa lỗi, Gemini TTS nhận PCM, prompt caching Anthropic, probe thử tool call + ảnh ref
- desktop: ô kể ý tưởng / composer không còn nháy vòng sáng khi bấm vào
- desktop+docs: đợt 4 — canvas đủ 7 node/line, avatar đoàn phim, kéo ảnh ref, sửa thoại, menu phim
- core/main: đợt 4 — ảnh ref người dùng, avatar đoàn phim, thêm shot/nhân vật/cảnh, giọng dùng chung, sửa thoại, prompt tự chứa
- docs: kế hoạch đợt 4 (nhóm 2 còn thiếu) + hợp đồng IPC chung; store thêm flyTo

[Tải về](https://github.com/Himz-Hung/studio-cua-tao-releases/releases/download/v1.0.0/StudioCuaTao-1.0.0-arm64.dmg)

