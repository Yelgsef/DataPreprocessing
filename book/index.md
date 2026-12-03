# Hai bài toán tiền xử lý dữ liệu

**Nguyễn Thành Trung · MSSV 24127257 · Data Mining**

Làm thế nào để biết một bước tiền xử lý thực sự giúp ích? Với **weatherAUS**, có thể tạm che số đo đã biết để kiểm tra khả năng điền khuyết. Với **Stanford IMDB**, có thể giữ cố định các review đánh giá và chỉ đổi cách biểu diễn văn bản. Mỗi nhánh đi từ chuẩn bị dữ liệu, khám phá, tiền xử lý đến đánh giá trên test.

## Ngày mai có mưa không?

Bắt đầu với [20.000 quan sát có nhãn](tabular/00_data_preparation.ipynb). Dữ liệu thiếu theo trạm, còn lượng mưa có đuôi phải dài. Các chương tiếp theo kiểm tra liệu điền khuyết bằng hàng xóm, loại điểm cực đoan hoặc giữ ít biến hơn có đáng làm. Trên 4.368 dòng test, SMOTE tăng recall lớp mưa từ 0,525 lên 0,755 nhưng kéo precision từ 0,686 xuống 0,497. [Thí nghiệm chọn đặc trưng và dự báo](tabular/03_features.ipynb)

## Review phim tích cực hay tiêu cực?

Bắt đầu bằng [kiểm tra review trùng giữa hai split](text/00_data_preparation.ipynb). Sau đó đo độ phủ từ vựng, tác động của từ phủ định và lượng thông tin còn lại khi rút gọn từ. Trên 24.678 review test, TF-IDF unigram–trigram với Linear SVM đạt F1-macro 0,8955; MiniLM với cùng bộ phân loại đạt 0,8144. [So sánh biểu diễn văn bản](text/03_representation.ipynb)
