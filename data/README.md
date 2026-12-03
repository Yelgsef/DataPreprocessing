# Dữ liệu local

Hai notebook `00_data_preparation` tạo thư mục và tải dữ liệu từ Hugging Face khi thiếu file. Chạy chương chuẩn bị của mỗi nhánh trước các chương phân tích. [Nguồn và mô tả dataset](../docs/dataset-decisions.md)

| Nhánh | File gốc trong `raw/` | File tạo trong `processed/` |
|---|---|---|
| Weather | `weather/weatherAUS.csv` | `weather/train.csv`, `weather/test.csv` |
| IMDB | `imdb/train.parquet`, `imdb/test.parquet` | Hai split cùng tên trong `imdb/` sau khử trùng. Chương tiền xử lý tạo thêm `train_clean.parquet` và `test_clean.parquet`. |
