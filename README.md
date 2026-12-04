# Data Preprocessing — Solo Lab

**Nguyễn Thành Trung — MSSV 24127257 — GitHub [Yelgsef](https://github.com/Yelgsef)**

Bài cá nhân môn Data Mining: khám phá dữ liệu, so sánh các kỹ thuật tiền xử lý và đánh giá tác động trên **dữ liệu bảng và văn bản**.

[Jupyter Book (GitHub Pages)](https://yelgsef.github.io/DataPreprocessing/) · [Đề bài](https://hcmus-cs-ta.github.io/lab-book/data-mining/projects/preprocessing/) · [Lựa chọn dataset](docs/dataset-decisions.md) · [Kế hoạch thực hiện](docs/assignment-plan.md)

## Dữ liệu

| Dataset | Kích cỡ gốc | Nhãn | Nguồn |
|---|---|---|---|
| Rain in Australia / weatherAUS | 145.460 dòng × 23 cột; 142.193 dòng có nhãn | `RainTomorrow`: `Yes` / `No` | [Kaggle](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package), [Hugging Face](https://huggingface.co/datasets/amarshiv86/weather-aus-rain-dataset) |
| Stanford IMDB | 50.000 review có nhãn: 25.000 train + 25.000 test | `0`: tiêu cực, `1`: tích cực | [Stanford](https://ai.stanford.edu/~amaas/data/sentiment/), [Hugging Face](https://huggingface.co/datasets/stanfordnlp/imdb) |

Dữ liệu gốc được lưu local trong `data/raw/` và không commit vào Git. Không sử dụng phần IMDB không nhãn.

## Nội dung

- **Dữ liệu bảng:** EDA, điền khuyết, ngoại lai, scaling, encoding, lựa chọn và giảm chiều đặc trưng.
- **Văn bản:** EDA, chuẩn hóa, tokenization, stop words, stemming/lemmatization và biểu diễn văn bản.
- **Báo cáo:** so sánh định lượng, giải thích lựa chọn pipeline và thảo luận hạn chế.

## Cấu trúc

```text
book/                         # Notebook chuẩn bị, phân tích và báo cáo
data/raw/                    # Dữ liệu gốc tải về local
docs/
├── dataset-decisions.md     # Dataset, nguồn và lý do lựa chọn
└── assignment-plan.md       # Các bước thực hiện
```

## Chạy lại từ bản clone mới

Dùng **Python 3.12**. Tạo hai môi trường vì các thí nghiệm weather và IMDB dùng các phiên bản scikit-learn khác nhau. Các lệnh sau chạy từ thư mục gốc của repo trên Linux/macOS.

```bash
python3.12 -m venv .venv/weather
.venv/weather/bin/python -m pip install -r requirements.txt
.venv/weather/bin/python -m ipykernel install --user --name weather-lab --display-name "Python (weather lab)"

python3.12 -m venv .venv/imdb
.venv/imdb/bin/python -m pip install -r book/text/requirements.txt
.venv/imdb/bin/python -m ipykernel install --user --name imdb-lab --display-name "Python (IMDB lab)"
```

Lần build đầu cần Internet để lấy CSV, Parquet, dữ liệu NLTK và MiniLM. Mỗi nhánh chạy theo thứ tự 00 → 03. Kernel IMDB tự dùng GPU khi PyTorch nhận được CUDA. CPU cũng chạy được, với thời gian mã hóa dài hơn.

```bash
PYTHONHASHSEED=42 OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=2 TOKENIZERS_PARALLELISM=false .venv/weather/bin/jupyter-book build book --all --warningiserror --keep-going
python3 -m http.server 8000 --directory book/_build/html
```

Mở `http://localhost:8000` để đọc. Quá trình build chạy lại notebook và dừng nếu có lỗi thực thi. Để xuất bản bản đã kiểm tra, push mã nguồn và output notebook lên repository cá nhân. Chọn **Settings → Pages → Source → GitHub Actions**, rồi chạy **Actions → Publish Jupyter Book → Run workflow**. Workflow dựng HTML từ output trong commit để hiển thị đúng bản đã duyệt. URL nộp bài xuất hiện trong environment `github-pages` sau khi deploy thành công.
