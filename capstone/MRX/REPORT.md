# Báo cáo nhóm · Mổ xẻ một sự cố

Mỗi kết luận trỏ tới một chi tiết có ngày hoặc nguồn trong hồ sơ. Chấm theo [`Rubric.md`](../../Rubric.md).

- **Nhóm:** MRX
- **Thành viên:** TV1 (Trưởng nhóm, Người trình bày): Nguyễn Tấn Dũng · TV2 (Steward dữ liệu): … · TV3 (Phụ trách quyền riêng tư, Phụ trách rủi ro AI): …
- **Ca được giao:** Mars Climate Orbiter (NASA, 1999) · [hồ sơ ca](../../docs/ho-so-ca/mars-climate-orbiter.md)

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

Người đọc chỉ đọc phần này vẫn phải biết chuyện gì xảy ra và cần làm gì. Đưa kết luận lên đầu, chi tiết để ở dưới.

- **Kết luận:** sự cố xảy ra vì quyết định nào chưa ai ra? Quản lý Vận hành Chuyến bay (Flight Operations Manager) lẽ ra phải quyết chính thức có thực hiện hiệu chỉnh quỹ đạo TCM-5 để nâng tàu lên độ cao an toàn hay giữ nguyên kế hoạch, khi sai lệch giữa các lời giải điều hướng vẫn chưa được giải thích trước thời điểm đi vào quỹ đạo Sao Hỏa (MOI), nhưng quyết định đó không được ra.
- **Con số đáng chú ý nhất:** thiệt hại hoặc độ trễ phát hiện, kèm khoảng ước đoán. Thiệt hại trực tiếp nhóm ước đoán 120–190 triệu USD, và từ dấu hiệu bất thường tháng 4/1999 đến khi xác định lỗi ngày 29/09/1999 là khoảng 5–6 tháng.
- **Đề nghị:** chức danh nào phê duyệt kiểm soát nào, trước ngày nào. Quản lý Dự án MPL (Project Manager) phê duyệt Thẻ 1, cổng chặn tệp AMD sai đơn vị hoặc sai đặc tả SIS trước khi phần mềm điều hướng sử dụng, trước ngày 17/11/1999.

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
| 4 | Quyết định nào đã không được ra? | Quản lý Vận hành Chuyến bay (Flight Operations Manager) lẽ ra phải quyết chính thức có thực hiện hiệu chỉnh quỹ đạo TCM-5 để nâng tàu lên độ cao an toàn hay giữ nguyên kế hoạch, khi sai lệch giữa các lời giải điều hướng vẫn chưa được giải thích trước thời điểm đi vào quỹ đạo Sao Hỏa (MOI), nhưng quyết định đó không được ra. | [NASA, tr. 13](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13): suốt xuân và hè 1999 đã có lo ngại ở cấp tác nghiệp về sai lệch giữa các lời giải điều hướng và sai lệch này không được giải quyết; sau TCM-4 (15/09/1999), trong tuần trước MOI (23/09/1999), độ cao cận điểm dự báo tụt từ mục tiêu 226 km xuống 150–170 km. [NASA, tr. 19](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=19): đề nghị thực hiện TCM-5 được bàn miệng ngay trước MOI nhưng không bao giờ được thực hiện; phân tích, thử nghiệm và quy trình để cam kết thực hiện TCM-5 khi có vấn đề an toàn chưa được hoàn thành, cũng chưa được thử làm. |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | Owner: Quản lý Vận hành Chuyến bay (Flight Operations Manager), vì lựa chọn giữa thực hiện TCM-5 và giữ nguyên kế hoạch là đánh đổi giữa an toàn của tàu và tiến độ nhiệm vụ, nên phải do người chịu trách nhiệm giải trình về kết quả chốt; bộ phận kỹ thuật tính quỹ đạo và vận hành phần mềm (custodian) cung cấp số liệu, nêu cảnh báo và thực thi lệnh hiệu chỉnh, nhưng có quyền thao tác trên hệ thống không đồng nghĩa với chịu trách nhiệm cho lựa chọn đó. | [NASA, tr. 27](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=27): về TCM-5, Ban điều tra nêu rằng việc Flight Operations Manager của MCO hỏi ý kiến cả đội nên xác lập cam kết rõ ràng của từng trưởng phân hệ rằng họ đã xem dữ liệu phù hợp và tin tàu ở đúng cấu hình cho sự kiện. [NASA, tr. 33](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=33): khi xem xét đội MPL sau khi mất MCO, Ban điều tra thấy vai trò chưa rõ; một câu trả lời cho câu hỏi ai là quản lý nhiệm vụ là Flight Operations Manager đang hành xử như quản lý nhiệm vụ nhưng không được chỉ định chính thức. Nhóm suy luận: người đứng ra lấy cam kết của cả đội trước khi thực hiện TCM-5 là người phù hợp để chịu trách nhiệm giải trình cho lựa chọn đó (Owner); báo cáo không nói thẳng người này giữ quyền quyết định hay chịu trách nhiệm giải trình về TCM-5. |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | Kiểu 2 — Chính sách không ai thực thi. Chỉ số có thể đo trước khi vận hành là tỷ lệ trường dữ liệu xung lực có bài kiểm thử xuyên suốt từ bộ xuất AMD đến phần mềm điều hướng, xác nhận giá trị đúng theo SIS. Mức đề xuất là 100% trước khi đưa phiên bản vào sử dụng. | [NASA, tr. 25](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=25), mục kiểm thử và xác nhận, ghi nhận việc sử dụng SIS và kiểm thử giao diện chưa đầy đủ. |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | **1) Thiệt hại trực tiếp:** Mất toàn bộ tàu MCO (khối lượng phóng 629 kg, thiết bị PMIRR và MARCI), một lần phóng tên lửa Delta 7425 và 9,5 tháng vận hành hành trình (11/12/1998–23/09/1999). Báo cáo Giai đoạn I không công bố số tiền bằng USD; nhóm ước đoán **120–190 triệu USD** (*giả định:* phát triển tàu quỹ đạo 629 kg kèm thiết bị ~80–125 triệu USD + tên lửa đẩy Delta 7425 ~35–50 triệu USD + 9,5 tháng vận hành hành trình ~5–15 triệu USD). **2) Chi phí làm lại:** Nỗ lực tìm lại tín hiệu của JPL và LMA (23–24/09/1999); điều tra của 2 hội đồng nội bộ JPL và Ban điều tra MIB gồm 26 nhân sự cấp cao (9 thành viên, 2 cố vấn, 8 chuyên gia tư vấn, 7 quan sát viên) họp tại JPL/LMA và kéo dài sang Giai đoạn II tới 01/02/2000; rà soát giao diện phần mềm, lập phân tích cây lỗi và tăng cường nhân sự điều hướng cho MPL. Nhóm ước đoán **1,0–3,0 triệu USD**, tương đương **8.000–20.000 giờ công** (*giả định:* ~40–50 chuyên gia/kỹ sư JPL, LMA và MIB tham gia bình quân 200–400 giờ/người giai đoạn 09/1999–02/2000, đơn giá lao động gồm chi phí chung 125–150 USD/giờ). **3) Cơ hội bị lỡ:** Mất toàn bộ giai đoạn lập bản đồ khí tượng Sao Hỏa kéo dài **~22 tháng** (03/2000–01/2002); mất trạm chuyển tiếp dữ liệu chính cho MPL (**~3 tháng**, 03/12/1999–01/03/2000) buộc phải chuyển sang dùng MGS; việc chuyển hướng nguồn lực do mất MCO làm chậm tiến độ chuẩn bị khoa học của MPL trước cửa sổ hoạt động bề mặt chỉ kéo dài **60–90 ngày Sao Hỏa** (~3 tháng). Không quy đổi tiền tệ cho dữ liệu khoa học vì báo cáo không có số liệu định giá (nếu ước tính tối thiểu theo chi phí phóng sứ mệnh thay thế ở chu kỳ phóng sau thì khoảng **120–190 triệu USD** và chậm tối thiểu 1 chu kỳ phóng). | Trực tiếp: [NASA, tr. 9–11](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=9) (Mục 1 và Hình 1: phóng 11/12/1998 bằng Delta 7425, 629 kg, hành trình 9,5 tháng, mất 23/09/1999) và [tr. 39](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=39) (tuyên bố sự cố 24/09/1999). Làm lại: [NASA, tr. 15](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=15) (2 hội đồng JPL và họp MIB 18–22/10/1999), [tr. 24](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=24), [tr. 30](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=30) (tăng cường điều hướng, phân tích cây lỗi cho MPL), [tr. 37](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=37) (Giai đoạn II tới 01/02/2000), [tr. 45–47](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=45) (danh sách 26 nhân sự MIB). Cơ hội bị lỡ: [NASA, tr. 6](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=6) (mục tiêu vệ tinh thời tiết đầu tiên), [tr. 11](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=11) (lịch Mapping 03/2000–01/2002, chuyển tiếp MPL 12/1999–03/2000, đổi sang MGS, cửa sổ 60–90 ngày Sao Hỏa) và [tr. 35](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=35) (MPL Observation No. 8: chuyển hướng nguồn lực do mất MCO làm chậm chuẩn bị khoa học MPL). |

## Phần B · Thẻ kiểm soát

### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Chặn tệp AMD sai đơn vị hoặc sai đặc tả SIS trước khi phần mềm điều hướng sử dụng |
| Đặt ở đâu | Điểm hai hệ thống trao đổi số liệu: nơi tệp AMD chuyển từ phần mềm mặt đất SM_FORCES sang phần mềm điều hướng, trước khi dùng để tính quỹ đạo |
| Ngưỡng hoặc điều kiện | Mỗi tệp AMD phải đạt cả ba điều kiện: (1) đúng 100% trường, định dạng và kiểu dữ liệu theo SIS, đơn vị xung lực khai báo là N·s; (2) mọi sự kiện AMD trong tệp đều có ΔV do tàu tự tính và truyền về để đối chiếu; (3) với từng sự kiện, ΔV tính từ tệp lệch không quá 5% so với ΔV từ tàu (mức 5% là giả định của nhóm). Không đạt một điều kiện thì cả tệp bị cách ly, phần mềm điều hướng không được nạp, cho đến khi tệp sửa lại chạy đạt hoặc người ký phê duyệt ngoại lệ bằng văn bản có ghi lý do. |
| Người ký (một chức danh) | Kỹ sư Hệ thống Nhiệm vụ (Mission Systems Engineer) |
| Tự động thế nào | Dịch vụ kiểm tra tự động tại cổng nhận tệp của hệ thống điều hướng chạy mỗi khi có tệp AMD gửi tới, trước khi phần mềm điều hướng nạp: kiểm lược đồ và đơn vị theo SIS, ghép từng sự kiện với ΔV tàu truyền về, tính độ lệch giữa hai giá trị. Đạt cả ba điều kiện thì tự gắn cờ AMD_VALID để cho nạp. Không đạt, kể cả thiếu dữ liệu đối chiếu, thì tự cách ly tệp, khóa nạp, mở phiếu ISA gắn mã tệp và giao phiếu trên hệ thống cho Kỹ sư Hệ thống Nhiệm vụ cùng bên tạo tệp; chỉ mở khóa khi tệp sửa lại chạy đạt hoặc có chữ ký điện tử phê duyệt ngoại lệ của Kỹ sư Hệ thống Nhiệm vụ. |
| Bằng chứng để lại | (1) Log mỗi lần kiểm: mã và mã băm của tệp, phiên bản SIS, thời gian chạy, kết quả từng điều kiện, độ lệch ΔV từng sự kiện; (2) phiếu ISA cho mỗi tệp bị chặn: thời gian mở và đóng, nguyên nhân, chức danh người đóng; (3) bản phê duyệt ngoại lệ có chữ ký điện tử của Kỹ sư Hệ thống Nhiệm vụ, thời gian ký và lý do. |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | Chi phí mỗi sứ mệnh = dựng 56.000 USD (400 giờ x 140 USD; khoảng 40.500–90.000) + chạy tự động 10 USD/lần x 285 lần = 2.850 USD (khoảng 1.425–17.100) + xử lý tệp bị chặn 10 tệp x 8 giờ x 140 USD = 11.200 USD (khoảng 5.400–24.000) = 70.050 USD (khoảng 47.325–131.100). Rủi ro kỳ vọng = 2% x 155.000.000 USD = 3.100.000 USD (khoảng 1.200.000–9.500.000). Kết luận: đáng làm, rủi ro gấp khoảng 44 lần chi phí; cận trên chi phí vẫn thấp hơn cận dưới rủi ro khoảng 9 lần. Giả định: thiệt hại 155 triệu USD (khoảng 120–190) và xác suất 2% mỗi sứ mệnh (khoảng 1–5%) theo bộ chung của nhóm; dựng 300–600 giờ kỹ sư, đơn giá 135–150 USD/giờ; 1–3 tệp AMD mỗi ngày trong 285 ngày hành trình, mỗi lần chạy 5–20 USD; 5–20 tệp bị chặn mỗi sứ mệnh, mỗi tệp xử lý 8 giờ; kiểm soát chặn được sự cố loại này. |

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
| Tên kiểm soát | Cổng giám sát sai lệch quỹ đạo đa nguồn và kích hoạt bắt buộc phiếu ISA / Go–No Go cho TCM-5 |
| Đặt ở đâu | Bước Dùng dữ liệu — giám sát mô hình điều hướng trong giai đoạn hành trình và tiếp cận Sao Hỏa, trước các mốc hiệu chỉnh quỹ đạo (TCM-4, TCM-5) và đi vào quỹ đạo (MOI) (đối chiếu [NASA, tr. 26–27](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=26)). |
| Ngưỡng hoặc điều kiện | Kích hoạt khi xảy ra một trong hai điều kiện đo được: (1) chênh lệch độ cao cận điểm (periapse) dự báo giữa phương pháp định vị chính (Doppler + Range) và phương pháp độc lập (Doppler-only) vượt **15 km** hoặc vượt **3σ** trong **2 chu kỳ đo liên tiếp**; HOẶC (2) độ cao cận điểm dự báo giảm dưới **150 km** trong vòng **7 ngày trước MOI** (giữ biên an toàn phía trên ngưỡng sống sót tối thiểu 80 km). Khi vượt ngưỡng, hệ thống tự động khóa trạng thái "Sẵn sàng MOI (Go)" và buộc mở phiếu bất thường chính thức (ISA) kèm phương án thực thi TCM-5. |
| Người ký (một chức danh) | **Quản lý Vận hành Chuyến bay (Flight Operations Manager – FOM)** (chức danh ghi nhận tại [NASA, tr. 27](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=27), [tr. 33](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=33)). |
| Tự động thế nào | Tác vụ hậu xử lý định vị chạy tự động sau mỗi chu kỳ tổng hợp dữ liệu theo dõi (1 lần/ngày trong hành trình và 4 lần/ngày trong 14 ngày cuối trước MOI) để so sánh kết quả mô hình chính với phương pháp độc lập và kiểm tra ngưỡng cận điểm 150 km. Nếu vượt ngưỡng, hệ thống tự động tạo mã phiếu ISA trong công cụ quản lý bất thường, gửi cảnh báo khẩn cho FOM và Quản lý Đảm bảo Sứ mệnh (Mission Assurance Manager), đồng thời khóa cờ phê duyệt `"MOI_READY"` trên hệ thống điều hành bay (chỉ mở khóa bằng mã đóng phiếu ISA hợp lệ kèm chữ ký điện tử của FOM, không phụ thuộc trao đổi email hay cuộc họp rời rạc). |
| Bằng chứng để lại | (1) Nhật ký đối chiếu tự động giữa các phương pháp định vị sau mỗi chu kỳ chạy (dấu thời gian, độ lệch km/σ, độ cao cận điểm dự báo); (2) Bản ghi mã phiếu ISA sinh tự động kèm kết quả điều tra nguyên nhân và trạng thái đóng phiếu; (3) Bản ghi chữ ký điện tử Go/No-Go của Flight Operations Manager (đóng ISA hoặc lệnh kích hoạt TCM-5) kèm nhật ký xác nhận của từng trưởng phân hệ (polling log, [NASA, tr. 27](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=27)). |
| Đáng làm không | **Vế chi phí:** Dựng một lần 115.000 USD (khoảng 80.000–150.000 USD) + chạy tự động 35 USD/lần × 327 lần/sứ mệnh = 11.445 USD (khoảng 6.540–16.350 USD) + dự phòng 2 lần rà soát chuyên sâu khi vượt ngưỡng ≈ 20.000 USD (khoảng 15.000–30.000 USD) → tổng **146.445 USD/sứ mệnh** (khoảng **101.540–196.350 USD**). **Vế rủi ro kỳ vọng:** Xác suất 2%/sứ mệnh × thiệt hại 155.000.000 USD = **3.100.000 USD/sứ mệnh** (khoảng **1.200.000–9.500.000 USD**). **Kết luận:** Vế chi phí (146.445 USD) **<** vế rủi ro (3.100.000 USD, thấp hơn ~21,2 lần; cận trên chi phí 196.350 USD vẫn thấp hơn ~6,1 lần cận dưới rủi ro 1.200.000 USD) → **Đáng làm**. *Giả định (bộ giả định chung B0):* thiệt hại lấy trung vị khoảng trực tiếp Câu 7 là 155 triệu USD (khoảng 120–190 triệu USD); xác suất sự cố tương tự khi thiếu kiểm soát là 2%/sứ mệnh (khoảng 1%–5%); chi phí dựng gồm tự động hóa đối chiếu, tích hợp mở ISA và chuẩn bị/mô phỏng sẵn kịch bản TCM-5 khoảng 600–1.000 giờ kỹ sư × 135–150 USD/giờ; tần suất chạy = 271 ngày hành trình × 1 lần/ngày + 14 ngày tiếp cận × 4 lần/ngày = 327 lần/sứ mệnh, chi phí mỗi lần chạy tự động 20–50 USD. |

## Đề xuất của nhóm

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do (một đoạn ngắn):

Thẻ 1, vì có chi phí thấp hơn Thẻ 3 (khoảng 70.050 USD so với 146.445 USD mỗi sứ mệnh) và chặn ngay tại nguồn: tệp AMD sai đơn vị bị cách ly trước khi phần mềm điều hướng nạp; sai số đơn vị 4,45 lần làm ΔV lệch khoảng 77,5%, vượt xa ngưỡng 5%. Thẻ 1 không bắt được sai lệch quỹ đạo do nguyên nhân khác, nên Thẻ 3 vẫn cần làm lớp chặn phía sau.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| Triển khai Thẻ 1: cổng kiểm tra tệp AMD tại điểm nhận của phần mềm điều hướng | Kỹ sư Hệ thống Nhiệm vụ (Mission Systems Engineer) | 26/11/1999 | cao |
| Triển khai Thẻ 3: ban hành tiêu chí Go/No-Go cho TCM-5 và bật cổng giám sát sai lệch quỹ đạo | Quản lý Vận hành Chuyến bay (Flight Operations Manager) | 26/11/1999 | cao |
| Kiểm thử xuyên suốt 100% trường dữ liệu xung lực từ bộ xuất AMD đến phần mềm điều hướng theo SIS | Trưởng nhóm Phát triển Phần mềm Mặt đất (Ground Software Development Lead) | 19/11/1999 | vừa |
