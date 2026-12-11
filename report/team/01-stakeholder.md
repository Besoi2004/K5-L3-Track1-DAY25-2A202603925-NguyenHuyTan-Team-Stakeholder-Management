# Bài 1 · Sơ đồ stakeholder và chiến lược

**Dự án:** AI kiểm repo bài lab trước khi nộp. AI đối chiếu tên repo và các file với yêu cầu nộp bài, chỉ ra file thiếu hoặc sai tên và đánh dấu chỗ không chắc. AI không sửa repo và không nộp link.

**Bối cảnh giả định:** chạy thử cho một lớp Track 1 ở Mức 0, nghĩa là TA duyệt mọi kết luận trước khi học viên thấy.

**Nguồn thái độ:** *(đã gặp)* là thái độ lấy từ phỏng vấn ngày 17 và 3 phiên test ngày 19. Thái độ của những người khác là *(dự đoán)*, cần xác minh bằng một buổi gặp.

## Ma trận ảnh hưởng – quan tâm

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | **Giữ hài lòng:** Ban điều phối chương trình (ủng hộ) · Giảng viên ra đề lab (trung lập) · IT và phụ trách dữ liệu (có thể chặn) | **Quản lý chặt:** TA trưởng lớp thử (thận trọng) · Học viên lớp thử (ủng hộ, đã gặp) |
| **Ảnh hưởng thấp** | **Theo dõi:** Học viên các track khác (chưa biết) | **Thông tin đầy đủ:** Các TA khác của khóa (trung lập) |

**Cách xếp:**

- **Ảnh hưởng cao** là người có quyền cho dùng hoặc chặn, người nắm nguồn yêu cầu nộp bài, hoặc người có thể làm dự án dừng vì không dùng.
- **Quan tâm cao** là người có điểm số, trách nhiệm hoặc khối lượng việc thay đổi trực tiếp khi AI chạy.
- Ban điều phối có quyền cao nhất nhưng chỉ xem kết quả nên nằm ở ô Giữ hài lòng. TA trưởng là người nhận khiếu nại khi AI báo Đạt sai nên nằm ở ô Quản lý chặt.

## Đánh giá và chiến lược

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| TA trưởng lớp thử | Quản lý chặt · **Thận trọng 1** *(dự đoán)* | Được: ít đơn xin nộp lại. Mất: thêm giờ duyệt ở Mức 0, bị khiếu nại "AI bảo Đạt" | Chịu trách nhiệm khi AI báo Đạt sai | Mời TA định nghĩa "đúng format" cho 2 lab đầu, ghi đáp án 20 repo đầu của bộ đề, xem thẻ đối chiếu trước khi chạy | Tuần 14/12 |
| IT và phụ trách dữ liệu | Giữ hài lòng · **Thận trọng 2**, có thể chặn *(dự đoán)* | Được: có quy tắc dữ liệu rõ. Mất: chịu trách nhiệm nếu lộ dữ liệu | Tên repo có họ tên, MSSV; repo có thể lộ khóa API | Gửi 1 trang luồng dữ liệu (chỉ đọc repo công khai, không lưu nội dung file, ghi nhật ký từng lần kiểm) và xin lịch duyệt | Trước khi mở lớp thử |
| Học viên lớp thử | Quản lý chặt · **Champion 1** *(đã gặp: cả 3 tester ngày 19 chọn phương án C, AI tự kiểm)* | Được: khỏi tự dò (một học viên ngày 17 mất khoảng 2 tiếng mỗi lab), tránh 0 điểm. Mất: tin AI báo Đạt mà vẫn nộp sai | Bị 0 điểm vì sai format. Rủi ro: tin AI quá mức, vì file sai tên cài sẵn lọt qua P01 và P03 | Buổi đầu lớp thử: cài 1 file sai tên để học viên tự thấy phải đối chiếu chỗ AI đánh dấu không chắc; ghi số người bắt được | Buổi đầu lớp thử |
| Ban điều phối chương trình | Giữ hài lòng · **Champion 2** *(dự đoán)* | Được: ít đơn nộp lại, ít khiếu nại điểm. Mất: uy tín nếu học viên mất điểm vì công cụ của chương trình | Khiếu nại điểm và uy tín | Gửi 1 trang phạm vi thử và điều kiện dừng; sau mỗi lab báo số bài phải nộp lại và số kết luận TA phải sửa | Trước lớp thử, rồi sau mỗi lab |
| Giảng viên ra đề lab (nguồn yêu cầu) | Giữ hài lòng · trung lập *(dự đoán)* | Được: ít câu hỏi "nộp thế nào". Mất: thêm việc duyệt file yêu cầu | README và LMS bị hiểu lệch; thêm việc | Gửi file yêu cầu nộp bài nhóm soạn sẵn từ README và LMS để duyệt | Trước khi mở mỗi lab |
| Các TA khác của khóa | Thông tin đầy đủ · trung lập *(dự đoán)* | Được: ít bài sai format. Mất: phải giải thích kết quả AI mà mình không duyệt | Bị hỏi về kết luận của AI | Gửi tóm tắt kết quả lớp thử, hỏi một câu: kết luận nào của AI khó giải thích nhất | 2 tuần/lần |
| Học viên các track khác | Theo dõi · chưa biết | Được: có thể dùng sau. Mất: chưa mất gì | Yêu cầu nộp bài khác track thử | Chưa mời; xem lại khi mở rộng | Sau lớp thử |

Chưa gặp ai đang phản đối nên chưa ghi Blocker. IT và phụ trách dữ liệu là người có khả năng chặn cao nhất nên được xếp vào nhóm thận trọng.
