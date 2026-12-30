# Interface Contract: Công cụ CLI `tools/i18n/`

**Branch**: `001-vi-translation` | **Date**: 2026-12-30 | **Spec**: [../spec.md](../spec.md)

Toàn bộ công cụ trong `tools/i18n/` chỉ sử dụng thư viện chuẩn Python 3 (`>= 3.9`), không yêu cầu cài đặt gói ngoài. Tất cả lệnh sử dụng mã thoát chuẩn:
- `0`: thành công / đạt toàn bộ điều kiện.
- `1`: lỗi kiểm định / vi phạm bất biến (code cell thay đổi, lỗi NFC, calque, anchor thiếu...).
- `2`: tham số dòng lệnh sai hoặc thiếu file đầu vào.

---

## 1. `tools/i18n/init_manifest.py`

Quét repository tại `base_ref` và tạo `tools/i18n/manifest.json` tuân thủ [manifest-schema.json](manifest-schema.json).

- **Synopsis**:
  ```bash
  python3 tools/i18n/init_manifest.py [--base-ref main] [--out tools/i18n/manifest.json] [--glossary tools/i18n/glossary.json]
  ```
- **Behavior**:
  - Phân loại đúng 63 file `canonical` (gán `wave` `1..6`) và 9 file `mirror` (`docs/00..08`).
  - Tính `source_sha256` và `code_cells_sha256` (trên toàn bộ `code` cell gồm `source`, `outputs`, `execution_count`, `metadata`) từ `git show <base-ref>:<path>`.
  - Đặt `chunk_size = 25` cho notebook có `md_cells > 25`.
- **Stdout**: Tóm tắt số lượng file từng wave và đường dẫn manifest đã ghi.

---

## 2. `tools/i18n/extract_nb_md.py`

Trích xuất riêng các cell `cell_type == "markdown"` từ một notebook `.ipynb` ra các file JSON chunk trong `.translation_work/` để dịch an toàn.

- **Synopsis**:
  ```bash
  python3 tools/i18n/extract_nb_md.py <notebook.ipynb> --out-dir <dir> [--max-cells 25]
  ```
- **Behavior**:
  - Không sửa file `<notebook.ipynb>`.
  - Tách danh sách Markdown cell thành `chunk_01.json`, `chunk_02.json`, ... tuân thủ cấu trúc `NotebookChunkPayload` trong [../data-model.md](../data-model.md).
  - Tính sẵn `expected_anchors` (slug tiếng Anh của từng heading `#`–`####`), `code_fence_count` và `latex_expr_count`.
- **Stdout**: Đường dẫn từng file chunk đã tạo và tổng số cell Markdown đã trích xuất.

---

## 3. `tools/i18n/apply_nb_md.py`

Chèn ngược các Markdown cell đã dịch từ thư mục chunk vào notebook `.ipynb` gốc theo cơ chế ghi nguyên tử (atomic write).

- **Synopsis**:
  ```bash
  python3 tools/i18n/apply_nb_md.py <notebook.ipynb> --chunks-dir <dir> [--base-ref main]
  ```
- **Behavior**:
  - Từ chối chạy (`exit 1`) nếu còn bất kỳ `ChunkCell.translated_md` nào là `null` hoặc sai `cell_index`.
  - Chuẩn hoá Unicode `NFC` cho mọi dòng Markdown trước khi ghi lại mảng `cell["source"]`.
  - Bảo toàn định dạng kết thúc dòng `\n` của JSON Jupyter và giữ nguyên từng đối tượng `code` cell, `outputs`, `execution_count`, `metadata`, `nbformat`.
  - Tính lại `code_cells_sha256` sau khi ghép và đối chiếu với `base_ref`; chỉ ghi đè atomically (temp file + `os.replace`) khi khớp 100%.
- **Stdout**: Số lượng Markdown cell đã cập nhật và xác nhận SHA-256 code cell không đổi.

---

## 4. `tools/i18n/validate_vi_repo.py`

Chạy cổng kiểm định chất lượng tự động 4 lớp trên từng file, từng wave hoặc toàn bộ repository.

- **Synopsis**:
  ```bash
  python3 tools/i18n/validate_vi_repo.py (--file <path> | --wave <1..6> | --all) \
      [--base-ref main] [--glossary tools/i18n/glossary.json] \
      [--manifest tools/i18n/manifest.json] [--update-manifest] [--json]
  ```
- **4 Validation Layers**:
  1. **Code & JSON Invariance**: Với `.ipynb`, xác thực JSON nbformat v4, cùng số lượng/thứ tự `cell_type`, cùng SHA-256 của mọi `code` cell (`source`, `outputs`, `execution_count`, `metadata`) so với `<base-ref>`. Với `mkdocs.yml`, xác thực cấu trúc YAML hợp lệ và giữ nguyên mọi đường dẫn file/URL/plugin.
  2. **Structural Invariants (`tech-doc-translate-vi`)**: Gọi `/home/tranhuong/.gemini/config/skills/tech-doc-translate-vi/scripts/validate_translation.py` với `--glossary tools/i18n/glossary.json` và `--note-prefixes "**Note:**,**Lưu ý:"` (hoặc tạm thời xuất Markdown cell nối tiếp cho `.ipynb`).
  3. **Vietnamese Engineering Copy (`vietnamese-tech-writing`)**: Gọi `/home/tranhuong/.gemini/config/skills/vietnamese-tech-writing/scripts/validate_copy.py --register <register> --json`; fail nếu có bất kỳ lỗi blocking nào (`NFC001`, `CAL001` severity `error`, `PRO001`/`PRO002`, `TONE001`, `DIA001`, `ENG001`). Cảnh báo (`warning`, ví dụ `LAW001` ở văn cảnh sư phạm) được ghi nhận trong báo cáo nhưng không chặn `exit 0`.
  4. **LaTeX & Anchor Check**: Kiểm tra cân bằng dấu `$`/`$$`, bảo toàn URL ảnh/Colab badge và xác nhận toàn bộ 147 liên kết `#fragment` có anchor đích hợp lệ.
- **Output**: Bảng tóm tắt trên stdout (hoặc `ValidationReport` JSON khi bật `--json`). Nếu bật `--update-manifest`, cập nhật `status`, `last_validated_at` và `validator_summary` trong `manifest.json`.

---

## 5. `tools/i18n/sync_docs.py`

Đồng bộ cơ học 9 file mirror trong `docs/` (`docs/00_pytorch_fundamentals.ipynb`..`docs/08_pytorch_paper_replicating.ipynb`, gồm `docs/05_pytorch_going_modular.md`) từ file canonical ở root, khớp với `.github/workflows/make_docs.yml`.

- **Synopsis**:
  ```bash
  python3 tools/i18n/sync_docs.py [--check] [--manifest tools/i18n/manifest.json]
  ```
- **Behavior**:
  - Chế độ mặc định: chỉ sao chép khi file canonical đã đạt `validated` trong `manifest.json`, sau đó đánh dấu file mirror tương ứng là `synced`.
  - Chế độ `--check`: không ghi file; trả về `exit 1` nếu có bất kỳ file mirror nào lệch SHA-256 so với file canonical.
- **Stdout**: Danh sách từng cặp `canonical → mirror` đã đồng bộ hoặc phát hiện sai lệch.
