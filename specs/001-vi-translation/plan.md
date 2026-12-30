# Implementation Plan: Chuyển ngữ toàn bộ `pytorch-deep-learning` sang tiếng Việt

**Branch**: `001-vi-translation` | **Date**: 2026-12-30 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/001-vi-translation/spec.md`

## Summary

Chuyển ngữ toàn bộ nội dung tài liệu và giáo trình trong repository `pytorch-deep-learning` sang tiếng Việt (`vi-VN`) tự nhiên ở trình độ kỹ sư phần mềm/ML, kết hợp hai skill `tech-doc-translate-vi` (chính sách thuật ngữ 3 tầng + bất biến cấu trúc) và `vietnamese-tech-writing` (register, Unicode NFC, dấu thanh kiểu mới và kiểm định calque). Quá trình dịch giữ nguyên **100% code cell, output, fenced code block, inline code, biểu thức LaTeX và URL**, thực hiện in-place trên nhánh `001-vi-translation` (giữ nhánh `main` tiếng Anh làm mốc đối chiếu) qua pipeline trích xuất/ghép Markdown cell an toàn cho `.ipynb` và 6 wave kiểm định bằng cổng QA tự động 4 lớp.

## Technical Context

**Language/Version**: Python 3 (`>= 3.9`, chỉ dùng stdlib cho toàn bộ công cụ trong `tools/i18n/`); nội dung repository gồm Jupyter Notebook nbformat `4.4` (PyTorch 1.10+/2.0+), Markdown và YAML (`mkdocs.yml`).

**Primary Dependencies**: Hai bộ kiểm định sẵn có từ skill cục bộ (`tech-doc-translate-vi/scripts/validate_translation.py` và `vietnamese-tech-writing/scripts/validate_copy.py`), `git`; tuỳ chọn `mkdocs` + `mkdocs-material` + `mkdocs-jupyter` nếu dựng xem trước cục bộ.

**Storage**: Lưu trữ trực tiếp trên Git repository (`.ipynb`, `.md`, `mkdocs.yml`, `tools/i18n/glossary.json`, `tools/i18n/manifest.json`); dữ liệu chunk tạm đặt tại `.translation_work/` (gitignored).

**Testing**: Cổng kiểm định tự động 4 lớp qua `tools/i18n/validate_vi_repo.py` — (1) bất biến JSON nbformat v4 và SHA-256 của 2.372 code cell so với `main`; (2) bất biến cấu trúc và calque từ `validate_translation.py`; (3) kiểm tra NFC, dấu thanh kiểu mới, calque và register từ `validate_copy.py`; (4) kiểm tra cân bằng dấu LaTeX và tính toàn vẹn của 147 liên kết `#fragment`.

**Target Platform**: GitHub, Jupyter Notebook, Google Colab và trang tĩnh MkDocs Material (`learnpytorch.io`).

**Project Type**: Bản địa hoá sách kỹ thuật và repository giáo trình Jupyter Notebook (`EN → vi-VN`).

**Performance Goals**: Kiểm định đơn file trong vài giây; kiểm định toàn bộ 72 file hoàn tất dưới 60 giây; chia nhỏ notebook lớn tối đa 25 Markdown cell mỗi chunk để duy trì độ nhất quán thuật ngữ.

**Constraints**: Không sửa đổi bất kỳ code cell/fenced code block/output/dữ liệu nào; chuẩn hoá Unicode NFC dựng sẵn; dấu thanh kiểu mới (`hoà`, `thuỷ`, `xoá`, `huỷ`); `0` lỗi blocking trên cả hai bộ validator; không cài thêm thư viện ngoài cho `tools/i18n/`.

**Scale/Scope**: **63 file canonical** (49 `.ipynb`, 13 `.md`, 1 `mkdocs.yml`; 1.582 Markdown cell; 1.944 code cell bị khoá cứng; ~145.130 từ tiếng Anh) + **9 file mirror** trong `docs/` (8 `.ipynb`, 1 `.md`; 428 code cell) = **72 file nội dung/cấu hình** được quản lý và xác thực.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Pre-Phase 0 | Post-Phase 1 | Evidence / Design Control |
|---|---|---|---|
| **I. Code & Executable Invariance** | PASS | PASS | `extract_nb_md.py` / `apply_nb_md.py` chỉ tác động `cell_type == "markdown"`; kiểm chứng SHA-256 `source`, `outputs`, `execution_count`, `metadata` của toàn bộ code cell so với `main`. |
| **II. 3-Tier Terminology Policy** | PASS | PASS | Khoá thuật ngữ trong `tools/i18n/glossary.json` dựa trên [contracts/glossary-seed.json](contracts/glossary-seed.json) và [contracts/glossary-schema.json](contracts/glossary-schema.json). |
| **III. Register Discipline** | PASS | PASS | Giáo trình dùng `eng-readme`; đặc tả/công cụ dùng `eng-impersonal`; kiểm chứng tự động qua `validate_copy.py --register`. |
| **IV. Unicode NFC, Tone-Mark & Zero Calques** | PASS | PASS | `apply_nb_md.py` chuẩn hoá NFC trước khi ghi; `validate_translation.py` + `validate_copy.py` chặn NFD, trộn dấu thanh và calque bị cấm. |
| **V. Anchor, Link & Structural Integrity** | PASS | PASS | Chèn `<a id="original-english-slug"></a>` trên mọi tiêu đề được dịch; giữ nguyên 147 liên kết `#fragment`, LaTeX, HTML tags, URL và Colab badges; chuẩn hoá callout theo `glossary.json`. |
| **VI. Canonical Single Source of Truth** | PASS | PASS | Dịch duy nhất 63 file canonical; `sync_docs.py` đồng bộ cơ học 9 file mirror `docs/00..08` khớp `.github/workflows/make_docs.yml`. |
| **VII. Dual Automated QA Gate** | PASS | PASS | `validate_vi_repo.py` hợp nhất cả 4 lớp kiểm tra theo [contracts/translation-cli-contract.md](contracts/translation-cli-contract.md) và cập nhật `manifest.json`. |

Không có vi phạm Constitution nào.

## Project Structure

### Documentation (this feature)

```text
specs/001-vi-translation/
├── spec.md                            # Yêu cầu chức năng & tiêu chí thành công
├── plan.md                            # Kế hoạch triển khai này (/speckit-plan)
├── research.md                        # Phase 0: quyết định kỹ thuật & ngôn ngữ học
├── data-model.md                      # Phase 1: Glossary, Manifest, Chunk, Report
├── quickstart.md                      # Phase 1: hướng dẫn kiểm chứng end-to-end
└── contracts/
    ├── glossary-schema.json           # JSON Schema cho tools/i18n/glossary.json
    ├── glossary-seed.json             # Bộ thuật ngữ PyTorch/DL/SWE khởi tạo
    ├── manifest-schema.json           # JSON Schema cho tools/i18n/manifest.json
    └── translation-cli-contract.md    # Giao diện CLI & exit code cho tools/i18n/
```

### Tooling & Content Layout (repository root)

```text
tools/i18n/                            # Sẽ được tạo ở Wave 0 (/speckit-implement)
├── glossary.json                      # Khoá từ contracts/glossary-seed.json
├── manifest.json                      # 63 file canonical + 9 file mirror
├── init_manifest.py                   # Sinh manifest kèm SHA-256 baseline từ main
├── extract_nb_md.py                   # Trích xuất Markdown cell thành chunk <= 25 cell
├── apply_nb_md.py                     # Ghép ngược NFC + kiểm tra SHA-256 code cell
├── validate_vi_repo.py                # Cổng kiểm định tự động 4 lớp
└── sync_docs.py                       # Đồng bộ 9 file mirror sang docs/

.translation_work/                     # Thư mục tạm (gitignored) chứa chunk JSON

# Repository content (dịch in-place trên nhánh 001-vi-translation)
mkdocs.yml                             # Wave 1 (chỉ nhãn site/nav/toggle)
README.md                              # Wave 1
SETUP.md                               # Wave 1
docs/index.md                          # Wave 1 (canonical)
00_pytorch_fundamentals.ipynb .. 04_*  # Wave 2 (canonical)
05_pytorch_going_modular.md            # Wave 2 (canonical)
06_pytorch_transfer_learning.ipynb .. 09_*  # Wave 3 (canonical, chunked 08/09)
extras/pytorch_2_intro.ipynb           # Wave 4 (canonical)
extras/pytorch_extra_resources.md      # Wave 4 (canonical)
extras/pytorch_cheatsheet.ipynb        # Wave 4 (canonical)
extras/pytorch_most_common_errors.ipynb # Wave 4 (canonical)
going_modular/                         # Wave 4 (2 ipynb + 2 README canonical)
extras/exercises/                      # Wave 5 (10 ipynb + 1 README canonical)
extras/solutions/                      # Wave 5 (10 ipynb + 1 README canonical)
video_notebooks/                       # Wave 6 (11 ipynb + 1 README canonical)
extras/00_pytorch_fundamentals.md      # Wave 6 (canonical)
extras/04_custom_data_creation.ipynb   # Wave 6 (canonical)
extras/resize_images.ipynb             # Wave 6 (canonical)
extras/pytorch_2_results/README.md     # Wave 6 (canonical)
demos/README.md                        # Wave 6 (canonical)
docs/08_pytorch_profiling.ipynb        # Wave 6 (canonical)
docs/10_pytorch_profiling.ipynb        # Wave 6 (canonical)
docs/00_pytorch_fundamentals.ipynb .. docs/08_pytorch_paper_replicating.ipynb
                                       # Mirror đồng bộ từ root bằng sync_docs.py
```

**Structure Decision**: Giữ nguyên bố cục gốc của `pytorch-deep-learning` để không làm gãy liên kết GitHub/Colab/MkDocs; đặt toàn bộ công cụ chuyển ngữ Python 3 stdlib tại `tools/i18n/` và tài liệu kế hoạch Spec Kit tại `specs/001-vi-translation/`. Phân chia 6 wave chi tiết đã được kiểm kê trong [research.md](research.md#6-chiến-lược-triển-khai-theo-6-wave-có-thể-chạy-song-song).

## Complexity Tracking

Không phát sinh vi phạm Constitution; không cần ngoại lệ kiến trúc.
