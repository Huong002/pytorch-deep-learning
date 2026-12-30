# Phase 0 Research: Chuyển ngữ toàn bộ `pytorch-deep-learning` sang tiếng Việt

**Branch**: `001-vi-translation` | **Date**: 2026-12-30 | **Spec**: [spec.md](spec.md)

Tài liệu này tổng hợp các quyết định kỹ thuật giải quyết toàn bộ điểm cần xác định cho kế hoạch chuyển ngữ toàn repo sang tiếng Việt, kết hợp hai skill `tech-doc-translate-vi` và `vietnamese-tech-writing`.

---

## 1. Kiến trúc round-trip an toàn cho Jupyter Notebook (Extract → Translate → Apply)

- **Decision**: Không chỉnh sửa trực tiếp các file `.ipynb` dung lượng lớn (tối đa ~2,74 MB do nhúng ảnh matplotlib base64, ví dụ `04_pytorch_custom_datasets.ipynb`). Xây dựng cặp công cụ Python 3 stdlib `tools/i18n/extract_nb_md.py` và `tools/i18n/apply_nb_md.py` chỉ trích xuất các cell có `cell_type == "markdown"` ra các file JSON chunk trong `.translation_work/` (tối đa 25 Markdown cell mỗi chunk đối với các notebook lớn như `08_pytorch_paper_replicating.ipynb` [119 cell] và `09_pytorch_model_deployment.ipynb` [130 cell]), sau đó chèn ngược bản dịch vào đối tượng JSON gốc.
- **Rationale**: Loại bỏ hoàn toàn rủi ro hỏng JSON, mất dữ liệu output base64 hoặc sửa nhầm code cell; giảm trên 85% lượng token khi dịch các notebook nặng ảnh.
- **Alternatives considered**:
  - Chỉnh sửa `.ipynb` trực tiếp bằng editor/LLM: rủi ro cao làm vỡ cấu trúc JSON hoặc cắt cụt base64 output.
  - Chuyển đổi qua `jupytext`: có thể làm mất/thay đổi `outputs`, `execution_count` và `metadata` của cell gốc.

## 2. Tích hợp ngôn ngữ học từ hai skill (`tech-doc-translate-vi` + `vietnamese-tech-writing`)

- **Decision**: Kết hợp khung thuật ngữ 3 tầng và kiểm tra bất biến cấu trúc của `tech-doc-translate-vi` với hệ thống register, chuẩn Unicode NFC, kiểu dấu thanh **kiểu mới** (`hoà`, `thuỷ`, `xoá`, `huỷ`) và bộ kiểm định calque của `vietnamese-tech-writing`.
  - **Khoá thuật ngữ ML/PyTorch trước Wave 1**: Lưu tại `tools/i18n/glossary.json` (tương thích trực tiếp với `load_calques()` của `validate_translation.py`).
  - **Định dạng số trong văn xuôi kỹ thuật**: Giữ nguyên số thuộc code/hyperparameter/phiên bản trong backticks hoặc LaTeX (`` `0.001` ``, `` `lr=0.01` ``, `PyTorch 2.0`, `$10^{-3}$`) để tránh báo lỗi giả ở `NUM001`/`NUM003`; sử dụng định dạng tiếng Việt (`60.000 ảnh`, `99,5%`) trong câu tường thuật số lượng và phần trăm.
  - **Quy tắc so sánh hơn/nhất (`LAW001`)**: `validate_copy.py` kế thừa quy tắc Luật Quảng cáo nên các cụm sư phạm như "tốt nhất" hoặc "tốt thứ hai" có thể phát sinh cảnh báo `LAW001` (không phải lỗi nếu không bật `--strict`). Cổng kiểm định chặn theo **0 lỗi blocking** (`NFC001`, `CAL001` mức error, `PRO001`/`PRO002`, `TONE001`, `DIA001`, `ENG001`) và rà soát thủ công các cảnh báo `warning`.
- **Rationale**: Đảm bảo bản dịch đọc tự nhiên như kỹ sư Việt Nam giàu kinh nghiệm viết tài liệu ML, không bị dịch máy hay quá thuần Việt gây khó hiểu, đồng thời tận dụng trọn vẹn bộ linter sẵn có.
- **Alternatives considered**:
  - Chỉ dùng một skill riêng lẻ: thiếu quy tắc bảo toàn cấu trúc sách/code (`vietnamese-tech-writing`) hoặc thiếu lint register/NFC/calque chuyên sâu (`tech-doc-translate-vi`).
  - Bật `--strict` toàn cục: tạo quá nhiều cảnh báo giả từ `LAW001` trong văn cảnh giáo dục.

## 3. Xử lý Markdown, toán học LaTeX, callout và anchor trên MkDocs Material + `mkdocs-jupyter`

- **Decision**:
  - **LaTeX**: Giữ nguyên 100% cả 115 biểu thức toán (`$...$` và `$$...$$`) trong các notebook cốt lõi; kiểm tra cân bằng dấu phân cách sau khi dịch.
  - **HTML & media**: Giữ nguyên toàn bộ thẻ cấu trúc (`<a>`, `<img>`, `<details>`, `<summary>`, `<div>`, `<br>`), đường dẫn ảnh raw GitHub và badge Google Colab; chỉ dịch văn bản hiển thị bên trong `<summary>` và thuộc tính `alt="..."` của ảnh minh hoạ.
  - **Callout blockquote**: Không giống `mdbook-trpl-note` (yêu cầu cứng `> Note: `), repository này dùng MkDocs Material (`mkdocs.yml`) và cú pháp in đậm `> **Note:**`, `> **Resource:**`, `> **Question:**`, `> **Answer:**`, `> **Exercise:**`, `> **Extra-curriculum:**`. Việt hoá nhất quán thành `> **Lưu ý:**`, `> **Tài nguyên:**`, `> **Câu hỏi:**`, `> **Trả lời:**`, `> **Bài tập:**`, `> **Đọc thêm:**` và truyền `--note-prefixes "**Note:**,**Lưu ý:**"` khi chạy `validate_translation.py`.
  - **Heading anchor & 147 liên kết `#fragment`**: Chèn thẻ `<a id="original-english-slug"></a>` ngay phía trên mọi tiêu đề (`#`–`####`) được dịch nếu chưa có anchor tương ứng để bảo toàn 100% liên kết xuyên chương trên GitHub và MkDocs.
- **Rationale**: Phù hợp với toolchain thực tế của repository (MkDocs Material + `mkdocs-jupyter` + GitHub rendering) và không làm gãy bất kỳ liên kết nội bộ nào.
- **Alternatives considered**:
  - Giữ nguyên toàn bộ heading tiếng Anh: đảm bảo anchor nhưng không đạt mục tiêu chuyển ngữ toàn bộ nội dung đọc.
  - Sửa cả 147 URL `#fragment` sang slug tiếng Việt: dễ sai khác giữa slugifier của GitHub, MkDocs và `python-markdown` có dấu tiếng Việt.

## 4. Nguồn chuẩn canonical và đồng bộ bản sao `docs/`

- **Decision**: Xác minh từ `.github/workflows/make_docs.yml` rằng 9 file `docs/00_pytorch_fundamentals.ipynb`..`docs/08_pytorch_paper_replicating.ipynb` (gồm `docs/05_pytorch_going_modular.md`) là bản sao lỗi thời bị ghi đè khi build bằng `cp *.ipynb docs/` và `cp 05_pytorch_going_modular.md docs/`. Do đó:
  - Dịch đúng **63 file canonical** (bao gồm 3 file chỉ tồn tại trong `docs/`: `docs/index.md`, `docs/08_pytorch_profiling.ipynb`, `docs/10_pytorch_profiling.ipynb`).
  - Dùng `tools/i18n/sync_docs.py` để sao chép cơ học 9 file bản dịch canonical ở root sang `docs/` (và hỗ trợ `--check` để phát hiện lệch hash).
- **Rationale**: Tránh dịch trùng lặp 63.525 từ, loại bỏ nguy cơ lệch nội dung giữa bản ở root và bản trong `docs/`.
- **Alternatives considered**:
  - Dịch riêng cả 9 file trong `docs/`: lãng phí gấp đôi công sức và gây xung đột thuật ngữ.
  - Xoá `docs/00..08`: làm thay đổi bố cục repo gốc khi chưa có yêu cầu xoá file từ người dùng.

## 5. Cổng kiểm định tự động 4 lớp (Dual Automated QA Gate)

- **Decision**: Xây dựng `tools/i18n/validate_vi_repo.py` (chỉ dùng thư viện chuẩn Python 3) đối chiếu từng file đã dịch với `git show main:<path>` qua 4 lớp:
  1. **Notebook/JSON & Code Invariance**: Xác thực JSON nbformat v4; kiểm tra số lượng và thứ tự `cell_type`; so khớp SHA-256 của `source`, `outputs`, `execution_count` và `metadata` trên mọi code cell.
  2. **Structural Invariants (`tech-doc-translate-vi`)**: Gọi `tech-doc-translate-vi/scripts/validate_translation.py` kèm `--glossary tools/i18n/glossary.json` trên file `.md` (hoặc Markdown cell đã trích xuất của `.ipynb`).
  3. **Vietnamese Engineering Copy (`vietnamese-tech-writing`)**: Gọi `vietnamese-tech-writing/scripts/validate_copy.py --register eng-readme --json` cho nội dung khoá học (và `--register eng-impersonal` cho `specs/`/`tools/i18n/`), yêu cầu `0` lỗi blocking.
  4. **LaTeX & Anchor Integrity**: Kiểm tra cân bằng dấu `$`/`$$`, bảo toàn URL ảnh/Colab và xác nhận mọi anchor đích của 147 liên kết `#fragment` đều tồn tại.
- **Rationale**: Đáp ứng đồng thời bất biến kỹ thuật và chất lượng ngôn ngữ tiếng Việt mà không cần cài thêm phụ thuộc ngoài.
- **Alternatives considered**:
  - Kiểm tra thủ công: không khả thi với 72 file và 2.372 code cell.
  - Dùng `nbval`/`pytest` chạy lại notebook: đòi hỏi GPU/dataset/thời gian chạy nhiều giờ và phụ thuộc môi trường bên ngoài.

## 6. Chiến lược triển khai theo 6 Wave có thể chạy song song

- **Decision**: Chia 63 file canonical thành 6 wave phụ thuộc rõ ràng, quản lý trong `tools/i18n/manifest.json`:

| Wave | Nhóm nội dung | Số file canonical | Markdown cell | Code cell (khoá cứng) | ~Từ EN |
|---|---|---:|---:|---:|---:|
| **Wave 0** | Nền tảng & tooling (`tools/i18n/`, khoá `glossary.json`, `manifest.json`, pilot 2 file) | — | — | — | — |
| **Wave 1** | Cấu hình & trang nhập môn (`mkdocs.yml`, `README.md`, `SETUP.md`, `docs/index.md`) | 4 | 0 | 0 | 6.799 |
| **Wave 2** | Giáo trình cốt lõi phần 1 (`00`–`05`) | 6 | 402 | 314 | 40.882 |
| **Wave 3** | Giáo trình cốt lõi phần 2 (`06`–`09`, chunking `08`/`09`) | 4 | 347 | 204 | 44.841 |
| **Wave 4** | Extras trên MkDocs & `going_modular/` | 8 | 172 | 149 | 16.246 |
| **Wave 5** | Bài tập & lời giải (`extras/exercises/`, `extras/solutions/`) | 22 | 266 | 483 | 12.210 |
| **Wave 6** | `video_notebooks/`, tiện ích còn lại & đồng bộ 9 mirror `docs/` | 19 (+9 mirror) | 395 | 794 | 24.152 |
| **Tổng** | **Toàn bộ repository** | **63 (+9 mirror)** | **1.582** | **1.944** | **145.130** |

- **Rationale**: Hoàn thành sớm các chương cốt lõi và trang chủ có giá trị cao nhất, đồng thời cho phép phân tán song song nhiều worker/subagent độc lập dùng chung `glossary.json` và có thể resume bất kỳ lúc nào qua `manifest.json`.
- **Alternatives considered**:
  - Dịch tuần tự từng file từ đầu đến cuối: chậm và không tận dụng được xử lý song song theo wave.
  - Dịch không chia chunk: dễ làm giảm độ nhất quán ở các notebook lớn 15K–17K từ (`08`, `09`).
