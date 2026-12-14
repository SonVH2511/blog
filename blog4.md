## 10/12/2026

Blog thứ 4 rồi hehe. 

Hiện tại những công việc chính của mình bao gồm reverse, ptich malware, viết report,... đi kèm là nghịch ngợm crack, mod, tooling, research. Về CTF, thời gian gần đây dù không còn tryhard như trước, mình vẫn đánh giá là nó khá quan trọng, thi thoảng chơi cũng giúp mình nắm bắt meta hiện tại thay vì ngồi ngắm AI phân tích mấy con malware được lọ ra từ AI của bọn trẻ con mới tập tành.

![alt text](blog4/image.png)

Dù hứng chịu những ảnh hưởng tiêu cực từ làn sóng AI, tình yêu đối với việc reverse, chọc ngoáy binary của mình vẫn còn đó, chỉ là nó "chuyển trạng thái" như một cách thích nghi tất yếu.

Tìm idea để viết blog mà giờ AI lọ hết tech, đành làm blog mod harness vậy :v dù sao vẫn là sharing.

## REartex

Trước tiên, mình xin nhấn mạnh một điều rằng harness, plugin, mcp... hay bất cứ thứ gì khác đều chỉ là các nguồn phụ trợ. Chúng làm model hoạt động hiệu quả hơn chứ không làm model thông minh hơn. Nếu ae cầm 1 model china ở đâu đâu rồi đấu vào bộ khung ngon đến mấy mà bản thân nó đọc code còn chẳng ra hồn thì có vẻ không ăn thua đâu. MODEL NGON VẪN LÀ YẾU TỐ QUAN TRỌNG NHẤT, giờ mà được cầm mythos + cvp thì ai quan tâm harness hiện tại là gì nữa, có python + cli là vô địch r. Vậy nên sau khi cài con reartex này và test không ra kết quả mong muốn thì nên cân nhắc nạp tiền nâng cấp model chứ có thể vấn đề không nằm ở harness :D

![alt text](blog4/image-14.png)

Tất nhiên là mình không có mythos. 

Ở thời điểm hiện tại, mình thấy dù các model ngon thật nhưng cũng không phải là vạn năng. Vẫn có những thứ khiến nó bị đánh lừa hay không thể giải quyết nhanh được. Mà bản thân mình ngồi ngắm không thì sẽ khó theo kịp context mà AI đang làm. Nên thứ này được xây dựng để chủ yếu phục vụ vấn đề này, nhìn vào flow các kiểu dễ nắm bắt hơn(hoặc đơn giản là đỡ chán hơn)...

Cái tên này được ghép từ REA + artex. À trước tiên, mình sẽ xác nhận 1 điều rằng, REA là thứ rác rưởi vô dụng, là sản phẩm truyền thông overatted được mấy con vợ nontech tung hô. Trang bị 1 tỉ thứ mà thua con AI cầm mỗi objdump + python. Tuy vậy nó cũng cho mình idea tạo môi trường, tooling để làm ra REartex. 

agent + objdump > agent + REA. change my mind

Òm, artex là gì chắc ai cũng biết rồi. nhưng bản gốc chỉ phục vụ cho công việc pentest/redteam, và mình khá ấn tượng với giao diện và cách nó định hình quy trình, hướng tư duy cho agent nên mod lại để phục vụ cho công việc hiện tại.

![alt text](blog4/image-1.png)

Mình thì bắt đầu dùng agent để reverse từ lâu rồi, dần dần xây dựng bộ skill để AI làm đúng quy trình và viết report chuẩn chỉ. Nhưng vài tháng gần đây có chút bất tiện, các bên anthropic hay openAI để chống distill từ các a china nên đã loại bỏ thinking output, thành ra mình chỉ thấy mỗi đống lệnh chúng chạy khi đang làm. Thành ra là khó follow hơn, nhận mỗi kết quả thì cũng không kiểm soát được chất lượng trong quá trình làm, tốn token làm lại nếu không làm đúng ý. Cứ cần gì lại hỏi thì bất tiện...

Chưa kể đến là còn các vấn đề cố hữu như dính Cyber flag, out context, agent ngu đi mỗi khi compact hoặc đổi session, model...

Và mình thấy artex giải quyết được phần lớn những vấn đề trên. Thấy ngta còn dùng nó với deepseek hay những agent hạng 2 cầm lái để đấm tanh bành các web được là đủ hiểu tiềm năng cỡ nào. 

![alt text](blog4/image-2.png)

Một điều cần xác định trước, để công việc hiệu quả thì cũng không cần làm tới mức này, chủ yếu là do chán nên vọc vạch nghịch ngợm, cốt lõi là thêm niềm vui cho công việc như ngồi ngắm flow thay vì chỉ `/goal` và đợi :))

## From artex to REartex

:D về cơ bản là đập đi xây lại, còn mỗi cái template với cái tên là giống thôi.

### Bổ sung tính năng

Lúc mới kéo `artex` về mình chủ yếu là nghiên cứu cách thức hoạt động rồi tìm cách thay skill với prompt. Làm một lúc mới thấy bản gốc xoay quanh URL, request, proxy... 

còn với RE thì target là binary và các lớp nó bóc ra, hàm nào gọi hàm nào và dữ liệu đi qua đâu. Chỉ đổi cách ra lệnh cho agent mà chỗ lưu kết quả vẫn theo pentest chứ chưa có môi trường, tool, module hỗ trợ save context gì cả. Vậy nên xây thêm 1 vài chức năng và cập nhật lại vài module có sẵn là điều cần thiết.

![alt text](blog4/image-5.png)

### Exploration Graph

Như có đề cập ở trên, lúc các hãng ẩn thinking output đi thì chạy agent kiểu cũ cực kỳ khó chịu — màn hình chỉ trôi một đống lệnh mà méo hiểu gì vì cách reverse dump asm + testing của AI rõ ràng không phải phong cách của con người có thể làm. Nhìn đống script chúng gen ra mà chả hình dung được nó đang làm tới đâu hay có đang đâm đầu vào ngõ cụt không.

Nên mình đưa lên UI hai module hỗ trợ. 

`Binary Topo` là luồng của binary: từ entry qua những stage nào, rẽ ở đâu, checker nằm ở nhánh nào. Bấm vào block thì nhảy tới code tương ứng. Đặt cạnh nhau mới thấy trên những model lởm khi flow của binary đã rõ rồi mà agent vẫn có thể đi lòng vòng ở chỗ khác. Từ đó mà dễ dàng nhận ra vấn đề ở đâu để cải tiến skill/prompt.

![alt text](blog4/image-3.png)

Trên đây là bản đã tối ưu, biểu diễn theo ý đồ của binary/các stage. Bản gốc với ý tưởng xây dựng để quan sát flow chương trình dựa trên nội dung các hàm/method. Trông nó sẽ như hình dưới :)), rõ ràng là không phù hợp bởi các chương trình lớn đều có vô số hàm, giờ mà đòi agent rename/ xác định chuẩn hành vi sẽ cần khá nhiều token đắp vào, không hiệu quả. 

![alt text](blog4/image-7.png)

`Exploration Graph` cho biết agent đang thử giả thuyết gì, đã kết luận được gì và bỏ hướng nào. Cái này thì có sẵn ở artex gốc rồi, tuy nhiên trong quá trình sử dụng thì có vẻ hơi lmao khi cái gì nó cũng đưa vào graph, 

nên tinh chỉnh là ra bản trông dễ chịu hơn chút sau khi đã tối ưu rule tạo node và nội dung bên trong.

![alt text](blog4/image-6.png)

### Multi Harness + MCP Hybrid

Do các model mình sử dụng là gemini trong antigravity. Mà bọn anti này lại không có apikey như các bên khác, chỉ dùng trên platform thôi. Nên khi đấu vào thay cho API key sẽ bị mất luôn phần định nghĩa tool mà REartex vốn tự bơm sẵn cho model nội bộ. 

![alt text](blog4/image-10.png)

Ban đầu mình mở HTTP API rồi cho subagent gọi qua CLI. Chạy được, nhưng subagent ngoài chả biết endpoint hay tên field là gì nên toàn phải mở thẳng source Go ra đọc trước rồi mới rõ cách dùng mà gọi được. Điều này rất tốn tài nguyên khi mỗi lần mở 1 session khác cho subagent chúng lại phải ngồi đọc lại :v

![alt text](blog4/image-8.png)

Khi này mình nảy ra ý tưởng viết 1 bộ MCP để Agent thao tác thẳng với chúng chạy đống code Go kia nữa. Thế là bọc thêm `reartex-mcp` cùng bộ `doc/OpenAPI` để nó tự biết đường dùng.

![alt text](blog4/image-11.png)

#### Miracle mechanic

Vậy là giải quyết được vấn đề. Nhưng vì sao mình lại chọn cách thêm lớp mcp thay vì dùng trực tiếp API key cho nhanh?

Ban đầu mình cấu hình API key trong REartex. Worker gửi luôn danh sách tool với schema cho model, model cần đọc artifact nào thì trả về tool call, phần Go trong REartex chạy lệnh đó. Sau này mình muốn dùng cả subagent trong Antigravity nên mở HTTP API cho nó gọi từ terminal. Có sẵn `reartex_cli.py`, còn thiếu lệnh nào thì nó tự gửi request.

![alt text](blog4/image-9.png)

Agent ngoài vẫn đọc được hướng dẫn của REartex. Khác biệt là khi chạy qua MCP, client bên ngoài quyết định hướng dẫn nào được nạp vào context và ở mức ưu tiên nào. Nếu worker dừng giữa chừng, parent vẫn giữ mục tiêu ban đầu và có thể mở task trên REartex để xem subagent đã lưu được gì. Từ đó parent giao phần còn thiếu cho worker mới, hoặc chỉnh lại prompt nếu thấy con trước đi lệch hướng.

Mình cũng không muốn một câu "đã verify" trong chat của tự biến thành sự thật. Fact phải chỉ về lần chạy hoặc nguồn đã tạo ra nó. Flow đánh dấu `confirmed` thì stage và cạnh phải có bằng chứng tương ứng. Còn tìm được input thì phải thử trên checker và có thêm một input sai để đối chiếu. Khi chuyển phiên, `/brain/handoff` mang theo goal, những gì đang làm và phạm vi các hướng đã thử. Agent mới có chỗ để kiểm tra lại, thay vì tin một đoạn tóm tắt nghe rất chắc chắn.

#### Black magic :))

Và điểm mấu chốt mình chọn mô hình này cho REartex chính là khả năng tự mindbreak sub-agent của con gehihi này. đhs agent con bị cyber flag thì agent cha tự prompt khiển agent cho thằng con làm tiếp luôn. Nếu chỉ dùng agent thường để làm thì bị flag là chết thẳng rồi làm gì persistent được như này :))

![alt text](blog4/image-12.png)

## Độ hiệu quả

Thực ra có ngon hay không thì mình chưa dám kết luận do không đủ khả năng test massive được. Ở đây, sau khi vừa test vừa cập nhật skill, tool, quy trình thì mình thấy với gemini mà hiệu quả khá cao, đấm đủ thể loại tricky decoy, algo, unpack themida...Reverse đủ thể loại không bị ảnh hưởng, chỉ mỗi tội là động vào crypto nặng 1 tí là lại gà, cái này khả năng do model, hoặc mình chưa cho đủ tool, hay skill lởm nên việc xử lý còn loằng ngoằng.

![alt text](blog4/image-13.png)

Ctf với tốc độ clear flareon rơi vào khoảng 1 tiếng rưỡi, nhanh ngang hồi mình cầm astra lúc đó. Test các chall rác rác, anti AI cũng ngon ơ, malware cho phân tích từ meo meo cỏ đến mấy con obf nặng cũng được. Tuy vậy, đây mới chỉ là thử nghiệm nhỏ trên gemini, không đánh giá sâu khả năng REartex cung cấp cho agent.

## Vấn đề chưa handle được

tất nhiên, con này mình mới phát triển được 2 tuần nên vẫn còn nhiều vấn đề

- Xử lý Crypto kém(mình nghĩ vấn đề nằm ở model)
- Chưa có sanbox, đang phân tích tĩnh 100% -> tốn token vl, unpack themida mất tận 10p
- Chưa có module quản lý tool/lib. sau cập nhật hay update tool lại tốn công
- Đang có sự khác biệt khá đáng kể giữa dùng APIkey và Agent call mcp vì hiện mình đang focus chủ yếu vào làm mở rộng sang mcp nên không cập nhật cho prompt của call api.(mới phát hiện vài vấn đề khá nghiêm trọng khi cho task continue với agent từ apikey :)) có vẻ sẽ cần fix sớm)
- ...

## Tổng kết

Òm, dù sao cũng chỉ là 1 blog chia sẻ về con harness ngẫu hứng mà dựng lên thôi, đọc giải trí tí đừng quá nặng nề với vài sai sót trong câu từ. Nếu ae có hứng thú thì đây là src, hi vọng mn push issues:

https://github.com/SonVH2511/REartex

Hi vọng bài viết này giúp ích gì đó cho mn :v.

Ở trên có chê REA phế, biết đâu con này còn rác hơn REA thì sao. à thôi dù sao 2 thứ cũng phục vụ những nhu cầu khác nhau :v

<div align="center">Author: SonVH</div>
