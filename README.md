# MRI Motion Artifact Reduction Using Direct and Residual U-Net

## Project Overview

This experiment investigates deep-learning-based reduction of simulated
motion artifacts in brain MRI images using two approaches:

1. Direct U-Net restoration
2. Residual U-Net restoration

Both models use a 2D U-Net architecture and are evaluated against
motion-corrupted MRI inputs using quantitative image-quality metrics.

## Dataset and Experimental Setup

- Dataset: IXI Tiny
- Selected subjects: 20
- Random selection seed: 42
- Training subjects: 14 (616 slices)
- Validation subjects: 2 (88 slices)
- Test subjects: 4 (176 slices)
- Input/output tensor size: 1 x 1 x 64 x 96
- Original image crop: rows 4:59, columns 6:89
- Intensity normalization: 1st to 99.5th percentile of nonzero voxels

The test subjects were:

- IXI112-Guys-0735
- IXI140-Guys-0787
- IXI285-Guys-0857
- IXI492-Guys-1022

## Motion Artifact Simulation

Motion corruption was simulated using:

- Independent rotations between -5 and +5 degrees
- Translations between -10 and +10 voxels
- Two to four movement states
- Phase-encoding k-space slab replacement
- Fourier transform and inverse Fourier transform processing

These are simulated artifacts; the experiment does not constitute
clinical validation on real patient motion.

## Model Architecture

Both models use the same U-Net architecture and have 7,765,409
trainable parameters.

Encoder channels:

- 32
- 64
- 128
- 256

Bottleneck channels: 512

The convolution blocks use two convolution, batch-normalization,
and ReLU sequences.

Input and output tensor shape: 1 x 1 x 64 x 96.

## Training Configuration

| Setting | Value |
|---|---|
| Epochs | 300 |
| Batch size | 16 |
| Optimizer | Adam |
| Learning rate | 0.0005 |
| Loss function | Mean Squared Error |
| Training device | CUDA |
| Model initialization | Same initial weights |

Best validation losses:

| Model | Best validation loss |
|---|---:|
| Direct U-Net | 0.000948 |
| Residual U-Net | 0.000902 |

## Residual Learning Formulation

The residual model learns the difference between the corrupted and
clean images:

R_true = I_corrupted - I_clean

The restored image is calculated as:

I_restored = I_corrupted - R_predicted

The direct model predicts the restored image directly.

## Test Results

The following values are the recorded average test metrics.

| Metric | Corrupted Input | Direct U-Net | Residual U-Net |
|---|---:|---:|---:|
| RMSE (lower is better) | 0.05433 | 0.03117 | 0.03114 |
| PSNR dB (higher is better) | 26.95541 | 31.71878 | 31.46533 |
| SSIM (higher is better) | 0.82798 | 0.94863 | 0.92580 |
| CC (higher is better) | 0.96122 | 0.98082 | 0.97965 |
| UQI (higher is better) | 0.94305 | 0.97665 | 0.96583 |

## Main Findings

Both U-Net approaches improved the test metrics compared with the
motion-corrupted inputs.

Direct U-Net achieved the best average PSNR, SSIM, correlation
coefficient, and UQI.

Residual U-Net achieved a marginally lower average RMSE and a lower
best validation loss.

The validation loss and test metrics measure different aspects of
performance and should not be treated as interchangeable.

## Repository Structure

```text
MRI_Restoration_Final/
├── Models/
├── Training_Results/
├── Test_Results/
│   └── Visual_Comparisons/
└── Final_Analysis/
    └── Subject_Wise_Analysis/
        └── Cubic_Graphs/
```

The project folder also contains the README and file inventory.

## Evaluation Outputs

The project includes:

- Training and validation history CSV files
- Training and validation loss plots
- Subject-wise quantitative metrics
- Mean and standard-deviation comparisons, if generated
- Paired statistical test results, if generated
- MRI visual comparison figures
- Subject-wise metric plots
- Cubic-spline visualizations

Cubic spline curves are visual interpolations between measured
subject-level points. They are not additional observations.

## Limitations

- Only 20 selected subjects were used.
- The held-out test set contains four subjects.
- Motion artifacts were simulated rather than collected from real motion.
- Subject-level statistical comparisons have limited power with four
  independent test subjects.
- Generalization to other datasets, MRI sequences, scanners, and
  clinical settings has not been established.

## Future Work

- Evaluate on larger and more diverse MRI datasets.
- Test on real motion-corrupted MRI acquisitions.
- Investigate additional MRI sequences.
- Explore attention-based and transformer-based architectures.
- Perform cross-validation and larger subject-wise statistical studies.
- Evaluate generalization across scanners and acquisition protocols.

## Reference

Kang, S.-H., & Lee, Y. (2024).
Motion Artifact Reduction Using U-Net Model with Three-Dimensional
Simulation-Based Datasets for Brain Magnetic Resonance Images.
Bioengineering, 11(3), 227.

https://doi.org/10.3390/bioengineering11030227

## Reproducibility Note

The saved CSV files, model checkpoints, and experiment notebooks should
be retained alongside the documentation. Dataset access and preprocessing
must follow the applicable IXI dataset terms.

The numerical results in this README describe this experiment only.
They should not be interpreted as a direct head-to-head comparison
with published studies.
