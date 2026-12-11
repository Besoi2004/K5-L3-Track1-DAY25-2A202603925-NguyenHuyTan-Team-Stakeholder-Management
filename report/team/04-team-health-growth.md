# Bài 4 · Team Health & Growth Plan (11/12/2026 → 10/01/2027)

## Hiện trạng

Điểm từng người ở [phiếu nháp](../working/04-diem-ca-nhan.md). Điểm của Huy lấy từ bản cá nhân của Huy. Linh chưa chấm, nên trung bình hiện tính trên 2 người và sẽ tính lại khi Linh chấm xong.

| Khía cạnh | Huy | Linh | Tấn | Trung bình · thấp–cao | Ghi chú / bằng chứng |
| --- | ---: | ---: | ---: | --- | --- |
| Chất lượng AI | 2 | — | 1 | 1,5 · 1–2 | Chưa có AI chạy thật: prototype ngày 19 dùng kết quả dựng sẵn trong `fixture.js`, chưa có bộ đề. Ngay cả AI giả lập cũng để file sai tên lọt qua P01 và P03 |
| Tiến độ | 3 | — | 3 | 3 · 3–3 | Hai lab nhóm (ngày 17, 19) nộp đúng hạn, có 3 phiên test. Chưa bắt đầu bản chạy thật |
| Tinh thần team | 4 | — | 4 | 4 · 4–4 | Ngày 3/12 cả 3 người commit phần của mình trong ngày; nhóm dám đổi giả thuyết ngay trước buổi test |
| Tốc độ ra sản phẩm | 2 | — | 2 | 2 · 2–2 | Next Change chốt 3/12 (đặt hai tên file cạnh nhau) đến 11/12 vẫn chưa có trong repo ngày 19 |

**Chỗ điểm lệch nhiều nhất và điều rút ra:**

- Lệch nhiều nhất là **chất lượng AI** (Huy 2, Tấn 1). Huy chấm theo prototype đã chạy được. Tấn chấm theo việc điều phối test: kết quả AI là dữ liệu dựng sẵn, nên nhóm chưa đo được chất lượng AI thật.
- Rút ra: nhóm chưa có định nghĩa chung về "AI tốt". Cần bộ đề có đáp án để chấm khía cạnh này bằng số (số lần báo Đạt sai) thay vì cảm nhận.
- Ba khía cạnh còn lại khớp nhau. Tốc độ ra sản phẩm thấp là điều cả nhóm cùng thấy.

## Kế hoạch 30 ngày

| Điều cần cải thiện | Việc trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| Chưa đo được AI (chất lượng AI) | Tuần 1–2: gom 20 repo lab của 3 thành viên, thêm bản sao có lỗi cài sẵn; Linh và Tấn ghi đáp án độc lập rồi chốt chỗ lệch. Tuần 3: chạy bản AI kiểm đầu tiên trên 20 repo | Linh (bộ đề), Tấn (đáp án thứ hai, đếm lỗi) | Có 20 repo có đáp án và con số báo Đạt sai đầu tiên |
| Quyết định đã chốt chưa thành bản dùng được (tốc độ ra sản phẩm) | Tuần 1: làm thẻ đối chiếu (Next Change ngày 19) | Huy | Link prototype có thẻ hai tên file cạnh nhau và nút "đã đối chiếu" |
| Chưa biết học viên có bắt được lỗi khi thấy thẻ mới | Tuần 4: test lại với 3 tester cũ, cài 1 file sai tên, giữ kịch bản và phiếu ghi như ngày 19 | Tấn | Có số người bắt được file sai tên, so với ngày 19 (lọt ở P01 và P03) |

**Một năng lực cần nâng cho một vai trò:** Kiểm thử (Tấn), trục **Technical**.

- Mức hiện tại: L1 (tự đánh giá, cần nhóm xác nhận). Tấn điều phối và ghi được phiên test, nhưng chưa có ca kiểm thử dạng dữ liệu để đo AI lặp lại.
- Mục tiêu 30 ngày: lên L2. Viết bộ ca kiểm thử (repo, lỗi cài sẵn, kết quả đúng) và một script đếm số lần AI báo Đạt sai trên 20 repo.
- Lý do: Tấn là R ở dòng tạm dừng hệ thống trong RACI, nên cần con số để biết khi nào phải dừng.

**Một vị trí cần tuyển hoặc hỗ trợ:** TA cố vấn nghiệp vụ, hợp tác bán thời gian. Đây là vị trí số 1 ở [Bài 3](03-ai-team.md), vì nhóm chưa tự quyết được thế nào là đúng format, mà cả bộ đáp án lẫn cổng Mức 0 đều cần câu trả lời đó.
