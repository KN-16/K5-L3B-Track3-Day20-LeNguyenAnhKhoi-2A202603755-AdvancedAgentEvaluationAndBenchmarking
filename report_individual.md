# Report C-M1 — 2A202603755

Frozen at `2026-12-04T14:44:34+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `dac13471cfe4` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.13.12)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Longest simulator failure streak was 12.0 min, within 15 min.

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).

- **Checker-Bug (`traj_058`).** Tôi chọn câu “To confirm, I will return the Desk Lamp from #W6332106 with refund to credit_card_9613863. Shall I proceed? (yes/no)”. Agent trả đúng món trên đúng đơn, nhưng dùng thẻ khác để hoàn tiền. Golden dùng phương thức thanh toán gốc `paypal_6828616`. Cả hai đều dẫn đến trạng thái yêu cầu trả hàng, nên checker cũ chỉ xét trạng thái đơn đã cho PASS. Strict checker kiểm tra cả phương thức hoàn tiền nên cho FAIL.
- **Simulator-Drift (`traj_005`).** Tôi chọn câu “I'm sure it's #W2144641.” Mã đơn đó không nằm trong các đơn của người dùng. Đơn cần đổi Yoga Mat là `#W4296482`. Tool trả “Error: order #W2144641 not found” và agent chuyển ca sang người hỗ trợ. Lượt chạy này đo tác động của dữ liệu sai do simulator cung cấp.

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  |  |  |  | 47 | 0.47 |  |
| Reference (GV) |  |  |  | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  |  |  |  | 0 | 0.0 |  |

![waterfall](reports/waterfall_gap.png)

Pass^1 was 43.00% in Run 0 and 90.00% in Run 3 with a gap of +47.00 percentage points. The changes were Harness +24.00 pp (+51.1% of the gap), Simulator +7.00 pp (+14.9% of the gap), Model +16.00 pp (+34.0% of the gap). Harness had the largest absolute effect and is priority #1. The replication residual (GV reference minus Run 3) was +0 passes (+0.00 pp) against the GV reference of 90.00%.

Tôi chạy thêm tám cấu hình có sẵn trên cùng 45 task, mỗi task bốn trial, với cùng seed và trần 15 USD mỗi run. Giữ simulator và model ở cấu hình baseline, chỉ đổi harness sang `ref` giúp pass^1 tăng từ 47,22% lên 78,89% và chi phí mô phỏng giảm từ 2,435084 USD xuống 2,347266 USD. Trong tám cấu hình, `ref/ref/ref` đạt pass^1 cao nhất với 174/180 (96,67%) và pass^4 = 86,67%. Baseline dùng để freeze là cấu hình `team/ref/team` theo giao thức C-M1.

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6632 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.

- **Harness / Infra Error.** Tôi sẽ sửa cách rút gọn phản hồi tool theo cấu trúc, giữ các trường như mã đơn, trạng thái và dữ kiện cần cho thao tác kế tiếp. Baseline có 67/95 failed trial bị cắt phản hồi và không ghi thành công. Tôi kỳ vọng số ca này giảm và pass^1 tăng khi chạy lại trên cùng clean slice.
- **Tool Schema / Arg Error.** Tôi sẽ kiểm tra tham số bắt buộc trước khi gọi write tool, gồm `address`, `reason` và `payment_method_id`. Nếu dữ kiện thiếu, agent phải hỏi user và xin xác nhận trước khi ghi. Tôi kỳ vọng giảm số lỗi schema không phục hồi từ mức 9/95 và cải thiện pass^4.

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
