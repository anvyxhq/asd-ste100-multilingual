# Văn phong tài liệu và báo cáo tiếng Việt

Tài liệu này hướng dẫn cách **viết mới hoặc viết lại** tài liệu kỹ thuật bằng tiếng Việt, ví dụ README, tài liệu thiết kế, hướng dẫn, changelog, mô tả PR, báo cáo tiến độ, báo cáo sự cố, biên bản họp. Các quy tắc ở đây cũng dùng cho tin nhắn chat và comment trên ticket.

Người đọc là lập trình viên, kỹ sư, PM, QA người Việt. Họ đọc thuật ngữ tiếng Anh hằng ngày. Vì vậy văn bản phải đọc lên như do một kỹ sư Việt viết, không giống bản dịch máy từ tiếng Anh.

> **Không áp dụng cho chuỗi giao diện app** (UI strings, thông báo cho người dùng cuối, App Store). Người dùng cuối không đọc thuật ngữ kỹ thuật, nên app dùng cấu hình riêng.

## Hai mức văn phong

| | `rules.md` — mức Strict | Tài liệu này — mức tự nhiên |
|---|---|---|
| Người đọc | Agent, hệ thống | Người: kỹ sư, PM, QA |
| Loại văn bản | Error message, tool description, chỉ dẫn cho agent | README, tài liệu, mô tả PR, báo cáo |
| Ưu tiên | Một cách hiểu duy nhất | Rõ nghĩa và dễ đọc |
| Câu | Ngắn, mỗi câu một ý | Dài ngắn xen kẽ, nối ý bằng từ nối |
| Chủ ngữ | Luôn nêu, lặp lại danh từ | Lược khi người đọc đã biết đang nói về ai |

Văn bản cho người đọc mà viết theo mức Strict sẽ nghe như văn dịch: câu cụt, chủ ngữ lặp, ý rời rạc. Ở mức tự nhiên, chỉ tách câu hoặc lặp danh từ khi câu đó thật sự có hai cách hiểu.

Có bốn điều mức tự nhiên vẫn giữ nghiêm như mức Strict: không đổi phỏng đoán thành khẳng định ("có thể" vẫn là "có thể"), không thêm thông tin, không dùng từ quảng cáo, viết đủ dấu.

## Kiểm tra trước khi báo xong

Linter chỉ bắt được một phần nhỏ các lỗi trong tài liệu này. Một trang qua được linter vẫn có thể mắc cả chục lỗi mà chỉ người đọc mới thấy. Vì vậy sau khi viết hoặc sửa, hãy đọc lại từng câu và trả lời các câu hỏi sau. Mỗi câu hỏi ứng với một nguyên tắc, không chỉ với các ví dụ trong bảng.

1. Câu đầu của trang có nói trang bàn về cái gì và kết luận là gì không? Câu đó có lặp lại điều tiêu đề đã nói không?
2. Người đọc chưa từng xem code có hiểu mọi từ trong câu này không? Từ nào chưa giải thích, từ nào là tên trong code, từ nào do mình tự đặt hoặc tự viết tắt?
3. Mỗi thứ được nhắc tới có được gọi bằng đúng tên của nó không? Các cụm như "hai hướng kia", "cách đang dùng", "như bây giờ", "cái trên" bắt người đọc tự tìm xem đang nói tới thứ nào.
4. Câu này nói kết quả, hay đang giải thích cách chạy?
5. Điều này mình đã kiểm tra trong code hoặc bằng số đo chưa, hay đang đoán? Hành vi này đã released, đang phát triển hay mới dự kiến, và câu văn có nói rõ điều đó không?
6. Câu này có trả lời điều người đọc hỏi không? Nếu bỏ đi thì người đọc có mất gì không? Đoạn này có đang giải thích điều người đọc đã biết, hoặc điều trang khác đã giải thích không?
7. Câu này mô tả trạng thái hiện tại, hay đang kể lịch sử, tiến độ, ngày tháng?
8. Nếu đây là bản sửa, nó có dài hơn bản trước không? Nếu dài hơn thì mỗi chi tiết thêm vào có trả lời điều người đọc hỏi không? Không trả lời thì bỏ.
9. Chữ trong sơ đồ và bảng đã được rà theo đúng các câu hỏi trên chưa?
10. Số trong câu tóm tắt có khớp với bảng không? Cộng các phần lại có ra tổng không?
11. Bản sửa này có đổi một sự thật nào không? Nếu có thì còn câu nào trong trang vẫn dựa vào điều cũ?
12. Mỗi link đã mở thử chưa, và người đọc có quyền mở link đó không?

## 1. Thuật ngữ: tiếng Anh khi nói về kỹ thuật

Nguyên tắc: **khi nói về kỹ thuật thì dùng thuật ngữ tiếng Anh, còn trong câu thường thì từ tiếng Việt cũng được.**

Một từ thuộc ngữ cảnh kỹ thuật khi nó chỉ một thứ cụ thể trong code, trong hệ thống hoặc trong công cụ: một class, một variable, một permission trong IAM, một error mà function trả về. Cùng từ đó, khi dùng theo nghĩa thông thường để nói chuyện với người đọc, thì viết tiếng Việt vẫn tự nhiên.

| Ngữ cảnh kỹ thuật | Câu thường |
|---|---|
| Function `refresh()` throw error khi token hết hạn. | Nếu gặp lỗi, bạn thử đăng nhập lại. |
| Thêm permission `s3:GetObject` cho role. | Bạn cần có quyền admin để xem trang này. |
| Bảng `users` lưu mỗi user một dòng. | Người dùng sẽ thấy màn hình đăng nhập. |
| Giá trị default của `timeout` là 30 giây. | Ứng dụng mở trang chủ theo mặc định. |

Quy tắc giữ thuật ngữ tiếng Anh áp dụng khi người đọc là dev. Khi viết cho người không chuyên, ví dụ PM, QA hoặc bên kiểm định, hãy ưu tiên tả kết quả bằng lời thường. Chỉ giữ những thuật ngữ người đọc đã quen, và giải thích các thuật ngữ còn lại ở lần dùng đầu tiên.
| Run test trước khi merge. | Chạy lệnh sau để cài đặt. |
| Handle error ở tầng API. | Nhóm đã xử lý xong yêu cầu của khách hàng. |

Trong cùng một tài liệu, một khái niệm ở cùng một ngữ cảnh thì giữ một cách viết. Đừng viết "user" ở câu trước rồi "người dùng" ở câu sau khi cả hai cùng chỉ một dòng trong bảng `users`.

### Luôn viết tiếng Anh

Với các thuật ngữ sau, từ tiếng Việt tương ứng gần như không ai dùng. Số trong ngoặc là số bài có dùng từ đó trong 102 bài viết tay của hai blog lập trình tiếng Việt (xem [`evidence.md`](evidence.md)).

| Viết | Ít gặp hoặc không gặp |
|---|---|
| file (41) | tệp (0), tập tin (0) |
| server (24) | máy chủ (2) |
| database (21) | cơ sở dữ liệu (3) |
| framework (24) | khung (0–1) |
| code (90) | mã nguồn (2) |
| debug (14) | gỡ lỗi (0) |
| module (12) | mô-đun (0) |
| deploy (14) | triển khai (0) |
| class (27) | lớp (5) |
| test (26) | kiểm thử (3) |
| team (31) | nhóm (khoảng 6) |
| array (15) | mảng (3) |
| build (26), API (29), link (26), performance (12) | |

Thuật ngữ Git (commit, branch, merge, pull request, repo) và endpoint, token, callback, middleware, payload cũng viết tiếng Anh.

"Triển khai" vẫn được dùng nhiều, nhưng theo nghĩa "implement": "triển khai phương thức này như sau". "Kiểm tra" cũng vậy, gần như luôn mang nghĩa "check" chứ không phải "test".

### Tiếng Anh khi nói về kỹ thuật, tiếng Việt trong câu thường

| Nhóm | Thuật ngữ tiếng Anh | Từ tiếng Việt dùng trong câu thường |
|---|---|---|
| Code | variable, function, object, method, property, string, library | biến, hàm, đối tượng, phương thức, thuộc tính, chuỗi, thư viện |
| Hệ thống | user, system, error, bug, permission, default, config, data, version | người dùng, hệ thống, lỗi, quyền, mặc định, cấu hình, dữ liệu, phiên bản |
| Sản phẩm | feature, UI, app, project, tool, algorithm | tính năng, giao diện, ứng dụng, dự án, công cụ, thuật toán |
| Thao tác | install, run, handle, support, define, fix, update, design | cài đặt, chạy, xử lý, hỗ trợ, khai báo, sửa, cập nhật, thiết kế |

Đây là lựa chọn riêng của bộ quy tắc này. Trong mẫu 102 bài, nhiều tác giả viết tiếng Việt cho nhóm này ngay cả khi nói về kỹ thuật, ví dụ "biến" (khoảng 22 bài, so với 0 bài viết "variable") hay "chạy" (62 bài, so với 9 bài viết "run"). Nếu nhóm bạn quen viết tiếng Việt thì cứ giữ, miễn là nhất quán. Nếu nhóm bạn đã có bảng thuật ngữ riêng thì theo bảng đó.

### Từ có trong bảng thuật ngữ của các hãng nhưng dev ít dùng

**Từ Việt chuẩn, dùng trong giao diện sản phẩm và văn bản trang trọng:** tệp, máy chủ, cơ sở dữ liệu, kiểm thử, gỡ lỗi, mã nguồn. Các từ này đúng và dễ hiểu. Hãy dùng khi người đọc không phải dev (khách hàng, lãnh đạo), khi viết thông báo cho người dùng cuối, hoặc khi nhóm bạn đã quen. Trong 102 bài viết tay, mỗi từ chỉ xuất hiện ở 0–3 bài.

**Bản dịch ít người dùng:** yêu cầu kéo (pull request), cam kết (commit), điểm cuối (endpoint), mã thông báo (token), gọi lại (callback), khuôn khổ hoặc khung (framework), phần mềm trung gian (middleware), tải trọng (payload). Các từ này không sai: phần lớn là thuật ngữ chính thức trong bảng thuật ngữ của Microsoft. Nhưng dev không quen, và các hãng dịch không thống nhất. Cache là "bộ đệm ẩn" ở Microsoft nhưng "bộ nhớ đệm" ở Apple. Framework là "khuôn khổ" ở Microsoft nhưng "khung" ở Google. "Cam kết" của Microsoft là commit của giao dịch cơ sở dữ liệu, không phải commit của Git.

Nếu bạn viết chuỗi giao diện cho một sản phẩm đã bản địa hóa, hãy theo bảng thuật ngữ của nền tảng đó, không theo phần này.

### Cách viết thuật ngữ tiếng Anh

- Viết thường giữa câu như danh từ chung: "tạo một branch mới", "deploy lên server". Viết hoa tên riêng (GitHub, Swift), từ viết tắt (API, PR) và tên thành phần ("Cache Server").
- Không thêm đuôi số nhiều: "các function", "hai pull request", "44 test". Hơn 90% trường hợp trong mẫu viết như vậy.
- Động từ tiếng Anh đổi theo thì như trong tiếng Anh: việc đã xong dùng dạng quá khứ, ví dụ "đã merged", "đã released", "lỗi này em fixed rồi". Danh từ thì vẫn không thêm đuôi số nhiều. Đây là quy ước riêng của bộ quy tắc này.
- Tên hàm, tên variable, lệnh, đường dẫn: đặt trong backtick, không dịch.
- Lần đầu dùng một thuật ngữ ít quen, chú thích trong ngoặc: "bảo mật 2 lớp (two-factor authentication)". Thuật ngữ dev nào cũng biết thì không cần chú thích.
- Tiêu đề viết bằng tiếng Anh thì giữ cách viết hoa của tiếng Anh.

## 2. Câu văn: viết như người Việt

### Những kiểu câu bị giới ngôn ngữ học phê bình

Các quy tắc trong bảng này đều có nguồn (xem cuối tài liệu).

| Kiểu câu "Tây" | Viết tự nhiên | Cách làm |
|---|---|---|
| Dữ liệu được mã hóa bởi server. | Server mã hóa dữ liệu. / Dữ liệu được server mã hóa. / Dữ liệu do server mã hóa. | Bỏ "bởi". Dùng câu chủ động, hoặc đặt tác nhân trước động từ. |
| Bạn phải nhận được sự cho phép của admin. | Bạn phải được admin cho phép. | Đổi "sự/việc + động từ" thành câu có chủ ngữ và động từ. |
| Cảm ơn sự quan tâm của bạn. | Cảm ơn bạn đã quan tâm. | Như trên. |
| Những lập trình viên Việt thường viết "file". | Lập trình viên Việt thường viết "file". | Bỏ "những/các" khi nói chung chung. |
| Cài gói rồi cấu hình nó. | Cài gói rồi cấu hình. / Cài rồi cấu hình gói. | Không dịch "it" thành "nó". Bỏ đi, hoặc lặp lại danh từ. |
| Request đến từ client. | Request của client. / Client gửi request. | "Đến từ" là cách nói dịch từ "come from". |
| hoàn thành xong, tái tạo lại, tối ưu nhất | hoàn thành, tái tạo, tối ưu | Bỏ từ thừa. |
| Qua bảng 2 cho thấy lỗi tăng. | Bảng 2 cho thấy lỗi tăng. | Không để trạng ngữ đứng thay chủ ngữ. |
| Nếu cổng bị chiếm, service không khởi động. | Nếu cổng bị chiếm thì service không khởi động. | Dùng đủ cặp từ nối: nếu… thì, vì… nên, tuy… nhưng. |

Nguyên nhân, điều kiện và thời gian thường đứng đầu câu: "Vì hết bộ nhớ nên service dừng", "Vào 2 giờ sáng, hệ thống khởi động lại".

Về "được": câu bị động có "được" vẫn là tiếng Việt tự nhiên khi tác nhân đứng trước động từ. Khi không cần nêu ai làm, hãy thử bỏ hẳn "được": "File cấu hình lưu trong thư mục gốc".

### Quy ước riêng của bộ quy tắc này

Các điểm sau chưa tìm thấy nguồn tiếng Việt nào nêu tên. Chúng là quy ước riêng, bạn có thể bỏ qua nếu không hợp.

| Rườm rà | Gọn hơn |
|---|---|
| Library này được sử dụng để xử lý ảnh. | Library này dùng để xử lý ảnh. |
| Tính năng này cho phép bạn xuất PDF. | Bạn có thể xuất PDF bằng tính năng này. |
| Cache đóng một vai trò quan trọng trong hiệu năng. | Cache ảnh hưởng lớn tới hiệu năng. |
| Hàm này trả về giá trị một cách nhanh chóng. | Hàm này trả về giá trị nhanh. |

"Một cách + tính từ" không sai, và các nhà nghiên cứu vẫn dùng. Chỉ bỏ khi câu không đổi nghĩa.

Các cụm này có trong văn viết tay, nhưng hiếm. Ở hai nhóm bài đối chứng trong [`evidence.md`](evidence.md), chúng xuất hiện nhiều hơn từ 2 đến hơn 25 lần. Một nhóm còn có tiêu đề viết hoa mọi chữ và số viết kiểu "1,000". Một văn bản dày đặc các cụm này sẽ đọc lên như bản dịch máy.

### Những chỗ gượng hay gặp khi AI viết tiếng Việt

Các lỗi dưới đây đều do người đọc thật chỉ ra, phần lớn trong chính tài liệu của repo này. Từng chữ trong câu đều đúng, nhưng người Việt không nói như vậy. Linter chỉ bắt được hai kiểu đầu và kiểu cuối cùng, nên sau khi viết xong hãy tự đọc lại theo bảng này.

| Kiểu gượng | Ví dụ | Viết lại |
|---|---|---|
| Dịch sát một câu nói gọn của tiếng Anh | "văn bản mà giọng văn là mục đích", "Mức độ chắc chắn là nội dung", "…là chìa khóa" | Nói ý đó bằng lời bình thường: "những văn bản cần giọng văn riêng", "bỏ chữ 'có thể' là đổi nghĩa câu" |
| Câu cụt kiểu ghi chú | "Muốn thêm một ngôn ngữ? Xem `languages/README.md`.", "MIT — xem LICENSE." | Viết thành câu đầy đủ: "Nếu bạn muốn thêm một ngôn ngữ mới, hãy làm theo hướng dẫn trong `languages/README.md`." |
| Tự ghép ra thuật ngữ mới | "từ chỉ mức độ chắc chắn", "từ rào đón" | Gọi bằng ví dụ: những từ như "có thể", "có lẽ" |
| Dùng thuật ngữ ngữ pháp với người đọc không chuyên | "hư từ", "tình thái" | Giải thích bằng lời thường hoặc nêu ví dụ |
| Tiêu đề và nhãn dịch từng chữ | "Đầu ra sạch", "Hệ quả cho quy tắc", "nằm ở lõi", "số liệu đứng sau quy tắc" | "Kết quả gọn", "Quy tắc cần điều chỉnh", "dùng cho mọi ngôn ngữ", "số liệu làm căn cứ cho quy tắc" |
| Ô bảng và gạch đầu dòng chỉ là chuỗi cụm từ | "Python 3, chỉ dùng standard library, không gọi mạng." | "Một script Python 3 chỉ dùng standard library và không kết nối mạng." |
| Giải thích cơ chế thay vì nói kết quả | "Cache ghi sau khi response đã gửi. Request thứ hai tới trước thì đọc giá trị cũ." | "Sau khi lưu, người dùng có thể thấy dữ liệu cũ trong vài giây." Nói chuyện gì xảy ra trước. Cơ chế để sau, và chỉ viết khi người đọc cần. |
| Vào thẳng chi tiết khi chưa nói tài liệu bàn về cái gì | Trang mở bằng mục "Khi cache hết hạn thì service làm gì", trong khi người đọc chưa biết cache nào | Câu đầu nêu đối tượng và mục đích: "Service lưu kết quả tìm kiếm vào cache trong 5 phút để giảm tải cho database." |
| Câu mục đích lặp lại tiêu đề | Trang tên "Kiểm thử cache khi mất mạng" mở bằng "Team kiểm thử cache khi mất mạng để trả lời câu hỏi: khi mất mạng thì app có hiện dữ liệu cũ thay vì báo lỗi không?" Người đọc bảo: "dài dòng, tiêu đề đã biết rồi". | Chỉ nói điều tiêu đề chưa nói: "Xem app có hiện dữ liệu cũ thay vì báo lỗi không." |
| Dùng từ nội bộ chưa giải thích | "full sync", "cờ dirty", "có gap", "cờ dirty bật thì sync lại" | Từ nào người đọc chưa gặp thì là từ khó, dù là tiếng Anh hay tiếng Việt. Giải thích một lần ở chỗ dùng đầu tiên, hoặc thay bằng kết quả: "dữ liệu đã đổi thì sync lại". |
| Gọi thành phần bằng tên lấy từ code | Tài liệu gọi bộ phận giới hạn số request là "Gatekeeper", vì class trong code tên là `Gatekeeper` | Gọi bằng tên mà ngành vẫn dùng: "Rate limiting". Nếu cần dẫn về code thì ghi tên code trong ngoặc, "Rate limiting (class `Gatekeeper`)", và chỉ ghi như vậy trong tài liệu viết cho dev đọc code. Người đọc báo cáo và tin nhắn không mở code, nên ở đó không ghi tên code, tên field của API hay giá trị cấu hình, kể cả trong ngoặc. Viết "bản bật chặn" thay cho "bản bật chặn (`cacheMode = .strict`)", và "lý do server từ chối" thay cho `reject_reason`. |
| Lẫn lịch sử vào tài liệu mô tả | Khung cảnh báo "lỗi này đã xảy ra tuần trước", dòng "Trạng thái ngày 05/03", mục "Việc tiếp theo", một mục chữ nhắc lại điều sơ đồ đã thể hiện | Tài liệu mô tả chỉ ghi trạng thái hiện tại. Sự cố, tiến độ và việc sắp làm thuộc về báo cáo hoặc ticket. Riêng việc một tính năng đã released hay còn đang phát triển thì phải ghi, vì đó là trạng thái hiện tại. Điều sơ đồ đã thể hiện thì không viết lại bằng chữ. |
| Tiêu đề không nói phạm vi | "Các bước kiểm tra" | "Các bước kiểm tra khi đăng nhập" |
| Tả một thành phần bằng cách nó chạy, không nói việc nó làm | "Health check: mỗi 30 giây, rất nhẹ. Lỗi 3 lần liền thì restart container." | Câu đầu nói nó làm gì, bằng lời thường: "Health check: phát hiện service bị treo." Tần suất, ngưỡng và cơ chế để sau, và chỉ viết khi người đọc cần. |
| Các mục ngang hàng tả lệch kiểu | Một mục tả bằng cơ chế ("mỗi 30 giây, lỗi 3 lần thì restart"), mục bên cạnh tả bằng thời gian chạy ("chạy khoảng 2 phút mỗi đêm") | Các mục ngang hàng dùng chung một khuôn câu: "Health check: phát hiện service bị treo." và "Backup đêm: sao lưu database." Người đọc so được ngay chỗ khác nhau. |
| Giải thích kiến thức nền mà người đọc đã có | Trang về cách triển khai một chuẩn mở bằng đoạn "chuẩn này là gì, ra đời để làm gì", trong khi người đọc là team đang làm theo chuẩn đó và trang cấp trên đã giải thích | Bỏ đoạn đó và vào thẳng phần riêng của trang. AI rất hay mắc lỗi này: cứ nhắc tới một chuẩn, một công nghệ, một khái niệm hay một quy trình là giải thích nó. Chỉ giải thích khi người đọc của trang này chưa biết, và chưa có trang nào khác giải thích. Nếu đã có thì dẫn link. Các bước của một quy trình người đọc vẫn làm hằng ngày cũng là kiến thức nền. Viết cho người làm model thì câu "phải thu thập thêm ảnh bị lóa kiểu này, đánh dấu là 'có lóa', rồi train lại model" chỉ cần là "phải train lại model". |
| Nói lại điều người đọc tự suy ra được | "Lúc phát, tool chèn phụ đề vào video. Video gốc không có phụ đề." | Bỏ câu thứ hai, vì "tool chèn phụ đề" đã cho biết video gốc không có phụ đề. Vế "không có X" đứng cạnh "Y thêm X", hay vế "chứ không phải …", thường chỉ nói lại điều người đọc đã biết. Chỉ giữ khi người đọc dễ hiểu sai. |
| Một ý ghi ở nhiều mục | Khung trạng thái đầu trang ghi "Team đã chốt: cache không đỡ được client đổi IP. Chi tiết ở mục Kết luận.", trong khi mục Kết luận đã nói đúng ý đó | Mỗi ý ghi một lần, ở mục trả lời đúng câu hỏi của ý đó. Kết luận để ở mục Kết luận, khung trạng thái đầu trang không chép lại. |
| Mục đích viết chung chung, không gắn với trang nào | "Người đọc tìm được câu trả lời cho 3 câu hỏi: …" rồi bên dưới là danh sách trang con tự sinh | Lập bảng: mỗi trang đi kèm các câu hỏi mà trang đó trả lời. Không ghi số lượng ("3 câu hỏi"), vì thêm một trang là con số sai. |
| Đặt tên cho một nhóm rồi giải thích nhóm đó trong ngoặc | "Với nhóm request bất thường (client gọi lặp liên tục hoặc gửi payload quá lớn), cache chỉ đỡ được một phần." Người đọc hỏi lại: "là sao?" | Nói thẳng điều xảy ra bằng lời người đọc vẫn nói: "Nếu client gọi lặp liên tục thì cache không đỡ nổi, nên chốt chặn cuối vẫn là rate limit ở gateway." |
| Gọi một bản build bằng cụm mô tả nội bộ | "bản build giao khách" | Gọi bằng tên kỹ thuật mà người ngoài team cũng hiểu, ví dụ "bản release đã đóng gói thành xcframework". |
| Dịch thuật ngữ chuyên môn sang tiếng Việt | "dùng công cụ dịch ngược để đọc file đã built", "nhuộm màu lên khung hình" | Dùng tên chuyên môn mà ngành vẫn nói: "dùng công cụ reverse để đọc file đã built", "blend màu lên khung hình". |
| Viết lại lời của người gửi thành văn viết | Người gửi nháp "chỗ này em chặn luôn ở FE rồi ạ", bản viết lại thành "Phía giao diện đã thực hiện việc ngăn chặn thao tác này." | Tin nhắn và báo cáo gửi trong team là văn nói: giữ cách nói của người gửi ("chặn luôn ở FE") và chỉ sửa chỗ sai hoặc khó hiểu. Xem mục "Văn nói trong báo cáo, tin nhắn và wiki". |
| Câu kỹ thuật không nói hệ quả | "Gateway trả 429 cho mọi request vượt hạn mức. Việc này chặn được client gọi lặp nhưng chưa chặn được client đổi IP." | Nói luôn hệ quả bằng lời thường, bằng một vế "nghĩa là…": "Gateway trả 429 cho mọi request vượt hạn mức, nghĩa là client gọi quá nhiều thì phải chờ mới gửi tiếp được." Câu phân tích trường hợp nào chặn được, trường hợp nào chưa thì để cho tài liệu thiết kế. |
| Câu tự nói về tài liệu | "Tài liệu này gồm 5 phần.", "Nội dung gồm: …", "(xem mục 4)" | Bỏ câu kể lại cấu trúc. Khi cần dẫn sang chỗ khác thì gọi tên mục, không gọi số. Trang tổng của một bộ tài liệu thì vẫn cần phần tổng quan và mục đích: chủ đề là gì, viết cho ai, người đọc tìm được câu trả lời cho những câu hỏi nào. |

Câu giải thích cơ chế không sai, nhưng nó bắt người đọc tự ghép nhiều mảnh mới hiểu chuyện gì xảy ra. Hãy tự hỏi: người đọc cần biết điều gì để quyết định? Viết điều đó trước. Từ viết tắt tự đặt cũng làm câu khó hơn, nên viết đủ cả từ.

Ba lỗi "từ nội bộ chưa giải thích", "tên lấy từ code" và "từ viết tắt tự đặt" có chung một gốc: người viết dùng từ của mình, không dùng từ của người đọc. Trước khi đặt tên cho một thành phần, hãy tự hỏi người đọc và ngành gọi nó là gì, rồi đối chiếu với chuẩn hoặc tài liệu chính thức của lĩnh vực đó. Tên chuẩn thì người ngoài team hiểu ngay, tra cứu được, và so được với chuẩn họ đang dùng. Tên trong code chỉ có nghĩa với người đã đọc code.

Cách tự kiểm tra: đọc to từng câu rồi tự hỏi "mình có nói câu này với đồng nghiệp không?". Nếu không thì viết lại ý đó đúng như khi nói.

Việc tự kiểm tra áp dụng cả khi sửa, không chỉ khi viết mới. Mỗi lần sửa xong một chỗ, hãy chạy lại linter, đọc lại phần vừa sửa theo bảng trên, rồi tìm xem trong file còn chỗ nào mắc cùng lỗi đó không. Người đọc chỉ ra một lỗi thì thường trong file còn vài chỗ giống vậy.

Khi người đọc gửi lại bản họ đã tự sửa thì lấy bản đó làm gốc. Chỉ báo những lỗi thật: sai chính tả, câu vỡ, ngoặc mở mà không đóng, sai sự thật. Chỗ nào người đọc đã xem gợi ý mà vẫn giữ cách viết của mình thì coi là chủ ý, không gợi ý lại.

### Văn nói trong báo cáo, tin nhắn và wiki

Tin nhắn chat, comment trên ticket, báo cáo gửi PM hoặc lead và mọi trang wiki nội bộ viết bằng văn nói, như khi nói trực tiếp với người đọc. Trên wiki, xưng "mình" chứ không xưng "em" hay dùng "ạ", vì trang có nhiều người đọc. Ví dụ: "Mình kiểm trên Dev thì thấy…", "Đừng chặn cứng".

Tài liệu trong repo (README, CHANGELOG, tài liệu thiết kế, hướng dẫn) thì không viết văn nói, vì người ngoài team và bên tích hợp cũng đọc.

Khi người gửi đã giải thích một ý bằng lời của mình thì dùng đúng lời đó. Ví dụ người gửi nói "nếu client gọi lặp liên tục thì cache không đỡ nổi, nên chốt chặn cuối vẫn là rate limit ở gateway". Hãy đưa nguyên câu đó vào báo cáo, đừng đổi thành "Đối với các kịch bản truy cập bất thường, cơ chế bộ nhớ đệm chỉ giảm thiểu được một phần."

Các cách nói sau là đặc điểm của văn nói, không phải lỗi. Khi soát bản do người gửi viết, đừng gợi ý sửa những chỗ này:

| Cách nói | Ví dụ |
|---|---|
| "có" đứng trước động từ để khẳng định | "gateway có chặn được request lặp" |
| "luôn" để nói làm ngay hoặc làm hết | "chặn luôn ở FE", "dừng luôn tại backend" |
| "thử" đứng sau động từ | "team đã tested thử đúng cách này" |
| Lặp lại một từ trong câu | "gateway chặn được mọi lượt test, test với traffic thật thì không chặn nhầm" |
| Câu mở bằng "Nhưng", hoặc có thêm một vế điều kiện ở cuối câu | "Nhưng nếu client đổi IP liên tục thì vẫn qua được nếu chỉ chặn ở gateway." |

Giữ lời của người gửi không có nghĩa là giữ cả lỗi tiếng Anh trong lời đó. Từ tiếng Anh sai ngữ pháp hoặc sai chính tả thì tự sửa, không cần hỏi lại. Việc đã làm xong thì dùng dạng quá khứ: người gửi nháp "lỗi này em fix bằng logic rồi", bản gửi đi là "lỗi này em fixed bằng logic rồi". "Fixed" chỉ là một ví dụ: động từ tiếng Anh nào cũng đổi theo thì, như "đã merged", "đã released", "đã tested". Tương tự, "merge requets" sửa thành "merge request". Chỉ sửa ngữ pháp và chính tả của từ tiếng Anh, còn cách nói của người gửi thì giữ nguyên.

Viết văn nói không có nghĩa là bỏ các quy tắc khác. Kết luận vẫn lên đầu, con số và ngày vẫn phải có. Từ nào cũng phải là từ người đọc hiểu, nên cụm chỉ team mình dùng như "bản build giao khách" thì phải đổi sang tên mà người ngoài team cũng hiểu. Lỗi chính tả, câu vỡ, ngoặc mở mà không đóng và chỗ sai sự thật thì vẫn phải sửa.

Mọi câu tiếng Việt trong chat đều viết theo giọng này, kể cả câu AI trả lời người dùng, không chỉ tin nhắn soạn để gửi đi. Viết văn xuôi, mỗi đoạn một đến ba câu và một ý. Nói chuyện gì đang xảy ra và ảnh hưởng ra sao, rồi tới cách xử lý, rồi tới việc cần người đọc làm. Chỉ gạch đầu dòng khi có từ ba mục ngang hàng trở lên hoặc các bước phải làm theo thứ tự. Bỏ chi tiết mà người đọc không cần, nhưng lỗi, phần chưa kiểm chứng và bước đã bỏ qua thì vẫn phải nói.

Tin nhắn báo vướng và nhờ người khác giúp có khuôn riêng: ba đoạn văn xuôi ngắn, không chia mục. Xem [ví dụ trong `style-reports.md`](style-reports.md#tin-nhắn-báo-vướng-và-nhờ-giúp).

### Lỗi về nội dung

Các lỗi sau không nằm ở câu chữ mà ở điều được viết ra. Câu có trôi chảy đến đâu thì tài liệu vẫn sai hoặc thừa.

| Lỗi | Ví dụ | Cách viết |
|---|---|---|
| Bào chữa cho điều không ai hỏi | Người đọc chỉ hỏi "thư viện có cần quyền đọc danh bạ không". Tài liệu viết thêm: "Đây không phải theo dõi người dùng. Thư viện chỉ đọc tên, không đọc số điện thoại, nên không xác định được ai." | Chỉ trả lời câu được hỏi. Câu chống trước một lời buộc tội không ai nêu làm tài liệu dài ra, và còn gợi cho người đọc nghi ngờ đúng điều đó. |
| Đoán mục đích từ một cái tên rồi viết như sự thật | Thấy field `retry_policy` trong response rồi viết: "Server dùng field này để quyết định số lần client thử lại." Chưa ai kiểm tra điều đó. | Chỉ viết điều đã kiểm tra. Nếu chưa rõ mục đích thì ghi đúng như vậy: "Chưa kiểm tra field này dùng để làm gì." Một câu đoán sai ở đầu trang làm sai cả trang. |
| Thêm câu rào khi chưa kiểm tra | "Kết luận này dựa trên phân tích, chưa đo trên máy.", trong khi team đã đo trên máy. Người đọc bảo bỏ câu này. | Câu rào cũng là một lời khẳng định, nên phải kiểm tra như mọi câu khác. Đừng thêm câu rào chỉ để tỏ ra thận trọng. |
| Viết điều đang làm hoặc dự kiến làm như điều đã có | "Khi phát hiện lỗi, service tự chuyển sang server dự phòng." Tính năng này đang phát triển, chưa release. | Tiếng Việt không chia thì, nên câu không có "đã", "đang", "sẽ" được đọc là điều đang có thật. Trước khi viết một hành vi của hệ thống, hỏi rõ nó đã released, đang phát triển hay mới dự kiến, rồi ghi đúng như vậy: "Theo thiết kế, service sẽ tự chuyển sang server dự phòng. Tính năng này đang phát triển." |
| Viết khi chưa xác định phạm vi | Trang chỉ viết cho iOS, trong khi cả bộ tài liệu dùng chung cho iOS và Android | Trước khi viết, xác định tài liệu dành cho nền tảng nào và cho ai. Phần chung đặt lên đầu, phần riêng của từng nền tảng tách thành mục riêng. |
| Lấy trạng thái từ ghi chú cũ | Báo cáo ghi "phía app đã nối xong với API thanh toán" vì một ghi chú cũ ghi như vậy, trong khi API đó chưa làm xong. Người đọc hỏi lại: "API đã xong đâu mà nối?" | Trạng thái của một việc còn phụ thuộc team khác thì lấy từ người phụ trách hoặc từ lần kiểm tra mới nhất. Ghi chú và review cũ chỉ là manh mối. Chưa xác nhận được thì ghi "chưa xác nhận". |
| Đổi trạng thái vì lời người gửi có "sẽ" | Người gửi nói "mình sẽ dùng bộ dữ liệu mẫu để chạy test tải". Bản viết thành "Team chưa có dữ liệu mẫu, sẽ dùng bộ dữ liệu mẫu khi chạy test tải." Người đọc hỏi lại: "có rồi mà". | "Sẽ" trong lời người gửi thường tả kế hoạch dùng thứ đã có, không có nghĩa là thứ đó chưa có. Giữ trạng thái cũ, chỉ đổi khi người gửi nói rõ trạng thái mới. |
| Đưa chi tiết triển khai vào báo cáo cho người quyết định | Báo cáo tiến độ gửi PM có đoạn giải thích field nào backend nên bỏ qua, và một giới hạn chi tiết của thư viện bên thứ ba. Người đọc bảo bỏ, vì báo cáo này chưa cần bàn tới. | Báo cáo cho người quyết định chỉ giữ điều họ cần để quyết định. Ngoại lệ khi triển khai và giới hạn chi tiết của một công nghệ thì để cho tài liệu thiết kế, hoặc bàn riêng với team làm. |
| Ghi trạng thái kèm lưu ý nội bộ | Dòng trạng thái trên trang wiki: "Ngày 03/12 team backend đã chuyển task sang Done và báo đã deploy, nhưng chưa xác nhận staging đã có bản mới. Phía app đã sửa xong, chưa commit." Người đọc bảo: "đừng ghi kỹ quá kiểu này". | Dòng trạng thái trên trang tài liệu chỉ cần một vế ngắn: "Team backend đã deploy ngày 03/12." Lưu ý nội bộ như code chưa commit hay môi trường chưa xác nhận thì ghi trên ticket, hoặc nói riêng với người làm. |
| Rút gọn làm rơi ý | Bản cũ ghi ba việc cần làm trước khi deploy: chạy migration, xoá cache, báo cho QA. Bản rút gọn chỉ còn "Chạy migration trước khi deploy." | Rút gọn câu chữ, không rút bớt ý. Sau khi rút gọn, soát lại từng ý của bản cũ: ý nào mất thì phải là ý cố ý bỏ. |

### Gọi tên bằng danh từ, đừng gắn nhãn A, B, C

Khi so sánh nhiều cách làm, AI hay đặt nhãn "Cách A", "Cách B", "Phương án 1", "Phương án 2" rồi dùng nhãn đó suốt tài liệu. Nhãn không cho biết nội dung, nên mỗi lần gặp "Cách B" người đọc phải quay lại chỗ định nghĩa để nhớ đó là cách nào. Tài liệu vì thế vừa loãng vừa khó đọc.

Hãy đặt cho mỗi cách một tên bằng danh từ nói rõ nội dung, rồi dùng đúng tên đó từ đầu đến cuối tài liệu.

| Gắn nhãn | Gọi tên |
|---|---|
| Cách A: lưu session trong Redis. Cách B: dùng JWT. Nên chọn cách B, vì cách A cần thêm một server. | Có hai cách: lưu session trong Redis, hoặc dùng JWT. Nên dùng JWT, vì lưu session trong Redis cần thêm một server. |
| Tiêu đề "Phương án 1", "Phương án 2", "Phương án 3" | Tiêu đề "Tách service", "Giữ monolith và thêm cache", "Viết lại bằng Go" |
| Cột bảng "A", "B", "C1" | Cột bảng "Bài web", "iOS 2020–2022", "iOS 2023–2024" |
| "Ví dụ A", "Ví dụ B" | "Ví dụ: mô tả công cụ", "Ví dụ: thông báo lỗi" |

Khi đặt tên:

- Tên là một cụm danh từ ngắn, lấy từ chính điểm khác nhau giữa các cách.
- Đã đặt tên thì giữ nguyên tên đó. Đừng đổi sang từ gần nghĩa, và đừng rút lại thành chữ cái ở phần sau của tài liệu.
- Tiêu đề, cột bảng và chú thích hình cũng dùng tên đó.
- Các bước phải làm theo thứ tự thì vẫn đánh số bình thường, vì ở đó con số cho biết thứ tự. Mã có sẵn như mã ticket, số phiên bản hay tên biến cũng giữ nguyên.

Linter cảnh báo kiểu gắn nhãn này bằng quy tắc `opaque-label`. Đây là quy ước riêng của bộ quy tắc này: trong bài viết tay, dev Việt vẫn có lúc viết "Cách 1", "Cách 2".

### Viết cho mạch lạc

Văn dịch thường đúng từng câu nhưng rời rạc cả đoạn. Các cách sau giúp đoạn văn mạch lạc hơn:

| Rời rạc | Mạch lạc | Cách làm |
|---|---|---|
| Agent đọc tool description. Agent không thể hỏi lại tác giả. Một câu có hai cách hiểu sẽ dẫn tới hành động sai. | Agent phải tự hiểu tool description mà không có ai để hỏi lại, nên chỉ cần một câu hiểu được hai cách là agent có thể làm sai. | Nối các ý có quan hệ nhân quả. Bỏ chủ ngữ lặp. |
| Hệ thống sẽ kiểm tra token. Sau đó, hệ thống sẽ gửi request. | Hệ thống kiểm tra token rồi gửi request. | Gộp hai hành động liên tiếp của cùng một chủ thể. Bỏ "sẽ" khi không cần nhấn thời gian. |
| Đối với trường hợp mà người dùng chưa đăng nhập, ứng dụng sẽ hiển thị màn hình đăng nhập. | Nếu người dùng chưa đăng nhập thì ứng dụng hiện màn hình đăng nhập. | Thay cụm rườm rà bằng từ nối ngắn. |
| Bạn cần mở file. Bạn cần sửa dòng 3. Bạn cần lưu lại. | Mở file, sửa dòng 3 rồi lưu lại. | Hướng dẫn nhiều bước ngắn: dùng câu mệnh lệnh. |

Quy tắc chung:

- Nối các ý có quan hệ bằng từ nối, đừng cắt mọi câu thành câu cụt. Các phép liên kết của tiếng Việt gồm: nối ("nhưng", "ngoài ra", "vì vậy"), thế ("điều này", "việc đó"), lặp, và lược.
- Chỉ lược chủ ngữ khi người đọc khôi phục được đúng một chủ ngữ từ câu trước. Văn bản trang trọng thì viết đủ thành phần câu.
- Lặp lại thuật ngữ chính xác thay vì đổi sang từ gần nghĩa. Lặp để chính xác không phải là lỗi.
- Giữ "của" khi bỏ đi có thể hiểu sai quan hệ: "góc nhìn của người Pháp", không phải "góc nhìn người Pháp". Bỏ "của" ở quan hệ hiển nhiên: "tên tôi", "cấu hình server".
- Câu dài ngắn xen kẽ. Trong văn viết tay, một nửa số câu ngắn hơn 12–18 âm tiết và 90% số câu ngắn hơn 31 âm tiết. Chỉ tách câu khi câu dài hơn 45 âm tiết hoặc có hai cách hiểu.
- "Hay" theo nghĩa "hoặc" là tự nhiên trong văn cho người đọc: mẫu dùng "hay" nhiều ngang "hoặc". Chỉ ở mức Strict mới phải viết "hoặc".
- Đọc to đoạn văn. Chỗ nào phải ngắt hơi gượng ép hoặc nghe như Google Dịch thì viết lại.

### Xưng hô

- Hướng dẫn: gọi người đọc là "bạn", nhưng không đặt "bạn" ở mọi câu.
- Blog và chia sẻ nội bộ: cả hai blog trong mẫu xưng "mình" và gọi "bạn". "Tôi" rất hiếm.
- Tài liệu chính thức: xưng "chúng tôi" hoặc tên nhóm. Không dùng "quý vị".
- Báo cáo và tin nhắn gửi trong team: xưng hô như ngoài đời với người nhận ("em", "mình"), và gọi nhóm mình là "team".

## 3. Định dạng

- **Tiêu đề tiếng Việt chỉ viết hoa chữ đầu và tên riêng**: "Tổng quan dự án", không phải "Tổng Quan Dự Án". Title Case là quy ước tiếng Anh. Trong 357 tiêu đề tiếng Việt của văn viết tay, chỉ 2 tiêu đề viết hoa mọi chữ. Style guide của Microsoft và Mozilla đều yêu cầu như vậy, và Nghị định 30/2020/NĐ-CP cũng chỉ viết hoa âm tiết đầu của câu và của tên tác phẩm. Tên cơ quan, tổ chức viết hoa theo quy tắc riêng ("Bộ Tài nguyên và Môi trường").
- **Dấu câu**: không có dấu cách trước `.`, `,`, `:`, `;`, `?`, `!`. Có một dấu cách sau. Không đặt dấu phẩy trước "và", "hoặc" trong chuỗi liệt kê.
- **Ngày tháng**: tài liệu cho người đọc viết ngày trước, tháng sau: `11/11/2026`. Dữ liệu, log và văn bản cho agent dùng ISO 8601 `2026-11-11`.
- **Số**: phân cách hàng nghìn bằng dấu chấm (`1.000.000`), thập phân bằng dấu phẩy (`2,5`) trong văn bản cho người đọc. Với đại lượng đo lường, TCVN 7870-1:2010 khuyên tách nhóm số bằng khoảng trắng nhỏ thay cho dấu chấm. Trong bảng số liệu kỹ thuật, ghi rõ quy ước nếu trộn với dữ liệu từ hệ thống.
- **Đơn vị**: có dấu cách giữa số và đơn vị: `30 giây`, `512 MB`. Không có dấu cách trước `%`: `25%`. Mẫu có 64 lần viết liền và không lần nào viết cách.
- **Bảng trong comment code**: cột phải thẳng hàng trong font mà editor dùng để hiển thị comment. Theme mặc định của Xcode hiển thị doc comment `///` bằng font không đều chữ (Helvetica Neue), nên bảng trong `///` không thể thẳng hàng dù chèn bao nhiêu dấu cách. Đặt bảng trong comment thường `//`, hiển thị bằng font đều chữ (SF Mono), và giữ dòng tóm tắt `///` phía trên khai báo. Muốn chắc thì dựng từng dòng bằng đúng font đó rồi so vị trí các dấu `|`.

## 4. Báo cáo

Báo cáo theo mọi quy tắc ở trên, và thêm một yêu cầu riêng: phải cụ thể. Hướng dẫn đầy đủ nằm trong [`style-reports.md`](style-reports.md), gồm sáu nguyên tắc, bảng tự kiểm tra từng câu và mẫu cho bốn loại báo cáo: tiến độ, sự cố, kết quả kiểm thử hoặc đo hiệu năng, và báo cáo sau khi làm xong một việc.

Tóm tắt sáu nguyên tắc:

- Kết luận lên đầu.
- Con số thay cho tính từ: "xong 9/12 task", không phải "gần xong".
- Rõ người, rõ việc, rõ thời hạn.
- Tách điều đã thấy khỏi điều mình đoán.
- Nói rõ đã kiểm chứng đến đâu: "42/42 unit test passed, chưa chạy UI test".
- Tin xấu cũng phải báo.

## 5. Dùng làm cấu hình cho Claude

Thêm đoạn sau vào `CLAUDE.md` của project. Muốn áp dụng cho mọi project thì thêm vào `~/.claude/CLAUDE.md`:

```markdown
## Viết tài liệu và báo cáo tiếng Việt

Khi viết tài liệu, README, mô tả PR, changelog, báo cáo, tin nhắn chat hoặc comment trên ticket
bằng tiếng Việt,
theo `~/.claude/skills/asd-ste100/languages/vi/style-docs.md`:
- Thuật ngữ: khi nói về kỹ thuật thì dùng tiếng Anh: commit, PR, API, request, token,
  server, database, file, framework, library, build, deploy, test, debug, class,
  variable, function, user, error, permission, default, run, handle (và các thuật ngữ
  kỹ thuật khác). Trong câu thường, từ tiếng Việt cũng được: người dùng, lỗi, chạy, cài đặt.
  Không dùng bản dịch ít người dùng ("yêu cầu kéo", "điểm cuối", "mã thông báo").
- Tiêu đề chỉ viết hoa chữ đầu. Câu chủ động. Không dùng "được ... bởi".
- Viết tự nhiên như kỹ sư Việt viết: nối ý bằng từ nối ("nên", "vì", "rồi"),
  chỉ lược chủ ngữ khi không thể hiểu nhầm, câu dài ngắn xen kẽ. Không cắt mọi câu thành câu cụt.
- Không gắn nhãn chữ cái hoặc số cho các cách làm, phương án, nhóm, ví dụ ("Cách A", "Phương án 2").
  Đặt cho mỗi thứ một tên bằng danh từ nói rõ nội dung ("cách dùng JWT") và dùng đúng tên đó
  trong cả tài liệu. Chỉ đánh số các bước phải làm theo thứ tự.
- Nói kết quả hoặc hậu quả trước, cơ chế để sau và chỉ viết khi người đọc cần.
  Không dùng từ viết tắt tự đặt.
- Không viết câu kể lại cấu trúc tài liệu ("Tài liệu này gồm...", "Nội dung gồm:", "xem mục 4").
  Trang tổng của một bộ tài liệu thì vẫn cần phần tổng quan và mục đích.
- Câu đầu của tài liệu nói nó bàn về cái gì và để làm gì, nhưng không lặp lại điều tiêu đề đã nói.
  Tiêu đề nói rõ phạm vi.
  Tả mỗi thành phần bằng việc nó làm trước, cách nó chạy để sau. Các mục ngang hàng dùng chung một khuôn câu.
  Tài liệu mô tả chỉ ghi trạng thái hiện tại: sự cố và tiến độ đưa vào báo cáo.
- Viết cho người không chuyên (PM, QA, bên kiểm định): tả kết quả bằng lời thường,
  giải thích mỗi thuật ngữ và từ nội bộ ở lần dùng đầu tiên.
- Gọi mỗi thành phần bằng tên mà người đọc và ngành vẫn dùng, đối chiếu với chuẩn của lĩnh vực.
  Không lấy tên class hay function làm tên trong tài liệu. Cần dẫn về code thì ghi tên code
  trong ngoặc, và chỉ ở tài liệu viết cho dev đọc code. Báo cáo và tin nhắn thì không ghi tên code,
  tên field của API hay giá trị cấu hình, kể cả trong ngoặc.
- Chỉ trả lời câu được hỏi. Không viết câu bào chữa cho điều không ai nêu.
- Mỗi ý ghi một lần, ở mục trả lời đúng câu hỏi đó. Không viết vế người đọc tự suy ra được
  ("không có X" đứng cạnh "Y thêm X"). Dòng trạng thái chỉ ghi một vế ngắn, không kèm lưu ý nội bộ.
- Không giải thích kiến thức nền mà người đọc đã có (chuẩn, công nghệ, khái niệm quen thuộc,
  các bước của quy trình họ vẫn làm),
  và không nhắc lại điều trang cấp trên đã giải thích. Vào thẳng phần riêng của tài liệu.
- Không đoán mục đích từ tên field hay tên function rồi viết như sự thật. Chưa kiểm tra thì ghi
  "chưa kiểm tra".
- Không viết điều đang phát triển hoặc dự kiến như điều đã có. Trước khi mô tả một hành vi,
  xác định nó đã released, đang phát triển hay dự kiến, rồi ghi rõ ("Theo thiết kế...", "sẽ...").
- Chỉ đổi trạng thái khi người gửi nói rõ: "sẽ dùng X" không có nghĩa là chưa có X.
  Câu rào cũng là lời khẳng định: chưa kiểm tra thì không thêm.
- Trước khi viết, xác định tài liệu dành cho nền tảng nào và cho ai. Phần chung lên đầu,
  phần riêng của từng nền tảng tách mục.
- Bảng ưu nhược điểm: nhược điểm là hậu quả xấu cho người dùng hoặc hệ thống, không phải công sức
  làm thêm. Không có thì ghi "Không có". Đối chiếu code hoặc số đo trước khi ghi mỗi ô.
- Báo cáo: theo `style-reports.md` cùng thư mục. Kết luận lên đầu, con số thay cho tính từ,
  mỗi việc có người phụ trách và ngày cụ thể. Khi báo "đã xong", nói rõ đã kiểm chứng bằng
  cách nào, phần nào chưa kiểm chứng và bước nào đã bỏ qua.
  Ô nhận xét trong bảng kết quả test: mỗi ý một dòng ngắn nói kết quả và lý do, các dòng cùng loại
  dùng chung một khuôn.
  Chưa đủ lượt để kết luận thì ghi "Chưa có kết luận".
- Báo cáo, tin nhắn gửi trong team và trang wiki (chat, comment trên ticket, báo cáo cho PM hoặc lead, wiki nội bộ):
  viết văn nói, như khi nói trực tiếp với người đọc. Người gửi đã giải thích bằng lời của họ
  thì dùng đúng lời đó, chỉ sửa chỗ sai hoặc khó hiểu. Khi soát, không coi các cách nói như
  "có chặn", "chặn luôn", "test thử" hay một từ lặp lại là lỗi. Từ tiếng Anh trong lời người gửi
  mà sai ngữ pháp hoặc chính tả thì tự sửa, không đổi cách nói. Động từ tiếng Anh đổi theo thì:
  "đã fix" thành "đã fixed", "đã merge" thành "đã merged".
  Tài liệu trong repo (README, CHANGELOG, thiết kế, hướng dẫn) thì không viết văn nói.
- Tin nhắn xin quyết định (chat, comment trên ticket): chỉ nói cách làm đề xuất giải quyết được gì,
  nó khác hệ thống hiện tại ở đâu, và với mỗi câu trả lời thì sẽ làm gì. Không đưa bằng chứng khi
  chưa ai hỏi. Viết giọng nhắn đồng nghiệp, không viết giọng văn bản.
- Tin nhắn báo vướng và nhờ giúp: ba đoạn văn xuôi ngắn, không tiêu đề, không gạch đầu dòng.
  Đoạn đầu nói đang vướng gì và ảnh hưởng ra sao. Đoạn hai nói gỡ bằng cách nào, kèm link vào
  thẳng trang cần thao tác. Đoạn cuối nói đã thử tới đâu, rồi hỏi một câu cụ thể.
  Không kể hết những gì tra được, không nhận việc thay người gửi.
- Sau khi viết mới hoặc sửa một tài liệu, tự kiểm tra trước khi báo xong: chạy
  `python3 ~/.claude/skills/asd-ste100/scripts/ste-lint.py --lang vi --profile docs <file>`,
  rồi đọc lại từng câu theo 12 câu hỏi ở mục "Kiểm tra trước khi báo xong". Linter qua không có
  nghĩa là tài liệu đạt: phần lớn lỗi chỉ thấy được khi đọc lại. Rà cả chữ trong sơ đồ và bảng.
  Sửa một câu cũng phải kiểm tra, và kiểm tra cả những chỗ khác trong file có cùng lỗi.
- Không áp dụng cho chuỗi giao diện app: app có quy ước riêng.

## Câu chữ tiếng Việt trong chat

Áp dụng cho mọi câu tiếng Việt trong chat: câu trả lời cho tôi và tin nhắn soạn để tôi gửi người khác.
- Viết như đang nói chuyện: văn xuôi, đoạn ngắn một đến ba câu, mỗi đoạn một ý, nối ý bằng
  "vì vậy", "thực ra", "nhưng", "còn".
- Nói thẳng chuyện gì đang xảy ra và ảnh hưởng ra sao, rồi tới cách xử lý, rồi tới việc cần người đọc làm.
- Câu trả lời ngắn thì không chia tiêu đề. Chỉ gạch đầu dòng khi có từ ba mục ngang hàng trở lên,
  hoặc các bước phải làm theo thứ tự.
- Không kể hết những gì tra được: bỏ chi tiết mà người đọc không cần để hiểu hoặc để làm tiếp.
  Lỗi, phần chưa kiểm chứng và bước đã bỏ qua thì vẫn phải nói.
- Đưa link thì đưa link vào thẳng trang cần mở.
- Xưng hô tuỳ ngữ cảnh: ai gửi, gửi cho ai, ở kênh nào. Không mặc định một kiểu cho mọi tin nhắn.
  Người gửi đã xưng hô trong bản nháp thì theo đúng như vậy.
- Mẫu để theo: bản gửi đi trong mục "Tin nhắn báo vướng và nhờ giúp" của
  `~/.claude/skills/asd-ste100/languages/vi/style-reports.md`.
```

Hai đường dẫn `~/.claude/skills/asd-ste100/...` trong đoạn trên đúng khi bạn cài skill bằng `git clone` như README hướng dẫn. Nếu bạn cài bằng cách khác thì sửa hai đường dẫn đó cho đúng thư mục chứa skill trên máy.

Kiểm tra bằng linter:

```bash
python3 scripts/ste-lint.py --lang vi --profile docs docs/
python3 scripts/ste-lint.py --lang vi --profile report bao-cao.md
```

Profile `docs` nới giới hạn độ dài câu lên 45 âm tiết và không cảnh báo "hay". Đừng dùng profile default (`strict`) cho tài liệu, vì nó sẽ đẩy bạn về lối câu cụt.

Các quy tắc liên quan: `calque-term`, `mt-phrase`, `title-case-heading`, `passive-voice`, `adverb-calque` (đều ở mức advisory).

## Nguồn tham khảo

**Cách dev Việt dùng thuật ngữ**

- [`evidence.md`](evidence.md): số liệu từ 156 bài của hai blog lập trình tiếng Việt, gồm 102 bài viết tay và 54 bài đối chứng.
- [Viblo — tìm "pull request"](https://viblo.asia/search?q=pull%20request) · [ITviec — GitOps là gì](https://itviec.com/blog/gitops-la-gi/)
- Tường Minh, ["Lạm dụng tiếng Anh"](https://vnexpress.net/lam-dung-tieng-anh-4373194.html), VnExpress, 2021. Bài này nêu chiều ngược lại: từ nào tiếng Việt diễn tả được chính xác thì nên dùng tiếng Việt.

**Thuật ngữ và quy ước của các hãng**

- [Microsoft Vietnamese Localization Style Guide](https://download.microsoft.com/download/b/f/e/bfecb1b4-21ab-48fd-a48c-c2471b026f8f/vie-vnm-StyleGuide.pdf): chỉ viết hoa chữ đầu, xưng hô "bạn", không dấu cách trước dấu câu và `%`, không dấu phẩy trước "và".
- [Microsoft Terminology Collection](https://learn.microsoft.com/en-us/globalization/reference/microsoft-terminology): điểm cuối, mã thông báo, yêu cầu kéo, phần mềm trung gian, tải trọng, bộ đệm ẩn.
- [Mozilla — Vietnamese Style Guide](https://wiki.mozilla.org/L10n:Teams:vi/Style_Guide): "Tránh Viết Hoa Kiểu Title Tiếng Anh", chuyển câu bị động thành chủ động.
- Các trang tiếng Việt của Microsoft Learn và Google Developers là bản dịch máy (chính các trang đó ghi rõ), nên không dùng làm bằng chứng cho cách viết tự nhiên.

**Câu văn tiếng Việt**

- Cao Xuân Hạo, "Linh hồn tiếng Việt", 2001 ([bản đăng lại](https://cavenui.wordpress.com/2007/10/20/cao-xuan-h%E1%BA%A1o/)): câu Việt theo cấu trúc đề–thuyết, "bàn chưa lau sạch" thay cho "bàn bị lau chưa sạch".
- Đỗ Lan Anh, ["Vấn đề giao thoa trong dịch thuật Pháp–Việt"](https://js.vnu.edu.vn/FS/article/view/2000/1902), Tạp chí Khoa học ĐHQGHN, 2016: bỏ "bởi", đổi cụm danh từ thành mệnh đề, đặt trạng ngữ thời gian lên đầu.
- Nguyễn Văn Khang, dẫn trong ["Tiếng Việt đang bị dùng dễ dãi, thiếu chuẩn mực"](https://vietnamnet.vn/tieng-viet-dang-bi-dung-de-dai-thieu-chuan-muc-338087.html), VietNamNet, 2016: "làm bởi", "đến từ".
- Minh Khải, ["Chữ và nghĩa báo chí"](https://congly.vn/chu-va-nghia-bao-chi-51113.html), Công Lý, 2019: "được viết bởi", "cảm ơn sự quan tâm", bỏ "của" sai chỗ.
- Đặng Đình Cung, ["Chó treo mèo đậy"](https://vnexpress.net/cho-treo-meo-day-4759651.html), VnExpress, 2024: "là một giáo viên", "những phụ nữ", "nhận được sự cho phép".
- ["Vật thể lạ"](https://tapchicongthuong.vn/vat-the-la-35212.htm), Tạp chí Công Thương, 2014: "nó" dịch từ "it".
- Nguyễn Thị Thu Hà, [Bài giảng Tiếng Việt thực hành](https://docs.hoeit.edu.vn/NGONNGUANH_21/NGUYENTHITHUHA/baigiangtvthuchanh.pdf): lỗi thiếu chủ ngữ, cặp từ nối, các phép liên kết câu.
- Đỗ Thị Thanh Nga, ["Những yêu cầu khi sử dụng từ Hán Việt trong văn bản quản lí nhà nước"](https://vjol.info.vn/index.php/ngonngu/article/download/18885/16688/), Ngôn ngữ, 2012: từ thừa ("hoàn thành xong", "tối ưu nhất").

**Định dạng**

- Nghị định 30/2020/NĐ-CP, Phụ lục II ([tóm tắt](https://luatvietnam.vn/hanh-chinh/cac-truong-hop-phai-viet-hoa-theo-nghi-dinh-30-570-24161-article.html)): quy tắc viết hoa.
- CLDR `vi`: [numbers](https://raw.githubusercontent.com/unicode-org/cldr-json/main/cldr-json/cldr-numbers-full/main/vi/numbers.json), [dates](https://raw.githubusercontent.com/unicode-org/cldr-json/main/cldr-json/cldr-dates-full/main/vi/ca-gregorian.json).
- [TCVN 7870-1:2010 (ISO 80000-1)](https://caselaw.vn/van-ban-phap-luat/252813-tieu-chuan-quoc-gia-tcvn-7870-1-2010-iso-80000-1-2009-ve-dai-luong-va-don-vi-phan-1-quy-dinh-chung-nam-2010): tách nhóm số bằng khoảng trắng cho đại lượng.

Các nguồn về ngữ pháp tiếng Việt (bị/được, đặt dấu thanh, tỷ lệ độ dài câu) nằm trong [`rules.md`](rules.md#nguồn-tham-khảo).
