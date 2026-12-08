# LAB 22 · Báo cáo: engine + quant nào cho Trợ lý Vận hành trên máy của chúng tôi?

Nhóm NguyenMinhThanh · Máy Windows x64, AMD Ryzen 5 7500F, RAM 32 GB DDR5, Radeon RX 9060 XT 16 GB · Engine llama.cpp b12977 (Vulkan)

Họ tên:Nguyễn Minh Thành
MSSV: 2A202603884

Model Qwen3-8B · Ngày đo 08/12/2026

## Khuyến nghị

Dùng llama-server b12977 (Vulkan) với **Qwen3-8B-Q4_K_M, `-np 4`**, đặt khối hướng dẫn và công cụ cố định ở đầu prompt. Bản này qua cả cửa KLD và LogiX. Tại knee **2,336 req/s**, goodput đạt **2,127 req/s**, TTFT p95 **0,56 s** và ITL p95 **40,7 ms**.

| | Giá trị | Lấy từ |
|---|---|---|
| Bản quant khuyến nghị | Qwen3-8B-Q4_K_M | `results/quant.json` |
| Số slot (-np) | 4 | `results/sweep.json` |
| Knee dưới SLO (req/s) | 2,336 | `results/sweep.json` |
| SLO đã ghi trước khi đo | TTFT p95 ≤ 2 s · ITL ≤ 100 ms | Mục 4 |

## 1 · KV calculator

Với cache f16, số byte mỗi token bằng `2 × số lớp × số KV head × head_dim × 2 byte`. Hệ số 2 đầu tiên tính cả K và V. Số MiB của cache bằng số byte mỗi token nhân số ô cache rồi chia cho 1.048.576. Với `q8_0`, mỗi block 32 phần tử chiếm 34 byte, gồm 32 byte dữ liệu và 2 byte hệ số scale.

| Config | Byte/token f16 | MiB ở 4.096 token |
|---|---:|---:|
| Qwen3-0.6B | 114688 | 448 |
| Qwen3-1.7B | 114688 | 448 |
| Qwen3-4B | 147456 | 576 |
| Qwen3-8B | 147456 | 576 |
| Qwen3-14B | 163840 | 640 |

Ở `-c 4096 -np 1`, llama-server dùng đúng 4.096 ô cache và offload 37/37 lớp của Qwen3-8B Q4_K_M. Với f16, số tính và số đo cùng là **576 MiB**. Với `q8_0`, cả hai cùng là **306 MiB**. Sai lệch là **0,00%** ở cả hai phép đối chiếu. `q8_0` tiết kiệm 270 MiB (46,9%) dung lượng KV ở độ dài này. [Số đo KV](../results/kv.json)

## 2 · Thứ tự prompt

**Dự đoán trước khi đo.** A sẽ có TTFT thấp nhất vì giữ tiền tố cố định qua các lượt. Hai biến thể B sẽ gần nhau vì token thời gian thay đổi sớm trong prompt, khiến phần sau khó dùng lại từ KV cache dù đặt `--cache-reuse 256`.

| Biến thể | TTFT trung vị | Token xử lý lại (`prompt_n`, trung vị) | Token từ cache (`cache_n`, trung vị) |
|---|---:|---:|---:|
| A · reuse 0 | 56 ms | 42,5 | 2.990 |
| B · reuse 0 | 1.600 ms | 3.018,5 | 14 |
| B · reuse 256 | 1.487 ms | 3.018,5 | 14 |

Mỗi biến thể có 20 lượt đo và một lượt làm nóng riêng, chạy một slot với context 8.192 token và tối đa 8 token đầu ra. A giảm TTFT trung vị khoảng 28,7 lần so với B · reuse 0. Cả hai cấu hình B có cùng trung vị `cache_n` và `prompt_n`, phù hợp với dự đoán rằng `--cache-reuse 256` không khôi phục phần tiền tố bị mất trong cách sắp xếp này. Kết quả này dựa trên số token tái sử dụng và một lượt chạy cho mỗi biến thể. [Số đo thứ tự prompt](../results/prompt_order.json)

![TTFT theo lượt](../results/prompt_order.svg)

## 3 · Quant ladder và gate

**Ngưỡng đã ghi trước khi đo.** Mean KLD ≤ 0,05, tỷ lệ trùng token đứng đầu ≥ 90% và điểm LogiX tiếng Việt giảm tối đa 5 điểm phần trăm so với Q8_0. Hai ngưỡng đầu giới hạn sai khác với BF16. Với 30 câu LogiX, ngưỡng thứ ba chấp nhận giảm tối đa một câu. [Ngưỡng gate](gate.json)

| Bản quant | GiB | Decode tg128 (token/s) | Prefill pp512 (token/s) | LogiX tiếng Việt |
|---|---:|---:|---:|---:|
| Qwen3-8B-Q4_K_M | 4,68 | 61,3 ± 0,2 | 2.235,2 ± 21,1 | 24/30 |
| Qwen3-8B-Q8_0 | 8,11 | 36,8 ± 0,5 | 2.014,5 ± 18,1 | 24/30 |

`llama-bench` đo năm lần cho mỗi phép thử trên Radeon RX 9060 XT. So với Q8_0, Q4_K_M nhanh hơn khoảng 66,7% ở decode và 11,0% ở prefill trong phép đo này. Hai bản trả lời đúng cùng 24 câu LogiX, tương ứng mức giảm 0 điểm phần trăm so với Q8_0. Cả hai sai ở các câu `vi15`, `vi17`, `vi19`, `vi27`, `vi28` và `vi29`.

Cửa LogiX đạt ở cả hai bản. Cửa KLD dùng logits Qwen3-8B 16 bit trên dữ liệu văn bản LogiX của lab, cùng 8 chunk × 512 token cho cả hai bản. [Số đo quant](../results/quant.json)

| Bản quant | Mean KLD | Trùng token đầu | Tỷ lệ PPL quant / BF16 | Gate |
|---|---:|---:|---:|---|
| Qwen3-8B-Q4_K_M | 0,01271 | 91,18% | 1,0132 | Qua cả hai cửa |
| Qwen3-8B-Q8_0 | 0,00060 | 97,06% | 1,0017 | Qua cả hai cửa |

![Quant ladder](../results/quant.svg)

## 4 · Knee

**SLO trước khi đo.** TTFT p95 ≤ 2 s và ITL ≤ 100 ms. Dùng tải Poisson open-loop, 20 request mỗi mức, so sánh 1, 2 và 4 slot.

**Qwen3-8B Q4_K_M.** Mỗi mức dùng lại chuỗi đến Poisson với seed 22, tiền tố chung đã được làm nóng ở mọi slot, 32 token đầu ra với `ignore_eos` và 4.096 token context trên mỗi slot. Số dưới đây là TTFT p95 tính bằng giây. `—` là mức không chạy do script dừng sớm.

| Tốc độ gửi (req/s) | 1 slot | 2 slot | 4 slot |
|---:|---:|---:|---:|
| 0,779 | 1,04 | 0,66 | 0,19 |
| 1,168 | 1,29 | 0,68 | 0,34 |
| 1,557 | 1,97 | 0,92 | 0,33 |
| 1,947 | 2,98 | 1,08 | 1,26 |
| 2,336 | 3,95 | 1,72 | 0,56 |
| 3,115 | 5,64 | 2,77 | 2,13 |
| 3,893 | — | 4,46 | 2,11 |

| Slot | Knee (req/s, tốc độ gửi) | Goodput tại knee (req/s) | ITL p50 / p95 tại knee (ms) |
|---:|---:|---:|---:|
| 1 | 1,557 | 1,264 | 18,2 / 19,0 |
| 2 | 2,336 | 1,838 | 24,4 / 28,7 |
| 4 | 2,336 | 2,127 | 30,7 / 40,7 |

Hai và bốn slot đạt cùng knee trên các mức đã thử. Tại 2,336 req/s, bốn slot giảm TTFT p95 từ 1,72 s xuống 0,56 s và tăng goodput khoảng 15,7%, đồng thời ITL p95 tăng từ 28,7 lên 40,7 ms. Ở 3,893 req/s với bốn slot, goodput đạt 2,171 req/s nhưng TTFT vượt 2 s và hàng chờ đang dài ra, nên điểm đó nằm ngoài knee. [Số đo sweep](../results/sweep.json)

![Knee](../results/sweep.svg)

**Đối chiếu Qwen3-8B Q8_0.** Dùng cùng SLO, seed và cách làm nóng. Lưới Q8_0 có thêm các mức thấp để đo rõ điểm gãy của một slot. Các dòng dưới đây là những điểm knee của từng số slot.

| Slot | Knee (req/s, tốc độ gửi) | TTFT p95 (s) | Goodput (req/s) | ITL p50 / p95 (ms) |
|---:|---:|---:|---:|---:|
| 1 | 0,600 | 1,81 | 0,583 | 28,6 / 29,1 |
| 2 | 1,168 | 1,73 | 1,098 | 33,6 / 37,9 |
| 4 | 2,336 | 1,42 | 1,799 | 44,0 / 52,0 |

Ở cùng 4 slot và 2,336 req/s, Q4_K_M đạt goodput cao hơn khoảng 18,3% và p95 TTFT thấp hơn 0,86 s. Q8_0 vẫn đạt cả mục tiêu TTFT và ITL ở mức này. [Số đo sweep Q8_0](../results/sweep_q8.json)

![Knee Q8_0](../results/sweep_q8.svg)

## Giới hạn

Mỗi mức sweep có 20 request và một seed. TTFT p95 là giá trị thứ 19 sau khi sắp xếp 20 lượt, nên kết quả có thể đổi với một chuỗi đến khác. Knee là mức cao nhất trong lưới đã đo và phụ thuộc vào tiền tố đã làm nóng, context và độ dài sinh 32 token. LogiX là dữ liệu mô phỏng và chỉ có 30 câu tiếng Việt. KLD chỉ dùng tám đoạn văn bản ngắn. Cửa 2 về context dài chưa được đo.
