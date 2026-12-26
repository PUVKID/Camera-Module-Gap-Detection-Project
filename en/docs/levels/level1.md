<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Camera-Module-Gap-Detection-Project&view=level&level=1)

**Reading levels** · **1 Beginner** · [2 Explorer](level2.md) · [3 Practitioner](level3.md) · [4 Advanced](level4.md) · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Camera Module Gap Detection · Level 1 — Beginner

## Start with the gap you want to measure

The image contains a narrow space between module parts. Alignment locates the corresponding part of each image before the method looks for the two gap edges. The recorded result is a length in pixels or a missing measurement when the boundaries cannot be located.

| Finding | How to read it |
| --- | --- |
| A length in pixels | An image measurement for the sampled region. |
| A missing measurement | The method did not return a usable length. It is not a zero-length gap. |
| The 5-pixel criterion | An empirical setting used in the initial batch. It does not establish a production tolerance. |

The task is to measure the gap between parts of a camera module in an image.

<div align="center">

[Full project guide](../../README.md) · [Korean level 1](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)

</div>

The manuscript abstract reports a missed-measurement rate of 3.9% → 1.2% and an outlier rate of 6.8% → 2.5%. The changes between the two rates quoted in the abstract are 2.7 percentage points for missed measurements and 4.3 percentage points for outliers. The reported 28.6% reduction in gap deviation is a separate result.

## Manuscript materials at this level

- [Initial manuscript · Binarization and gap measurement](../revisions/initial.md#user-content-reading-level-1)
- [Final HWP/PDF stage · Editorial changes](../revisions/final.md#user-content-reading-level-1)
- [Illustrated final · Measurement results and discrepancies](../revisions/illustrated.md#user-content-reading-level-1)
- [References · Binarization notes and an external study](../revisions/references.md#user-content-reading-level-1)
