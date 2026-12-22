# Image compression: Fourier against Haar wavelets

Two transform coders written in MATLAB, compared on three standard images at every compression ratio from 2 to 50.

[Project page](https://anirudhnbharadwaj.vercel.app/projects/compression) · [Report](report.pdf)

![SNR against compression ratio on the cameraman image](Outputs/Cameraman/Cameraman_snr_plot.png)

## Results

- **Haar leads on all three images**, by 6 to 14 dB SNR at a ratio of 2, and the curves draw together towards 50.
- **The two bases place their error differently.** Fourier spreads it across the image as ringing near edges, and
  Haar keeps it local in blocks.

| Original | Fourier, 25 to 1 | Haar, 25 to 1 |
|---|---|---|
| ![Original](Outputs/Cameraman/Cameraman_original.png) | ![Fourier](Outputs/Cameraman/Cameraman_fourier_cr25.png) | ![Haar](Outputs/Cameraman/Cameraman_haar_cr25.png) |

## Method

Each transform keeps the largest coefficients and discards the rest. The Haar transform and its inverse are
implemented directly, with six decomposition levels on 256 × 256 images.

## Running it

Set the image paths at the top of [`main.m`](main.m) and run it in MATLAB. Plots and compressed images are written
to `Outputs/`.

| Path | Contents |
|---|---|
| `compimFourier.m`, `compimHaar.m` | The two coders |
| `haar2dL.m`, `ihaar2dL.m` | Multilevel Haar transform and inverse |

Course project for EEL 5820 Image Processing, University of Central Florida, 2025.
