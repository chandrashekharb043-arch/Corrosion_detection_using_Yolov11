# Corrosion Detection Dataset (YOLOv11)

A comprehensive dataset for detecting rust and corrosion in various objects using computer vision and deep learning techniques.

## Dataset Overview

This dataset contains **350 annotated images** specifically designed for training YOLOv11 models to detect rust and corrosion on different types of objects including cars, ships, pipes, tanks, airplanes, and various metal objects.

- **Dataset Version**: v1
- **Format**: YOLOv11
- **Classes**: 1 (Rust)
- **Total Images**: 350
- **License**: CC BY 4.0
- **Source**: [Roboflow Universe](https://universe.roboflow.com/khubab-ahmad/corrosion-detection-sozcd/dataset/1)

## Dataset Structure

```
Corrosion Detection.v1i.yolov11/
├── train/
│   ├── images/          # Training images (242 images)
│   └── labels/          # Training annotations in YOLO format
├── valid/
│   ├── images/          # Validation images (74 images)
│   └── labels/          # Validation annotations in YOLO format
├── test/
│   ├── images/          # Test images (34 images)
│   └── labels/          # Test annotations in YOLO format
├── data.yaml           # Dataset configuration file
├── README.dataset.txt  # Original dataset information
└── README.roboflow.txt # Roboflow export details
```

## Classes

| Class ID | Class Name | Description |
|----------|------------|-------------|
| 0 | Rust | Areas showing corrosion, rust, or oxidation |

## Dataset Statistics

- **Training Set**: 242 images (69.1%)
- **Validation Set**: 74 images (21.1%)
- **Test Set**: 34 images (9.7%)
- **Image Resolution**: 416x416 pixels (resized with stretch)

## Data Preprocessing

The following preprocessing steps were applied to each image:

- **Auto-orientation**: Pixel data auto-orientation with EXIF-orientation stripping
- **Resize**: Images resized to 416x416 pixels using stretch method
- **Format**: No additional image augmentation techniques were applied

## Getting Started

### Prerequisites

- Python 3.8+
- YOLOv11 (Ultralytics)
- PyTorch
- OpenCV

### Installation

```bash
# Install YOLOv11
pip install ultralytics

# Clone or download this dataset
git clone <your-repository-url>
cd "Corrosion Detection.v1i.yolov11"
```

### Training a Model

```python
from ultralytics import YOLO

# Load a model
model = YOLO('yolo11n.pt')  # or yolo11s.pt, yolo11m.pt, yolo11l.pt, yolo11x.pt

# Train the model
results = model.train(
    data='data.yaml',
    epochs=100,
    imgsz=416,
    batch=16
)
```

### Making Predictions

```python
from ultralytics import YOLO

# Load your trained model
model = YOLO('path/to/your/trained/model.pt')

# Run inference
results = model('path/to/your/image.jpg')

# Display results
for result in results:
    result.show()
```

## Sample Images

The dataset includes diverse scenarios of rust and corrosion:

- **Rusted Cars**: Various automotive parts showing corrosion
- **Rusted Ships**: Marine vessels with rust damage
- **Rusted Pipes**: Industrial piping systems with corrosion
- **Rusted Tanks**: Storage tanks and containers
- **Rusted Airplanes**: Aircraft components with rust
- **Rusted Objects**: Miscellaneous metal objects showing corrosion

## Annotation Format

Annotations are provided in YOLO format with the following structure:
```
class_id center_x center_y width height
```

Example annotation:
```
0 0.4699519230769231 0.5036057692307693 0.6971153846153846 0.9927884615384616
```

Where:
- `class_id`: 0 (Rust)
- `center_x`, `center_y`: Normalized center coordinates of the bounding box
- `width`, `height`: Normalized width and height of the bounding box

## Use Cases

This dataset is ideal for:

- **Industrial Inspection**: Automated detection of corrosion in manufacturing facilities
- **Infrastructure Monitoring**: Monitoring bridges, buildings, and structures for rust damage
- **Automotive Industry**: Quality control and maintenance scheduling
- **Marine Applications**: Ship hull inspection and maintenance
- **Research**: Computer vision research in defect detection and material science

## Model Performance Tips

For optimal results:

1. **Data Augmentation**: Consider adding rotation, brightness, and contrast augmentations
2. **Transfer Learning**: Start with pre-trained YOLOv11 weights
3. **Hyperparameter Tuning**: Experiment with learning rates, batch sizes, and epochs
4. **Multi-scale Training**: Train with different image sizes for better generalization

## Contributing

Contributions are welcome! Please feel free to:

- Report issues or bugs
- Suggest improvements
- Add more annotated images
- Share your trained models and results

## License

This dataset is licensed under **CC BY 4.0** (Creative Commons Attribution 4.0 International).

You are free to:
- Share — copy and redistribute the material
- Adapt — remix, transform, and build upon the material
- Commercial use is allowed

## Acknowledgments

- **Dataset Creator**: Khubab Ahmad
- **Platform**: [Roboflow Universe](https://universe.roboflow.com/)
- **Export Date**: October 13, 2024
- **Original Dataset**: [Corrosion Detection](https://universe.roboflow.com/khubab-ahmad/corrosion-detection-sozcd)

## Contact

For questions, issues, or collaboration opportunities, please:

- Open an issue in this repository
- Visit the [original dataset page](https://universe.roboflow.com/khubab-ahmad/corrosion-detection-sozcd/dataset/1)
- Check out [Roboflow's computer vision notebooks](https://github.com/roboflow/notebooks)

---

**Happy Training!**

*Built with love for the computer vision community*
