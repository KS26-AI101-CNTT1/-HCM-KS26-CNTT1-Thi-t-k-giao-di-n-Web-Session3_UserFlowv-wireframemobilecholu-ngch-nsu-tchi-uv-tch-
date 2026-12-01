# -HCM-KS26-CNTT1-Thi-t-k-giao-di-n-Web-Session3_UserFlowv-wireframemobilecholu-ngch-nsu-tchi-uv-tch-

1. Bố cục & Thông số (Desktop 1440px, thang xám)

• Lưới 12 cột: Lề 80px, rãnh 24px. Padding thẻ 24px, khoảng cách trường 16px, cao ô/nút 48px.

• Cột trái (4 cột): Thẻ Tóm tắt hồ sơ (Avatar + Tên + Mã HV + Nhãn đối tượng).

• Cột phải trên (8 cột): Thẻ Xác thực hồ sơ (Nhãn trạng thái + Ô ngày sinh + Vùng tải ảnh + Nút chính/phụ).

• Cột phải dưới (8 cột, cách trên 48px): Thẻ Quyền lợi (3 dòng quy tắc).

2. Sửa bản nháp AI & Prompt C.R.A.F.T

Lỗi bản nháp:

• Nhãn quyền lợi: Sai số liệu (25% mọi ngày → đúng: 20% T2–T6), lỗi Heuristic #5.
	
• Thông báo từ chối: Dùng mã kỹ thuật (Lỗi 403), thiếu lý do và cách sửa, lỗi Heuristic #9.

Prompt C.R.A.F.T:

• C: Viết microcopy màn hình Hồ sơ rạp phim. Quy tắc: thẻ HSSV giảm 20% vé cơ bản T2–T6 (không giảm cuối tuần, ghế VIP 15.000đ); ảnh JPG/PNG dưới 5MB, rõ mặt, tên, đủ 4 góc.

• R: UX Writer tiếng Việt thân thiện, rõ ràng.

• A: Viết lại nhãn quyền lợi và thông báo từ chối ảnh lỗi.

• F: Văn bản thuần. Nhãn ≤ 70 ký tự, thông báo ≤ 100 ký tự.

• T: Khách hàng HSSV hiểu đúng ưu đãi và biết cách sửa lỗi ảnh.

Kết quả dùng trong bài:

• Nhãn quyền lợi (56 ký tự): Giảm 20% vé cơ bản T2–T6 (không giảm cuối tuần, ghế VIP)

• Thông báo từ chối (86 ký tự): [!] Ảnh thẻ bị mất góc và mờ chữ. Vui lòng chụp rõ đủ 4 góc, họ tên và tải lại.

3. Bốn trạng thái Khối Xác Thực

1. Chưa gửi (Màn hình chính): Nhãn [○ Chưa gửi] | Khung tải ảnh trống + ghi chú JPG, PNG < 5MB, rõ ảnh, tên, đủ 4 góc | Nút: [Gửi hồ sơ] + [Xem điều khoản].

2. Chờ duyệt: Nhãn [⏳ Chờ duyệt] | Thông báo: Đã nhận ảnh. Đang duyệt trong 24h. | Nút: [Đang chờ duyệt] (khóa) + [Xem điều khoản].

3. Đã xác thực: Nhãn [✓ Đã xác thực] | Thông báo: Thẻ hợp lệ. Đã kích hoạt ưu đãi 20%. | Nút: [Cập nhật thẻ mới] + [Xem điều khoản].

4. Cần bổ sung: Nhãn [! Cần bổ sung] | Thông báo lỗi 86 ký tự ở trên + Khung tải lại | Nút: [Tải lại ảnh & Gửi] + [Xem điều khoản].

4. Kịch bản ngày sinh & 3 Ghi chú Heuristic

Dòng ngày sinh (vẽ 2 biến thể rời):

• Hội viên A (15/03/2008): [✓] Đủ điều kiện xem phim T18 (18 tuổi 8 tháng)

• Hội viên B (02/12/2008): [!] Chưa đủ điều kiện xem phim T18. Đủ tuổi vào 02/12/2026.

3 Ghi chú dán trên bản vẽ:

• #1: Trỏ vào 4 nhãn trạng thái (có chữ + ký hiệu).

• #5: Trỏ vào dòng định dạng ảnh cạnh vùng tải (chặn lỗi trước khi gửi).

• #9: Trỏ vào thông báo từ chối (nêu rõ lý do mất góc/mờ và cách chụp lại).
