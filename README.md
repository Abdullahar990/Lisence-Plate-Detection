# License plate reader

Finds license plates in a video, follows each one with ByteTrack and reads it with Tesseract OCR. The final text of a plate is the most common of 100 readings.

**More:** https://m-abdullah-ab.vercel.app/projects/license-plate

## Run it

Open `License_plate_Detection.ipynb` in Google Colab. `requirements.txt` lists the packages it imports; the Tesseract program must also be installed (`apt install tesseract-ocr`).

- Weights: your own plate detector, `license-plate-finetune-v1x.pt`, in the folder set by `DRIVE_DIR` (top of the notebook, default `/content/drive/MyDrive`).
- Video: your own video in `/content/`. Set `Video_path` to its name.

## Limits

- The detector weights, the training and the video are not in this repo.
- No accuracy was measured.
- GitHub Actions only checks that the code cells are valid Python (`pytest`). It does not run them.
