# TEAM · Track 5 · Day 01

- **Tên nhóm:** MRX
- **Lớp:** L3-Track 5
- **Ca được giao:** Mars Climate Orbiter (NASA, 1999)

## Thành viên và phân công

Điền một dòng cho mỗi thành viên. Dùng vai trò đã thống nhất trong [handout 06](docs/handouts/06-capstone-lam-quen-caseco.md) và ghi rõ phần việc mỗi người phụ trách.

| STT | Họ và tên        | MSSV        | Vai trò                                              | Phần việc phụ trách                                                                             |
| --: | ------------------- | ----------- | ----------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
|   1 | Nguyễn Tấn Dũng  | 2A202603734 | Trưởng nhóm, Người trình bày                   | Câu 4–5, Thẻ 1, đề xuất và tóm tắt, bản cam kết, trình bày, nộp bài                  |
|   2 | Lê Huy Anh         | 2A202603786 | Steward dữ liệu                                     | Dòng thời gian, câu 1–3 và 6, Thẻ 2, bản đồ vai trò (bảng doanh thu), soát bằng chứng |
|   3 | Hoàng Đăng Kiên | 2A202603636 | Phụ trách quyền riêng tư, Phụ trách rủi ro AI | Câu 7, Thẻ 3, giả định "đáng làm không", bản đồ vai trò (bảng chuyến đi)            |

## INDIVIDUAL

Mỗi thành viên sao chép mẫu dưới đây và điền phần của mình. Nêu một việc cụ thể bạn đã làm và một điều bạn học được từ ca của nhóm.

### NguyenTanDung-2A202603734 (thành viên 1)

- **Phần tôi đã đóng góp** — Trưởng nhóm: phân công việc, quản lý repo chung; phụ trách câu 4, câu 5 và Thẻ 1 trong `capstone/MRX/REPORT.md`.
- **Điều tôi học được** — Trong sự cố Mars Climate Orbiter, sửa lỗi đơn vị thôi chưa đủ: sai lệch giữa các lời giải điều hướng đã được thấy nhưng không có quyết định chính thức nào về việc hiệu chỉnh quỹ đạo hay giữ nguyên kế hoạch. Tôi học được rằng thấy lỗi và trao đổi không chính thức chưa phải là ra quyết định; kiểm soát cần ngưỡng máy kiểm được, một chức danh có quyền cho đi tiếp và bằng chứng để lại.

### LeHuyAnh-2A202603786 (thành viên 2)

- **Phần tôi đã đóng góp** — Dựng dòng thời gian và đối chiếu mốc, viết câu 1–3 và 6, soát bằng chứng, lập cột phân vai cho bảng doanh thu theo kênh và thiết kế Thẻ 2 để chặn phát hành SM_FORCES khi phép chuẩn hóa xung lực sai.
- **Điều tôi học được** — Khi soát dòng thời gian, tôi thấy thời điểm phát hiện dấu hiệu bất thường và thời điểm xác định được lỗi là hai mốc cần ghi riêng. Một trường dữ liệu cũng có thể mang nhãn đúng mà giá trị vẫn sai, nên tôi dùng bộ mẫu có kết quả chuẩn độc lập để kiểm lại phép chuyển đổi trước khi phát hành.

### HoangDangKien-2A202603636 (thành viên 3)

- **Phần tôi đã đóng góp** — Phân loại 3 nhóm thiệt hại kèm khoảng ước đoán, giả định và trích dẫn trang báo cáo NASA cho câu 7; thiết kế Thẻ kiểm soát 3 (cổng giám sát sai lệch quỹ đạo đa nguồn và kích hoạt tự động phiếu ISA / Go–No Go cho TCM-5) kèm tính toán "Đáng làm không" và bộ giả định chung cho nhóm; hoàn thiện cột bảng dữ liệu chuyến đi, các mục đối chiếu Luật 60/2024 và Luật 91/2025, câu hỏi còn bỏ ngỏ và danh mục tự kiểm trong `capstone/MRX/ban-do-vai-tro.md`.
- **Điều tôi học được** — Trong sự cố Mars Climate Orbiter, chi phí thực tế không chỉ dừng ở tài sản bị mất mà còn kéo theo chi phí điều tra, rà soát nhiều tháng và chuỗi cơ hội khoa học bị lỡ (kể cả làm chậm tiến độ chuẩn bị khoa học của Mars Polar Lander); một kiểm soát tự động có ngưỡng đo được, một chức danh ký duyệt và bằng chứng lưu vết chỉ tốn một phần nhỏ so với rủi ro kỳ vọng. Tương tự ở CaseCo, tách rõ vai trò quản trị nội bộ (Owner/Steward/Custodian/Consumer) với vai trò pháp lý của pháp nhân theo Luật 60/2024 và Luật 91/2025 là bước bắt buộc trước khi khai thác hay chia sẻ dữ liệu cá nhân.
