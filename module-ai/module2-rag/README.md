# Module 2: RAG Service — CMS Edu

Dịch vụ RAG (Retrieval-Augmented Generation) phục vụ hỏi đáp thông minh có dẫn chứng trên kho giáo trình nội bộ và tự động sinh chuẩn đầu ra (CLO) kèm ma trận Rubric 5 mức độ cho hệ thống CMS Edu.

---

## 1. Giới thiệu tổng quan & Tính năng chính

- **Hỏi đáp giáo trình có dẫn chứng (Grounded Document Q&A)**:
  - Tìm kiếm lai (Hybrid Search: Dense + Sparse BM25 + RRF) kết hợp tái xếp hạng Cross-Encoder trên kho tài liệu PDF/DOCX theo phạm vi `document_ids` được ủy quyền.
  - Trả lời kèm số trang trích dẫn và API xem ảnh trang sách nguồn (`150 DPI`); áp dụng Strict Grounding + Pydantic Schema Guard (`answered`, `insufficient_evidence`, `out_of_scope`) để chống ảo giác và Prompt Injection.
  - Hỗ trợ **Semantic Caching** trên Qdrant (`score_threshold = 0.95`, TTL 14 ngày) và **Conversation Memory** (tóm tắt lịch sử hội thoại dài).
- **Tự động sinh Chuẩn đầu ra (CLO) & Ma trận Rubric 5 mức**:
  - Truy xuất trọn vẹn nội dung theo phạm vi tài liệu / khoảng trang bài học (`qdrant.scroll`), trích xuất mục tiêu học tập bằng động từ quan sát được (mặc định tối đa 3 CLO, hỗ trợ 1–5).
  - Sinh ma trận Rubric đúng 5 mức thang điểm CMS Edu (`1: Chưa đạt` $\to$ `5: Rất tốt`) và xuất ra file Excel (`.xlsx`).

---

## 2. Công nghệ sử dụng

| Thành phần | Công nghệ / Thư viện | Vai trò |
|---|---|---|
| **API Framework** | FastAPI, Uvicorn, Pydantic v2 | Xây dựng RESTful API async, kiểm định schema đầu vào/đầu ra |
| **Vector Database** | Qdrant (`qdrant-client>=1.19`) | Lưu trữ Dense + Sparse Vector (`document_chunks`) và `semantic_cache`, lọc theo `document_id` |
| **Dense Embedding** | `intfloat/multilingual-e5-small` | Mô hình Bi-Encoder đa ngữ (384 chiều) biểu diễn ngữ nghĩa tiếng Việt |
| **Sparse BM25** | `fastembed` (`Qdrant/bm25`) | Mã hóa từ khóa kết hợp `Modifier.IDF` của Qdrant trên Inverted Index |
| **Reranker** | `cross-encoder/mmarco-mMiniLMv2-L12-H384-v1` | Chấm điểm tương quan chéo cặp `(Query, Passage)` chọn Top 5 (kèm fallback RRF) |
| **Generative LLM** | Google Gemini (`google-genai`) | Sinh câu trả lời có căn cứ và Structured Output JSON cho CLO/Rubric |
| **Document Parsing** | PyMuPDF (`pymupdf`), `python-docx` | Bóc tách PDF (lọc 7% footer, ánh xạ mục lục trang 3, render ảnh trang) và DOCX |
| **Export & Security** | `openpyxl`, `PyJWT` | Xuất bảng CLO/Rubric ra `.xlsx`; xác thực Bearer JWT đồng bộ với Core API |

---

## 3. Kiến trúc Pipeline

### 3.1. Luồng Nạp & Đánh chỉ mục tài liệu (Ingestion Pipeline)
1. **Trích xuất (Extraction)**: Với PDF, đọc văn bản theo khối tọa độ Bounding-Box, trích xuất mục lục ở trang 3 và banner hoạt động (12% đầu trang) để gán `section_title`, đồng thời lọc bỏ 7% chân trang (footer) chứa số trang/logo.
2. **Phân đoạn (Token-aware Chunking)**: Chia đoạn tối đa `350 tokens`, gối đầu (`overlap`) `50 tokens` (không ghép chéo giữa các mục khác `section_title`).
3. **Mã hóa kép (Dual Embedding)**:
   - Dense Vector (`384` chiều, tiền tố `passage: `) qua `intfloat/multilingual-e5-small`.
   - Sparse Vector (TF chuẩn hóa BM25) qua FastEmbed `Qdrant/bm25`.
4. **Lưu trữ (Upsert)**: Đẩy song song 2 vector vào Qdrant collection `document_chunks` (tự động xóa chunk cũ và invalidate `semantic_cache` của `document_id` khi nạp lại).

### 3.2. Luồng Truy xuất & Sinh câu trả lời (Retrieval & Generation Pipeline)
1. **Semantic Cache Lookup**: Kiểm tra câu hỏi trong collection `semantic_cache` (Cosine $\ge 0.95$, còn hạn TTL và khớp `document_ids` được cấp phép).
2. **Tìm kiếm lai (Hybrid Search)**: Tạo Dense (`query: `) + Sparse vector $\to$ Prefetch song song **Top 30 Dense** + **Top 30 Sparse** $\to$ Hợp nhất thứ hạng **RRF ($k = 60$)** lấy **Top 15** ứng viên.
3. **Tái xếp hạng (Cross-Encoder Reranking)**: Ghép siêu dữ liệu vào 15 ứng viên và chấm lại bằng Cross-Encoder để chọn **Top 5** chunk tốt nhất (fallback về Top 5 RRF nếu mô hình gặp sự cố).
4. **Sinh câu trả lời có căn cứ**: Ghép Top 5 chunk thành `[Nguồn 1..5]` + lịch sử/tóm tắt hội thoại $\to$ Gửi Gemini với Pydantic Schema Guard (`GeneratedAnswerDraft`) $\to$ Trả về đáp án kèm citations và lưu vào `semantic_cache`.

---

## 4. API Endpoints chính (`/api/v1`)

| Method | Endpoint | Mô tả |
|---|---|---|
| `GET` | `/health` | Kiểm tra trạng thái service và kết nối Qdrant |
| `POST` | `/api/v1/documents/ingest` | Upload và lập chỉ mục tài liệu PDF/DOCX |
| `DELETE` | `/api/v1/documents/{document_id}` | Xóa chunk, file lưu trữ, cache ảnh trang và semantic cache |
| `GET` | `/api/v1/documents/{document_id}/outline` | Lấy danh sách bài học & khoảng trang (`start_page`, `end_page`) |
| `GET` | `/api/v1/documents/{document_id}/pages/{page}/image` | Render và trả về ảnh PNG (150 DPI) của trang sách |
| `POST` | `/api/v1/chat` | Hỏi đáp RAG có dẫn chứng, hỗ trợ lịch sử & tóm tắt hội thoại |
| `POST` | `/api/v1/clo-rubric/generate` | Sinh CLO & Rubric 5 mức theo khoảng trang, trả về file `.xlsx` |

---

## 5. Hướng dẫn cài đặt, Khởi chạy & Kiểm thử

### Yêu cầu hệ thống
- Python `3.12+`
- Docker & Docker Compose (để chạy Qdrant Vector DB)

### Các bước cài đặt & chạy
1. **Khởi động Qdrant Vector Database**:
   ```bash
   docker compose up -d
   ```

2. **Cấu hình biến môi trường**:
   Sao chép `.env.example` thành `.env` và điền thông tin:
   ```env
   RAG_JWT_ISSUER=CmsEdu.Api
   RAG_JWT_AUDIENCE=CmsEdu.Web
   RAG_JWT_SECRET=your_jwt_secret_at_least_32_bytes_long
   RAG_GEMINI_API_KEY=your_gemini_api_key
   ```
   > **Lưu ý:** `RAG_JWT_ISSUER`, `RAG_JWT_AUDIENCE` và `RAG_JWT_SECRET` phải trùng khớp với cấu hình JWT của Core API Backend.

3. **Cài đặt thư viện**:
   ```bash
   pip install -e .
   ```

4. **Khởi chạy API Server**:
   ```bash
   uvicorn main:app --app-dir src --host 0.0.0.0 --port 8000 --reload
   ```

### Kiểm thử & Benchmark
- Chạy unit test: `pytest`
- Các script đánh giá trong `scripts/`:
  - `scripts/evaluate.py`: Đánh giá Ragas trên 109 câu Ground Truth (`data/benchmark/ground_truth.json`).
  - `scripts/ablation_study.py`: Thực nghiệm đối chứng 3 cấu hình (`Dense`, `Hybrid`, `Hybrid + Reranker`).
  - `scripts/benchmark_semantic_cache.py`: Đo độ trễ Hit/Miss và kiểm thử câu hỏi đổi số của Semantic Cache.
