<a id="readme-top"></a>

<!-- PROJECT HEADER -->
<div align="center">
  <h3 align="center">Traffic Counter</h3>

  <p align="center">
    Counts vehicles in a motorway video and estimates the speed in each lane
    <br />
    <a href="#about-the-project"><strong>Explore the Documentation »</strong></a>
    <br />
    <br />
    <a href="https://github.com/belarminooO/traffic-counter/issues">Report Bug</a>
    ·
    <a href="https://github.com/belarminooO/traffic-counter/issues">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
        <li><a href="#features--key-highlights">Features & Key Highlights</a></li>
      </ul>
    </li>
    <li><a href="#processing-pipeline">Processing Pipeline</a></li>
    <li><a href="#lessons-learned">Lessons Learned</a></li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation--running-locally">Installation & Running Locally</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

---

<!-- ABOUT THE PROJECT -->
## About The Project

<div align="center">
  <a href="preview/demo.mp4"><img src="preview/demo.gif" alt="Traffic counter demo" width="800"></a>
  <br>
  <a href="preview/demo.mp4">Click here to watch/download the video demo »</a>
</div>

This repository contains **Traffic Counter**, an academic project developed from scratch in **2025** for the *Image and Vision Processing (Processamento de Imagem e Visão)* course at **[ISEL (Instituto Superior de Engenharia de Lisboa)](https://www.isel.pt/)**, in collaboration with **Miguel Ferreira**.

The primary goal of this project is to detect, follow and count vehicles with a fixed camera, using background subtraction and simple tracking instead of a neural network.

> [!NOTE]
> The notebook is written in Portuguese.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

### Built With

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

### Features & Key Highlights

**Automatic Background:** the median of about 40 frames removes the moving vehicles.

**Lane Analysis:** three polygons separate the lanes, each with its own average speed.

**Tracking:** detections in consecutive frames are linked by the distance between their centres.

<div align="center">
  <img src="preview/counting.png" alt="Vehicle count and speeds at the end of the video" width="480">
  <br>
  <em>Vehicle count and speeds at the end of the video</em>
</div>

**Results:** 13 vehicles are detected in the sample video.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- PROCESSING PIPELINE -->
## Processing Pipeline

```mermaid
flowchart LR
    V[Video] --> M[Median background]
    V --> D[Difference and threshold]
    M --> D --> K[Morphology]
    K --> R[Lane polygons] --> C[Contours]
    C --> T[Match by centre distance]
    T --> N[Count]
    T --> S[Speed estimate]
```

Speed is estimated from the movement in pixels, the frame rate of 25 fps and an approximate scale of 5 pixels per metre. The camera is not calibrated and perspective is not corrected, so the speeds are only indicative.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- LESSONS LEARNED -->
## Lessons Learned

* **The median is a strong tool:** it recovers the empty road from a busy video.
* **Regions reduce errors:** ignoring everything outside the lanes removes most false detections.
* **Calibration is essential:** a single scale is not enough for reliable speeds in a perspective view.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- GETTING STARTED -->
## Getting Started

### Prerequisites

* Python 3.10 or later
* Jupyter Notebook

### Installation & Running Locally

1. Clone the repository
   ```bash
   git clone https://github.com/belarminooO/traffic-counter.git
   cd traffic-counter
   ```
2. Install the packages
   ```bash
   pip install notebook opencv-python numpy matplotlib
   ```
3. Open the notebook
   ```bash
   jupyter notebook TP2.ipynb
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- USAGE -->
## Usage

Run all the cells of `TP2.ipynb`. The input video is included in the repository. A window opens with the detections; it needs a desktop environment.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- CONTACT -->
## Contact

Belarmino Sacate - [LinkedIn Profile](https://www.linkedin.com/in/belarmino-sacate-1b830037b/) - [GitHub Profile](https://github.com/belarminooO)

Project Link: [https://github.com/belarminooO/traffic-counter](https://github.com/belarminooO/traffic-counter)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [ISEL (Instituto Superior de Engenharia de Lisboa)](https://www.isel.pt/)
* [OpenCV documentation](https://docs.opencv.org/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
