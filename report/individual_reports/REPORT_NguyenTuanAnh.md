# Individual Report: Lab 3 — Chatbot vs ReAct Agent

- **Student Name**: Nguyễn Tuấn Anh
- **Student ID**: 2A202600758
- **Role**: Web, Demo & Đánh giá
- **Date**: 2026-06-01

---

## I. Technical Contribution (15 Points)

Giao diện **so sánh Chatbot vs ReAct**, slide thuyết trình, API metrics.

| Module | Mô tả |
| :--- | :--- |
| `app/server.py` | Flask: chatbot, agent, compare, `/present/` |
| `app/static/` | Chat UI, metrics sidebar, ReAct trace |
| `app/presentation/` | Web slide thuyết trình (10 trang) |

`/api/compare` — một câu hỏi, chạy chatbot + agent, trả token/cost delta và trace.

UI: Chatbot | ReAct | So sánh; hiển thị tokens, cost, latency, tool_calls.

Chạy đánh giá 5 test cases → số liệu trong báo cáo nhóm §3 (Chatbot 0/5, Agent 5/5).

---

## II. Debugging Case Study (10 Points)

**Problem:** `/present/` trả 404 khi server đang chạy.

**Log:** `GET /present HTTP/1.1" 404`, `GET /static/style.css HTTP/1.1" 404`.

**Diagnosis:** Flask không reload khi `debug=False`; `static_url_path=""` xung đột route.

**Solution:** Restart server; `static_url_path="/static"`; route `/present/`.

**Kết quả:** http://127.0.0.1:5000/present/ hoạt động.

---

## III. Personal Insights: Chatbot vs ReAct (10 Points)

1. **Reasoning:** Trace panel chứng minh từng Action → tool; chatbot chỉ một câu trả lời.
2. **Reliability:** Chatbot nhanh hơn (1 call); agent đúng hơn nhưng cost ~3.7× (TB $0.0067 vs $0.0018).
3. **Observation:** UI làm rõ trade-off token/cost cho báo cáo và thuyết trình.

---

## IV. Future Improvements (5 Points)

- Export compare CSV; batch test từ UI.
- Rate limit / auth API production.
- SSE stream từng bước Thought.
