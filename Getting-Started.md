# Getting Started

## Prerequisites
Before you begin, ensure you have the following tools installed:
- Python
- Meshroom/AliceVision
- MeshLab (Optional, for viewing PLY point files)
- CloudCompare

## Installation
1. Clone the project repository:
     ```bash
     git clone [https://github.com/tomergozlan/Photogrammetry]
     cd [repository folder]

2. Install the required Python libraries:
     ```bash
     pip install -r requirements.txt

## Running the Project
### Video to Images
  Extract frames from video using the `run_video2images.py` script:
     ```bash
     python run_video2images.py video_path output_folder --overlap_threshold 0.2 --height_threshold 50

 Example:
     ```bash
     python run_video2images.py input_video.mp4 output_frames --overlap_threshold 0.2 --height_threshold 50

### Images to Model
 Generate 3D models from images using the `run_images2model.py` script:
     ```bash
     python run_images2model.py <baseDir> <imgDir> <binDir> <numImages> <runStep>

Example:
     ```bash
     python run_images2model.py /path/to/baseDir /path/to/imgDir /path/to/binDir 100 runall

### Merging Point Clouds
 Merge point clouds using the `run_merge_clouds.py` script:
     ```bash
     python run_merge_clouds.py <point_cloud_1> <point_cloud_2> <output_path> [--color_pc1 <R,G,B>] [--color_pc2 <R,G,B>]

Example:
     ```bash
     python run_merge_clouds.py model1.ply model2.ply merged_model.ply --color_pc1 255,0,0 --color_pc2 0,255,0
