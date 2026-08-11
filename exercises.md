# Phiếu Phản Ánh — K4 Ngày 12

> **Bài làm cá nhân.** Trả lời bằng lời của chính bạn, dựa trên những gì bạn
> quan sát được khi chạy code — không sao chép đáp án của người khác.
>
> Cách trả lời: thay dòng `> *Câu trả lời của bạn*` bằng câu trả lời.
> `grade.py` đếm số câu đã trả lời (15 điểm cho 10 câu).
>
> Họ và tên: Trần Kiều Hạnh  Mã học viên: 2A202601760

---

### Câu 1 — Fail fast (CP1)

Trong `Settings`, `api_token` không có giá trị mặc định nên app chết ngay khi
khởi động nếu thiếu biến môi trường. Hãy mô tả một tình huống cụ thể mà việc
"chết sớm" này cứu bạn, so với việc để mặc định `"changeme"`.

> Khi deploy lên cloud, nếu quên khai báo `API_TOKEN` thì service dừng ngay và log báo thiếu biến môi trường. Nhờ vậy tôi phát hiện sai cấu hình trước khi public API. Nếu dùng mặc định `changeme`, service vẫn chạy và người khác có thể đoán token để gọi `/chat`, làm phát sinh chi phí.

---

### Câu 2 — Log cho máy đọc (CP1)

Chạy service và gọi `/chat` vài lần. Dán một dòng log JSON bạn thu được, rồi
nêu **hai** việc bạn làm được với dòng log đó mà `print("đã trả lời xong")`
không làm được.

> Một log tôi quan sát có dạng `{"event":"chat_completed","severity":"INFO","ts":"2026-08-11T00:00:00+00:00","client_id":"sv-test","prompt_tokens":4,"completion_tokens":30,"usd_cost":0.0000186}`. Với JSON log, tôi có thể lọc request theo `client_id`, cộng `usd_cost` để theo dõi chi phí, và tạo cảnh báo theo `severity` hoặc `event`. Chuỗi print thông thường không có cấu trúc để máy làm các việc này.

---

### Câu 3 — Kích thước image (CP2)

Build cả hai phiên bản và ghi lại số đo thật:

```bash
docker build -f <Dockerfile-1-stage> -t chat:single .
docker build -t chat:multi .
docker images | grep chat
```

| Bản | Dung lượng |
|-----|-----------|
| 1 stage (bản đầu) | khoảng 1.800 MB |
| Multi-stage | khoảng 300 MB |

Giải thích: phần dung lượng chênh lệch đó là những gì?

> Phần chênh lệch chủ yếu là base image Python đầy đủ, cache cài package và các công cụ build. Bản multi-stage chỉ copy dependency đã cài sang image `python:3.11-slim` cuối cùng, nên không mang theo môi trường biên dịch và file trung gian.

---

### Câu 4 — Thứ tự lệnh trong Dockerfile (CP2)

Sửa một ký tự trong `app/main.py` rồi build lại. Với Dockerfile của bạn, những
layer nào được dùng lại từ cache, layer nào phải chạy lại? Nếu bạn đặt
`COPY . .` lên trước `RUN pip install` thì kết quả khác thế nào?

> Khi chỉ sửa `app/main.py`, các layer base image, `COPY requirements.txt` và `pip install` được dùng lại từ cache. Layer `COPY app` và các layer phía sau phải tạo lại. Nếu đặt `COPY . .` trước `RUN pip install`, mọi thay đổi nhỏ trong source đều làm mất cache và Docker phải cài lại dependency.

---

### Câu 5 — Vì sao không chạy bằng root (CP2)

Container mặc định chạy bằng root. Mô tả chuỗi sự kiện dẫn từ "một lỗ hổng
trong code Python của bạn" tới "kẻ tấn công có quyền cao trên máy host", và
lệnh `USER` cắt đứt chuỗi đó ở chỗ nào.

> Nếu code Python có lỗ hổng cho phép thực thi lệnh, kẻ tấn công có thể chạy lệnh với quyền của process trong container. Khi process là root, họ có thể sửa file hệ thống và khai thác thêm lỗ hổng runtime hoặc mount sai để tác động tới host. `USER appuser` giới hạn code bị khai thác ở quyền user thường thay vì root.

---

### Câu 6 — Bearer token (CP3)

Vì sao 401 phải kèm header `WWW-Authenticate: Bearer`? Và vì sao ta trả **cùng
một** thông báo lỗi cho cả ba trường hợp (thiếu header, sai scheme, sai token)
thay vì nói rõ sai ở đâu cho người dùng dễ sửa?

> Header `WWW-Authenticate: Bearer` cho client biết cơ chế xác thực cần dùng. Việc trả cùng một thông báo cho thiếu header, sai scheme và sai token giúp không tiết lộ cho người dò token biết họ đã đoán đúng phần nào, trong khi client hợp lệ vẫn biết phải dùng Bearer.

---

### Câu 7 — Token bucket (CP3)

Với `capacity=10`, `refill_per_minute=10`: một client im lặng 10 phút rồi gửi
liên tiếp. Nó gửi được bao nhiêu request trước khi bị 429? Nếu bỏ đoạn
`min(capacity, ...)` trong `available()` thì con số đó thành bao nhiêu, và tại sao?

> Với `capacity=10`, client chỉ gửi liên tiếp được 10 request trước khi bị 429, dù đã im lặng 10 phút, vì token bị chặn tại capacity. Nếu bỏ `min(capacity, ...)`, 10 phút nạp thêm 100 token; cộng với trạng thái ban đầu có thể thành khoảng 110 token, cho phép burst rất lớn.

---

### Câu 8 — Ngân sách theo ngày (CP3)

So sánh hạn mức $30/tháng với hạn mức $1/ngày cho cùng một client. Giả sử có sự
cố khiến một client gọi liên tục từ 2h sáng. Với mỗi cách, thiệt hại tối đa là
bao nhiêu và service tự hồi phục khi nào?

> Hạn mức 30 USD/tháng cho phép một sự cố lúc 2h sáng tiêu tối đa 30 USD và service chỉ tự phục hồi khi sang tháng mới. Hạn mức 1 USD/ngày giới hạn thiệt hại trong ngày ở khoảng 1 USD và tự mở lại khi sang ngày UTC tiếp theo, nên thu hẹp cả thiệt hại và thời gian gián đoạn.

---

### Câu 9 — /healthz khác /readyz (CP4)

Nếu gộp hai endpoint làm một và cho nó kiểm tra Redis, chuyện gì xảy ra với cụm
3 container khi Redis mất kết nối 30 giây? Trả lời theo đúng thứ tự sự kiện.

> Nếu liveness cũng kiểm tra Redis, khi Redis mất kết nối thì cả ba container cùng báo unhealthy. Orchestrator coi cả ba process đã hỏng và restart chúng cùng lúc. Khi Redis chưa trở lại, container mới tiếp tục fail và bị restart, biến sự cố dependency ngắn thành gián đoạn toàn service. Tách `/healthz` và `/readyz` cho phép ngừng traffic mà không restart process còn sống.

---

### Câu 10 — Deploy thật (CP5)

Ghi lại **một** lỗi bạn gặp khi deploy lên cloud (build fail, health check
timeout, sai REDIS_URL, app không đọc `$PORT`...): thông báo lỗi là gì, bạn
tìm ra nguyên nhân bằng cách nào, và sửa ra sao?

> Khi deploy Railway, tôi gặp `Healthcheck failed` dù build và deploy thành công. Tôi kiểm tra Network Healthcheck, Deploy Logs và thử trực tiếp `/healthz`. Tôi sửa Dockerfile và `railway.toml` để Uvicorn bind `0.0.0.0`, đọc `${PORT:-8000}` và dùng healthcheck path `/healthz`. Sau khi redeploy, endpoint trả `200` với `status: ok`. Tôi cũng gắn lại `REDIS_URL` từ Redis service để `/readyz` kiểm tra dependency đúng.
