# Dữ liệu local

Không commit dữ liệu thô hoặc tập làm việc. Nguồn, revision, SHA-256 và quy tắc lấy mẫu: [dataset-audit.json](../docs/dataset-audit.json) và [dataset-decisions.md](../docs/dataset-decisions.md).

Từ thư mục gốc, chạy `python -m src.data` để tải/kiểm tra hash và dựng tập làm việc; notebook `book/00_data_preparation.ipynb` cũng gọi cùng mã.

```text
raw/weather/weatherAUS.csv       # 145.460 dòng gốc
raw/imdb/train.parquet           # 25.000 review gốc
raw/imdb/test.parquet            # 25.000 review gốc
processed/weather_20k.parquet    # 20.000 dòng, có cột split
processed/imdb_12k.parquet       # 12.000 review, có cột split
processed/manifest.json          # kết quả kiểm tra dữ liệu lần dựng gần nhất
```

Các file processed là tập làm việc đã chọn, chưa phải đầu ra của pipeline tiền xử lý/model. Text gốc và missing gốc được giữ nguyên. Điều khoản license upstream còn chưa xác minh đầy đủ; không tự gán giấy phép mở hoặc rehost dữ liệu.
