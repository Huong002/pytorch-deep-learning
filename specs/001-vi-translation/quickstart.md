# Quickstart Validation Guide: Chuyển ngữ `pytorch-deep-learning` (EN → VI)

**Branch**: `001-vi-translation` | **Date**: 2026-12-30 | **Plan**: [plan.md](plan.md)

Hướng dẫn xác minh end-to-end cho quy trình chuyển ngữ và cổng kiểm định chất lượng sau khi triển khai công cụ `tools/i18n/`. Chi tiết schema xem tại [data-model.md](data-model.md) và đặc tả CLI xem tại [contracts/translation-cli-contract.md](contracts/translation-cli-contract.md).

---

## 1. Prerequisites

- `python3` phiên bản `>= 3.9` (chỉ dùng stdlib).
- `git` có nhánh gốc tiếng Anh `main` và nhánh làm việc `001-vi-translation`.
- Hai skill dịch thuật đã cài sẵn:
  - `/home/tranhuong/.gemini/config/skills/tech-doc-translate-vi/scripts/validate_translation.py`
  - `/home/tranhuong/.gemini/config/skills/vietnamese-tech-writing/scripts/validate_copy.py`
- Tuỳ chọn (chỉ khi cần xem trước web cục bộ): `mkdocs`, `mkdocs-material`, `mkdocs-jupyter`.

Kiểm tra nhanh môi trường:

```bash
git branch --show-current
python3 --version
ls /home/tranhuong/.gemini/config/skills/tech-doc-translate-vi/scripts/validate_translation.py \
   /home/tranhuong/.gemini/config/skills/vietnamese-tech-writing/scripts/validate_copy.py
```

Kết quả mong đợi: nhánh hiện tại là `001-vi-translation`, Python `>= 3.9`, cả hai script đều tồn tại.

---

## 2. Smoke-test hai bộ validator gốc

Xác nhận cả hai script validator của skill chấp nhận file `glossary-seed.json` và kiểm tra tài liệu đặc tả đúng register `eng-impersonal`:

```bash
python3 -m json.tool specs/001-vi-translation/contracts/glossary-schema.json > /dev/null
python3 -m json.tool specs/001-vi-translation/contracts/glossary-seed.json > /dev/null
python3 -m json.tool specs/001-vi-translation/contracts/manifest-schema.json > /dev/null

python3 /home/tranhuong/.gemini/config/skills/tech-doc-translate-vi/scripts/validate_translation.py \
  specs/001-vi-translation/spec.md \
  specs/001-vi-translation/spec.md \
  --glossary specs/001-vi-translation/contracts/glossary-seed.json

python3 /home/tranhuong/.gemini/config/skills/vietnamese-tech-writing/scripts/validate_copy.py \
  specs/001-vi-translation/spec.md \
  --register eng-impersonal
```

Kết quả mong đợi: mọi lệnh đều trả về mã thoát `0`, không có lỗi JSON, không có lỗi NFC/register/calque.

---

## 3. Khởi tạo Wave 0 và chạy pilot 2 file

Sau khi `/speckit-implement` tạo xong các script trong `tools/i18n/` và sao chép `glossary-seed.json` sang `tools/i18n/glossary.json`:

```bash
python3 tools/i18n/init_manifest.py --base-ref main --out tools/i18n/manifest.json

# Pilot 1: notebook bài tập nhỏ
python3 tools/i18n/extract_nb_md.py \
  extras/exercises/00_pytorch_fundamentals_exercises.ipynb \
  --out-dir .translation_work/pilot_ex00 --max-cells 25

# (Sau khi điền translated_md cho mọi chunk trong .translation_work/pilot_ex00)
python3 tools/i18n/apply_nb_md.py \
  extras/exercises/00_pytorch_fundamentals_exercises.ipynb \
  --chunks-dir .translation_work/pilot_ex00 --base-ref main

python3 tools/i18n/validate_vi_repo.py \
  --file extras/exercises/00_pytorch_fundamentals_exercises.ipynb \
  --base-ref main --update-manifest

# Pilot 2: file Markdown đơn giản
python3 tools/i18n/validate_vi_repo.py \
  --file SETUP.md --base-ref main --update-manifest
```

Kết quả mong đợi:
- `manifest.json` ghi nhận đủ 63 file canonical + 9 file mirror.
- `apply_nb_md.py` xác nhận SHA-256 code cell không đổi và ghi file nguyên tử thành công.
- Cả hai lượt `validate_vi_repo.py` trả về `exit 0` với `code_invariance_ok: true`.

---

## 4. Xác minh theo từng wave và toàn bộ repository

Sau mỗi wave (1–6):

```bash
python3 tools/i18n/validate_vi_repo.py --wave <N> --base-ref main --update-manifest
```

Sau khi hoàn thành Wave 6:

```bash
# Đồng bộ 9 bản mirror trong docs/
python3 tools/i18n/sync_docs.py
python3 tools/i18n/sync_docs.py --check

# Kiểm định toàn bộ 72 file và xuất báo cáo JSON
python3 tools/i18n/validate_vi_repo.py --all --base-ref main --json > .translation_work/final_report.json
```

Kiểm tra chéo bất biến Git trước khi commit:

```bash
git diff --stat main
git status -s
```

Kết quả mong đợi:
- `sync_docs.py --check` trả về `exit 0`.
- `validate_vi_repo.py --all` trả về `exit 0`, `failed_files: 0`.
- Không còn thư mục/file tạm trong `.translation_work/` bị track bởi Git.
- Không có file code `.py`, dữ liệu `data/`, `models/` hoặc `images/` bị sửa đổi ngoài phạm vi.

---

## 5. Xem trước MkDocs cục bộ (tuỳ chọn)

Nếu môi trường đã cài MkDocs Material và `mkdocs-jupyter`:

```bash
mkdocs build --strict
```

Kết quả mong đợi: build hoàn tất không có liên kết nội bộ bị gãy và menu điều hướng hiển thị tiếng Việt đúng chuẩn.
