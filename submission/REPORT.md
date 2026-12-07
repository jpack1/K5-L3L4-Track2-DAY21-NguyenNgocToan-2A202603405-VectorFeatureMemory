# Báo cáo Lab 21 — Tra giao dịch tương tự trong luồng phê duyệt thẻ

**Nguyễn Ngọc Toàn · MSSV 2A202603405 · Mã đua `hv2A202603405`**

**Môi trường đo.** Windows 11 Home, AMD Ryzen 5 5600H (6 lõi vật lý, 12 luồng), 15,41 GiB RAM. Docker dùng `compose.yaml`, ghim CPU logic 0–3 cho PostgreSQL và 4–7 cho Qdrant. Theo ghi chú khi đo, dùng `PGHOSTADDR` để kết nối qua IPv4 khi đường IPv6 gặp lỗi, bật cgroup v2 để đọc bộ đếm CPU/throttling và thêm ngoại lệ Microsoft Defender trong lúc đo để giảm nhiễu do quét tệp. Bản `ramp.csv` từ đợt trước được dọn để bắt đầu lại phép đo trên môi trường đã điều chỉnh. Bản nộp giữ cả hai lượt đo ngày 07/12 để đối chiếu độ dao động. Docker hiện báo cgroup v2.

**Dữ liệu.** PaySim dùng để đo chất lượng bắt gian lận, dữ liệu sinh dùng để kiểm lọc chi nhánh, Cohere 100K dùng để tạo tải ANN. Tính lại bằng `vlab.bank.fidelity` trên tệp chi nhánh đã sinh, tỷ lệ gian lận PaySim và bộ sinh lần lượt là 0,296% và 0,297%. KS của log số tiền là 0,0053 cho giao dịch hợp lệ và 0,0324 cho giao dịch gian lận. Các số này mô tả độ khớp trên những đại lượng đã hiệu chỉnh.

## Phần A: ngân sách SLO

**A1.** Ngân sách đề xuất cho đường xử lý đồng bộ, tính theo kịch bản 100 ms của đề bài.

| Bước | Ngân sách (ms) | Thành phần chi phí |
|---|---:|---|
| Nhận yêu cầu và trả phản hồi | 20 | Mạng, giải mã và mã hoá phản hồi |
| Tra feature và chuẩn hoá vector | 15 | Đọc trạng thái, biến đổi feature |
| Tra vector | 25 | Đi đến kho vector, truy vấn và đọc top-k |
| Chạy mô hình và luật quyết định | 25 | Chấm điểm, áp ngưỡng và luật nghiệp vụ |
| Ghi nhận quyết định | 10 | Ghi dấu vết cần thiết trên đường đồng bộ |
| Dự phòng | 5 | Dao động ngắn của hàng đợi và lịch CPU |
| **Tổng** | **100** | |

Sau khi dành 75 ms cho các bước còn lại và dự phòng, tra vector còn 25 ms. p99 đặt ngưỡng cho phần đuôi, nơi một tỷ lệ nhỏ các lượt tra chậm có thể làm giao dịch vượt hạn dù trung bình thấp. Cần đo p99 toàn luồng vì phân vị của tổng phụ thuộc vào việc các bước chậm có xảy ra cùng lúc hay không.

**A2.** Exact kNN với một client đạt **p50 12,318 ms và p99 17,094 ms**. Với 70.119 vector 10 chiều trong tập nhớ (`step ≤ 327`, tính lại theo cách chia của `fraud`), exact còn khoảng 7,9 ms trong ngân sách ở phép đo này. Giả sử chi phí tỷ lệ với số dòng, điểm chạm 25 ms là `70.119 × 25 / 17,094 ≈ 103.000` dòng. Đây là mốc để đo lại khi tăng quy mô hoặc concurrency. Nếu quét toàn bộ vẫn vượt ngân sách ở tải mục tiêu, cần ANN hoặc một bộ lọc thu hẹp tập quét. [fraud.csv, dòng exact](../results/fraud.csv)

**A3.** Với `ef_search=40`, đầu gối nằm khoảng **8–16 client**. Lượt sau tăng từ 2.035,1 lên 2.408,3 QPS khi tăng 4 → 8 client, rồi còn 2.197,5 QPS ở 16 client trong khi p99 tăng từ 6,16 lên 19,19 ms. Lượt đầu vẫn tăng QPS từ 8 → 16 → 32 client, nhưng mức tăng giảm từ khoảng 9,3% xuống 2,6%. Kiểm tra Little ở lượt sau cho `2.408,3 × 0,00332 ≈ 8,00` và `2.197,5 × 0,00728 ≈ 16,00`. Ở 8 client, thông lượng thấp hơn trong hai lượt là 2.159,8 QPS, p99 cao hơn là 9,07 ms. Với giả định một lượt tra mỗi giao dịch và điều kiện giống benchmark, cần tối thiểu `ceil(2.000 / 2.159,8) = 1` replica tương đương. Ước lượng này dành cho tải đọc closed loop, chưa tính dự phòng mất replica hoặc ghi/xoá đồng thời. [ramp.csv](../results/ramp.csv) · [Biểu đồ tải](../results/ramp.png)

## Phần B: index và đánh đổi

**B1.** Điểm ít tốn công tìm kiếm nhất đã đo có recall@10 ≥ 0,90 cho từng engine. Tất cả dùng build mặc định, Cohere và 8 client khi đo QPS.

| Engine | Build (s) | Dung lượng (MB) | RAM container (MB) | Tham số tìm | Recall | QPS | p99 (ms) |
|---|---:|---:|---:|---|---:|---:|---:|
| pg-hnsw | 66,4 | 371,1 | 889,4 | `ef_search=20` | 0,9067 | 3.192,9 | 5,88 |
| pg-vchordrq | 11,0 | 394,5 | 871,7 | `probes=20` | 0,9529 | 1.447,8 | 13,22 |
| qd-int8 | 12,1 | 755,0 | 944,7 | `ef=32` | 0,9071 | 3.008,2 | 4,72 |

VectorChord build nhanh khoảng **6,0 lần** so với HNSW (66,4 / 11,0). Ở gần cùng recall, `probes=20` đạt 0,9529 và 1.447,8 QPS, còn HNSW `ef_search=40` đạt 0,9543 và 2.292,4 QPS. `probes=10` cho 1.966,0 QPS nhưng recall 0,8994, dưới ngưỡng. Thăm thêm cụm giúp tìm thêm hàng xóm, đồng thời tăng lượng ứng viên phải chấm. Dung lượng PostgreSQL là dung lượng index, còn Qdrant báo dung lượng collection, gồm cả dữ liệu giữ để phục vụ tra cứu và rescoring. `halfvec` chưa được đo, nên chưa có số giảm dung lượng index hay tăng QPS trên máy này. [sweep.csv](../results/sweep.csv) · [Đường cong recall–QPS](../results/pareto.png)

**B2.** Ba lượt lặp `qd-int8`, `ef=64`, 8 client lúc 17:58:21, 17:58:36 và 17:58:51 đạt **2.882,5 / 2.783,9 / 2.684,5 QPS**, cùng recall **0,9526**. Biên độ là 198,0 QPS, khoảng 7,1% so với trung bình ba lượt. Chênh lệch QPS cỡ đó cần lặp ở cả hai cấu hình trước khi xếp hạng. Ví dụ, hai điểm gần ngưỡng recall của pg-hnsw và qd-int8 trong bảng B1 cách nhau 184,7 QPS, nằm trong biên độ quan sát này. Recall cố định ở ba lượt truy vấn cùng một index. Muốn đánh giá dao động do build, cần lặp cả bước build. [sweep.csv](../results/sweep.csv)

**B3.** Exact và IVFFlat là các dòng đo trực tiếp. Các ô HNSW ghi khoảng min–max qua ba lần build độc lập. Catch là tỷ lệ bắt ở FPR 1%.

| Index và tham số | Recall@10 | Fill | Catch@1% | AUC | p99 (ms) |
|---|---:|---:|---:|---:|---:|
| Exact | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 17,094 |
| HNSW m=16, ef=5 | 0,4688–0,4811 | 0,5005–0,5006 | 0,8588–0,8670 | 0,9577–0,9628 | 0,771–0,926 |
| HNSW m=16, ef=40 | 0,9442–0,9762 | 1,0000 | 0,8765–0,8913 | 0,9762–0,9794 | 0,894–1,011 |
| HNSW m=4, ef=5 | 0,4131–0,4627 | 0,5004–0,5006 | 0,8599–0,8840 | 0,9583–0,9678 | 0,744–0,874 |
| HNSW m=4, ef=40 | 0,8455–0,8942 | 1,0000 | 0,8780–0,8858 | 0,9756–0,9786 | 0,808–0,894 |
| IVFFlat, lists=265, probes=1 | 0,8684 | 1,0000 | 0,8867 | 0,9764 | 0,846 |
| IVFFlat, lists=265, probes=2 | 0,9736 | 1,0000 | 0,8895 | 0,9789 | 1,019 |
| IVFFlat, lists=265, probes=4 | 0,9982 | 1,0000 | 0,8915 | 0,9796 | 1,609 |

- **B3a.** Khi `ef_search=5` với `k=10`, tập ứng viên ban đầu thường chỉ đủ khoảng nửa số dòng yêu cầu. Truy vấn vẫn thành công. Theo dõi phân phối `returned_count / k` và tỷ lệ truy vấn trả dưới k theo index và chi nhánh. [fraud.csv](../results/fraud.csv)
- **B3b.** So với exact, m=16, ef=5 giảm khoảng 51,9–53,1 điểm phần trăm recall, nhưng chỉ giảm 2,45–3,27 điểm catch. Với m=4, ef=40, fill đủ và recall giảm 10,6–15,5 điểm, còn catch giảm 0,57–1,35 điểm. Khi giữ ef=5 cho cả hai build, khoảng catch chồng lên nhau. Đồ thị thưa thay đổi tập hàng xóm tìm được. Điểm gian lận đặt trọng số cao lên hàng xóm rất gần, nên mất các hàng xóm xa hoặc cùng nhãn có thể ít ảnh hưởng đến thứ hạng điểm. Đặt ngưỡng cho cả recall để kiểm chất lượng truy hồi và catch ở FPR cố định để kiểm hiệu quả nghiệp vụ. [fraud.csv](../results/fraud.csv) · [Cách tính điểm](../vlab/bank.py#L225)
- **B3c.** IVFFlat ở `probes=4` giữ catch 0,8915 và giảm p99 từ 17,094 còn 1,609 ms, tức dành thêm khoảng 15,5 ms cho tải biến động và bước khác. Ngoại suy tuyến tính exact lên 100 triệu dòng cho khoảng 24 giây, trước khi xét thay đổi cache, I/O và song song hoá. Ở quy mô này cần giới hạn số vector chấm mỗi truy vấn và đo lại recall, catch cùng p99. [fraud.csv](../results/fraud.csv)
- **B3d.** Nếu mẫu gian lận đổi theo tuần, hàng xóm có nhãn cũ có thể kém đại diện cho ca mới, làm catch giảm ở cùng FPR. SLO độ tươi giảm thời gian từ lúc xác nhận đến lúc hồ sơ có thể được tra. Cần đo catch theo cửa sổ thời gian và kiểm soát độ trễ xác nhận nhãn, vì benchmark ghi ngay các hồ sơ đã có sẵn. [Mô tả PaySim và độ trôi](../docs/GUIDE.md#3-dữ-liệu-ba-tầng-ba-câu-hỏi)

## Phần C: lọc theo chi nhánh và RLS

Mỗi ô ghi **fill / recall / p99 ms** ở lần đo sau (18:19). Cả 42 dòng có `foreign_rows=0`. Ở chi nhánh 1 và 18, PostgreSQL dùng HNSW cho các chế độ ngoài exact-btree. Ở chi nhánh 95, cả sáu chế độ PostgreSQL dùng btree bitmap + sort. [branch.csv](../results/branch.csv)

| Chế độ | CN 1 (9,78%) | CN 18 (1,04%) | CN 95 (0,20%) |
|---|---|---|---|
| post-filter | 0,390 / 0,3757 / 1,244 | 0,045 / 0,0450 / 1,207 | 1 / 1 / 1,801 |
| iterative-strict | 1 / 0,9147 / 1,666 | 1 / 0,9047 / 37,709 | 1 / 1 / 1,125 |
| iterative-relaxed | 1 / 0,9187 / 2,450 | 1 / 0,9420 / 6,912 | 1 / 1 / 1,110 |
| exact-btree | 1 / 1 / 9,048 | 1 / 1 / 2,860 | 1 / 1 / 1,074 |
| rls | 0,390 / 0,3757 / 4,036 | 0,045 / 0,0450 / 3,398 | 1 / 1 / 3,517 |
| rls-iterative | 1 / 0,9147 / 3,718 | 1 / 0,9047 / 40,039 | 1 / 1 / 3,644 |
| qdrant | 1 / 0,9967 / 2,400 | 1 / 1 / 1,973 | 1 / 1 / 4,023 |

**C1.** Nếu 40 ứng viên có thành phần chi nhánh gần tỷ lệ toàn bảng, số dòng giữ lại kỳ vọng lần lượt là 3,912 / 0,416 / 0,080, tương ứng fill khoảng 0,391 / 0,042 / 0,008 khi dùng HNSW rồi lọc. Post-filter và RLS đo được 0,390 và 0,045 ở hai chi nhánh đầu, gần kỳ vọng. Chi nhánh 95 đạt fill 1 do planner chuyển sang exact. Ở chi nhánh 18, giao dịch viên thấy trung bình 0,45 dòng trên 10 dòng mong đợi, nên nhiều truy vấn sẽ rỗng. Có thể đạt kiểm thử 0 dòng lạ ngay cả khi kết quả thiếu gần hết. Cần kiểm cả cô lập, fill và recall trên chi nhánh có đủ dữ liệu.

**C2.** PostgreSQL chọn `btree bitmap + sort` cho chi nhánh 95 ở cả sáu chế độ PG. Sau khi lọc ra khoảng 358 dòng, nó tính khoảng cách và sắp xếp chính xác, đạt recall 1. Với chi nhánh 1, exact-btree đạt p99 **9,048–9,682 ms** qua hai lượt, còn iterative-strict đạt **1,608–1,666 ms** với recall 0,9147. Có thể ưu tiên btree + exact ở quy mô vài trăm đến khoảng 1.900 dòng theo các điểm đã đo. Với khoảng 17.600 dòng, cân nhắc iterative ANN nếu cần p99 thấp và chấp nhận recall đo được. Điểm chuyển cụ thể cần đo thêm dưới tải.

**C3.** Với chi nhánh 18, cả hai iterative scan cho fill 1. Relaxed đạt recall 0,9420 và p99 6,612–6,912 ms, còn strict đạt 0,9047 và 37,709–39,298 ms. Ở chi nhánh 1, khác biệt p99 nhỏ hơn và relaxed chậm hơn trong lần đo sau. Strict giữ thứ tự khoảng cách khi quét tiếp. Relaxed cho phép ứng viên đến hơi lệch thứ tự. CTE `MATERIALIZED` cùng `ORDER BY d + 0` ngoài CTE sắp lại các ứng viên đã lấy. Nếu bỏ bước đó, API có thể trả thứ tự sai và phần tử đầu có thể không phải ứng viên gần nhất.

**C4.** Cả tám phép thử khớp kỳ vọng của lab, gồm cả các tình huống được cài để quan sát rò rỉ. [Kết quả leak](../results/leak-20261207-181859.json)

| Phép thử | Dòng thấy | Dòng lạ | Ý nghĩa |
|---|---:|---:|---|
| Analyst, chi nhánh theo transaction | 1.864 | 0 | Policy giới hạn theo chi nhánh |
| Analyst thiếu ngữ cảnh | 0 | 0 | Fail-closed |
| Pool, ngữ cảnh cũ ở mức session | 17.605 | 17.605 | Request sau dùng ngữ cảnh của request trước |
| View của superuser | 180.000 | 178.136 | Quyền của chủ view bỏ qua RLS |
| View security invoker | 1.864 | 0 | Quyền người gọi áp RLS |
| Hàm security definer | 10 | 8 | Top-k chạy với quyền owner |
| Hàm security invoker | 2 | 0 | RLS giữ đúng chi nhánh, còn thiếu top-k |
| Role ETL có BYPASSRLS | 180.000 | 178.136 | Quyền toàn bảng phải được cô lập và audit |

1. **Pool.** Đặt role và chi nhánh trong transaction từ ngữ cảnh đã xác thực. CI tái dùng cùng một connection cho A, một request thiếu ngữ cảnh và B, rồi kiểm lần lượt chỉ A, rỗng và chỉ B. Chạy cả nhánh commit lẫn rollback.
2. **View.** Dùng `security_invoker=true` cho view mà API đọc. CI gọi từng view dưới role ứng dụng trên dữ liệu mẫu A/B và kiểm tập ID mong đợi của từng chi nhánh.
3. **Hàm.** Dùng `SECURITY INVOKER` cho hàm tra cứu, hạn chế quyền gọi hàm đặc quyền. CI cho vector gần nhất nằm ở B, gọi hàm dưới role của A và kiểm mọi kết quả đều thuộc A.
4. **Role đặc quyền.** Role ứng dụng là `NOBYPASSRLS`, không kế thừa quyền ETL hay superuser. CI kiểm đồ thị cấp role và thử dưới đúng tài khoản API trên dữ liệu A/B, đồng thời kiểm danh sách role đặc quyền theo allowlist.

**C5.** `plan` của Qdrant báo scan chính xác với 358 và 1.864 điểm khớp, HNSW có lọc với 17.605 điểm. `full_scan_threshold` 100 KiB tương đương khoảng 2.560 vector float32 10 chiều, cùng nguyên tắc dùng exact khi tập đã lọc nhỏ. Gateway xác thực yêu cầu, lấy chi nhánh từ danh tính đã xác thực rồi tự gắn filter bắt buộc trên mọi đường truy cập. Chỉ tài khoản dịch vụ của gateway được kết nối đến Qdrant. Cách này thêm một lượt qua dịch vụ và yêu cầu kiểm thử mọi endpoint, nhất là đường đọc theo ID và truy vấn hàng loạt.

## Phần D: cuộc đua giờ cao điểm

**Lượt chọn để phát lại.** 19:19:08, `qd-int8`, build mặc định, `ef=64`, 16 client trong 60 giây. Điểm **2.487,1 QPS**, p99 **13,48 ms**, recall@10 sau tải **0,9561**, **0 ghost**, **0 lỗi**, insert lag p99 **0,377 s**, erasure lag p99 **0,323 s**, write ratio **0,996** (2.995/3.000 insert và 239/240 lượt xoá khách hàng). Lượt 1 chỉ trượt `no_errors`. Có 7 lỗi và cả ba mẫu lỗi ghi client sẵn sàng sau khi cửa sổ đo đã bắt đầu. Đã dùng 2/3 lượt. [Leaderboard](../results/leaderboard.csv) · [JSON lượt đạt](../results/race-hv2A202603405-qd-int8-20261207-191908.json) · [JSON lượt 1](../results/race-hv2A202603405-qd-int8-20261207-185527.json) · [Cấu hình phát lại](race-config.json)

1. A3 cho thấy pg-hnsw đi qua vùng đầu gối ở khoảng 8–16 client, nên ở 16 client cần xét p99 dưới tải ghi/xoá đồng thời. [Ramp](../results/ramp.csv)
2. B1 cho thấy `ef=32` của qd-int8 đạt 3.008,2 QPS nhưng recall 0,9071 sát ngưỡng, còn `ef=64` cho recall 0,9526 ở 2.710,5 QPS tại điểm sweep ban đầu. [Sweep](../results/sweep.csv)
3. Ba lượt lặp B2 ở `ef=64` dàn từ 2.684,5 đến 2.882,5 QPS, nên quyết định dựa vào vùng an toàn của recall và p99 qua nhiều lượt. [Sweep](../results/sweep.csv)
4. C cho thấy payload filter trên bộ chi nhánh 1,04% giữ fill và recall bằng 1, đủ để thử tiếp phương án Qdrant có gateway bắt buộc lọc. [Branch](../results/branch.csv)
5. Khi dượt cùng 16 client và cùng chỉ tiêu ghi/xoá, cả ba lượt pg-hnsw `ef_search=40` có p99 34,51–42,79 ms, còn ba lượt qd-int8 `ef=64` cuối đạt 12,91–14,16 ms với recall 0,9507–0,9552, tạo khoảng đệm cho lượt chấm. [Dượt pg-hnsw](../results/churn-pg-hnsw-20261207-184703.json), [lượt 2](../results/churn-pg-hnsw-20261207-184929.json), [lượt 3](../results/churn-pg-hnsw-20261207-185153.json) · [Dượt qd-int8](../results/churn-qd-int8-20261207-191435.json), [lượt 2](../results/churn-qd-int8-20261207-191553.json), [lượt 3](../results/churn-qd-int8-20261207-191711.json)

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Đề xuất thử nghiệm.** Postgres giữ hồ sơ và lineage, Qdrant phục vụ tra cứu qua gateway. Lượt `qd-int8` đạt **2.487,1 QPS, p99 13,48 ms, recall 0,9561**. Collection thử lọc đạt fill 1 ở chi nhánh 1,04%. Catch@1% **89,15%** đo trên PaySim exact và IVFFlat `probes=4`. Cần đo catch trực tiếp với Qdrant trên vector giao dịch có lọc trước khi đưa vào quyết định. [Race](../results/leaderboard.csv) · [Branch](../results/branch.csv) · [Fraud](../results/fraud.csv)

**Cô lập.** Gateway bắt buộc gắn chi nhánh từ danh tính đã xác thực và từ chối khi thiếu phạm vi. Postgres dùng RLS, role thường và ngữ cảnh trong transaction. Lab đã kiểm pool, view, hàm và role đặc quyền. Rủi ro còn lại gồm endpoint thiếu filter, gán nhầm chi nhánh và lộ thông tin xác thực dịch vụ.

**Xoá dữ liệu.** Với vector còn liên kết khách hàng, áp dụng biện pháp bảo vệ dữ liệu nhạy cảm theo NĐ 356 Điều 4 khoản 1 điểm k và khoản 2. Luật 91 Điều 4 khoản 1 điểm d và Điều 14 khoản 1 nêu quyền yêu cầu xoá. Dùng `customer_id` tra lineage, chặn đọc và tái nạp, xoá mọi bản phục vụ và xác minh hoàn tất. Lab đạt erasure lag p99 **0,323 s**, 0 ghost. So với mốc phản hồi 2 ngày làm việc và thực hiện 20 ngày theo NĐ 356 Điều 5 khoản 4, thời gian có thể chủ yếu nằm ở xác minh yêu cầu và phối hợp các kho dữ liệu. VACUUM và tối ưu segment thu hồi lưu trữ. Để xoá an toàn theo Điều 14 khoản 3, quản lý vòng đời snapshot và áp lại sổ xoá trước khi phục hồi. Nếu có căn cứ giữ được xác nhận theo Điều 14 khoản 2 và Điều 19, cách ly hồ sơ buộc lưu, gỡ vector khỏi index phục vụ và thông báo theo Điều 14 khoản 5 khi không thể xoá vì lý do chính đáng. [Luật 91](https://vanban.chinhphu.vn/?docid=214590&pageid=27160) · [NĐ 356](https://vanban.chinhphu.vn/default.aspx?docid=216387&pageid=27160)

**Vận hành.** Giả thiết phục vụ 24/7 và không chấp nhận ngừng ngoài kế hoạch dẫn tới thiết kế sơ bộ theo cấp 3 (TT 09 Điều 5 khoản 4 điểm c). Xác nhận lại theo quy mô khách hàng và cấp của các thành phần (khoản 5, 7). Đề xuất coi vector liên kết giao dịch là thông tin cá nhân hạn chế tiếp cận, mã hoá khi lưu và chống thất thoát (Điều 4, 8). Bổ sung cho Qdrant sao lưu tự động trong 24 giờ, bản sao ngoài hệ thống trước hạn ngày làm việc kế tiếp và thử khôi phục hằng năm (Điều 22). Tập trung log 3 tháng trực tuyến và 1 năm sao lưu (Điều 26), gán chủ tài khoản dịch vụ, phân quyền tối thiểu, giám sát quản trị qua máy trung gian (Điều 28, 30). Thiết kế an toàn, kiểm thử và phê duyệt trước triển khai (Điều 37, 41, 42). [TT 09](https://congbao.chinhphu.vn/van-ban/thong-tu-so-09-2020-tt-nhnn-32321/33063.htm) · [Bãi bỏ Điều 25](https://vbpl.moj.gov.vn/nganhangnhanuoc/Pages/vbpq-print.aspx?ItemID=171687&dvid=326)

**Rollback.** Nếu catch giảm, chuyển về bộ chấm điểm trước bằng cờ cấu hình sau khi xác nhận đường cũ đã nhận đủ lệnh xoá. Mục tiêu diễn tập là 5 phút. PaySim mô phỏng giao dịch, Cohere là proxy, closed loop có thể đánh giá thấp p99 và 100K vector vừa RAM. Cần kiểm thêm với open loop và quy mô mục tiêu.

## Ghi chú dùng AI

**Công cụ:** Claude Code (mô hình Claude Opus 5.5) trong VS Code, ngày 07/12/2026.

**AI được dùng vào:**

1. **Tra cứu và tóm tắt** README, GUIDE, LAB, RUBRIC, RULES.
2. **Cài đặt môi trường (CP0):**
   - tạo venv Python 3.13 qua `uv`, vì Python 3.14 mặc định nằm ngoài khoảng 3.11–3.13 và Python 3.11 không cài được `numpy==2.5.5`;
   - chạy `download_data.py` và `docker compose up -d`;
   - chuyển `data/paysim/` về đúng chỗ vì zip bị giải nén vào thư mục con;
   - chạy `prepare` và `bank-prepare`.
3. **Gỡ lỗi môi trường Windows**, không sửa tệp frozen nào:
   - **Lỗi IPv6:** `localhost` phân giải ra `::1` trước, làm kết nối Postgres treo khoảng 130 s và lượt `ramp` đầu trả QPS = 0. Sửa bằng `PGHOSTADDR=127.0.0.1`.
   - **Lỗi cgroup:** Docker Desktop chạy cgroup v1, làm `srvCPU` để trống và `lab.py plot` bị crash. Đã bật cgroup v2 qua `.wslconfig`. Theo yêu cầu của tôi, AI xoá `results/ramp.csv` cũ và chạy lại `ramp` 2 lượt; lượt đầu đo khi cache Postgres còn lạnh.
   - **Client khởi động trễ:** lỗi `client ready after the measurement window started` xuất hiện trong `churn` và race lượt 1. AI đo thời gian khởi động bằng một script chẩn đoán đặt ngoài `results/` và đề xuất thêm exclusion cho Windows Defender. Tôi tự thêm exclusion.
4. **Chạy các lệnh đo CP1–CP4 và commit kết quả:**
   - `fraud`, `build`, `ramp`, `sweep`, `plot`, `branch` (2 lượt), `leak`;
   - 14 lượt `churn`;
   - 2 lượt `race`.

   Điểm lặp lại cho câu B2 (`qd-int8 ef=64`) do AI chọn vì index đó đang được build sẵn.
5. **Giải thích khái niệm và đặt câu hỏi gợi ý** về đầu gối, định luật Little, fill so với `ef_search` × tỉ lệ chi nhánh, độ tươi của Qdrant, và chi phí insert HNSW trong Postgres.

**AI không làm:**

- không viết câu trả lời A1–E hay memo Phần E;
- không chọn cấu hình race. Tôi tự chọn các ứng viên churn (`qd-int8 ef=32/64/128`, `pg-hnsw ef_search=40`) và cấu hình race `qd-int8 ef=64`.

**Cách tôi kiểm tra lại:** Tôi tự mở các tệp trong `results/` (`fraud.csv`, `ramp.csv`, `sweep.csv`, `branch.csv`, `leak-*.json`, `churn-*.json`, `race-*.json`, `leaderboard.csv`) và đối chiếu từng con số dẫn trong báo cáo với dòng hoặc trường tương ứng.

