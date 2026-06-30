# Bài 5: Khởi Tạo Workflow SRS Hoàn Chỉnh

## 1. Thiết kế luồng nghiệp vụ

### Input

- User ID
- Product ID (sản phẩm đang xem)
- Lịch sử mua hàng của người dùng
- Danh sách sản phẩm liên quan
- Tình trạng sản phẩm (còn hàng/ngừng bán)

### Output

- Danh sách sản phẩm gợi ý
- Thông tin mỗi sản phẩm:
  - Product ID
  - Tên sản phẩm
  - Giá
  - Hình ảnh
  - Điểm phù hợp (Recommendation Score)

---

### Luồng xử lý

```text
Người dùng mở trang chi tiết sản phẩm
                │
                ▼
Lấy Product ID hiện tại
                │
                ▼
Kiểm tra người dùng đã đăng nhập?
        │                 │
      Có                 Không
        │                 │
        ▼                 ▼
Lấy lịch sử mua hàng    Chỉ lấy sản phẩm liên quan
        │
        ▼
Tìm các sản phẩm liên quan
        │
        ▼
Loại bỏ sản phẩm hết hàng hoặc ngừng bán
        │
        ▼
Tính điểm Recommendation Score
        │
        ▼
Sắp xếp theo điểm giảm dần
        │
        ▼
Trả về Top N sản phẩm gợi ý
```

---

# 2. Workflow Prompt (Mega Prompt)

```text
# Vai trò (Role)

Bạn là một Senior Business Analyst kiêm System Analyst có kinh nghiệm xây dựng tài liệu SRS cho các hệ thống thương mại điện tử tích hợp AI Recommendation.

# Mục tiêu (Objective)

Từ yêu cầu nghiệp vụ thô dưới đây, hãy phân tích và xây dựng một module SRS hoàn chỉnh.

Yêu cầu khách hàng:

"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

# Ngữ cảnh (Context)

Dự án: Shop AI

Module mới:
AI Product Recommendation

Backend:
Spring Boot REST API

Database:
MySQL

Authentication:
JWT

Authorization:
RBAC

# Nhiệm vụ

Hãy phân tích nghiệp vụ và tạo đầy đủ:

1. Use Case Description
- Use Case Name
- Actor
- Trigger
- Pre-condition
- Main Flow
- Alternative Flow
- Exception Flow
- Post-condition

2. Functional Requirements

Mỗi Functional Requirement phải có:
- ID
- Requirement
- Description
- Priority

3. Business Rules

Bao gồm tối thiểu:
- Chỉ gợi ý sản phẩm còn hàng.
- Không gợi ý chính sản phẩm đang xem.
- Ưu tiên sản phẩm cùng danh mục.
- Ưu tiên sản phẩm người dùng có khả năng quan tâm dựa trên lịch sử mua hàng.
- Chỉ trả về tối đa 10 sản phẩm.

4. Data Dictionary

Bao gồm các bảng dữ liệu sơ bộ:

Product
PurchaseHistory
Recommendation

Mỗi bảng cần có:
- Field
- Data Type
- Description

5. Giả định hợp lý nếu yêu cầu chưa đầy đủ nhưng không thay đổi nghiệp vụ chính.

# Định dạng đầu ra

Viết bằng Markdown.

Sử dụng tiêu đề rõ ràng.

Trình bày bảng Markdown khi phù hợp.
```

---

# 3. Minh chứng thực tế (Text Log)

```text
User:

Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ.

------------------------------------------------------------

AI:

Đã phân tích yêu cầu.

Use Case:
AI Product Recommendation

Actor:
Customer

Trigger:
Người dùng mở trang chi tiết sản phẩm.

Pre-condition:
- Người dùng truy cập sản phẩm.
- Hệ thống có dữ liệu sản phẩm.
- Nếu đã đăng nhập thì có lịch sử mua hàng.

Main Flow:
1. Nhận Product ID.
2. Kiểm tra trạng thái đăng nhập.
3. Lấy lịch sử mua hàng.
4. Tìm các sản phẩm liên quan.
5. Loại bỏ sản phẩm hết hàng.
6. Tính Recommendation Score.
7. Sắp xếp theo điểm.
8. Trả về Top 10 sản phẩm.

Functional Requirements

FR-01:
Hệ thống phải lấy Product ID của sản phẩm đang xem.

FR-02:
Nếu người dùng đã đăng nhập, hệ thống phải lấy lịch sử mua hàng.

FR-03:
Hệ thống phải tìm các sản phẩm cùng danh mục hoặc liên quan.

FR-04:
Không được gợi ý chính sản phẩm hiện tại.

FR-05:
Không được gợi ý sản phẩm hết hàng.

FR-06:
Danh sách gợi ý tối đa 10 sản phẩm.

Business Rules

BR-01:
Chỉ gợi ý sản phẩm còn hàng.

BR-02:
Không gợi ý sản phẩm đang xem.

BR-03:
Ưu tiên lịch sử mua hàng.

BR-04:
Ưu tiên cùng danh mục.

BR-05:
Sắp xếp theo Recommendation Score.

Data Dictionary

Product
- product_id
- product_name
- category_id
- price
- stock

PurchaseHistory
- user_id
- product_id
- purchase_date

Recommendation
- recommendation_id
- user_id
- product_id
- score
```
