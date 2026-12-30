# PyTorch Deep Learning (VI) Constitution

## Core Principles

### I. Code & Executable Invariance (NON-NEGOTIABLE)

Mọi code cell trong file `.ipynb` (`cell_type == "code"`, bao gồm `source`, comment `#`, chuỗi `print(...)`, `outputs`, `execution_count` và cell `metadata`), mọi fenced code block trong Markdown (info string và nội dung bên trong), mọi inline code span (`` `...` ``), mọi biểu thức LaTeX (`$...$` và `$$...$$`) và mọi URL ảnh/Colab/GitHub phải được giữ nguyên byte-for-byte so với nhánh `main`. Không được chỉnh sửa, định dạng lại hoặc dịch bất kỳ phần nào của code thực thi.

### II. 3-Tier Terminology Policy

Mọi nội dung chuyển ngữ phải tuân thủ chính sách thuật ngữ 3 tầng kết hợp từ `tech-doc-translate-vi` và `vietnamese-tech-writing`:

- **Tier 1 — Giữ nguyên tiếng Anh**: API, symbol và từ khoá Python/PyTorch (`torch.Tensor`, `nn.Module`, `DataLoader`, `optimizer.zero_grad()`, `state_dict`), cùng các thuật ngữ Deep Learning/kỹ thuật phần mềm mà kỹ sư Việt Nam giữ nguyên tiếng Anh (`tensor`, `batch`, `epoch`, `learning rate`, `loss`, `gradient`, `backpropagation`, `overfitting`, `underfitting`, `dropout`, `padding`, `stride`, `kernel`, `logit`, `softmax`, `ReLU`, `CNN`, `ViT`, `transformer`, `patch`, `embedding`, `fine-tuning`, `transfer learning`, `hyperparameter`, `checkpoint`, `inference`, `deploy`, `commit`, `merge`, `bug`, `pipeline`, `script`, `notebook`, `colab`, `GPU`, `CPU`, `CUDA`).
- **Tier 2 — Chú thích tiếng Anh ở lần xuất hiện chính đầu tiên, sau đó giữ nhất quán theo `glossary.json`**: *hàm mất mát* (*loss function*), *lan truyền ngược* (*backpropagation*), *học chuyển giao* (*transfer learning*), *tăng cường dữ liệu* (*data augmentation*), *phân loại nhị phân* (*binary classification*), *phân loại đa lớp* (*multiclass classification*), *mạng nơ-ron tích chập* (*convolutional neural network — CNN*), *chuẩn hoá* (*normalization*), *chính quy hoá* (*regularization*), *độ chính xác* (*accuracy*), *tập huấn luyện* (*training set*), *tập kiểm thử* (*test set*).
- **Tier 3 — Dịch tự nhiên sang tiếng Việt**: Câu văn giải thích, ví dụ sư phạm, bài tập, tiêu đề, nội dung bảng, văn bản `alt` của ảnh và phần thân callout.

### III. Register Discipline

Phân biệt rõ register theo loại tài liệu:

- **Nội dung học tập và sách hướng dẫn** (các notebook chương 00–09, `05_pytorch_going_modular.md`, `README.md`, `SETUP.md`, `docs/index.md`, `extras/`, `going_modular/`, `video_notebooks/`): sử dụng register `eng-readme` (đại từ hướng dẫn người đọc tự nhiên, thân thiện theo phong cách apprenticeship của tác giả; tuyệt đối không dùng `quý khách`).
- **Đặc tả kỹ thuật, kế hoạch và tài liệu công cụ** (`specs/001-vi-translation/*`, `.specify/memory/constitution.md`, tài liệu `tools/i18n/`): sử dụng register `eng-impersonal` (không dùng đại từ ngôi thứ hai; lấy hệ thống/pipeline làm chủ ngữ hoặc dùng câu mệnh lệnh ngắn gọn).

### IV. Unicode NFC, Tone-Mark Consistency & Zero Calques

Mọi file phải lưu bằng mã hoá Unicode NFC dựng sẵn (`unicodedata.normalize("NFC", text) == text`), áp dụng thống nhất kiểu bỏ dấu **kiểu mới** (`hoà`, `thuỷ`, `xoá`, `huỷ`, `toàn`, `chuẩn hoá`, `tối ưu hoá`) trên toàn bộ repository. Nghiêm cấm các lỗi dịch thô (calque) như `cam kết` cho `commit`, `con bọ` cho `bug`, `triển khai đến sản xuất`, `lát cắt` cho `slice`, `mạng thần kinh` (ưu tiên `mạng nơ-ron`), `đào tạo mô hình` (ưu tiên `huấn luyện mô hình`), `điểm cuối` cho `endpoint`, `thực hiện bởi` (câu bị động dịch thô).

### V. Anchor, Link & Structural Integrity

Bảo toàn toàn bộ thẻ HTML (`<img>`, `<a>`, `<details>`, `<summary>`, `<div>`, `<br>`), badge Google Colab, đường dẫn ảnh raw GitHub và số lượng cột trong bảng Markdown. Với mọi tiêu đề (`#` đến `####`) được dịch sang tiếng Việt, chèn `<a id="original-english-slug"></a>` ngay phía trên tiêu đề nếu chưa có anchor tương ứng để bảo toàn 147 liên kết `#fragment` xuyên chương trên GitHub và MkDocs. Các callout blockquote đậm (`> **Note:**`, `> **Resource:**`, `> **Question:**`, `> **Answer:**`, `> **Exercise:**`, `> **Extra-curriculum:**`) được Việt hoá nhất quán theo `glossary.json` (`> **Lưu ý:**`, `> **Tài nguyên:**`, `> **Câu hỏi:**`, `> **Trả lời:**`, `> **Bài tập:**`, `> **Đọc thêm:**`).

### VI. Canonical Single Source of Truth

Không dịch thủ công các bản sao cũ trong `docs/00_pytorch_fundamentals.ipynb` đến `docs/08_pytorch_paper_replicating.ipynb` (bao gồm `docs/05_pytorch_going_modular.md`). Luôn dịch file gốc canonical ở root hoặc `extras/`, sau đó đồng bộ cơ học sang `docs/` khớp với `.github/workflows/make_docs.yml`. Ba file chỉ tồn tại trong `docs/` (`docs/index.md`, `docs/08_pytorch_profiling.ipynb`, `docs/10_pytorch_profiling.ipynb`) được quản lý như file canonical.

### VII. Dual Automated QA Gate

Mỗi file sau khi dịch phải vượt qua cổng kiểm tra tự động gồm 4 lớp trước khi được đánh dấu `validated` trong `tools/i18n/manifest.json`: (1) bất biến cấu trúc `.ipynb` và SHA-256 của toàn bộ code cell so với `main`; (2) `tech-doc-translate-vi/scripts/validate_translation.py` với `--glossary tools/i18n/glossary.json`; (3) `vietnamese-tech-writing/scripts/validate_copy.py` với register tương ứng (`0` lỗi blocking); (4) kiểm tra cặp dấu LaTeX và tính toàn vẹn của anchor `#fragment`.

## Additional Constraints

- Toàn bộ công cụ trong `tools/i18n/` chỉ sử dụng thư viện chuẩn Python 3 (stdlib-only), không yêu cầu `pip install`.
- Các file trung gian trích xuất Markdown cell lưu trong `.translation_work/` và phải được đưa vào `.gitignore`.
- Toàn bộ thao tác dịch diễn ra in-place trên nhánh `001-vi-translation`; giữ nguyên nhánh `main` tiếng Anh làm mốc đối chiếu và validate.
- Không dịch các chuỗi cấu trúc trong file YAML (`mkdocs.yml`), chỉ dịch `site_name`, `site_description`, nhãn `nav` và nhãn nút `toggle.name`.

## Quality & Workflow Standards

- Khoá chặt `tools/i18n/glossary.json` và `tools/i18n/manifest.json` trước khi chạy Wave 1 để các wave song song dùng chung bảng thuật ngữ.
- Chia nhỏ các notebook lớn (trên 25 Markdown cell) thành chunk tối đa 25 cell để đảm bảo chất lượng dịch ổn định và không làm tràn ngữ cảnh.
- Ghi nhận trạng thái từng file (`pending` → `extracted` → `translated` → `validated` → `synced`) trong `tools/i18n/manifest.json` để có thể tiếp tục lại khi bị gián đoạn.

## Governance

Constitution này có hiệu lực cao hơn mọi quy ước ad-hoc trong quá trình chuyển ngữ. Mọi thay đổi đối với chính sách thuật ngữ Tier 1–3 hoặc quy tắc kiểm định phải được cập nhật trong `tools/i18n/glossary.json` và kiểm chứng lại bằng cổng QA tự động. Mọi vi phạm Principle I (thay đổi code cell/codeblock) phải bị từ chối ngay lập tức.

**Version**: 1.0.0 | **Ratified**: 2026-12-30 | **Last Amended**: 2026-12-30
