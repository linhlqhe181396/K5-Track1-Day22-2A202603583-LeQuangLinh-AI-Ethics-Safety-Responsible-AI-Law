# 4 · Case study 2 — Va chạm Tesla Model 3 với xe đầu kéo ở Delray Beach

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Tesla; xe Model 3 vận hành với hệ thống lái bán tự động Autopilot, gồm điều khiển theo chiều dọc và chiều ngang mức Level 2. |
| 2. Thời gian, địa điểm / bối cảnh | Ngày 01/03/2019, khoảng 06:17 tại US 441/State Road 7, Delray Beach, Palm Beach County, Florida, Mỹ; xe đầu kéo đi qua đường khi xe Model 3 đang chạy về phía nam. |
| 3. AI được dùng để làm gì | Hệ thống hỗ trợ lái tự động duy trì làn và điều chỉnh tốc độ, nhưng nguồn NTSB mô tả đây là tự động hóa từng phần, không thay thế người lái. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Xe Tesla chạy 69 mph không phanh hoặc tránh né xe đầu kéo đang băng qua đường ở khoảng 11 mph. Xe đâm vào phần nửa sau thùng kéo; người lái xe Tesla tử vong. [1] |
| 5. Số liệu có nguồn | Xe Tesla chạy 69 mph, xe đầu kéo 11 mph, xe trượt đến 1.680 feet sau va chạm; người lái Tesla 50 tuổi tử vong và tài xế xe đầu kéo không bị thương. [1] |
| 6. Nguồn | [1] Collision Between Car Operating with Partial Driving Automation and Truck-Tractor Semitrailer · National Transportation Safety Board · truy cập 08/12/2026 · https://www.ntsb.gov/investigations/Pages/HWY19FH008.aspx |
| 7. Phân biệt bằng chứng và nhận định | Đã xác nhận: người lái Tesla không phanh hoặc tránh né, NTSB xác định nguyên nhân kết hợp gồm tài xế xe đầu kéo không nhường quyền ưu tiên và người lái Tesla phụ thuộc quá mức vào hệ thống tự động hóa; người lái xe Tesla tử vong. [1] Nhận định của tôi: hệ thống Level 2 cần giới hạn điều khiển theo điều kiện đường và cảnh báo người lái mạnh hơn trong tình huống có nguy cơ va chạm. Chưa có bằng chứng: tỷ lệ hành khách hoặc tài xế tuân thủ các giới hạn vận hành của Autopilot và xác suất va chạm tương tự trên tổng số dặm sử dụng hệ thống. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khoảnh khắc xe đầu kéo bắt đầu băng qua sáu làn đường và người lái Tesla không phản ứng, trong khi xe Model 3 vẫn duy trì chế độ lái hỗ trợ ở tốc độ 69 mph. |
| 2. Stakeholder bị ảnh hưởng | Người lái Tesla tử vong; tài xế xe đầu kéo không bị thương nhưng có nguy cơ trách nhiệm và tổn hại tâm lý; hành khách, người đi đường cùng chiều, người thân của nạn nhân và doanh nghiệp vận tải chịu tác động tài chính hoặc pháp lý. |
| 3. Failure mode | Tin AI quá mức: người lái không phản ứng do quá tin vào tự động hóa từng phần. Không chuyển người hoặc guardrail không đủ: hệ thống cho phép người lái thoát khỏi giám sát và Tesla không giới hạn hệ thống tại điều kiện thiết kế; NTSB ghi đây là các yếu tố góp phần. [1] |
| 4. Layer bắt đầu lỗi | Safety system: NTSB ghi operational design cho phép người lái thoát và Tesla không giới hạn sử dụng trong điều kiện thiết kế. UX/monitoring: Tesla giám sát mức độ tham gia của người lái kém, làm tăng khả năng người lái trở nên thờ ơ. Nguồn không công bố kiến trúc model, vì vậy không khẳng định lỗi bắt đầu từ model. |
| 5. Harm xảy ra là gì? | Người lái Tesla đã tử vong. Tài xế xe đầu kéo không bị thương. Người lái và người đi bộ trong khu vực có nguy cơ thương tích, còn người thân có nguy cơ tổn hại tâm lý và tài chính. |
| 6. Harm lens | Injury (tổn hại thể chất) và loss of life (mất mạng); có nguy cơ financial loss và psychological harm cho gia đình. |
| 7. Severity | Nghiêm trọng |
| 8. Scale | 1 người lái Tesla tử vong trong vụ tai nạn cụ thể; 1 tài xế xe đầu kéo không bị thương. [1] |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Severity đánh Nghiêm trọng vì một người lái đã tử vong trong vụ va chạm, dù tài xế xe đầu kéo không bị thương. [1] Scale được xác định từ 1 người tử vong và 1 tài xế không bị thương trong vụ này. Probability và Frequency không đánh do nguồn chỉ cung cấp một vụ tai nạn và không công bố số chuyến, tổng quãng đường hoặc tỷ lệ va chạm của hệ thống. |
