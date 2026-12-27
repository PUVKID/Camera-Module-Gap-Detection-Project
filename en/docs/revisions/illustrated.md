# Illustrated final · Measurement results and discrepancies

[Project overview](../../README.md) · [한국어](../../../docs/revisions/illustrated.md) · [Manuscript status](../../../docs/%EB%85%BC%EB%AC%B8%EC%83%81%ED%83%9C.md)

[1 Beginner](#user-content-reading-level-1) · [2 Explorer](#user-content-reading-level-2) · [3 Practitioner](#user-content-reading-level-3) · [4 Advanced](#user-content-reading-level-4) · [5 Expert](#user-content-reading-level-5)

<div id="reading-level-1"></div>

## LEVEL 1 · Beginner

The illustrated version shows the measurement path from keypoints to the gap boundary. The 12-page PDF and editable HWPX are the same manuscript stage.

[Same level in Korean](../../../docs/revisions/illustrated.md#user-content-reading-level-1) · [Previous manuscript stage](final.md#user-content-reading-level-1) · [Related reading](references.md#user-content-reading-level-1)

<div id="reading-level-2"></div>

## LEVEL 2 · Explorer

The manuscript describes six ROIs and six sample X positions per ROI. A black-pixel group has a minimum length of five pixels, while the merge rule joins groups separated by at most five pixels. It distinguishes missing measurements, outliers and variation in measured length.

[Same level in Korean](../../../docs/revisions/illustrated.md#user-content-reading-level-2) · [Previous manuscript stage](final.md#user-content-reading-level-2) · [Related reading](references.md#user-content-reading-level-2)

<div id="reading-level-3"></div>

## LEVEL 3 · Practitioner

Follow the figures through alignment, filtering, binarization and the projection. The abstract reports the values below; this guide does not report a new measurement.

| Abstract metric | Reported value |
| --- | --- |
| Gap variation | 28.6% reduction |
| Missing-detection rate | 3.9% → 1.2% |
| Outlier rate | 6.8% → 2.5% |
| Image similarity | PSNR 35.2 dB and SSIM 0.94 |

The changes between the two rates quoted in the abstract are 2.7 percentage points for missed measurements and 4.3 percentage points for outliers. The reported 28.6% reduction in gap deviation is a separate result.

[Same level in Korean](../../../docs/revisions/illustrated.md#user-content-reading-level-3) · [Previous manuscript stage](final.md#user-content-reading-level-3) · [Related reading](references.md#user-content-reading-level-3)

<div id="reading-level-4"></div>

## LEVEL 4 · Advanced

PSNR is based on pixel-value errors against a reference image, while SSIM compares luminance, contrast and structure. The manuscript ranks sequential filter candidates by the sum of the mean difference and standard deviation for each ROI group, then retains the top 10%. That screening rule applies to the candidate comparison. Use gap variation, missing measurements and outliers to judge measurement stability.

[Same level in Korean](../../../docs/revisions/illustrated.md#user-content-reading-level-4) · [Previous manuscript stage](final.md#user-content-reading-level-4) · [Related reading](references.md#user-content-reading-level-4)

<div id="reading-level-5"></div>

## LEVEL 5 · Expert

The manuscript describes 546 images in one place and about 1,000 in another. Its Fast Global Smoother speed descriptions conflict, and plotted and textual missing rates or timing units differ. The public record preserves those differences. Publication is still pending.

[Same level in Korean](../../../docs/revisions/illustrated.md#user-content-reading-level-5) · [Previous manuscript stage](final.md#user-content-reading-level-5) · [Related reading](references.md#user-content-reading-level-5)
