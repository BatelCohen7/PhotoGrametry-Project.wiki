# Getting Started

## Prerequisites
- Python 3.7+
- OpenCV
- Numpy
- Scikit-Image
- tqdm

## Installation
1. **Clone the repository:**
   ```bash
   git clone https://github.com/YourUsername/YourRepository.git
2. **Navigate to the project directory:**
   ```bash
   cd YourRepository
3. **Install the required packages:**
   ```bash
   pip install -r requirements.txt

## Quick Start
1. **Extract Frames from Video:**
   ```bash
   python video2images.py input_video.mp4 output_frames --overlap_threshold 0.2 --height_threshold 50
2. **Create 3D Model from Images:**
   ```bash
   python run_images2model.py <baseDir> <imgDir> <binDir> <numImages> <runStep>

## Project Structure
* video2images.py: Extracts frames from video optimized for photogrammetry.
* run_images2model.py: Processes images to create 3D models using AliceVision.
* merge_point_clouds.py: Merges two point clouds using CloudCompare CLI.

For more detailed documentation, visit the Detailed Documentation page.
