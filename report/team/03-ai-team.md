# Bài 3 · Thiết kế AI team

**Giai đoạn dự án:** MVP, trước thử nghiệm thật. Đã có prototype HTML A/B/C và 3 phiên test ngày 19. Chưa có AI chạy thật (prototype dùng kết quả dựng sẵn trong `fixture.js`) và chưa có bộ đề có đáp án.

**Kiến trúc: tập trung**, tức một nhóm chung.

- **Nhu cầu phối hợp:** file yêu cầu nộp bài, bộ đáp án, prompt và thẻ đối chiếu phải khớp nhau. Đổi một phần thì phải đo lại cả bộ đề.
- **Lợi ích:** ba người ngồi chung nên đổi nhanh, và cả nhóm dùng một cách đo cho mọi lab.
- **Hạn chế cần quản lý:** khi mở thêm track, nhóm dễ thành nút thắt vì mỗi track có yêu cầu nộp riêng. Lúc đó chuyển sang mô hình kết hợp: phần dùng chung (bộ đề, bộ kiểm, nhật ký) gom về một nhóm nhỏ, mỗi track có một người giữ file yêu cầu và làm việc với TA của track.

**Loại team theo Team Topologies: Stream-aligned.** Nhóm sở hữu trọn một dòng giá trị cho một nhóm người dùng là học viên nộp bài lab qua GitHub.

- **Đầu ra team sở hữu:** số bài lab mỗi tuần được nộp đúng tên repo và đủ file bắt buộc ngay lần nộp đầu.
- **Phạm vi trách nhiệm:** từ file yêu cầu nộp bài, qua kết luận của AI, đến lúc học viên đối chiếu xong. Không gồm việc chấm nội dung bài.

## Sơ đồ và vai trò

```mermaid
flowchart LR
  subgraph T["Stream-aligned team · Nhóm Chưa Có Tên"]
    PM["Huy · PM kiêm giao diện · có"]
    DATA["Linh · dữ liệu mẫu, đáp án · có"]
    TEST["Tấn · kiểm thử người dùng · có"]
    AIE["AI Engineer kiêm Evals · thiếu"]
    UX["UX thẻ đối chiếu · cần trong 6 tháng"]
  end
  TA["TA cố vấn nghiệp vụ · thiếu · hợp tác"]
  SEC["Phụ trách dữ liệu / bảo mật · thiếu · hợp tác"]
  TA -- "định nghĩa đúng format, xác nhận đáp án" --> DATA
  DATA -- "bộ đề có đáp án" --> AIE
  AIE -- "kết luận AI" --> PM
  PM -- "bản dùng thử" --> TEST
  TEST -- "lỗi bị lọt, ca test mới" --> DATA
  SEC -. "quy tắc đọc repo, lưu dữ liệu" .-> AIE
  classDef missing stroke-dasharray: 5 5
  class AIE,UX,TA,SEC missing
```

| Vai trò | Hiện tại | Sau 6 tháng | Trách nhiệm |
| --- | --- | --- | --- |
| PM kiêm giao diện | Có · Huy | Cần có | Phạm vi AI, cổng Mức 0/1, chỉ số; trang kiểm và thẻ đối chiếu |
| Dữ liệu mẫu | Có · Linh | Cần có | Repo mẫu, đáp án, file yêu cầu từng lab |
| Kiểm thử người dùng | Có · Tấn | Cần có | Điều phối phiên test, đo tỷ lệ bắt được file sai tên, báo lỗi bị lọt |
| Cố vấn nghiệp vụ (TA) | Thiếu | Cần có | Định nghĩa "đúng format", xác nhận đáp án và cổng |
| AI Engineer kiêm Evals | Thiếu; tạm giao một người trong nhóm | Cần có | Bản AI kiểm, prompt, chạy bộ đề sau mỗi lần đổi |
| Phụ trách dữ liệu / bảo mật | Thiếu | Cần có | Quyền đọc repo, quy tắc lưu dữ liệu, xử lý khóa API bị lộ |
| UX cho sản phẩm AI | Chưa cần riêng | Cần theo đợt | Thẻ đối chiếu giúp học viên bắt được ít nhất 80% file sai tên |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Cách bổ sung | Vì sao cần ở thứ tự này |
| ---: | --- | --- | --- |
| 1 | Cố vấn nghiệp vụ: TA từng chấm bài nộp | Hợp tác, bán thời gian | Đây là chỗ nghẽn đầu tiên: trong nhóm không ai được quyền định nghĩa "đúng format". Thiếu TA thì không có đáp án để đo AI, và cổng Mức 0 không có người xác nhận |
| 2 | AI Engineer kiêm Evals | Tự tuyển | Có đáp án rồi mới đo được. Chưa có AI chạy thật, mà cổng Mức 1 đòi 0 lần báo Đạt sai trên ít nhất 300 repo. Đây là năng lực lõi nên giữ trong team |
| 3 | Phụ trách dữ liệu / bảo mật | Hợp tác theo đợt | Chỉ cần trước khi đọc repo của học viên ngoài nhóm (lớp thử). Repo chứa họ tên, MSSV, có thể lộ khóa API; IT có thể chặn nếu thiếu quy tắc này |

UX được đẩy ra sau 6 tháng. Lỗi tin AI quá mức ở test ngày 19 nhóm xử lý trước bằng Next Change (thẻ đặt hai tên file cạnh nhau).
