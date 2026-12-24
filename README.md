# PageReader

PageReader is an Android prototype that helps blind and low-vision readers photograph printed pages and listen to them. It speaks short directions as you move the phone, takes a photo when the page is steady, and reads the text aloud.

The project started with newspapers. Two things make them difficult to read with a phone. A reader who can't see the preview needs to know **which way to move** when part of the page is missing. Once the page is in view, reading straight across the image can **mix two different articles**. PageReader tackles both problems on the device.

**Status** — Framing, capture, perspective correction, English OCR, reading order, and playback are implemented. Testing so far includes recorded device sessions and informal trials. There has been no formal accessibility study.

## Using PageReader

1. **Frame the page.** Point the rear camera at the document. Listen for one instruction at a time, such as “Move left,” “Move back,” or “Hold still.”
2. **Take the photo.** Hold the phone steady for automatic capture, or press either volume key to take the shot yourself.
3. **Listen and navigate.** During playback, volume up goes to the previous text block and volume down advances to the next. Tap a region to jump to it, or navigate the accessible regions with TalkBack.
4. **Retry if needed.** If the app asks for a retake, press volume up. If it can't find the page edges in the still photo, it announces that it will try reading the whole image.

## Build and run

Use Android Studio with the Android SDK 36.1 platform, the included Gradle wrapper, and an ARM Android device running Android 8.0 (API 26) or later. The build targets `arm64-v8a` and `armeabi-v7a`. Use a physical phone to test camera guidance, motion, and speech.

From the repository root, download the English OCR data before building. The script requires Bash and curl.

```bash
bash tools/fetch-tessdata.sh
```

**Choose a detector before installing.**

- **Color detector** — Works with the public checkout. If the neural model is missing or fails to load, the app automatically uses OpenCV's color-based detector.
- **YOLOv8n detector** — The custom page weights are excluded from Git. If you have the single-class, 256 × 256 ONNX export, place it at `app/src/main/assets/models/yolov8n_det_256.onnx` before building. A stock YOLOv8n model does not reproduce the results below.

With a phone connected and USB debugging enabled, run the following commands.

```bash
./gradlew :app:assembleDebug
./gradlew :app:installDebug
```

Open PageReader, grant camera access, and make sure an English text-to-speech voice is installed. For offline playback, choose a voice that works without a network connection. Check Logcat for `detector: YOLO` or `detector: colour fallback` to confirm which detector loaded.

## How it works

| Stage | Implementation |
| --- | --- |
| Find the page | CameraX supplies preview frames. OpenCV DNN runs the ONNX model to locate the page. Color segmentation then refines the rectangular prediction into page corners when the geometry is reliable. |
| Guide the camera | The guidance policy uses page position, clipped edges, and phone motion to choose one spoken instruction. It waits for a problem to persist before speaking so small movements don't trigger a stream of corrections. |
| Flatten the photo | The app detects corners again on the full-resolution still because the preview and still can have different crops. A four-point perspective transform produces a front-facing view. |
| Recognize text | Tesseract4Android runs English OCR locally. The app parses hOCR output into positioned text blocks and uses recognition confidence to decide when to suggest a retake. |
| Reconstruct reading order | Wide blocks such as headlines divide the page into horizontal bands. Within a band, the app groups overlapping blocks into columns and reads each column from top to bottom before moving right. |
| Play and navigate | The Kotlin player sends text to Android's speech engine. Jetpack Compose maps the text blocks back onto the page for touch and TalkBack navigation. |

Captured page images, OCR results, and reading positions are stored in app-private storage. Debug builds also include a session recorder for inspecting framing decisions. Use non-sensitive documents when sharing recordings or debug output.

## Training the page detector

I built a separate [capture app](collector/) to collect video frames under different lighting conditions, on different surfaces, and with the page partly outside the frame. Those partial views matter because they're often the point at which a reader needs guidance most.

The [annotation tools](tools/) include FastSAM proposals, a browser-based box editor, and contact sheets for review. I reviewed the annotations manually. The training target was the visible portion of the page, including boxes that touch the image border.

I fine-tuned a pretrained YOLOv8n detector for one class (`page`) over 150 epochs at 256 × 256 resolution. The dataset contained 725 frames split into 508 training, 145 validation, and 72 test frames.

### Internal evaluation

| Measurement | Result |
| --- | ---: |
| Final-epoch validation mAP@0.50 | 97.14% |
| Final-epoch validation mAP@0.50–0.95 | 87.07% |
| Test frames with a matching box among all predictions | 69/69 |
| Test frames where the highest-scoring ONNX box matched | 64/69 |
| Partially visible pages where the highest-scoring box matched | 39/44 |
| Empty frames with a false detection | 0/3 |

A match requires at least 0.50 intersection over union (IoU) with the annotated box. Both detector checks used a confidence threshold of 0.25.

**Why two scores?** The [checkpoint evaluator](tools/eval-model.py) looks for a matching box anywhere among the predictions. The app starts with the highest-scoring box. In a desktop OpenCV replay of the exported model, five partial-page frames had a matching box ranked below another prediction. In one frame, the detector ranked the carpet above the sheet of paper. This is a useful failure case for improving how the app chooses between candidates.

**Limits of the results.** The split was randomized by frame, so similar frames from a recording can appear in both training and evaluation. Only three test frames were empty, and some annotations need another review. These numbers measure box localization on this dataset. They don't establish OCR accuracy, successful capture rates, or how well people can use the app independently. The weights and evaluation images are outside this repository.

## Tests and development

```bash
# Local JVM tests
./gradlew :app:testDebugUnitTest

# Instrumented tests with an attached ARM device
./gradlew :app:connectedDebugAndroidTest
```

The [unit tests](app/src/test/java/com/pagereader/android/) cover guidance, capture quality, reading order, block labels, page coordinates, sentence splitting, and playback. The [collector](collector/) is a separate Android application and is excluded from the reader APK.

| Path | Purpose |
| --- | --- |
| [Android source](app/src/main/java/com/pagereader/android/) | Camera, detection, guidance, capture, OCR, playback, and UI |
| [Dataset preparation](tools/prepare-dataset.py) | Build YOLO image and label splits |
| [Label editor](tools/label-server.py) | Draw and correct bounding boxes in a local browser |
| [Session analysis](tools/analyse-session.py) | Inspect recorded camera guidance sessions |
| [Known issues](docs/known-issues.md) | Implementation notes and outstanding defects |

## Next steps

- Separate entire recording sessions across training and evaluation, and collect more empty backgrounds.
- Review partial-page labels and compare candidate selection strategies on the same frames.
- Measure transcription errors and column order against manually transcribed newspapers.
- Evaluate framing and reading with blind and low-vision participants under an appropriate study protocol.

## Background

I developed PageReader as part of an assistive technology research project with Dr. Pranjal Protim Borah at the InterACT Lab, School of Design, IIT Jodhpur. The earlier [Python prototype](https://github.com/RuhaanB6/computer-vision-aid) used DocLayout-YOLO and EasyOCR to let a reader select and hear individual regions. This repository contains the Android implementation.
