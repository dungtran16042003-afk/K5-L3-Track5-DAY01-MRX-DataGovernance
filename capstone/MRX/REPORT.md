# Báo cáo nhóm · Mổ xẻ một sự cố

Mỗi kết luận trỏ tới một chi tiết có ngày hoặc nguồn trong hồ sơ. Chấm theo [`Rubric.md`](../../Rubric.md).

- **Nhóm:** MRX
- **Thành viên:** …
- **Ca được giao:** Mars Climate Orbiter (NASA, 1999) · [hồ sơ ca](../../docs/ho-so-ca/mars-climate-orbiter.md)

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

Người đọc chỉ đọc phần này vẫn phải biết chuyện gì xảy ra và cần làm gì. Đưa kết luận lên đầu, chi tiết để ở dưới.

- **Kết luận:** sự cố xảy ra vì quyết định nào chưa ai ra? …
- **Con số đáng chú ý nhất:** thiệt hại hoặc độ trễ phát hiện, kèm khoảng ước đoán. …
- **Đề nghị:** chức danh nào phê duyệt kiểm soát nào, trước ngày nào. …

## Dòng thời gian

Từ lúc lỗi bắt đầu đến lúc được phát hiện và xử lý. Khoảng cách giữa "bắt đầu" và "phát hiện" là thời gian phát hiện; ghi rõ nó.

Đối chiếu [diễn biến sự cố (NASA, tr. 13–14)](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13), [kết quả điều tra (tr. 16–18)](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=16) và [trao đổi giữa các nhóm dự án (tr. 22)](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=22). Ghi số trang cụ thể cho từng bằng chứng trích từ báo cáo.

| Ngày | Sự kiện | Ai thấy hoặc làm | Nguồn |
|---|---|---|---|
| Bốn tháng đầu hành trình (sau khi phóng ngày 11/12/1998) | Đội điều hướng chưa dùng được các tệp AMD để tính quỹ đạo do lỗi định dạng và thông tin về tư thế tàu. Báo cáo mô tả vấn đề trong giai đoạn này nhưng không nêu ngày xuất hiện tệp sai đầu tiên. | Đội điều hướng vận hành | [NASA, tr. 13](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13), [tr. 17–18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=17) |
| Tháng 4/1999 | Sau khi các tệp đã sửa định dạng được đưa vào sử dụng, đội điều hướng nhận thấy dữ liệu bất thường trong vòng khoảng một tuần. | Đội điều hướng vận hành | [NASA, tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18) |
| 23–25/09/1999 | Tín hiệu cuối cùng được ghi nhận lúc 09:04:52 UTC ngày 23/09, sớm hơn dự kiến 49 giây. Các nỗ lực thu lại tín hiệu tiếp tục đến 25/09. | Đội vận hành nhiệm vụ | [NASA, tr. 13–14](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13) |
| 27–29/09/1999 | Ngày 27/09, đội điều hướng trao đổi với kỹ sư tàu để đối chiếu các sai lệch trong mô hình. Ngày 29/09, nhóm xác định được lỗi cụ thể. | Đội điều hướng vận hành và kỹ sư tàu | [NASA, tr. 14](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=14) |

**Thời gian phát hiện:** Đội điều hướng nhận ra bất thường trong khoảng một tuần kể từ khi bắt đầu sử dụng tệp AMD đã sửa định dạng. Từ dấu hiệu đó vào tháng 4 đến lúc xác định lỗi ngày 29/09 là khoảng 5–6 tháng. Báo cáo chưa cho mốc tệp sai đầu tiên, nên chưa tính được độ trễ từ lúc lỗi bắt đầu.

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Mars Climate Orbiter mất liên lạc trong quá trình vào quỹ đạo Sao Hỏa ngày 23/09/1999, sau khi sai số tích lũy khiến đường bay thấp hơn dự kiến. | [NASA, tr. 7](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=7), tóm tắt điều tra về đường bay và hệ quả. |
| 2 | Lỗi gì tồn tại? | Phần mềm mặt đất SM_FORCES ghi giá trị xung lực vào tệp AMD theo lbf·s, trong khi đặc tả giao tiếp SIS yêu cầu N·s. Phần mềm điều hướng đọc giá trị như N·s, nên đánh giá hiệu ứng lên quỹ đạo thấp hơn khoảng 4,45 lần. | [NASA, tr. 16](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=16), mục kết luận về dữ liệu đầu ra và cách phần mềm điều hướng sử dụng dữ liệu. |
| 3 | Ai đã thấy, khi nào? | Đội điều hướng vận hành JPL nhận ra thông số AMD cho hiệu ứng lên quỹ đạo thấp bất thường trong vòng khoảng một tuần kể từ khi bắt đầu dùng tệp đã sửa định dạng vào tháng 4/1999. Lỗi đơn vị được xác định ngày 29/09/1999 sau khi đội điều hướng trao đổi với kỹ sư tàu. | [NASA, tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18) về dấu hiệu tháng 4 và [NASA, tr. 14](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=14) về mốc xác định lỗi. |
| 4 | Quyết định nào đã không được ra? | … | … |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | … | … |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | Kiểu 2 — Chính sách không ai thực thi. Chỉ số có thể đo trước khi vận hành là tỷ lệ trường dữ liệu xung lực có bài kiểm thử xuyên suốt từ bộ xuất AMD đến phần mềm điều hướng, xác nhận giá trị đúng theo SIS. Mức đề xuất là 100% trước khi đưa phiên bản vào sử dụng. | [NASA, tr. 25](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=25), mục kiểm thử và xác nhận, ghi nhận việc sử dụng SIS và kiểm thử giao diện chưa đầy đủ. |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | … | … |

## Phần B · Thẻ kiểm soát

### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | … |
| Đặt ở đâu | … |
| Ngưỡng hoặc điều kiện | … |
| Người ký (một chức danh) | … |
| Tự động thế nào | … |
| Bằng chứng để lại | … |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | … |

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | … |
| Đặt ở đâu | … |
| Ngưỡng hoặc điều kiện | … |
| Người ký (một chức danh) | … |
| Tự động thế nào | … |
| Bằng chứng để lại | … |
| Đáng làm không | … |

### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | … |
| Đặt ở đâu | … |
| Ngưỡng hoặc điều kiện | … |
| Người ký (một chức danh) | … |
| Tự động thế nào | … |
| Bằng chứng để lại | … |
| Đáng làm không | … |

## Đề xuất của nhóm

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do (một đoạn ngắn):

…

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| … | … | … | … |
