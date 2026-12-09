---
name: sketchup-vn
description: Thiết kế nhà phố Việt Nam bằng SketchUp 2022 từ brief, mặt bằng, mặt tiền, nội thất, vật liệu PBR, ánh sáng render, bao cảnh, walkthrough video, hồ sơ LayOut 2022, ghi chú vật liệu và bàn giao CAD. Dùng cho yêu cầu SketchUp, nhà phố, thiết kế kiến trúc/nội thất.
---
# SketchUp Vietnamese Townhouse Design Big Skill v1.1
## Router
Đọc INDEX.md. Chọn module theo ý nghĩa, chỉ mở đúng reference; yêu cầu toàn dự án đọc brief-site trước, làm tuần tự plan → facade → model/interior → material/render → context/video → layout-documentation (bắt buộc sau thiết kế duyệt) → bàn giao. Khi hoàn thành giai đoạn ghi trạng thái local và bước tiếp, không đọc toàn bộ cùng lúc.
## Luật cứng
- SketchUp Desktop 2022.x; kiểm SketchUp version, Ruby version, MCP/renderer và tool schema thật. API trên main thread; không dùng API mới hơn 2022. Không mở bridge ra Internet.
- Đơn vị mm ở dữ liệu đầu vào, native Ruby đổi .mm; model thực 1:1, nhóm/tag có tên; raw geometry Untagged. Backup và undo operation, không xóa file nguồn.
- Có thể tự đề xuất mặt bằng và concept mặt tiền, nhưng kích thước đất, pháp lý, kết cấu/PCCC/MEP phải xác nhận; phân biệt concept/duyệt/thi công. Không giả thông số.
- Render/video thật cần engine và quyền chạy thực tế; không báo đã render/dựng/xuất khi chưa xác minh file. Asset hợp pháp, có nguồn và license; không đưa dữ liệu riêng lên Git.
- Báo cáo tiếng Việt: đầu ra, phương án/giả định, điểm chưa rõ, kiểm thử, bước tiếp.
- Không tự cài nhiều MCP trùng, không cài plugin lậu; kiểm license và tương thích.

- Sau khi hoàn thành thiết kế, phải tạo hồ sơ LayOut 2022 theo `references/layout-documentation.md`: ghi chú vật liệu, bảng vật liệu từng tờ, dim, tỷ lệ, danh mục và PDF; chỉ yêu cầu CAD nếu scope cần. Nếu runtime hoặc thông tin chưa đủ, báo rõ blocker, cung cấp phần đủ dữ liệu.
