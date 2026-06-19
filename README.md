# Day 17 — Main Studio v4

## Thông tin học viên

| Trường | Điền |
|---|---|
| Mã học viên | 2A202600869 |
| Họ tên | Lã Duy Anh |
| Dự án đang làm | VeriAI — AI Output Auditing Platform |
| Vai trò của bạn trong dự án | FrontEnd builder |

## Build-up Chain

| Hạng mục | Link / ghi chú |
|---|---|
| Day 16 artifact 02 | `02-jtbd-project-analysis.md` (trong repo) |
| Present board / frame / file của bạn | `day17/` folder trong repo — mở `README.md` + 3 file artifact |
| Nếu bạn dùng chung board với dự án, phần của bạn nằm ở đâu? | Repo riêng `day17/` folder |

---

## Bước 0 — JTBD Checkpoint

| Câu hỏi | Điền |
|---|---|
| Core JTBD hiện tại là gì? | **Researcher / content creator / sinh viên** muốn **verify claim hoặc AI output** trước khi publish hoặc hành động — "Hire me to tell me if this AI-generated content is trustworthy enough to use." |
| Current workflow hiện tại là gì? | Nhận output từ AI → tự search Google → đọc nhiều bài khác nhau → tự so sánh và phán xét → quyết định dùng hay bỏ. Mất 15–30 phút mỗi claim, không có chuẩn mực. |
| Pain step đau nhất là gì? | Bước "tự search + so sánh + phán xét": tốn thời gian, dễ bị confirmation bias, không biết mình đã search đủ chưa, kết quả không ai kiểm tra lại. |
| AI leverage point nằm ở bước nào? | Thay thế hoàn toàn bước "search + so sánh + phán xét" bằng multi-agent debate tự động — AI Defender bảo vệ claim, AI Challenger phản biện, AI Judge kết luận, AI Source Scorer đánh giá độ tin cậy nguồn. |
| Điểm nào còn mơ hồ nhất trước khi vào phần hypothesis? | Chưa biết **user có thực sự tin kết quả AI-vs-AI hơn tự search không** — đây chính là assumption lớn nhất chưa được validate. Toàn bộ product architecture đang bet vào điều này. |

---

## Bước 1 — Chọn 1 Hypothesis Quan Trọng

| Câu hỏi | Điền |
|---|---|
| Hypothesis bạn chọn là gì? | **"User (researcher / content creator) sẽ tin tưởng và thực sự hành động dựa trên kết quả kiểm định của VeriAI khi thấy nhiều AI agent tranh luận và cho ra phán quyết — thay vì tự search Google như hiện tại."** |
| Hypothesis này thuộc phần nào của dự án? | **Core value proposition** — toàn bộ multi-agent debate architecture, LangGraph workflow, 5 AI roles, Tavily search integration đều build xung quanh assumption này. |
| Nếu nó sai thì chuyện gì sập / yếu đi? | Toàn bộ multi-agent debate là over-engineering không cần thiết. User chỉ cần 1 AI reviewer đơn giản (hoặc thậm chí chỉ cần Google search tốt hơn). Product mất lý do tồn tại theo hướng hiện tại. |
| Vì sao bạn chọn hypothesis này để làm bài hôm nay? | Đây là assumption **lớn nhất và chưa được validate** — team đã build cả hệ thống nhưng chưa hỏi thật sự liệu user có tin kết quả AI-vs-AI không, hay chỉ xem cho vui rồi vẫn tự search lại. |

---

## Bước 2 — Ghi Lại Current Approach Hiện Tại Của Dự Án

| Câu hỏi | Điền |
|---|---|
| Dự án đã từng làm / đang định làm gì để test hypothesis này? | Build full Multi-Agent Debate system: FastAPI backend + LangGraph workflow + Next.js frontend + Tavily web search API + custom workspace configs + SSE streaming real-time updates. Deploy lên local, dùng thật với real API calls. |
| Cách đó có cần build gì tương đối lớn không? | **Có — rất lớn.** 5 AI roles (defender, challenger, judge, query planner, source scorer), LangGraph DAG với 7 nodes, SSE event system, full web UI với history + dashboard + audit detail page. |
| Cách đó tốn gì? | **Time:** ~6–8 tuần dev · **API cost:** $0.50–2.00 mỗi lần chạy 1 audit (LLM calls + Tavily) · **Dependencies:** Tavily API key, LLM provider, backend server running · **People:** 3 người trong team |
| Vì sao cách hiện tại đang đắt hoặc chậm? | Để test 1 user phải: (1) deploy backend đang chạy, (2) user biết cách dùng tool, (3) chạy real LLM calls = tốn tiền, (4) mỗi bug phát hiện tốn thêm thời gian dev. Feedback loop quá dài. |
| Câu hỏi bạn muốn tự ép mình hỏi lại là gì? | "Nếu chỉ show kết quả fake có cùng format và chất lượng, user có tin không? Hay user cần biết rằng AI 'thật sự' tranh luận thì mới trust?" |

**Câu hỏi bắt buộc phải ghi ra:**

> **Còn cách nào rẻ hơn để test hypothesis này không?**

Có. 3 cách dưới đây.

---

## Bước 3 — Nghĩ Ra Ít Nhất 3 Cách Rẻ Hơn Để Test Cùng Hypothesis Đó

> **Nhắc lại:** 3 cách này không phải 3 feature, không phải 3 hypothesis.  
> Đây là 3 hướng test cùng 1 hypothesis ở mức rẻ hơn.

---

### Cách test A — Format Preference Prototype

| Câu hỏi | Điền |
|---|---|
| Tên hướng test A | **Format Preference Prototype** |
| Loại artifact | Click-through prototype (HTML tĩnh) |
| Người dùng sẽ thấy gì? | Trang HTML với 3 card so sánh format kết quả kiểm định: (A) Chỉ điểm + verdict, (B) Tóm tắt + reviewers, (C) Full debate transcript — cùng 1 claim, khác format. Sau đó vote 3 câu: tin nhất, dùng hằng ngày, willingness to pay. |
| Phía sau bạn sẽ làm gì? | Hardcode dữ liệu mẫu thật (claim học thuật thật, kết quả AI thật được format sẵn). Không có backend. Track vote bằng `console.log` hoặc Tally/Google Form nhúng vào sau cùng. |
| Vì sao cách này rẻ hơn current approach? | **$0 API cost** · **2–3 giờ build** · Không cần backend · Không cần user biết dùng tool · Gửi link là xong · Có thể test 20–50 người trong 1 ngày |
| Nó giúp học được gì? | Format nào user trust nhất (điểm vs tóm tắt vs full debate) · Willingness to pay theo segment · Có đáng build full debate UI hay chỉ cần summary là đủ |
| Nó chưa giúp học được gì? | Không biết user có paste claim thật vào không · Không test được UX khi chờ kết quả real-time · Không biết user hành động gì sau khi đọc kết quả |
| Artifact A sẽ nằm ở đâu? | `prototype-day17.html` — trong root của repo, mở thẳng trên browser |

---

### Cách test B — Wizard-of-Oz via Google Form + Zalo

| Câu hỏi | Điền |
|---|---|
| Tên hướng test B | **Wizard-of-Oz Delivery** |
| Loại artifact | WoZ flow diagram + manual demo script |
| Người dùng sẽ thấy gì? | Google Form đơn giản: paste claim → chọn loại nội dung → submit. Nhận kết quả kiểm định qua Zalo/Email sau 5–10 phút (trông như system tự chạy). Sau đó nhận 1 follow-up message hỏi: kết quả có hữu ích không? |
| Phía sau bạn sẽ làm gì? | Team nhận claim từ Google Sheet response → copy vào ChatGPT/Claude với prompt template chuẩn bị sẵn → format output → gửi lại qua Zalo. Toàn bộ "AI system" là team làm thủ công trong 5 phút. |
| Vì sao cách này rẻ hơn current approach? | **$0 setup** · Google Form miễn phí · Không cần deploy · Không cần backend · Feedback loop < 15 phút/người · Có thể làm ngay hôm nay với 0 setup time |
| Nó giúp học được gì? | User có thực sự gửi claim thật không · Loại claim nào user thực sự muốn kiểm định · User có tin kết quả và hành động gì dựa vào không · Acceptance rate khi phải chờ 10 phút |
| Nó chưa giúp học được gì? | Không test được UX real-time (progress bar, SSE streaming) · Không scale — max ~20 người/ngày · User biết đây không phải AI thật → bias phản hồi |
| Artifact B sẽ nằm ở đâu? | `day17/artifact-b-woz.html` — flow diagram 6 bước + script gửi tin nhắn mẫu |

---

### Cách test C — Fake Door Landing Page

| Câu hỏi | Điền |
|---|---|
| Tên hướng test C | **Fake Door Landing Page** |
| Loại artifact | Fake-door / landing page (HTML tĩnh) |
| Người dùng sẽ thấy gì? | Landing page đầy đủ của VeriAI: hero copy, demo mockup (data hardcoded), feature list, use cases, nút "Dùng thử miễn phí" → click vào → form thu email + 2 câu hỏi (loại content + WTP). Không có backend thật. |
| Phía sau bạn sẽ làm gì? | Track click-through rate vào CTA button · Thu email + câu trả lời 2 câu hỏi · Log vào Google Sheet qua Tally/Typeform embed (hoặc `console.log` cho test nhanh) · Team gửi email manual sau |
| Vì sao cách này rẻ hơn current approach? | **< 1 ngày build** · $0 hosting (GitHub Pages / Netlify free) · Đo được demand thật (conversion rate, WTP) · Không cần user hiểu AI — chỉ cần đọc landing page |
| Nó giúp học được gì? | Có ai thực sự muốn dùng không (demand signal) · CTR của CTA ở hero vs mid-page · Segment nào interested nhất (researcher, creator, marketing?) · WTP theo segment · Copy nào resonate nhất |
| Nó chưa giúp học được gì? | Intent ≠ behavior — đăng ký ≠ sẽ dùng thật · Không biết user có hài lòng sau khi dùng real product không · Không measure trust với kết quả AI tranh luận |
| Artifact C sẽ nằm ở đâu? | `day17/artifact-c-landing.html` — full landing page + fake door gate với email capture |

---

## Bước 4 — Checklist Artifact

| Cách | Đã có artifact chưa? | Artifact là gì? | Link / ảnh / frame |
|---|---|---|---|
| A | ✅ Rồi | Click-through prototype HTML — 3 format result cards + vote form | `prototype-day17.html` |
| B | ✅ Rồi | WoZ flow diagram 6 bước + script tin nhắn mẫu (HTML) | `day17/artifact-b-woz.html` |
| C | ✅ Rồi | Fake door landing page đầy đủ + email capture + 2-question follow-up | `day17/artifact-c-landing.html` |

---

## Bước 5 — So Sánh Nhanh 3 Cách

| Tiêu chí | Cách A — Format Prototype | Cách B — WoZ Delivery | Cách C — Fake Door |
|---|---|---|---|
| Nhanh hơn current approach ở đâu? | Không cần backend, deploy, hay API key — gửi link là xong | Không cần deploy gì — Google Form + Zalo là đủ | 1 ngày build vs 6–8 tuần; test demand trước khi build bất cứ thứ gì |
| Rẻ hơn current approach ở đâu? | $0 API cost, $0 hosting | $0 setup, chỉ tốn 5 phút team time/claim | $0 hosting, $0 API |
| Gần với hành vi thật tới đâu? | **Thấp-medium** — user nhìn mock, không paste claim thật | **Cao nhất** — user gửi claim thật, nhận kết quả thật (dù team làm manual) | **Thấp nhất** — chỉ đo intent, không đo hành vi sau khi có kết quả |
| Học được điều gì rõ nhất? | Format nào user trust nhất và WTP theo format | User có thực sự muốn dùng không, claim nào user quan tâm, có chịu chờ 10 phút không | Demand size (có bao nhiêu người thực sự interest), WTP, segment nào |
| Giới hạn lớn nhất là gì? | Data fake → khó biết reaction với real claim; không test được trust khi user tự paste claim của mình | Không scale quá 20 người/ngày; user có thể đoán là "người làm" | Intent không bằng hành vi thật; đăng ký email ≠ chịu dùng sản phẩm thật |

### Chốt nhanh

**Cách nào nhìn thuyết phục nhất khi present?**

> **Cách B (WoZ)** — vì nó có hành vi user thật nhất: user paste claim thật của mình, nhận kết quả, phản hồi có hữu ích không. Đây là tín hiệu mạnh nhất cho hypothesis "user sẽ tin và hành động dựa vào kết quả."

**Cách nào dễ bị lớp phản biện nhất?**

> **Cách B (WoZ)** — vì "chờ 10 phút qua Zalo" không test được UX real-time và có thể user tolerance với chờ sẽ khác hẳn khi thấy progress bar live. Ngoài ra user có thể biết đây là manual nên phản hồi bias.

---

## Bước 6 — Gom Lại Thành Present Board Cá Nhân

```
+---------------------------------------------------------------+
|  HYPOTHESIS                                                   |
|  "User sẽ tin và hành động dựa trên kết quả AI tranh luận   |
|   — thay vì tự search Google."                               |
|  → Nếu sai: toàn bộ multi-agent debate là over-engineering  |
+----------------------------+----------------------------------+
|  CURRENT APPROACH          |  Vì sao đang đắt / chậm         |
|  Full MAD system:          |  · $0.50–2.00/audit API call    |
|  LangGraph + 5 AI roles +  |  · 6–8 tuần dev đã đầu tư       |
|  Tavily + SSE + Next.js    |  · Cần backend running          |
|  + History + Dashboard     |  · Chưa validate 1 user nào     |
+----------------------------+----------------------------------+
|  A — Format Prototype      |  B — WoZ Delivery               |
|  HTML tĩnh, 3 format,      |  Google Form + Zalo             |
|  vote form, WTP            |  Team làm manual 5 phút/claim   |
|  → Học: format trust        |  → Học: claim thật, hành vi thật|
|  → File: prototype-day17   |  → File: artifact-b-woz.html   |
+----------------------------+----------------------------------+
|  C — Fake Door Landing     |  TRADE-OFF NHANH                |
|  Full landing page,        |  A: rẻ nhất, data ít thật nhất |
|  CTA → email capture       |  B: đắt nhất về time,           |
|  → Học: demand, WTP,       |     thật nhất về hành vi        |
|     segment                |  C: nhanh nhất, chỉ đo intent  |
|  → File: artifact-c-land..  |  → Nên làm B trước, dùng A     |
|                            |     để hỗ trợ B                 |
+----------------------------+----------------------------------+
```

| Câu hỏi | Điền |
|---|---|
| Bạn đã gom đủ 5 khối lên board chưa? | Rồi — xem layout text ở trên và 3 file HTML |
| Ảnh / screen / artifact nào quan trọng nhất khi present? | Cách B — WoZ flow diagram (`artifact-b-woz.html`) vì nó show được hành vi user thật nhất |
| Chỗ nào trên board đang bị dài chữ quá? | Phần "Current Approach" — cần trim khi present, chỉ nói 3 bullet chính |

---

## Bước 7 — Present Cá Nhân

### Chuẩn bị trước khi present

| Câu hỏi | Điền |
|---|---|
| Bạn sẽ mở link / frame nào khi present? | Mở `artifact-b-woz.html` làm main, switch sang `prototype-day17.html` khi nói về Cách A, và `artifact-c-landing.html` cho Cách C |
| Bạn muốn lớp phản biện mạnh nhất vào chỗ nào? | Cách B: "10 phút chờ qua Zalo có acceptable không?" và "WoZ có bias kết quả không khi user đoán là người làm?" |
| Nếu chỉ có 30 giây để mở đầu, bạn sẽ nói câu gì? | _"VeriAI đang bet toàn bộ product vào 1 assumption: user sẽ tin kết quả AI-vs-AI hơn tự search Google. Team đã build 6–8 tuần. Nhưng mình chưa validate assumption đó với 1 user thật nào. Đây là 3 cách mình có thể test điều đó trong hôm nay với $0."_ |

### Câu hỏi bạn muốn lớp phản biện

1. **"Với Cách B (WoZ): user chờ 10 phút qua Zalo để nhận kết quả — bạn nghĩ con số chấp nhận được là bao lâu? Và nếu user biết là 'người làm', kết quả test có còn valid không?"**

2. **"Giữa 3 cách này, cách nào cho signal mạnh nhất để quyết định có nên tiếp tục build multi-agent debate không? Hay cần kết hợp cả 3?"**

---

## Bước 8 — Ghi Lại Sau Present

_(Điền sau khi present xong)_

| Câu hỏi | Điền |
|---|---|
| Phản biện quan trọng nhất bạn vừa nhận là gì? | _(điền sau present)_ |
| Trong 3 cách test, cách nào bị hỏi nhiều nhất? | _(điền sau present)_ |
| Bạn nhận ra cần chỉnh gì trên board / artifact? | _(điền sau present)_ |
| Điều gì bạn muốn giữ nguyên sau phản biện? | _(điền sau present)_ |

---

## Chốt Trước Khi Nộp

- [x] Tôi đã checkpoint lại JTBD
- [x] Tôi đã chọn đúng 1 hypothesis
- [x] Tôi đã ghi lại current approach hiện tại của dự án
- [x] Tôi đã nghĩ ra ít nhất 3 cách rẻ hơn để test cùng hypothesis đó
- [x] Tôi đã làm artifact cho cả 3 cách
- [x] Tôi đã gom thành present board (layout trong README + 3 file HTML)
- [ ] Tôi đã present hoặc chuẩn bị xong phần present cá nhân

---

## Artifact Links

| | File | Mở như thế nào |
|---|---|---|
| Artifact A | `prototype-day17.html` | Mở thẳng trên browser |
| Artifact B | `day17/artifact-b-woz.html` | Mở thẳng trên browser |
| Artifact C | `day17/artifact-c-landing.html` | Mở thẳng trên browser |

> **Công cụ dùng để làm studio này:** HTML (tự code) + Claude Code
