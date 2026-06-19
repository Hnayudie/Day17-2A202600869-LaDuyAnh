---
artifact: 02 — JTBD Project Analysis
bai-tap: Lab 2 — Dùng JTBD để soi lại dự án nhóm
format: Theo nhóm dự án → share trong bàn → chốt hypothesis cuối
time: 25 phút trên lớp
nop-cuoi: Có — đây là file nộp cuối của Lab 2
companion-reference: Strategyn_JTBD_Playbook.pdf (giảng viên gửi kèm)
---

# Lab 2 — JTBD Project Analysis / Dùng JTBD để soi lại dự án nhóm

**Tên dự án / sản phẩm:** Veri AI — Trợ lý AI hỗ trợ sinh viên phản biện và đánh giá kết quả do AI tạo ra

> Đây là **file duy nhất** của Lab 2.  
> File này đồng thời đóng vai trò:
>
> - guide từng bước,
> - worksheet để điền trực tiếp,
> - và file nộp cuối cho người chấm.

Mục tiêu của bài này không phải brainstorm thêm thật nhiều tính năng AI.
Mục tiêu là:

1. **xác định người dùng thực sự đang cố hoàn thành job gì**
2. **hiểu họ đang dùng giải pháp nào để hoàn thành job đó hôm nay**
3. **chỉ ra AI nên chen vào đúng bước nào trong workflow**
4. **viết ra product hypothesis và assumption còn phải validate**

Quy tắc xuyên suốt: **không rõ job thì đừng bàn feature.**

---

## Cần mở song song 2 thứ

1. **File này** — để điền trực tiếp
2. **`Strategyn_JTBD_Playbook.pdf`** — giảng viên gửi kèm

### Cách dùng playbook cho đúng

Bạn **không cần đọc hết 48 trang**.  
Trong bài này, playbook chủ yếu dùng để tra 4 thứ:

1. **Cách nhìn thị trường qua JTBD lens**
2. **`Job executor` là ai**
3. **Cách viết `job statement`: `verb + object + contextual clarifier`**
4. **8 bước của `job map`**:
   `define -> locate -> prepare -> confirm -> execute -> monitor -> modify -> conclude`

### 2 chương nên mở nhiều nhất

- **Chapter 2 — Define Your Market**
- **Chapter 3 — Build Your Job Map**

> Dùng playbook để **tra framework và ví dụ**.  
> Dùng file này để **làm bài và chốt output**.

---

## Đầu ra bắt buộc

Người chấm cần thấy đủ 6 phần trong chính file này:

1. **`Project slice` + market context**
2. **`Job executor` + `core JTBD`**
3. **3 `job stories`**
4. **`JTBD lite map` + pain points**
5. **`AI leverage point` + `product hypothesis`**
6. **`Assumptions to validate` + verdict cuối sau thảo luận**

Nếu thiếu một trong sáu phần trên, bài sẽ bị xem là chưa hoàn chỉnh.

---

## Cách làm trong lớp (25 phút)

```text
3'  Chốt 1 lát cắt cụ thể của dự án
7'  Viết market context + job executor + core JTBD
6'  Viết 3 job stories + current alternatives
6'  Điền JTBD lite map + AI leverage point + hypothesis
3'  Share trong bàn và sửa version cuối
```

> Nếu dự án làm theo nhóm, cả nhóm có thể thảo luận chung.  
> Nhưng file này vẫn nên có **version chốt rõ ràng** của người nộp.

---

## Bước 0 — Khoanh đúng 1 lát cắt của dự án

Phần lớn dự án nhóm viết quá rộng ở bước này, rồi sau đó mọi thứ mơ hồ theo.

### Khoanh đúng 1 lát cắt theo 4 điểm

- [x] **1 nhóm người dùng chính**
- [x] **1 hoàn cảnh / tình huống rõ**
- [x] **1 job cốt lõi**
- [x] **1 workflow đủ cụ thể để vẽ ra được**

### Điền nhanh trước khi làm

- **Dự án của nhóm tôi là:** Veri AI — trợ lý AI giúp sinh viên đánh giá độ tin cậy và phản biện nội dung do AI tạo ra, để sử dụng AI hiệu quả và có trách nhiệm hơn trong học tập và nghiên cứu
- **Lát cắt tôi chọn để phân tích hôm nay là:** Sinh viên đại học vừa nhận output từ ChatGPT / Claude để dùng cho bài luận hoặc bài tập, cần xác định phần nào đáng tin và phần nào cần kiểm tra lại trước khi nộp bài
- **Vì sao tôi chọn lát cắt này:**  
  > Đây là tình huống xảy ra thường xuyên nhất và có áp lực thật (deadline nộp bài, rủi ro điểm kém nếu thông tin sai). Lát cắt đủ hẹp để vẽ rõ workflow: từ lúc nhận AI output đến lúc quyết định dùng hay không.

### Viết quá rộng vs viết sắc hơn

| Viết quá rộng | Viết sắc hơn |
|---|---|
| Giúp sinh viên dùng AI tốt hơn | Giúp sinh viên xác định phần nào trong AI output cần verify trước khi nộp bài, trong vòng vài phút |
| AI để kiểm tra thông tin | Phân tích claim trong AI output và chỉ ra claim nào có rủi ro sai cao, kèm gợi ý cách kiểm tra |
| Trợ lý phản biện AI | **Giúp sinh viên đang dùng AI để viết bài biết phần nào có thể tin và phần nào phải tự kiểm, trước deadline nộp** ✅ |

> Nếu bạn không mô tả được **một hoàn cảnh cụ thể**, khả năng cao bạn đang viết quá rộng.

---

## Bước 1 — Viết `Project Snapshot`

### Tóm tắt dự án trong 3 dòng

1. **Nhóm tôi đang nghĩ mình đang giải quyết vấn đề gì?**  
   > Sinh viên ngày càng dùng AI để viết bài, research, và làm bài tập, nhưng thiếu khả năng và công cụ để biết khi nào nên tin AI và khi nào phải tự kiểm — dẫn đến dùng thông tin sai một cách vô tình hoặc phụ thuộc AI mù quáng.

2. **Người dùng chính hiện nhóm đang nhắm tới là ai?**  
   > Sinh viên đại học / học viên đang dùng AI (ChatGPT, Claude, Gemini) để hỗ trợ học tập: viết bài luận, làm bài tập nhóm, tóm tắt tài liệu, hoặc research cho đề tài.

3. **Hiện tại người dùng đó đang giải quyết vấn đề này bằng cách nào?**  
   > Phần lớn không verify gì cả — copy-paste thẳng từ AI vào bài. Một số tự Google lại từng điểm mất nhiều giờ. Một số nhờ bạn bè đọc hộ. Rất ít người có quy trình kiểm tra hệ thống.

---

## Bước 2 — Viết `Market Context`

Ở đây chưa cần solution. Chỉ cần bối cảnh thị trường đủ để hiểu:
**ai đang gặp chuyện gì, trong hoàn cảnh nào, và vì sao bây giờ đáng giải.**

### Trả lời 4 câu ngắn

1. **Ai đang gặp vấn đề này?**  
   > Sinh viên đại học và học viên sau đại học — đặc biệt là các ngành có yêu cầu độ chính xác cao (khoa học, y tế, kinh tế, luật, kỹ thuật) và sinh viên đang làm khóa luận / research. Rộng hơn: bất kỳ ai dùng AI để tạo nội dung rồi dùng nội dung đó trong ngữ cảnh có trách nhiệm.

2. **Vấn đề xuất hiện trong hoàn cảnh nào?**  
   > Sau khi nhận AI output và trước khi dùng nó — khoảng thời gian sinh viên phải tự quyết định "cái này đúng không?" mà không có tool hỗ trợ, dưới áp lực deadline. Hoặc sau khi nộp bài và bị thầy cô hỏi về thông tin sai, sinh viên mới nhận ra mình không có cơ sở để bào chữa.

3. **Hiện tại họ đang dùng giải pháp thay thế nào?**  
   > (1) Không làm gì — tin AI hoàn toàn, (2) Tự Google từng claim — tốn thời gian và không hệ thống, (3) Dùng Perplexity AI — có nguồn kèm theo nhưng không phân tích reliability, (4) Nhờ bạn bè / thầy cô đọc — không sẵn có 24/7 và không scale.

4. **Vì sao đây là thời điểm đáng giải?**  
   > AI adoption trong sinh viên tăng mạnh (OpenAI báo cáo hàng chục triệu sinh viên dùng ChatGPT mỗi ngày). Đồng thời hallucination và thông tin sai của AI vẫn là vấn đề chưa giải được. Trường học đang áp lực về academic integrity nhưng chưa có tool giúp sinh viên dùng AI *đúng cách* thay vì chỉ cấm. Đây là khoảng trống thực.

### Tóm tắt market context trong 3-4 dòng

> Sinh viên đang dùng AI ngày càng nhiều cho học tập nhưng thiếu hẳn một bước trung gian: biết khi nào nên tin AI output và khi nào phải tự kiểm tra. Hệ quả là hai thái cực: tin mù quáng (rủi ro thông tin sai) hoặc mất nhiều giờ Google từng điểm một (không scale). Không có tool nào hiện tại giải quyết đúng vấn đề này — Perplexity cung cấp nguồn nhưng không phân tích độ tin cậy; ChatGPT không thể tự đánh giá output của chính nó một cách đáng tin. Veri AI nhắm vào khoảng trống này: giúp sinh viên verify nhanh và có hệ thống, không phải thay AI mà là kiểm soát AI tốt hơn.

---

## Bước 3 — Xác định `Job Executor`

`Job executor` là người **trực tiếp dùng một giải pháp để hoàn thành job**.

### Đừng nhầm với:

- người mua tiền nhưng không trực tiếp làm job
- người ảnh hưởng quyết định
- cả một công ty hay một phòng ban quá rộng

### Gợi ý viết cho đúng

- Sai hoặc quá rộng: `SME`, `doanh nghiệp`, `thị trường`
- Tốt hơn: `chủ shop online`, `nhân viên CSKH`, `recruiter`, `sales ops manager`

### Điền

- **Job executor của dự án này là:** Sinh viên đại học / học viên đang dùng AI để hỗ trợ viết bài, research, hoặc làm bài tập — người trực tiếp đọc AI output và quyết định có dùng hay không
- **Vì sao tôi tin đây là người trực tiếp "thuê" giải pháp để làm job:**  
  > Sinh viên là người trực tiếp cầm AI output, phải tự quyết định tin hay không, và chịu hậu quả nếu sai (điểm kém, bẽ mặt, academic misconduct). Giảng viên hay nhà trường không làm bước này — họ là người kiểm tra sau. Sinh viên là người "đau" và cần tool nhất ở bước này.

---

## Bước 4 — Viết `Core JTBD`

`Core JTBD` là công việc cốt lõi người dùng đang cố hoàn thành.

### Công thức gợi ý

```text
[verb] + [object] + [contextual clarifier]
```

### Ví dụ

- Chưa tốt: `trả lời inbox bằng AI`
- Tốt hơn: `giải quyết câu hỏi trước mua hàng nhanh và chính xác trong giờ cao điểm`

- Chưa tốt: `dùng AI để viết nội dung`
- Tốt hơn: `tạo bản nháp nội dung chiến dịch phù hợp với brand trong thời gian rất ngắn`

### 3 tiêu chí tự kiểm

- [x] Nếu bỏ tool hiện tại đi, job này vẫn còn tồn tại
- [x] Trong câu không có tên sản phẩm, AI, chatbot, app, màn hình
- [x] Câu đang mô tả **điều user muốn hoàn thành**, không phải thứ product đang làm

### Bản nháp 1

**Core JTBD bản nháp:**  
> Xác định phần nào trong thông tin nhận được đáng tin và phần nào cần kiểm tra thêm, trước khi dùng vào bài nộp có trách nhiệm học thuật

### Gạch bỏ từ solution nếu có

- Các từ solution tôi đang lỡ nhét vào câu: *(không có — đã solution-free)*

### Bản chốt

**Core JTBD cuối cùng:**  
> Đánh giá độ tin cậy của thông tin nhận được và quyết định tự tin có thể dùng phần nào, trước khi nộp bài trong bối cảnh có áp lực về tính chính xác và trách nhiệm học thuật

---

## Bước 5 — Viết 3 `Job Stories`

Nếu `core JTBD` là job ở mức cốt lõi, thì `job story` giúp bạn thấy
**job này xuất hiện trong hoàn cảnh nào**.

### Format

```text
When [trigger], I want to [motivation], so I can [outcome].
```

### Ví dụ

`When inbox đổ dồn vào buổi tối, tôi muốn có câu trả lời nhất quán ngay lập tức, so I can không mất đơn vì phản hồi chậm.`

### Bảng 3 job stories

| # | Trigger / When | Motivation / I want to | Outcome / so I can | Điều story này cho thấy |
|---|---|---|---|---|
| JS1 | Khi vừa nhận output từ ChatGPT để viết phần lý thuyết của bài luận và còn 2 tiếng trước deadline | Tôi muốn biết nhanh claim nào có khả năng sai hoặc bịa mà không cần Google từng cái | Nộp bài tự tin rằng phần thông tin tôi dùng là có cơ sở, không phải hallucination của AI | Pain thật là áp lực thời gian + rủi ro dùng thông tin sai; job là *ưu tiên hóa điểm cần kiểm*, không phải *kiểm tất cả* |
| JS2 | Khi thầy/cô hỏi trong buổi báo cáo về một số liệu trong bài mà mình lấy từ AI và không nhớ nguồn | Tôi muốn có thể giải thích được tại sao tôi tin thông tin đó và tôi đã kiểm tra nó như thế nào | Không bị mất điểm hoặc bẽ mặt vì không bào chữa được cho quyết định của mình | Job ẩn quan trọng: *có thể giải thích được quá trình* — không chỉ có kết quả đúng |
| JS3 | Khi đang research một chủ đề mới và AI đưa ra nhiều thông tin mâu thuẫn nhau giữa các lần prompt | Tôi muốn hiểu tại sao AI đang nói khác nhau và cái nào có khả năng đúng hơn | Không lãng phí thêm giờ Google từng cái và ra quyết định có căn cứ về hướng research tiếp theo | Workflow hiện tại bị vỡ ở chính điểm AI inconsistent — sinh viên không có framework để xử lý mâu thuẫn này |

### Tự kiểm nhanh

- [x] Mỗi story là một **tình huống thật**, không phải slogan chung chung
- [x] 3 story không trùng hệt nhau
- [x] Sau khi đọc 3 story, tôi hình dung được lúc nào product của mình đáng xuất hiện

---

## Bước 6 — Liệt kê `Current Alternatives`

Qua JTBD lens, đối thủ không chỉ là app cùng ngành.
Đối thủ là **bất kỳ thứ gì user đang "thuê" để làm job**:

- thao tác tay
- file Excel / Google Sheets
- intern / nhân viên
- agency
- ChatGPT / Claude / Gemini
- công cụ chuyên dụng khác
- hoặc thậm chí là **không làm gì cả**

### Bảng alternatives

| Alternative hiện tại | User đang thuê nó để làm gì? | Nó làm tốt gì? | Nó fail ở đâu? | Switching cost hiện tại cao hay thấp? |
|---|---|---|---|---|
| Alt 1: Không verify gì — tin AI hoàn toàn | Tiết kiệm thời gian, nộp bài đúng hạn | Nhanh, không tốn công | Rủi ro cao dùng thông tin sai hoặc hallucination mà không biết; không có gì để bào chữa nếu bị hỏi | Thấp — không cần đổi gì, đây là default behavior |
| Alt 2: Tự Google từng claim quan trọng | Xác minh thông tin AI đưa ra, tìm nguồn gốc | Chính xác nếu làm kỹ; sinh viên kiểm soát được | Tốn 30-90 phút để verify 5-10 claim; không hệ thống, dễ bỏ sót; không biết nên ưu tiên verify cái gì trước | Thấp — Google miễn phí, nhưng effort cao |
| Alt 3: Perplexity AI | Nhận câu trả lời kèm nguồn trích dẫn | Có nguồn kèm theo ngay từ đầu, tiết kiệm bước tìm nguồn | Cung cấp nguồn nhưng không phân tích *độ tin cậy* của nguồn; không giúp khi AI output đã có rồi cần verify | Thấp — miễn phí, dễ dùng |
| Alt 4: Nhờ bạn bè / thầy cô đọc hộ | Nhận ý kiến từ người có kiến thức về độ tin cậy | Feedback chất lượng cao, có thể giải thích sâu | Không sẵn có 24/7; phụ thuộc vào lịch của người khác; không scale khi nhiều bài cùng lúc | Cao — phải xếp lịch, phải nợ ơn |

### Kết luận nhanh

**Nếu project của tôi biến mất hôm nay, user nhiều khả năng sẽ quay về:**  
> "Không verify gì" (Alt 1) — vì đây là path of least resistance và hầu hết sinh viên chưa bị hậu quả đủ đau để thay đổi hành vi. Đây là lý do Veri AI phải tạo ra giá trị *rõ ràng và nhanh* ngay lần đầu dùng, không phải giá trị tích lũy dần.

---

## Bước 7 — Điền `JTBD Lite Map`

Đây là bản rút gọn của `job map` trong playbook.

### Mục tiêu

Không phải để làm consultant workshop hoàn chỉnh.  
Mục tiêu là nhìn ra:

1. workflow hiện tại của user đi qua những bước nào
2. bước nào đang đau nhất
3. AI có nên chen vào đó không

### 8 bước tham chiếu từ playbook

1. `Define`
2. `Locate`
3. `Prepare`
4. `Confirm`
5. `Execute`
6. `Monitor`
7. `Modify`
8. `Conclude`

> Không nhất thiết bước nào cũng quan trọng như nhau trong dự án của bạn.  
> Nếu ít liên quan, ghi `N/A`, đừng để trống.

### Bảng JTBD Lite Map

| Step | Trong workflow này user đang cố làm gì? | Hôm nay họ đang dùng gì? | Friction / pain hiện tại | Mức đau |
|---|---|---|---|---|
| Define | Xác định câu hỏi / chủ đề cần AI hỗ trợ và cách prompt | Tự viết prompt, thử sai | Prompt không tốt → output lệch → mất thêm vòng | Low |
| Locate | Nhận AI output (text, list, tóm tắt, số liệu) | ChatGPT / Claude / Gemini | Output đến nhanh, không phải pain ở bước này | Low |
| **Prepare** | **Đọc output, xác định phần nào cần dùng, phần nào nghi ngờ** | **Đọc tay, đánh dấu bằng highlight hoặc mental note** | **Không có heuristic rõ để biết claim nào "đáng ngờ"; khi thông tin lạ hoặc quá tự tin thì càng khó phát hiện** | **Med** |
| **Confirm** | **Kiểm tra claim cụ thể: số liệu, tên người, sự kiện, trích dẫn có thật không** | **Google từng cái, kiểm tra Wikipedia, tìm nguồn gốc thủ công** | **Tốn 30-90 phút nếu làm nghiêm túc; không có cách ưu tiên claim nào kiểm trước; kết quả verify không được lưu lại** | **High** |
| Execute | Dùng thông tin đã (không) verify vào bài viết | Copy-paste, viết lại, trích dẫn | Bước này xảy ra dù verify hay không — không phải pain | Low |
| Monitor | Đọc lại bài trước khi nộp | Đọc thủ công | Sinh viên thường không có checklist verify AI cụ thể | Med |
| Modify | Sửa nếu phát hiện lỗi sau khi đọc lại | Tìm lại nguồn, sửa nội dung | Nếu phát hiện muộn, phải sửa nhiều chỗ cùng lúc | Med |
| Conclude | Nộp bài / dùng thông tin trong ngữ cảnh có trách nhiệm | Submit | Nếu có thông tin sai đã lọt qua, hậu quả đến sau — không biết cho đến khi bị hỏi | Low |

### Chốt 2 bước đau nhất

**Bước đau nhất #1:** Confirm — kiểm tra thủ công từng claim, tốn thời gian và không hệ thống  
**Bước đau nhất #2:** Prepare — không có heuristic để biết claim nào đáng ngờ và cần ưu tiên verify trước

**Vì sao đây là nơi đáng chú ý nhất:**  
> Confirm là bước tốn công nhất và sinh viên thường bỏ qua đúng vì không có cách làm nhanh. Nếu Veri AI có thể rút ngắn bước Confirm từ 30-90 phút xuống còn 5-10 phút bằng cách ưu tiên hóa claim cần kiểm, đây là lý do rõ ràng để dùng.  
> Prepare là bước "cửa vào" — nếu sinh viên không biết claim nào cần kiểm, họ sẽ không bắt đầu verify hoặc verify nhầm chỗ. Giải quyết được Prepare thì Confirm cũng giảm tải theo.

---

## Bước 8 — Chỉ ra `AI Leverage Point`

Sau khi map workflow, mới hỏi:
**AI nên vào đâu, với vai trò gì, và vì sao là ở đó?**

### Nhắc nhanh

- Đừng nhét AI vào chỉ vì "có AI thì nghe hay"
- Nếu pain lớn nhất không nằm ở chỗ AI giải tốt, hãy thành thật ghi ra
- Nếu current alternative đã đủ tốt, project cần xem lại

### Bảng leverage point

| Step | AI nên giúp bằng cách nào? | Vì sao AI hợp ở đây? | Rủi ro chính nếu dùng AI |
|---|---|---|---|
| Prepare | Phân tích AI output, phân loại từng claim theo mức rủi ro (sự kiện có thể verify / thông tin nghe có vẻ cụ thể nhưng không rõ nguồn / số liệu cụ thể / trích dẫn trực tiếp), và gợi ý claim nào cần ưu tiên kiểm trước | AI có thể nhận diện pattern của claim dễ hallucinate (số liệu cụ thể, tên người, ngày tháng, trích dẫn trực tiếp) nhanh hơn người đọc và nhất quán hơn | Sinh viên có thể tin Veri AI quá mức — nếu Veri AI bỏ sót claim nguy hiểm, sinh viên sẽ không verify cái đó |
| Confirm | Với mỗi claim được đánh dấu rủi ro cao, gợi ý cụ thể cách kiểm (tìm gì, ở đâu, từ khóa nào) thay vì để sinh viên tự Google mù | Gợi ý search strategy là task có thể học từ pattern — không cần sáng tạo, cần nhất quán và nhanh | Gợi ý sai hướng kiểm tra → sinh viên tốn công nhưng vẫn không verify được |

### Kết luận nhanh

**AI leverage point quan trọng nhất của dự án tôi là:**  
> Bước Prepare: phân tích AI output và phân loại claim theo mức rủi ro sai — giúp sinh viên biết *nên kiểm tra cái gì trước* thay vì phải tự phán đoán hoặc kiểm tra tất cả.

**Vì sao không phải ở bước khác:**  
> Locate không cần AI — sinh viên đã có output rồi. Execute và Conclude là downstream, không giải quyết gốc rễ. Monitor (đọc lại) là too late nếu không có framework verify từ trước. Confirm là bước cần, nhưng cần Prepare tốt trước — nếu sinh viên không biết kiểm cái gì thì gợi ý cách kiểm cũng vô dụng.

---

## Bước 9 — Viết `Product Hypothesis`

Bây giờ mới đến lúc viết hypothesis.

### Công thức gợi ý

```text
Nếu chúng ta giúp [job executor] làm [job / sub-job] tốt hơn ở bước [x],
bằng cách [AI leverage],
thì họ sẽ chuyển từ [current alternative] sang [hướng giải pháp của nhóm],
vì [giá trị rõ nhất].
```

### Bản hypothesis của tôi

> Nếu chúng ta giúp sinh viên xác định nhanh phần nào trong AI output cần verify và gợi ý cụ thể cách kiểm tra từng claim rủi ro cao, ở bước chuẩn bị và xác nhận thông tin trước khi dùng vào bài,  
> bằng cách phân tích AI output và phân loại claim theo mức độ rủi ro hallucination kèm hướng dẫn verify tương ứng,  
> thì họ sẽ chuyển từ "không verify gì" hoặc "tự Google mù từng cái" sang dùng Veri AI trước khi nộp bài,  
> vì Veri AI rút ngắn bước verify từ 30-90 phút xuống còn 5-10 phút và cho sinh viên lý do có thể giải thích được tại sao họ tin thông tin đó.

### Tín hiệu sớm nếu hypothesis này đúng

1. Sinh viên dùng Veri AI hoàn thành bước verify trong <10 phút và cảm thấy tự tin nộp bài hơn so với trước (đo bằng tự đánh giá sau session đầu tiên)
2. Sau 3 lần dùng, sinh viên chủ động mở Veri AI mỗi khi nhận AI output thay vì chỉ dùng khi thấy nghi ngờ — tức là nó đã trở thành một bước trong workflow, không phải ngoại lệ

---

## Bước 10 — Liệt kê `Assumptions to Validate`

Job story chưa có research vẫn chỉ là **giả thuyết tốt hơn**, chưa phải sự thật.

### 5 assumption thường đáng kiểm

- Tôi đã chọn đúng `job executor`
- Pain này thật sự đủ đau và xảy ra đủ thường xuyên
- User sẽ đổi khỏi alternative hiện tại nếu có giải pháp tốt hơn
- AI thực sự tạo giá trị ở step tôi chọn
- User đủ tin kết quả AI để đưa vào workflow thật

### Bảng assumptions

| Assumption | Vì sao assumption này rủi ro? | Tôi đang có bằng chứng gì? | Cần validate bằng cách nào tiếp theo? |
|---|---|---|---|
| A1: Sinh viên thực sự muốn verify AI output — không phải chỉ submit cho nhanh | Nếu phần lớn sinh viên không thấy cần verify (chưa bị hậu quả đủ đau), không có ai dùng Veri AI dù nó tốt | Anecdote: một số sinh viên kể bị điểm kém vì AI hallucinate số liệu; nhưng chưa có số cụ thể | Khảo sát 20-30 sinh viên: "Bạn có verify AI output trước khi nộp bài không? Vì sao có/không?" |
| A2: Pain xảy ra đủ thường xuyên — ít nhất 1-2 lần/tuần khi dùng AI cho bài tập | Nếu sinh viên chỉ dùng AI cho essay lớn vài lần/kỳ, không đủ habit loop để product sống | Chưa có số cụ thể về tần suất dùng AI cho bài tập hàng ngày | Khảo sát: "Tuần vừa rồi bạn dùng AI bao nhiêu lần cho bài tập? Bao nhiêu lần trong số đó bạn verify thông tin?" |
| A3: Sinh viên sẽ tin một AI (Veri AI) để đánh giá output của AI khác | Đây là vấn đề meta-trust: nếu tôi không tin ChatGPT 100%, tại sao tôi lại tin AI khác bảo tôi cái nào đúng? Nếu sinh viên không vượt qua được barrier này, họ sẽ không dùng | Chưa có dữ liệu; đây là assumption rủi ro nhất | Usability test: cho sinh viên dùng Veri AI với output thật, hỏi thẳng: "Bạn có tin kết quả này không? Bạn còn verify lại Veri AI không?" |
| A4: Veri AI nhận diện được claim rủi ro cao với độ chính xác đủ để sinh viên tin | Nếu false negative rate cao (bỏ sót claim nguy hiểm) hoặc false positive rate cao (flag quá nhiều thứ không quan trọng), sinh viên mất tin tưởng hoặc bị alert fatigue | Có thể benchmark bằng test set; chưa làm | Chạy Veri AI với 50 AI output thật, so sánh với expert annotation: F1 score của claim risk detection đạt bao nhiêu? |
| A5: Sinh viên sẵn sàng thêm Veri AI vào workflow — không coi đây là thêm việc | Nếu sinh viên coi verify là "bước phụ không bắt buộc", sẽ không dùng khi deadline gấp — tức là không dùng lúc cần nhất | Chưa có dữ liệu; behavior change là khó | Quan sát: trong usability test, sinh viên có tự mở Veri AI lần 2 không, hay chỉ dùng vì được yêu cầu thử? |

### Assumption nguy hiểm nhất nếu tôi đang sai

> **A3 — sinh viên không tin AI để đánh giá AI.** Đây là tension cốt lõi của sản phẩm: Veri AI là một AI đang bảo bạn đừng tin AI khác một cách mù quáng. Nếu sinh viên không vượt qua được paradox này, họ sẽ không bao giờ adopt — dù UX tốt, dù kết quả chính xác. Cần validate điều này trước mọi quyết định kỹ thuật, vì nếu A3 sai, cả product direction phải thay đổi (ví dụ: thay vì "AI đánh giá AI", chuyển sang "AI giúp sinh viên tự kiểm bằng câu hỏi socratic" — approach hoàn toàn khác).

---

## Bước 11 — Share trong bàn (3')

### Mỗi người / mỗi nhóm chỉ nói 4 thứ

1. **Job executor của bạn là ai**
2. **Core JTBD của bạn là gì**
3. **Step đau nhất đang nằm ở đâu**
4. **AI leverage point + assumption rủi ro nhất là gì**

### Nếu chưa biết hỏi ngược gì, dùng 4 câu này

1. **"Câu JTBD này có đang lỡ nhét solution vào không?"**
2. **"Alternative hiện tại của user là gì, và tại sao họ chưa bỏ nó?"**
3. **"Pain mạnh nhất nằm ở bước nào trong workflow, có chắc AI giải tốt được không?"**
4. **"Assumption nào nếu sai thì cả hypothesis sẽ sập?"**

### Ghi nhanh sau khi nghe bàn phản biện

| Ý phản biện tôi nghe được | Nó chạm vào phần nào? | Tôi sẽ giữ / sửa gì? |
|---|---|---|
| "Sinh viên không verify vì không sợ hậu quả đủ — trường không xử lý nghiêm hallucination AI" | A1 (motivation) — behavior thay đổi cần hậu quả; nếu culture trường chưa thay đổi, adoption của Veri AI sẽ chậm | Bổ sung vào A1: cần validate trong context trường cụ thể, không phải sinh viên nói chung |
| "Tại sao không để sinh viên tự hỏi AI 'mày có chắc không?' thay vì dùng tool riêng?" | Alternative bị bỏ sót: self-prompting — hỏi thẳng ChatGPT để tự kiểm | Thêm Alt 5 vào bảng alternatives; Veri AI cần rõ tại sao tốt hơn self-prompting |
| "Core JTBD nghe vẫn hơi rộng — 'đánh giá độ tin cậy' có thể làm nhiều thứ" | Core JTBD — cần sharpen hơn | Sửa nhẹ: nhấn mạnh hơn vào *ưu tiên hóa* (prioritize what to check) thay vì *đánh giá tất cả* |

---

## Bước 12 — Chốt version cuối sau thảo luận

### Sau khi nghe phản biện, tôi thay đổi gì?

- [x] Giữ nguyên `job executor`
- [ ] Sửa `job executor`
- [ ] Giữ nguyên `core JTBD`
- [x] Sửa `core JTBD` *(sharpen: nhấn vào "ưu tiên hóa điểm cần kiểm" thay vì "đánh giá chung")*
- [x] Giữ nguyên `AI leverage point`
- [ ] Sửa `AI leverage point`
- [ ] Giữ nguyên `product hypothesis`
- [x] Sửa `product hypothesis` *(bổ sung: tốt hơn self-prompting vì có heuristic nhất quán)*

### Vì sao tôi giữ / sửa?

> Giữ job executor và leverage point — logic vẫn vững. Sửa core JTBD để sắc hơn: từ "đánh giá độ tin cậy" sang "ưu tiên hóa điểm cần kiểm" — vì đây mới là điểm khác biệt thực sự với self-prompting hay Perplexity. Bổ sung self-prompting vào alternatives vì bàn chỉ ra đây là thứ sinh viên đang làm mà chúng tôi chưa tính đến — nếu không rõ tại sao Veri AI tốt hơn self-prompting, hypothesis yếu.

### Version cuối cùng tôi nộp

**Job executor:**  
> Sinh viên đại học / học viên đang dùng AI để hỗ trợ viết bài, research, hoặc làm bài tập — người trực tiếp đọc AI output và phải quyết định có dùng hay không

**Core JTBD:**  
> Ưu tiên hóa nhanh phần nào trong AI output cần verify trước khi dùng vào bài, để không mất thời gian kiểm tra tất cả và không bỏ sót điểm nguy hiểm nhất

**2 bước đau nhất trong workflow:**  
> (1) Confirm — kiểm tra thủ công từng claim tốn 30-90 phút và sinh viên thường bỏ qua vì không có cách làm nhanh  
> (2) Prepare — không có heuristic để biết claim nào đáng ngờ và cần kiểm trước, dẫn đến hoặc bỏ qua hết hoặc kiểm nhầm chỗ

**AI leverage point chính:**  
> Bước Prepare: phân tích AI output, phân loại claim theo mức rủi ro hallucination (số liệu cụ thể, tên người, trích dẫn trực tiếp, sự kiện khó verify), và ưu tiên hóa danh sách cần kiểm — giúp sinh viên bắt đầu đúng chỗ thay vì Google mù

**Product hypothesis:**  
> Nếu chúng ta giúp sinh viên ưu tiên hóa nhanh claim nào trong AI output cần verify — tốt hơn self-prompting nhờ heuristic nhất quán và không phụ thuộc vào AI gốc tự đánh giá chính nó — bằng cách phân loại claim theo mức rủi ro và gợi ý hướng kiểm tra cụ thể, thì họ sẽ thêm Veri AI vào workflow trước khi nộp bài vì rút ngắn bước verify xuống còn 5-10 phút và có lý do có thể giải thích được cho từng quyết định dùng thông tin nào.

**Assumption cần validate đầu tiên:**  
> A3 — sinh viên có chấp nhận tin một AI (Veri AI) để đánh giá output của AI khác không? Validate bằng usability test: cho 5-10 sinh viên dùng Veri AI với output thật, hỏi thẳng "Bạn có tin kết quả này không?" và quan sát họ có verify lại Veri AI hay không.

---

## Checklist trước khi nộp

- [x] Tôi đã khoanh đúng 1 lát cắt cụ thể của dự án.
- [x] Tôi đã phân biệt được `job executor` với buyer / influencer.
- [x] `Core JTBD` của tôi không nhét solution vào câu.
- [x] Tôi đã viết đủ 3 `job stories`.
- [x] Tôi đã điền `JTBD lite map` và khoanh ra 2 bước đau nhất.
- [x] Tôi đã chỉ ra `AI leverage point` thay vì nhảy thẳng vào feature list.
- [x] Tôi đã ghi rõ `assumptions to validate`.
- [x] Tôi đã sửa version cuối sau khi share trong bàn.

---

## Nếu còn thời gian / làm về nhà

**Phỏng vấn nhanh 1 người dùng thật:**  
Hỏi sinh viên: "Lần cuối bạn dùng AI cho bài tập là bao giờ? Bạn có kiểm tra lại thông tin không? Vì sao có/không?" — 3 câu này validate A1 và A2 trong 10 phút, và quan trọng hơn, giúp bạn hiểu *lý do không verify* — thứ quan trọng hơn việc sinh viên có verify hay không.

**So sánh Veri AI với self-prompting theo 3 tiêu chí:**  
- *Nhanh hơn*: Veri AI phải nhanh hơn rõ rệt so với "ChatGPT ơi, mày có chắc không?" — nếu không, không có lý do dùng tool riêng  
- *Nhất quán hơn*: self-prompting ra kết quả khác nhau mỗi lần; Veri AI cần nhất quán hơn theo heuristic cố định  
- *Tin hơn*: Veri AI đánh giá từ ngoài vào (không dùng cùng model tạo output gốc) — cần làm rõ điều này với user

**Câu hỏi khó — nếu không dùng AI, Veri AI còn tạo giá trị không?**  
Không — Veri AI chỉ có lý do tồn tại khi AI output cần được verify. Nghĩa là Veri AI phụ thuộc hoàn toàn vào adoption của AI trong học tập (which is high and growing), nhưng cũng phụ thuộc vào việc sinh viên *muốn* verify — thứ chưa chắc đã đúng (A1). Đây là lý do A1 cần validate trước A3 hay A4: nếu không có nhu cầu verify, không cần biết product có tốt không.
