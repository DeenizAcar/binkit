# Bink It

Point your phone at a car, tap once, get its make and a rough price range. Everything runs on the phone. Android first, Flutter and TensorFlow Lite.

![Result card in English and Turkish](docs/screenshots/result-card.jpg)

*The app's real result screen, rendered with a drawn sample frame and sample predictions.*

**Status: in development.** The scan flow, privacy masking, result card and both languages are built and tested. The plate detector is in training and the make classifier has not been trained yet, so the app cannot recognise cars today. Model files are not in this repository.

## The rule that shaped it

A car scanner sees licence plates, so the app is built so that it cannot read them.

1. Every frame goes through a detector that only finds **where** a plate is. There is no OCR in the project.
2. That area is painted black in memory **before** the make classifier sees the frame.
3. If a plate fills more than 15% of the frame, the scan is refused.
4. If the detector is missing, the app does not scan at all. It never falls back to an unmasked frame.
5. Frames are not saved or sent. The release build asks for the camera permission and nothing else.

The flow lives in [`scan_pipeline.dart`](app/lib/features/scanner/scan_pipeline.dart), its tests in [`scan_pipeline_test.dart`](app/test/features/scan_pipeline_test.dart). When the classifier is unsure (under 60%) the card says so.

## Run it

```bash
cd app
flutter pub get
flutter test
flutter run
```

Training scripts and model contracts are in [`ml/`](ml/README.md), licences in [`docs/LICENSES.md`](docs/LICENSES.md), the privacy text in [`docs/PRIVACY.md`](docs/PRIVACY.md).

Made by Deniz Acar. Code written with Claude Code.
