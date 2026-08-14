# BÀI TẬP 3: PHÂN TÍCH TÀI CHÍNH — TÍNH TOÁN CHI PHÍ AI


---

## 1. TÍNH TOÁN CHI PHÍ LÝ THUYẾT (HÀNG NGÀY VÀ HÀNG THÁNG)

### a. Thống kê lượng Token tiêu thụ
- **Số lượng hóa đơn xử lý / ngày:** 10,000 hóa đơn.
- **Tổng Input Tokens / ngày:** 
  $$\text{Input Tokens/ngày} = 10,000 \times 1,500 = 15,000,000 \text{ tokens} = 15 \text{ M tokens}$$
- **Tổng Output Tokens / ngày:** 
  $$\text{Output Tokens/ngày} = 10,000 \times 500 = 5,000,000 \text{ tokens} = 5 \text{ M tokens}$$

---

### b. Chi phí Mô hình A (Direct API - DeepSeek Chat)
- **Đơn giá:** Input = \$0.14 / 1M tokens; Output = \$0.28 / 1M tokens.

1. **Chi phí hàng ngày:**
   - Chi phí Input / ngày: $15 \text{ M} \times \$0.14 = \$2.10$
   - Chi phí Output / ngày: $5 \text{ M} \times \$0.28 = \$1.40$
   - **Tổng chi phí Mô hình A / ngày:** $\$2.10 + \$1.40 = \$3.50$

2. **Chi phí hàng tháng (30 ngày):**
   - **Tổng chi phí Mô hình A / tháng:** $\$3.50 \times 30 = \$105.00$

---

### c. Chi phí Mô hình B (API Aggregator - OpenRouter Gemini 2.5 Flash - Tiêu chuẩn)
- **Đơn giá:** Input = \$0.075 / 1M tokens; Output = \$0.30 / 1M tokens.

1. **Chi phí hàng ngày (Lý thuyết):**
   - Chi phí Input / ngày: $15 \text{ M} \times \$0.075 = \$1.125$
   - Chi phí Output / ngày: $5 \text{ M} \times \$0.30 = \$1.500$
   - **Tổng chi phí Mô hình B / ngày:** $\$1.125 + \$1.500 = \$2.625$

2. **Chi phí hàng tháng (30 ngày - Lý thuyết):**
   - **Tổng chi phí Mô hình B / tháng:** $\$2.625 \times 30 = \$78.75$

---

## 2. TÍNH TOÁN CHI PHÍ THỰC TẾ CỦA MÔ HÌNH B KHI CÓ LỖI & RETRY

### a. Điều chỉnh lượng Token do Tỉ lệ lỗi (Retry Cost)
- **Giả thiết:** Tỉ lệ lỗi 0.5% khiến hệ thống phải retry, làm tốn thêm 5% tổng số token đầu vào hàng ngày.
- **Lượng Input Tokens phát sinh thêm do Retry:**
  $$\text{Input Retry Tokens} = 15,000,000 \times 5\% = 750,000 \text{ tokens} = 0.75 \text{ M tokens}$$
- **Tổng Input Tokens thực tế / ngày:**
  $$\text{Input Tokens thực tế/ngày} = 15 \text{ M} + 0.75 \text{ M} = 15.75 \text{ M tokens}$$
- **Lượng Output Tokens thực tế:** Giữ nguyên 5 M tokens (do các lượt thất bại không tạo ra output hoàn chỉnh hoặc chỉ tính phí trên các lượt thành công sinh ra 500 tokens).

### b. Chi phí điều chỉnh của Mô hình B
1. **Chi phí Input thực tế / ngày:**
   $$\text{Cost Input} = 15.75 \text{ M} \times \$0.075 = \$1.18125$$
2. **Chi phí Output thực tế / ngày:**
   $$\text{Cost Output} = 5 \text{ M} \times \$0.30 = \$1.500$$
3. **Tổng chi phí thực tế Mô hình B / ngày:**
   $$\text{Total Cost/ngày} = \$1.18125 + \$1.500 = \$2.68125 \approx \$2.68$$
4. **Tổng chi phí thực tế Mô hình B / tháng (30 ngày):**
   $$\text{Total Cost/tháng} = \$2.68125 \times 30 = \$80.4375 \approx \$80.44$$

---

## 3. PHÂN TÍCH TRADE-OFF TÀI CHÍNH & PHI TÀI CHÍNH (GÓC ĐỘ KỸ SƯ GIẢI PHÁP)

### a. Bảng so sánh tổng hợp

| Yếu tố đánh giá | Mô hình A (Direct API - DeepSeek) | Mô hình B (Aggregator - OpenRouter Gemini 2.5 Flash) |
| :--- | :--- | :--- |
| **Chi phí hàng tháng** | **\$105.00** | **\$80.44** (Đã tính Retry) |
| **Chênh lệch chi phí** | Cao hơn \$24.56/tháng (+30.5%) | **Tiết kiệm \$24.56/tháng (-23.4%)** |
| **Độ trễ (Latency)** | **Tối ưu (Thấp)**: Đi trực tiếp tới Vendor | **Cao hơn**: Qua tầng trung gian (Network Hop) |
| **Độ ổn định SLA** | **Cao**: SLA chính thức từ chính hãng | **Rủi ro hơn**: Phụ thuộc Uptime của OpenRouter |
| **Vendor Lock-in** | Cao hơn nếu dùng API SDK riêng | **Thấp**: Sử dụng giao thức chuẩn OpenAI API |

---

### b. Phân tích sâu các yếu tố phi tài chính

1. **Độ ổn định SLA & Rủi ro điểm gián đoạn (Single Point of Failure):**
   - **Mô hình A (Direct API):** Kết nối trực tiếp với nhà cung cấp chính chủ (DeepSeek). Đường truyền ngắn nhất, có cam kết SLA chính thức từ vendor.
   - **Mô hình B (API Aggregator):** OpenRouter đóng vai trò làm Proxy trung gian. Hệ thống R-Logistics gánh chịu rủi ro kép: vừa phụ thuộc vào hạ tầng Google Gemini, vừa phụ thuộc vào hạ tầng OpenRouter. 0.5% tỉ lệ lỗi ở Aggregator có thể gây treo nghẽn pipeline trích xuất hóa đơn tự động.

2. **Độ trễ kết nối (Latency):**
   - Xử lý 10,000 hóa đơn/ngày yêu cầu throughput lớn. Việc qua một tầng trung gian (Aggregator) tạo thêm độ trễ Round-Trip Time (RTT). Direct API giúp các request kết nối trực tiếp, tối ưu hóa thời gian xử lý tổng thể của hệ thống R-Logistics.

3. **Tính linh hoạt & Chống khóa chặt nhà cung cấp (Vendor Lock-in):**
   - OpenRouter cho phép switch sang hàng trăm model khác nhau (Claude, Llama, Gemini) mà không thay đổi endpoint. Tuy nhiên, nếu ứng dụng được thiết kế chuẩn qua interface `ChatModel` của Spring AI thì ngay cả khi dùng Direct API, việc switch nhà cung cấp cũng hoàn toàn thực hiện được qua tệp cấu hình mà không bị Lock-in.

---

### c. Quyết định & Khuyên nghị của Kỹ sư Giải pháp

- **Trường hợp chọn Mô hình B (OpenRouter Gemini 2.5 Flash):** Nếu R-Logistics là một startup/dự án giai đoạn đầu, ngân sách ưu tiên hàng đầu và chấp nhận tỉ lệ lỗi nhỏ 0.5% đã được bù đắp bằng logic Retry tự động, thì **Mô hình B là lựa chọn kinh tế xuất sắc** (tiết kiệm 23.4% chi phí vận hành).
- **Trường hợp khuyến nghị cho Hệ thống Doanh nghiệp lâu dài (Enterprise Grade):** Với 10,000 hóa đơn/ngày, chi phí chênh lệch \$24.56/tháng (chỉ khoảng 600,000 VNĐ/tháng) là **cực kỳ nhỏ** so với giá trị kinh doanh của hệ thống logistics. Kỹ sư giải pháp đề xuất **kết nối Direct API đến Gemini 2.5 Flash của Google** (hoặc dùng Direct API DeepSeek nếu cần trích xuất JSON cấu trúc). Việc dùng Direct API giúp đảm bảo độ ổn định SLA tối đa, độ trễ thấp nhất và loại bỏ rủi ro nghẽn mạng từ bên thứ 3.