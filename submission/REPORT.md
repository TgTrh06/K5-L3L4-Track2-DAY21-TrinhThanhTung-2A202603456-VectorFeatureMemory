# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Trịnh Thanh Tùng · MSSV: 2A202603456 · Mã học viên (`--team`): `hv2A202603456`

Máy đo: CPU `Intel(R) Core(TM) i7-10750H CPU @ 2.60GHz`, số lõi `6` lõi / `12` luồng, RAM `15.8 GB`, hệ điều hành `Microsoft Windows 11 Home Single Language (10.0.26300)`, compose dùng: `compose.yaml` (`d21lab-pg`: `cpuset=0-3`, `mem_limit=3g`).

Quy ước: mọi con số đều lấy trực tiếp từ `results/`, kèm tên tệp và số dòng/tham số.

---

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms cho luồng phê duyệt thẻ:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng vào/ra & API Gateway (TLS, xác thực) | 10–15 | Bắt tay/duy trì kết nối, kiểm tra JWT và định tuyến qua gateway |
| Kiểm tra thẻ, hạn mức, số dư (DB giao dịch) | 15–20 | Truy vấn OLTP có khoá chính, kiểm tra trạng thái thẻ và số dư khả dụng |
| Trích xuất đặc trưng & chạy rule/model gian lận | 35–40 | Tính 10 feature trước giao dịch, chạy rule engine, chấm điểm ML và ghi log audit |
| Tra vector | ≤ 25 (p99) | Ngân sách còn lại sau các bước bắt buộc (cộng ~5–15 ms dự phòng jitter) |

SLO đặt trên **p99** chứ không phải trung bình vì ở lưu lượng cao (ví dụ 2 000 TPS), 1% đuôi chậm tương ứng tới 20 giao dịch/giây bị trễ; nếu trung bình chỉ 5 ms nhưng p99 đạt 80 ms, hàng loạt giao dịch sẽ vượt tổng ngân sách 100 ms và rơi sang giám sát bất đồng bộ, khiến gian lận lọt qua trước khi bị chặn.

**A2.** Trên PaySim (`70 119` dòng × 10 chiều, 1 client), exact search (`results/fraud.csv`, dòng 2, `index=none`) đạt **p50 = `13.374` ms** và **p99 = `16.555` ms** (`catch_at_fpr = 0.8915`, `roc_auc = 0.9796`). Ở quy mô 70K dòng × 10 chiều ở 1 client, exact vẫn nằm dưới 25 ms nên chưa bắt buộc dùng ANN nếu tải thấp; tuy nhiên p99 đã chiếm 66% ngân sách 25 ms. Do độ phức tạp exact kNN tuyến tính là O(N·d), khi nhân quy mô lên khoảng **150K–200K dòng** (10 chiều) hoặc tăng chiều vector (768 chiều như Cohere) hay khi chạy đa luồng đồng thời, p99 sẽ vượt 25 ms — từ quy mô vài trăm nghìn đến hàng triệu giao dịch trở lên bắt buộc phải dùng ANN.

**A3.** Đường cong tăng tải trong `results/ramp.csv` (dòng 32–38, `pg-hnsw`, `ef_search=40`) và `results/ramp.png`:
- Từ `conc=1` (`515.0` QPS, `p99=7.36` ms) lên `conc=8`, QPS tăng gần tuyến tính đạt đỉnh **`2281.7` QPS** (`mean_ms=3.51`, `p99=7.13` ms).
- Tại `conc=16`, QPS bắt đầu đi ngang/giảm nhẹ còn **`2199.2` QPS** trong khi `p99` nhảy lên **`18.44` ms**; từ `conc=32` (`1589.4` QPS, `p99=68.44` ms) và `conc=64` (`1669.4` QPS, `p99=110.8` ms), hàng đợi phình to vượt ngưỡng 25 ms. Vậy **đầu gối nằm ở `conc = 8–16`**.
- Kiểm định luật Little (`L = X · R`, cột `littles_L` so với `conc`): `1.0` vs `1`, `2.0` vs `2`, `3.99` vs `4`, `8.01` vs `8`, `16.01` vs `16`, `32.04` vs `32`, `64.16` vs `64` — khớp sát vì tải closed-loop giữ số yêu cầu đang xử lý đúng bằng `conc`.
- Để phục vụ **2 000 TPS** giờ cao điểm với `p99 ≤ 25 ms`: nếu vận hành tại vùng an toàn trước đầu gối (`conc=8`, `2281.7` QPS, `p99=7.13` ms), về lý thuyết 1 replica chạm sát ngưỡng tải, nhưng khi có ghi đồng thời (Phần D `pg-vchordrq` đạt `1655.3` QPS ở `p99=21.35` ms) và để đảm bảo dự phòng N+1, ngân hàng cần **2 replica** (hoặc **3 replica** nếu tính chịu lỗi mất 1 node).

---

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình trên Cohere 100K (`results/sweep.csv`, dòng 3–29; `results/state.json`), kèm `results/pareto.png`:

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | mặc định (`m=16,ef_construction=64`) | 66.8 | 371.1 | 872.9 | `ef_search=20` (dòng 4) | 0.9058 | 2864.1 |
| `pg-vchordrq` | mặc định (`lists=300,build_threads=4`) | 18.1 | 394.3 | 872.6 | `probes=10` (dòng 15) | 0.9039 | 1912.5 |
| `pg-halfvec` | mặc định (`m=16,ef_construction=64`) | 62.2 | 185.6 | 889.1 | `ef_search=20` (dòng 20) | 0.9019 | 2222.1 |
| `qd-int8` | mặc định (`m=16,ef_construct=64`, int8) | 15.1 | 755.0 | 911.7 | `ef=32` (dòng 26) | 0.9042 | 2348.5 |

- **VectorChord (`pg-vchordrq`) so với `pg-hnsw`:** build mất `18.1` s so với `66.8` s (**nhanh hơn 3.69×**) vì IVF chỉ phân cụm k-means và mã hoá RaBitQ thay vì chèn từng điểm qua đồ thị nhiều tầng. Cái giá phải trả là tại ngưỡng `recall ≥ 0,90`, QPS thấp hơn (`1912.5` vs `2864.1`), dung lượng index nhỉnh hơn (`394.3` vs `371.1` MB), và chất lượng phụ thuộc vào tâm cụm IVF khi phân phối dữ liệu thay đổi.
- **`pg-halfvec`:** giảm dung lượng index từ `371.1` MB xuống `185.6` MB (**giảm 50,0%**). Nhờ kích thước mỗi vector giảm một nửa, nhiều nút đồ thị nằm gọn trong CPU cache/page cache hơn và giảm băng thông bộ nhớ khi tính khoảng cách — thể hiện ở `ef_search=10` (`3337.6` QPS so với `2677.2` QPS của `pg-hnsw`, dòng 19 vs 3), dù ở các mức cao hơn chi phí ép kiểu hoặc đường dẫn giải mã khiến QPS nhỉnh hơn nhẹ ở `ef_search=320` (`631.6` vs `578.2`).

**B2.** Ba lần chạy lại điểm `pg-hnsw`, `ef_search=40` (`results/sweep.csv`, dòng 9–11):
- `recall`: `0.9545`, `0.9545`, `0.9545` (dao động `0%` trên cùng đồ thị đã build).
- `QPS(c=8)`: `2315.1`, `2384.5`, `2401.8` (trung bình `2367.1` QPS, biên độ dao động `86.7` QPS ≈ **`3.7%`**, `p99` dao động `7.09–8.18` ms).
- Do nhiễu đo trên cùng một máy lên tới ~`3.7%`, chênh lệch giữa hai cấu hình chỉ đáng tin khi vượt khoảng **≥ 5–10% QPS**.

**B3.** Bảng PaySim (`results/fraud.csv`, dòng 2–25):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| `none` (dòng 2) | `exact` | 1.0000 | 1.000 | 0.8915 | 0.9796 | 16.555 |
| `hnsw` (lần 1, dòng 3–7) | `m=16,ef=5 / 10 / 40 / 100` | 0.4701 / 0.9245 / 0.9365 / 0.9484 | 0.5007 / 1.0 / 1.0 / 1.0 | 0.8383 / 0.8431 / 0.8564 / 0.8674 | 0.9562–0.9773 | 0.875–1.384 |
| `hnsw` (lần 2, dòng 8–12) | `m=16,ef=5 / 10 / 40 / 100` | 0.4824 / 0.9550 / 0.9653 / 0.9717 | 0.5006 / 1.0 / 1.0 / 1.0 | 0.8807 / 0.8867 / 0.8869 / 0.8911 | 0.9684–0.9795 | 0.921–1.437 |
| `hnsw` (lần 1, dòng 13–16) | `m=4,ef=5 / 10 / 20 / 40` | 0.4032 / 0.7357 / 0.7517 / 0.7670 | 0.5003 / 1.0 / 1.0 / 1.0 | 0.8160 / 0.8336 / 0.8586 / 0.8699 | 0.9502–0.9742 | 0.990–1.175 |
| `hnsw` (lần 2, dòng 17–20) | `m=4,ef=5 / 10 / 20 / 40` | 0.4480 / 0.8387 / 0.8541 / 0.8666 | 0.5004 / 1.0 / 1.0 / 1.0 | 0.8714 / 0.8794 / 0.8827 / 0.8829 | 0.9626–0.9774 | 0.872–1.300 |
| `ivfflat` (dòng 21–25) | `lists=265,probes=1 / 2 / 8 / 32` | 0.8795 / 0.9785 / 1.0000 / 1.0000 | 0.9997 / 1.0 / 1.0 / 1.0 | 0.8878 / 0.8904 / 0.8915 / 0.8915 | 0.9773–0.9796 | 0.986–5.561 |

- **B3a.** Ở `hnsw.ef_search=5` (dòng 3, 8, 13, 17), `fill` chỉ đạt **`0.5003–0.5007`** (< 1) vì pgvector chỉ giữ tối đa `ef_search=5` ứng viên trong hàng đợi khi duyệt HNSW nên không đủ `k=10` dòng để trả về (`ivfflat.probes=1` ở dòng 21 cũng thiếu nhẹ `0.9997`). Lỗi này **không** phát sinh exception; trong production phải phát hiện qua metric **tỉ lệ lấp đầy kết quả (`returned_k / requested_k`)** hoặc cảnh báo khi `count(*) < k`.
- **B3b.** Ở `m=16, ef_search=5` (dòng 3, 8), `recall` giảm tới `0.4701–0.4824` (mất ~52%) nhưng `catch@1%` chỉ giảm nhẹ xuống `0.8383–0.8807` (so với `0.8915` exact). Ở `m=4, ef_search=10` (dòng 14, 18), `recall` còn `0.7357–0.8387` nhưng `catch@1%` vẫn đạt `0.8336–0.8794`. Đáng chú ý, dao động giữa 2 lần build ngẫu nhiên của `m=16` (`0.8431` vs `0.8867` ở `ef_search=10`) lớn ngang hoặc hơn chênh lệch giữa `m=16` và `m=4`. Cơ chế: gian lận PaySim tập trung dày đặc quanh các mẫu `TRANSFER`/`CASH_OUT` rút cạn tài khoản, nên chỉ cần tìm được vài hàng xóm gần nhất trong cụm gian lận thì trọng số `1/(d + 0.001)` vẫn cho điểm gian lận cao. **Kết luận cho hội đồng:** đặt SLO trên **cả hai** — `catch@1%` để đảm bảo hiệu quả nghiệp vụ, và `recall@k` làm cảnh báo kỹ thuật sớm trước khi index xuống cấp.
- **B3c.** Dù exact đạt `p99 = 16.555 ms` ở 70K dòng × 10 chiều (1 client), ANN (`hnsw` `p99 = 1.19–1.44 ms`, `ivfflat` `p99 = 0.99–2.26 ms`) mua được biên độ trễ **10–15×** để gánh tải đồng thời cao. Ở quy mô **100 triệu giao dịch** (~1 426× tập 70K), exact kNN tuyến tính sẽ tốn ~`1 426 × 13.374 ms ≈ 19 giây/truy vấn`, hoàn toàn phá vỡ SLO 25 ms — ở quy mô này ANN là bắt buộc.
- **B3d.** Tỉ lệ gian lận PaySim trôi mạnh theo tuần; nếu hồ sơ gian lận trong bộ nhớ "già" đi và không nạp thêm mẫu mới, các thủ đoạn mới sẽ không có hàng xóm tương tự trong bộ nhớ khiến `catch@1%` giảm dù `recall@k` với tập cũ không đổi. Vì vậy luật độ tươi **`insert_lag_p99_s ≤ 2 s`** ở Phần D là bắt buộc để ca gian lận vừa xác nhận chặn được ngay các giao dịch kế tiếp.

---

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, dòng 2–22):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (`9.78%`, dòng 2–8) | `post-filter` / `rls` | 0.387 / 0.387 | 0.3723 / 0.3723 | 0.996 / 3.627 | 0 / 0 | `HNSW index scan` |
| 1 (`9.78%`) | `iterative-strict` / `relaxed` | 1.0 / 1.0 | 0.9187 / 0.9280 | 1.475 / 1.298 | 0 / 0 | `HNSW index scan` |
| 1 (`9.78%`) | `exact-btree` / `rls-iterative` | 1.0 / 1.0 | 1.0000 / 0.9187 | 12.436 / 4.937 | 0 / 0 | `btree bitmap+sort` / `HNSW` |
| 1 (`9.78%`) | `qdrant` | 1.0 | 0.9967 | 3.995 | 0 | `filtered HNSW (17605 pts)` |
| 18 (`1.04%`, dòng 9–15) | `post-filter` / `rls` | 0.044 / 0.044 | 0.0437 / 0.0437 | 1.792 / 3.455 | 0 / 0 | `HNSW index scan` |
| 18 (`1.04%`) | `iterative-strict` / `relaxed` | 1.0 / 1.0 | 0.9090 / 0.9477 | 13.356 / 6.180 | 0 / 0 | `HNSW index scan` |
| 18 (`1.04%`) | `exact-btree` / `rls-iterative` | 1.0 / 1.0 | 1.0000 / 0.9090 | 3.283 / 17.546 | 0 / 0 | `btree bitmap+sort` / `HNSW` |
| 18 (`1.04%`) | `qdrant` | 1.0 | 1.0000 | 3.080 | 0 | `payload-index scan (1864 pts)` |
| 95 (`0.20%`, dòng 16–22) | mọi chế độ PG | 1.0 | 1.0000 | 0.921–5.381 | 0 | `btree bitmap + sort` |
| 95 (`0.20%`) | `qdrant` | 1.0 | 1.0000 | 2.879 | 0 | `payload-index scan (358 pts)` |

- **C1.** Kỳ vọng tính tay (`ef_search × tỉ lệ / k`): ở chi nhánh 1 (`9.78%`), `40 × 0.0978 / 10 = 0.391` khớp sát `0.387` (`post-filter` và `rls`, dòng 2, 6); ở chi nhánh 18 (`1.04%`), `40 × 0.0104 / 10 = 0.0416` khớp sát `0.044` (dòng 9, 13). Giao dịch viên chi nhánh 1% sẽ thấy màn hình trả về **0–1 giao dịch tương tự** thay vì 10 giao dịch, làm mất tác dụng chấm điểm. Kiểm thử chỉ đếm `foreign_rows = 0` vẫn báo đạt dù hệ thống đang hỏng nặng về `fill` và `recall`.
- **C2.** Ở chi nhánh nhỏ nhất (`95`, `0.20%`, 358 dòng), planner chọn **`btree bitmap + sort`**, quét trực tiếp toàn bộ 358 dòng của chi nhánh nên đạt `recall = 1.0` (`p99 = 0.921–5.381` ms). Ở chi nhánh 10% (`1`, 17 605 dòng), `exact-btree` tốn **`p99 = 12.436` ms** (`p50 = 8.351` ms, dòng 5), chậm hơn ~8–10× so với iterative HNSW (`1.298–1.475` ms). **Luật chọn đường:** dưới ngưỡng ~`2 000–3 000` vector (~1–1.5% bảng) thì quét exact theo btree; trên ngưỡng đó dùng HNSW iterative scan.
- **C3.** `iterative-relaxed` nhanh hơn `iterative-strict` rõ rệt ở chi nhánh nhỏ (`p99 = 6.180` ms vs `13.356` ms ở chi nhánh 1%, dòng 11 vs 10) và thậm chí cho `recall = 0.9477` vs `0.9090` do đánh đổi thứ tự tuyệt đối lúc duyệt đồ thị để giảm số lần mở rộng. Bản `relaxed` **bắt buộc** sắp xếp lại ở truy vấn ngoài qua CTE `MATERIALIZED`, vì danh sách ứng viên từ index chưa theo đúng thứ tự khoảng cách; nếu quên sắp xếp lại, `LIMIT k` sẽ cắt nhầm các hàng xóm xa hơn, làm sai top-k và điểm gian lận.
- **C4.** Kết quả 8 phép thử `leak` (`results/leak-20261208-175637.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| `analyst + SET LOCAL branch` | 1864 | 0 | Đường an toàn đúng thiết kế |
| `analyst, quên đặt branch` | 0 | 0 | Fail-closed: thiếu ngữ cảnh trả 0 dòng |
| `pool: request trước SET (session), sau quên` | 17605 | 17605 | Rò chéo chi nhánh do ngữ cảnh bám trên connection |
| `view của superuser (security_invoker=false)` | 180000 | 178136 | View chạy quyền owner bỏ qua RLS |
| `view security_invoker=true` | 1864 | 0 | Sửa view: chạy bằng quyền người gọi |
| `hàm SECURITY DEFINER (top-k)` | 10 | 8 | Hàm chạy quyền owner trả top-k toàn ngân hàng |
| `hàm SECURITY INVOKER (top-k)` | 2 | 0 | Sửa hàm: chạy bằng quyền người gọi |
| `role BYPASSRLS (etl_job)` | 180000 | 178136 | Đúng thiết kế cho ETL, cần audit chặt |

  Cách sửa và kiểm thử CI cho 4 đường lách (`docs/GUIDE.md` mục 2.4):
  1. *Connection pool:* chỉ dùng `SET LOCAL` trong transaction (hoặc `RESET ALL`/`DISCARD ALL` khi trả kết nối). *CI:* mở 1 kết nối pool, request 1 chạy `SET app.branch_id='1'`, request 2 không set và truy vấn `tx_branch`, assert `count(*) = 0`.
  2. *View thường:* thêm `WITH (security_invoker = true)`. *CI:* kiểm tra mọi view trong `pg_views` dùng `tx_branch` phải có `security_invoker=true` và test truy vấn dưới role `analyst` cho `foreign_rows = 0`.
  3. *Hàm `SECURITY DEFINER`:* chuyển sang `SECURITY INVOKER` (hoặc kiểm soát `app.branch_id` bên trong). *CI:* truy vấn `pg_proc` kiểm tra không có hàm `prosecdef=true` truy cập `tx_branch`, hoặc gọi hàm dưới `analyst` và assert `foreign_rows = 0`.
  4. *Role `BYPASSRLS`:* chỉ cấp cho tài khoản ETL, tách khỏi role ứng dụng. *CI:* kiểm tra `pg_roles` đảm bảo role ứng dụng (`analyst`) có `rolbypassrls = false` và `rolsuper = false`.
- **C5.** Trên Qdrant (`results/branch.csv`, dòng 8, 15, 22): ở chi nhánh 1 (`17 605` điểm > `full_scan_threshold ~2 560` vector, định nghĩa `QD_FULL_SCAN_KB = 100` trong `vlab/txstore.py`), Qdrant chạy `filtered HNSW` (`recall=0.9967`, `p99=3.995` ms); ở chi nhánh 18 (`1 864` điểm) và 95 (`358` điểm < `2 560`), Qdrant chuyển sang `payload-index scan (exact)` (`recall=1.0`, `p99=3.080` và `2.879` ms) — chính là tự động hoá luật chọn đường ở C2. Vì Qdrant không có RLS, phải ép filter `branch_id` tại **API Gateway / Backend Service** lấy `branch_id` từ JWT đã xác thực; cái giá là mất lớp bảo vệ tại DB nếu có truy cập trực tiếp và tăng độ phức tạp kiểm thử phân quyền.

---

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`, dòng 3) và `results/race-hv2A202603456-pg-vchordrq-20261208-180836.json`:
- `team`: `hv2A202603456` · `engine`: `pg-vchordrq` · `opt`: `""` · `set`: `"probes=12"`
- `qps`: **`1655.3`** · `p99_ms`: **`21.35` ms** · `recall`: **`0.9195`** · `ghosts`: **`0`** · `slo_met`: **`True`**
- `insert_lag_p99_s`: **`0.108` s** · `erasure_lag_p99_s`: **`0.117` s** · `write_ratio`: **`0.996`**

Năm câu giải thích dựa trên số đo Phần A–C:
1. Từ Phần A3 (`results/ramp.csv`, dòng 35–36), `pg-hnsw` đạt đầu gối ở `conc=8–16` (`2281.7–2199.2` QPS), nên ở `conc=16` CPU 4 lõi của container bị bão hoà bởi luồng đọc.
2. Khi chạy `race` lần 1 với `pg-hnsw ef_search=32` (`results/leaderboard.csv`, dòng 2), luồng đọc `2356.0` QPS chiếm hết CPU khiến việc cập nhật đồ thị HNSW bị nghẽn: `insert_lag_p99_s` vọt lên `16.029` s (> 2 s) và `write_ratio` tụt còn `0.921` (< 0.95), trượt SLO.
3. Từ Phần B1 (`results/sweep.csv`, dòng 12–18), `pg-vchordrq` (IVF + RaBitQ) build nhanh gấp 3.69× (`18.1` s vs `66.8` s) và ghi dữ liệu chỉ cần gắn vào cụm IVF thay vì sửa liên kết nhiều tầng HNSW; khi thử `churn` (`results/churn-pg-vchordrq-20261208-180720.json`), `insert_lag_p99_s` chỉ `0.099` s và `VACUUM` mất `0.29` s (so với `38.33` s của `pg-hnsw`).
4. Chọn `probes=12` thay vì `probes=10` (`recall=0.9039` ở `results/sweep.csv`, dòng 15) để giữ biên an toàn `recall = 0.9195` > 0,90 khi chấm lại trên máy giảng viên, đồng thời vẫn giữ `p99 = 21.35` ms ≤ 25 ms.
5. Chọn họ Postgres (`pg-vchordrq`) thay vì Qdrant vì ngoài việc tránh lỗi timeout khởi tạo client trên Windows (`churn-qd-int8` ghi nhận `errors=8`), Postgres kế thừa trực tiếp RLS + `iterative_scan` / `btree` đã kiểm chứng 0 rò rỉ ở Phần C.

---

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Đề xuất lựa chọn:** **PostgreSQL sẵn có (pgvector + VectorChord `pg-vchordrq`)** tích hợp cùng hệ quản trị giao dịch hiện hữu.

1. **Số đo kiểm chứng:** Ở tải giờ cao điểm 16 client kèm ghi/xoá đồng thời (`results/leaderboard.csv`, dòng 3), cấu hình `pg-vchordrq` (`probes=12`) đạt **`1655.3` QPS**, **`p99 = 21.35` ms** (≤ 25 ms), **`recall@10 = 0.9195`** (≥ 0,90), **`0` ghost**, **`insert_lag_p99_s = 0.108` s** (≤ 2 s) và **`write_ratio = 0.996`**. Trên dữ liệu gian lận PaySim (`results/fraud.csv`), ANN giữ **`catch@1% = 0.8867–0.8911`** (tương đương exact `0.8915`). Ở chi nhánh 1% (`results/branch.csv`), chế độ `iterative-relaxed` hoặc `exact-btree` đảm bảo **`fill = 1.0`** (so với `0.044` nếu dùng `post-filter`/`rls` thường) với `p99 = 3.28–6.18` ms.
2. **Cô lập chi nhánh:** Áp dụng **Row-Level Security (`ENABLE` + `FORCE ROW LEVEL SECURITY`)** kết hợp `SET LOCAL app.branch_id` và `iterative_scan` / `btree` cho chi nhánh nhỏ. Đã kiểm thử 8 kịch bản (`results/leak-20261208-175637.json`): cấu hình đúng đạt `foreign_rows = 0` và `fail-closed` khi thiếu ngữ cảnh. Rủi ro còn lại là 4 đường lách RLS (connection pool giữ `SET` session, view `security_invoker=false`, hàm `SECURITY DEFINER`, và lạm dụng role `BYPASSRLS`), được khoá bằng kiểm thử tự động trong CI và audit danh sách role ETL.
3. **Dữ liệu nhạy cảm và quyền xoá:** Theo **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15** và **Nghị định 356/2025/NĐ-CP** (Điều 42 xác nhận NĐ 13/2023 hết hiệu lực từ 01/01/2026), lịch sử giao dịch tài chính và thông tin thẻ thuộc **dữ liệu cá nhân nhạy cảm** (NĐ 356, Điều 4 khoản 1 điểm k). Vì vector embedding được trích xuất trực tiếp từ giao dịch gắn `customer_id` và chưa khử nhận dạng hoàn toàn (Luật 91, Điều 2 khoản 1; Điều 12 khoản 1), nó vẫn là dữ liệu cá nhân. Chủ thể có quyền yêu cầu xoá (Luật 91, Điều 4 khoản 1 điểm d, Điều 14 khoản 1). Hệ thống thực hiện xoá theo `customer_id` qua bảng lineage (`0` ghost); `erasure_lag_p99_s = 0.117` s là tức thời so với hạn **phản hồi 02 ngày làm việc và thực hiện trong 20 ngày** (NĐ 356, Điều 5 khoản 4) — nút thắt nằm ở quy trình xác minh pháp lý chứ không phải kỹ thuật. Trên Postgres, `DELETE` chỉ đánh dấu dead tuple nên cần `VACUUM` (`0.29` s với `pg-vchordrq`) kết hợp mã hoá đĩa để đáp ứng xoá "bằng biện pháp an toàn, chặn khôi phục trái phép" (Luật 91, Điều 14 khoản 3). Trường hợp ngoại lệ được giữ lại (Luật 91, Điều 14 khoản 2 và Điều 19 khoản 1 điểm b: phòng chống tội phạm, nghĩa vụ lưu trữ luật chuyên ngành), hồ sơ phải được thông báo cho chủ thể (Điều 14 khoản 5) và **cách ly sang kho lưu trữ pháp lý/audit riêng**, xoá vector khỏi tập tra cứu phê duyệt trực tuyến.
4. **Vận hành theo Thông tư 09/2020/TT-NHNN:** Luồng phê duyệt thẻ chạy 24/7 không chấp nhận ngừng ngoài kế hoạch nên đạt tối thiểu **cấp độ 3** (Điều 5 khoản 4 điểm c; hoặc **cấp độ 4** nếu từ 10 triệu khách trở lên, khoản 5 điểm b). Vector gắn thông tin giao dịch xếp vào **thông tin cá nhân / hạn chế tiếp cận** (Điều 4 khoản 3–4), cần mã hoá khi lưu/truyền và phương án chống thất thoát dữ liệu (Điều 8 khoản 3–4). Nhờ dùng chung Postgres sẵn có, hệ thống kế thừa trọn vẹn quy trình: sao lưu tự động 24h, đưa ra nơi khác ngày làm việc kế tiếp và diễn tập khôi phục mỗi năm một lần (Điều 22); log tập trung 3 tháng trực tuyến / 1 năm sao lưu, đồng bộ thời gian và không cho quản trị viên sửa log của mình (Điều 26); tài khoản dịch vụ gắn cá nhân chịu trách nhiệm và quản trị truy cập qua máy trung gian (Điều 28). Nếu tách sang Qdrant riêng, ngân hàng phải đầu tư bổ sung toàn bộ hạ tầng bảo mật, sao lưu, log, phân quyền và diễn tập cho hệ thống thứ hai này.
5. **Rollback:** Nếu index mới làm tụt `catch@1%`, có thể chuyển nhanh về index cũ (hoặc tắt ANN bằng tham số phiên/câu lệnh sang `exact-btree` / tăng `probes`) chỉ trong vài chục giây mà không gián đoạn dịch vụ (đáp ứng Điều 41 TT 09/2020).
6. **Giới hạn bằng chứng:** (i) PaySim là dữ liệu mô phỏng, (ii) Cohere 100K là vector văn bản Wikipedia chỉ đóng vai trò proxy độ khó, (iii) tải đo `closed loop` có hiệu ứng coordinated omission nên đánh giá thấp đuôi độ trễ so với lưu lượng `open loop` thực tế, và (iv) 100K vector nằm gọn trong RAM container (~1 GB), khác với quy mô hàng chục/trăm triệu vector cần I/O đĩa thực tế.

---

## Ghi chú dùng AI

- **Công cụ đã dùng:** Antigravity AI Assistant.
- **Mục đích sử dụng:** Gỡ lỗi kết nối IPv6 trên Windows (`$env:PGHOSTADDR = "127.0.0.1"`), điều phối chạy các lệnh `lab.py` Phần B–D, tổng hợp số liệu từ `results/` và hỗ trợ soạn thảo văn bản báo cáo.
- **Phần tự kiểm lại bằng số đo:** Toàn bộ bảng số liệu, độ trễ, recall, kết quả rò rỉ RLS và điểm đua đều được sinh trực tiếp từ `lab.py` trong `results/` (`sweep.csv`, `fraud.csv`, `branch.csv`, `leak-*.json`, `leaderboard.csv`, `race-*.json`) và kiểm tra tính hợp lệ bằng `py -m labkit`.
