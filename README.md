# PCB solder joint measurement

**Computer vision · University team project · VNU University of Engineering and Technology**

We used YOLOv8n-seg to isolate individual solder joints in PCB images and estimate their dimensions. The measurement method depends on the shape of the joint.

| Joint shape | Measurement | Method |
| --- | --- | --- |
| Elongated | Width | Use principal component analysis (PCA) to identify the short axis of the segmentation mask and measure its extent along that axis. |
| Round | Diameter | Fit the smallest circle enclosing the mask and double its radius. |

[View the project files and sample results on Google Drive](https://drive.google.com/drive/folders/1ktP7es0iN4yv8NB403Ph4fmjnWOYn3PB?usp=drive_link)

## Experiment

We used 339 PCB images from Roboflow with COCO segmentation annotations. The training configuration used 640 × 640 inputs and 100 epochs.

## How to read the code

| Stage | Files |
| --- | --- |
| Prepare annotations and data splits | `split_coco_train_val.py`, `convert_rf_coco_to_yolo_seg.py` |
| Train and run segmentation | `train_seg.py`, `infer_seg.py` |
| Measure joint width and diameter | `measure_solder_width.py`, `measure__solder_diameter.py` |

## Reviewing the results

Compare the input image (`test.jpg`) with the width overlay (`solder_width_result.png`) and the measurement table (`solder_measurements.csv`). Check whether each mask follows the solder boundary. A merged mask can inflate the width, and a single outlying pixel can enlarge the enclosing circle.

## Measurement limits

Image dimensions are in pixels unless the camera setup has been calibrated. To validate physical dimensions, use a reference target in the PCB plane and compare the measurements with independently measured joints.

## Credits

Student team: Trần Thái Bình, Hàn Nguyên Trường and Nguyễn Quang Sáng. Dataset source: Roboflow.
