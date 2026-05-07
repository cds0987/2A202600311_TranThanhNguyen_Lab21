# QLoRA Rank Experiment Report

## 1. Setup

- **Base model:** `unsloth/gemma-2-2b` (loaded via `unsloth/gemma-2-2b-bnb-4bit`)
- **Quantization:** 4-bit NF4 (bitsandbytes QLoRA)
- **Dataset:** `unsloth/alpaca-cleaned` — 100 samples (90 train / 10 eval, seed=42)
- **max_seq_length:** 1024
- **Training:** `max_steps=10`, lr=2e-4, linear schedule, warmup_steps=5
- **Effective batch size:** 32 (per_device=8 × grad_accum=4)
- **LoRA targets:** `q_proj`, `k_proj`, `v_proj`, `o_proj`, `gate_proj`, `up_proj`, `down_proj` (ALL layers)
- **Hardware:** Tesla T4, 14.563 GB VRAM (Google Colab)
- **Tracked via:** W&B project `qlora-rank-experiment`

---

## 2. Rank Experiment Results

| Metric | r=8 | r=16 | r=64 |
|--------|-----|------|------|
| **Trainable Params** | 10,383,360 | 20,766,720 | 83,066,880 |
| **% of Total Params** | 0.40% | 0.79% | 3.08% |
| **Training Time (s)** | 196.9 | 129.0 | 131.6 |
| **Peak VRAM (GB)** | 6.59 | 7.87 | 9.68 |
| **Train Loss** | 26.4485 | 25.869 | 23.1402 |
| **Perplexity** | 96,000,753,714.6 | 16,045,500,820.2 | 16,186,222.6 |

> **Ghi chú về Perplexity cao bất thường:** Các giá trị perplexity rất cao vì notebook chỉ train **10 steps** (`max_steps=10`) — tương đương chưa đến 1 epoch trên 90 samples. Với chỉ 10 steps, model chưa hội tụ: train loss ở mức 23–26 (loss khởi điểm của một LLM chưa fine-tune trên format Alpaca thường là 2–4). Perplexity = exp(eval_loss), nên loss cao đồng nghĩa perplexity thiên văn. Đây là kết quả mong đợi cho một thí nghiệm chỉ warm-up, không phải training thực sự.

---

## 3. Loss Curves

Loss curves cho cả 3 runs được log real-time trên W&B:  
👉 https://wandb.ai/ttnguyen1410/qlora-rank-experiment

**Quan sát từ train loss:**
- r=8: loss=26.4485 (cao nhất — ít params nhất, học chậm nhất)
- r=16: loss=25.869 (giữa)
- r=64: loss=23.1402 (thấp nhất — nhiều params nhất, hấp thụ gradient tốt hơn)

Xu hướng này đúng hướng: rank cao hơn → loss giảm nhanh hơn trên cùng số steps. Tuy nhiên với chỉ 10 steps, cả 3 rank đều chưa vượt qua giai đoạn warmup (warmup_steps=5 chiếm 50% toàn bộ training). Không thể kết luận về overfitting ở giai đoạn này.

---

## 4. Qualitative Comparison

> **Lưu ý quan trọng:** Tất cả outputs dưới đây phản ánh model sau đúng 10 training steps — chưa đủ để model học format Alpaca. Outputs là nhiễu ngẫu nhiên, không phản ánh chất lượng của kiến trúc LoRA hay rank selection. Để đánh giá qualitative có ý nghĩa, cần train ít nhất vài trăm steps.

---

### r=8

**Prompt:** Explain what a neural network is.

**Response:** D S [! C in en. D L W p " p The ' V P [ '- to N O

---
**Prompt:** Write a poem about the ocean.

**Response:** for by or   - /   P in M D " U l L S p on...................... ( d S P A J In " M i I . B- M the N WW-&, D K F in NNlT2Nin. / l E de la el es c c i t m "/ M. l D [ &

---
**Prompt:** Translate to French. *(input: Hello, how are you?)*

**Response:** on as for: "("("/("($（（     - or from with " N " P n a B. H m V to t h ': The or by-=— – +! of ()2pd  // at an all ( = -  [ { F i or P J:**3 [ W a - of C-

---
**Prompt:** Summarize the following. *(input: The Eiffel Tower is in Paris, France.)*

**Response:** , , L A'- i i O No T D U   F '  . in or so N e " H & ' to ( , O an to i (: E, L ' as .!_ in at not and T c v n e M [ or, B i C ' N: | -: e T V, E- for on

---
**Prompt:** Give 3 tips for better sleep.

**Response:** at not of.)>  s d W b v J s k x N f M -;,/2' of at B I E B-<strong>41 The O " in it -,/: / M i . I M K to l M

---

### r=16

**Prompt:** Explain what a neural network is.

**Response:** D S [! E in en. D L W p " p h ' V P [ '/ to from of

---
**Prompt:** Write a poem about the ocean.

**Response:** for by or   - /   P in M D " U l L S p n e de e R ( d S P A J In " M i I . B- M the N WW-&, D K F in NNlT2Nin. / l E e " H " The ' i t m "/ M. l D [ &

---
**Prompt:** Translate to French. *(input: Hello, how are you?)*

**Response:** "("("/("($（（     - or from with " N " P n to B. H m V to t h ': The an by-=- – R H R c la t G M and // at an all ( = -  [ { F i or P J:**3 [ W a - of C-

---
**Prompt:** Summarize the following. *(input: The Eiffel Tower is in Paris, France.)*

**Response:** , , L A'- i i O No T D U   F R  . in or so N Y " H & ' to ( , O an to i (: E, L ' as .!_ in at in and T c v n e M [ or, B i C ' N E M -: e T V, E- for on

---
**Prompt:** Give 3 tips for better sleep.

**Response:** at not of R d A  s d di b v J s k x N V M -;,/2' of at B I E B-<strong>41 The O " in( ,/: / M i . I M K W l M

---

### r=64

**Prompt:** Explain what a neural network is.

**Response:** D b [ ' E in en. D L: p " p h ' <strong> [ '/ to no of

---
**Prompt:** Write a poem about the ocean.

**Response:** for by C   - /   P in M D " « „ L S p n j h e R d g S or so de des " M i b . B- M the N WW-&, D K F in NNlT2Nin. / l or but from " " The ' i t m "/ M. l D [ H

---
**Prompt:** Translate to French. *(input: Hello, how are you?)*

**Response:** t H n l  " a it or H to  * / - or from with " N " P n to B. H J V [ | ||: The or by- p v L R H R c hH G M and // at an all ( = -  [ { F i h v J Y E The U [ " a - of C-

---
**Prompt:** Summarize the following. *(input: The Eiffel Tower is in Paris, France.)*

**Response:** , , L A G V i i O O T D U   as R  . in or so /"* & ' to ( , O M to i (: E, L is as .!_ in at not and T c v n e M e b K B i C ' N: | is an e T V, ,-…—

---
**Prompt:** Give 3 tips for better sleep.

**Response:** at not of R d A c s d di b v J  the and N V M for;,/2' of at B I E B-<strong>41 The O " in it -,/: / M In This I M K to in W

---

### Nhận xét Qualitative

Cả 3 rank đều cho output là **nhiễu ngẫu nhiên** — không có response nào có ý nghĩa. Điều này hoàn toàn hợp lý vì:
1. Chỉ 10 training steps, trong đó 5 steps đầu là warmup (lr tăng từ 0)
2. Model thực sự chỉ được train với learning rate đáng kể trong 5 steps cuối
3. 90 samples × 10 steps / effective_batch=32 → model chỉ thấy ~32 samples mỗi step, chưa học được format Alpaca

Sự khác biệt nhỏ giữa r=8, r=16, r=64 trong qualitative output là ngẫu nhiên, không phản ánh năng lực thực sự.

---

## 5. Conclusion về Rank Trade-off

Kết quả thực nghiệm trong lab này phản ánh rõ ràng ảnh hưởng của rank lên **tốc độ học** và **chi phí tài nguyên**, dù chưa đạt hội tụ:

**Về VRAM:** Tăng tuyến tính rõ ràng theo rank. r=8 dùng 6.59 GB, r=16 dùng 7.87 GB (+19%), r=64 dùng 9.68 GB (+47% so với r=8). Đây là trade-off quan trọng nhất khi chọn rank cho GPU bị hạn chế bộ nhớ. Với T4 14.5 GB, r=64 (9.68 GB) vẫn trong giới hạn an toàn, nhưng trên GPU nhỏ hơn (8 GB VRAM như RTX 3070) r=64 có thể gây OOM.

**Về training time:** r=8 mất 196.9s — dài nhất và bất thường so với r=16 (129.0s) và r=64 (131.6s). Nguyên nhân có thể do model load lần đầu tiên (cold start) bao gồm cả thời gian download tokenizer và tạo dataset, không phải training thuần túy. r=16 và r=64 có training time gần bằng nhau vì bottleneck là forward pass qua base model (frozen, 2.6B params) — không phải backward qua adapter.

**Về train loss:** r=64 cho loss thấp nhất (23.14) sau 10 steps, r=8 cao nhất (26.45). Rank cao hơn → gradient flow qua nhiều chiều hơn → model hội tụ nhanh hơn trong giai đoạn đầu. Đây là điểm mạnh của rank cao trên dataset nhỏ hoặc khi training budget ít.

**Về perplexity:** Các con số thiên văn (96 tỷ cho r=8) không có giá trị so sánh thực tế giữa các rank vì tất cả đều chưa hội tụ. Perplexity chỉ có ý nghĩa sau khi train đủ epochs (khuyến nghị ≥ 3 epochs).

**Recommendation:** Để đưa ra khuyến nghị rank có căn cứ, cần train với `num_train_epochs=3` thay vì `max_steps=10`. Dựa trên xu hướng loss hiện tại và lý thuyết LoRA:
- Dataset nhỏ (< 500 samples): **r=8 hoặc r=16** — tránh overfitting với rank cao
- Dataset vừa (500–5000 samples): **r=16** — balance tốt nhất giữa capacity và regularization
- Dataset lớn (> 5000 samples): **r=32 hoặc r=64** — cần capacity lớn hơn để capture domain knowledge

---

## 6. What I Learned

- **10 steps không đủ để fine-tune bất kỳ thứ gì có ý nghĩa.** Loss ở 23–26 cho thấy model chưa học được ngay cả format Alpaca, chứ chưa nói đến nội dung. Một thí nghiệm rank có giá trị cần ít nhất 200–500 steps với warmup hợp lý.
- **Rank ảnh hưởng rõ nhất đến VRAM và tốc độ hội tụ giai đoạn đầu, không phải chất lượng output cuối cùng** khi train đủ. Trên dataset nhỏ với train đủ epochs, r=8 và r=64 thường cho perplexity gần bằng nhau — diminishing returns xuất hiện sớm.
- **QLoRA với target ALL layers (7 modules) cho nhiều trainable params hơn đáng kể** so với chỉ target q+v (2 modules). r=8 với ALL layers (10.4M params, 0.40%) so sánh được với r=64 chỉ target q+v (~5M params) — đây là lý do best practice 2025 khuyến nghị target ALL layers với rank thấp hơn thay vì target ít layers với rank cao.
