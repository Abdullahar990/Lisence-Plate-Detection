# License plate reader

Finds license plates in a video, follows each one with ByteTrack and reads it with Tesseract OCR. The final text of a plate is the most common of 100 readings.

**More:** https://portfolio-zeta-flame-50.vercel.app/projects/license-plate

## Run it

Open `License_plate_Detection.ipynb` in Google Colab. Set the paths of your own video and plate-detection weights.

## Limits

- The detector weights and the training are not in this repo.
- No accuracy was measured.
