# Phase 1 Data Model: Pipeline chuyển ngữ `pytorch-deep-learning` (EN → VI)

**Branch**: `001-vi-translation` | **Date**: 2026-12-30 | **Spec**: [spec.md](spec.md)

Tài liệu mô tả 4 thực thể dữ liệu điều phối toàn bộ quá trình chuyển ngữ, đối chiếu thuật ngữ và kiểm định chất lượng. Schema JSON chuẩn nằm tại [contracts/](contracts/).

---

## 1. Entity: `Glossary` & `GlossaryTerm` (`tools/i18n/glossary.json`)

Kho thuật ngữ dùng chung cho toàn repository, tương thích trực tiếp với hàm `load_calques()` của `tech-doc-translate-vi/scripts/validate_translation.py`. Schema chính thức: [contracts/glossary-schema.json](contracts/glossary-schema.json). Dữ liệu khởi tạo mẫu: [contracts/glossary-seed.json](contracts/glossary-seed.json).

### Fields — `Glossary`

| Field | Type | Required | Constraints / Description |
|---|---|---|---|
| `version` | `string` | Yes | Phiên bản SemVer của bảng thuật ngữ (ví dụ `"1.0.0"`). |
| `language_pair` | `string` | Yes | Cố định `"en->vi-VN"`. |
| `tone_style` | `string` | Yes | Cố định `"kieu_moi"` (`hoà`, `thuỷ`, `xoá`, `huỷ`). |
| `unicode_normalization` | `string` | Yes | Cố định `"NFC"`. |
| `callouts` | `object` | Yes | Ánh xạ nhãn blockquote đậm EN → VI (`Note` → `Lưu ý`, `Resource` → `Tài nguyên`, ...). |
| `terms` | `GlossaryTerm[]` | Yes | Danh sách các mục thuật ngữ duy nhất theo trường `en`. |

### Fields — `GlossaryTerm`

| Field | Type | Required | Constraints / Description |
|---|---|---|---|
| `en` | `string` | Yes | Thuật ngữ tiếng Anh gốc (duy nhất không phân biệt hoa thường). |
| `vi_preferred` | `string` | Yes | Dạng ưu tiên khi viết trong văn xuôi tiếng Việt (có thể giữ nguyên tiếng Anh đối với Tier 1). |
| `tier` | `integer` | Yes | Thuộc tập `{1, 2, 3}` theo chính sách thuật ngữ 3 tầng. |
| `category` | `string` | Yes | Nhóm lĩnh vực: `pytorch-api`, `dl-core`, `cv`, `training`, `deployment`, `swe`, `pedagogy`. |
| `gloss_on_first_use` | `boolean` | Yes | `true` nếu cần chú thích `(*English*)` ở lần xuất hiện chính đầu tiên trong chương. |
| `forbidden_calques` | `string[]` | Yes | Danh sách cụm dịch thô bị `validate_translation.py` chặn (có thể là mảng rỗng). |
| `notes` | `string` | No | Hướng dẫn ngữ cảnh sử dụng hoặc ví dụ ngắn. |

### Validation Rules

- Mọi giá trị `vi_preferred` phải ở dạng Unicode NFC.
- Không cho phép phần tử trong `forbidden_calques` trùng khớp chính xác với `vi_preferred`.
- Các mục thuộc `tier == 1` thường đặt `vi_preferred == en` trừ trường hợp có quy tắc viết hoa đặc thù.

---

## 2. Entity: `TranslationManifest` & `FileEntry` (`tools/i18n/manifest.json`)

Danh mục theo dõi trạng thái của toàn bộ **63 file canonical** và **9 file mirror** trong `docs/` (tổng 72 file). Schema chính thức: [contracts/manifest-schema.json](contracts/manifest-schema.json).

### Fields — `TranslationManifest`

| Field | Type | Required | Constraints / Description |
|---|---|---|---|
| `schema_version` | `string` | Yes | Cố định `"1.0.0"`. |
| `base_ref` | `string` | Yes | Nhánh gốc tiếng Anh dùng làm mốc đối chiếu (mặc định `"main"`). |
| `generated_at` | `string` | Yes | Dấu thời gian ISO 8601 UTC khi khởi tạo/cập nhật manifest. |
| `glossary_path` | `string` | Yes | Đường dẫn tương đối tới bảng thuật ngữ (`"tools/i18n/glossary.json"`). |
| `files` | `FileEntry[]` | Yes | Danh sách 72 mục file duy nhất theo `path`. |

### Fields — `FileEntry`

| Field | Type | Required | Constraints / Description |
|---|---|---|---|
| `path` | `string` | Yes | Đường dẫn tương đối chuẩn POSIX từ repo root (duy nhất). |
| `file_type` | `string` | Yes | Enum: `"ipynb"`, `"md"`, `"yaml"`. |
| `role` | `string` | Yes | Enum: `"canonical"`, `"mirror"`. |
| `mirror_of` | `string \| null` | Yes | Nếu `role == "mirror"`, trỏ tới `path` của file canonical; ngược lại `null`. |
| `wave` | `integer` | Yes | Giá trị `1..6` theo thứ tự triển khai wave. |
| `register` | `string` | Yes | Enum: `"eng-readme"`, `"eng-impersonal"`. |
| `md_cells` | `integer` | Yes | Số lượng Markdown cell (`0` đối với `.md` / `.yaml`). |
| `code_cells` | `integer` | Yes | Số lượng code cell bị khoá cứng (`0` đối với `.md` / `.yaml`). |
| `word_count` | `integer` | Yes | Số từ tiếng Anh xấp xỉ của phần văn xuôi cần dịch. |
| `chunk_size` | `integer \| null` | Yes | Số cell tối đa mỗi chunk (mặc định `25` đối với notebook có `md_cells > 25`, ngược lại `null`). |
| `source_sha256` | `string` | Yes | SHA-256 hex (64 ký tự) của file gốc tại `base_ref`. |
| `code_cells_sha256` | `string \| null` | Yes | SHA-256 tổng hợp trên chuỗi hash của mọi code cell (`source`, `outputs`, `execution_count`, `metadata`); `null` nếu không phải `.ipynb`. |
| `status` | `string` | Yes | Enum: `"pending"`, `"extracted"`, `"translated"`, `"validated"`, `"synced"`. |
| `last_validated_at` | `string \| null` | Yes | Dấu thời gian ISO 8601 UTC của lần kiểm định thành công gần nhất. |
| `validator_summary` | `object \| null` | Yes | Tóm tắt số lỗi/cảnh báo (`errors`, `warnings`, `code_invariance_ok`). |

### State Transitions (`FileEntry.status`)

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> extracted: extract_nb_md.py (ipynb)
    pending --> translated: dịch trực tiếp (md / yaml)
    extracted --> translated: apply_nb_md.py
    translated --> validated: validate_vi_repo.py exit 0
    translated --> pending: rollback / lỗi không phục hồi
    validated --> synced: sync_docs.py (mirror docs/00..08)
    validated --> translated: cập nhật chỉnh sửa bản dịch
```

- File `canonical` hoàn thành ở trạng thái `validated`.
- File `mirror` (`docs/00..08`) chuyển sang `synced` khi khớp SHA-256 với file canonical tương ứng đã đạt `validated`.

---

## 3. Entity: `NotebookChunkPayload` (`.translation_work/<slug>/chunk_XX.json`)

File trung gian tạm thời (gitignored) tách riêng Markdown cell của một `.ipynb` để dịch theo lô nhỏ mà không đụng tới JSON code cell hoặc output base64.

### Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `source_path` | `string` | Yes | Đường dẫn tương đối của notebook gốc. |
| `chunk_index` | `integer` | Yes | Thứ tự chunk bắt đầu từ `1`. |
| `total_chunks` | `integer` | Yes | Tổng số chunk của notebook. |
| `cells` | `ChunkCell[]` | Yes | Danh sách `<= 25` Markdown cell thuộc chunk. |

### Fields — `ChunkCell`

| Field | Type | Required | Description |
|---|---|---|---|
| `cell_index` | `integer` | Yes | Chỉ số cell gốc trong mảng `notebook["cells"]` (`0`-indexed). |
| `source_md` | `string` | Yes | Nội dung Markdown gốc tiếng Anh nối từ mảng `cell["source"]`. |
| `translated_md` | `string \| null` | Yes | Bản dịch tiếng Việt đã chuẩn hoá NFC (điền khi dịch; `null` khi mới trích xuất). |
| `expected_anchors` | `string[]` | Yes | Danh sách slug tiếng Anh của các tiêu đề cần bảo toàn `<a id="..."></a>`. |
| `code_fence_count` | `integer` | Yes | Số lượng fenced code block bên trong Markdown cell này. |
| `latex_expr_count` | `integer` | Yes | Số lượng biểu thức `$...$` / `$$...$$` cần bảo toàn. |

### Validation Rules

- Khi chạy `apply_nb_md.py`, mọi `ChunkCell.translated_md` phải khác `null` và không rỗng (trừ khi `source_md` vốn rỗng/chỉ có khoảng trắng).
- `cell_index` phải khớp chính xác cell có `cell_type == "markdown"` trong notebook gốc.

---

## 4. Entity: `ValidationReport`

Cấu trúc JSON đầu ra khi chạy `validate_vi_repo.py --json`.

### Fields

| Field | Type | Description |
|---|---|---|
| `generated_at` | `string` | Dấu thời gian ISO 8601 UTC. |
| `base_ref` | `string` | Nhánh đối chiếu (mặc định `"main"`). |
| `total_files` | `integer` | Tổng số file được kiểm tra. |
| `passed_files` | `integer` | Số file đạt tất cả 4 lớp kiểm tra. |
| `failed_files` | `integer` | Số file có ít nhất 1 lỗi blocking. |
| `results` | `FileValidationResult[]` | Mảng kết quả chi tiết từng file (`path`, `status`, `code_invariance`, `validate_translation`, `validate_copy`, `latex_check`, `anchor_check`). |

---

## Entity Relationships

- Một `TranslationManifest` tham chiếu một `Glossary` duy nhất qua `glossary_path`.
- Một `TranslationManifest` chứa nhiều `FileEntry` (`63 canonical + 9 mirror`).
- Một `FileEntry` dạng `mirror` liên kết `1-1` về một `FileEntry` dạng `canonical` thông qua `mirror_of`.
- Một `FileEntry` dạng `ipynb` sinh ra `1..N` `NotebookChunkPayload` trong `.translation_work/` trong giai đoạn dịch.
- Mỗi lượt chạy `validate_vi_repo.py` sinh ra một `ValidationReport` và có thể cập nhật trường `status`, `last_validated_at`, `validator_summary` của `FileEntry` tương ứng.
