> Archive note: These are the original calibration-run notes. The inventory and regeneration commands describe the source calibration repository. Selected figures and the overlay video are preserved in this portfolio under `assets/images/projects/lidar-camera-calibration/`; this directory preserves the run summary and console log. The raw dataset and figure-generation code are not included in this archive.

# Camera–LiDAR calibration: method and figure guide

This folder holds the figures for presenting the calibration pipeline in this repository, and this document explains each figure and the method behind it. Every figure comes from running the pipeline on the **default dataset with the default arguments**, so the numbers here match what `finalLidarCameraCalibration.py` prints.

- **Dataset:** `data/IDD-fresh/calib_border_reflective/rosbag2_2026_05_22-16_05_38_0`
- **Frames:** 100 to 390, which is 291 image/scan pairs matched by filename
- **Camera:** `forward`, 2048 × 1536
- **LiDAR:** 128 × 1024 returns per scan
- **Intrinsics:** `threeCamOuts/rosbag2_2026_05_22-16_05_38_0_charuco_intrinsics.json`

The figures are plain: white background and no slide titles or paragraphs, so a presentation can supply its own. Wherever a figure needs one example frame, it uses **frame 138**. The script picked it automatically as a frame with a clean LiDAR fit, low reprojection error and the board near the image centre.

---

## Folder contents

| File | Content |
|---|---|
| `01`–`21 *.png` | Figures, numbered in presentation order (200 dpi, white background) |
| `17b_lidar_on_image_fullres.png` | The LiDAR overlay at the camera's native 2048 × 1536 resolution |
| `22_lidar_overlay_sequence.mp4` | 9 s clip (H.264, 1024 × 768): the calibrated overlay across the sequence |
| `panels/09a…09f *.png` | The six LiDAR 2-D processing steps as separate square images, for build-up slides |
| `data/summary.json` | Every number quoted in this document |
| `data/pipeline_log.txt` | The full console log of the pipeline run |
| `generate_assets.py` | Regenerates everything above |

### Colour conventions used in every figure

| Item | Colour |
|---|---|
| Left circle **L** | blue |
| Right circle **R** | orange |
| Top circle **T** | green-teal |
| Bottom circle **B** | dark grey |
| Coordinate axes x / y / z | red / green / blue |
| Excluded or removed points | light grey |
| Rejected points or frames | red |
| Magnitudes (error, reflectivity, depth) | yellow → purple ramp, always with a colour bar |

Each circle colour is always paired with its letter, so the figures also read correctly in greyscale or for colour-blind viewers.

### Regenerating

```bash
# from the repository root's parent (where data/ lives), in an env whose OpenCV
# still has cv2.aruco.interpolateCornersCharuco (e.g. the `tgpu` conda env):
python calibration_pipeline/assets/generate_assets.py            # everything (~60 s)
python calibration_pipeline/assets/generate_assets.py --only 09 16
```

The script reuses the repository's own functions (`cluster2DpointsLimits`, `fitBoardPose3D`, `imageStuff`, `finalLidarCameraCalibration`). It writes only inside `assets/`, and the pipeline's own NPZ/JSON outputs are switched off. The `calib` env's OpenCV 4.13 build lacks `interpolateCornersCharuco`, so `finalLidarCameraCalibration.py` fails in that env.

---

## 1. Overview

**`01_pipeline_overview.png`**: the whole method on one page. Two independent lanes process each frame:

- **Camera lane.** Finds the board's pose from its ChArUco markers, then predicts where the four circle centres must appear in the image.
- **LiDAR lane.** Finds the same four circle centres in 3-D from their high reflectivity.

A frame is used only if both lanes succeed. Every surviving frame adds four 3-D ↔ 2-D correspondences, and one rigid transform **T camera ← LiDAR** is then fitted to all of them.

The key idea is that **the circles are never detected in the image**. Their pixel positions come from the marker-based board pose, while the LiDAR measures them directly. One board therefore gives each sensor a feature it measures well.

---

## 2. The calibration target

**`02_calibration_target.png`** has two panels. The left panel is the board model the code assumes, in ChArUco coordinates. The right panel is the real camera image of frame 138, warped onto the board plane using the estimated ChArUco pose, with the same model outlines drawn on top.

- **Board.** 0.96 m square, with a printed 9 × 9 ChArUco area of 0.90 m (10 cm squares, 7 cm `DICT_5X5_1000` markers) inside a 3 cm yellow retro-reflective border.
- **Circles.** Four retro-reflective circles of Ø 24 cm. Their centres sit 0.30 m left, right, above and below the board centre, so L–R and T–B are both 0.60 m.
- **Markers.** Only 20 markers are printed, with IDs 0–19. The other 20 slots of a standard 9 × 9 ChArUco board lie under the circles.
- **Two coordinate frames on one board:**
  - **ChArUco frame:** origin at the top-left chessboard corner; x right, y down, z into the board.
  - **Reflective frame:** origin at the board centre; x right, y up, z out of the board, towards the sensors. The two are related by a fixed transform: flip y and z, and offset by (0.45, 0.45) m.
- **What the right panel shows.** The model's marker and circle outlines land on the real ones, which confirms the board geometry hard-coded in the pipeline.

Marker labels in the left panel read *printed ID → board slot*, for example `7→12`.

---

## 3. Camera intrinsics

The intrinsics are an input to this pipeline. They come from a separate ChArUco intrinsic calibration (the JSON in `threeCamOuts/`), which used 401 images and reached an overall reprojection RMS of 0.115 px.

| Parameter | Forward camera |
|---|---|
| fx, fy | 1870.8, 1870.3 px |
| cx, cy | 1058.6, 752.4 px |
| k1, k2, k3 | −0.375, 0.279, −0.264 |
| p1, p2 | 3.0 × 10⁻⁴, 3.3 × 10⁻⁴ |
| Field of view (through the distortion model) | 63.7° × 47.4° |

**`03_camera_intrinsics.png`**
- **Left panel:** how far each sensor pixel moves when undistorted, as colour plus arrows. The shift is about 0 px at the centre and over 200 px near the corners, which is strong barrel distortion.
- **Right panel:** the radial shift from the centre towards a corner.
- **Hatched corners:** about 2.5 % of the sensor. The fitted polynomial *folds over* there (it stops being monotonic beyond a normalised radius of ≈ 0.665, about 42° off-axis), so those pixels cannot be undistorted. When projecting LiDAR points, the figures therefore drop any point outside a safe cone. Otherwise `projectPoints` can wrap points from behind the field of view back into the image.

**`04_undistortion.png`**
- **Left:** the raw frame with straight pinhole-image lines mapped through the distortion model, so they bow outward.
- **Right:** the same frame undistorted, where those lines are straight and the sensor border bends inward.
- The pipeline itself never undistorts images. It passes K and the coefficients to `solvePnP` and `projectPoints`.

---

## 4. Camera lane: board pose and circle targets (`imageStuff.py`)

**`05_aruco_marker_ids.png`**: every ArUco marker found in frame 138.
- **Outline:** teal.
- **White number:** the printed ID.
- **Teal `→ n`:** the slot the ID is remapped to in the virtual 9 × 9 board (`ID_MAP`).
- **Yellow dot:** marker corner 0, which shows the marker's orientation.

All 20 markers were found in all 291 frames. IDs outside the map are discarded. This drops two false detections (IDs 668 and 673), each in one frame.

**`06_charuco_pose.png`**: the step from markers to targets.
1. **Corners:** the chessboard corners between detected markers are interpolated (`interpolateCornersCharuco`). Frame 138 gives 20 of the 64 inner corners. The dots are coloured by reprojection error; the white numbers are corner IDs.
2. **Pose:** `solvePnP` gives T camera ← charuco, drawn as red/green axes at the board origin. Reprojection RMSE is 0.139 px in this frame.
3. **Targets:** the known circle centres are projected with that pose, giving the L/R/T/B target pixels (crosses). The rings are the projected 24 cm outlines and the yellow line is the projected 0.96 m board edge. They sit on the real circles and border, which is a visual check of the pose.

A frame needs at least 8 corners and a pose reprojection RMSE of at most 1.5 px.

**`07_camera_pose_sequence.png`**: the camera lane across all 291 frames.

| Quantity | Range over the sequence |
|---|---|
| Pose reprojection RMSE | median 0.103 px, max 0.253 px |
| Board distance | 2.77–3.50 m |
| Lateral offset | −0.93 to +0.19 m |
| Tilt to the optical axis | 0–26° |

No frame fails on the camera side.

---

## 5. LiDAR lane: from a scan to four 3-D centres (`cluster2DpointsLimits.py`, `fitBoardPose3D.py`)

**`08_lidar_scan_and_crop.png`**
- **Left, bird's-eye view of one scan.** The 131,072 returns are coloured by reflectivity (darker means more reflective). The panel also marks the fixed crop box (x −2…3 m, y −5…−1 m, z −1.8…2.1 m), the LiDAR origin and the camera's 64° horizontal field of view, the last derived from the final extrinsics.
- **Top right, crop box seen from the sensors.** Ordinary returns from the board face and the two people holding it are grey. The retro-reflective returns are coloured.
- **Bottom right, reflectivity histogram of the crop.** Keeping only returns above **75** leaves just the border tape and the four circles: 618 points in frame 138.

**`09_lidar_board_2d_steps.png`** (also available as six separate panels in `panels/09a`–`09f`). Each step uses the code's default parameters.

1. **PCA projection.** Project the retro points onto their best-fit plane (the first two principal axes), giving board-plane coordinates (u, v).
2. **Align & orient.** Rotate by the minimum-area rectangle's angle so the board is axis-aligned, then flip signs so +y is world-up.
3. **Border removal.** Drop points within 4 cm of the 1st/99th-percentile extent. That removes the border tape and leaves the circles.
4. **DBSCAN.** Cluster the remaining points with eps = 5 cm and min_samples = 4.
5. **Robust centre & radius gate.**
   - Each cluster's centre is its median, re-computed from only the points within 16 cm of it. Points beyond that are dropped (red ×).
   - A cluster is rejected if it has fewer than 10 points, a width or height under 4 cm, or an aspect ratio above 4.
   - The solid ring is the 12 cm design radius; the dashed ring is the 16 cm accept radius.
6. **Assign L/R/T/B.** Take the four clusters with the most points. The extremes in x give L and R, and the extremes in y give T and B. The measured spacings in frame 138 are 60.5 cm and 60.1 cm.

Panels 2–6 are mirrored in x so the board reads as the sensors see it. In the code's own board frame, L has the largest x.

Circle clusters measure about 24 × 19 cm instead of 24 × 24 cm. Each circle is crossed by only 4–5 scan lines about 3 cm apart, so the vertical extent is under-sampled. The median centre stays usable because the sampling is roughly symmetric.

**`10_lidar_clusters_3d.png`**
- **Left:** the crop box in 3-D, showing the board and both people.
- **Right:** the board close-up.
- **What is drawn:** each cluster in its role colour, the removed border in grey, and the 24 cm circles lifted back onto the plane. Also the plane axes: board-x red, board-y green, normal blue. The 2-D centres lifted back to 3-D are the four LiDAR measurements per frame.

**`11_lidar_board_pose_fit.png`**: the rigid fit of the ideal four-point cross (±0.30 m) to the detected centres, using Kabsch/SVD. This gives T LiDAR ← reflective.
- **Left:** detected centres as filled dots; the fitted model as open rings, the white cross and the coloured circles; the reflective frame axes.
- **Top right:** residual per centre (RMSE 2.2 mm in frame 138).
- **Bottom right:** measured minus model distance for all six centre pairs.

**`12_lidar_fit_quality.png`**: the LiDAR quality gate across the sequence. A frame passes if its board-pose RMSE is ≤ 20 mm and every pair distance is within 40 mm of the model.

- **Result:** 282 of 291 frames pass. Accepted frames have a median RMSE of 8.0 mm and a median worst-pair error of 16 mm.
- **Rejected frames:** 192–197, 319, 320 and 385 (red dots).
- **Inset, the worst frame (192).** The left circle returned far fewer points than usual (34 instead of ~90), and DBSCAN split it into two fragments of 24 and 10 points. L landed on a fragment about 6 cm inside its true position, so L–R measured 54 cm instead of 60 cm and the spacing check rejected the frame. The camera image of that frame shows an unobstructed board.

---

## 6. Fusion: estimating T camera ← LiDAR (`finalLidarCameraCalibration.py`)

**`13_transform_chain.png`**: the four frames and how they connect.
- **Per frame:** T camera ← charuco comes from `solvePnP` and T LiDAR ← reflective from the Kabsch fit.
- **Fixed:** T charuco ← reflective, from the board design.
- **Unknown:** T camera ← LiDAR, the same in every frame.

Two ways to use this:

1. **Close the loop per frame** (the *pose-pair* estimate):
   `T cam←lidar = T cam←charuco · T charuco←refl · (T lidar←refl)⁻¹`.
   This gives one candidate per frame. Rotations are averaged and translations take the median.
2. **Fit all frames at once.** For centre *j* of frame *i*, the residual is
   `r_ij = π(K, D, T cam←lidar · P_ij) − p_ij`,
   where P_ij is the LiDAR centre, p_ij is the ChArUco-derived target pixel, and π is OpenCV's distorting projection. The six pose parameters (Rodrigues rotation and translation) minimise Σ ρ(‖r_ij‖²).

**`14_correspondences.png`**: the correspondence set, 282 frames × 4 centres = 1128 points.
- **Left:** all target pixels over a faded frame.
- **Right:** the LiDAR centres from above (with the LiDAR and camera positions) and as seen from the sensors.
- **Coverage:** the board stayed 2.8–3.5 m away and within image columns 603–1597 and rows 513–1016 of 2048 × 1536. Poses closer, farther, higher and lower are not represented.

**`15_optimization.png`**: per-point reprojection error at each stage, with the 6 px cut marked.

| Stage | Settings | RMSE |
|---|---|---|
| Start A: EPnP-RANSAC | 2000 iterations, 8 px threshold, 720 RANSAC inliers | 7.44 px |
| Start B: pose-pair mean | | 7.60 px |
| Robust least squares | soft-L1 loss, f_scale = 3 px | 7.28 px |
| Final least squares on the 547 points within 6 px | | 4.03 px on those points; 7.31 px on all 1128 |

- **Convergence:** both starts converge to the same pose (differences below 10⁻⁸ ° and 10⁻⁶ mm). The pose-pair start was selected on the inlier-RMSE comparison.
- **Inlier cut:** the inlier set is fixed after the robust step. That is why a few kept points end above 6 px and a few excluded ones below it.

---

## 7. Results

**`16_reprojection_overlay.png`**: frame 138 under the final transform.
- **What is drawn:** LiDAR border points (yellow) and circle points (role colour) projected into the image, with the camera targets (white +) and projected LiDAR centres (rings).
- **Errors:** 1.9 / 4.2 / 2.3 / 2.2 px for L / R / T / B; the frame RMSE is 2.78 px.
- **Zoom panel:** the R circle.
- **Scale:** at 3.3 m, 1 px ≈ 1.8 mm on the board.

**`17_lidar_on_image.png`** (full resolution in `17b`, animated in `22_lidar_overlay_sequence.mp4`): the entire scan projected into the camera, coloured by depth. This is the clearest qualitative check. The scan lines stop at the board edge and fill the circles, depth jumps follow the people's silhouettes, and the building's roofline and wall corner line up.

**Final extrinsics** (also in `data/summary.json`):

```
T_camera_lidar =
  [ -0.99935   0.03585   0.00366   0.05322 ]
  [ -0.00385  -0.00526  -0.99998  -0.28064 ]
  [ -0.03583  -0.99934   0.00539  -0.45201 ]
  [  0         0         0         1       ]
```

| Quantity | Value |
|---|---|
| Translation t (m) | (+0.053, −0.281, −0.452) |
| Rotation, Euler xyz | (−89.69°, +2.05°, −179.78°) |
| Rodrigues rvec | (+0.0353, +2.1956, −2.2074) |
| Camera centre in the LiDAR frame | (+0.036, −0.455, −0.278) m: 46 cm towards the board and 28 cm below the LiDAR |
| Camera optical axis in the LiDAR frame | (−0.036, −0.999, +0.005): the camera looks along LiDAR −y |
| Reprojection RMSE | 4.03 px on 547 inliers; 7.31 px on all 1128 points (median 6.18 px) |

**`18_per_frame_error.png`**: per-frame RMSE, the per-frame mean residual (du, dv), and how many of each frame's four centres were inliers. Lines break where rejected frames leave gaps.

**`19_pose_pair_consistency.png`**: how far each single-frame pose-pair estimate lies from the pooled solution. The median is 0.81° in rotation and 31 mm in translation. Four points per frame give a noisy individual estimate, and pooling 282 frames averages it out.

---

## 8. Error analysis: what limits the result

**`20_residual_field.png`**
- **Left:** every residual as an arrow from target to projected centre, magnified ×8 and coloured by size.
- **Right:** residuals split by circle, each with its mean (black arrow ×2.5).
- **Per-circle means are small,** 1–2 px. Removing them lowers the RMSE only from 7.31 to 7.09 px.
- **Vertical scatter (σ 6.3 px) is wider than horizontal (σ 3.7 px),** consistent with the coarse vertical sampling described in section 5.

**`21_residual_diagnosis.png`**
- **What is tested:** each frame's four residuals were averaged into one per-frame shift. That shift was compared with how fast the board was moving in the image (central difference of the target centroid between neighbouring frames).
- **Size of the shift:** it has an RMS of 4.4 px. Removing it lowers the RMSE from 7.31 to 5.87 px (5.63 px if the per-circle means are removed too), so it is the largest single component of the error.
- **Horizontal link to motion:** the horizontal shift follows the board's horizontal speed, r = −0.69, slope −0.107 px per (px/frame). At the 103 ms frame period, that matches the LiDAR sampling the board about 11 ms before the camera exposure.
- **No vertical link** (r = −0.11), as expected, since the board mostly moved sideways.
- **Timestamps are not the cause:** a shift predicted from the per-frame camera–LiDAR timestamp gaps in `manifest.csv` (board speed × gap) does not match the observed one (r ≈ −0.16). The offset therefore looks like a consistent sampling delay rather than per-frame stamp jitter.

## 9. Limitations and next steps

- **Motion and timing.** The board was hand-held and moving, and section 8 shows that motion is the largest part of the remaining error. Holding the board still for each capture should reduce it. So should compensating each LiDAR point with its own timestamp, since every `.npz` carries a per-point `t` field.
- **Pose diversity.** All frames are at 2.8–3.5 m and in a horizontal band of the image. Adding near, far, high and low board positions would constrain the extrinsics better, especially translation along the viewing direction.
- **Vertical sampling.** Each circle spans only 4–5 scan lines. Larger circles, or a closer board, would give finer vertical centres.
- **Inlier rate.** Only 48 % of points fall within the 6 px cut. That reflects the motion shift above rather than gross outliers, so improving data capture matters more than tuning the threshold.
- **Lens model.** The distortion polynomial cannot be inverted in the extreme corners (2.5 % of the sensor). Points projected there should be ignored, as these figures do.
