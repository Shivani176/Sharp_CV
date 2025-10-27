# Project 1: Histogram and Filtering
Author: Shivani Kalal
Course: Computer Vision

------------------------------------------------------------
Overview
------------------------------------------------------------
This project implements key image processing techniques to explore
point operations, histogram manipulation, filtering, and anisotropic
diffusion. It connects mathematical concepts to hands-on coding and
visual analysis.

------------------------------------------------------------
File Structure
------------------------------------------------------------
/Project1
  ├── Part2_Project1.ipynb       # Histogram equalization, DoG, sharpening
  ├── Part3.ipynb                # Anisotropic diffusion
  ├── Project1_Report.pdf        # Final report with results & discussion
  ├── README.txt                 # Project documentation
  ├── code/                      # (submission requirement) runnable code copies
  │     ├── part_1.ipynb         # Perspective vs Orthographic (if included)
  │     ├── part_2.ipynb         # Histogram Equalization, DoG, Sharpening
  │     └── part_3.ipynb         # Anisotropic Diffusion
  ├── report/                    # (submission requirement) webpage report
  │     ├── page.pdf             # PDF print of the project webpage
  │     └── site_info.txt        # URLs of webpage + GitHub repo
  └── images/                    # Folder containing all images used
        ├── test1.png
        ├── test2.png
        ├── test3.png
        ├── test4.png
        ├── test5.png
        ├── test6.png
        ├── ct.png
        ├── moon.png
        ├── noisy test image 1.png
        ├── noisy test image 2.png
        ├── image.png
        ├── image_2.png
        └── Part2b.png

------------------------------------------------------------
Implemented Tasks
------------------------------------------------------------
Part 1: Perspective vs. Orthographic Projections
- Captured two photos (perspective + approximate orthographic).
- Overlayed lines and explained convergence differences.
- No code for Part 1. Results (images + explanation) are included directly in Project1_Report.pdf.


Part 2: Histogram Manipulation & Filtering
- (a) Histogram Equalization (required)
- (b) Creative Task (required)
- (c) Histogram Matching (optional, not implemented)
- (d) Derivative of Gaussian (required)
- (e) Image Sharpening (required)

Part 3: Anisotropic Diffusion (Graduate Requirement)
- Implemented Perona–Malik anisotropic diffusion with both conductance functions.
- Varied K and iteration counts to study effects.
- Compared against Gaussian smoothing.
- Report includes qualitative and quantitative (Sobel-based) analysis.

------------------------------------------------------------
How to Run
------------------------------------------------------------
Environment:
    pip install numpy opencv-python matplotlib scipy pillow

1) Open part_2.ipynb (or Part2_Project1.ipynb) in Jupyter/Colab.
   - Upload grayscale test images from the images/ folder when prompted.
   - Outputs: histograms, CDFs, DoG comparisons, sharpening results.

2) Open part_3.ipynb (or Part3.ipynb) for anisotropic diffusion.
   - Upload the noisy test images from the images/ folder.
   - Run cells to visualize diffusion under different parameters and compare with Gaussian.

------------------------------------------------------------
Submission Requirements (Important)
------------------------------------------------------------
Code:
- Submit your code inside the /code directory (part_1, part_2, part_3 as .ipynb or .py).
- Comment your code clearly.
- Do NOT release code publicly. No code should be pushed to GitHub.

Webpage Report:
- /report/page.pdf → PDF print of your GitHub Pages webpage.
- /report/site_info.txt → contains only:
    Webpage report URL
    GitHub repo URL (must be public, but should not contain any source code).

------------------------------------------------------------
Notes
------------------------------------------------------------
- All required tasks (Part 1, Part 2(a,b,d,e), Part 3) are completed.
- Optional Part 2(c) is not included.
- Display scaling is locked (vmin/vmax) for consistent comparisons in Part 2.
- Some console “Saving …” lines may appear in the report from Colab uploads (cosmetic only).

------------------------------------------------------------
References
------------------------------------------------------------
- Perona, P., & Malik, J. (1990). Scale-space and edge detection using anisotropic diffusion. IEEE PAMI.
- Course notes and assignment handouts.
