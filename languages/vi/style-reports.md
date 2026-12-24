# Viết báo cáo cụ thể bằng tiếng Việt

Tài liệu này hướng dẫn cách viết bốn loại báo cáo trong nhóm phần mềm: báo cáo tiến độ, báo cáo sự cố, báo cáo kết quả kiểm thử hoặc đo hiệu năng, và báo cáo sau khi làm xong một việc. Tài liệu cũng hướng dẫn cách viết hai loại tin nhắn: xin người phụ trách quyết định, và báo vướng để nhờ giúp. Phần câu chữ và thuật ngữ theo [`style-docs.md`](style-docs.md). Báo cáo gửi trong team thì viết bằng văn nói, theo [mục "Văn nói trong báo cáo, tin nhắn và wiki"](style-docs.md#văn-nói-trong-báo-cáo-tin-nhắn-và-wiki) của file đó. Tài liệu này chỉ nói thêm về một việc: làm sao để báo cáo cụ thể. Cụ thể không có nghĩa là trang trọng: con số, người phụ trách và ngày vẫn viết được bằng câu nói thường.

Một báo cáo cụ thể trả lời được ba câu hỏi của người đọc: chuyện gì đã xảy ra, dựa vào đâu mà biết, và tôi cần làm gì.

## Sáu nguyên tắc

1. **Kết luận lên đầu.** Câu đầu tiên trả lời điều người đọc hỏi. Quá trình và hoàn cảnh để sau. Các bài hướng dẫn tiếng Việt và các chuẩn viết quốc tế đều thống nhất ở điểm này.
2. **Con số thay cho tính từ.** Viết "xong 9/12 task" thay cho "gần xong", viết "p95 giảm từ 820 ms xuống 310 ms" thay cho "nhanh hơn đáng kể". Con số cần đơn vị và cần một mốc để so sánh.
3. **Rõ người, rõ việc, rõ thời hạn.** Mỗi việc cần làm có một người phụ trách và một ngày cụ thể. Chỉ đạo "5 rõ" trong cơ quan nhà nước cũng nói đúng ý này: rõ người, rõ việc, rõ trách nhiệm, rõ thời gian, rõ kết quả.
4. **Tách điều đã thấy khỏi điều mình đoán.** "Crash 3 lần trong 50 lần chạy" là điều đã thấy. "Có thể do race condition ở cache" là suy đoán. Viết hai ý ở hai câu khác nhau, và ghi rõ câu nào là suy đoán.
5. **Nói rõ đã kiểm chứng đến đâu.** Có ba mức khác nhau: đã xong và đã kiểm chứng, đã xong nhưng chưa kiểm chứng, và chưa xong. Khi báo "đã sửa xong", hãy viết luôn đã kiểm tra bằng cách nào. Chưa tái hiện được lỗi thì chưa nên kết luận là đã sửa xong.
6. **Tin xấu cũng phải báo.** Việc trễ, bước bị bỏ qua và lần chạy thất bại đều thuộc về báo cáo. Vấn đề không được báo sẽ lớn dần cho tới khi không còn sửa kịp.

## Tự kiểm tra từng câu

Sau khi viết xong, đọc lại từng câu và hỏi:

| Câu hỏi | Nếu chưa đạt |
|---|---|
| Con số có đơn vị và có mốc so sánh chưa? | Thêm giá trị trước đó hoặc mục tiêu: "từ 840 ms xuống 400 ms" |
| Việc cần làm có tên người phụ trách chưa? | Ghi một người hoặc một nhóm |
| Thời gian có phải ngày giờ cụ thể không? | Thay "sắp tới", "sớm" bằng "trước 17h ngày 12/11" |
| Câu có nói ai hoặc cái gì đã làm không? | Thêm chủ ngữ: "job deploy đã đổi config" |
| Người đọc có biết khi nào việc này được coi là xong không? | Viết trạng thái kết thúc: "alert khi tỷ lệ lỗi trên 1%" |
| Nếu là lời báo "đã xong", đã nói kiểm chứng bằng cách nào chưa? | Thêm "42/42 unit test passed", hoặc ghi "chưa kiểm chứng" |
| Đây là điều đã thấy hay điều suy đoán? | Thêm "Đã quan sát:" hoặc "Suy đoán, chưa xác nhận:" |
| Câu có nói phần nào chưa kiểm tra không? | Thêm "Chưa thử trên thiết bị thật" |
| Người đọc có biết họ cần quyết định hay làm gì không? | Thêm một câu nêu việc cần họ làm, kèm hạn |

## Viết chung chung và viết cụ thể

| Chung chung | Cụ thể |
|---|---|
| Gần xong. | Xong 9/12 task. 3 task còn lại dự kiến xong ngày 14/11. |
| Hình như trễ task. | Task xuất hóa đơn trễ 2 ngày so với kế hoạch. Hạn mới là 15/11. |
| Chưa hoàn thành. | Chưa hoàn thành, còn 3/8 endpoint. Nguyên nhân: chờ spec từ đối tác. Ảnh hưởng: lùi ngày test 2 ngày. |
| Đã xử lý nhiều yêu cầu. | Đã xử lý 35 yêu cầu trong tuần. |
| Cần hỗ trợ thêm. | Cần team hạ tầng cấp quyền đọc DB production trước 17h ngày 12/11. |
| Hệ thống gặp sự cố một thời gian. | Checkout lỗi từ 20h05 đến 20h31 ngày 14/11 (giờ Việt Nam). |
| Ảnh hưởng một số người dùng. | 1.240 người dùng gặp lỗi 500, 86 giao dịch thất bại. |
| Sẽ sớm khắc phục. | Dự kiến mở lại giao dịch vào thứ Hai, ngày 18/11. |
| Kết quả test tốt. | 8/10 test case Pass. 2 Fail: 1 Major (thanh toán trả lỗi 500), 1 Minor (giao diện). |
| Còn một số lỗi. | Còn bug #125, mức Major: thanh toán trả lỗi 500. |
| Do lỗi cấu hình. | Service chưa cấu hình graceful shutdown, nên request đang xử lý bị hủy khi deploy. |
| Hiệu năng tăng gấp đôi. | Thông lượng tăng từ 350 lên 700 req/s, đo trên cùng máy 4 vCPU, 200 kết nối đồng thời, chạy 10 phút. |
| Đã tested xong, chạy ổn. | 42/42 unit test passed. Chưa chạy UI test. |
| Sẽ chú ý hơn, kiểm tra kỹ hơn. | Thêm bước kiểm tra tự động: từ chối config có khóa lạ. |
| Đang kiểm tra, có gì báo sau. | Đang kiểm tra. Sẽ cập nhật lúc 20h30. |

## Viết ưu điểm và nhược điểm

Khi so sánh các cách làm, người đọc dựa vào bảng ưu nhược điểm để quyết định. Ba lỗi sau làm bảng mất giá trị:

| Lỗi | Ví dụ | Cách viết |
|---|---|---|
| Ghi một điều không phải nhược điểm | "Phải viết thêm một API, bên tích hợp phải tự gọi." | Nhược điểm là hậu quả xấu cho người dùng hoặc cho hệ thống. Công sức phải làm thêm không phải nhược điểm. Nếu không có nhược điểm thì ghi "Không có". |
| Ghi ưu điểm hoặc nhược điểm khi chưa kiểm tra | "Thời gian mở app không đổi so với cách đang dùng." (chưa đo) | Đối chiếu code hoặc số đo trước khi viết. Chỉ cần sai một ô là người đọc không còn tin cả bảng. |
| Số liệu mơ hồ hoặc nói quá | "Người dùng phải chờ hàng chục giây." | Ghi mức có căn cứ: "Người dùng phải chờ lâu hơn, có thể hơn 10 giây." Nếu đã đo thì ghi số đo và thiết bị đo. |

## Những từ nên thay bằng số liệu

**Từ chỉ lượng và thời gian mơ hồ.** "Một số", "khá nhiều", "đáng kể", "phần lớn", "gần xong", "sắp tới", "sẽ sớm". Trong văn thường, các từ này rất phổ biến và không có gì sai. Trong báo cáo, người đọc cần con số để quyết định, nên hãy thay bằng số lượng hoặc ngày giờ.

**Lối văn báo cáo hành chính.** "Cơ bản hoàn thành", "về cơ bản", "tích cực triển khai", "kịp thời", "đẩy mạnh", "quyết liệt", "trong thời gian tới". Trong 108 bài viết tay của lập trình viên Việt (xem [`evidence.md`](evidence.md)), mỗi cụm này chỉ xuất hiện ở 0–1 bài. Chúng làm báo cáo kỹ thuật nghe như văn bản hành chính, và không cho người đọc biết thêm điều gì.

**"Chưa" đi kèm từ giảm nhẹ.** "Chưa hoàn thành tốt một số nhiệm vụ", "chưa thực sự ổn định", "chưa được cải thiện đáng kể". Cách nói này làm mờ một kết quả không đạt. Hãy nói thẳng và kèm số: "không đạt mục tiêu 250 ms, p95 hiện là 400 ms".

**Lời khẳng định không kèm cách kiểm chứng.** "Chạy ổn", "hoạt động tốt", "không có vấn đề gì", "đã tested xong". Hãy viết đã kiểm tra bằng cách nào, hoặc ghi rõ là chưa kiểm tra.

## Nói rõ mình chắc đến đâu

Người đọc hiểu các từ chỉ khả năng rất khác nhau. Trong một nghiên cứu của tình báo Mỹ, cùng một cụm "khả năng đáng kể" được người đọc hiểu là từ 20% đến 80%. Vì vậy mỗi nhận định chưa chắc nên kèm căn cứ, và kèm con số nếu có.

| Mức | Cách viết | Ví dụ |
|---|---|---|
| Đã xác nhận | Nêu cách xác nhận | Đã xác nhận nguyên nhân: tái hiện được lỗi khi tắt graceful shutdown. |
| Nhiều khả năng | Nêu căn cứ | Nhiều khả năng do cache: lỗi chỉ xuất hiện khi bật cache (4/20 request). |
| Có thể | Nêu căn cứ và điều chưa kiểm tra | Có thể do phiên bản client cũ. Chưa kiểm tra log phía client. |
| Chưa rõ | Nói thẳng, kèm bước tiếp theo | Chưa xác định được nguyên nhân. Đang đọc log của gateway. |

Với thời hạn, viết "dự kiến" kèm ngày: "dự kiến xong ngày 14/11". Với số ước lượng, viết "khoảng" kèm số: "khoảng 100 đơn hàng".

## Báo cáo tiến độ

Các phần, theo thứ tự:

1. **Tóm tắt:** một hoặc hai câu về tình trạng chung so với kế hoạch.
2. **Cần quyết định hoặc cần hỗ trợ:** cần gì, từ ai, trước lúc nào. Phần này đặt gần đầu để không bị bỏ sót.
3. **Đã xong:** viết kết quả, không viết hoạt động. "Fixed crash khi login" thay cho "làm việc với bug login".
4. **Đang làm:** còn lại bao nhiêu việc, dự kiến xong khi nào. Nếu trễ thì nêu lý do.
5. **Vấn đề:** mỗi vấn đề kèm hướng giải quyết và hạn xử lý.
6. **Kế hoạch kỳ tới.**

Dùng "9/12 task" thay cho "75%" khi có thể: người đọc thấy ngay còn lại mấy việc. Một task chỉ tính là xong khi đã xong hẳn, không tính "xong 90%".

```markdown
## Báo cáo tuần 45 (04/11 – 08/11/2026)

**Tóm tắt:** Sprint 14 xong 9/12 task, chậm 2 ngày so với kế hoạch vì chờ spec từ đối tác.

**Cần hỗ trợ:** Cần team hạ tầng cấp quyền đọc DB production trước 17h ngày 12/11.
Nếu chậm hơn, ngày test tích hợp sẽ lùi tương ứng.

### Đã xong
- Tích hợp đăng nhập bằng Apple (PR #128), đã merged và chạy trên staging.
- Fixed crash khi token hết hạn: 42/42 unit test passed.

### Đang làm
- API xuất hóa đơn: xong 5/8 endpoint. 3 endpoint còn lại dự kiến xong ngày 14/11.

### Vấn đề
- Staging hết dung lượng đĩa. Hướng giải quyết: dọn log cũ trong tuần này,
  rồi tăng đĩa lên 200 GB. Người phụ trách: An. Hạn: 13/11.

### Kế hoạch tuần tới
- Hoàn thành 3 endpoint còn lại. Bắt đầu test tích hợp ngày 18/11.
```

## Báo cáo sự cố

Các phần, theo thứ tự:

1. **Tóm tắt:** chuyện gì xảy ra, từ lúc nào đến lúc nào, do đâu.
2. **Ảnh hưởng:** bao nhiêu người dùng, bao nhiêu giao dịch, bao lâu. Nêu cả phần không bị ảnh hưởng.
3. **Dòng thời gian:** ít nhất bốn mốc là lúc xảy ra, lúc phát hiện, lúc bắt đầu xử lý, lúc khắc phục xong. Ghi rõ múi giờ.
4. **Phát hiện:** nhờ alert hay nhờ người dùng báo, và sau bao lâu.
5. **Nguyên nhân gốc rễ:** nguyên nhân trực tiếp, nguyên nhân gián tiếp, và lý do sâu hơn khiến lỗi lọt qua được.
6. **Bài học:** điều gì làm tốt, điều gì chưa tốt, chỗ nào gặp may.
7. **Hành động ngăn tái diễn:** mỗi hành động bắt đầu bằng động từ, có trạng thái hoàn thành kiểm tra được, có người phụ trách và hạn.

Ba điều cần giữ khi viết:

- **Không đổ lỗi.** Báo cáo sự cố không phải bản kiểm điểm. Trong phần kể lại, hãy gọi theo vai trò ("kỹ sư on-call") và theo hệ thống, không gọi tên người. Tên người chỉ xuất hiện ở cột người phụ trách hành động.
- **Không nhận "sẽ cẩn thận hơn" làm hành động.** Một hành động dựa vào việc ai đó nhớ kiểm tra thì sẽ lại sót. Hãy thay bằng một bước kiểm tra tự động hoặc một alert.
- **Dùng đúng mức độ.** Chỉ viết "sập" hay "ngừng dịch vụ" khi toàn bộ dịch vụ ngừng. Nếu 31% request lỗi thì viết "31% request lỗi".

Trong lúc đang xử lý, mỗi lần cập nhật nên có ba ý: đã biết gì, đang làm gì, bao giờ cập nhật tiếp. Ví dụ: "Đã tìm ra nguyên nhân: deadlock ở DB. Đang viết script xử lý. Dự kiến 20 phút nữa xong, sẽ cập nhật lúc 20h40."

```markdown
## Báo cáo sự cố: mất trạng thái đơn hàng khi deploy order-service

**Tóm tắt:** Từ 20h05 đến 20h08 ngày 14/11/2026 (giờ Việt Nam), khoảng 100 đơn hàng
bị mất trạng thái trong lúc deploy order-service. Nguyên nhân: service chưa cấu hình
graceful shutdown.

**Ảnh hưởng:** Khoảng 100 đơn hàng phải khôi phục thủ công, mất 4 giờ.
Không mất dữ liệu thanh toán. Các service khác không bị ảnh hưởng.

### Dòng thời gian (giờ Việt Nam, UTC+7)
- 20h00: bắt đầu deploy.
- 20h05: request đang xử lý bị hủy khi pod cũ tắt.
- 20h12: phát hiện qua phản ánh của bộ phận chăm sóc khách hàng.
- 20h20: kỹ sư on-call rolled back.
- 20h31: xác nhận đơn hàng mới được xử lý bình thường.

### Nguyên nhân gốc rễ
- Trực tiếp: pod bị tắt ngay khi nhận SIGTERM, không chờ request đang chạy.
- Gián tiếp: không có alert cho đơn hàng mất trạng thái, nên phát hiện chậm 7 phút.
- Gốc rễ: checklist deploy không có bước kiểm tra cấu hình shutdown.

### Hành động ngăn tái diễn
| Hành động | Người phụ trách | Hạn |
|---|---|---|
| Bật graceful shutdown với thời gian chờ 30 giây cho order-service | Lan | 18/11 |
| Thêm alert khi có trên 50 đơn hàng lỗi trong 1 phút | Minh | 20/11 |
| Thêm bước kiểm tra cấu hình shutdown vào pipeline deploy | Lan | 25/11 |
```

## Báo cáo kết quả kiểm thử hoặc đo hiệu năng

Các phần, theo thứ tự:

1. **Kết luận:** trả lời thẳng câu người đọc hỏi, ví dụ đã đủ điều kiện release chưa.
2. **Phạm vi:** đã kiểm tra gì, không kiểm tra gì, và phần nào không kiểm tra được.
3. **Môi trường và cách đo:** máy, phiên bản, dữ liệu, số lần chạy. Người khác phải chạy lại được.
4. **Kết quả:** số tuyệt đối kèm đơn vị, kèm mốc so sánh. Với phép đo, thêm độ dao động.
5. **Kết quả xấu:** chỗ chậm đi, chỗ tốn thêm tài nguyên, trường hợp không cải thiện.
6. **Nhận định:** ghi rõ đây là suy đoán nếu chưa kiểm chứng.
7. **Đề xuất:** việc cần làm tiếp.

Tên trạng thái và chỉ số giữ tiếng Anh như cách dev vẫn dùng: Pass, Fail, Blocked, Critical, Major, Minor, p95, throughput. Đơn vị và phần giải thích viết tiếng Việt.

Khi báo một tỷ lệ, luôn kèm số gốc. "Nhanh hơn 40%" chưa đủ, hãy viết "thời gian build giảm từ 10 phút xuống 6 phút (40%)".

Riêng khi kết quả là tất cả hoặc không lượt nào thì viết bằng lời: "chặn được trên mọi lượt test" thay cho "10/10 lượt", "không đạt lượt nào" thay cho "0/10 lượt". Kết quả một phần thì vẫn ghi số kèm số gốc: "đạt 9/10 lượt test".

Ô nhận xét trong bảng kết quả viết bằng lời của người làm test, mỗi ý một dòng ngắn nói kết quả và lý do: "Ảnh bị mờ nên model bắt được." Khi nhiều dòng của bảng có cùng loại nhận xét thì dùng chung một khuôn và một thứ tự, ví dụ dòng đầu nói lượt đã qua bước nào, dòng sau nói bước nào chặn và vì sao. Đừng thêm mã lỗi đó thuộc nhóm nào, người dùng có được làm lại không, hay bước kiểm tra nào chưa chạy. Khi số lượt chưa đủ để kết luận thì mục kết luận ghi "Chưa có kết luận", còn điều quan sát được thì ghi vào cột nhận xét.

```markdown
## Kết quả đo parser v2

**Kết luận:** Parser v2 nhanh gấp 2,1 lần v1 trên dữ liệu production và cho kết quả giống hệt.
Đề xuất bật v2 cho file dưới 40 MB.

**Phạm vi:** Đã đo file từ 4 KB đến 48 MB. Chưa đo trên Windows và chưa đo file trên 50 MB.

**Cách đo:** Chạy mỗi parser 30 lần trên MacBook Air M2, macOS 15.1, commit 4f2a9c, bản release.
Dữ liệu: 1.200 file lấy mẫu từ log production tháng 2/2026.

**Kết quả:** Thời gian parse trung vị giảm từ 840 ms (v1) xuống 400 ms (v2).
Một nửa số lần chạy của v2 nằm trong khoảng 370–450 ms.

**Kết quả xấu:** Bộ nhớ tăng 12%, từ 210 MB lên 235 MB. File trên 40 MB không nhanh hơn.

**Nhận định:** Phần nhanh hơn có thể đến từ tokenizer mới. Chưa profile để xác nhận.

**Chạy lại:** `make bench CORPUS=prod-2026-02` tại commit 4f2a9c.
```

### Viết một phát hiện

Một phát hiện trong báo cáo kiểm thử gồm ba phần trong cùng một ý: điều đã thấy, điều đó lệch với gì, và nên làm gì.

- **Lệch tài liệu thì viết theo khuôn "mặc dù tài liệu ghi X, nhưng thực tế Y".** Người đọc thấy ngay chỗ lệch so với điều hai bên đã thống nhất: "Mặc dù tài liệu API ghi lỗi 429 là khoá token, nhưng gửi tiếp request bằng token đó thì server vẫn xử lý bình thường."
- **Đề xuất đi kèm ngay trong ý đó, bằng "nên":** "Đã khoá thì nên từ chối luôn mọi request sau đó." Không gom đề xuất ra một mục riêng ở cuối, vì người đọc phải dò lại xem đề xuất nào ứng với phát hiện nào.
- **Chỉ ghi lỗi của thành phần đang được kiểm thử.** Thành phần ngoài phạm vi, hoặc chưa làm xong, thì chỉ nhắc như một điều kiện: "nếu client gửi lại thì server vẫn nhận". Đừng viết thành lỗi của nó, vì đợt kiểm thử không đo thành phần đó.
- **Trong tin nhắn gửi trong team, ý kiến riêng mở đầu bằng "em thấy" hoặc "mình thấy",** để tách khỏi phần đã đo: "phần này em thấy backend cũng nên chặn luôn".

| Viết chưa rõ | Viết rõ |
|---|---|
| Server chưa khoá token sau khi trả 429. | Mặc dù tài liệu API ghi lỗi 429 là khoá token, nhưng gửi tiếp request bằng token đó thì server vẫn xử lý bình thường. Đã khoá thì nên từ chối luôn mọi request sau đó. |
| Client cho gửi lại nên request lọt qua. | Nếu client cho gửi lại thì server vẫn nhận, và request đó lọt qua. |

## Báo cáo sau khi làm xong một việc

Loại này dùng khi một kỹ sư hoặc một AI agent báo lại kết quả cho người giao việc. Người đọc thường không theo dõi quá trình làm, nên báo cáo phải tự đủ nghĩa.

Các phần, theo thứ tự:

1. **Kết quả:** câu đầu tiên nói việc đã xong đến đâu.
2. **Đã kiểm chứng:** kiểm tra gì, bằng cách nào, kết quả ra sao.
3. **Chưa kiểm chứng:** phần nào chưa thử.
4. **Chưa làm, bỏ qua hoặc thất bại:** kèm lý do.
5. **Đã thay đổi gì:** kể cả những thay đổi nhỏ ngoài yêu cầu.
6. **Cần người đọc quyết định gì.**
7. **Bước tiếp theo.**

Ba lỗi hay gặp ở loại báo cáo này: báo "đã xong" khi chưa kiểm chứng, không nhắc tới bước đã bỏ qua, và chỉ kể thay đổi lớn mà bỏ sót thay đổi nhỏ. Trước khi gửi, hãy đối chiếu từng lời khẳng định với một kết quả mình thật sự đã thấy.

```markdown
Đã sửa crash khi login: app không còn crash khi token hết hạn.

**Đã kiểm chứng:** Tái hiện được crash trước khi sửa, sau khi sửa thì không còn.
42/42 unit test của phần auth passed.

**Chưa kiểm chứng:** Chưa thử trên thiết bị thật và chưa thử trên iOS 17.

**Bỏ qua:** Chưa chạy script migration vì không kết nối được DB staging.

**Đã thay đổi:** Sửa phần kiểm tra token trong `AuthSession.swift` và thêm một file test.
Ngoài yêu cầu, tôi đổi tên một hàm private cho dễ đọc.

**Cần bạn quyết định:** Khi token hết hạn, app nên đăng xuất hay tự làm mới token?

**Bước tiếp theo:** Chạy UI test trên thiết bị thật trước khi release.
```

## Tin nhắn xin quyết định

Loại này dùng khi bạn cần người phụ trách chọn có làm một việc hay không, thường qua chat hoặc comment trên ticket. Người đọc chỉ cần đủ thông tin để trả lời "có" hoặc "không". Vì vậy tin nhắn chỉ nói ba điều: cách làm bạn đề xuất giải quyết được gì, nó khác hệ thống hiện tại ở đâu, và với mỗi câu trả lời thì bạn sẽ làm gì.

AI hay viết loại tin nhắn này như một báo cáo, vì coi người đọc là người cần thuyết phục. Ví dụ dưới đây là tin nhắn hỏi sếp có thêm bước bắt ảnh lóa hay không. Bản đầu do AI viết, bản sau do kỹ sư viết lại:

```text
Lỗi này có thể sửa bằng cách thêm một bước đo vùng sáng chói bằng xử lý ảnh, chạy song song
với model. Hiện tại hệ thống chỉ dùng model nên không bắt được ảnh của QA. Đoạn code đo vùng
sáng đã có sẵn và từng được dùng trước 8/2023. Em test thử thì bắt được ảnh của QA, và không
báo nhầm thêm ảnh nào trong 108 ảnh test.

Nếu anh đồng ý thêm bước này thì em sửa. Nếu không thì em comment lên ticket là lỗi do giới
hạn của model.
```

```text
Cái này có một cách fix là thêm một bước check bằng logic xử lý ảnh để bắt ảnh lóa rõ, hiện
tại chỉ dùng model. Anh đồng ý thêm bước này thì em thêm, còn không thì em comment lên ticket
là do giới hạn của model.
```

| Lỗi | Chỗ sai trong bản AI viết | Cách viết |
|---|---|---|
| Đưa bằng chứng khi chưa ai hỏi | "Đoạn code đo vùng sáng đã có sẵn và từng được dùng trước 8/2023", "không báo nhầm thêm ảnh nào trong 108 ảnh test" | Bỏ đi. Người đọc hỏi "làm có tốn công không?" hay "có báo nhầm không?" thì trả lời sau. |
| Tả cơ chế thay vì kết quả | "đo vùng sáng chói bằng xử lý ảnh, chạy song song với model" | Nói bước đó bắt được gì: "để bắt ảnh lóa rõ". Giữ chữ "rõ", vì nó cho biết bước này không bắt mọi ảnh lóa. Bỏ chữ đó là hứa nhiều hơn điều làm được. |
| Giọng văn bản trong tin nhắn chat | "Lỗi này có thể sửa bằng cách...", hai câu "Nếu anh đồng ý... Nếu không thì..." | Viết như khi nhắn đồng nghiệp: "Cái này có một cách fix là...". Gộp hai lựa chọn vào một câu: "..., còn không thì...". |

Báo cáo sau khi làm xong một việc thì phải nói đã kiểm chứng bằng cách nào, vì người đọc dựa vào đó để tin rằng việc đã xong. Tin nhắn xin quyết định thì khác: người đọc chưa cần bằng chứng để trả lời "có" hay "không", nên bạn giữ bằng chứng lại cho tới khi họ hỏi.

## Tin nhắn báo vướng và nhờ giúp

Loại này dùng khi công việc bị vướng ở một chỗ bạn không có quyền xử lý, và bạn cần tìm đúng người để nhờ. Tin nhắn gồm ba đoạn văn xuôi, mỗi đoạn một hai câu:

1. Đang vướng gì, và vì thế công việc bị ảnh hưởng ra sao.
2. Gỡ bằng cách nào, kèm link vào thẳng trang cần thao tác.
3. Bạn đã thử tới đâu, rồi hỏi một câu mà người đọc trả lời được ngay.

AI hay viết loại này thành một bản thông báo có tiêu đề và gạch đầu dòng. Ví dụ dưới đây là tin nhắn về việc hết lượt build trên CI. Bản đầu do AI viết, bản sau là bản gửi đi:

```text
Mọi người ơi, về chuyện CI giới hạn lượt build: muốn có thêm lượt thì công ty phải đăng ký với
nhà cung cấp, và chỉ admin mới đăng ký được.

**CI đang giới hạn gì**
- Bị giới hạn: build trên máy macOS, tối đa 50 lượt mỗi ngày.
- Không bị giới hạn: build trên máy Linux.

**Đăng ký gói nào, ở đâu**
Vào https://ci.example.com/plans rồi chọn một trong hai gói:
- Gói Team: 200 lượt mỗi ngày, duyệt trong 2 ngày.
- Gói Business: không giới hạn, cần giấy tờ của công ty, duyệt trong 2 tuần.

**Việc cần làm**
Nhờ admin đăng ký giúp. Phần mô tả nhu cầu trong đơn thì mình viết.
```

```text
Các anh ơi, về việc build app trên CI: hiện tại cứ hết 50 lượt trong ngày là CI chặn luôn. Vì vậy
bản vá buổi chiều em phải build trên máy em, không thể ổn định như build trên CI được.

Thực ra bên CI vẫn cho thêm lượt, nhưng phải đăng ký và được duyệt qua link:
https://ci.example.com/plans/team/apply

Em thử đăng ký bằng tài khoản cá nhân thì được rồi, còn tài khoản công ty thì phải là admin mới
đăng ký được. Cho em hỏi admin là bên nào để em liên hệ nhờ đăng ký ạ.
```

| Lỗi | Chỗ sai trong bản AI viết | Cách viết |
|---|---|---|
| Chia mục như tài liệu | Ba tiêu đề in đậm, mỗi mục một danh sách | Viết văn xuôi, nối ý bằng "vì vậy", "thực ra", "còn". Người đọc lướt một lần trên điện thoại là hiểu. |
| Kể hết những gì tra được | So sánh hai gói, thời gian duyệt, máy nào không bị giới hạn | Bỏ đi. Người phụ trách hỏi tới thì trả lời sau. |
| Link tới trang chung rồi dặn chọn tiếp | "Vào https://ci.example.com/plans rồi chọn một trong hai gói" | Tìm link vào thẳng trang cần thao tác, để người đọc bấm một lần là tới. |
| Nhờ mà không nói đã thử gì | "Nhờ admin đăng ký giúp." | Nói đã thử tới đâu và vướng ở đâu, rồi hỏi một câu cụ thể: "Cho em hỏi admin là bên nào". |
| Nhận việc thay người gửi | "Phần mô tả nhu cầu trong đơn thì mình viết." | Chỉ ghi việc mà người gửi đã nói là sẽ làm. |
| Xưng hô không hợp người nhận | "Mọi người ơi", "mình", trong khi người gửi nhắn cho các anh trong team | Xưng hô tuỳ ngữ cảnh: ai gửi, gửi cho ai, ở kênh nào. Ở ví dụ này là "Các anh ơi" và "em". Nhắn cho người khác thì đổi theo, đừng lấy một kiểu dùng cho mọi tin nhắn. |

Người gửi đã viết nháp thì sửa trên bản nháp đó: giữ thứ tự ý và cách nói của họ, sửa chính tả, thêm phần còn thiếu. Câu nói thẳng về ảnh hưởng như "không thể ổn định như build trên CI được" thì giữ nguyên, đừng làm nhẹ đi.

## Thời gian và số

- Viết giờ theo kiểu 24 giờ: "20h05" hoặc "20:05", kèm ngày.
- Báo cáo sự cố ghi múi giờ một lần ở đầu dòng thời gian: "(giờ Việt Nam, UTC+7)".
- Dùng ngày cụ thể thay cho "tuần sau", "sắp tới", "gần đây". Báo cáo còn được đọc lại nhiều tuần sau đó.
- Ghi rõ số liệu được chốt lúc nào khi con số còn thay đổi: "tính đến 17h ngày 12/11".

## Kiểm tra bằng linter

```bash
python3 scripts/ste-lint.py --lang vi --profile report bao-cao.md
```

Profile `report` giữ mọi thiết lập của profile `docs` và cảnh báo thêm ba nhóm: từ chỉ lượng mơ hồ (`vague-quantity`), thời gian mơ hồ (`vague-time`), và lời khẳng định không kèm cách kiểm chứng (`unverified-claim`). Lối văn hành chính (`officialese`) được cảnh báo ở mọi profile. Linter không biết con số có đúng hay không, và không biết báo cáo có thiếu phần nào không. Hai việc đó người viết phải tự kiểm tra.

## Nguồn tham khảo

Các trích dẫn do công cụ đọc web trả về và chưa được đối chiếu lại từng chữ, nên tài liệu này chỉ thuật lại ý, không trích nguyên văn.

**Cách người Việt viết báo cáo**

- Le Thi Ha, ["Kỹ năng báo cáo và liên lạc"](https://viblo.asia/p/ky-nang-bao-cao-va-lien-lac-xQMGJDNdkam), Viblo, 2016: trình bày từ kết luận, dùng con số, tách sự thật khỏi cảm nhận, báo cả việc sai.
- Phan Duy Van, ["Chia sẻ kinh nghiệm viết báo cáo"](https://viblo.asia/p/chia-se-kinh-nghiem-viet-bao-cao-RQqKLeomZ7z), Viblo, 2020: tránh "gần xong", "hình như trễ", đặt điều được hỏi lên đầu.
- Thuy Coi, ["Cách viết báo cáo công việc hiệu quả"](https://viblo.asia/p/cach-viet-bao-cao-cong-viec-hieu-qua-naQZRxWQ5vx), Viblo, 2019: các phần của báo cáo định kỳ, vấn đề tồn đọng kèm hạn xử lý.
- MISA AMIS, ["7 mẫu báo cáo công việc"](https://amis.misa.vn/33156/bao-cao-cong-viec/): việc chưa hoàn thành cần trạng thái, nguyên nhân, ảnh hưởng và ngày dự kiến xong.
- Trang Can, ["Cách báo cáo sự cố và mindset về cách phòng tránh lặp lại sự cố"](https://viblo.asia/p/cach-bao-cao-su-co-va-mindset-ve-cach-phong-tranh-lap-lai-su-co-ma-engineer-nen-biet-1VgZv6ErZAw), Viblo, 2021: bốn mốc thời gian, ba tầng nguyên nhân, không đổ lỗi, không nhận "chú ý hơn" làm đối sách.
- Huy Hoàng, ["Bí kíp sinh tồn khi chạy production"](https://viblo.asia/p/tam-su-code-bi-kip-sinh-ton-khi-chay-production-kich-ban-xu-ly-khung-hoang-tu-so-0-ymJXDQYPJkq), Viblo: cách cập nhật trong lúc xử lý sự cố, hành động có ngưỡng cụ thể.
- Hưng Phạm, ["Cả trăm đơn hàng bốc hơi chỉ trong 3 phút"](https://viblo.asia/p/ca-tram-don-hang-boc-hoi-chi-trong-3-phut-tat-ca-vi-mot-dong-config-bi-quen-oK9VygxdJQR), Viblo, 2025: bài kể lại một sự cố thật, là cơ sở cho ví dụ ở trên.
- Better Bytes Academy, ["Báo cáo kết quả kiểm thử"](https://viblo.asia/p/bao-cao-ket-qua-kiem-thu-buc-tranh-toan-canh-cho-team-WR5JR9zr4Gv), Viblo, 2025: kết luận là câu trả lời "đã sẵn sàng release chưa".
- Chu Ngọc Cường, ["Thay 'chưa' bằng 'không'"](https://vnexpress.net/thay-chua-bang-khong-3081888.html), VnExpress, 2014: phê bình lối dùng "chưa" để giảm nhẹ.
- Hà Vũ, ["Nhiều khoảng trống từ báo cáo chống lãng phí"](https://vneconomy.vn/nhieu-khoang-trong-tu-bao-cao-chong-lang-phi.htm), VnEconomy, 2018: báo cáo bị phê bình vì chung chung, thiếu số liệu.
- Lê Ngọc Hồng, ["Chuẩn hóa công tác soạn thảo văn bản báo cáo"](https://www.quanlynhanuoc.vn/?p=13453), Tạp chí Quản lý nhà nước, 2021: số liệu phải thống nhất đơn vị và có thời điểm chốt.

Chưa tìm thấy báo cáo sự cố công khai nào của một công ty Việt Nam. Phần báo cáo sự cố vì thế dựa trên các bài hướng dẫn và một bài kể lại sự cố, chưa dựa trên báo cáo thật.

**Thông lệ quốc tế**

- Google, [SRE Book: Postmortem Culture](https://sre.google/sre-book/postmortem-culture/) và [Example Postmortem](https://sre.google/sre-book/example-postmortem/), cùng [SRE Workbook, chương 10](https://sre.google/workbook/postmortem-culture/): các phần của postmortem, hành động có trạng thái kết thúc kiểm tra được và một người phụ trách.
- Atlassian, [Incident Management Handbook](https://pages.eml.atlassian.com/rs/594-ATC-127/images/Atlassian-incident-management-handbook-.pdf): dòng thời gian ghi múi giờ, gọi theo vai trò.
- PagerDuty, [Postmortem guide](https://docs.pagerduty.com/ops-guides/postmortem-best-practices/step-by-step): hành động bắt đầu bằng động từ, dùng đúng từ chỉ mức độ.
- Sherman Kent, ["Words of Estimative Probability"](https://www.cia.gov/resources/csi/static/Words-of-Estimative-Probability.pdf), CIA, 1964: người đọc hiểu từ chỉ khả năng rất khác nhau.
- ODNI, [ICD 203 Analytic Standards](https://archive.dni.gov/files/documents/ICD/ICD-203.pdf), 2015: kết luận lên đầu, tách thông tin khỏi nhận định.
- Gernot Heiser, ["Systems Benchmarking Crimes"](https://gernot-heiser.org/benchmarking-crimes.html): số tuyệt đối kèm tỷ lệ, có mốc so sánh, có độ dao động.
- Simon Tatham, ["How to Report Bugs Effectively"](https://www.chiark.greenend.org.uk/~sgtatham/bugs.html), 1999: nêu sự kiện trước, chẩn đoán sau.
- Anthropic, [Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5): báo cáo cuối task mở đầu bằng kết quả, đối chiếu từng lời khẳng định với kết quả đã thấy.
