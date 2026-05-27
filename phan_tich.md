1) Vì sao Line Coverage 90% vẫn có thể lọt nhiều bug logic?
   Line Coverage chỉ cho biết: “bao nhiêu dòng code đã được chạy qua ít nhất 1 lần”.
   Nó không đảm bảo rằng:
1.
Mọi nhánh điều kiện đã được đi qua (true/false, case A/B/C…).
2.
Mọi tình huống dữ liệu biên đã được kiểm thử.
3.
Mọi luồng lỗi (exception, validation fail, timeout, null…) đã được xác nhận hành vi đúng.
Vì vậy, có thể xảy ra tình huống:
•
Test chạy qua hầu hết các dòng theo happy path (luồng thành công) => line coverage cao.
•
Nhưng các luồng thất bại/nhánh hiếm không được test => bug logic vẫn lọt staging.
Đây chính là lý do bạn thấy “90% line coverage” nhưng vẫn vượt mục tiêu < 2 lỗi nghiêm trọng/tháng.
2) Phân biệt Line Coverage và Branch Coverage
   •
   Line Coverage: Tỷ lệ dòng lệnh được thực thi.
   •
   Branch Coverage: Tỷ lệ các nhánh quyết định được thực thi (mỗi điều kiện cần đi cả nhánh true và false; switch cần đi các case quan trọng).
   Nói ngắn gọn:
   •
   Line coverage đo “đã chạm vào code chưa”.
   •
   Branch coverage đo “đã kiểm tra đầy đủ quyết định logic chưa”.
3) Vì sao Branch Coverage quan trọng hơn trong phát hiện lỗi logic?
   Vì bug logic thường nằm ở:
   •
   Nhánh else hiếm gặp.
   •
   Điều kiện kết hợp (A && B, A || B).
   •
   Xử lý ngoại lệ/rollback.
   •
   Các case boundary và default case.
   Branch coverage buộc test phải đi qua các đường này, nên phát hiện sớm lỗi kiểu:
   •
   Điều kiện viết sai (> thay vì >=).
   •
   Quên xử lý case mặc định.
   •
   Nhánh lỗi trả về mã sai.
   •
   Logic ở nhánh false chưa đúng.
   Trong bối cảnh nghiệp vụ của bạn (cần test cả thành công + thất bại), branch coverage phản ánh sát hơn mức “đầy đủ kịch bản”.
4) Hai ví dụ: Line Coverage cao nhưng Branch Coverage thấp
   Ví dụ 1: if/else trong kiểm tra tồn kho (JavaScript)
   function canPlaceOrder(stock, quantity) {
   if (quantity <= 0) return false;        // nhánh A
   if (stock >= quantity) return true;     // nhánh B-true
   else return false;                      // nhánh B-false
   }
   Giả sử test hiện tại:
   •
   stock=10, quantity=2  -> true
   •
   stock=5, quantity=0   -> false
   Kết quả:
   •
   Nhiều dòng đã chạy qua => line coverage có thể cao.
   •
   Nhưng có thể chưa test nhánh stock < quantity (B-false) với dữ liệu hợp lệ (quantity > 0).
   •
   Nếu nhánh else có bug (ví dụ trả true nhầm), line coverage chưa chắc phát hiện.
   Branch coverage sẽ chỉ ra nhánh B-false chưa được cover, buộc bổ sung test thiếu.
   Ví dụ 2: try/catch xử lý thanh toán (Python)
   def charge(payment_gateway, amount):
   try:
   tx_id = payment_gateway.pay(amount)   # có thể throw exception
   return {"status": "OK", "tx_id": tx_id}
   except TimeoutError:
   return {"status": "RETRY"}
   Giả sử test chỉ mock gateway luôn thành công:
   •
   pay() trả về TX123
   Kết quả:
   •
   Dòng trong try được chạy -> line coverage trông ổn.
   •
   Nhưng nhánh except TimeoutError chưa chạy.
   •
   Nếu logic retry sai format, thiếu field, hoặc status sai, lỗi chỉ lộ ở staging khi timeout thật.
   Branch coverage ép test phải có case timeout để đi nhánh except, từ đó bắt lỗi logic sớm.