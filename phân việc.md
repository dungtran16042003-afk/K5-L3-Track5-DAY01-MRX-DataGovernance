# Phân việc · Nhóm MRX · Track 5 · Day 01

Nhóm 3 người: **TV1** (trưởng nhóm), **TV2**, **TV3**. Tên và MSSV ghi ở [`TEAM.md`](TEAM.md).

- **Ca của nhóm:** Mars Climate Orbiter (nhóm tự chọn) · [hồ sơ ca](docs/ho-so-ca/mars-climate-orbiter.md) · [báo cáo gốc NASA (PDF)](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf)
- **Hạn nộp:** mặc định 23:59 ngày làm lab (30/11/2026) nếu Key Coach không thông báo khác, nộp muộn bị trừ điểm. Đã xác nhận: ☐
- **Hạn nội bộ để soát lần cuối:** __:__
- **Cách nộp:** cả nhóm dùng chung một repo của trưởng nhóm; khi nộp, mọi người nộp đúng repo đó.

## Mỗi người mở tệp nào

| Tệp | TV1 | TV2 | TV3 |
|---|---|---|---|
| [`REPORT.md`](capstone/MRX/REPORT.md) | câu 4, 5 · Thẻ 1 · đề xuất · tóm tắt | dòng thời gian · câu 1, 2, 3, 6 · Thẻ 2 | câu 7 · Thẻ 3 |
| [`cam-ket-nhom.md`](capstone/MRX/cam-ket-nhom.md) | ghi (cả nhóm quyết) | góp ý | góp ý |
| [`ban-do-vai-tro.md`](capstone/MRX/ban-do-vai-tro.md) | soát | cột bảng doanh thu | cột bảng chuyến đi, các mục luật |
| [`TEAM.md`](TEAM.md) | dòng 1 và mục `INDIVIDUAL` của mình | dòng 2 và mục `INDIVIDUAL` của mình | dòng 3 và mục `INDIVIDUAL` của mình |

## 1. Vai trong nhóm

5 vai của [handout 06](docs/handouts/06-capstone-lam-quen-caseco.md), chia cho 3 người (đề xuất, cả nhóm đồng ý rồi mới ghi vào bản cam kết).

| Thành viên | Vai | Trọng tâm trong bài này |
|---|---|---|
| TV1 | Trưởng nhóm, Người trình bày | quyết định bị thiếu, vai trò, tổng hợp, nộp bài |
| TV2 | Steward dữ liệu | bằng chứng, dòng thời gian, kiểu hỏng |
| TV3 | Phụ trách quyền riêng tư, Phụ trách rủi ro AI | chi phí, đáng làm không, đối chiếu luật |

## 2. Luật chơi (cả ba phải giữ)

1. Mỗi kết luận trỏ tới một chi tiết có **ngày hoặc nguồn**. Trích báo cáo gốc thì ghi **số trang**.
2. **Một bằng chứng chỉ được tính điểm cho một tiêu chí**, nên không dùng lại.
3. Vai trò ghi **một chức danh**, không ghi "phòng IT", "cả nhóm" hay tên người.
4. Thẻ kiểm soát đủ **ngưỡng, người ký, tự động, bằng chứng**. "Nâng cao nhận thức" không đạt.
5. **Không đưa dữ liệu cá nhân thật** vào bài, notebook hay prompt cho agent. Họ tên và MSSV trong `TEAM.md` mỗi người tự gõ.
6. Agent (AI) chỉ giải thích, hỗ trợ cài đặt và chỉ ra tiêu chí còn thiếu. **Không để agent điền hay viết lại** Phần A, thẻ kiểm soát, bản đồ vai trò, bản cam kết.
7. Không sửa `data/`, `labkit/`.
8. Viết không đổ lỗi: tìm quyết định và quy trình còn thiếu, không tìm người để trách.

## 3. Bảng việc

Làm theo thứ tự các chặng. Chặng sau dùng kết quả của chặng trước.

### Chặng 0 · Chuẩn bị

| ☐ | Mã | Việc | Ai làm | Xong khi |
|---|---|---|---|---|
| ☐ | C0.1 | Xác nhận hạn nộp với Lab Coach (ca và cách nộp đã chốt) | TV1 | đã đánh dấu đầu trang |
| ☑ | C0.2 | Cấp quyền ghi repo cho TV2, TV3 | TV1 | cả hai push được |
| ☑ | C0.3 | Tạo `capstone/MRX/` với 3 tệp mẫu trống | TV1 | đủ 3 tệp |
| ☐ | C0.4 | Đọc [`README.md`](README.md), [`Rubric.md`](Rubric.md), [hồ sơ CaseCo](docs/handouts/01-ho-so-caseco.md), [handout 05](docs/handouts/05-lab-phieu-mo-xe.md) | Cả ba | nói được 7 tiêu chí chấm |
| ☐ | C0.5 | Làm Vòng 1, 2, 3 (handout [02](docs/handouts/02-vong-1-ai-quyet-dinh.md), [03](docs/handouts/03-vong-2-mau-raci.md), [04](docs/handouts/04-vong-3-the-ca.md)) để khởi động | Cả ba | đã so đáp án với nhau |

### Chặng 1 · Lab mổ xẻ, Phần A (`REPORT.md`)

| ☐ | Mã | Việc | Chủ trì | Soát | Điểm liên quan |
|---|---|---|---|---|---|
| ☐ | A1 | Đọc [hồ sơ ca](docs/ho-so-ca/) và báo cáo gốc, ghi lại chi tiết kèm số trang | TV2 (cả ba cùng đọc) | TV3 | Bằng chứng 15 |
| ☐ | A2 | Dòng thời gian, ghi rõ thời gian phát hiện | TV2 | TV1 | Bằng chứng |
| ☐ | A3 | Câu 1, 2, 3 | TV2 | TV1 | Bằng chứng |
| ☐ | A4 | TV1 tự chốt và viết câu 4 (không họp), push sớm và báo TV2, TV3 | TV1 | TV2, TV3 đọc trước khi viết thẻ | Quyết định bị thiếu 20 |
| ☐ | A5 | Câu 5 (vai trò, chức danh, lý do) | TV1 | TV3 | Vai trò 15 |
| ☐ | A6 | Câu 6 (kiểu hỏng, dấu hiệu đo được) | TV2 | TV1 | Kiểu hỏng 10 |
| ☐ | A7 | Câu 7 (3 loại chi phí, khoảng và giả định) | TV3 | TV2 | Chi phí 10 |

### Chặng 2 · Lab, Phần B và tổng hợp

Chỉ bắt đầu khi đã chốt câu 4.

| ☐ | Mã | Việc | Chủ trì | Soát | Điểm liên quan |
|---|---|---|---|---|---|
| ☐ | B0 | Thống nhất 3 thẻ chặn ở 3 điểm khác nhau, dùng chung một bộ giả định chi phí và rủi ro | TV3 | cả ba | Đáng làm không 10 |
| ☐ | B1 | Thẻ 1, gồm "Đáng làm không" | TV1 | TV3 | Thẻ 20, Đáng làm 10 |
| ☐ | B2 | Thẻ 2, gồm "Đáng làm không" | TV2 | TV1 | Thẻ 20, Đáng làm 10 |
| ☐ | B3 | Thẻ 3, gồm "Đáng làm không" | TV3 | TV2 | Thẻ 20, Đáng làm 10 |
| ☐ | B4 | Đề xuất của nhóm và bảng việc cần làm | TV1 | cả ba | |
| ☐ | B5 | Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu) | TV1 | TV2 | |
| ☐ | B6 | Soát toàn bài: kết luận nào chưa có bằng chứng, bằng chứng nào dùng hai lần | TV2 | TV1 | Bằng chứng 15 |
| ☐ | B7 | Giấy A1, trình bày 2 phút | TV1 | TV2, TV3 | |

### Chặng 3 · Capstone

| ☐ | Mã | Việc | Chủ trì | Soát |
|---|---|---|---|---|
| ☐ | K1 | `cam-ket-nhom.md` theo bước 2 [handout 06](docs/handouts/06-capstone-lam-quen-caseco.md): cả nhóm quyết, TV1 ghi | TV1 | TV2, TV3 |
| ☐ | K2 | `ban-do-vai-tro.md`: cột **bảng doanh thu theo kênh** | TV2 | TV3 |
| ☐ | K3 | `ban-do-vai-tro.md`: cột **bảng dữ liệu chuyến đi**, đối chiếu [Luật 60/2024](docs/handouts/08-trich-luat-du-lieu-60-2024.md) và [Luật 91/2025](docs/handouts/09-trich-luat-bao-ve-du-lieu-ca-nhan-91-2025.md) | TV3 | TV2 |
| ☐ | K4 | Dòng "câu nào chưa trả lời được" và 5 mục tự kiểm cuối handout 06 | TV3 | TV1 |

### Chặng 4 · Nộp bài

| ☐ | Mã | Việc | Ai làm |
|---|---|---|---|
| ☐ | N1 | Điền Lớp, họ tên, MSSV trong `TEAM.md`; đổi vai và phần việc nếu nhóm phân khác | mỗi người tự điền dòng của mình |
| ☐ | N2 | Mục `INDIVIDUAL`: phần đã đóng góp và điều đã học | mỗi người tự viết |
| ☐ | N3 | Chạy `python -c "import labkit as L; L.check_submission('capstone/MRX')"` tới khi báo "Sẵn sàng nộp" | TV1 |
| ☐ | N4 | Commit, push, mở repo trên GitHub kiểm tra lại | TV1 |
| ☐ | N5 | Nộp link repo chung của trưởng nhóm | mỗi người |
| ☐ | N6 | [Phiếu ra lớp](docs/handouts/07-phieu-ra-lop-va-thang-cham.md), chấm cá nhân 0/1/2 | mỗi người tự làm |
| ☐ | N7 | [Form góp ý K5](https://docs.google.com/forms/d/e/1FAIpQLSd8Mh7YkGEn-hnaePgbli4KqJ8-rkzCrFOIjr3YyCcrDs1UHA/viewform) (không bắt buộc) | tùy mỗi người |

## 4. Lưu ý dễ mất điểm

- `check_submission` đếm mọi dấu `…` trong `REPORT.md`. Điền hết mới đạt.
- `check_submission` chỉ kiểm hai tệp capstone **có tồn tại**, không kiểm đã điền. Phải tự đọc lại.
- Giữ đúng khung của `REPORT.md`. Bản Markdown xuất từ [lab dạng web](docs/lab/lab-ngay-1.html) khác định dạng (thiếu tóm tắt, dòng thời gian, đề xuất).
- Nhóm bị 0 ở "Quyết định bị thiếu" sẽ phải trao đổi lại dù tổng điểm cao.

## 5. Cách làm chung trên Git

Ba người cùng sửa `REPORT.md` nên: `git pull` trước khi sửa, chỉ sửa phần của mình, commit nhỏ, push ngay.
