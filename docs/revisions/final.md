<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="final.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Camera-Module-Gap-Detection-Project&amp;view=doc&amp;file=docs%2Frevisions%2Ffinal.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="#reading-level-1"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="#reading-level-2"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="#reading-level-3"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="#reading-level-4"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="#reading-level-5"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a id="-최종-hwp-단계--사사와-원고-표현-정리"></a>

# 최종 HWP 단계 · 사사와 원고 표현 정리

<!-- reading-levels17:start -->
읽기 수준 · [LEVEL 1](#user-content-reading-level-1) · [LEVEL 2](#user-content-reading-level-2) · [LEVEL 3](#user-content-reading-level-3) · [LEVEL 4](#user-content-reading-level-4) · [LEVEL 5](#user-content-reading-level-5)

<details open>
<summary><strong>LEVEL 1 · Beginner — 목적과 동작부터</strong></summary>

<a id="reading-level-1"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 1 - Beginner

<a id="semantic-alignment-level-1"></a>

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 초기 설계를 유지하면서 최종 HWP의 사사·지원 문구 등을 정리한 원고 단계입니다. |
| **변경** | 초기 →최종 HWP의 사사와 표현 차이를 구분합니다.<br>로컬에 보존한 사진 포함 최종 HWPX와 PDF의 대응 이력은 다음 단계의 공개 설명에서 확인할 수 있습니다. |
| **조건** | 사진의 두 기준점을 찾아 기울기를 맞춘 뒤 측정할 영역을 고릅니다.<br>그 안에서 여섯 줄을 따라 밝고 어두운 구간을 읽어 틈 길이를 구합니다.<br>이 순서가 달라지면 서로 다른 위치를 비교할 수 있습니다. |
| **동작** | 1.<br>연구 질문에서 갭 길이 측정의 안정성과 이진화 품질이 어떻게 연결되는지 읽습니다. |
| **결과** | 갭 평균만으로 조건을 고르지 않고 표준 편차·누락률·이상치율을 함께 읽습니다.<br>PSNR·SSIM이 높아도 갭 경계를 더 안정적으로 찾는지는 측정 결과로 따로 확인합니다. |

### LEVEL 1 · 부품 정렬에서 갭 길이까지

사진이 기울어 있으면 같은 위치의 틈도 다른 곳에서 재게 됩니다. **기준점 정렬→측정 영역 선택→흑백 변환→길이 읽기** 순서로 보세요.

좋은 화질과 정확한 길이는 같은 뜻이 아니므로 마지막에는 실제 측정의 흔들림을 확인합니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-1-row-1"></a> left_top/right_top 키포인트 | 부품 위의 왼쪽·오른쪽 기준점 두 개를 찾아 회전과 이동을 보정합니다.<br>사진마다 부품이 기울거나 밀려도 같은 자리를 측정하려는 단계입니다. |
| <a id="layout18-table-1-row-2"></a> 6개 ROI·샘플 X 좌표 | ROI는 사진 전체 중 실제로 길이를 잴 작은 영역입니다.<br>원고는 6개 ROI와 ROI별 6개 샘플 X 좌표를 설명합니다.<br>단순히 전체 사진에 줄 여섯 개를 긋는 것과 구분합니다. |
| <a id="layout18-table-1-row-3"></a> 이진화·1D 투영·검정 연속 구간 | 밝기를 흰색/검정으로 나눈 뒤 지정 좌표에서 픽셀의 연속 구간을 읽어 갭 길이를 구합니다. 1D 투영은 영역 정보를 한 축으로 모아 경계를 살피는 방법입니다. |
| <a id="layout18-table-1-row-4"></a> 공간·주파수·비국소 필터 | 주변 픽셀, 주파수 성분, 닮은 무늬를 이용하는 필터군을 비교합니다.<br>반사·잡음·국부 밝기가 이진화 경계를 흐리는 문제를 다룹니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)


</details>

<details>
<summary><strong>LEVEL 2 · Explorer — 구성과 연결 원리</strong></summary>

<a id="reading-level-2"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 2 - Explorer

<a id="semantic-alignment-level-2"></a>

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 초기 설계를 유지하면서 최종 HWP의 사사·지원 문구 등을 정리한 원고 단계입니다. |
| **변경** | 초기 →최종 HWP의 사사와 표현 차이를 구분합니다.<br>로컬에 보존한 사진 포함 최종 HWPX와 PDF의 대응 이력은 다음 단계의 공개 설명에서 확인할 수 있습니다. |
| **조건** | YOLO의 left_top·right_top 키포인트로 회전·위치를 정렬합니다.<br>ROI에 필터와 이진화를 적용하고 6개 샘플 라인의 1D 투영을 읽습니다.<br>투영은 한 방향의 픽셀 정보를 줄 형태로 모아 경계를 찾는 과정입니다. |
| **동작** | 1.<br>연구 질문에서 갭 길이 측정의 안정성과 이진화 품질이 어떻게 연결되는지 읽습니다. |
| **결과** | 갭 평균만으로 조건을 고르지 않고 표준 편차·누락률·이상치율을 함께 읽습니다.<br>PSNR·SSIM이 높아도 갭 경계를 더 안정적으로 찾는지는 측정 결과로 따로 확인합니다. |

### LEVEL 2 · 부품 정렬에서 갭 길이까지

**정렬은 좌표를 맞추고 필터는 밝기·잡음을 다듬으며 이진화는 갭 경계를 구분합니다.**

ROI와 샘플 X 좌표가 그 결과를 길이로 연결합니다. **단계마다 해결하는 문제가 달라** 필터 하나의 시각적 효과만으로 전체 측정을 판단하지 않습니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-6-row-1"></a> left_top/right_top 키포인트 | 부품 위의 왼쪽·오른쪽 기준점 두 개를 찾아 회전과 이동을 보정합니다.<br>사진마다 부품이 기울거나 밀려도 같은 자리를 측정하려는 단계입니다. |
| <a id="layout18-table-6-row-2"></a> 6개 ROI·샘플 X 좌표 | ROI는 사진 전체 중 실제로 길이를 잴 작은 영역입니다.<br>원고는 6개 ROI와 ROI별 6개 샘플 X 좌표를 설명합니다.<br>단순히 전체 사진에 줄 여섯 개를 긋는 것과 구분합니다. |
| <a id="layout18-table-6-row-3"></a> 이진화·1D 투영·검정 연속 구간 | 밝기를 흰색/검정으로 나눈 뒤 지정 좌표에서 픽셀의 연속 구간을 읽어 갭 길이를 구합니다. 1D 투영은 영역 정보를 한 축으로 모아 경계를 살피는 방법입니다. |
| <a id="layout18-table-6-row-4"></a> 공간·주파수·비국소 필터 | 주변 픽셀, 주파수 성분, 닮은 무늬를 이용하는 필터군을 비교합니다.<br>반사·잡음·국부 밝기가 이진화 경계를 흐리는 문제를 다룹니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)


</details>

<details>
<summary><strong>LEVEL 3 · Practitioner — 준비·실행·결과 확인</strong></summary>

<a id="reading-level-3"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 3 - Practitioner

<a id="semantic-alignment-level-3"></a>

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 초기 설계를 유지하면서 최종 HWP의 사사·지원 문구 등을 정리한 원고 단계입니다. |
| **변경** | 초기 →최종 HWP의 사사와 표현 차이를 구분합니다.<br>로컬에 보존한 사진 포함 최종 HWPX와 PDF의 대응 이력은 다음 단계의 공개 설명에서 확인할 수 있습니다. |
| **조건** | 상 단 Anisotropic 필터·임계값 100, 하단 Wiener 필터·임계값 130 같은 원고 예를 확인하세요. 5 픽셀 병합 기준은 초기 배치 실험의 경험적 설정입니다.<br>환경별 최적 기준이 입증됐다고 가정하지 않습니다. |
| **동작** | 1.<br>연구 질문에서 갭 길이 측정의 안정성과 이진화 품질이 어떻게 연결되는지 읽습니다. |
| **결과** | 갭 평균만으로 조건을 고르지 않고 표준 편차·누락률·이상치율을 함께 읽습니다.<br>PSNR·SSIM이 높아도 갭 경계를 더 안정적으로 찾는지는 측정 결과로 따로 확인합니다. |

### LEVEL 3 · 부품 정렬에서 갭 길이까지

**원고 그림에서 두 키포인트와 ROI를 먼저 찾고 각 샘플 좌표가 어느 경계를 통과하는지 확인하세요.**

전처리·이진화 조건을 유지한 상태에서 갭 길이·누락·이상치를 함께 비교합니다. 제조 원영상·실행 가중치·장비 설정은 별도로 필요합니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-11-row-1"></a> left_top/right_top 키포인트 | 부품 위의 왼쪽·오른쪽 기준점 두 개를 찾아 회전과 이동을 보정합니다.<br>사진마다 부품이 기울거나 밀려도 같은 자리를 측정하려는 단계입니다. |
| <a id="layout18-table-11-row-2"></a> 6개 ROI·샘플 X 좌표 | ROI는 사진 전체 중 실제로 길이를 잴 작은 영역입니다.<br>원고는 6개 ROI와 ROI별 6개 샘플 X 좌표를 설명합니다.<br>단순히 전체 사진에 줄 여섯 개를 긋는 것과 구분합니다. |
| <a id="layout18-table-11-row-3"></a> 이진화·1D 투영·검정 연속 구간 | 밝기를 흰색/검정으로 나눈 뒤 지정 좌표에서 픽셀의 연속 구간을 읽어 갭 길이를 구합니다. 1D 투영은 영역 정보를 한 축으로 모아 경계를 살피는 방법입니다. |
| <a id="layout18-table-11-row-4"></a> 공간·주파수·비국소 필터 | 주변 픽셀, 주파수 성분, 닮은 무늬를 이용하는 필터군을 비교합니다.<br>반사·잡음·국부 밝기가 이진화 경계를 흐리는 문제를 다룹니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)


</details>

<details>
<summary><strong>LEVEL 4 · Advanced — 구현·설계·실패 처리</strong></summary>

<a id="reading-level-4"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 4 - Advanced

<a id="semantic-alignment-level-4"></a>

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 초기 설계를 유지하면서 최종 HWP의 사사·지원 문구 등을 정리한 원고 단계입니다. |
| **변경** | 초기 →최종 HWP의 사사와 표현 차이를 구분합니다.<br>로컬에 보존한 사진 포함 최종 HWPX와 PDF의 대응 이력은 다음 단계의 공개 설명에서 확인할 수 있습니다. |
| **조건** | 공간·주파수·비국소 필터와 순차 조합을 비교합니다.<br>정렬·ROI·임계값이 계측 결과에 함께 작용하므로 필터 단독 차이와 시스템 전체 효과를 구분합니다. 1D 투영과 그룹 병합 규칙의 경계 조건도 원문에서 확인합니다. |
| **동작** | 1.<br>연구 질문에서 갭 길이 측정의 안정성과 이진화 품질이 어떻게 연결되는지 읽습니다. |
| **결과** | 갭 평균만으로 조건을 고르지 않고 표준 편차·누락률·이상치율을 함께 읽습니다.<br>PSNR·SSIM이 높아도 갭 경계를 더 안정적으로 찾는지는 측정 결과로 따로 확인합니다. |

### LEVEL 4 · 부품 정렬에서 갭 길이까지

**정렬 오차는 ROI 좌표와 샘플 위치로 전파되고 필터 변경은 이진화 경계에 영향을 줍니다.**

따라서 정렬, 필터, 임계값, 1D 측정을 분리해 분석합니다. 각 ROI의 구조를 전체 사진의 단일 평균으로 대체하면 국부 실패를 놓칠 수 있습니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-16-row-1"></a> left_top/right_top 키포인트 | 부품 위의 왼쪽·오른쪽 기준점 두 개를 찾아 회전과 이동을 보정합니다.<br>사진마다 부품이 기울거나 밀려도 같은 자리를 측정하려는 단계입니다. |
| <a id="layout18-table-16-row-2"></a> 6개 ROI·샘플 X 좌표 | ROI는 사진 전체 중 실제로 길이를 잴 작은 영역입니다.<br>원고는 6개 ROI와 ROI별 6개 샘플 X 좌표를 설명합니다.<br>단순히 전체 사진에 줄 여섯 개를 긋는 것과 구분합니다. |
| <a id="layout18-table-16-row-3"></a> 이진화·1D 투영·검정 연속 구간 | 밝기를 흰색/검정으로 나눈 뒤 지정 좌표에서 픽셀의 연속 구간을 읽어 갭 길이를 구합니다. 1D 투영은 영역 정보를 한 축으로 모아 경계를 살피는 방법입니다. |
| <a id="layout18-table-16-row-4"></a> 공간·주파수·비국소 필터 | 주변 픽셀, 주파수 성분, 닮은 무늬를 이용하는 필터군을 비교합니다.<br>반사·잡음·국부 밝기가 이진화 경계를 흐리는 문제를 다룹니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)


</details>

<details>
<summary><strong>LEVEL 5 · Expert — 근거·프로토콜·한계 검토</strong></summary>

<a id="reading-level-5"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 5 - Expert

<a id="semantic-alignment-level-5"></a>

### LEVEL 5 · 부품 정렬에서 갭 길이까지

**키포인트 기반 기하 보정 이후 ROI별 표본 좌표·투영·연속 픽셀 규칙을 평가 단위로 유지합니다.**

반사와 국부 밝기 변화에 따른 경계 이동을 화질 지표만으로 검증할 수 없으며, 원고 설계와 공개 실행 패키지의 존재는 구분해야 합니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-21-row-1"></a> left_top/right_top 키포인트 | 부품 위의 왼쪽·오른쪽 기준점 두 개를 찾아 회전과 이동을 보정합니다.<br>사진마다 부품이 기울거나 밀려도 같은 자리를 측정하려는 단계입니다. |
| <a id="layout18-table-21-row-2"></a> 6개 ROI·샘플 X 좌표 | ROI는 사진 전체 중 실제로 길이를 잴 작은 영역입니다.<br>원고는 6개 ROI와 ROI별 6개 샘플 X 좌표를 설명합니다.<br>단순히 전체 사진에 줄 여섯 개를 긋는 것과 구분합니다. |
| <a id="layout18-table-21-row-3"></a> 이진화·1D 투영·검정 연속 구간 | 밝기를 흰색/검정으로 나눈 뒤 지정 좌표에서 픽셀의 연속 구간을 읽어 갭 길이를 구합니다. 1D 투영은 영역 정보를 한 축으로 모아 경계를 살피는 방법입니다. |
| <a id="layout18-table-21-row-4"></a> 공간·주파수·비국소 필터 | 주변 픽셀, 주파수 성분, 닮은 무늬를 이용하는 필터군을 비교합니다.<br>반사·잡음·국부 밝기가 이진화 경계를 흐리는 문제를 다룹니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)

<!-- reading-levels17:end -->

초기 설계를 유지하면서 최종 HWP의 사사·지원 문구 등을 정리한 원고 단계입니다.

분야: 컴퓨터 비전 › 제조 영상 전처리 › 이진화·동적 ROI·갭 길이 측정

[목적](#purpose) · [기능](#features) · [입출력](#flow) · [구성](#files) · [준비](#setup) · [사용법](#usage) · [결과](#results) · [제약](#limits) · [변경](#changes)

<a name="purpose"></a>

<a id="-이-단계에서-하는-일"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 연구 목적

이 연구는 이진화 영상 자체의 모양뿐 아니라 ROI에서 얻는 갭 길이의 안정성을 비교합니다.

현재 원문을 읽으면서 초기·최종 HWP·사진 포함 최종의 편집 차이를 아래 비교와 함께 확인할 수 있습니다.

<a name="features"></a>

<a id="-주요-기능과-처리-방식"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 방법과 구현

| 구성 | 실제 역할 |
| :---: | :--- |
| <a id="layout18-table-22-row-1"></a> 지원 문구 개정 | HWP의 사사 자리 표시자를 IITP-2024-00436954와 경기대학교 컴퓨터 과학 연구소 지원 문구로 바꾼 차이가 있습니다. |
| <a id="layout18-table-22-row-2"></a> 편집본과 PDF 구분 | 당시 함께 저장된 초기·최종 PDF의 추출 본문은 같았고 초기 사사 자리 표시자가 남았습니다.<br>파일명만으로 HWP와 같은 판이라고 결론 내리지 않습니다. |
| <a id="layout18-table-22-row-3"></a> 동적 정렬 | YOLO 키포인트의 left_top·right_top을 기준으로 회전·위치를 맞춥니다. |
| <a id="layout18-table-22-row-4"></a> 전처리 비교 | 공간·주파수·비국소 필터와 순차 조합이 이진화에 미치는 영향을 설명합니다. |
| <a id="layout18-table-22-row-5"></a> 갭 측정 | ROI의 6개 샘플 라인과 1D 투영을 이용해 길이를 산출합니다. |
| <a id="layout18-table-22-row-6"></a> 평가 지표 | 평균·표준편차·누락률·이상치율과 PSNR·SSIM·처리시간을 구분합니다. |


<a name="flow"></a>

<a id="-입력--처리--출력"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 입력·처리·출력

| 입력 | 처리 | 출력 |
| :---: | :--- | :--- |
| **카메라 모듈 검사 영상** | 키포인트 기반 회전·위치 정렬 | 비교할 ROI |
| **정렬 영상** | 필터와 이진화·1D 투영 | 샘플라인의 갭 길이 |
| **측정값과 기준 영상** | 편차·누락·이상치·영상 품질 비교 | 조건별 신뢰성과 처리 비용 |

<a name="files"></a>

<a id="-파일과-핵심-처리"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 파일별 역할

| 파일 | 이용 방법 |
| :---: | :--- |
| **[작성·게재 상태](../%EB%85%BC%EB%AC%B8%EC%83%81%ED%83%9C.md)** | **원고 비공개** · 작성·게재 상태 확인 |
| **[작성·게재 상태](../%EB%85%BC%EB%AC%B8%EC%83%81%ED%83%9C.md)** | **편집 원본 비공개** · 작성·게재 상태 확인 |

<a name="setup"></a>

<a id="️-환경과-설정"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 실행 환경과 설정

| 항목 | 조건·기본값 |
| :---: | :--- |
| **자료** | 해당 원고 단계의 연구 설명과 작성·게재 상태. 원고 PDF·편집 원본은 로컬 보존·비공개 |
| **측정** | 동적 ROI와 6개 샘플 라인 |
| **비교 대상** | 전처리 필터·이진화·순차 조합 |
| **입력 준비** | 제조 영상과 정렬·임계값 조건은 별도 실험 환경에서 준비 |

<a name="usage"></a>

<a id="-읽고-활용하는-순서"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 원고 읽기

1.

연구 질문에서 갭 길이 측정의 안정성과 이진화 품질이 어떻게 연결되는지 읽습니다.
2. 키포인트 정렬→ROI→필터→이진화→샘플라인 측정 순서로 처리 방법을 따라갑니다.
3. 필터별 표·예시 그림에서 길이 편차와 누락·이상치 비율을 함께 확인합니다.
4. 영상 품질 지표와 실제 측정 신뢰성·처리시간이 같은 지표가 아님을 구분해 결과를 읽습니다.

<a name="results"></a>

<a id="-결과를-읽는-방법"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 결과와 해석

**갭 평균만으로 조건을 고르지 않고 표준 편차·누락률·이상치율을 함께 읽습니다.**

PSNR·SSIM이 높아도 갭 경계를 더 안정적으로 찾는지는 측정 결과로 따로 확인합니다.

원고의 장수·시간·필터 서술에는 내부 차이가 있습니다. 이 차이는 원고를 읽는 제약으로 설명하고 숫자를 새 측정값으로 정정하지 않았습니다.

<a name="limits"></a>

<a id="️-알려진-제약과-확인-지점"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 제약과 확인 사항

| 상황 | 확인할 내용 |
| :---: | :--- |
| **자료 수 표기** | 초록의 약 1000장과 본문의 546장 등 내부 표기를 위치별로 확인합니다. |
| **시간 비교** | 일부 그래프 축과 본문의 초 단위가 달라 해당 그림·문단을 함께 읽습니다. |
| **재현 준비** | 공개 자료는 연구 원고와 그림입니다.<br>제조 원영상 전체·실행 가중치·장비 설정은 별도로 필요합니다. |

<a name="changes"></a>

<a id="-이전-단계와의-변화"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 직전 단계와 비교

**초기 →최종 HWP의 사사와 표현 차이를 구분합니다.**

로컬에 보존한 사진 포함 최종 HWPX와 PDF의 대응 이력은 다음 단계의 공개 설명에서 확인할 수 있습니다.

[직전 단계 전체 비교·구성](../revision-diffs/final.diff) · [전체 파일 크기·해시](../revision-manifests/final.json)

<details>
<summary><strong>이 단계의 파일 기록과 전체 해시</strong></summary>

아래 내용는 해당 단계가 기록될 당시의 파일 정보입니다. 현재 첨부는 [프로젝트 자료 안내](../PAPERS.md)에서 확인할 수 있습니다.

| 파일 | 종류 | 바이트 | SHA-256 |
| :--- | :--- | ---: | :--- |
| <a id="layout18-table-27-row-1"></a> `원고단계/최종/원고.pdf` | .pdf | 725432 | `6b12ab3e7ecabc44996270461ee21585ecceab7d990bd2a7eb5e00f41c787ff2` |
| <a id="layout18-table-27-row-2"></a> [작성·게재 상태](../%EB%85%BC%EB%AC%B8%EC%83%81%ED%83%9C.md) | .hwp | 2797568 | `4d8b4e9628885b988449a088a2e6283d339ca2f0ecae3b983b4a2389ec70fe54` |


</details>

---

[프로젝트](../../README.md) · [전체 차수](../REVISION_INDEX.md) · [자료 폴더](../../%EB%85%BC%EB%AC%B8) · [초기 원고 · 번호 없는 원본](initial.md) · [사진 포함 최종 · HWPX 단계](illustrated.md)


<a id="layout18-table-12-row-1"></a><a id="layout18-table-12-row-2"></a><a id="layout18-table-12-row-3"></a><a id="layout18-table-12-row-4"></a><a id="layout18-table-12-row-5"></a><a id="layout18-table-12-row-6"></a><a id="layout18-table-17-row-1"></a><a id="layout18-table-17-row-2"></a><a id="layout18-table-17-row-3"></a><a id="layout18-table-17-row-4"></a><a id="layout18-table-17-row-5"></a><a id="layout18-table-17-row-6"></a><a id="layout18-table-2-row-1"></a><a id="layout18-table-2-row-2"></a><a id="layout18-table-2-row-3"></a><a id="layout18-table-2-row-4"></a><a id="layout18-table-2-row-5"></a><a id="layout18-table-2-row-6"></a><a id="layout18-table-7-row-1"></a><a id="layout18-table-7-row-2"></a><a id="layout18-table-7-row-3"></a><a id="layout18-table-7-row-4"></a><a id="layout18-table-7-row-5"></a><a id="layout18-table-7-row-6"></a>

</details>

