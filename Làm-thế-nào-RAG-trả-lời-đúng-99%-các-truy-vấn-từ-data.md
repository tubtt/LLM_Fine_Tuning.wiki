Khi triển khai các hệ thống RAG đầu tiên, chúng ta thường gặp phải những khó khăn: 
* AI trả lời lung tung, 
* các câu trả lời không sát với những tài liệu mình đưa vào, 
* chất lượng câu trả lời không ổn định, 
* kết quả truy xuất nhiễu và 
* gặp khó khăn khi làm việc với các nguồn dữ liệu phức tạp.

# Vấn đề cố hữu của các mô hình RAG chỉ dựa vào Vector Search thuần túy
Khi chỉ dựa vào việc tìm kiếm sự tương đồng về ngữ nghĩa (semantic similarity) qua vector, các mô hình RAG cơ bản thường bộc lộ những điểm yếu:
* **Vector Trùng Lặp**: Việc nạp dữ liệu lặp đi lặp lại mà không có cơ chế quản lý sẽ tạo ra các vector thừa, làm loãng và giảm độ chính xác.
* **Mù Từ Khóa**: Mô hình có thể bỏ lỡ các tài liệu quan trọng nếu truy vấn chứa từ khóa đặc thù, tên riêng hoặc mã hiệu mà vector embedding không nắm bắt hết được.
* **Xử lý dữ liệu phi cấu trúc**: Các tệp như PDF scan, bảng biểu phức tạp thường bị bỏ qua hoặc xử lý sai, tạo ra lỗ hổng kiến thức cho hệ thống.
* **Nhiễu trong Top-K**: Việc lấy K kết quả hàng đầu không đảm bảo tất cả chúng đều thực sự liên quan, dẫn đến việc LLM nhận phải ngữ cảnh nhiễu và tạo ra câu trả lời sai lệch.

# Cải tiến RAG
Từ các vấn đề trên, đòi hỏi khi áp dụng thực tế sẽ cần cải tiến mô hình RAG, với mục tiêu:
* **Toàn Vẹn và Nhất Quán của Dữ Liệ**u: Với Record Manager, bài toán rác dữ liệu và vector lỗi thời được giải quyết triệt để. Hệ thống luôn biết tài liệu nào đã được xử lý, đã thay đổi hay đã bị xóa. Điều này đảm bảo cơ sở kiến thức của bạn luôn sạch, nhất quán và đáng tin cậy, một yếu tố sống còn cho các ứng dụng doanh nghiệp.
* **Mở Rộng các loại dữ liệu**: Workflow này có thể nhận input từ ảnh scan, trang web, drive bằng cách tích hợp OCR và Web Scraping, RAG có thể đọc được cả những hợp đồng được scan, các bài báo khoa học dưới dạng ảnh, hay tự động cập nhật thông tin mới nhất từ website của đối thủ. Khả năng tiêu thụ dữ liệu đa định dạng, đa nguồn giúp xây dựng một nền tảng kiến thức toàn diện chưa từng có.
Độ Chính Xác Truy Xuất Vượt Trội: Hybrid Search là một cuộc cách mạng so với việc chỉ dùng vector search. Nó kết hợp sự sâu sắc về ngữ nghĩa của tìm kiếm vector và sự chính xác về từ khóa của tìm kiếm truyền thống. Kết quả là hệ thống có thể trả về thông tin liên quan ngay cả với các truy vấn phức tạp, chứa tên riêng, mã sản phẩm hoặc thuật ngữ kỹ thuật.
* **Tối Ưu Hóa Tín Hiệu trên Nhiễu (Signal-to-Noise Ratio)**: Dùng đồng thời Metadata Filtering và Reranking hoạt động như một bộ lọc hai lớp tinh vi. Filtering giúp thu hẹp phạm vi tìm kiếm một cách thông minh, trong khi Reranking đảm bảo rằng trong số các kết quả tìm được, chỉ những thông tin chất lượng và liên quan nhất mới được gửi đến LLM. Điều này trực tiếp cải thiện chất lượng của câu trả lời cuối cùng, làm cho nó cô đọng, chính xác và đúng trọng tâm hơn.
* **Nâng Cao Khả Năng hiểu của LLM**: Kỹ thuật Contextual Embeddings giúp AI hiểu ngữ cảnh của câu hỏi trong từng chunks cung cấp gợi ý về bối cảnh cho LLM trước mỗi đoạn thông tin, chúng ta giúp mô hình liên kết các mảnh ghép kiến thức tốt hơn, từ đó tạo ra những câu trả lời mạch lạc và sâu sắc hơn, thay vì chỉ liệt kê lại thông tin một cách máy móc.
# Xây dựng Pipeline RAG thế nào?
## 1. Giai đoạn tiền xử lý và nạp dữ liệu (Ingestion Pipeline)
* **Record Manager**: Hoạt động như một sổ cái, theo dõi hash của từng tài liệu đã xử lý. Đảm bảo mỗi tài liệu chỉ được vector hóa một lần, và hệ thống có thể tự động cập nhật (xóa vector cũ, thêm vector mới) khi tài liệu gốc thay đổi.
* **OCR Integration (Tích hợp OCR)**: Với các công cụ như Mistral OCR, workflow có thể tự động nhận dạng và trích xuất văn bản từ các tài liệu scan, mở rộng đáng kể phạm vi kiến thức mà RAG có thể tiếp cận.
* **Automated Web Scraping**: Tích hợp các công cụ như Firecralw để tự động hóa việc thu thập và cập nhật thông tin từ các nguồn web, giữ cho cơ sở kiến thức luôn mới.
## 2. Giai đoạn truy xuất thông tin (Retrieval Strategy)
* **Hybrid Search (Tìm kiếm Lai)**: Đây là chìa khóa để cải thiện độ chính xác. Bằng cách kết hợp tìm kiếm từ khóa (keyword-based search, như BM25) và tìm kiếm vector (vector search), chúng ta có được ưu điểm của cả hai: vừa bắt được các thuật ngữ chính xác, vừa hiểu được ngữ nghĩa sâu của truy vấn. Supabase hiện đã hỗ trợ rất tốt chức năng này.
* **Metadata Filtering**: Khả năng lọc trước dựa trên siêu dữ liệu (ngày tháng, tác giả, danh mục...) giúp thu hẹp đáng kể không gian tìm kiếm, tăng tốc độ và độ liên quan của kết quả trả về.
* **Reranking (Sắp xếp lại)**: Sau khi có được một danh sách các kết quả tiềm năng từ Hybrid Search, một mô hình Reranker (ví dụ: Cohere Rerank 3.5) sẽ đóng vai trò giám khảo cuối cùng. Nó sẽ đánh giá lại từng kết quả dựa trên truy vấn gốc và sắp xếp lại chúng, đẩy những kết quả thực sự phù hợp nhất lên đầu. Đây là bước cực kỳ quan trọng để giảm nhiễu cho LLM.
## 3. Tối ưu hóa Ngữ cảnh cho LLM
* **Contextual Embeddings**: Một kỹ thuật tinh tế được Anthropic đề xuất. Thay vì chỉ đưa các đoạn văn bản (chunks) thô cho LLM, chúng ta thêm một câu mô tả ngữ cảnh vào trước mỗi chunk. Điều này giúp LLM hiểu rõ hơn nguồn gốc và bối cảnh của thông tin, ngay cả khi chunk đó bị cắt giữa chừng.
Trên chỉ là một số các thủ thuật nâng cao độ chính xác, ngoài ra còn các cách khác như Agentic RAG, Late chunking,... 