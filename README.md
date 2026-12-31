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

**Traffic Counter** watches a motorway through a fixed camera and answers three questions: how many vehicles passed, in which lane, and at what approximate speed.

Instead of a neural network, it uses an idea that is easy to understand: if the camera does not move, everything that is different from the empty road is a vehicle. The program first discovers how the empty road looks, by calculating the median of many frames. Then it compares each new frame with that image, finds the moving regions in each lane and follows them from one frame to the next.

The project was developed from scratch in **2025** for the *Image and Vision Processing (Processamento de Imagem e Visão)* course at **[ISEL (Instituto Superior de Engenharia de Lisboa)](https://www.isel.pt/)**, in collaboration with **Miguel Ferreira**.

<div align="center">
  <a href="preview/demo.mp4"><img src="preview/demo.webp" alt="Traffic counter: detections on the left and motion mask on the right" width="800"></a>
  <br>
  <a href="preview/demo.mp4">Click here to watch/download the video demo »</a>
</div>

> [!NOTE]
> The notebook is written in Portuguese.

### Built With

* ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
* ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
* ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
* ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
* ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

### Features & Key Highlights

**Automatic Background:** the median of about 40 frames removes the moving vehicles, so no photo of the empty road is needed.

**Motion Mask:** the difference to the background, a threshold and morphological operations show only what is moving.

**Lane Analysis:** three polygons separate the lanes, each with its own average speed.

**Tracking:** detections in consecutive frames are linked by the distance between their centres, so each vehicle keeps its number and is counted once.

<div align="center">
  <img src="preview/counting.png" alt="Vehicle count and speeds at the end of the video" width="640">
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
* **Tracking is matching:** counting is easy when each detection knows which vehicle it was in the previous frame.
* **Know the limits:** a fixed background fails when the light changes or the camera moves.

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

Belarmino Sacate

<img src="https://skillicons.dev/icons?i=linkedin" width="20" alt="LinkedIn"/> [LinkedIn Profile](https://www.linkedin.com/in/belarmino-sacate-1b830037b/)

<img src="https://skillicons.dev/icons?i=gmail" width="20" alt="Email"/> [belarmino.s.bs@gmail.com](mailto:belarmino.s.bs@gmail.com)

Project Link: [https://github.com/belarminooO/traffic-counter](https://github.com/belarminooO/traffic-counter)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [ISEL (Instituto Superior de Engenharia de Lisboa)](https://www.isel.pt/)
* [OpenCV documentation](https://docs.opencv.org/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
