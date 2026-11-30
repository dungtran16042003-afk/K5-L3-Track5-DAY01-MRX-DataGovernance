# Bản đồ vai trò cho hai bảng · MRX

Mẫu theo bước 3 của [handout 06 · Capstone](../../docs/handouts/06-capstone-lam-quen-caseco.md).

> **Ví dụ hư cấu.** CaseCo là công ty giả lập; mọi tên, số liệu về CaseCo là hư cấu.

Dùng bảng doanh thu theo kênh và bảng dữ liệu chuyến đi trong [Hồ sơ CaseCo](../../docs/handouts/01-ho-so-caseco.md). Bảng giá cước đã làm ở Vòng 2 nên không dùng.

| | Bảng doanh thu theo kênh | Bảng dữ liệu chuyến đi |
|---|---|---|
| Owner (một chức danh) | Giám đốc Tài chính (đề xuất), phê duyệt định nghĩa doanh thu, ngưỡng chất lượng và việc dùng số liệu để ra quyết định ngân sách. | |
| Steward | Trưởng nhóm Phân tích kinh doanh, duy trì định nghĩa chỉ số, bảng ánh xạ kênh và quy tắc đối soát. | |
| Custodian | Kỹ sư dữ liệu phụ trách `etl_revenue_daily`, vận hành luồng nạp, giám sát và chạy lại khi cần. | |
| Consumer | Ban điều hành và Marketing đọc dashboard để theo dõi doanh thu và phân bổ chi tiêu. | |
| Thuật ngữ Luật Dữ liệu tương ứng (chủ sở hữu, chủ quản; xem [trích luật](../../docs/handouts/08-trich-luat-du-lieu-60-2024.md)) | | |
| Vai trò theo Luật 91/2025, nếu là dữ liệu cá nhân (xem [trích luật](../../docs/handouts/09-trich-luat-bao-ve-du-lieu-ca-nhan-91-2025.md)) | | |
| Dữ liệu này của ai? | CaseCo quản lý bảng tổng hợp. Giám đốc Tài chính chịu trách nhiệm nghiệp vụ đối với bảng. | |
| Ai được dùng, vào mục đích gì? | Ban điều hành và Marketing đọc số tổng hợp theo quyền được cấp. Phân tích kinh doanh dùng bảng để duy trì dashboard và đối soát. | |
| Thế nào là đúng? | Doanh thu theo ngày và kênh, đơn vị VND, theo định nghĩa đã phê duyệt. Kiểm tra đủ ngày và kênh dự kiến, đối chiếu tổng tháng theo kênh với sổ cái sau khi thống nhất phạm vi và kỳ ghi nhận. | |
| Hỏng thì ai sửa, ai ký? | Kỹ sư dữ liệu sửa luồng nạp và chạy lại. Trưởng nhóm Phân tích kinh doanh đối soát dữ liệu sau sửa. Giám đốc Tài chính ký cho phép công bố lại. | |
| Câu nào nhóm chưa trả lời được? | | |

## Tự kiểm trước khi nộp

- [ ] Không ô owner nào ghi tên một phòng ban.
- [ ] Data Engineering không là owner của bảng nào.
- [ ] Bảng chuyến đi có ghi vai trò theo Luật 91/2025.
- [ ] Hành khách (chủ thể dữ liệu) không bị ghi là một vai trò quản trị.
- [ ] Dòng cuối có ít nhất một câu: câu chưa trả lời được là chỗ cần governance.
