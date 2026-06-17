## **Prompt :**

Hãy giải thích ngắn gọn logic hoạt động của hàm Java `checkLevel(int points)` dưới đây. Trình bày rõ điều kiện rẽ nhánh, kết quả trả về trong từng trường hợp và ý nghĩa nghiệp vụ của từng giá trị đầu ra

## **Đoạn phản hồi nhận được từ AI sau khi chạy thử Prompt**

Hàm `checkLevel(int points)` được dùng để xác định hạng thành viên của khách hàng dựa trên điểm tích lũy

* Nếu `points >= 1000`: điều kiện trong câu lệnh `if` đúng, hàm trả về `"VIP"` \-\> khách hàng được xếp hạng VIP  
* Nếu `points < 1000`: không thỏa điều kiện, chương trình bỏ qua khối `if` và trả về `"Standard"` \-\> khách hàng thuộc hạng tiêu chuẩn

