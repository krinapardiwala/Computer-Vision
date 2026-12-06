# Computer Vision

Notebooks on classical computer vision, built with OpenCV and Python. The focus is on understanding how each operation works, from basic image manipulation to camera calibration.

## Contents

### OpenCV Basics

Fundamental and intermediate image processing techniques using OpenCV and Matplotlib.

**Topics covered:**

- Loading images and converting between BGR, RGB, and grayscale
- Image shape, resizing, flipping, and cropping a region of interest
- Drawing rectangles and circles on images
- Binary thresholding and morphological operations (erosion)
- Smoothing and noise reduction with average, Gaussian, and median blur
- Edge detection with the Canny algorithm
- Color segmentation in HSV space using masks and bitwise operations
- Brightness and contrast adjustment, including handling pixel overflow with `np.clip`
- Bitwise operations (AND, OR) to combine two images

### Camera Calibration

End-to-end camera calibration pipeline using a chessboard target (9 x 6 inner corners, 30 mm squares) and 20 images at 1280 x 960 resolution.

**Pipeline:**

- Detecting chessboard corners with `cv2.findChessboardCorners`
- Refining corners to sub-pixel accuracy with `cv2.cornerSubPix`
- Estimating the camera matrix, distortion coefficients, and per-image rotation and translation vectors with `cv2.calibrateCamera`
- Evaluating accuracy with per-image reprojection error
- Removing lens distortion with `cv2.undistort` and `cv2.getOptimalNewCameraMatrix`
- Saving and reloading calibration results as a `.npz` file

**Results:**

- Chessboard detected in 20 out of 20 images
- Mean reprojection error of 0.1328 pixels, well below the 0.5 pixel threshold generally considered good
- Focal length of fx = 1049.61 px and fy = 1049.38 px, nearly equal, which indicates square pixels
- Principal point at (645.24, 478.28) px, close to the image center of (640, 480)
- Radial distortion k1 = -0.28276, indicating barrel distortion that is corrected in the undistorted output
- Tangential distortion close to zero, indicating the lens is well aligned with the sensor
- Board distance from the camera ranged from about 460 mm to 935 mm
