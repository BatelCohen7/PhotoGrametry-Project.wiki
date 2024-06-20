# Detailed Documentation
## Video to Images Script (run_video2images.py)
### Overview
The script extracts 100 distinct frames from a video optimized for photogrammetry by ensuring minimal overlap and filtering based on the drone's height.

### Height Estimation
The `estimate_height_from_frame` function estimates the drone's height from a video frame using the apparent size of a reference object in the frame.

### Frame Selection Logic
The `select_100_distinct_frames` function handles the frame selection process. It iterates through each frame, estimating the height and filtering out frames below the height threshold. Selected frames are sampled to ensure distinctiveness based on SSIM scores and are saved to the output folder.

### Command Line Interface (CLI)
The main function sets up a CLI using the `argparse` library. It allows users to specify the video path, output folder, overlap threshold, and height threshold.

## Images to Model Script (run_images2model.py)
### Workflow Steps
1. 00_CameraInit: Initializes the camera for photogrammetry.
2. 01_FeatureExtraction: Extracts features from images.
3. 02_ImageMatching: Identifies which images should be matched.
4. 03_FeatureMatching: Finds correspondences between images.
5. 04_StructureFromMotion: Solves for camera positions and intrinsics.
6. 05_PrepareDenseScene: Undistorts images.
7. 06_CameraConnection: Creates camera connection files.
8. 07_DepthMap: Generates depth maps for each image.
9. 08_DepthMapFilter: Ensures depth consistency across all depth maps.
10. 09_Meshing: Creates the 3D mesh from the depth maps.
11. 10_MeshFiltering: Refines the mesh.
12. 11_Texturing: Applies texture to the 3D mesh.

## Merging Point Clouds Script (`run_merge_clouds.py`)
### Script Overview
The script automates the process of reading, processing, scaling, translating, normalizing, and aligning point clouds using CloudCompare.

### Detailed Explanation
1. **Reading Point Clouds:** Reads two point clouds from PLY files.
2. **Bounding Box Calculation:** Calculates the bounding box sizes of the point clouds.
3. **Scaling Point Clouds:** Scales the smaller point cloud to match the size of the larger one.
4. **Translation to Origin:** Translates the point clouds to the origin.
5. **Normalization using PCA:** Applies PCA to normalize the point clouds.
6. **Initial Alignment:** Aligns the point clouds using PCA transformation.
7. **Optional Coloring:** Colors the point clouds for visualization.
8. **Writing Point Clouds:** Writes the processed point clouds to temporary files.
9. **CloudCompare Alignment and Merging:** Uses CloudCompare to fine-tune alignment and merge the point clouds.

### Command Line Interface (CLI) Explanation
**CLI Arguments:**
* point_cloud_1: Path to the first point cloud file.
* point_cloud_2: Path to the second point cloud file.
* output_path: Path to the output file where the merged point cloud will be saved.
* --color_pc1: Optional argument to specify the color for the first point cloud in R,G,B format.
* --color_pc2: Optional argument to specify the color for the second point cloud in R,G,B format.
### Running the Script
**Example:**
 ```bash
 python run_merge_clouds.py model1.ply model2.ply merged_model.ply --color_pc1 255,0,0 --color_pc2 0,255,0