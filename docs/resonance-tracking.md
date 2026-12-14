# Tracking a resonance across samples

A global minimum is easy to extract but can switch modes as the sample changes. An evaluation therefore needs to check which feature the regressor receives.

## Proposed analysis

| Stage | Check |
| --- | --- |
| Reference trace | Identify a dip and a frequency window before evaluating test samples. |
| Sample trace | Use the same S-parameter, units and port convention. Reject boundary minima and flag competing dips. |
| Feature | Track the signed frequency shift relative to the reference. Record sweep resolution. |
| Regression | Compare a simple calibration curve with a bagged ensemble on identical splits. |
| Validation | Hold out complete materials or sample batches. Report errors by material and rejected traces. |

For a reference frequency $f_r$ and loaded frequency $f_s$, a dimensionless shift is $(f_s-f_r)/f_r$. The sign convention should remain fixed throughout the analysis.

Randomly splitting closely spaced simulations can overstate performance on new materials. A separate physical validation would require reference samples, repeat placements and a calibration record. A simulation score alone cannot quantify those effects.
