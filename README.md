# RGB-D Railway Ballast Inspection

**Ellis Alagah | Graduate Research Assistant, Electrical and Computer Engineering | Marshall University**

Computer vision and 3D sensing research for automated railway infrastructure inspection. This portfolio highlights my work integrating RGB-D camera hardware with Python-based perception and inspection workflows.

## Project overview

Railway ballast provides support to the track structure. Traditional visual inspection can be time-consuming over long sections of track. Our collaborative research investigates how vehicle-mounted RGB-D cameras and computer vision can assist in identifying areas where ballast may be insufficient.

The project combines physical sensor integration, computer vision, depth processing and experimental evaluation in real-world railway environments.

## How the system works

```mermaid
flowchart LR
    A[RGB-D data acquisition] --> B[Image and depth processing]
    B --> C[Object detection and tracking]
    C --> D[Ballast inspection]
    D --> E[Visualization and evaluation]
```

| Technical area | Application |
| --- | --- |
| RGB-D sensing | Acquire color imagery and depth measurements with Intel RealSense cameras |
| Computer vision | Detect railway sleepers and identify regions of interest |
| Object tracking | Maintain consistent observations across consecutive frames |
| Depth processing | Analyze the geometry and condition of the track surface |
| Experimental evaluation | Assess inspection outputs and investigate factors affecting performance |

## My contributions

As a Graduate Research Assistant, my work spans hardware, software and experimentation:

- **Camera system integration:** Physically installed and configured Intel RealSense RGB-D cameras on the railway inspection hardware.
- **Sensor positioning and testing:** Evaluated camera mounting height, angle and field of view to improve track coverage and data quality.
- **Field data acquisition:** Participated in field testing, collected RGB-D data and investigated sensor connectivity and recording challenges.
- **Computer vision development:** Worked with oriented object detection, object tracking and depth-based analysis in Python.
- **Research evaluation:** Analyzed experimental outputs and investigated opportunities to improve the robustness of the inspection pipeline.

## Technical skills

| Category | Tools and techniques |
| --- | --- |
| Programming | Python |
| Computer vision | OpenCV, Ultralytics YOLO, oriented bounding boxes |
| Cameras and 3D sensing | Intel RealSense SDK, RGB-D acquisition, depth processing |
| Tracking and perception | Kalman filtering, region-of-interest extraction |
| Experimental engineering | Hardware configuration, field testing, troubleshooting, data analysis |

## Research status

This project is an ongoing collaborative research effort at Marshall University. This public portfolio provides a high-level overview of my contributions. Research source code, detailed algorithms, datasets, model weights, unpublished numerical results and unapproved media are not distributed here.

## About me

I am a master's student in Electrical and Computer Engineering at Marshall University with research interests in computer vision, robotics, 3D sensing and intelligent systems. I enjoy developing practical solutions that connect software, sensor hardware and real-world engineering applications.

[GitHub profile](https://github.com/ellisalagah-droid)
