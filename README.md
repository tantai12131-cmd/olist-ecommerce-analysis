# Olist E-commerce Performance Analysis

## 1. Introduction

Dự án xây dựng quy trình ETL và dashboard Excel (Power Query → Power Pivot → PivotTable) từ 9 file CSV thô của sàn thương mại điện tử Olist (Brazil), nhằm minh họa quy trình làm việc thực tế của một Data Analyst. 

Dữ liệu gồm 99,441 đơn hàng giai đoạn 2016-09 → 2018-08, được làm sạch bằng Power Query, mô hình hóa thành Data Model nhiều bảng và trực quan hóa thành dashboard. Kết quả nổi bật: chỉ 6.8% đơn giao trễ nhưng khi trễ trên 7 ngày, điểm review trung bình giảm từ 4.29 xuống 1.70; bang RJ trễ 12.1% so với 4.5% của SP.



https://github.com/user-attachments/assets/87e2e255-933b-45a4-a7c3-4970ca62f0b2




### Mục lục

- [2. Business Context & Core Problem](#2-business-context--core-problem)
- [3. Background](#3-background)
- [4. Tools I Used](#4-tools-i-used)
- [5. Analysis](#5-analysis)
- [6. Insights](#6-insights)
- [7. Conclusion & Recommendations](#7-conclusion--recommendations)
- [8. Project Structure](#8-project-structure)

---

## 2. Business Context & Core Problem

### Context

Olist là nền tảng kết nối các người bán nhỏ với khách hàng trên các marketplace tại Brazil. Với một sàn thương mại điện tử, các chỉ số thường được theo dõi là GMV (tổng giá trị hàng hóa), số đơn, AOV (giá trị đơn trung bình), tỷ lệ giao trễ, phí vận chuyển / giá hàng và điểm review. Giả định ngầm của doanh nghiệp là tăng trưởng doanh thu quyết định sức khỏe của sàn; dự án muốn kiểm chứng xem điểm nghẽn thực sự nằm ở quy mô doanh thu hay ở vận hành (giao hàng và phí ship).

### Core Problem

Dự án này được xây dựng để trả lời 3 câu hỏi kinh doanh cốt lõi:

1. Việc giao hàng trễ có thực sự làm giảm trải nghiệm khách hàng (điểm review) hay không, và mức độ trễ nào gây thiệt hại nặng nhất ?
2. Bang nào là điểm nghẽn logistics cần ưu tiên rà soát ?
3. Doanh thu có tăng trưởng ổn định, phân tán hợp lý theo ngành, và nhóm ngành nào đang chịu phí vận chuyển bất lợi nhất ?

---

## 3. Background

**Mô tả Dataset:**

| Thuộc tính | Chi tiết |
|---|---|
| Nguồn | Olist Brazilian E-Commerce Public Dataset (Kaggle), gồm 9 file CSV.  |
| Số dòng | `orders`: 99,441 · `order_items`: 112,650 · `order_payments`: 103,886 · `order_reviews`: 99,224 · `customers`: 99,441 · `products`: 32,951 · `sellers`: 3,095 · `category_translation`: 71 · `geolocation`: [1,000,163] |
| Số cột gốc | `orders`: 8 · `order_items`: 7 · `order_payments`: 5 · `order_reviews`: 7 · `customers`: 5 · `products`: 9 · `sellers`: 4 · `category_translation`: 2 · `geolocation`: 5 |
| Phạm vi thời gian | 2016 – 2018 ( phạm vi phân tích 2016-09 → 2018-08 ) |
| Các trường chính | `order_id`, `order_status`, `order_purchase_timestamp`, `order_delivered_customer_date`, `order_estimated_delivery_date`, `price`, `freight_value`, `product_category_name`, `customer_state`, `review_score` |

---

## 4. Tools I Used

* **Microsoft Excel (End-to-End)** — công cụ chính thực hiện toàn bộ pipeline phân tích dữ liệu:
  * **Power Query (ETL & Prep):** import 9 file CSV từ thư mục, ép kiểu dữ liệu, làm sạch, tạo cột tính toán và gộp (aggregate) các bảng.
  * **Power Pivot & DAX (Modeling & Metrics):** mô hình hóa nhiều bảng (Fact & Dimension), thiết lập relationships và viết các measure KPI (GMV, AOV, % Freight / Price, % Late Delivery, Avg Review Score…).
  * **PivotTable, PivotChart & Slicer (Reporting):** dùng sheet `Pivot_Calc` làm lớp tính toán trung gian giữa Data Model và dashboard, hỗ trợ lọc tương tác theo Year, Quarter, Category, State.
- **`Git & GitHub`** — Dùng để quản lý phiên bản (version control) và đóng gói toàn bộ dự án thành một portfolio có thể chia sẻ công khai.
---

## 5. Analysis

Quy trình chia thành 4 giai đoạn:

### 5.1. Data Cleaning

**Các vấn đề chất lượng dữ liệu phát hiện:**

- Bảng `order_reviews` có 99,224 dòng nhưng chỉ 98,673 `order_id` duy nhất, tức 547 đơn có nhiều hơn 1 review.
- Bảng `order_payments` có 103,886 dòng nhưng chỉ 99,440 `order_id` duy nhất, trong đó 2,961 đơn thanh toán nhiều lần. Một đơn có thể có nhiều item (9,803 đơn). Nếu nối thẳng sẽ nhân bản doanh thu và phí ship.
- Bảng `products` có 610 sản phẩm thiếu `product_category_name` và 13 sản phẩm thuộc 2 category (`pc_gamer`, `portateis_cozinha_e_preparadores_de_alimentos`) không có trong bảng dịch, nên không có tên tiếng Anh.
- 8 đơn `delivered` thiếu ngày giao thực tế `order_delivered_customer_date`, không tính được số ngày trễ.
- `order_status` có 8 trạng thái; 96,478 đơn (97.0%) là `delivered`, phần còn lại là `shipped`, `canceled`, `unavailable`, `invoiced`, `processing`, `created`, `approved`.
- Cột `customer_city`, `seller_city` có thể chứa ký tự điều khiển hoặc khoảng trắng thừa; `zip_code_prefix` đọc thành số sẽ mất số 0 đứng đầu.


**Các thao tác xử lý:**

- Import cả thư mục bằng `Folder.Files` (query `csv_file`), sau đó mỗi bảng đọc đúng encoding và ép kiểu (text, datetime, Int64, number).
- `orders`: thêm các cột `delivery_days`, `delay_days` (= ngày giao thực tế − ngày giao dự kiến), `delivery_bucket` (On Time / Early, Late 1-3 Days, Late 4-7 Days, Late >7 Days) và `Year_Month` (dạng `yyyy-MM`). 8 đơn thiếu ngày giao được gán nhóm `Delivered (Missing Delivery Date)` và loại khỏi tính toán % trễ. Ngày giao trống được giữ nguyên `null`, không điền giá trị thay thế.
- `order_payments_agg`: `Table.Group` theo `order_id` để tính `Total_Payment`, `Payment_Count`, `Max_Installments` (quan hệ 1:1 với `orders`).
- `order_reviews_agg`: bỏ cột `review_comment_title`, `review_comment_message`, rồi `Table.Group` theo `order_id` để tính `Avg_Review_Score`, `Review_Count`, đảm bảo mỗi đơn chỉ tính một lần.
- `products`: bỏ 6 cột kích thước và mô tả không dùng, nối `category_translation` bằng Left Outer Join, thay giá trị `null` bằng `unknown`.
- `customers`, `sellers`: ép `zip_code_prefix` về text, áp dụng `Text.Clean` và `Text.Trim` cho cột city.
- `geolocation_agg`: gộp về 1 dòng cho mỗi `zip_code_prefix` (lấy city, state bằng `List.Max`), bỏ cột lat/lng.

### 5.2. Data Modeling

Data Model gồm 11 bảng, phân loại như sau:

| Loại | Bảng | Khóa |
|---|---|---|
| Fact (Orders) | `orders` | `order_id` |
| Fact (Items) | `order_items` | `order_id` + `order_item_id` |
| Fact Agg (1:1) | `order_payments_agg`, `order_reviews_agg` | `order_id` |
| Fact Detail (phụ) | `order_payments`, `order_reviews` | `order_id` + `payment_sequential`, `review_id` |
| Dimension | `products`, `category_translation`, `customers`, `sellers` | `product_id`, `product_category_name`, `customer_id`, `seller_id` |
| Dimension (phụ) | `geolocation_agg` | `zip_code_prefix` |

![Data Model](picture/data_model.png)

**Điểm kỹ thuật đáng chú ý:**

- Các bảng chi tiết `order_payments`, `order_reviews` được gộp về cấp `order_id` (bảng `_agg`) trước khi nối với `orders`, vì quan hệ gốc là 1-nhiều. Cách này tránh nhân bản GMV, phí ship và điểm review.
- Tên category được chuyển sang tiếng Anh qua `category_translation`, các giá trị thiếu gom vào `unknown` để không mất dòng khi lọc.

### 5.3. Measures & Calculated Columns

- **DAX Measures:**

| Measure | Ý nghĩa |
|---|---|
| `GMV Delivered` | Tổng `price` của các đơn `delivered` |
| `Total Orders` | `DISTINCTCOUNT(order_id)` trên toàn bộ đơn |
| `Delivered Orders` | `DISTINCTCOUNT(order_id)` có `order_status = "delivered"` |
| `Delivered Orders (Category)` | Delivered Orders theo từng category, dùng cho ngưỡng tối thiểu. |
| `AOV Delivered` | `GMV Delivered / Delivered Orders` |
| `% Freight / Price` | `SUM(freight_value) / SUM(price)` trên đơn delivered |
| `% Freight / Price (Min Orders)` | Như trên nhưng chỉ tính category có ≥ 100 delivered orders, ngược lại `BLANK` |
| `% Late Delivery` | Số đơn delivered có `delay_days > 0` / `Delivered Orders` (loại 8 đơn thiếu ngày giao) |
| `Avg Review Score` | Trung bình điểm review (1–5 sao), đã gộp theo `order_id` |
| `Blank 1`, `Blank 2` | Measure trống dùng để tạo cột đôi trong PivotTable |

- **Cột tính toán:** `orders[Year_Month]`, `orders[delay_days]`, `orders[delivery_bucket]` (tạo ở bước Power Query, xem mục 5.1).

### 5.4. Dashboard Development

Dashboard gồm 1 trang (sheet `Dashboard`) với KPI Card, 5 biểu đồ và 4 slicer (Year, Quarter, Category, State). Mỗi biểu đồ lấy dữ liệu từ một PivotTable trong sheet `Pivot_Calc`.

**Dashboard — Olist E-commerce Analysis**

![Dashboard tổng quan](picture/dashboard_overview.png)

**Takeaways** 

![Nhận xét dashboard](picture/dashboard_takeaways.png)

---

## 6. Insights

- **Insight 1 — Giao trễ chỉ chiếm thiểu số nhưng phá hủy trải nghiệm khách hàng khi trễ nặng:** 93.2% đơn giao đúng hạn hoặc sớm, 6.8% trễ. Điểm review trung bình giảm theo mức trễ: 4.29 (đúng hạn/sớm) → 3.29 (trễ 1-3 ngày) → 2.11 (trễ 4-7 ngày) → 1.70 (trễ trên 7 ngày). Nhóm trễ trên 7 ngày chiếm 3.0% tổng đơn, tức khoảng 44% số đơn trễ. Đây là mối tương quan, chưa chứng minh nhân quả.
- **Insight 2 — RJ là điểm nghẽn logistics lớn nhất:** SP chiếm 42% số đơn delivered (40,501 đơn) với tỷ lệ trễ chỉ 4.5%; RJ (12,350 đơn, 12.8%) trễ 12.1%, gấp khoảng 2.7 lần SP. MG (11,354 đơn, 11.8%) trễ 4.6%. Cần so sánh thêm khoảng cách người bán – khách hàng để tách yếu tố địa lý khỏi chất lượng vận chuyển.
- **Insight 3 — Phí ship là rào cản cạnh tranh ở hàng cồng kềnh hoặc giá thấp:** mức chung toàn sàn là 16.6% giá hàng, nhưng nhóm đầu bảng đạt 24–37% (`christmas_supplies` 36.5%, `signaling_and_security` 30.4%, `electronics` 29.5%, `food_drink` 29.4%, nhóm `furniture` 23.7–26.3%). Phí ship chiếm từ 1/4 đến hơn 1/3 giá bán.
- **Insight 4 — Doanh thu tăng mạnh năm 2017 rồi đi ngang ở mức cao:** đỉnh 2017-11 đạt R$0.99M và 7.3K đơn (khả năng do Black Friday). Năm 2018 dao động R$0.83–0.98M/tháng, cao hơn hẳn 2017. Dữ liệu 2016 rất ít (tháng 2016-09 và 2016-12 chỉ có 1 đơn delivered, thiếu tháng 2016-11) nên không dùng để so sánh.
- **Insight 5 — Doanh thu phân tán, không phụ thuộc một ngành:** top 10 category chiếm 63% GMV, ngành lớn nhất `health_beauty` chỉ 9.5% (R$1.23M), tiếp theo là `watches_gifts` (R$1.17M) và `bed_bath_table` (R$1.02M). Tỷ trọng tính trên GMV đã có category, loại nhóm `unknown` (khoảng R$0.18M).
- **Insight 6 — Dữ liệu cho thấy vận hành là thứ  đáng ưu tiên xem xét:** AOV R$137, 97.0% đơn đạt trạng thái delivered, và GMV ổn định ở mức R$0.8–1.0M/tháng từ 2018. Vấn đề nằm ở chi phí vận chuyển và nhóm đơn trễ.

---

## 7. Conclusion & Recommendations

### Conclusion

Trả lời 3 câu hỏi ở mục 2: \
(1.) - Giao trễ ảnh hưởng nặng đến review, đặc biệt nhóm trễ trên 7 ngày. \
(2.) - RJ là bang cần ưu tiên rà soát logistics. \
(3.) - Doanh thu ổn định và phân tán theo ngành, nhưng phí ship chiếm tỷ trọng lớn ở nhóm nội thất, điện tử. Điểm nghẽn của sàn vì vậy nằm ở vận hành (giao hàng, phí ship) hơn là quy mô doanh thu.

**Lưu ý về giới hạn dữ liệu:**

- Dữ liệu chỉ có `price`, không có chi phí hay lợi nhuận, nên GMV không phản ánh hiệu quả kinh doanh.
- "Trễ" nghĩa là giao muộn hơn ngày dự kiến mà hệ thống hứa với khách.
- Chỉ số giao hàng tính trên đơn `delivered`; đơn `canceled`, `unavailable` không nằm trong tỷ lệ trễ.
- Mối liên hệ giữa trễ và review là tương quan; chưa kiểm soát yếu tố khác (chất lượng sản phẩm, người bán).
- Dữ liệu 2016 rất ít.
- Với phí ship theo category, chỉ xét các category có từ 100 đơn trở lên để kết quả đáng tin.


### Recommendation

- *Ngắn hạn:*
  - Chuẩn bị tồn kho và năng lực giao hàng trước tháng 11 để đón mùa Black Friday.
  - Rà soát tuyến giao hàng đến RJ và theo dõi riêng nhóm đơn có nguy cơ trễ trên 7 ngày để chủ động thông báo hoặc bồi hoàn cho khách.
  - Thử nghiệm hỗ trợ phí ship (ngưỡng freeship, đồng giá) cho các category có freight / price trên 24%.
- *Dài hạn:*
  - Cải thiện năng lực kho và vận chuyển tại RJ; xem lại cách tính ngày giao dự kiến để phản ánh đúng thực tế.
  - Phân tích sâu theo seller, carrier và khoảng cách địa lý (dùng bảng `geolocation_agg`) để tìm nguyên nhân gốc của giao trễ.
  - Mở rộng phân tích sang lợi nhuận và hành vi khách hàng (khách quay lại, `customer_unique_id`) khi có thêm dữ liệu.

---

## 8. Project Structure

```
olist-ecommerce-analysis/
├── csv_file/                          # 9 file CSV gốc từ Olist (nguồn của Power Query)
├── olist_ecommerce.xlsx               # Workbook chính 
├── picture/
│   ├── data_model.png                 # Sơ đồ Data Model
│   ├── dashboard_overview.png         # Ảnh chụp Dashboard
│   └── dashboard_takeaways.png        # Nhận xét Dashboard
└── README.md                          # File này
```

**Hướng dẫn chạy lại project:**

1. Mở `olist_ecommerce.xlsx` bằng Microsoft Excel 365. Dữ liệu đã nằm sẵn trong Data Model của file, nên Dashboard và PivotTable hoạt động ngay.
2. Nếu Excel hiện thanh cảnh báo bảo mật vàng "External Data Connections have been disabled", chỉ cần bấm `Enable Content` khi muốn làm mới dữ liệu.
3. Muốn làm mới dữ liệu: tải các file CSV từ thư mục `csv_file/`, rồi vào `Data` → `Get Data` → `Data Source Settings` → `Change Source` để trỏ lại đường dẫn thư mục (hiện là `D:\Project_DA\brazilian-e-commerce-public-dataset-by-olist\csv_file`).
4. Chọn `Data` → `Refresh All` để chạy lại toàn bộ query làm sạch và nạp vào Data Model. Query `csv_file` chạy trước, các query còn lại phụ thuộc vào nó.
5. Mở sheet `Dashboard` và dùng 4 slicer (Year, Quarter, Category, State) để lọc. Các PivotTable nguồn nằm ở sheet `Pivot_Calc`.
