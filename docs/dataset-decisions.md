# Lựa chọn tập dữ liệu

## 1. Dữ liệu bảng: Rain in Australia (weatherAUS)

**Nguồn:** [Rain in Australia trên Kaggle](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package); [bản tải trên Hugging Face](https://huggingface.co/datasets/amarshiv86/weather-aus-rain-dataset). Dữ liệu gồm các quan trắc thời tiết tại Australia.

**Kích cỡ:** file gốc `weatherAUS.csv` có **145.460 dòng × 23 cột**, gồm ngày quan trắc `Date`, **21 đặc trưng** (16 số, 5 phân loại) và nhãn `RainTomorrow` (`Yes`/`No`). Có **142.193 dòng có nhãn** và 3.267 dòng thiếu nhãn.

**Lý do phù hợp với đề:**

- Vượt yêu cầu tối thiểu 10.000 record và 10 thuộc tính; có cả biến số và phân loại.
- Có missing tự nhiên trên nhiều cột, trong đó các cột như `Sunshine` và `Evaporation` thiếu trên 5%, đáp ứng điều kiện dữ liệu thiếu của đề và phù hợp để so sánh các phương pháp điền khuyết.
- Các biến nhiệt độ, lượng mưa, độ ẩm và áp suất có thang đo và phân phối khác nhau, phù hợp cho kiểm định phân phối, phân tích tương quan, phát hiện ngoại lai và so sánh scaling.
- `Location` có 49 giá trị, phù hợp yêu cầu thử Binary Encoding cho thuộc tính có hơn 20 giá trị, cùng các phương pháp mã hóa khác.
- Nhãn `RainTomorrow` có sẵn, cho phép đánh giá tác động của tiền xử lý và lựa chọn đặc trưng bằng mô hình phân loại và F1-score.

## 2. Dữ liệu văn bản: Stanford IMDB

**Nguồn:** [Stanford Large Movie Review Dataset](https://ai.stanford.edu/~amaas/data/sentiment/); [bản tải trên Hugging Face](https://huggingface.co/datasets/stanfordnlp/imdb). Dữ liệu gồm các bài đánh giá phim bằng tiếng Anh.

**Kích cỡ:** **50.000 review có nhãn**, chia sẵn **25.000 train và 25.000 test**. Mỗi split có 12.500 review tiêu cực và 12.500 review tích cực. Mỗi mẫu gồm `text` và `label`, với `0` là tiêu cực, `1` là tích cực. Bộ dữ liệu còn có 50.000 review không nhãn; phần này không được chọn cho bài.

**Lý do phù hợp với đề:**

- Vượt yêu cầu tối thiểu 10.000 mẫu và có đủ 2 nhãn phân loại.
- Review có độ dài và từ vựng đa dạng, phù hợp để phân tích độ dài theo lớp, Mann–Whitney U test, word cloud, type-token ratio và phân phối Zipf.
- Văn bản chứa HTML, khác biệt hoa/thường và dấu câu, cho phép đo tác động của các bước chuẩn hóa và so sánh tokenization.
- Tiếng Anh phù hợp để so sánh Porter Stemmer, Snowball Stemmer và WordNet Lemmatizer theo yêu cầu.
- Nhãn cảm xúc giúp đánh giá tác động của stop words, đặc biệt các từ phủ định, bằng mô hình phân loại.
- Corpus phù hợp để so sánh BoW, TF-IDF, Word2Vec và Sentence Transformer qua độ thưa, cosine similarity, silhouette và hiệu năng phân loại.
