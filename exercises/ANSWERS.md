# Bài làm Ngày 27 · FinOps

Họ tên: Vũ Quang Dũng
Mã sinh viên: 2A202603486

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Per call: Haiku $0.0005 vs Sonnet $0.0100 → B rẻ hơn **20 lần**. Per resolved ticket: B $0.6486 vs A $0.1652 → B đắt hơn **~3.93 lần**. Phần lớn cost của B là human escalation: 30 ticket fail × $1.50 = $45 trên tổng ~$45.40 (model+tool chỉ ~$0.40).
2. Gọi H là chi phí escalate. A: `(3.2 + 8H)/92`, B: `(0.4 + 30H)/70`. Đặt bằng nhau: `H ≈ $0.085`. Dưới mức này B rẻ hơn per resolved; trên mức này A thắng vì ít escalate hơn.
3. "Requests served" / "per token" bỏ qua retry, tool, và ticket không resolve (vẫn tốn model + người). Model rẻ có thể loop nhiều hơn và fail nhiều hơn nên **unit economics đúng là cost per resolved ticket**.

## Bài 2 · Visibility & attribution

1. Tenant tốn nhất (prod): **acme $0.1320 (40.8%)**, rồi lawfirm $0.1160 (35.8%), startup_x $0.0487 (15.1%). `(untagged)` $0.0270 (8.3%) — req-012 không có tenant/team_id — làm CFO không gán được phần spend đó, dễ đánh giá thấp tenant thật.
2. Gateway **reject** request thiếu `user_id`, `feature`, `model` (và nên bắt `tenant`/`env`). Cho phép `env=dev|staging|prod` có default `unknown` chỉ khi chưa gắn; không chặn nhầm nếu cung cấp allowlist tag + tài liệu template LiteLLM. `untagged_share` prod hiện **5.8%** (req-007 thiếu user, req-008 thiếu feature).
3. Bắt đầu **showback** (báo cáo, chưa trừ tiền). Chargeback sớm dễ tranh cãi vì 8.3% untagged và mix env. Rủi ro showback: team không đổi hành vi vì "chưa bị trừ".

## Bài 3 · Routing & cascade theo Pareto

1. Gate 90% chọn **ngưỡng 0.6** (resolution 90.5%, $0.00199/resolved). Baseline 100% Sonnet: 98.3%, **$0.00819**. Tiết kiệm `(0.00819-0.00199)/0.00819 ≈ 75.7%`.
2. `human_cost_usd=1.5`: ticket fail rất đắt → chọn **ngưỡng 1.0** ($0.0345, resolution 98.3%), gần baseline Sonnet ($0.0341). Ngưỡng thấp (0.6) rơi xuống $0.159 vì nhiều ticket Haiku sai phải trả $1.50. Escalation cao hơn để bảo vệ resolution.
3. Ngưỡng **1.0** cascade đắt hơn Sonnet-only ($0.00860 vs $0.00819): mọi ticket đều Haiku rồi escalate Sonnet → **trả cả hai lần call**, không ticket nào dừng ở Haiku.
4. Cần eval production-like (phân bố khó/dễ, latency/TTFT p95, drift theo tuần, shadow traffic), không chỉ 1.000 ticket giả lập seed 42.

## Bài 4 · Prompt caching

1. Hòa vốn prefix: TTL 5m **20.8%** (`0.25/1.20`); TTL 1h **51.3%** (`1/1.95`). TTL 1h khi prefix sống lâu (ít miss giữa các request, phiên dài, batch) và hit rate thực tế > ~51%; traffic burst ngắn thì 5m rẻ hơn vì write premium 1.25× vs 2×.
2. Order ID lên đầu phá shared prefix: cache key đổi theo từng đơn → **2 hit / 8 miss** (vs 9/1 khi prefix ổn định trước). Miss vẫn **ghi cache với write premium** nên cost > không cache.
3. Output 500 token Sonnet = $0.005 trên $0.01004 ≈ **~50%** cost request khi cache hit 80%. Đòn bẩy tiếp: rút output, cascade model nhỏ, semantic cache (có guard), Batch.

## Bài 5 · Semantic-cache trap

1. Ngưỡng 0.85: **8 hits, 7 false, false-hit rate 88%**. False hit = trả trạng thái/phí/hoàn tiền của **đơn khác** → sai SOP, lộ thông tin đơn, mất tin khách.
2. 0.95: **0 hits** trên tập này (trigram). Giết cả paraphrase hợp lệ; ngưỡng không tách near-miss (điểm 0.89–0.93) khỏi paraphrase (nhiều cặp cùng đáp án chỉ 0.51–0.83).
3. Guard theo token có chữ số bỏ sót: phủ định ("có" vs "không"), ngày viết chữ, entity không có số (tên, SKU chữ), đảo thứ tự điều kiện.
4. Không chạy Gemini (không API key). Embedding thật thường kéo paraphrase lên và near-miss (cùng template, khác ID) vẫn rất gần → bẫy **nặng thêm** nếu chỉ dựa cosine, nên entity guard càng cần.

## Bài 6 · Log sampling

1. 50,000 → 8,538 log, giảm **5.9×**. Thấp hơn "10–100×" vì ~5% WARN + 2% ERROR + slow + đắt được **giữ 100%** (tail), chỉ trace bình thường mới sample 10%/1%.
2. Cùng `bucket(trace_id)` để một trace hoặc đủ bước để debug, hoặc bỏ hết — tung xu từng log làm TRACE đứt đoạn, không rebuild được loop.
3. Head sampling quyết định lúc **bắt đầu** request: chưa biết latency cuối hay cost cuối → bỏ sót outlier chậm/đắt. Tail sampling giữ sau khi trace đóng.
4. Tăng nhẹ INFO trên subset (ví dụ 20% theo `feature` hoặc 1 giờ/ngày), hoặc sample 100% DEBUG chỉ khi `env=staging`; giữ ERROR/WARN/slow/đắt 100%.

## Bài 7 · Cut-validation gate

1. Rẻ nhất: **100% Haiku** ($0.00049, −94%) nhưng FAIL `eval_below_min` + `eval_regression` (eval 0.818 vs min/baseline 0.92).
2. Scale-to-zero FAIL p95 latency 9400ms và TTFT 8900ms (cold start). Giữ tiết kiệm: min-instances=1 ban đêm, pre-warm, provisioned concurrency, hoặc scale-to-zero chỉ batch không user-facing.
3. Order-ID-first: cost **tăng 11%** ($0.0091 > $0.00819) vì miss + write premium. Gate `no_savings` chặn "cắt" không tiết kiệm (thậm chí đắt hơn) dù eval không đổi.
4. Gắn CI / job trước merge config router (PR đổi threshold, model, cache layout). Override: on-call + FinOps lead, ghi ticket, expiry; không để dev tự `--force` im lặng.
