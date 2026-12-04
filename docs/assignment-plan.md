# Kế hoạch thực hiện

Phạm vi: **dữ liệu bảng (weatherAUS) + văn bản (Stanford IMDB)**.

- [Đề bài](https://hcmus-cs-ta.github.io/lab-book/data-mining/projects/preprocessing/)
- [Dataset được chọn và lý do](dataset-decisions.md)
- Sản phẩm: một Jupyter Book xuất bản trên GitHub Pages của repository cá nhân.

## 1. Chuẩn bị

- [x] Khởi tạo Git, môi trường Python và danh sách thư viện có version.
- [x] Tạo cấu hình, mục lục và notebook cho Jupyter Book.
- [x] Đặt link nguồn dữ liệu trong README; notebook có mã tải và chuẩn bị dữ liệu, trực tiếp hoặc qua helper. Không commit dữ liệu thô lớn.
- [x] Kiểm tra dữ liệu gốc, missing, trùng lặp và nhãn; xác định dữ liệu dùng cho thí nghiệm.
- [x] Chốt train/test, seed, baseline và chỉ số đánh giá. Chỉ lấy mẫu cho thí nghiệm nặng khi cần và ghi rõ cách lấy mẫu.

## 2. Dữ liệu bảng — 30%

| Bước | Công việc và kết quả cần có |
|---|---|
| Hồ sơ dữ liệu | Kích thước, kiểu dữ liệu, biến số/phân loại, target, missing và phân bố nhãn |
| Phân phối | Shapiro–Wilk khi n ≤ 5.000 hoặc D’Agostino–Pearson khi n > 5.000; p-value, kết luận và liên hệ lựa chọn scaler |
| Tương quan và missing | Heatmap Pearson/Spearman, các cặp tương quan mạnh; missingno matrix, Little’s MCAR test và thảo luận MCAR/MAR/MNAR |
| Điền khuyết | Mean, median, mode, KNN k=3/5/10, MICE; cùng mask che thêm 10% MCAR trên giá trị đã biết; bảng RMSE và lựa chọn |
| Ngoại lai | IQR, Z-score, Isolation Forest contamination=0,01/0,05/0,1; LOF n_neighbors=10/20/50; DBSCAN. Báo tỷ lệ, Jaccard và KS trước/sau loại bỏ |
| Scaling | Min-Max, Z-score, Robust Scaling, Quantile Transform uniform hoặc normal; violin plot và nhận xét. Levene’s test là tùy chọn |
| Encoding | One-Hot, Ordinal, Target Encoding có CV, Binary cho cột >20 giá trị, Frequency; so sánh và tính VIF |
| Chọn đặc trưng | ANOVA F-test, Chi-square, Mutual Information; importance từ Random Forest/Gradient Boosting; RFE có CV |
| Giảm chiều và đánh giá | PCA, t-SNE; F1-score 5-fold CV và biểu đồ hiệu năng theo số đặc trưng. Cân nhắc UMAP nếu cần cho dữ liệu lớn |
| Tổng hợp | Chốt pipeline từ bằng chứng thực nghiệm; giải thích lựa chọn và hạn chế |

**Nâng cao:** SMOTE, ADASYN, Random Under-sampling; đánh giá trên test chưa tái cân bằng bằng Precision, Recall, F1-macro và AUC-ROC.

## 3. Dữ liệu văn bản — 30%

| Bước | Công việc và kết quả cần có |
|---|---|
| EDA | Độ dài theo số từ/ký tự và nhãn; Mann–Whitney U; word cloud, top-50 từ mỗi lớp, TTR và Zipf log-log plot |
| Chuẩn hóa | Lowercase, bỏ HTML/URL/mention/hashtag, xử lý ký tự đặc biệt và số có điều kiện, chuẩn hóa khoảng trắng; đo thay đổi từ vựng và độ dài sau từng bước |
| Tokenization | Word, sentence, character và BPE bằng Hugging Face tokenizers; vocabulary size, OOV trên test và độ dài token trung bình |
| Stop words | So sánh từ vựng, MI trung bình giữa từ và nhãn, Naive Bayes trước/sau; thảo luận tác động của từ phủ định |
| Stemming/lemmatization | Porter, Snowball, WordNet; collision rate, ví dụ và Logistic Regression 5-fold CV |
| Biểu diễn | BoW, TF-IDF n-gram 1/2/3, Word2Vec; số chiều, sparsity, cosine cùng/khác lớp, t-SNE và silhouette |
| Sentence Transformer | So sánh với TF-IDF bằng K-Means silhouette và Linear SVM; giải thích khác biệt |
| Tổng hợp | Chốt pipeline từ kết quả; nêu cả trường hợp tiền xử lý làm chất lượng giảm |

**Lưu ý rubric:** Sentence Transformer được ghi là nâng cao trong nội dung nhưng có trong tiêu chí chấm, nên đưa vào kế hoạch. F1-score 5-fold CV của phần bảng cũng cần làm theo rubric.

## 4. Báo cáo, kiểm chứng và nộp bài — 40%

- [x] Mỗi kỹ thuật có markdown giải thích, code, kết quả và markdown phân tích. Score/p-value được lưu trong biến Python và in ra.
- [x] So sánh phương pháp, giải thích lựa chọn cuối và nêu giới hạn; phần báo cáo chiếm 20% tổng điểm.
- [x] Imputer, scaler, encoder, selector và các bước học từ corpus chỉ fit trên train; trong CV phải fit lại trong từng fold. Test dùng để đánh giá cuối.
- [x] README có tên, MSSV, mô tả dataset, link nguồn/tài nguyên, hướng dẫn cài đặt, tải dữ liệu và build book.
- [x] Chạy lại toàn bộ notebook và build book thành công; chương lỗi runtime không được chấm.
- [x] Xuất bản GitHub Pages ([https://yelgsef.github.io/DataPreprocessing/](https://yelgsef.github.io/DataPreprocessing/)), kiểm tra các chương và tài nguyên; giữ URL hoạt động đến khi chấm xong.
- [ ] Nộp duy nhất link book trên Moodle đúng hạn và chuẩn bị giải thích bài trong vấn đáp.

Thực hiện theo thứ tự: **chuẩn bị → EDA → so sánh kỹ thuật → chốt pipeline và báo cáo → kiểm chứng → xuất bản**.
