# Data Preprocessing — Solo Lab

**Nguyễn Thành Trung — MSSV 24127257 — GitHub [Yelgsef](https://github.com/Yelgsef)**

Bài cá nhân môn Data Mining: khám phá dữ liệu, so sánh các kỹ thuật tiền xử lý và đánh giá tác động trên **dữ liệu bảng và văn bản**.

[Đề bài](https://hcmus-cs-ta.github.io/lab-book/data-mining/projects/preprocessing/) · [Lựa chọn dataset](docs/dataset-decisions.md) · [Kế hoạch thực hiện](docs/assignment-plan.md)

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
