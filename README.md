[![TAH · Speech Recognition · Speech processing](https://raw.githubusercontent.com/trananhhai2006/trananhhai2006/main/assets/banners/ASR_model-v3.svg)](https://github.com/trananhhai2006)

## Speech Recognition · Training logged

Convert speech recordings into text with CTC. **Training loss logged · validation pending.**

### Problem and objective

Explore how a speech recognizer maps variable-length recordings to transcripts.

| Project overview | Implementation |
| --- | --- |
| Dataset and inputs | The project plan references LibriSpeech and custom audio, resampled to 16 kHz with split manifests. |
| Method and architecture | Prepare audio and tokenizer → train with CTC → decode model outputs → compare transcripts. |
| Technology stack | PyTorch · torchaudio · Jupyter |
| Repository structure | [notebooks](notebooks) · [src/training_log_extracted.csv](src/training_log_extracted.csv) · [src](src) |

### Installation and usage

Install `requirements.txt` with pip. Check paths in `notebooks/preprocess.ipynb` and `notebooks/train_ctc.ipynb`. Inference requires a compatible checkpoint.

### Experimental results, limitations and next steps

Training loss fell from 1.956 to 0.945 over the first three epochs. Validation loss is unavailable for those rows. Measure word error rate on held-out speech.

**Author and project context** · [Tran Anh Hai](https://github.com/trananhhai2006) · Speech processing. See the original Vietnamese documentation below for scope and credits.

---

# ASR · Nhận dạng tiếng nói

| Tổng quan | Speech Recognition |
| --- | --- |
| Kiến trúc | Âm thanh được chuẩn hóa về 16 kHz trước bước huấn luyện CTC và giải mã văn bản. |
| Kết quả thực nghiệm | [Nhật ký huấn luyện](src/training_log_extracted.csv) ghi nhận Train Loss giảm từ 1,956 xuống 0,945 trong ba epoch đầu. Val Loss ở ba epoch này là `N/A`. |
| Bắt đầu | Mở `notebooks/preprocess.ipynb` để kiểm tra đường dẫn dữ liệu, sau đó xem `train_ctc.ipynb` và `inference.ipynb` trong cùng thư mục. Cần chuẩn bị dữ liệu và checkpoint tương ứng. |

## Cấu trúc dự kiến

```text
model_ai_asr/
│
├── data/
│   ├── raw/                # Dữ liệu gốc (LibriSpeech, custom audio)
│   ├── processed/          # Dữ liệu sau khi resample 16kHz
│   └── manifests/          # CSV metadata (train.csv, dev.csv, test.csv)
│
├── notebooks/              # Jupyter notebooks cho R&D
│   ├── preprocess.ipynb
        data_explore.ipynb
│   ├── train_ctc.ipynb
│   └── inference.ipynb
│
├── src/
│   ├── data/
│   │   ├── dataset.py
│   │   └── tokenizer.py
│   │
│   ├── models/
│   │   ├── asr_model.py
│   │   └── utils.py
│   │
│   ├── train.py
│   ├── evaluate.py
│   └── inference.py
│
├── checkpoints/
│   └── best_model.pt
│
├── requirements.txt
└── README.md
    environment.yml

```
