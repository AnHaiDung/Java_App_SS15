1. điểm sai sót
   - Hiện tại sử dụng LessThan là < nhưng nghiệp vụ yêu cầu nhỏ hơn hoặc bằng <=
   - Điều kiện tồn kho hiện tại chỉ lọc theo category và price nhưng nghiệp vụ bắt buộc sản phẩm phải còn hàng (stockQuantity > 0).
2. Test case
   - Giả sử người dùng lọc: Category = "Điện thoại" và Max Price = 10.000.000.
   Kết quả Code cũ:
   với sản phẩm có giá bán 10.000.000 sẽ bị loại còn sản phẩm có giá bán 8.000.000 nhưng tồn kho = 0 vẫn sẽ hiển thị 
