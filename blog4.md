### 10/12/2026

Blog thứ 4 rồi hehe. 

Hiện tại những công việc chính của mình bao gồm reverse, ptich malware, viết report,... đi kèm là nghịch ngợm crack, mod, tooling, research. Về CTF, thời gian gần đây dù không còn tryhard như trước, mình vẫn đánh giá là nó khá quan trọng, thi thoảng chơi cũng giúp mình nắm bắt meta hiện tại thay vì ngồi ngắm AI phân tính mấy con malware được lọ ra từ AI của bọn trẻ con mới tập tành.

![alt text](blog4/image.png)

Dù hứng chịu những ảnh hưởng tiêu cực từ làn sóng AI, tình yêu đối với việc reverse, chọc ngoáy binary của mình vẫn còn đó, chỉ là nó "chuyển trạng thái" như một cách thích nghi tất yếu.

Tìm idea để viết blog mà giờ AI lọ hết tech, đành làm blog mod harness vậy :v dù sao vẫn là sharing.

### REartex

Òm, artex là gì chắc ai cũng biết rồi. nhưng bản gốc chỉ phục vụ cho công việc pentest/redteam, tuy nhiên mình khá ấn tượng với giao diện và cách nó định hình quy trình, hướng tư duy cho agent nên mod lại để phục vụ cho công việc hiện tại.
![alt text](blog4/image-1.png)
Tất nhiên mình cũng dùng agent để reverse từ lâu rồi, dần dần xây dựng bộ skill để AI làm đúng quy trình và viết report chuẩn chỉ. Nhưng vài tháng gần đây có chút bất tiện, các bên anthropic hay openAI để chống distill từ các a china nên đã loại bỏ thinking output, thành ra mình chỉ thấy mỗi đống lệnh chúng chạy khi đang làm. Thành ra là khó follow hơn, nhận mỗi kết quả thì cũng không kiểm soát được chất lượng trong quá trình làm, tốn token làm lại nếu không làm đúng ý. Cứ cần gì lại hỏi thì bất tiện...

Chưa kể đến là còn các vấn đề cố hữu như dính Cyber flag, out context, agent ngu đi mỗi khi compact hoặc đổi session, model...

Và mình thấy artex giải quyết được phần lớn những vấn đề trên. Thấy ngta còn dùng nó với deepseek hay những agent hạng 2 cầm lái để đấm tanh bành các web được là đủ hiểu tiềm năng cỡ nào. 

![alt text](blog4/image-2.png)

Tất nhiên là để công việc hiệu quả thì cũng không cần làm tới mức này, chủ yếu là do chán nên vọc vạch nghịch ngợm, cốt lõi là thêm niềm vui cho công việc như ngồi ngắm flow thay vì chỉ `/goal` và đợi :))

### Những bổ sung cho artex

:D về cơ bản là đập đi xây lại, còn mỗi cái template với cái tên là giống thôi.

