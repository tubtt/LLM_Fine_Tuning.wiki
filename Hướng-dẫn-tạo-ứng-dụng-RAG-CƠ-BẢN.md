# 1. PHÂN TÍCH KỸ THUẬT
## 1.1. LUỒNG LẬP TRÌNH CỦA BASE CODE
- **Bước 1. Upload tài liệu PDF:** Sử dụng file_uploader
- **Bước 2: Tách tài liệu PDF**: Sử dụng PyPDFLoader để đọc nội dung PDF.
- **Bước 3: Semantic Chunking**: Dùng SemanticChunker để chia nhỏ tài liệu thành các đoạn (chunk) có ý nghĩa, giúp tăng hiệu quả truy xuất.
- **Bước 4: Embeddings**: Sử dụng mô hình <code>bkai-foundation-models/vietnamese-bi-encoder</code> để chuyển các đoạn văn bản thành vector số (embedding).
- **Bước 5: Lưu trữ vào Vector Database**: Lưu trữ các embedding bằng <strong>Chroma (Vector database)</strong> để truy xuất nhanh các đoạn liên quan.
- **Bước 6: Retriever**: Truy xuất các đoạn văn bản liên quan nhất đến câu hỏi.
- **Bước 7: Prompt Template**: Sử dụng prompt mẫu từ LangChain Hub để kết hợp context và câu hỏi.
- **Bước 8: Sử dụng LLM để generate câu trả lời** : Dùng mô hình `vicuna-7b-v1.5` để sinh câu trả lời dựa trên context đã truy xuất.
- **Bước 9: Sử dụng Streamlit xây dựng giao diện và hiển thị câu trả lời từ LLM**: Xây dựng giao diện web đơn giản cho người dùng upload file, đặt câu hỏi và nhận câu trả lời.

## 1.2. **ƯU/NHƯỢC ĐIỂM CỦA BASE CODE**

### 1.2.1. Ưu điểm

- **Dễ mở rộng**: Có thể thay đổi mô hình embedding, LLM, hoặc vector DB dễ dàng.
- **Hỗ trợ tiếng Việt**: Sử dụng embedding tiếng Việt và LLM mạnh.
- **Tách đoạn thông minh**: Semantic chunking giúp tăng chất lượng truy xuất.
- **Giao diện thân thiện**: Streamlit giúp demo nhanh.

---

### 1.2.2. **Nhược điểm**

- **Hiệu suất**: Xử lý tài liệu lớn hoặc nhiều người dùng sẽ chậm do chạy trên CPU/GPU cá nhân.
- **Quản lý phiên bản**: Dễ gặp lỗi phụ thuộc giữa các package (như bạn đã gặp).
- **Bảo mật**: Không có kiểm soát truy cập, ai cũng có thể upload tài liệu.
- **Khả năng mở rộng**: Không phù hợp cho production hoặc lượng dữ liệu lớn.
- **Xử lý lỗi**: Chưa có nhiều kiểm soát lỗi hoặc logging chi tiết.

---

## **1.3. ĐỀ XUẤT GIẢI PHÁP NÂNG CẤP CHO BASE CODE**

- **Dùng dịch vụ cloud**: Triển khai vector DB (Pinecone, Weaviate, Qdrant) và LLM (OpenAI, Azure, v.v.) trên cloud để tăng hiệu suất và khả năng mở rộng.
- **Chunking động**: Áp dụng adaptive chunking hoặc sliding window để tối ưu context.
- **Caching & batching**: Cache kết quả embedding, truy xuất và sinh câu trả lời để giảm latency.
- **Quản lý phiên bản package**: Dùng file `requirements.txt` hoặc `conda env` để cố định version, tránh lỗi dependency.
- **Bảo mật**: Thêm xác thực người dùng, kiểm soát upload/download.
- **Xử lý nhiều tài liệu**: Hỗ trợ upload nhiều file, phân loại, tìm kiếm đa tài liệu.
- **Tối ưu prompt**: Tùy chỉnh prompt cho từng loại câu hỏi hoặc tài liệu.
- **Logging & monitoring**: Thêm logging, giám sát hiệu suất và lỗi.

---

Base code hiện tại phù hợp cho demo, nghiên cứu hoặc ứng dụng nhỏ. Để triển khai thực tế, nên chuyển sang kiến trúc microservice, dùng cloud, tối ưu chunking, bảo mật và quản lý phiên bản chặt chẽ hơn.
<html>
<body>
<!--StartFragment-->
<h1><strong>2. CÁC LOẠI VECTOR DATABASE PHỔ BIẾN</strong></p></h1>
<ol>
<li>
<p><strong>Chroma</strong></p>
<ul>
<li>Mã nguồn mở, dễ tích hợp với Python, hỗ trợ local và cloud.</li>
<li>Phù hợp cho dự án nhỏ, demo, nghiên cứu.</li>
</ul>
</li>
<li>
<p><strong>Pinecone</strong></p>
<ul>
<li>Dịch vụ cloud, hiệu suất cao, mở rộng tốt, quản lý dễ dàng.</li>
<li>Phù hợp cho sản phẩm thực tế, dữ liệu lớn, nhiều người dùng.</li>
</ul>
</li>
<li>
<p><strong>Weaviate</strong></p>
<ul>
<li>Mã nguồn mở, hỗ trợ cloud, tích hợp nhiều loại dữ liệu (văn bản, hình ảnh, đồ thị).</li>
<li>Có thể mở rộng, hỗ trợ nhiều tính năng AI.</li>
</ul>
</li>
<li>
<p><strong>Qdrant</strong></p>
<ul>
<li>Mã nguồn mở, hiệu suất cao, hỗ trợ cloud, REST API mạnh mẽ.</li>
<li>Tối ưu cho tìm kiếm ngữ nghĩa và ứng dụng AI.</li>
</ul>
</li>
<li>
<p><strong>FAISS</strong></p>
<ul>
<li>Thư viện C++/Python của Facebook, hiệu suất rất cao, chủ yếu dùng local.</li>
<li>Không có tính năng quản lý dữ liệu như các vector DB khác.</li>
</ul>
</li>
<li>
<p><strong>Milvus</strong></p>
<ul>
<li>Mã nguồn mở, hiệu suất cao, hỗ trợ cloud, quản lý dữ liệu lớn.</li>
<li>Phù hợp cho hệ thống AI quy mô lớn.</li>
</ul>
<p><strong>SO SÁNH NHANH</strong></p>

Tên VDB | Mã nguồn mở | Cloud | Hiệu suất | Quản lý dữ liệu | Dễ dùng | Phù hợp cho
-- | -- | -- | -- | -- | -- | --
Chroma | Có | Có | Trung bình | Cơ bản | Rất dễ | Demo, nhỏ
Pinecone | Không | Có | Cao | Đầy đủ | Dễ | Sản phẩm
Weaviate | Có | Có | Cao | Đầy đủ | Dễ | Sản phẩm
Qdrant | Có | Có | Cao | Đầy đủ | Dễ | Sản phẩm
FAISS | Có | Không | Rất cao | Không | Trung bình | Nghiên cứu, local
Milvus | Có | Có | Rất cao | Đầy đủ | Trung bình | Quy mô lớn


</li>
</ol>
<hr>
<!-- notionvc: b9287fb2-8554-4aff-a997-9d7809a560e2 --><!--EndFragment-->
</body>
</html>


*PROMPT MẪU*

**Prompt mẫu** (prompt template) là một đoạn văn bản có cấu trúc sẵn, trong đó có các biến (placeholder) để chèn nội dung động (ví dụ: context, câu hỏi, dữ liệu...). Prompt mẫu giúp bạn dễ dàng tạo ra các câu lệnh đầu vào nhất quán cho mô hình ngôn ngữ lớn (LLM), từ đó tăng chất lượng và độ ổn định của kết quả sinh ra.*

**Ví dụ prompt mẫu:**

```python
Trả lời câu hỏi dựa trên thông tin sau:
{context}

Câu hỏi: {question}
Trả lời:
```

**Prompt từ LangChain Hub là gì?**

**LangChain Hub** là một kho lưu trữ các prompt mẫu, chain, và agent template được cộng đồng chia sẻ, tối ưu cho nhiều mục đích khác nhau (QA, tóm tắt, phân loại, v.v.). Bạn có thể tải về và sử dụng trực tiếp trong code với LangChain.

LangChain Hub cung cấp nhiều loại prompt mẫu, phổ biến gồm:

- **Question Answering (QA) Prompt:** Trả lời câu hỏi dựa trên context hoặc tài liệu.
- **Summarization Prompt:** Tóm tắt văn bản.
- **Classification Prompt:** Phân loại văn bản, ý định, cảm xúc...
- **Translation Prompt:** Dịch ngôn ngữ.
- **Chat/Conversation Prompt:** Tạo hội thoại, chatbot.
- **Extraction Prompt:** Trích xuất thông tin (entity, key-value...).
- **Rewriting/Paraphrasing Prompt:** Viết lại, diễn giải lại văn bản.
- **Custom Prompt:** Prompt do cộng đồng tự tạo cho các mục đích đặc biệt.
    
    ***Lưu ý:** Số lượng và loại prompt trên LangChain Hub liên tục được cập nhật và mở rộng bởi cộng đồng.*
    

**Format phổ biến sử dụng cho các prompt mẫu**

---

**1. Prompt mẫu dạng template với biến (placeholder)**

```python
Trả lời câu hỏi dựa trên thông tin sau:
{context}

Câu hỏi: {question}
Trả lời:
```

• `{context}` và `{question}` là biến sẽ được thay thế bằng dữ liệu thực tế khi chạy.

**2. Prompt dạng JSON hoặc YAML (cho các hệ thống phức tạp hơn)**

```yaml
system: |
  Bạn là trợ lý AI thông minh.
user: |
  Dựa vào thông tin sau, hãy trả lời câu hỏi:
  {context}

  Câu hỏi: {question}
assistant: |
  Trả lời:
```

**3. Prompt dạng Python f-string**

```
prompt = f"""
Hãy trả lời dựa trên thông tin sau:
{context}

Câu hỏi: {question}
Trả lời:
"""
```

**4. Prompt dạng LangChain PromptTemplate**

```python
from langchain.prompts import PromptTemplate

template = """
Dựa trên thông tin sau, hãy trả lời câu hỏi:
{context}

Câu hỏi: {question}
Trả lời:
"""
prompt = PromptTemplate(template=template, input_variables=["context", "question"])
```

**5. Prompt dạng chat (multi-turn)**

```python
messages = [
    {"role": "system", "content": "Bạn là trợ lý AI."},
    {"role": "user", "content": "Dựa vào thông tin sau, hãy trả lời: {context}"},
    {"role": "user", "content": "Câu hỏi: {question}"}
]
```

---

# CÁC MODEL LLM THƯỜNG DÙNG, HỖ TRỢ TỐT TIẾNG VIỆT 

## 1. **BKAI-ViLM**

- **Tác giả:** BKAI (Viện Trí tuệ Nhân tạo BKAV)
- **Đặc điểm:**
    - Được huấn luyện chuyên sâu cho tiếng Việt.
    - Có các phiên bản encoder (bi-encoder, cross-encoder) và decoder.
    - Hiệu quả cao cho các tác vụ hỏi đáp, phân loại, semantic search tiếng Việt.
- **Link:** BKAI Foundation Models

---

## 2. **PhoGPT**

- **Tác giả:** VinAIResearch
- **Đặc điểm:**
    - LLM đa năng, huấn luyện trên dữ liệu tiếng Việt lớn.
    - Hỗ trợ tốt các tác vụ hội thoại, tóm tắt, dịch, hỏi đáp.
- **Link:** PhoGPT on HuggingFace

---

## 3. **VietAI/vietnamese-llama**

- **Tác giả:** VietAI
- **Đặc điểm:**
    - Fine-tune từ Llama cho tiếng Việt.
    - Hỗ trợ tốt các tác vụ tổng quát, hội thoại, hỏi đáp.
- **Link:** VietAI Vietnamese Llama

---

## 4. **VinAI PhoBERT / ViT5**

- **Tác giả:** VinAIResearch
- **Đặc điểm:**
    - PhoBERT: Mô hình encoder mạnh cho tiếng Việt (phù hợp cho embedding, phân loại).
    - ViT5: Mô hình encoder-decoder cho các tác vụ sinh văn bản, tóm tắt, dịch.
- **Link:** PhoBERT, ViT5

---

## 5. **Mistral, Llama-2, GPT-3.5/4 (đa ngôn ngữ, có hỗ trợ tiếng Việt mức độ nhất định)**

- **Đặc điểm:**
    - Các model này hỗ trợ nhiều ngôn ngữ, trong đó có tiếng Việt, nhưng chất lượng không bằng các model chuyên biệt cho tiếng Việt.
    - Phù hợp khi cần đa ngôn ngữ hoặc tích hợp nhanh.

---