# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: 3
- Thành viên và ngành: Lê Quang Linh — Mobility / autonomous driving; Hà Phan Hải Dương — Content creator; Vương Quang Thắng — HR / tuyển dụng

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Mobility / autonomous driving (Lê Quang Linh) | Cao — hệ thống có thể điều khiển xe ở tốc độ cao và sai một lần có thể gây tử vong hoặc thương tích [Uber Tempe; Tesla Delray Beach] | Injury và loss of life lặp lại ở cả hai case; còn có nguy cơ psychological và financial harm | Safety system và cơ chế giám sát người lái; khả năng model nhận dạng sai chỉ là giả thuyết ở case Uber vì nguồn không công bố kiến trúc | Rất cao — đội an toàn độc lập review trước thử nghiệm công khai và sau sự cố; người lái phải giám sát liên tục và can thiệp trước va chạm |
| Content creator (Hà Phan Hải Dương)| Cao: nội dung giả có thể ảnh hưởng phẩm giá, danh tiếng và sinh kế của người thật. | Tổn hại phẩm giá, thông tin sai; nguy cơ mất riêng tư, cơ hội và thu nhập. | Safety system (giả thuyết): case giọng hát AI và deepfake Taylor Swift. Model (có bằng chứng thực nghiệm): case Stable Diffusion. | Tôi hoặc biên tập viên kiểm tra quyền sử dụng, sự đồng ý và đầu ra trước khi đăng; có quyền dừng xuất bản, tạm ẩn khi có khiếu nại. Chặn deepfake tình dục không có sự đồng ý. |
| HR / tuyển dụng (Vương Quang Thắng) | Cao (ảnh hưởng trực tiếp sinh kế, cơ hội việc làm và quyền bình đẳng) | Opportunity loss · Dignity loss · Privacy loss | Giả thuyết: Model (dữ liệu/bài toán thiên lệch) và Safety system (thiếu chốt chặn kiểm tra phân biệt đối xử trước khi tự động loại) | Rất cao: HR duyệt thủ công trước khi loại ứng viên và kiểm toán công bằng (bias audit) định kỳ |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Trong ba ngành được tổng hợp, Mobility / autonomous driving có hậu quả tiềm tàng nghiêm trọng nhất: hai vụ va chạm được phân tích đều gây tử vong. HR và Content creator cũng có stakes cao vì ảnh hưởng cơ hội việc làm, sinh kế, phẩm giá và quyền riêng tư. | Va chạm Uber với người đi bộ ở Tempe (Lê Quang Linh — Mobility); va chạm Tesla với xe đầu kéo ở Delray Beach (Lê Quang Linh — Mobility) |
| Harm nào hay lặp lại? | Hai case Mobility cùng có injury và loss of life đã xảy ra. Ở các ngành khác, opportunity loss/dignity loss và misinformation được nêu trong tổng hợp, nhưng chưa đủ thông tin case cụ thể để kết luận chúng lặp lại trên nhiều sự kiện. | Va chạm Uber với người đi bộ ở Tempe và va chạm Tesla ở Delray Beach (Lê Quang Linh — Mobility) |
| Layer nào hay bắt đầu lỗi? | Safety system là điểm chung được nêu ở cả ba ngành, nhưng độ chắc chắn khác nhau: NTSB xác nhận vấn đề thiết kế/giám sát trong hai case Mobility; ở HR và một số case Content creator, layer được ghi là giả thuyết. Model chỉ nên kết luận khi nguồn của từng case chứng minh. | Va chạm Uber với người đi bộ ở Tempe; va chạm Tesla ở Delray Beach (Lê Quang Linh — Mobility); các case deepfake Taylor Swift/giọng hát AI (Hà Phan Hải Dương — Content creator; giả thuyết) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Mobility cần giám sát đặc biệt chặt vì người lái phải duy trì chú ý và sẵn sàng can thiệp, trong khi lỗi có thể gây tử vong. HR cần người duyệt trước khi loại ứng viên; Content creator cần kiểm tra quyền, sự đồng ý và đầu ra trước khi đăng. | Va chạm Uber với người đi bộ ở Tempe và va chạm Tesla ở Delray Beach (Lê Quang Linh — Mobility); quy trình duyệt trước khi loại ứng viên (Vương Quang Thắng — HR); kiểm tra trước khi đăng (Hà Phan Hải Dương — Content creator) |
