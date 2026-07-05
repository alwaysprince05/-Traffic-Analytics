# Traffic Analytics

Traffic Analytics is a Python video-processing project that detects vehicles in a road video, tracks them across frames, estimates their apparent size, and renders a live analytics dashboard alongside the output video.

## Dashboard Preview

![Dashboard preview](dashboard.png)

The image above shows the dashboard snapshot used in the project README. It highlights the traffic density chart and the vehicle size distribution panel from the analytics output.

## What it does
- Detects vehicles with YOLOv8
- Tracks objects with ByteTrack and assigns persistent IDs
- Draws vehicle bounding boxes and trajectory trails
- Builds a dashboard with traffic density and vehicle size distribution charts
- Exports a combined annotated video as `output.mp4`

## Requirements
- Python 3.8 or newer
- `video.mp4` as the input video
- `yolov8n.pt` in the project directory

Install the Python dependencies:

```bash
pip install ultralytics opencv-python numpy matplotlib
```

## Run

```bash
python main.py
```

The script reads `video.mp4`, processes each frame, and writes the result to `output.mp4`.

## Output Files
- `output.mp4` is the final annotated video
- `temp_density.png` and `temp_size.png` are temporary chart images generated during processing
- `dashboard.png` is the preview image for the README

## Project Structure
- `main.py` contains the detection, tracking, and dashboard logic
- `yolov8n.pt` is the YOLO model weight file used by the script
- `dashboard.png` is the dashboard preview image used in the README
- `README.md` documents setup and usage
- `LICENSE` contains the project license terms

## Notes
- The vehicle classes currently tracked are car, truck, bus, and motorcycle
- Bounding-box area is used as a simple proxy for size classification
- The dashboard is regenerated frame by frame, so processing is best done on a shorter or representative video clip
