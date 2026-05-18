# LumiState: Retinex-inspired Illumination Decoupling in 4D Gaussian Splatting for Endoscopic Reconstruction


  Dai Sun ·
  Huhao Guan ·
  Kun Zhang ·
  Yanzhe Liu ·
  Xike Xie<sup>✉</sup> ·
  S. Kevin Zhou<sup>✉</sup>


**International Conference on Medical Image Computing and Computer-Assisted Intervention (MICCAI), 2026**

<p align="center">
  <a href="assets/pipeline.pdf">
    <img src="assets/pipeline.png" alt="LumiState Pipeline" width="100%">
  </a>
</p>

## Abstract
Reconstructing deformable 3D anatomy from endoscopic video is essential for surgical navigation and computer-assisted diagnosis, yet remains challenging under the extreme illumination variations inherent to endoscopic imaging.
Co-axial near-field illumination, specular reflections on wet tissue, and automatic exposure changes violate the photometric consistency assumption underlying 3D/4D Gaussian Splatting (3DGS/4DGS), causing per-frame illumination variations to be entangled  with Gaussian attributes, which degrades both geometry and  rendered appearance.
Existing approaches either assume distant illumination incompatible with the endoscopic near-field setting, or apply learned appearance corrections without physically grounded decomposition.
We propose LumiState, which integrates Retinex-inspired reflectance illumination decomposition into 4D Gaussian Splatting for dynamic endoscopic reconstruction.
LumiState decomposes each frame into a view-independent tissue reflectance image and a per-frame illumination map at the per-Gaussian level, ensuring that base Gaussians encode reflectance alone.
A two-stage training strategy and bright-channel prior further regularize the inherently ill-posed decomposition.
Experiments on the RLLS and EndoNeRF-EC benchmarks demonstrate state-of-the-art novel-view synthesis quality, with the largest gains under severe illumination variation, while enabling controllable illumination editing and temporally consistent reflectance rendering.


## Code
The code is currently being organized and will be released soon.

