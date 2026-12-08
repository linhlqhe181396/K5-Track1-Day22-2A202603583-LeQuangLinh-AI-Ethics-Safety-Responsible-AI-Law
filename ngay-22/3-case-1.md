# 3 · Case study 1 — Va chạm Uber tự lái với người đi bộ ở Tempe

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Uber Advanced Technologies Group; xe thử nghiệm SUV Volvo XC90 được trang bị hệ thống lái tự động phát triển nội bộ (developmental ADS). |
| 2. Thời gian, địa điểm / bối cảnh | Ngày 18/03/2018, khoảng 21:58 tại N. Mill Avenue, Tempe, Arizona, Mỹ; xe đang chạy thử ở chế độ tự động trên tuyến đường công cộng. |
| 3. AI được dùng để làm gì | ADS phát hiện, theo dõi và phân loại đối tượng trên đường; dự đoán quỹ đạo; điều khiển xe tránh va chạm hoặc cảnh báo người điều khiển can thiệp. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Xe đã xảy ra va chạm với một người phụ nữ đang đi bộ cùng xe đạp. Người đi bộ bị phát hiện 5,6 giây trước va chạm nhưng ADS không phân loại chính xác là người đi bộ và không dự đoán đúng quỹ đạo. [1] |
| 5. Số liệu có nguồn | Xe chạy ở tốc độ 45 mph lúc ADS tiếp cận và 39 mph khi đâm; ADS phát hiện người đi bộ 5,6 giây trước va chạm; người đi bộ đã tử vong trong vụ tai nạn. [1] |
| 6. Nguồn | [1] Collision Between Vehicle Controlled by Developmental Automated Driving System and Pedestrian · National Transportation Safety Board · truy cập 08/12/2026 · https://www.ntsb.gov/investigations/Pages/HWY18MH010.aspx |
| 7. Phân biệt bằng chứng và nhận định | Đã xác nhận: ADS phát hiện người đi bộ 5,6 giây trước va chạm nhưng không phân loại chính xác, không kích hoạt phanh khẩn cấp và người điều khiển bị phân tâm; vụ va chạm làm một người đi bộ tử vong. [1] Nhận định của tôi: hệ thống cần dự đoán quỹ đạo người đi bộ conservatively hơn và không nên phụ thuộc gần như hoàn toàn vào người điều khiển trong tình huống nguy hiểm. Chưa có bằng chứng: hiệu suất tổng thể của ADS trên các quãng đường khác, tỷ lệ nhận dạng sai và số lần gần va chạm mà hệ thống đã xử lý đúng. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khoảnh khắc xe tự động phát hiện người đi bộ nhưng không phân loại chính xác và không dự đoán quỹ đạo trong 5,6 giây trước va chạm, trong khi người điều khiển đang nhìn khỏi đường. |
| 2. Stakeholder bị ảnh hưởng | Người đi bộ là người tử nạn; người điều khiển xe chịu rủi ro tai nạn và trách nhiệm vận hành; hành khách, người đi bộ và tài xế khác ở khu vực bị nguy cơ va chạm; Uber chịu rủi ro pháp lý, tài chính và uy tín; cơ quan giao thông và gia đình nạn nhân chịu tổn hại. |
| 3. Failure mode | Tin AI quá mức và không chuyển người: người điều khiển tin rằng ADS đủ an toàn nên nhìn khỏi đường; ADS không kích hoạt phanh va chạm và dựa vào can thiệp của người điều khiển. NTSB ghi nhận người điều khiển phân tâm và hệ thống không kích hoạt phanh khẩn cấp khi tình huống vượt giới hạn. [1] |
| 4. Layer bắt đầu lỗi | Safety system: nguồn mô tả thiết kế ADS đã loại trừ phanh khẩn cấp để giảm va chạm, thay vào đó dựa vào người điều khiển. Giả thuyết model: khả năng nhận dạng và dự đoán quỹ đạo của model chưa đủ độ tin cậy; nguồn xác nhận ADS không phân loại chính xác nhưng không công bố kiến trúc model. |
| 5. Harm xảy ra là gì? | Người đi bộ đã tử vong do va chạm. Người điều khiển không bị thương. Người tham gia giao thông và nhân viên cứu hộ chịu nguy cơ thương tích, tổn hại tâm lý hoặc gián đoạn giao thông. |
| 6. Harm lens | Injury (tổn hại thể chất) và loss of life (mất mạng); có nguy cơ safety risk cho nhóm người tham gia giao thông. |
| 7. Severity | Nghiêm trọng |
| 8. Scale | 1 người đi bộ tử vong trong vụ tai nạn cụ thể. [1] |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Severity đánh Nghiêm trọng vì nguồn xác nhận hậu quả trực tiếp là một người tử vong. Scale bằng 1 người tử vong trong vụ này. [1] Nguồn không công bố tỷ lệ ADS gặp tình huống tương tự nên Probability không đánh; nguồn mô tả một vụ tai nạn mà không có chuỗi quan sát đủ dài để đánh Frequency. |
