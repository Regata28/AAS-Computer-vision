# OCR Plat Nomor Kendaraan Menggunakan VLM

## Deskripsi

Program OCR plat nomor kendaraan menggunakan
Visual Language Model (VLM) melalui LM Studio.

Model:
- Qwen2.5-VL-3B-Instruct-GGUF

## Requirement

Python 3.10+

Install library:
pip install -r requirements.txt

## Menjalankan LM Studio

1. Load model VLM
2. Aktifkan Local Server
3. Pastikan API aktif pada:
## Menjalankan Program
python main.py

## Output

Program menghasilkan:

## Output

Program menghasilkan:

dengan kolom:

- image
- ground_truth
- prediction
- CER_score


## Evaluasi

CER dihitung menggunakan:

CER = (S+D+I)/N

Keterangan:

S = Substitution
D = Deletion
I = Insertion
N = jumlah karakter ground truth