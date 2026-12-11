# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- **Người / vai trò:** TA trưởng lớp thử.
- **Mối lo chính:** học viên nộp sai format rồi nói "AI bảo Đạt", và TA là người nhận khiếu nại. Ở Mức 0, TA còn phải duyệt mọi kết luận, nên TA được ít (bớt đơn xin nộp lại) mà gánh nhiều rủi ro.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** chạy AI kiểm repo cho 2 lab đầu của một lớp thử. AI chỉ soạn kết luận, anh/chị duyệt trước khi học viên thấy. AI không sửa repo, không nộp link.
- **Lý do:** bài sai tên repo hoặc thiếu file gần như bị 0 điểm, và mỗi bài như vậy thành một đơn xin nộp lại TA phải xử lý. Mỗi kết luận đặt tên file yêu cầu cạnh tên file đang có, nên duyệt một kết luận chỉ là nhìn hai dòng.
- **Bằng chứng:**
  - Phỏng vấn ngày 17: một học viên đặt sai tên repo ở LP 1 và phải xin tạo lại repo; một học viên khác mất khoảng 2 tiếng để tự kiểm một lab.
  - Test ngày 19: cả 3 tester chọn phương án AI tự kiểm, nhưng file sai tên cài sẵn lọt qua P01 và P03. Đó là lý do 2 lab đầu cần TA duyệt. Mẫu chỉ có 3 người và repo giả lập.
  - Sẽ đo ở lớp thử: số bài phải xin nộp lại so với 2 lab trước, tỷ lệ kết luận TA phải sửa và thời gian duyệt mỗi lab.
- **Việc cần quyết định:** TA trưởng chốt trước **18/12/2026**: (1) nhận duyệt kết luận cho 2 lab, (2) cử một TA cùng ghi đáp án bộ đề, (3) xác nhận file yêu cầu nộp bài của 2 lab.

**Phản biện có khả năng gặp:** "Học viên nộp sai rồi bảo tại AI báo Đạt thì ai chịu?" Phía sau câu này là mối lo trách nhiệm và khiếu nại rơi vào TA.

**Câu trả lời:** TA đặt tiêu chí và giữ quyền mở cổng.

- Ở Mức 0, không kết luận nào đến học viên khi chưa qua TA. Dòng kết quả ghi rõ "AI soạn, chỉ kiểm cấu trúc, không thay việc chấm".
- Chỉ lên Mức 1 khi không có lần báo Đạt sai nào trên ít nhất 300 repo **và** TA trưởng ký.
- Nếu có một bài bị 0 điểm vì AI báo Đạt sai, nhóm tạm dừng AI kiểm ngay trong ngày. Nếu thời gian duyệt lâu hơn thời gian xử lý bài nộp sai, nhóm cũng dừng thử.

## RACI · 6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: hỏi trước khi làm · I: báo sau khi làm. Mỗi dòng đúng một A, có ít nhất một R; AI không là A. Việc nội bộ thì R và A thuộc team. Stakeholder chỉ là A ở quyết định thuộc quyền của họ.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Lập bộ repo mẫu có lỗi cài sẵn và đáp án | Linh, Tấn | Linh | TA trưởng | Huy |
| Xây bản AI kiểm và thẻ đối chiếu | Huy | Huy | Linh, Tấn | TA trưởng |
| Test với học viên, đo số lỗi bị lọt và báo cáo sau mỗi lab | Tấn | Tấn | Linh | Huy, TA trưởng, Ban điều phối |
| **Tạm dừng hệ thống** khi phát hiện báo Đạt sai | Huy, Tấn | Huy | — | TA trưởng, Ban điều phối, học viên lớp thử, Linh |
| Cho phép dịch vụ đọc repo và xử lý dữ liệu học viên * | Huy | IT và phụ trách dữ liệu | Linh, Ban điều phối | Tấn |
| **Xin quyết định dùng chính thức** cho cả khóa * | Huy | Ban điều phối | TA trưởng, IT và phụ trách dữ liệu | Linh, Tấn |

**Ghi chú:**

- Dòng có dấu * là quyết định thuộc quyền của chương trình. Huy chuẩn bị hồ sơ, stakeholder phải xác nhận mình là A.
- Ở dòng tạm dừng, Tấn là R vì người điều phối test thường thấy lỗi đầu tiên. TA chỉ được báo sau (I), không cần hỏi trước, để việc dừng không phải chờ ai.

Pitch cá nhân 3 câu cho stakeholder khác: [phiếu nháp](../working/02-pitch-ca-nhan.md).
