<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Camera-Module-Gap-Detection-Project&view=level&level=4)

**Reading levels** · [1 Beginner](level1.md) · [2 Explorer](level2.md) · [3 Practitioner](level3.md) · **4 Advanced** · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Camera Module Gap Detection · Level 4 — Advanced

## Separate image quality from measurement quality

| Question | Relevant evidence |
| --- | --- |
| Did the filtered image stay similar to the comparison image? | PSNR is based on pixel-value error against a reference image, and SSIM compares luminance, contrast and structure. |
| Is the gap length stable? | Compare variation, missing measurements and outliers in the measured regions. |
| Can a different filter change the length? | A changed boundary after binarization can shift the sampled edge. |
| Can a registration change affect the result? | Misalignment changes where regions and sampling positions fall. |

The initial batch uses an empirical 5-pixel criterion. An environment-adaptive criterion and end-to-end production timing are outside that reported test.

**Vary alignment and filtering separately.**

A small rotation can move an edge outside a narrow search region.

[Full project guide](../../README.md) · [Korean level 4](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)

The manuscript abstract reports a missed-measurement rate of 3.9% → 1.2% and an outlier rate of 6.8% → 2.5%. The changes between the two rates quoted in the abstract are 2.7 percentage points for missed measurements and 4.3 percentage points for outliers. The reported 28.6% reduction in gap deviation is a separate result.

## Manuscript materials at this level

- [Initial manuscript · Binarization and gap measurement](../revisions/initial.md#user-content-reading-level-4)
- [Final HWP/PDF stage · Editorial changes](../revisions/final.md#user-content-reading-level-4)
- [Illustrated final · Measurement results and discrepancies](../revisions/illustrated.md#user-content-reading-level-4)
- [References · Binarization notes and an external study](../revisions/references.md#user-content-reading-level-4)
