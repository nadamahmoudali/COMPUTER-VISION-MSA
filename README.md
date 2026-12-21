# Computer Vision Projects – MSA University

**Nada** · CSE381 Computer Vision · MSA University · Fall 2026

In this repository I built **10 computer vision projects** from the course project catalog. Most of them use my own photos and videos. Every notebook is saved with its results, so you can open it on GitHub and see the outputs straight away.

## What each file does

| File | What it does (simply) |
|---|---|
| `01_LaneGuard_Ring_Road_Lane_Detector.ipynb` | Finds the road lanes in driving videos, shows how far the car is from the lane centre, and still works at night. |
| `02_SkyPano_Video_to_Panorama.ipynb` | Turns my sunset video into one wide panorama photo, plus a fun "little planet" version. |
| `03_CoinSense2_Heads_Tails_and_Coin_Ruler.ipynb` | Finds coins, tells heads from tails, and uses a coin as a ruler to measure other objects. |
| `04_CourtVision_Tactical_View_and_VAR.ipynb` | Turns a basketball court into a top-down view and checks if a shot was a 2-pointer or a 3-pointer. It also finds the court lines and painted areas in my own photo of an outdoor court. |
| `05_PlateRuler_Food_Sizer_and_Bake_Meter.ipynb` | Measures the croissant and muffin in the photo I took of my food at a café, using the plate as a ruler, and rates how baked the croissant is. |
| `06_ScanDoctor_Self_Calibrating_Document_Rectifier.ipynb` | Turns my angled photo of an exam paper into a flat, clean scan, separates my pen writing from the print, and reads QR codes and barcodes. |
| `07_NightLab_Camera_ISP_and_Colour_Lab.ipynb` | Rebuilds the steps a phone camera follows to make a photo, adds a night mode, and plays with the colours of my flowers photo. |
| `08_CampusAR_Poster_Tracking_and_Treasure_Hunt.ipynb` | Augmented reality on my MSA campus photo: 3D shapes stick to a poster, and there's a treasure hunt with signs on the lawn. |
| `09_Khatt_Arabic_Handwriting_Reader.ipynb` | Reads Arabic letters and words. It learned from computer fonts only, then tried to read my handwritten notebook. |
| `10_CrowdPulse_Crowd_Density_and_Safety_Monitor.ipynb` | Estimates how crowded my graduation photo is and marks the safe and overcrowded areas (faces are hidden for privacy). It also counts people in a video over time. |

## Folders
- `notebooks/`: the 10 projects with their results
- `scripts/`: the same code as plain Python files
- `data/`: the photos and videos the projects use
- `examples/`: some result images

## How to run
```bash
pip install -r requirements.txt
```
Then open any notebook. On Google Colab, upload the `data/` folder too. Notebook 06 also needs Tesseract (`apt-get install tesseract-ocr`), and notebook 09 needs `torch`, `arabic-reshaper` and `python-bidi`.

*Note: to protect people's privacy, the original graduation photo is not uploaded. Notebook 10 only shows the version with hidden faces.*

## Credits
Lane test videos: Udacity (MIT licence). Chessboard images and the pedestrian video: OpenCV samples. Arabic fonts: Google Fonts (Open Font License).

MIT License © 2026 Nada
