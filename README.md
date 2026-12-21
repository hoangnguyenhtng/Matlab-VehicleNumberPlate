# MATLAB License Plate Recognition

An academic computer vision prototype that localizes a license plate in a still image, segments individual characters and recognizes letters and numbers using correlation-based template matching.

**Repository:** `vision-license-plate-recognition-matlab`  
**Technology:** MATLAB, Image Processing Toolbox, App Designer, template correlation  
**Visibility:** Public  

## Overview

The application uses classical image processing rather than a trained deep-learning detector. It includes a MATLAB App Designer project, prebuilt character templates and example test images.

## Processing pipeline

```mermaid
flowchart LR
    A[Input image] --> B[Grayscale and binarization]
    B --> C[Prewitt edges]
    C --> D[Candidate plate crop]
    D --> E[Connected-component filtering]
    E --> F[Template matching]
    F --> G[Plate text]
```

The current pipeline selects a candidate using the largest connected edge region, filters character components by size, orders characters for one- or two-row plates, correlates them with reference templates, and applies formatting heuristics.

## Requirements

- MATLAB with Image Processing Toolbox.
- MATLAB App Designer if opening the GUI project.
- The included `NewTemplates.mat` and supporting files in the repository root.

The exact minimum MATLAB release has not been established.

## Usage

Use the GitHub **Code** menu to copy the current clone URL, clone the repository, and open its root folder. Follow the environment and project-specific instructions below.

Open MATLAB and set the current folder to the repository root. To run the recognition function on one of the included sample images:

```matlab
plate = Plate_detection(fullfile('AnhTest', 'bien2.jpg'));
disp(plate);
```

When recognition succeeds, the function returns plate text and writes the cropped plate and character visualization to the MATLAB temporary folder as `cropped_plate.png` and `char_visualization.png`.

For the GUI, open [appGUI.mlapp](appGUI.mlapp) in MATLAB App Designer and run the application. The original app installer and MATLAB project files are also included.

## Repository structure

| Path | Purpose |
| --- | --- |
| [Plate_detection.m](Plate_detection.m) | Plate localization, character segmentation and formatting |
| [Letter_detection.m](Letter_detection.m) | Character template correlation |
| [NewTemplates.mat](NewTemplates.mat) | Saved template data used during recognition |
| [template_creation.m](template_creation.m) | Original template generation script |
| [Alpha/](Alpha/) | Character reference bitmaps |
| [AnhTest/](AnhTest/) | Sample test images |
| [appGUI.mlapp](appGUI.mlapp) | App Designer graphical application |

## Known limitations

- Largest-region localization is sensitive to background, rotation, lighting and plate size.
- Character recognition uses fixed reference templates and heuristic formatting; it is not a general OCR engine.
- No benchmark, accuracy guarantee or automated acceptance tests are provided.
- The template builder and classifier use different-looking indexing conventions; review their ordering before regenerating the supplied templates.
- Images with no valid candidate or no segmented characters may fail; explicit failure handling needs further work.

This project is intended for learning and experimentation. Use appropriately authorized images and avoid publishing vehicle information that should remain private.

## Tóm tắt tiếng Việt

Dự án học tập nhận dạng biển số xe từ ảnh bằng MATLAB: chuyển ảnh xám, phát hiện cạnh Prewitt, xác định vùng biển số, tách ký tự và so khớp với mẫu tham chiếu. Có GUI App Designer và ảnh thử có sẵn; chưa có bộ benchmark đánh giá độ chính xác trên dữ liệu thực tế.

## Verification checklist

Try the checked-in sample images first; compare predicted plate string with expected text and inspect cropped plate/character visualization. Document failed detection and segmentation rather than assuming OCR accuracy.

These are recommended verification steps, not a claim that this README update executed builds, tests or device integration. Record the environment, inputs and observed results before relying on the project.

## License and attribution

No root-level license file was found during this review. Do not assume permission to redistribute; retain original credits and check licenses in nested projects, external libraries and assets.
