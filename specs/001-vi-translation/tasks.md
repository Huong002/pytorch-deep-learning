# Tasks: Chuyển ngữ toàn bộ repository `pytorch-deep-learning` sang tiếng Việt

**Input**: Design documents from `/specs/001-vi-translation/`

**Prerequisites**: `plan.md` (required), `spec.md` (required for user stories), `research.md`, `data-model.md`, `contracts/`, `quickstart.md`, `.specify/memory/constitution.md`

**Tests**: Không sinh task TDD riêng do đặc tả không yêu cầu unit test suite; cổng kiểm định tự động 4 lớp được tích hợp trực tiếp vào `tools/i18n/validate_vi_repo.py` và các checkpoint cuối mỗi user story.

**Organization**: Các tác vụ được nhóm theo user story (`US1`–`US4`) để có thể triển khai song song theo wave và kiểm định độc lập từng phần.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Có thể chạy song song (khác file đích, không phụ thuộc tác vụ chưa hoàn thành)
- **[Story]**: Ánh xạ về user story tương ứng (`[US1]`, `[US2]`, `[US3]`, `[US4]`)
- Mọi tác vụ đều ghi rõ đường dẫn file từ repository root

## Path Conventions

- **Công cụ chuyển ngữ**: `tools/i18n/` (Python 3 stdlib-only)
- **Dữ liệu chunk tạm**: `.translation_work/` (gitignored)
- **Nội dung repository**: dịch in-place trên nhánh `001-vi-translation` tại root (`00_*`..`09_*`, `README.md`, `SETUP.md`, `mkdocs.yml`), `docs/`, `extras/`, `going_modular/`, `video_notebooks/`, `demos/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Khởi tạo cấu trúc thư mục công cụ và khoá bảng thuật ngữ dùng chung trước mọi wave dịch.

- [ ] T001 Tạo thư mục công cụ `tools/i18n/` và thêm `.translation_work/` vào `.gitignore` (cân nhắc giữ nguyên trạng thái quản lý `.gemini/` theo chính sách repo)
- [ ] T002 Sao chép và khoá `tools/i18n/glossary.json` từ `specs/001-vi-translation/contracts/glossary-seed.json`, tuân thủ `specs/001-vi-translation/contracts/glossary-schema.json` và định nghĩa ràng buộc trong `specs/001-vi-translation/data-model.md` cho `Glossary.version`, `Glossary.language_pair`, `Glossary.tone_style`, `Glossary.unicode_normalization`, `Glossary.callouts`, `Glossary.terms`, `GlossaryTerm.en`, `GlossaryTerm.vi_preferred`, `GlossaryTerm.tier`, `GlossaryTerm.category`, `GlossaryTerm.gloss_on_first_use`, `GlossaryTerm.forbidden_calques`, `GlossaryTerm.notes`
- [ ] T003 [P] Chạy smoke-test hai validator gốc (`validate_translation.py` và `validate_copy.py`) đối với `tools/i18n/glossary.json` và `specs/001-vi-translation/spec.md` theo mục 2 trong `specs/001-vi-translation/quickstart.md`

---

## Phase 2: Foundational (Blocking Prerequisites — Wave 0 Tooling & Pilot)

**Purpose**: Xây dựng bộ công cụ Python 3 stdlib bắt buộc phải hoàn tất trước khi dịch bất kỳ user story nào.

**⚠️ CRITICAL**: Không bắt đầu Phase 3–6 cho đến khi hoàn thành T004–T010 và cổng pilot Wave 0 trả về `exit 0`.

- [ ] T004 [P] Triển khai `tools/i18n/init_manifest.py` theo `specs/001-vi-translation/contracts/translation-cli-contract.md`, `specs/001-vi-translation/contracts/manifest-schema.json` và định nghĩa trong `specs/001-vi-translation/data-model.md` cho `TranslationManifest.schema_version`, `TranslationManifest.base_ref`, `TranslationManifest.generated_at`, `TranslationManifest.glossary_path`, `TranslationManifest.files`, `FileEntry.path`, `FileEntry.file_type`, `FileEntry.role`, `FileEntry.mirror_of`, `FileEntry.wave`, `FileEntry.register`, `FileEntry.md_cells`, `FileEntry.code_cells`, `FileEntry.word_count`, `FileEntry.chunk_size`, `FileEntry.source_sha256`, `FileEntry.code_cells_sha256`, `FileEntry.status`, `FileEntry.last_validated_at`, `FileEntry.validator_summary`
- [ ] T005 [P] Triển khai `tools/i18n/extract_nb_md.py` theo `specs/001-vi-translation/contracts/translation-cli-contract.md` và định nghĩa trong `specs/001-vi-translation/data-model.md` cho `NotebookChunkPayload.source_path`, `NotebookChunkPayload.chunk_index`, `NotebookChunkPayload.total_chunks`, `NotebookChunkPayload.cells`, `ChunkCell.cell_index`, `ChunkCell.source_md`, `ChunkCell.translated_md`, `ChunkCell.expected_anchors`, `ChunkCell.code_fence_count`, `ChunkCell.latex_expr_count`
- [ ] T006 [P] Triển khai `tools/i18n/apply_nb_md.py` theo `specs/001-vi-translation/contracts/translation-cli-contract.md` và định nghĩa trong `specs/001-vi-translation/data-model.md` cho `NotebookChunkPayload.source_path`, `NotebookChunkPayload.cells`, `ChunkCell.cell_index`, `ChunkCell.translated_md`, `FileEntry.code_cells_sha256`, `FileEntry.status` (chuẩn hoá Unicode NFC và ghi nguyên tử chỉ sau khi SHA-256 code cell khớp `main`)
- [ ] T007 [P] Triển khai `tools/i18n/validate_vi_repo.py` theo `specs/001-vi-translation/contracts/translation-cli-contract.md` và định nghĩa trong `specs/001-vi-translation/data-model.md` cho `ValidationReport.generated_at`, `ValidationReport.base_ref`, `ValidationReport.total_files`, `ValidationReport.passed_files`, `ValidationReport.failed_files`, `ValidationReport.results`, `FileEntry.status`, `FileEntry.last_validated_at`, `FileEntry.validator_summary` (tích hợp 4 lớp: bất biến code cell/JSON, `validate_translation.py`, `validate_copy.py`, cân bằng LaTeX & anchor `#fragment`)
- [ ] T008 [P] Triển khai `tools/i18n/sync_docs.py` theo `specs/001-vi-translation/contracts/translation-cli-contract.md` và định nghĩa trong `specs/001-vi-translation/data-model.md` cho `FileEntry.role`, `FileEntry.mirror_of`, `FileEntry.status` (đồng bộ 9 file mirror `docs/00..08` từ root canonical và hỗ trợ `--check`)
- [ ] T009 Chạy `python3 tools/i18n/init_manifest.py --base-ref main --out tools/i18n/manifest.json` để khởi tạo và khoá baseline SHA-256 cho toàn bộ 63 file canonical và 9 file mirror trong `tools/i18n/manifest.json`
- [ ] T010 Thực thi pilot round-trip Wave 0 (`extract_nb_md.py` → NFC round-trip → `apply_nb_md.py` → `validate_vi_repo.py`) trên `extras/exercises/00_pytorch_fundamentals_exercises.ipynb` và `SETUP.md` theo mục 3 trong `specs/001-vi-translation/quickstart.md`, sau đó khôi phục working tree sạch trước khi vào Phase 3

**Checkpoint**: Bộ công cụ `tools/i18n/`, `glossary.json` và `manifest.json` sẵn sàng; có thể bắt đầu dịch song song Phase 3–5.

---

## Phase 3: User Story 1 — Học nội dung cốt lõi PyTorch bằng tiếng Việt tự nhiên (Priority: P1) 🎯 MVP

**Goal**: Chuyển ngữ hoàn chỉnh trang nhập môn, giáo trình chính `00`–`09` và 4 bài `extras/` trên `learnpytorch.io` (17 file canonical) bằng register `eng-readme`, bảo toàn 100% code cell, output, biểu thức LaTeX và neo `#fragment`.

**Independent Test**: Chạy `python3 tools/i18n/validate_vi_repo.py` trên cả 17 file US1 với `--base-ref main` đạt `exit 0`, `0` lỗi blocking và `0` thay đổi code cell.

### Trang nhập môn (Wave 1)

- [ ] T011 [P] [US1] Chuyển ngữ `README.md` sang tiếng Việt (`eng-readme`, giữ nguyên HTML/badge/URL/anchor `#fragment`, dùng `glossary.json`) và xác thực bằng `validate_vi_repo.py --file README.md`
- [ ] T012 [P] [US1] Chuyển ngữ `SETUP.md` sang tiếng Việt (`eng-readme`, giữ nguyên fenced code block/lệnh cài đặt/URL/anchor) và xác thực bằng `validate_vi_repo.py --file SETUP.md`
- [ ] T013 [P] [US1] Chuyển ngữ `docs/index.md` sang tiếng Việt (`eng-readme`, giữ nguyên ảnh bìa HTML, bảng liên kết, anchor `#fragment`) và xác thực bằng `validate_vi_repo.py --file docs/index.md`

### Giáo trình cốt lõi phần 1 (Wave 2)

- [ ] T014 [P] [US1] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `00_pytorch_fundamentals.ipynb` (88 Markdown cell; khoá cứng 80 code cell)
- [ ] T015 [P] [US1] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `01_pytorch_workflow.ipynb` (60 Markdown cell; khoá cứng 40 code cell)
- [ ] T016 [P] [US1] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `02_pytorch_classification.ipynb` (82 Markdown cell; khoá cứng 60 code cell)
- [ ] T017 [P] [US1] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `03_pytorch_computer_vision.ipynb` (72 Markdown cell; khoá cứng 61 code cell)
- [ ] T018 [P] [US1] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `04_pytorch_custom_datasets.ipynb` (100 Markdown cell; khoá cứng 73 code cell và toàn bộ output ảnh base64)
- [ ] T019 [P] [US1] Chuyển ngữ `05_pytorch_going_modular.md` sang tiếng Việt (`eng-readme`, giữ nguyên fenced code block, bảng so sánh, ảnh, callout và anchor `#fragment`) và xác thực bằng `validate_vi_repo.py --file 05_pytorch_going_modular.md`

### Giáo trình cốt lõi phần 2 (Wave 3)

- [ ] T020 [P] [US1] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `06_pytorch_transfer_learning.ipynb` (40 Markdown cell; khoá cứng 21 code cell)
- [ ] T021 [P] [US1] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `07_pytorch_experiment_tracking.ipynb` (58 Markdown cell; khoá cứng 34 code cell)
- [ ] T022 [P] [US1] Trích xuất `--max-cells 25` (5 chunk), chuyển ngữ (`eng-readme`, giữ nguyên toàn bộ công thức LaTeX ViT), ghép NFC và xác thực `08_pytorch_paper_replicating.ipynb` (119 Markdown cell; khoá cứng 63 code cell)
- [ ] T023 [P] [US1] Trích xuất `--max-cells 25` (6 chunk), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `09_pytorch_model_deployment.ipynb` (130 Markdown cell; khoá cứng 86 code cell)

### Tài liệu phụ trợ cốt lõi trên MkDocs (Wave 4 phần A)

- [ ] T024 [P] [US1] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/pytorch_2_intro.ipynb` (49 Markdown cell; khoá cứng 34 code cell)
- [ ] T025 [P] [US1] Chuyển ngữ `extras/pytorch_extra_resources.md` sang tiếng Việt (`eng-readme`, giữ nguyên URL tài nguyên ngoài và bảng) và xác thực bằng `validate_vi_repo.py --file extras/pytorch_extra_resources.md`
- [ ] T026 [P] [US1] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/pytorch_cheatsheet.ipynb` (29 Markdown cell; khoá cứng 39 code cell)
- [ ] T027 [P] [US1] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/pytorch_most_common_errors.ipynb` (50 Markdown cell; khoá cứng 35 code cell)

### Checkpoint US1

- [ ] T028 [US1] Chạy `validate_vi_repo.py --wave 2 --update-manifest`, `--wave 3 --update-manifest` và kiểm tra từng file nhập môn/extras thuộc US1 (cùng `--update-manifest`), xác nhận 17/17 file US1 đạt `validated` với `0` lỗi code cell

**Checkpoint**: MVP (User Story 1) hoàn tất và có thể kiểm định độc lập.

---

## Phase 4: User Story 2 — Thực hành bài tập, xem lời giải và module hoá bằng tiếng Việt (Priority: P2)

**Goal**: Chuyển ngữ 4 file `going_modular/`, 11 file `extras/exercises/` và 11 file `extras/solutions/` (tổng 26 file canonical) nhất quán thuật ngữ với US1.

**Independent Test**: Chạy `python3 tools/i18n/validate_vi_repo.py --wave 4` và `--wave 5` với `--base-ref main` đạt `exit 0` cho toàn bộ 26 file US2.

### Going Modular (Wave 4 phần B)

- [ ] T029 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `going_modular/05_pytorch_going_modular_cell_mode.ipynb`
- [ ] T030 [P] [US2] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `going_modular/05_pytorch_going_modular_script_mode.ipynb`
- [ ] T031 [P] [US2] Chuyển ngữ `going_modular/README.md` (`eng-readme`) và xác thực bằng `validate_vi_repo.py --file going_modular/README.md`
- [ ] T032 [P] [US2] Chuyển ngữ `going_modular/going_modular/README.md` (`eng-readme`) và xác thực bằng `validate_vi_repo.py --file going_modular/going_modular/README.md`

### Bài tập thực hành (Wave 5 phần A)

- [ ] T033 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/exercises/00_pytorch_fundamentals_exercises.ipynb`
- [ ] T034 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/exercises/01_pytorch_workflow_exercises.ipynb`
- [ ] T035 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/exercises/02_pytorch_classification_exercises.ipynb`
- [ ] T036 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/exercises/03_pytorch_computer_vision_exercises.ipynb`
- [ ] T037 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/exercises/04_pytorch_custom_datasets_exercises.ipynb`
- [ ] T038 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/exercises/05_pytorch_going_modular_exercise_template.ipynb`
- [ ] T039 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/exercises/06_pytorch_transfer_learning_exercises.ipynb`
- [ ] T040 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/exercises/07_pytorch_experiment_tracking_exercise_template.ipynb`
- [ ] T041 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/exercises/08_pytorch_paper_replicating_exercises.ipynb`
- [ ] T042 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/exercises/09_pytorch_model_deployment_exercises.ipynb`
- [ ] T043 [P] [US2] Chuyển ngữ `extras/exercises/README.md` (`eng-readme`) và xác thực bằng `validate_vi_repo.py --file extras/exercises/README.md`

### Lời giải bài tập (Wave 5 phần B)

- [ ] T044 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/solutions/00_pytorch_fundamentals_exercise_solutions.ipynb`
- [ ] T045 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/solutions/01_pytorch_workflow_exercise_solutions.ipynb`
- [ ] T046 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/solutions/02_pytorch_classification_exercise_solutions.ipynb`
- [ ] T047 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/solutions/03_pytorch_computer_vision_exercise_solutions.ipynb`
- [ ] T048 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/solutions/04_pytorch_custom_datasets_exercise_solutions.ipynb`
- [ ] T049 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/solutions/05_pytorch_going_modular_exercise_solutions.ipynb`
- [ ] T050 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/solutions/06_pytorch_transfer_learning_exercise_solutions.ipynb`
- [ ] T051 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/solutions/07_pytorch_experiment_tracking_exercise_solutions.ipynb`
- [ ] T052 [P] [US2] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/solutions/08_pytorch_paper_replicating_exercise_solutions.ipynb`
- [ ] T053 [P] [US2] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/solutions/09_pytorch_model_deployment_exercise_solutions.ipynb`
- [ ] T054 [P] [US2] Chuyển ngữ `extras/solutions/README.md` (`eng-readme`) và xác thực bằng `validate_vi_repo.py --file extras/solutions/README.md`

### Checkpoint US2

- [ ] T055 [US2] Chạy `validate_vi_repo.py --wave 4 --update-manifest` và `validate_vi_repo.py --wave 5 --update-manifest`, xác nhận toàn bộ 26 file US2 đạt `validated` với `0` thay đổi code cell

**Checkpoint**: User Story 2 hoàn tất và độc lập với User Story 3.

---

## Phase 5: User Story 3 — Đọc `video_notebooks/` và tài liệu tiện ích phụ trợ bằng tiếng Việt (Priority: P3)

**Goal**: Chuyển ngữ nốt 12 file trong `video_notebooks/` và 7 file tiện ích/profiling/README còn lại (tổng 19 file canonical) để phủ kín 100% nội dung tiếng Anh trong repository.

**Independent Test**: Chạy `python3 tools/i18n/validate_vi_repo.py --wave 6 --base-ref main` đạt `exit 0` cho toàn bộ 19 file canonical.

### Video Notebooks (Wave 6 phần A)

- [ ] T056 [P] [US3] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `video_notebooks/00_pytorch_fundamentals_video.ipynb`
- [ ] T057 [P] [US3] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `video_notebooks/01_pytorch_workflow_video.ipynb`
- [ ] T058 [P] [US3] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `video_notebooks/02_pytorch_classification_video.ipynb`
- [ ] T059 [P] [US3] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `video_notebooks/03_pytorch_computer_vision_video.ipynb`
- [ ] T060 [P] [US3] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `video_notebooks/04_pytorch_custom_datasets_video.ipynb`
- [ ] T061 [P] [US3] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `video_notebooks/05_pytorch_going_modular_cell_mode_video.ipynb`
- [ ] T062 [P] [US3] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `video_notebooks/06_pytorch_transfer_learning_video.ipynb`
- [ ] T063 [P] [US3] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `video_notebooks/07_pytorch_experiment_tracking_video.ipynb`
- [ ] T064 [P] [US3] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `video_notebooks/08_pytorch_paper_replicating_video.ipynb`
- [ ] T065 [P] [US3] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `video_notebooks/09_pytorch_model_deployment_video.ipynb`
- [ ] T066 [P] [US3] Trích xuất chunk (`<= 25` cell), chuyển ngữ (`eng-readme`), ghép NFC và xác thực `video_notebooks/pytorch_2_intro_video.ipynb`
- [ ] T067 [P] [US3] Chuyển ngữ `video_notebooks/README.md` (`eng-readme`) và xác thực bằng `validate_vi_repo.py --file video_notebooks/README.md`

### Tài liệu tiện ích, profiling và README phụ (Wave 6 phần B)

- [ ] T068 [P] [US3] Chuyển ngữ `extras/00_pytorch_fundamentals.md` (`eng-readme`, giữ nguyên toàn bộ fenced code block/ảnh/URL/anchor) và xác thực bằng `validate_vi_repo.py --file extras/00_pytorch_fundamentals.md`
- [ ] T069 [P] [US3] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/04_custom_data_creation.ipynb`
- [ ] T070 [P] [US3] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `extras/resize_images.ipynb`
- [ ] T071 [P] [US3] Chuyển ngữ `extras/pytorch_2_results/README.md` (`eng-readme`) và xác thực bằng `validate_vi_repo.py --file extras/pytorch_2_results/README.md`
- [ ] T072 [P] [US3] Chuyển ngữ `demos/README.md` (`eng-readme`) và xác thực bằng `validate_vi_repo.py --file demos/README.md`
- [ ] T073 [P] [US3] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `docs/08_pytorch_profiling.ipynb`
- [ ] T074 [P] [US3] Trích xuất, chuyển ngữ (`eng-readme`), ghép NFC và xác thực `docs/10_pytorch_profiling.ipynb`

### Checkpoint US3

- [ ] T075 [US3] Chạy `validate_vi_repo.py --wave 6 --update-manifest`, xác nhận toàn bộ 19 file canonical US3 đạt `validated`

**Checkpoint**: 62/62 file `.md` và `.ipynb` canonical đã hoàn tất và vượt qua cổng kiểm định tự động.

---

## Phase 6: User Story 4 — Đồng bộ site MkDocs và kiểm định tự động toàn repo (Priority: P4)

**Goal**: Việt hoá menu điều hướng `mkdocs.yml`, đồng bộ cơ học 9 file mirror `docs/00..08` từ root canonical và xác nhận toàn bộ 72 file vượt qua kiểm định tổng thể.

**Independent Test**: Chạy `python3 tools/i18n/sync_docs.py --check` và `python3 tools/i18n/validate_vi_repo.py --all --base-ref main` đều trả về `exit 0` với `failed_files == 0`.

- [ ] T076 [US4] Việt hoá `mkdocs.yml` (chỉ dịch `site_name`, `site_description`, nhãn hiển thị trong `nav` và `toggle.name`; giữ nguyên mọi đường dẫn file, URL, `markdown_extensions`, `extra_javascript` và `plugins`) và xác thực YAML cùng `validate_vi_repo.py --file mkdocs.yml --update-manifest`
- [ ] T077 [US4] Chạy `python3 tools/i18n/sync_docs.py` để đồng bộ cơ học 9 file mirror (`docs/00_pytorch_fundamentals.ipynb`..`docs/08_pytorch_paper_replicating.ipynb`, bao gồm `docs/05_pytorch_going_modular.md`) từ bản canonical đã đạt `validated` ở root và đánh dấu trạng thái `synced` trong `tools/i18n/manifest.json`
- [ ] T078 [US4] Chạy `python3 tools/i18n/sync_docs.py --check` và `python3 tools/i18n/validate_vi_repo.py --all --base-ref main --json > .translation_work/final_report.json`, xác nhận `failed_files == 0` trên toàn bộ 72 file

**Checkpoint**: Toàn bộ 63 file canonical đạt `validated`, 9 file mirror đạt `synced` và `mkdocs.yml` sẵn sàng dựng site.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Kiểm tra chéo liên kết xuyên chương, rà soát cảnh báo ngôn ngữ, dọn rác và xác minh end-to-end.

- [ ] T079 [P] Kiểm toán toàn bộ 147 liên kết `#fragment` xuyên chương trong `README.md`, `docs/index.md`, `00`–`09` và `extras/` để xác nhận mọi thẻ `<a id="..."></a>` đích đều tồn tại và khớp slug gốc tiếng Anh
- [ ] T080 [P] Rà soát tổng hợp cảnh báo `validate_copy.py` trong `.translation_work/final_report.json`, điều chỉnh `tools/i18n/glossary.json` hoặc diễn đạt ở những file thực sự lệch thuật ngữ/register (bỏ qua cảnh báo giả `LAW001` trong văn cảnh sư phạm)
- [ ] T081 Dọn dẹp thư mục tạm `.translation_work/` và chạy `git diff --stat main` cùng `git status -s` để xác nhận không sửa đổi file `.py`, `data/`, `models/`, `images/` hoặc `slides/`
- [ ] T082 Chạy lại các bước xác minh end-to-end trong `specs/001-vi-translation/quickstart.md` (bao gồm `mkdocs build --strict` nếu môi trường có cài `mkdocs`)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup: T001–T003)**: Không có phụ thuộc — bắt đầu ngay.
- **Phase 2 (Foundational: T004–T010)**: Phụ thuộc Phase 1 — **CHẶN** toàn bộ Phase 3–6.
- **Phase 3 (US1: T011–T028)**, **Phase 4 (US2: T029–T055)**, **Phase 5 (US3: T056–T075)**: Tất cả phụ thuộc Phase 2 hoàn tất; độc lập lẫn nhau về file đích nên có thể chạy song song theo worker/subagent dùng chung `tools/i18n/glossary.json`.
- **Phase 6 (US4: T076–T078)**: T076 có thể chạy sau Phase 2; T077 (`sync_docs.py`) phụ thuộc các file canonical `00`–`08` trong US1 đạt `validated`; T078 (`--all`) phụ thuộc toàn bộ US1–US3 và T076–T077 hoàn tất.
- **Phase 7 (Polish: T079–T082)**: Phụ thuộc T078 hoàn tất.

### User Story Dependencies

- **US1 (P1)**: Độc lập sau Phase 2 — ưu tiên cao nhất (MVP).
- **US2 (P2)**: Độc lập sau Phase 2 (dùng chung `glossary.json` từ Phase 1).
- **US3 (P3)**: Độc lập sau Phase 2 (dùng chung `glossary.json` từ Phase 1).
- **US4 (P4)**: Tích hợp `mkdocs.yml`, đồng bộ 9 mirror `docs/00..08` sau US1 và kiểm định tổng thể sau US1–US3.

### Parallel Opportunities

- Phase 2: `T004`, `T005`, `T006`, `T007`, `T008` viết 5 script độc lập song song trước khi chạy `T009` và `T010`.
- Phase 3 (US1): Toàn bộ `T011`–`T027` tác động trên 17 file riêng biệt nên có thể phân phát song song theo wave (Wave 1 → Wave 2 → Wave 3 → Wave 4A).
- Phase 4 (US2): Toàn bộ `T029`–`T054` tác động trên 26 file riêng biệt — chạy song song theo lô 4–6 worker.
- Phase 5 (US3): Toàn bộ `T056`–`T074` tác động trên 19 file riêng biệt — chạy song song theo lô 4–6 worker.
- Phase 7: `T079` và `T080` có thể chạy song song trước khi dọn rác ở `T081`.

---

## Parallel Example

### User Story 1 (Wave 2 song song)

```bash
# 6 tác vụ độc lập file trong Wave 2 chạy đồng thời sau khi Phase 2 hoàn tất:
T014: 00_pytorch_fundamentals.ipynb
T015: 01_pytorch_workflow.ipynb
T016: 02_pytorch_classification.ipynb
T017: 03_pytorch_computer_vision.ipynb
T018: 04_pytorch_custom_datasets.ipynb
T019: 05_pytorch_going_modular.md
```

### User Story 2 (Bài tập song song theo nhóm)

```bash
# Các notebook bài tập độc lập trong extras/exercises/ chạy đồng thời:
T033–T042: 00..09 exercises notebooks
T044–T053: 00..09 solutions notebooks
```

### User Story 3 (Video notebooks song song)

```bash
# Các notebook bám theo video độc lập trong video_notebooks/:
T056–T066: 00..09 + pytorch_2_intro_video.ipynb
```

### User Story 4

```bash
# Chạy tuần tự:
T076 (mkdocs.yml) -> T077 (sync_docs.py) -> T078 (sync_docs.py --check && validate_vi_repo.py --all)
```

---

## Implementation Strategy

### MVP First (Chỉ cần User Story 1)

1. Hoàn thành Phase 1 (`T001`–`T003`) và Phase 2 (`T004`–`T010`).
2. Hoàn thành Phase 3 (`T011`–`T028`) để có ngay toàn bộ giáo trình cốt lõi `00`–`09`, `README.md`, `SETUP.md`, `docs/index.md` và 4 bài `extras/` trên `learnpytorch.io` bằng tiếng Việt.
3. Chạy kiểm định checkpoint `T028` (và tuỳ chọn `T076` + `T077` sớm nếu muốn xem ngay `docs/00..08` bản tiếng Việt).

### Incremental Delivery

1. Phase 1 + Phase 2 → Nền tảng tự động hoá & bảng thuật ngữ sẵn sàng.
2. Phase 3 (US1) → Giáo trình chính hoàn chỉnh (MVP).
3. Phase 4 (US2) → Đầy đủ bài tập, lời giải và `going_modular/`.
4. Phase 5 (US3) → Đầy đủ `video_notebooks/` và tiện ích/profiling.
5. Phase 6 (US4) + Phase 7 (Polish) → Đồng bộ toàn bộ `docs/`, `mkdocs.yml`, kiểm toán 147 anchor và bàn giao.

---

## Notes

- Không dịch thủ công `docs/00_pytorch_fundamentals.ipynb`..`docs/08_pytorch_paper_replicating.ipynb` — luôn để `T077` (`sync_docs.py`) sao chép cơ học.
- Đảm bảo mọi file `chunk_XX.json` có `ChunkCell.translated_md` đã chuẩn hoá NFC trước khi gọi `apply_nb_md.py`.
- Commit theo từng phase/wave sau khi `validate_vi_repo.py` trả về `exit 0` để dễ kiểm soát diff trên nhánh `001-vi-translation`.
- Giữ nguyên register `eng-readme` cho toàn bộ nội dung giáo trình (Phase 3–5) và `eng-impersonal` cho tài liệu công cụ/đặc tả.
