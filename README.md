# Parallel Video Processing System using MS-MPI

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![MPI](https://img.shields.io/badge/MPI-MS--MPI-green.svg)](https://learn.microsoft.com/en-us/message-passing-interface/microsoft-mpi)
[![Flask](https://img.shields.io/badge/Web-Flask-lightgrey.svg)](https://flask.palletsprojects.com/)
[![OpenCV](https://img.shields.io/badge/CV-OpenCV-orange.svg)](https://opencv.org/)

A distributed computing application designed to process video files and detect faces in parallel. By leveraging **MS-MPI** (via `mpi4py`), the system divides video frames among multiple CPU cores (processes), significantly reducing processing time compared to traditional sequential methods.

---

## 🏗️ Architecture

The system follows a **Master-Worker** architecture:

```mermaid
graph TD
    A[User / Flask Web App] -->|Upload Video| B(Master Process)
    B -->|1. Extract Frames| B
    B -->|2. Scatter Frames| C[Worker 1]
    B -->|2. Scatter Frames| D[Worker 2]
    B -->|2. Scatter Frames| E[Worker N]
    C -->|3. Process Face Detection| C
    D -->|3. Process Face Detection| D
    E -->|3. Process Face Detection| E
    C -->|4. Gather Processed Frames| B
    D -->|4. Gather Processed Frames| B
    E -->|4. Gather Processed Frames| B
    B -->|5. Reconstruct Video| F[Output Video]
    F -->|Download| A
```

## 🚀 Key Features

- **Distributed Frame Processing:** Dynamically partitions video data and distributes it across available CPU cores using MPI Scatter/Gather operations.
- **Real-time Face Detection:** Utilizes OpenCV's Haar Cascade classifiers for robust facial feature recognition.
- **Web-Based Dashboard:** A modern Flask interface for video management, task triggering, and performance visualization.
- **Performance Analytics:** Automated calculation of **Speedup** and **Execution Time** to demonstrate parallel efficiency.

## 🛠️ Technology Stack

- **Core:** Python 3.10+
- **Parallelism:** MS-MPI (Microsoft MPI), `mpi4py`
- **Computer Vision:** OpenCV (`cv2`)
- **Web Framework:** Flask
- **Frontend:** HTML5, CSS3 (Vanilla), JavaScript

## 📥 Installation

1. **Install MS-MPI:**
   Download and install the [MS-MPI SDK and Runtime](https://learn.microsoft.com/en-us/message-passing-interface/microsoft-mpi) from Microsoft.

2. **Clone the Repository:**
   ```bash
   git clone https://github.com/basitsocial-sys/Parallel-Video-Processing-using-MPI.git
   cd Parallel-Video-Processing-using-MPI
   ```

3. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## 🖥️ Usage

1. **Start the Web Interface:**
   ```bash
   python app.py
   ```
2. **Access the App:** Open `http://127.0.0.1:5000` in your browser.
3. **Process Video:** Upload an `.mp4` file. The backend will execute the MPI command:
   ```bash
   mpiexec -n 4 python main_mpi.py input.mp4 output.mp4
   ```

---

## 📊 Performance Analysis

The project demonstrates the core principles of **Amdahl's Law**. By increasing the number of processes (processes $N$), the execution time $T$ decreases as:

$$T_{parallel} \approx \frac{T_{sequential}}{N} + T_{overhead}$$

Where $T_{overhead}$ includes the time taken for frame extraction, MPI communication (Scatter/Gather), and video reconstruction.

---

## 📄 License
Distributed under the MIT License.
