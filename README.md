<!-- ky-reader:start -->
<a name="camera-module-gap-project"></a>
<p><a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Camera-Module-Gap-Detection-Project"><img alt="PUVKID" src="https://raw.githubusercontent.com/PUVKID/PUVKID/main/assets/pages-style/v1/logo.svg" width="38" /></a></p>
<h1 id="project-title">카메라 모듈 간격 측정</h1>

<!-- portfolio-doc-nav:start -->

[한국어](README.md) · [English](en/README.md) · [포트폴리오에서 보기 ↗](https://puvkid.github.io/PUVKID/?lang=ko#project=Camera-Module-Gap-Detection-Project&view=doc)

**읽기 수준** · [1 입문](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md) · [2 초급](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md) · [3 중급](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md) · [4 고급](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md) · [5 전문가](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)

<!-- portfolio-doc-nav:end -->
<p>영상을 정렬하고 영역별 필터로 틈의 위치와 길이를 측정합니다.</p>
<p><a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Camera-Module-Gap-Detection-Project">포트폴리오에서 보기 ↗</a> &nbsp;·&nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Camera-Module-Gap-Detection-Project&amp;view=rounds">전체 차수</a> &nbsp;·&nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Camera-Module-Gap-Detection-Project&amp;view=docs">문서</a> &nbsp;·&nbsp; <a href="README.md">한국어</a> &nbsp;·&nbsp; <a href="en/README.md">English</a></p>
<p><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PUVKID/PUVKID/main/assets/pages-style/v1/Camera-Module-Gap-Detection-Project-dark.svg" /><img alt="카메라 모듈 영상 → 이미지 정렬 → 관심 영역별 필터 → 갭 폭 측정 → 편차·누락률 비교" src="https://raw.githubusercontent.com/PUVKID/PUVKID/main/assets/pages-style/v1/Camera-Module-Gap-Detection-Project-light.svg" width="540" /></picture></p>
<p>카메라 모듈 영상 → 이미지 정렬 → 관심 영역별 필터 → 갭 폭 측정 → 편차·누락률 비교</p>
<p><strong>읽기 수준</strong> &nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md">1 입문</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md">2 초급</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md">3 중급</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md">4 고급</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md">5 전문가</a></p>
<!-- ky-reader:end -->

<a name="카메라-모듈-갭-검출"></a>
<a name="동적-roi-정렬과-이진화-기반-카메라-모듈-갭-검출"></a>
<a name="gap-detection-for-compact-camera-modules-based-on-dynamic-roi-alignment-and-optimized-image-binarization"></a>

<a id="-camera-module-gap-project"></a>

영상 정렬과 영역별 필터로 카메라 모듈의 틈 위치와 길이를 측정하는 연구입니다.

<!-- reading-levels17:start -->

| 읽기 수준 | 안내 내용 |
| :--- | :--- |
| **[레벨 1 · 입문](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)** | 낯선 용어를 풀고 입력부터 결과까지 구체적인 예로 읽기 |
| **[레벨 2 · 초급](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)** | 핵심 개념과 처리 흐름의 관계 이해 |
| **[레벨 3 · 중급](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)** | 실험·사용 절차와 결과 해석 따라가기 |
| **[레벨 4 · 고급](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)** | 코드 구조·설정·설계 선택과 제약 검토 |
| **[레벨 5 · 전문가](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)** | 논문·프로토콜·분모·누수·미검증 범위 대조 |

<!-- reading-levels17:end -->

분야: 컴퓨터 비전 › 기하 정렬·영상 처리 › ROI·이진화·1차원 갭 측정

`논문·연구 자료` `Document`

[원고 읽기](#quick-start) · [저장소 구성](#structure) · [자료·설정](#data)

[핵심 구성](#input-processing-output)

<details>
<summary><strong>원고 제목</strong></summary>

Gap Detection for Compact Camera Modules Based on Dynamic ROI Alignment and Optimized Image Binarization

</details>

[작성·게재 상태](docs/%EB%85%BC%EB%AC%B8%EC%83%81%ED%83%9C.md)

<div id="-연구-핵심"></div>

## 연구 요약

정렬·전처리·이진화와 ROI 측정으로 카메라 모듈 갭을 비교하는 원고입니다.

초기 배치에서 검정 그룹의 최소 길이와 두 그룹을 병합할 수 있는 최대 간격을 각각 5픽셀로 설정했습니다. 두 값은 서로 다른 조건에 쓰이며 환경별 조정은 검증이 필요합니다.

- 관심영역과 측정선을 이용한 갭 측정에서 화질 지표와 픽셀 단위 갭 측정의 편차·누락을 구분합니다. 물리 길이로 환산하려면 촬영 조건에 맞는 보정값이 필요합니다.
- 초기 배치에서 5 픽셀 기준을 적용했습니다. 필터 처리 시간을 비교하며, 생산 라인 전체 지연 평가와 학습 기반 방식은 후속 과제로 남습니다.

**자료별 안내:** [최종 원고](docs/versions/final-paper.md) · [전체 기록](docs/VERSIONS.md)

<a name="preview"></a>

<div align="center">

![영상 정렬, 전처리, 이진화, 관심 영역의 1차원 투영으로 갭 폭을 측정하는 흐름도](%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/%EC%82%AC%EC%A7%84%20%ED%8F%AC%ED%95%A8%20%EC%B5%9C%EC%A2%85/%EA%B7%B8%EB%A6%BC/image2.png)

</div>

**연구 원본 그림** — 별도로 보관한 원본의 처리 흐름도: 정렬·전처리·이진화·ROI 기반 갭 측정 과정입니다.

[작성·게재 상태](docs/%EB%85%BC%EB%AC%B8%EC%83%81%ED%83%9C.md)

<div id="input-processing-output"></div>

<div id="-입력처리출력"></div>

## 입력·처리·출력

| 구분 | 내용 |
| :---: | :--- |
| **문제** | 촬영 위치와 밝기가 달라져도 부품의 틈을 측정할 수 있도록 정렬·이진화 방법을 비교합니다. |
| **입력** | 카메라 모듈 검사 영상 |
| **처리** | 기준 위치 검출·ROI 정렬, 영역별 필터·임계값, 주사선 길이 측정 |
| **출력** | 갭 위치·길이와 검사 지표 |

---

<div id="-논문과-최신-자료"></div>

## 논문과 최신 자료

| 자료 | 원문 파일 |
| :--- | :---: |
| **사진 포함 최종 논문 · 갭 검출** | [작성·게재 상태](docs/%EB%85%BC%EB%AC%B8%EC%83%81%ED%83%9C.md) |
| **이진화·필터·ROI 연구노트** | [PDF 다운로드](%EC%B0%B8%EA%B3%A0%EC%9E%90%EB%A3%8C/Binarization_%EC%97%B0%EA%B5%AC%EB%85%B8%ED%8A%B8.pdf) |
| **외부 참고논문 · Electronics** | [PDF 다운로드](%EC%B0%B8%EA%B3%A0%EC%9E%90%EB%A3%8C/electronics-14-03455.pdf) |

[자료별 설명](docs/PAPERS.md) · [코드 차수와 변경 이력](docs/REVISION_INDEX.md) · [English revision index](en/docs/REVISION_INDEX.md)

<div id="️-차수별-프로젝트-안내"></div>

## 전체 차수

| 차수·단계 | 주요 내용 | 자료 · 직전 비교 |
| :--- | :--- | :---: |
| **[초기 원고 · 번호 없는 원본](docs/revisions/initial.md)** · [English](en/docs/revisions/initial.md) | 필터·이진화 품질을 동적 ROI 정렬과 갭 길이 측정으로 연결한 초기 원고 단계입니다. | [폴더](%EB%85%BC%EB%AC%B8)<br>[전체 비교](docs/revision-diffs/initial.diff) |
| **[최종 원고 · HWP/PDF 단계](docs/revisions/final.md)** · [English](en/docs/revisions/final.md) | 초기 설계를 유지하면서 최종 HWP의 사사·지원 문구 등을 정리한 원고 단계입니다. | [폴더](%EB%85%BC%EB%AC%B8)<br>[전체 비교](docs/revision-diffs/final.diff) |
| **[사진 포함 최종 · HWPX 단계](docs/revisions/illustrated.md)** · [English](en/docs/revisions/illustrated.md) | <a id="layout18-table-4-row-3-field-1"></a>사진·본문·소속·사사를 포함한 최종 HWPX와 같은 판의 12쪽 PDF를 정리한 단계입니다.<br>두 원고는 로컬에 보존하며, 공개 안내에서는 연구 설명과 작성·게재 상태를 확인합니다. | [폴더](%EB%85%BC%EB%AC%B8)<br>[전체 비교](docs/revision-diffs/illustrated.diff) |
| **[이진화 연구노트·외부 참고논문](docs/revisions/references.md)** · [English](en/docs/revisions/references.md) | <a id="layout18-table-4-row-4-field-1"></a>84 쪽 Binarization 연구노트는 임계값·필터·ROI·프로젝션 관련 개념과 Python 예시를 모은 자료입니다. 21 쪽 Electronics 논문은 외부 저자의 연구 참고 문헌입니다. | [폴더](%EC%B0%B8%EA%B3%A0%EC%9E%90%EB%A3%8C)<br>[전체 비교](docs/revision-diffs/references-%EC%97%B4%EB%9E%8C.md) |

<div id="-프로젝트-소개"></div>

## 연구 방법

저자: **곽윤석 · 김남기**

동적 ROI 정렬과 이진화 기반 갭 측정을 다룬 연구 원고입니다.

| 항목 | 원고에서 다루는 내용 |
| :---: | :--- |
| **동적 정렬** | YOLO 키포인트의 left_top/right_top으로 회전·이동을 보정합니다. |
| **갭 측정** | 6개 ROI 안의 샘플 라인에서 검정 픽셀 연속 구간을 분석합니다. |
| **필터 비교** | 공간·주파수·비국소 필터와 순차 조합을 비교합니다. |
| **품질·비용 분석** | 갭 편차·누락률·이상치율·PSNR·SSIM·처리 시간을 설명합니다. |

![흐름도 구성 요소: 제조 부품 영상, 키포인트 기반 회전·이동 정렬, 전처리 필터, 전역·적응형·영역별 이진화, ROI와 샘플 라인, 갭·누락·이상치·화질·시간 비교](docs/images/portfolio-flow/127f9e8b61b63421.png)

<details>
<summary>Mermaid 원문</summary>

```mermaid
flowchart LR
A[제조 부품 영상] --> B[키포인트 기반 회전·이동 정렬]
B --> C[전처리 필터]
C --> D[전역·적응형·영역별 이진화]
D --> E[ROI와 샘플 라인]
E --> F[갭·누락·이상치·화질·시간 비교]
```

</details>

<div id="structure"></div>
<div id="-저장소-구성"></div>

## 저장소 구성

```text
.
├── README.md
├── CHANGELOG.md
└── 논문/
    └── README.md
```

- [작성·게재 상태](docs/%EB%85%BC%EB%AC%B8%EC%83%81%ED%83%9C.md)

<div id="-갭-측정과-필터-비교"></div>

## 갭 측정과 필터 비교

원고는 ROI별 6개 샘플 X 좌표, 최소 5 픽셀의 검정 그룹, 5 픽셀 이하 간격의 그룹 병합 규칙을 설명합니다.

상단에는 Anisotropic 필터와 임계값 100, 하단에는 Wiener 필터와 임계값 130을 적용하는 예도 제시합니다.

5 픽셀 기준은 초기 배치 실험에서 정한 경험적 설정입니다. 통계적 최적화나 환경별 적응 기준의 검증은 후속 과제로 남아 있으므로, 모든 제조 환경에 통용되는 기준으로 사용하지 않습니다.

Fast Global Smoother+Sharpen, Bilateral+Sharpen, Median+Sharpen 등 조합의 측정 안정성과 연산 비용을 비교합니다.

ROI 그룹의 평균 차이와 표준편차 합으로 후보를 정렬하고 상위 10% 필터군을 고르는 절차도 설명합니다.

PSNR은 기준 영상과의 픽셀값 오차를 dB로 나타냅니다. 같은 조건에서는 값이 클수록 픽셀 오차가 작습니다. SSIM은 밝기·대비·구조를 비교하며 1에 가까울수록 더 유사합니다. 갭 편차는 측정값의 변동성을 보여 줍니다. 누락률과 이상치율은 해당 평가의 분모와 판정 기준을 함께 확인합니다. 학습 기반 denoiser는 비교 대상으로 서술한 부분과 향후 연구로 남긴 부분이 있어 실제 수행 범위를 구분해야 합니다.

<div id="quick-start"></div>
<div id="-원고-읽기"></div>

## 원고 읽기

1. 위의 작성·게재 상태와 공개된 연구 설명을 확인합니다.
2. 공개 설명에서 연구 질문과 방법을 읽습니다.
3. 보고값과 함께 한계·후속 연구를 확인합니다. 미게재 원고 본문과 편집 원본은 공개하지 않습니다.

동적 ROI 정렬과 이진화를 활용한 카메라 모듈 갭 측정 연구를 설명합니다. 미게재 원고 본문과 편집 원본은 로컬에 보존하며 공개하지 않습니다.

<div id="data"></div>
<div id="-자료-구성과-결과-해석"></div>

## 자료 구성과 결과 해석

로컬 보존 PDF·HWPX 원고에는 제조 부품 영상, 이진화 결과, 처리 흐름도와 연구 도표가 있습니다.

미게재 원고 본문과 편집 원본은 공개하지 않으며 제조 원데이터도 별도로 관리합니다.

<a name="원고가-보고한-결과와-한계"></a>

<a id="-원고가-보고한-결과와-한계"></a>

### 원고가 보고한 결과와 한계

원고 초록은 갭 편차 28.6% 감소, 누락률 3.9% → 1.2%, 이상치율 6.8% → 2.5%, PSNR 35.2 dB·SSIM 0.94를 보고합니다. 초록에 적힌 두 비율의 차이는 누락률 2.7%p, 이상치율 4.3%p입니다. 갭 편차 28.6% 감소는 별도로 보고된 값입니다.

본문에는 546장과 약 1,000장 실험이 함께 서술되어 있습니다. Fast Global Smoother의 처리 비용을 가장 우수하다고 설명한 문장과 가장 느린 조합이라고 설명한 문장이 병존하며, 누락률 도표와 설명에도 차이가 있습니다.

실험 조건과 수치의 일관성은 추가 정리가 필요한 부분입니다.

0.1266 s/image는 필터 처리 시간이며, 장비 입출력을 포함한 생산 라인 전체 지연은 별도 평가가 필요합니다.

<div id="-문제-해결"></div>

## 문제 해결

| 상황 | 확인할 내용 |
| :--- | :--- |
| **원고를 바로 읽고 싶습니다.** | 상단의 작성·게재 상태와 연구 설명을 확인합니다.<br>미게재 원고 PDF 본문은 공개하지 않습니다. |
| **편집 가능한 원고가 필요합니다.** | HWPX 원본은 로컬에 보존하며 공개하지 않습니다. |
| **처리 시간 단위가 혼동됩니다.** | 일부 그래프 축 숫자와 본문의 초 단위가 달라 원고의 위치를 함께 확인해야 합니다. |

<div id="-현재-첨부-문서"></div>

## 최신 문서와 변경 이력

**현재 공개 안내와 직전 공개본의 비교입니다.**

원고의 단계별 변경은 전체 차수 표에서 확인할 수 있으며, 미게재 원고 본문과 편집 원본은 로컬에 보존합니다.

| 문서 | 자료 폴더 | 상세 · 직전 공개본 전체 비교 |
| :--- | :---: | :---: |
| **사진 포함 최종 논문 · 갭 검출** | [폴더](%EB%85%BC%EB%AC%B8) | [설명](docs/latest/camera-gap-binarization.md)<br>[전체 비교](docs/changes/2026-11-02-%EC%B5%9C%EC%8B%A0%EB%AC%B8%EC%84%9C-%EC%A0%84%EC%B2%B4%EB%B9%84%EA%B5%90.md) |
| **이진화·필터·ROI 연구노트** | [폴더](%EC%B0%B8%EA%B3%A0%EC%9E%90%EB%A3%8C) | [설명](docs/latest/binarization-research-notes.md)<br>[전체 비교](docs/changes/2026-11-02-%EC%B5%9C%EC%8B%A0%EB%AC%B8%EC%84%9C-%EC%A0%84%EC%B2%B4%EB%B9%84%EA%B5%90.md) |
| **외부 참고논문 · Electronics** | [폴더](%EC%B0%B8%EA%B3%A0%EC%9E%90%EB%A3%8C) | [설명](docs/latest/external-electronics-reference.md)<br>[전체 비교](docs/changes/2026-11-02-%EC%B5%9C%EC%8B%A0%EB%AC%B8%EC%84%9C-%EC%A0%84%EC%B2%B4%EB%B9%84%EA%B5%90.md) |

[최신 문서 구성 변경](docs/changes/2026-11-02-%EC%B5%9C%EC%8B%A0%EB%AC%B8%EC%84%9C.md)

<a name="research-details"></a>

<div id="-연구구현의-세부-흐름"></div>

## 차수별 방법과 조건

차수별 입력, 처리 방법, 실행 조건과 결과를 정리했습니다.

<a id="-초기-원고--이진화와-갭-측정의-연결"></a>

<details>
<summary><strong>초기 원고 · 이진화와 갭 측정의 연결</strong></summary>

<a id="초기-원고--이진화와-갭-측정의-연결"></a>

필터·이진화 품질을 동적 ROI 정렬과 갭 길이 측정으로 연결한 초기 원고 단계입니다.

| 구성 | 처리 내용 |
| :---: | :--- |
| **초기 설계** | 반사 노이즈와 국부 밝기 변화가 측정에 미치는 영향을 함께 다룹니다. |
| **초기 서술의 범위** | 데이터 장수·처리 시간·필터 표현의 원고 내부 차이는 이후 단계 값으로 소급해서 바꾸지 않습니다. |
| **동적 정렬** | YOLO 키포인트의 left_top·right_top을 기준으로 회전·위치를 맞춥니다. |
| **전처리 비교** | 공간·주파수·비국소 필터와 순차 조합이 이진화에 미치는 영향을 설명합니다. |
| **갭 측정** | ROI의 6개 샘플 라인과 1D 투영을 이용해 길이를 산출합니다. |
| **평가 지표** | 평균·표준편차·누락률·이상치율과 PSNR·SSIM·처리 시간을 구분합니다. |

| 입력·실행 조건 | 내용 |
| :---: | :--- |
| **자료** | 해당 원고 단계의 연구 설명과 작성·게재 상태. 원고 PDF·편집 원본은 로컬 보존·비공개 |
| **측정** | 동적 ROI와 6개 샘플 라인 |
| **비교 대상** | 전처리 필터·이진화·순차 조합 |
| **입력 준비** | 제조 영상과 정렬·임계값 조건은 별도 실험 환경에서 준비 |

갭 평균만으로 조건을 고르지 않고 표준편차·누락률·이상치율을 함께 읽습니다. PSNR·SSIM이 높아도 갭 경계를 더 안정적으로 찾는지는 측정 결과로 따로 확인합니다.

원고의 장수·시간·필터 서술에는 내부 차이가 있습니다. 이 차이는 원고를 읽는 제약으로 설명하고 숫자를 새 측정값으로 정정하지 않았습니다.

| 제약 | 확인할 내용 |
| :---: | :--- |
| **자료 수 표기** | 초록의 약 1000장과 본문의 546장 등 내부 표기를 위치별로 확인합니다. |
| **시간 비교** | 일부 그래프 축과 본문의 초 단위가 달라 해당 그림·문단을 함께 읽습니다. |
| **재현 준비** | 공개 자료는 연구 원고와 그림입니다.<br>제조 원영상 전체·실행 가중치·장비 설정은 별도로 필요합니다. |

[파일 구성·핵심 정의·사용 순서](docs/revisions/initial.md) · [이 단계 전체 비교](docs/revision-diffs/initial.diff)

<a id="-최종-hwp-단계--사사와-원고-표현-정리"></a>

</details>

<details>
<summary><strong>최종 HWP 단계 · 사사와 원고 표현 정리</strong></summary>

<a id="최종-hwp-단계--사사와-원고-표현-정리"></a>

초기 설계를 유지하면서 최종 HWP의 사사·지원 문구 등을 정리한 원고 단계입니다.

| 구성 | 처리 내용 |
| :---: | :--- |
| <a id="layout18-table-11-row-1"></a> 지원 문구 개정 | HWP의 사사 자리 표시자를 IITP-2024-00436954와 경기대학교 컴퓨터 과학 연구소 지원 문구로 바꾼 차이가 있습니다. |
| <a id="layout18-table-11-row-2"></a> 편집본과 PDF 구분 | 당시 함께 저장된 초기·최종 PDF의 추출 본문은 같았고 초기 사사 자리 표시자가 남았습니다.<br>파일명만으로 HWP와 같은 판이라고 결론 내리지 않습니다. |
| <a id="layout18-table-11-row-3"></a> 동적 정렬 | YOLO 키포인트의 left_top·right_top을 기준으로 회전·위치를 맞춥니다. |
| <a id="layout18-table-11-row-4"></a> 전처리 비교 | 공간·주파수·비국소 필터와 순차 조합이 이진화에 미치는 영향을 설명합니다. |
| <a id="layout18-table-11-row-5"></a> 갭 측정 | ROI의 6개 샘플 라인과 1D 투영을 이용해 길이를 산출합니다. |
| <a id="layout18-table-11-row-6"></a> 평가 지표 | 평균·표준편차·누락률·이상치율과 PSNR·SSIM·처리시간을 구분합니다. |

| 입력·실행 조건 | 내용 |
| :---: | :--- |
| **자료** | 해당 원고 단계의 연구 설명과 작성·게재 상태. 원고 PDF·편집 원본은 로컬 보존·비공개 |
| **측정** | 동적 ROI와 6개 샘플 라인 |
| **비교 대상** | 전처리 필터·이진화·순차 조합 |
| **입력 준비** | 제조 영상과 정렬·임계값 조건은 별도 실험 환경에서 준비 |

갭 평균만으로 조건을 고르지 않고 표준편차·누락률·이상치율을 함께 읽습니다. PSNR·SSIM이 높아도 갭 경계를 더 안정적으로 찾는지는 측정 결과로 따로 확인합니다.

원고의 장수·시간·필터 서술에는 내부 차이가 있습니다. 이 차이는 원고를 읽는 제약으로 설명하고 숫자를 새 측정값으로 정정하지 않았습니다.

| 제약 | 확인할 내용 |
| :---: | :--- |
| **자료 수 표기** | 초록의 약 1000장과 본문의 546장 등 내부 표기를 위치별로 확인합니다. |
| **시간 비교** | 일부 그래프 축과 본문의 초 단위가 달라 해당 그림·문단을 함께 읽습니다. |
| **재현 준비** | 공개 자료는 연구 원고와 그림입니다.<br>제조 원영상 전체·실행 가중치·장비 설정은 별도로 필요합니다. |

[파일 구성·핵심 정의·사용 순서](docs/revisions/final.md) · [이 단계 전체 비교](docs/revision-diffs/final.diff)

<a id="-사진-포함-최종--정렬부터-측정까지-읽는-원고"></a>

</details>

<details>
<summary><strong>사진 포함 최종 · 정렬부터 측정까지 읽는 원고</strong></summary>

<a id="사진-포함-최종--정렬부터-측정까지-읽는-원고"></a>

사진·본문·소속·사사를 포함한 최종 HWPX와 같은 판의 12쪽 PDF를 정리한 단계입니다. 두 원고는 로컬에 보존하며, 공개 안내에서는 연구 설명과 작성·게재 상태를 확인합니다.

| 구성 | 처리 내용 |
| :---: | :--- |
| <a id="layout18-table-14-row-1"></a> 삽입 연구 그림 | 정렬·ROI·필터·이진화의 차이를 사진과 도표로 확인합니다. |
| <a id="layout18-table-14-row-2"></a> 최종 원문 | 편집 원본과 PDF의 본문·그림을 같은 연구 단계로 정리했습니다.<br>저자·소속·사사는 로컬 원문에 보존하며 미게재 원고 본문과 편집 원본은 공개하지 않습니다. |
| <a id="layout18-table-14-row-3"></a> 동적 정렬 | YOLO 키포인트의 left_top·right_top을 기준으로 회전·위치를 맞춥니다. |
| <a id="layout18-table-14-row-4"></a> 전처리 비교 | 공간·주파수·비국소 필터와 순차 조합이 이진화에 미치는 영향을 설명합니다. |
| <a id="layout18-table-14-row-5"></a> 갭 측정 | ROI의 6개 샘플 라인과 1D 투영을 이용해 길이를 산출합니다. |
| <a id="layout18-table-14-row-6"></a> 평가 지표 | 평균·표준편차·누락률·이상치율과 PSNR·SSIM·처리시간을 구분합니다. |

| 입력·실행 조건 | 내용 |
| :---: | :--- |
| **자료** | 해당 원고 단계의 연구 설명과 작성·게재 상태. 원고 PDF·편집 원본은 로컬 보존·비공개 |
| **측정** | 동적 ROI와 6개 샘플 라인 |
| **비교 대상** | 전처리 필터·이진화·순차 조합 |
| **입력 준비** | 제조 영상과 정렬·임계값 조건은 별도 실험 환경에서 준비 |

갭 평균만으로 조건을 고르지 않고 표준편차·누락률·이상치율을 함께 읽습니다. PSNR·SSIM이 높아도 갭 경계를 더 안정적으로 찾는지는 측정 결과로 따로 확인합니다.

원고의 장수·시간·필터 서술에는 내부 차이가 있습니다. 이 차이는 원고를 읽는 제약으로 설명하고 숫자를 새 측정값으로 정정하지 않았습니다.

| 제약 | 확인할 내용 |
| :---: | :--- |
| **자료 수 표기** | 초록의 약 1000장과 본문의 546장 등 내부 표기를 위치별로 확인합니다. |
| **시간 비교** | 일부 그래프 축과 본문의 초 단위가 달라 해당 그림·문단을 함께 읽습니다. |
| **재현 준비** | 공개 자료는 연구 원고와 그림입니다.<br>제조 원영상 전체·실행 가중치·장비 설정은 별도로 필요합니다. |

[파일 구성·핵심 정의·사용 순서](docs/revisions/illustrated.md) · [이 단계 전체 비교](docs/revision-diffs/illustrated.diff)

<a id="-참고자료--이진화-연구노트와-외부-논문"></a>

</details>

<details>
<summary><strong>참고자료 · 이진화 연구노트와 외부 논문</strong></summary>

<a id="참고자료--이진화-연구노트와-외부-논문"></a>

84 쪽 Binarization 연구노트는 임계값·필터·ROI·프로젝션 관련 개념과 Python 예시를 모은 자료입니다.

21 쪽 Electronics 논문은 외부 저자의 연구 참고 문헌입니다.

| 구성 | 처리 내용 |
| :---: | :--- |
| <a id="layout18-table-17-row-1"></a> 이진화 종류 | 전역 임계값·Otsu·적응형·반전·삼진화 등 방법을 비교합니다. |
| <a id="layout18-table-17-row-2"></a> 필터와 ROI | 공간·주파수·BM3D 등 필터와 ROI 내 흰 픽셀의 1D 투영 예시를 읽습니다. |
| <a id="layout18-table-17-row-3"></a> 외부 연구 | 스마트폰 소형 모듈의 구조 결함을 실시간·노이즈 강건 방식으로 분류한 비지도 연구를 참고합니다. |
| <a id="layout18-table-17-row-4"></a> 출처 보존 | 외부 논문의 DOI10.3390/electronics14173455와 CC BY4.0·원 저자 표기를 유지합니다. |

| 입력·실행 조건 | 내용 |
| :---: | :--- |
| **연구노트** | 84 쪽 PDF·첫 기록 2025-02-18 |
| **외부 논문** | Electronics2025,14,3455·21쪽 |
| **이용 조건** | 외부 논문 원문의 CC BY4.0와 출처 확인 |

노트는 개념·코드 예시의 모음이며 하나의 실행 가능한 실험 프로젝트나 새 논문 성과로 세지 않습니다.

외부 논문은 Sehun Lee·Taehoon Kim·Sookyun Kim·Junho Ahn·Namgi Kim의 연구입니다. 예시·인용에는 원저자와 출처를 함께 표시합니다.

| 제약 | 확인할 내용 |
| :---: | :--- |
| **코드 예시** | 한 PDF의 여러 예시를 설정 확인 없이 연속 실행하는 구성으로 보지 않습니다. |
| **실적 구분** | 외부 논문을 이 프로젝트 저자의 연구 실적으로 합치지 않습니다. |
| **입력 영상** | 제조 원영상 전체를 제공하는 자료가 아닙니다. |

[파일 구성·핵심 정의·사용 순서](docs/revisions/references.md) · [이 단계 전체 비교](docs/revision-diffs/references-%EC%97%B4%EB%9E%8C.md)

[차수별 안내 변경](docs/changes/2026-11-03-%EC%B0%A8%EC%88%98%EB%B3%84%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EC%95%88%EB%82%B4.md)

</details>
