# Feature Specification: Chuyển ngữ toàn bộ repository `pytorch-deep-learning` sang tiếng Việt

**Feature Branch**: `001-vi-translation`
**Created**: 2026-12-30
**Status**: Draft (Planning Input)
**Input**: Chuyển ngữ toàn bộ nội dung `pytorch-deep-learning` sang tiếng Việt bằng hai skill `tech-doc-translate-vi` và `vietnamese-tech-writing`, giữ nguyên 100% code block và code cell, khởi tạo Spec Kit và dịch in-place trên nhánh `001-vi-translation`.

## User Scenarios & Testing *(mandatory)*

### User Story 1 — Học nội dung cốt lõi PyTorch bằng tiếng Việt tự nhiên (Priority: P1)

Người đọc cần học toàn bộ giáo trình chính `00`–`09` và các tài liệu phụ trợ trên trang `learnpytorch.io` bằng tiếng Việt tự nhiên, chuẩn xác về thuật ngữ Deep Learning/PyTorch, đồng thời vẫn chạy được toàn bộ code gốc không bị chỉnh sửa.

**Why this priority**: Đây là phần kiến thức cốt lõi (~92.5K từ), tạo ra giá trị học tập lớn nhất cho người dùng.

**Independent Test**: Mở bất kỳ notebook nào trong `00_pytorch_fundamentals.ipynb`..`09_pytorch_model_deployment.ipynb`, `05_pytorch_going_modular.md` và `extras/pytorch_2_intro.ipynb`; kiểm tra phần Markdown hiển thị tiếng Việt tự nhiên, giữ nguyên code cell/output và vượt qua `validate_vi_repo.py`.

**Acceptance Scenarios**:

1. **Given** nhánh `001-vi-translation` chứa bản dịch Wave 1–3, **When** so sánh mọi `code` cell với nhánh `main`, **Then** 100% `source`, `outputs`, `execution_count` và `metadata` trùng khớp SHA-256.
2. **Given** người đọc bấm vào bất kỳ liên kết `#fragment` xuyên chương nào trong số 147 liên kết hiện có, **When** mở trên GitHub hoặc MkDocs, **Then** trình duyệt cuộn đúng tới thẻ `<a id="..."></a>` gốc.

---

### User Story 2 — Thực hành bài tập, xem lời giải và module hoá bằng tiếng Việt (Priority: P2)

Người học cần đọc đề bài trong `extras/exercises/`, đối chiếu đáp án trong `extras/solutions/` và theo dõi hướng dẫn `going_modular/` hoàn toàn bằng tiếng Việt nhất quán thuật ngữ với các chương chính.

**Why this priority**: Giúp người học hoàn thành trọn vẹn chu trình học-thực hành-chuyển đổi sang script Python.

**Independent Test**: Kiểm tra toàn bộ 22 file trong `extras/exercises/` và `extras/solutions/` cùng 4 file trong `going_modular/` vượt qua `validate_vi_repo.py` với `0` lỗi blocking.

**Acceptance Scenarios**:

1. **Given** một notebook bài tập hoặc lời giải đã dịch, **When** chạy kiểm tra bất biến code và `validate_translation.py`, **Then** mọi code cell giữ nguyên và không còn calque bị cấm.

---

### User Story 3 — Đọc `video_notebooks/` và tài liệu tiện ích phụ trợ bằng tiếng Việt (Priority: P3)

Người học cần truy cập nốt các notebook bám theo video (`video_notebooks/`), các README phụ và notebook profiling/tiện ích (`extras/00_pytorch_fundamentals.md`, `extras/04_custom_data_creation.ipynb`, `extras/resize_images.ipynb`, `extras/pytorch_2_results/README.md`, `demos/README.md`, `docs/08_pytorch_profiling.ipynb`, `docs/10_pytorch_profiling.ipynb`) bằng tiếng Việt để không còn nội dung tiếng Anh lẫn lộn trong repository.

**Why this priority**: Hoàn thiện yêu cầu chuyển ngữ 100% nội dung trong repository.

**Independent Test**: Quét toàn bộ 63 file canonical; xác nhận `manifest.json` đánh dấu `validated` hoặc `synced` cho 100% file.

---

### User Story 4 — Đồng bộ site MkDocs và kiểm định tự động toàn repo (Priority: P4)

Hệ thống tài liệu cần có menu điều hướng `mkdocs.yml` tiếng Việt và 9 bản mirror trong `docs/` (`docs/00..08`) khớp tuyệt đối với file gốc canonical để không còn bản tiếng Anh cũ.

**Why this priority**: Ngăn ngừa sai lệch giữa file ở root và thư mục `docs/` khi dựng site hoặc đọc trực tiếp trên GitHub.

**Independent Test**: Chạy `python3 tools/i18n/sync_docs.py --check` và `python3 tools/i18n/validate_vi_repo.py --all`; cả hai lệnh trả về mã thoát `0`.

---

### Edge Cases

- **Notebook dung lượng lớn chứa ảnh base64** (ví dụ `04_pytorch_custom_datasets.ipynb` ~2,74 MB, `08_pytorch_paper_replicating.ipynb` ~1,68 MB): Pipeline trích xuất chỉ đọc Markdown cell, giữ nguyên toàn bộ cell JSON và output base64.
- **Biểu thức toán học LaTeX** (115 biểu thức `$...$` / `$$...$$` trong các notebook cốt lõi): Giữ nguyên nguyên vẹn ký hiệu toán và đảm bảo số lượng/cặp dấu phân cách khớp nguồn.
- **Liên kết tham chiếu nội bộ và neo tiêu đề** (147 liên kết `#fragment`): Không sửa URL đích; chèn `<a id="original-english-slug"></a>` phía trên mọi tiêu đề được dịch.
- **Dữ liệu số và phiên bản trong văn xuôi kỹ thuật**: Đặt hyperparameter/giá trị code trong backticks (`` `0.001` ``, `` `lr=0.01` ``) để tránh xung đột với quy tắc dấu thập phân Việt Nam; dùng định dạng Việt Nam (`60.000 ảnh`, `99,5%`) trong câu tường thuật số lượng/phần trăm.
- **Bản sao lỗi thời trong `docs/`**: Khác với `docs/index.md` và 2 file profiling chỉ tồn tại trong `docs/`, 9 file `docs/00..08` được đồng bộ cơ học từ bản dịch gốc ở root thay vì dịch riêng lẻ.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Hệ thống chuyển ngữ phải bao phủ toàn bộ **63 file canonical** (49 `.ipynb`, 13 `.md`, 1 `mkdocs.yml`) và đồng bộ **9 file mirror** trong `docs/` (tổng cộng 72 file nội dung và cấu hình).
- **FR-002**: Toàn bộ **1.944 code cell** trong 49 notebook canonical (và **428 code cell** trong 8 notebook mirror `docs/00..08`) phải giữ nguyên SHA-256 của `source`, `outputs`, `execution_count` và `metadata` so với nhánh `main`.
- **FR-003**: Toàn bộ fenced code block (info string + nội dung), inline code span (`` `...` ``), biểu thức LaTeX (`$...$` / `$$...$$`), URL và thẻ HTML cấu trúc phải giữ nguyên không bị biến dạng.
- **FR-004**: Chỉ dịch nhãn hiển thị cho người dùng trong `mkdocs.yml` (`site_name`, `site_description`, nhãn `nav`, `toggle.name`); giữ nguyên tên file, plugin, URL và cấu trúc YAML.
- **FR-005**: Mọi file phải áp dụng chính sách thuật ngữ 3 tầng được khoá trong `tools/i18n/glossary.json` trước khi chạy Wave 1.
- **FR-006**: Nội dung giáo trình phải sử dụng register `eng-readme`; tài liệu đặc tả/công cụ (`specs/`, `tools/i18n/`) phải sử dụng register `eng-impersonal`.
- **FR-007**: Mọi file sau khi ghi phải đạt chuẩn Unicode NFC dựng sẵn và thống nhất dấu thanh **kiểu mới** (`hoà`, `thuỷ`, `xoá`, `huỷ`).
- **FR-008**: Mọi tiêu đề Markdown được dịch phải bảo toàn khả năng trỏ `#fragment` bằng thẻ `<a id="original-english-slug"></a>` ngay phía trên tiêu đề nếu chưa có anchor tương ứng.
- **FR-009**: Toàn bộ callout blockquote đậm (`> **Note:**`, `> **Resource:**`, `> **Question:**`, `> **Answer:**`, `> **Exercise:**`, `> **Extra-curriculum:**`) phải được ánh xạ nhất quán theo `glossary.json`.
- **FR-010**: Pipeline phải duy trì `tools/i18n/manifest.json` để theo dõi trạng thái từng file (`pending` → `extracted` → `translated` → `validated` → `synced`) và hỗ trợ tiếp tục (resume) theo từng wave.
- **FR-011**: Công cụ trích xuất/ghép notebook (`extract_nb_md.py` / `apply_nb_md.py`) phải chia nhỏ notebook trên 25 Markdown cell thành chunk `<= 25` cell và kiểm tra lại SHA-256 code cell trước khi ghi file nguyên tử.
- **FR-012**: Cổng kiểm tra tự động `validate_vi_repo.py` phải kết hợp cả `tech-doc-translate-vi/scripts/validate_translation.py` và `vietnamese-tech-writing/scripts/validate_copy.py`, chỉ dựa vào thư viện chuẩn Python 3.

### Key Entities

- **Glossary (`tools/i18n/glossary.json`)**: Kho thuật ngữ 3 tầng khoá chung cho toàn repo và danh sách calque bị cấm (`forbidden_calques`).
- **TranslationManifest (`tools/i18n/manifest.json`)**: Danh mục 63 file canonical và 9 file mirror kèm thống kê, hash baseline từ `main`, wave và trạng thái xác thực.
- **NotebookChunkPayload (`.translation_work/<slug>/chunk_XX.json`)**: Dữ liệu trung gian tách riêng Markdown cell của notebook thành các cụm `<= 25` cell.
- **ValidationReport**: Kết quả kiểm định JSON hợp nhất từ 4 lớp kiểm tra (code invariance, structural invariants, Vietnamese copy rules, LaTeX/anchor).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 63/63 file canonical được chuyển ngữ hoàn chỉnh sang tiếng Việt và 9/9 file mirror trong `docs/` khớp SHA-256 với file canonical tương ứng.
- **SC-002**: 0/2.372 code cell (1.944 canonical + 428 mirror) bị thay đổi `source`, `outputs`, `execution_count` hoặc `metadata` so với `main`.
- **SC-003**: 100% file `.ipynb` phân tích cú pháp JSON hợp lệ đúng chuẩn nbformat v4.
- **SC-004**: 100% file đạt chuẩn Unicode NFC và thống nhất kiểu dấu thanh kiểu mới (`0` lỗi `NFC001`, `0` lỗi `TONE001`).
- **SC-005**: `validate_vi_repo.py --all` trả về mã thoát `0` với `0` lỗi blocking trên cả `validate_translation.py` và `validate_copy.py`.
- **SC-006**: 100% của 147 liên kết `#fragment` nội bộ/xuyên chương có anchor đích hợp lệ.
