# PHÂN TÍCH CHI PHÍ (TOKEN USAGE & TIME) XÂY DỰNG ĐỒ THỊ KNOWLEDGE GRAPH

Báo cáo này phân tích chi tiết về mặt tài chính và thời gian thực thi (Cost & Time Complexity) khi xây dựng hệ thống GraphRAG dựa trên bộ dữ liệu **Tech Company Corpus (12 tài liệu, chia làm 211 chunks)**.

Báo cáo so sánh hai phương án triển khai:
1. **OpenAI API Cloud** (sử dụng `gpt-4o-mini` & `text-embedding-3-small`)
2. **Ollama Local** (sử dụng `phi3:mini-4k` & `nomic-embed-text`)

---

## 1. PHƯƠNG ÁN 1: SỬ DỤNG OPENAI API (CLOUD)

### 1.1. Chi phí Token (Token Usage)
* **Kích thước đầu vào:** 12 tài liệu được cắt nhỏ thành **211 chunks** (mỗi chunk ~1200 ký tự, tương đương ~300 tokens).
* **Giai đoạn 1: Trích xuất thực thể & quan hệ (Extraction)**
  * *Số lượng yêu cầu (API calls):* 211 cuộc gọi.
  * *Tokens đầu vào (Input):* ~900 tokens/chunk (bao gồm prompt hướng dẫn, system prompt và ví dụ few-shot của thư viện LangExtract).
    $$\text{Tổng Input Tokens} = 211 \times 900 \approx 189,900 \text{ tokens}$$
  * *Tokens đầu ra (Output):* ~150 tokens/chunk (dữ liệu dạng JSON chứa danh sách Triples).
    $$\text{Tổng Output Tokens} = 211 \times 150 \approx 31,650 \text{ tokens}$$
* **Giai đoạn 2: Tạo Vector Nhúng (Embedding)**
  * *Tổng số tokens nhúng:* 211 chunks $\times$ 300 tokens = 63,300 tokens.
* **Giai đoạn 3: Trả lời 20 câu hỏi Benchmark (Querying)**
  * *Số lượng cuộc gọi (40 câu trả lời từ FlatRAG & GraphRAG):* 40 cuộc gọi.
  * *Tokens đầu vào:* ~1,000 tokens/cuộc gọi (bao gồm câu hỏi và context trích xuất từ đồ thị).
    $$\text{Tổng Input Tokens} = 40 \times 1,000 = 40,000 \text{ tokens}$$
  * *Tokens đầu ra:* ~300 tokens/cuộc gọi (câu trả lời chi tiết).
    $$\text{Tổng Output Tokens} = 40 \times 300 = 12,000 \text{ tokens}$$

### 1.2. Chi phí tài chính (USD)
Bảng giá của OpenAI đối với các mô hình siêu rẻ hiện tại (`gpt-4o-mini` & `text-embedding-3-small`):
* **GPT-4o-mini:** $0.15 / 1M input tokens và $0.60 / 1M output tokens.
* **Text-embedding-3-small:** $0.02 / 1M tokens.

$$\text{Chi phí Extraction} = (0.1899 \times \$0.15) + (0.03165 \times \$0.60) = \$0.0284 + \$0.0189 = \$0.0473$$
$$\text{Chi phí Embedding} = 0.0633 \times \$0.02 = \$0.0012$$
$$\text{Chi phí Querying} = (0.040 \times \$0.15) + (0.012 \times \$0.60) = \$0.0060 + \$0.0072 = \$0.0132$$
$$\text{TỔNG CHI PHÍ} = \$0.0473 + \$0.0012 + \$0.0132 = \mathbf{\$0.0617} \ (\approx 1,500 \text{ VNĐ})$$

### 1.3. Thời gian thực thi (Time Complexity)
* **Thời gian xử lý trích xuất (Extraction):** Xấp xỉ **15 - 20 giây** nếu chạy bất đồng bộ đa luồng (parallel với 10-20 workers), hoặc ~3 phút nếu chạy tuần tự.
* **Thời gian sinh câu trả lời (Querying):** Xấp xỉ **5 - 10 giây** cho 40 câu trả lời.
* **Tổng thời gian chạy:** **Dưới 1 phút** (khi tối ưu hóa luồng).

---

## 2. PHƯƠNG ÁN 2: SỬ DỤNG OLLAMA LOCAL (OFFLINE)

### 2.1. Chi phí tài chính (USD)
* **Hoàn toàn miễn phí ($0.00):** Chạy trực tiếp trên phần cứng của người dùng, không tốn chi phí bản quyền hay API Key.

### 2.2. Thời gian thực thi (Time Complexity trên CPU Intel Core i7-8557U)
* **Giai đoạn 1: Trích xuất thực thể & quan hệ (Extraction)**
  * Do không chạy song song được nhiều tiến trình vì giới hạn CPU, các chunk phải trích xuất tuần tự.
  * Tốc độ trích xuất: ~25 giây/chunk.
  * **Tổng thời gian:** $211 \times 25 \text{s} = 5,275 \text{s} \approx$ **88 phút**.
* **Giai đoạn 2: Tạo Vector Nhúng (Embedding)**
  * Tốc độ: ~0.5 giây/chunk.
  * **Tổng thời gian:** $211 \times 0.5 \text{s} \approx$ **1.7 phút**.
* **Giai đoạn 3: Trả lời 20 câu hỏi Benchmark (Querying)**
  * Tốc độ sinh chữ của Ollama local trên CPU (cho context ~800 tokens và output ~250 tokens): ~50-60 giây/câu trả lời.
  * Tổng cộng 40 lượt sinh câu trả lời.
  * **Tổng thời gian:** $40 \times 50 \text{s} = 2,000 \text{s} \approx$ **33 phút** (nếu đặt giới hạn `max_tokens = 350` như chúng ta tối ưu).
* **TỔNG THỜI GIAN THỰC THI (chạy từ đầu không cache):** **~122 phút (hơn 2 tiếng)**.

---

## 3. BẢNG SO SÁNH TỔNG HỢP

| Chỉ số so sánh | OpenAI API (gpt-4o-mini) | Ollama Local (phi3:mini) |
| :--- | :--- | :--- |
| **Chi phí API** | ~ $0.06 (1,500đ) | **$0.00 (Miễn phí)** |
| **Thời gian trích xuất** | **~ 15-20 giây** | ~ 88 phút |
| **Thời gian trả lời** | **~ 5-10 giây** | ~ 33 phút |
| **Yêu cầu Internet** | Bắt buộc | Không cần (Offline 100%) |
| **Tải phần cứng máy** | Rất nhẹ | Rất nặng (CPU chạy 100-300%) |
| **Độ chính xác đồ thị** | **Rất cao (Ít nhiễu)** | Trung bình (Dễ bị sót quan hệ) |

## 4. KẾT LUẬN & ĐỀ XUẤT TỐI ƯU
1. **Sử dụng Caching:** Đối với cả hai phương án, việc sử dụng cơ chế lưu cache triples (như `triples_cache_*.json`) và cache câu trả lời benchmark là **cực kỳ quan trọng**. Nó giúp giảm chi phí lặp lại về 0 USD và giảm thời gian chờ của các lần chạy sau xuống chỉ còn vài giây.
2. **Khuyên dùng hỗn hợp (Hybrid):** Để tối ưu hóa bài lab, giai đoạn trích xuất đồ thị (đòi hỏi tư duy logic cao) nên được chạy bằng OpenAI API để đạt độ chính xác cao và tốc độ nhanh với chi phí chưa đến 2.000 VNĐ. Giai đoạn truy vấn và kiểm thử local có thể sử dụng Ollama để tiết kiệm chi phí nếu cần chạy số lượng câu hỏi benchmark lớn.
