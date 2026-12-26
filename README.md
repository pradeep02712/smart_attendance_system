# Smart Attendance System

A Streamlit application that marks attendance from photographs: it detects faces with MTCNN, matches them against registered people using FaceNet embeddings, and writes the result to Excel with PDF export.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B?logo=streamlit&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-FaceNet-EE4C2C?logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-images-5C3EE8?logo=opencv&logoColor=white)

## Features

- Upload one or more group or individual photos (JPG, PNG) and mark everyone recognised
- Face detection with MTCNN and 512-dimensional embeddings from InceptionResnetV1 pretrained on VGGFace2
- Dated Excel attendance sheet with enrolment number, name, date and time
- PDF download of any saved sheet
- Uses a GPU automatically when one is available

## Architecture

```mermaid
flowchart LR
    R[("registered_faces/")] --> E["Embed registered faces<br/>at startup"]
    U["Uploaded photos"] --> D["MTCNN detection"]
    D --> F["FaceNet embedding"]
    E --> M{"Nearest neighbour<br/>L2 distance below 1.0?"}
    F --> M
    M -->|yes| X["Attendance/attendance_DD-MM-YYYY.xlsx"]
    M -->|no| N["Ignored as unknown"]
    X --> P["PDF export"]
```

No model is trained on your data. Recognition compares each detected face with the embeddings of the registered photos.

## Installation

```bash
git clone https://github.com/pradeep02712/smart_attendance_system.git
cd smart_attendance_system
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install streamlit facenet-pytorch torch opencv-python numpy pandas openpyxl pillow pyyaml reportlab fpdf
```

The pretrained FaceNet weights are downloaded on first run.

## Usage

1. Register people before starting the app, one folder per person named `EnrolmentNumber_Name`:

   ```text
   registered_faces/
   ├── 101_Asha/
   │   ├── front.jpg
   │   └── side.jpg
   └── 102_Ravi/
       └── front.jpg
   ```

   Use photos that contain exactly one face.

2. Start the app and open `http://localhost:8501`.

   ```bash
   streamlit run streamlit_app.py
   ```

3. **Mark Attendance**: upload photos and confirm.
4. **Download Attendance PDF**: choose a sheet and download it.

**Train Model** in the sidebar checks that a face can be detected in every registered photo and reports the result in the terminal.

## Project layout

| File | Role |
|---|---|
| `streamlit_app.py` | Web interface and PDF export |
| `attendance_system.py` | Embedding, matching and Excel output |
| `train_model.py` | Validation pass over registered photos |
| `train_config.yml` | Dataset path used by the validation pass |

## Limitations

- The app needs at least one registered face in `registered_faces/` to start.
- New registrations take effect after restarting the app.
- Each run on a given day replaces that day's sheet instead of appending to it.
- There is no liveness detection, so a printed photo can be recognised.

Face images and attendance records are personal data. Obtain consent and keep them out of version control.

## License

Apache 2.0. See [LICENCE](LICENCE).
