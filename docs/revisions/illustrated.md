<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="illustrated.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Camera-Module-Gap-Detection-Project&amp;view=doc&amp;file=docs%2Frevisions%2Fillustrated.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="#reading-level-1"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="#reading-level-2"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="#reading-level-3"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="#reading-level-4"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="#reading-level-5"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a id="-사진-포함-최종--정렬부터-측정까지-읽는-원고"></a>

# 사진 포함 최종 · 정렬부터 측정까지 읽는 원고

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
| **목적** | 사진·본문·소속·사사를 포함한 최종 HWPX와 같은 판의 12쪽 PDF를 정리한 단계입니다. 두 원고는 로컬에 보존하며, 공개 안내에서는 연구 설명과 작성·게재 상태를 확인합니다. |
| **변경** | HWP 단계를 바탕으로 사진 포함 최종 HWPX와 같은 판의 PDF를 연결했습니다.<br>기존 원고 단계의 설명과 직전 비교는 보존합니다. |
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


<a id="semantic-pixel-rules-level-1"></a>

### LEVEL 1·5 픽셀 규칙과 필터 후보 선택

**작은 검정 점은 잡음일 수 있고 하나의 틈이 중간에 끊겨 보일 수도 있습니다.**

짧은 조각을 제외하는 규칙과 가까운 조각을 합치는 규칙을 따로 읽으세요. 상단과 하단의 밝기가 달라 필터·기준값도 다르게 설정한 예가 있습니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-2-row-1"></a> 최소 5 픽셀 그룹 | 검정 픽셀의 연속 길이가 최소 5 픽셀인 그룹을 유효 후보로 보는 규칙입니다. |
| <a id="layout18-table-2-row-2"></a> 5 픽셀 이하 간격 병합 | 서로 떨어진 검정 그룹 사이 간격이 5 픽셀 이하이면 합치는 별도 규칙입니다.<br>그룹 최소 길이와 그룹 사이 간격은 다른 값입니다. |
| <a id="layout18-table-2-row-3"></a> 상단·하단의 다른 조건 | 상 단은 Anisotropic 필터·임계값 100, 하단은 Wiener 필터·임계값 130 예시입니다.<br>임계값은 흑백을 나누는 밝기 기준이며 영역별로 다릅니다. |
| <a id="layout18-table-2-row-4"></a> 순차 조합과 후보 정렬 | Fast Global Smoother+Sharpen, Bilateral+Sharpen, Median+Sharpen 등의 결과를 ROI 그룹의 평균 차이와 표준편차 합으로 정렬하고 상위 10% 필터군을 고릅니다. |
| <a id="layout18-table-2-row-5"></a> 경험적 설정 | 5 픽셀은 초기 배치 실험에서 정한 값입니다.<br>통계적으로 모든 환경에서 최적인 값이 아니며 환경별 적응·최적화는 후속 과제입니다. |


<a id="semantic-measurements-level-1"></a>

### LEVEL 1 · 보고 지표와 처리시간의 범위

흐림이 줄어 사진이 보기 좋아지는 것과 틈 길이가 안정적으로 나오는 것은 다릅니다. **화질·측정 실패·시간을 따로 확인**하세요.

아래 수치는 원고가 보고한 값이며 이번 안내에서 새로 측정한 성능이 아닙니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-3-row-1"></a> 초록의 갭 편차 28.6% 감소 | 길이 측정의 편차가 줄었다는 원고 보고입니다.<br>검사 정확도 28.6%나 모든 샘플의 개선율이 아닙니다. |
| <a id="layout18-table-3-row-2"></a> 누락률 3.9→1.2%·이상치율 6.8→2.5% | 누락은 측정을 얻지 못한 비율, 이상치는 비정상 측정 비율입니다.<br>두 실패를 서로 바꾸어 부르지 않습니다. |
| <a id="layout18-table-3-row-3"></a> PSNR 35.2dB·SSIM 0.94 | 영상의 유사도/화질을 보는 원고 보고값입니다.<br>갭 편차·누락률·이상치율처럼 측정 안정성을 직접 평가하는 지표와 구분합니다. |
| <a id="layout18-table-3-row-4"></a> 0.1266 s/image | 한 영상의 필터 처리시간입니다.<br>카메라 입출력·장비 이동 등을 합친 생산라인 전체 지연이 아닙니다. |
| <a id="layout18-table-3-row-5"></a> 원문 내 일관성 한계 | 546장과 약 1,000장 서술, Fast Global Smoother가 비용상 가장 우수/가장 느린 조합이라는 상충, 누락률 그림/설명과 시간 축/초 단위 차이가 있습니다. |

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
| **목적** | 사진·본문·소속·사사를 포함한 최종 HWPX와 같은 판의 12쪽 PDF를 정리한 단계입니다. 두 원고는 로컬에 보존하며, 공개 안내에서는 연구 설명과 작성·게재 상태를 확인합니다. |
| **변경** | HWP 단계를 바탕으로 사진 포함 최종 HWPX와 같은 판의 PDF를 연결했습니다.<br>기존 원고 단계의 설명과 직전 비교는 보존합니다. |
| **조건** | YOLO의 left_top·right_top 키포인트로 회전·위치를 정렬합니다.<br>ROI에 필터와 이진화를 적용하고 6개 샘플 라인의 1D 투영을 읽습니다.<br>투영은 한 방향의 픽셀 정보를 줄 형태로 모아 경계를 찾는 과정입니다. |
| **동작** | 1.<br>연구 질문에서 갭 길이 측정의 안정성과 이진화 품질이 어떻게 연결되는지 읽습니다. |
| **결과** | 갭 평균만으로 조건을 고르지 않고 표준 편차·누락률·이상치율을 함께 읽습니다.<br>PSNR·SSIM이 높아도 갭 경계를 더 안정적으로 찾는지는 측정 결과로 따로 확인합니다. |

### LEVEL 2 · 부품 정렬에서 갭 길이까지

**정렬은 좌표를 맞추고 필터는 밝기·잡음을 다듬으며 이진화는 갭 경계를 구분합니다.**

ROI와 샘플 X 좌표가 그 결과를 길이로 연결합니다. **단계마다 해결하는 문제가 달라** 필터 하나의 시각적 효과만으로 전체 측정을 판단하지 않습니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-8-row-1"></a> left_top/right_top 키포인트 | 부품 위의 왼쪽·오른쪽 기준점 두 개를 찾아 회전과 이동을 보정합니다.<br>사진마다 부품이 기울거나 밀려도 같은 자리를 측정하려는 단계입니다. |
| <a id="layout18-table-8-row-2"></a> 6개 ROI·샘플 X 좌표 | ROI는 사진 전체 중 실제로 길이를 잴 작은 영역입니다.<br>원고는 6개 ROI와 ROI별 6개 샘플 X 좌표를 설명합니다.<br>단순히 전체 사진에 줄 여섯 개를 긋는 것과 구분합니다. |
| <a id="layout18-table-8-row-3"></a> 이진화·1D 투영·검정 연속 구간 | 밝기를 흰색/검정으로 나눈 뒤 지정 좌표에서 픽셀의 연속 구간을 읽어 갭 길이를 구합니다. 1D 투영은 영역 정보를 한 축으로 모아 경계를 살피는 방법입니다. |
| <a id="layout18-table-8-row-4"></a> 공간·주파수·비국소 필터 | 주변 픽셀, 주파수 성분, 닮은 무늬를 이용하는 필터군을 비교합니다.<br>반사·잡음·국부 밝기가 이진화 경계를 흐리는 문제를 다룹니다. |


<a id="semantic-pixel-rules-level-2"></a>

### LEVEL 2·5 픽셀 규칙과 필터 후보 선택

**필터로 잡음을 줄인 다음 Sharpen으로 경계를 보완하는 조합을 비교합니다.**

평균 차이는 측정 중심의 변화, 표준 편차는 흔들림을 보는 데 쓰입니다. 상위 10% 선택은 원고의 후보 선별 절차이며 보편적인 품질 보증은 아닙니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-9-row-1"></a> 최소 5 픽셀 그룹 | 검정 픽셀의 연속 길이가 최소 5 픽셀인 그룹을 유효 후보로 보는 규칙입니다. |
| <a id="layout18-table-9-row-2"></a> 5 픽셀 이하 간격 병합 | 서로 떨어진 검정 그룹 사이 간격이 5 픽셀 이하이면 합치는 별도 규칙입니다.<br>그룹 최소 길이와 그룹 사이 간격은 다른 값입니다. |
| <a id="layout18-table-9-row-3"></a> 상단·하단의 다른 조건 | 상 단은 Anisotropic 필터·임계값 100, 하단은 Wiener 필터·임계값 130 예시입니다.<br>임계값은 흑백을 나누는 밝기 기준이며 영역별로 다릅니다. |
| <a id="layout18-table-9-row-4"></a> 순차 조합과 후보 정렬 | Fast Global Smoother+Sharpen, Bilateral+Sharpen, Median+Sharpen 등의 결과를 ROI 그룹의 평균 차이와 표준편차 합으로 정렬하고 상위 10% 필터군을 고릅니다. |
| <a id="layout18-table-9-row-5"></a> 경험적 설정 | 5 픽셀은 초기 배치 실험에서 정한 값입니다.<br>통계적으로 모든 환경에서 최적인 값이 아니며 환경별 적응·최적화는 후속 과제입니다. |


<a id="semantic-measurements-level-2"></a>

### LEVEL 2 · 보고 지표와 처리시간의 범위

**화질 지표는 전처리가 영상에 주는 영향, 갭 관련 지표는 그 변화가 측정에 주는 영향을 보여 줍니다.**

비용은 또 다른 축입니다. 그림과 문단의 조건이 다르면 동일한 실험 결과처럼 이어 붙일 수 없습니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-10-row-1"></a> 초록의 갭 편차 28.6% 감소 | 길이 측정의 편차가 줄었다는 원고 보고입니다.<br>검사 정확도 28.6%나 모든 샘플의 개선율이 아닙니다. |
| <a id="layout18-table-10-row-2"></a> 누락률 3.9→1.2%·이상치율 6.8→2.5% | 누락은 측정을 얻지 못한 비율, 이상치는 비정상 측정 비율입니다.<br>두 실패를 서로 바꾸어 부르지 않습니다. |
| <a id="layout18-table-10-row-3"></a> PSNR 35.2dB·SSIM 0.94 | 영상의 유사도/화질을 보는 원고 보고값입니다.<br>갭 편차·누락률·이상치율처럼 측정 안정성을 직접 평가하는 지표와 구분합니다. |
| <a id="layout18-table-10-row-4"></a> 0.1266 s/image | 한 영상의 필터 처리시간입니다.<br>카메라 입출력·장비 이동 등을 합친 생산라인 전체 지연이 아닙니다. |
| <a id="layout18-table-10-row-5"></a> 원문 내 일관성 한계 | 546장과 약 1,000장 서술, Fast Global Smoother가 비용상 가장 우수/가장 느린 조합이라는 상충, 누락률 그림/설명과 시간 축/초 단위 차이가 있습니다. |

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
| **목적** | 사진·본문·소속·사사를 포함한 최종 HWPX와 같은 판의 12쪽 PDF를 정리한 단계입니다. 두 원고는 로컬에 보존하며, 공개 안내에서는 연구 설명과 작성·게재 상태를 확인합니다. |
| **변경** | HWP 단계를 바탕으로 사진 포함 최종 HWPX와 같은 판의 PDF를 연결했습니다.<br>기존 원고 단계의 설명과 직전 비교는 보존합니다. |
| **조건** | 상 단 Anisotropic 필터·임계값 100, 하단 Wiener 필터·임계값 130 같은 원고 예를 확인하세요. 5 픽셀 병합 기준은 초기 배치 실험의 경험적 설정입니다.<br>환경별 최적 기준이 입증됐다고 가정하지 않습니다. |
| **동작** | 1.<br>연구 질문에서 갭 길이 측정의 안정성과 이진화 품질이 어떻게 연결되는지 읽습니다. |
| **결과** | 갭 평균만으로 조건을 고르지 않고 표준 편차·누락률·이상치율을 함께 읽습니다.<br>PSNR·SSIM이 높아도 갭 경계를 더 안정적으로 찾는지는 측정 결과로 따로 확인합니다. |

### LEVEL 3 · 부품 정렬에서 갭 길이까지

**원고 그림에서 두 키포인트와 ROI를 먼저 찾고 각 샘플 좌표가 어느 경계를 통과하는지 확인하세요.**

전처리·이진화 조건을 유지한 상태에서 갭 길이·누락·이상치를 함께 비교합니다. 제조 원영상·실행 가중치·장비 설정은 별도로 필요합니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-15-row-1"></a> left_top/right_top 키포인트 | 부품 위의 왼쪽·오른쪽 기준점 두 개를 찾아 회전과 이동을 보정합니다.<br>사진마다 부품이 기울거나 밀려도 같은 자리를 측정하려는 단계입니다. |
| <a id="layout18-table-15-row-2"></a> 6개 ROI·샘플 X 좌표 | ROI는 사진 전체 중 실제로 길이를 잴 작은 영역입니다.<br>원고는 6개 ROI와 ROI별 6개 샘플 X 좌표를 설명합니다.<br>단순히 전체 사진에 줄 여섯 개를 긋는 것과 구분합니다. |
| <a id="layout18-table-15-row-3"></a> 이진화·1D 투영·검정 연속 구간 | 밝기를 흰색/검정으로 나눈 뒤 지정 좌표에서 픽셀의 연속 구간을 읽어 갭 길이를 구합니다. 1D 투영은 영역 정보를 한 축으로 모아 경계를 살피는 방법입니다. |
| <a id="layout18-table-15-row-4"></a> 공간·주파수·비국소 필터 | 주변 픽셀, 주파수 성분, 닮은 무늬를 이용하는 필터군을 비교합니다.<br>반사·잡음·국부 밝기가 이진화 경계를 흐리는 문제를 다룹니다. |


<a id="semantic-pixel-rules-level-3"></a>

### LEVEL 3·5 픽셀 규칙과 필터 후보 선택

**재현 조건 표에는 그룹 최소 길이 5와 병합 간격 ≤5, 상단 100/Anisotropic과 하단 130/Wiener를 각각 기록하세요.**

후보를 고를 때 ROI 그룹 평균 차이와 표준 편차 합의 정렬 방향·결과를 원고와 대조합니다. 임계값을 임의 최적 값으로 바꾸지 않습니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-16-row-1"></a> 최소 5 픽셀 그룹 | 검정 픽셀의 연속 길이가 최소 5 픽셀인 그룹을 유효 후보로 보는 규칙입니다. |
| <a id="layout18-table-16-row-2"></a> 5 픽셀 이하 간격 병합 | 서로 떨어진 검정 그룹 사이 간격이 5 픽셀 이하이면 합치는 별도 규칙입니다.<br>그룹 최소 길이와 그룹 사이 간격은 다른 값입니다. |
| <a id="layout18-table-16-row-3"></a> 상단·하단의 다른 조건 | 상 단은 Anisotropic 필터·임계값 100, 하단은 Wiener 필터·임계값 130 예시입니다.<br>임계값은 흑백을 나누는 밝기 기준이며 영역별로 다릅니다. |
| <a id="layout18-table-16-row-4"></a> 순차 조합과 후보 정렬 | Fast Global Smoother+Sharpen, Bilateral+Sharpen, Median+Sharpen 등의 결과를 ROI 그룹의 평균 차이와 표준편차 합으로 정렬하고 상위 10% 필터군을 고릅니다. |
| <a id="layout18-table-16-row-5"></a> 경험적 설정 | 5 픽셀은 초기 배치 실험에서 정한 값입니다.<br>통계적으로 모든 환경에서 최적인 값이 아니며 환경별 적응·최적화는 후속 과제입니다. |


<a id="semantic-measurements-level-3"></a>

### LEVEL 3 · 보고 지표와 처리시간의 범위

**초록의 지표를 해당 본문·그림과 대조하고 시간의 축 단위를 먼저 확인하세요.**

장수는 546/약 1000을 하나로 통합하지 말고 위치를 기록합니다. PDF에서 읽은 보고값과 새로 실행해 얻은 값은 구분해서 남겨야합니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-17-row-1"></a> 초록의 갭 편차 28.6% 감소 | 길이 측정의 편차가 줄었다는 원고 보고입니다.<br>검사 정확도 28.6%나 모든 샘플의 개선율이 아닙니다. |
| <a id="layout18-table-17-row-2"></a> 누락률 3.9→1.2%·이상치율 6.8→2.5% | 누락은 측정을 얻지 못한 비율, 이상치는 비정상 측정 비율입니다.<br>두 실패를 서로 바꾸어 부르지 않습니다. |
| <a id="layout18-table-17-row-3"></a> PSNR 35.2dB·SSIM 0.94 | 영상의 유사도/화질을 보는 원고 보고값입니다.<br>갭 편차·누락률·이상치율처럼 측정 안정성을 직접 평가하는 지표와 구분합니다. |
| <a id="layout18-table-17-row-4"></a> 0.1266 s/image | 한 영상의 필터 처리시간입니다.<br>카메라 입출력·장비 이동 등을 합친 생산라인 전체 지연이 아닙니다. |
| <a id="layout18-table-17-row-5"></a> 원문 내 일관성 한계 | 546장과 약 1,000장 서술, Fast Global Smoother가 비용상 가장 우수/가장 느린 조합이라는 상충, 누락률 그림/설명과 시간 축/초 단위 차이가 있습니다. |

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
| **목적** | 사진·본문·소속·사사를 포함한 최종 HWPX와 같은 판의 12쪽 PDF를 정리한 단계입니다. 두 원고는 로컬에 보존하며, 공개 안내에서는 연구 설명과 작성·게재 상태를 확인합니다. |
| **변경** | HWP 단계를 바탕으로 사진 포함 최종 HWPX와 같은 판의 PDF를 연결했습니다.<br>기존 원고 단계의 설명과 직전 비교는 보존합니다. |
| **조건** | 공간·주파수·비국소 필터와 순차 조합을 비교합니다.<br>정렬·ROI·임계값이 계측 결과에 함께 작용하므로 필터 단독 차이와 시스템 전체 효과를 구분합니다. 1D 투영과 그룹 병합 규칙의 경계 조건도 원문에서 확인합니다. |
| **동작** | 1.<br>연구 질문에서 갭 길이 측정의 안정성과 이진화 품질이 어떻게 연결되는지 읽습니다. |
| **결과** | 갭 평균만으로 조건을 고르지 않고 표준 편차·누락률·이상치율을 함께 읽습니다.<br>PSNR·SSIM이 높아도 갭 경계를 더 안정적으로 찾는지는 측정 결과로 따로 확인합니다. |

### LEVEL 4 · 부품 정렬에서 갭 길이까지

**정렬 오차는 ROI 좌표와 샘플 위치로 전파되고 필터 변경은 이진화 경계에 영향을 줍니다.**

따라서 정렬, 필터, 임계값, 1D 측정을 분리해 분석합니다. 각 ROI의 구조를 전체 사진의 단일 평균으로 대체하면 국부 실패를 놓칠 수 있습니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-22-row-1"></a> left_top/right_top 키포인트 | 부품 위의 왼쪽·오른쪽 기준점 두 개를 찾아 회전과 이동을 보정합니다.<br>사진마다 부품이 기울거나 밀려도 같은 자리를 측정하려는 단계입니다. |
| <a id="layout18-table-22-row-2"></a> 6개 ROI·샘플 X 좌표 | ROI는 사진 전체 중 실제로 길이를 잴 작은 영역입니다.<br>원고는 6개 ROI와 ROI별 6개 샘플 X 좌표를 설명합니다.<br>단순히 전체 사진에 줄 여섯 개를 긋는 것과 구분합니다. |
| <a id="layout18-table-22-row-3"></a> 이진화·1D 투영·검정 연속 구간 | 밝기를 흰색/검정으로 나눈 뒤 지정 좌표에서 픽셀의 연속 구간을 읽어 갭 길이를 구합니다. 1D 투영은 영역 정보를 한 축으로 모아 경계를 살피는 방법입니다. |
| <a id="layout18-table-22-row-4"></a> 공간·주파수·비국소 필터 | 주변 픽셀, 주파수 성분, 닮은 무늬를 이용하는 필터군을 비교합니다.<br>반사·잡음·국부 밝기가 이진화 경계를 흐리는 문제를 다룹니다. |


<a id="semantic-pixel-rules-level-4"></a>

### LEVEL 4·5 픽셀 규칙과 필터 후보 선택

**연속 구간 검출과 병합은 서로 다른 연산이므로 한 쪽을 변경하면 갭 길이와 누락률이 다르게 변할 수 있습니다.**

필터의 경계 강화와 영역별 threshold를 함께 검토해야하며, 상위 10% 선별의 경험적 성격도 유지합니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-23-row-1"></a> 최소 5 픽셀 그룹 | 검정 픽셀의 연속 길이가 최소 5 픽셀인 그룹을 유효 후보로 보는 규칙입니다. |
| <a id="layout18-table-23-row-2"></a> 5 픽셀 이하 간격 병합 | 서로 떨어진 검정 그룹 사이 간격이 5 픽셀 이하이면 합치는 별도 규칙입니다.<br>그룹 최소 길이와 그룹 사이 간격은 다른 값입니다. |
| <a id="layout18-table-23-row-3"></a> 상단·하단의 다른 조건 | 상 단은 Anisotropic 필터·임계값 100, 하단은 Wiener 필터·임계값 130 예시입니다.<br>임계값은 흑백을 나누는 밝기 기준이며 영역별로 다릅니다. |
| <a id="layout18-table-23-row-4"></a> 순차 조합과 후보 정렬 | Fast Global Smoother+Sharpen, Bilateral+Sharpen, Median+Sharpen 등의 결과를 ROI 그룹의 평균 차이와 표준편차 합으로 정렬하고 상위 10% 필터군을 고릅니다. |
| <a id="layout18-table-23-row-5"></a> 경험적 설정 | 5 픽셀은 초기 배치 실험에서 정한 값입니다.<br>통계적으로 모든 환경에서 최적인 값이 아니며 환경별 적응·최적화는 후속 과제입니다. |


<a id="semantic-measurements-level-4"></a>

### LEVEL 4 · 보고 지표와 처리시간의 범위

**필터 후보 선택의 목적함수와 실제 생산 지연은 다른 경계입니다.**

화질 개선이 갭 경계 안정성 개선으로 이어지는지 측정 지표로 확인해야 합니다. 원고 내부 속도 우열 상충은 설계 선택의 확정 근거로 사용하지 않습니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-24-row-1"></a> 초록의 갭 편차 28.6% 감소 | 길이 측정의 편차가 줄었다는 원고 보고입니다.<br>검사 정확도 28.6%나 모든 샘플의 개선율이 아닙니다. |
| <a id="layout18-table-24-row-2"></a> 누락률 3.9→1.2%·이상치율 6.8→2.5% | 누락은 측정을 얻지 못한 비율, 이상치는 비정상 측정 비율입니다.<br>두 실패를 서로 바꾸어 부르지 않습니다. |
| <a id="layout18-table-24-row-3"></a> PSNR 35.2dB·SSIM 0.94 | 영상의 유사도/화질을 보는 원고 보고값입니다.<br>갭 편차·누락률·이상치율처럼 측정 안정성을 직접 평가하는 지표와 구분합니다. |
| <a id="layout18-table-24-row-4"></a> 0.1266 s/image | 한 영상의 필터 처리시간입니다.<br>카메라 입출력·장비 이동 등을 합친 생산라인 전체 지연이 아닙니다. |
| <a id="layout18-table-24-row-5"></a> 원문 내 일관성 한계 | 546장과 약 1,000장 서술, Fast Global Smoother가 비용상 가장 우수/가장 느린 조합이라는 상충, 누락률 그림/설명과 시간 축/초 단위 차이가 있습니다. |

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
| <a id="layout18-table-29-row-1"></a> left_top/right_top 키포인트 | 부품 위의 왼쪽·오른쪽 기준점 두 개를 찾아 회전과 이동을 보정합니다.<br>사진마다 부품이 기울거나 밀려도 같은 자리를 측정하려는 단계입니다. |
| <a id="layout18-table-29-row-2"></a> 6개 ROI·샘플 X 좌표 | ROI는 사진 전체 중 실제로 길이를 잴 작은 영역입니다.<br>원고는 6개 ROI와 ROI별 6개 샘플 X 좌표를 설명합니다.<br>단순히 전체 사진에 줄 여섯 개를 긋는 것과 구분합니다. |
| <a id="layout18-table-29-row-3"></a> 이진화·1D 투영·검정 연속 구간 | 밝기를 흰색/검정으로 나눈 뒤 지정 좌표에서 픽셀의 연속 구간을 읽어 갭 길이를 구합니다. 1D 투영은 영역 정보를 한 축으로 모아 경계를 살피는 방법입니다. |
| <a id="layout18-table-29-row-4"></a> 공간·주파수·비국소 필터 | 주변 픽셀, 주파수 성분, 닮은 무늬를 이용하는 필터군을 비교합니다.<br>반사·잡음·국부 밝기가 이진화 경계를 흐리는 문제를 다룹니다. |


<a id="semantic-pixel-rules-level-5"></a>

### LEVEL 5·5 픽셀 규칙과 필터 후보 선택

**원고의 초기 배치 경험 값과 통계 최적화를 구분합니다.**

최소 그룹 길이·병합 간격·ROI별 필터/임계값·후보 정렬 기준을 분리한 재현 명세가 필요합니다. 학습 기반 denoiser는 수행 비교로 서술된 부분과 향후 연구로 남은 부분을 원문 위치로 구분해야 합니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-30-row-1"></a> 최소 5 픽셀 그룹 | 검정 픽셀의 연속 길이가 최소 5 픽셀인 그룹을 유효 후보로 보는 규칙입니다. |
| <a id="layout18-table-30-row-2"></a> 5 픽셀 이하 간격 병합 | 서로 떨어진 검정 그룹 사이 간격이 5 픽셀 이하이면 합치는 별도 규칙입니다.<br>그룹 최소 길이와 그룹 사이 간격은 다른 값입니다. |
| <a id="layout18-table-30-row-3"></a> 상단·하단의 다른 조건 | 상 단은 Anisotropic 필터·임계값 100, 하단은 Wiener 필터·임계값 130 예시입니다.<br>임계값은 흑백을 나누는 밝기 기준이며 영역별로 다릅니다. |
| <a id="layout18-table-30-row-4"></a> 순차 조합과 후보 정렬 | Fast Global Smoother+Sharpen, Bilateral+Sharpen, Median+Sharpen 등의 결과를 ROI 그룹의 평균 차이와 표준편차 합으로 정렬하고 상위 10% 필터군을 고릅니다. |
| <a id="layout18-table-30-row-5"></a> 경험적 설정 | 5 픽셀은 초기 배치 실험에서 정한 값입니다.<br>통계적으로 모든 환경에서 최적인 값이 아니며 환경별 적응·최적화는 후속 과제입니다. |


<a id="semantic-measurements-level-5"></a>

### LEVEL 5 · 보고 지표와 처리시간의 범위

**PSNR/SSIM 을 측정 정확도의 대리 지표로 치환하지 않고 28.6% 편차 감소·누락/이상치 변화·필터 시간을 각각 인용합니다.**

표본 수·비용 서술·도표 단위의 내부 불일치를 보존하며 외부 공정 재현과 전체 장비 지연은 미 평가로 둡니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-31-row-1"></a> 초록의 갭 편차 28.6% 감소 | 길이 측정의 편차가 줄었다는 원고 보고입니다.<br>검사 정확도 28.6%나 모든 샘플의 개선율이 아닙니다. |
| <a id="layout18-table-31-row-2"></a> 누락률 3.9→1.2%·이상치율 6.8→2.5% | 누락은 측정을 얻지 못한 비율, 이상치는 비정상 측정 비율입니다.<br>두 실패를 서로 바꾸어 부르지 않습니다. |
| <a id="layout18-table-31-row-3"></a> PSNR 35.2dB·SSIM 0.94 | 영상의 유사도/화질을 보는 원고 보고값입니다.<br>갭 편차·누락률·이상치율처럼 측정 안정성을 직접 평가하는 지표와 구분합니다. |
| <a id="layout18-table-31-row-4"></a> 0.1266 s/image | 한 영상의 필터 처리시간입니다.<br>카메라 입출력·장비 이동 등을 합친 생산라인 전체 지연이 아닙니다. |
| <a id="layout18-table-31-row-5"></a> 원문 내 일관성 한계 | 546장과 약 1,000장 서술, Fast Global Smoother가 비용상 가장 우수/가장 느린 조합이라는 상충, 누락률 그림/설명과 시간 축/초 단위 차이가 있습니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)

<!-- reading-levels17:end -->

사진·본문·소속·사사를 포함한 최종 HWPX와 같은 판의 12쪽 PDF를 정리한 단계입니다. 두 원고는 로컬에 보존하며, 공개 안내에서는 연구 설명과 작성·게재 상태를 확인합니다.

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
| <a id="layout18-table-32-row-1"></a> 삽입 연구 그림 | 정렬·ROI·필터·이진화의 차이를 사진과 도표로 확인합니다. |
| <a id="layout18-table-32-row-2"></a> 최종 원문 | 편집 원본과 PDF의 본문·그림을 같은 연구 단계로 정리했습니다. 저자·소속·사사는 로컬 원문에 보존하며 미게재 원고 본문과 편집 원본은 공개하지 않습니다. |
| <a id="layout18-table-32-row-3"></a> 동적 정렬 | YOLO 키포인트의 left_top·right_top을 기준으로 회전·위치를 맞춥니다. |
| <a id="layout18-table-32-row-4"></a> 전처리 비교 | 공간·주파수·비국소 필터와 순차 조합이 이진화에 미치는 영향을 설명합니다. |
| <a id="layout18-table-32-row-5"></a> 갭 측정 | ROI의 6개 샘플 라인과 1D 투영을 이용해 길이를 산출합니다. |
| <a id="layout18-table-32-row-6"></a> 평가 지표 | 평균·표준편차·누락률·이상치율과 PSNR·SSIM·처리시간을 구분합니다. |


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

**HWP 단계를 바탕으로 사진 포함 최종 HWPX와 같은 판의 PDF를 연결했습니다.**

기존 원고 단계의 설명과 직전 비교는 보존합니다.

[직전 단계 전체 비교·구성](../revision-diffs/illustrated.diff) · [전체 파일 크기·해시](../revision-manifests/illustrated.json)

<details>
<summary><strong>이 단계의 파일 기록과 전체 해시</strong></summary>

아래 내용는 해당 단계가 기록될 당시의 파일 정보입니다. 현재 첨부는 [프로젝트 자료 안내](../PAPERS.md)에서 확인할 수 있습니다.

| 파일 | 종류 | 바이트 | SHA-256 |
| :--- | :--- | ---: | :--- |
| <a id="layout18-table-37-row-1"></a> [작성·게재 상태](../%EB%85%BC%EB%AC%B8%EC%83%81%ED%83%9C.md) | .hwpx | 9341032 | `15a861e0c2e32f065966cf7524dd5933b86aab2fd62ec0781017aeb2df44e3c5` |
| <a id="layout18-table-37-row-2"></a> `논문/최종_논문.pdf` | .pdf | 800724 | `1dbb7d4d6d39fad3d271d0eb3d1c1384b17280ca00374fc2528bf6a76f5a698a` |
| <a id="layout18-table-37-row-3"></a> [원고단계/사진 포함 최종/그림/image1.jpeg](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/%EC%82%AC%EC%A7%84%20%ED%8F%AC%ED%95%A8%20%EC%B5%9C%EC%A2%85/%EA%B7%B8%EB%A6%BC/image1.jpeg) | .jpeg | 189454 | `9430d62ae17c3f880fa7565037f0afeda2afcff6fdc29560a687091dbba5d1b0` |
| <a id="layout18-table-37-row-4"></a> [원고단계/사진 포함 최종/그림/image10.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/%EC%82%AC%EC%A7%84%20%ED%8F%AC%ED%95%A8%20%EC%B5%9C%EC%A2%85/%EA%B7%B8%EB%A6%BC/image10.png) | .png | 135008 | `c5c93d6fa301b8702f14511b5cb824faeed84b8da36854d71da92b208ee4b62f` |
| <a id="layout18-table-37-row-5"></a> [원고단계/사진 포함 최종/그림/image11.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/%EC%82%AC%EC%A7%84%20%ED%8F%AC%ED%95%A8%20%EC%B5%9C%EC%A2%85/%EA%B7%B8%EB%A6%BC/image11.png) | .png | 218137 | `ef768e7708269f9c6e1384a9f085cddefdb421ecac248cd8bc1fcb4480acd5eb` |
| <a id="layout18-table-37-row-6"></a> [원고단계/사진 포함 최종/그림/image2.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/%EC%82%AC%EC%A7%84%20%ED%8F%AC%ED%95%A8%20%EC%B5%9C%EC%A2%85/%EA%B7%B8%EB%A6%BC/image2.png) | .png | 90183 | `2eb0e7d384c82ca00f872b57dd244786871dbb895299676f04a953993a1f5641` |
| <a id="layout18-table-37-row-7"></a> [원고단계/사진 포함 최종/그림/image3.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/%EC%82%AC%EC%A7%84%20%ED%8F%AC%ED%95%A8%20%EC%B5%9C%EC%A2%85/%EA%B7%B8%EB%A6%BC/image3.png) | .png | 1173238 | `6d54a2d528a514382b1bf94d757c68085be154b41bd354b9b0fdb88587796ac3` |
| <a id="layout18-table-37-row-8"></a> [원고단계/사진 포함 최종/그림/image4.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/%EC%82%AC%EC%A7%84%20%ED%8F%AC%ED%95%A8%20%EC%B5%9C%EC%A2%85/%EA%B7%B8%EB%A6%BC/image4.png) | .png | 48046 | `21a0b70cb0cb91dcfdff7a4213bf7044407fea2a12484ad5af701869242ba334` |
| <a id="layout18-table-37-row-9"></a> [원고단계/사진 포함 최종/그림/image5.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/%EC%82%AC%EC%A7%84%20%ED%8F%AC%ED%95%A8%20%EC%B5%9C%EC%A2%85/%EA%B7%B8%EB%A6%BC/image5.png) | .png | 335971 | `0788420f9f1c58bbfa57f5740566be0e36311a3fd1dbd97993dfb89fc4fe0a40` |
| <a id="layout18-table-37-row-10"></a> [원고단계/사진 포함 최종/그림/image6.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/%EC%82%AC%EC%A7%84%20%ED%8F%AC%ED%95%A8%20%EC%B5%9C%EC%A2%85/%EA%B7%B8%EB%A6%BC/image6.png) | .png | 152195 | `2baa50867211717a6073754140fb1cd8e4c12e8c4b7f7bd7d5433e90d16670b9` |
| <a id="layout18-table-37-row-11"></a> [원고단계/사진 포함 최종/그림/image7.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/%EC%82%AC%EC%A7%84%20%ED%8F%AC%ED%95%A8%20%EC%B5%9C%EC%A2%85/%EA%B7%B8%EB%A6%BC/image7.png) | .png | 48593 | `86d62918b54da1b7a9227e6aac994ee3ea1eecbdc00cc9cca26fd9c399f80000` |
| <a id="layout18-table-37-row-12"></a> [원고단계/사진 포함 최종/그림/image8.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/%EC%82%AC%EC%A7%84%20%ED%8F%AC%ED%95%A8%20%EC%B5%9C%EC%A2%85/%EA%B7%B8%EB%A6%BC/image8.png) | .png | 36662 | `24d9cd997504fcbfa4671ea3fd5158553a9fddc9578d2c2f7cc9d1ef81556696` |
| <a id="layout18-table-37-row-13"></a> [원고단계/사진 포함 최종/그림/image9.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/%EC%82%AC%EC%A7%84%20%ED%8F%AC%ED%95%A8%20%EC%B5%9C%EC%A2%85/%EA%B7%B8%EB%A6%BC/image9.png) | .png | 207660 | `9c0ed08abd5c9678aa3f38d928ab37bf630a7c283c07d732b8178d1135a0c266` |
| <a id="layout18-table-37-row-14"></a> [원고단계/사진 포함 최종/그림/result.png](../../%EC%9B%90%EA%B3%A0%EB%8B%A8%EA%B3%84/%EC%82%AC%EC%A7%84%20%ED%8F%AC%ED%95%A8%20%EC%B5%9C%EC%A2%85/%EA%B7%B8%EB%A6%BC/result.png) | .png | 3528774 | `29099f15e669ae0405104fb8a953545c910780a1a2b343324709601a13860b29` |


</details>

---

[프로젝트](../../README.md) · [전체 차수](../REVISION_INDEX.md) · [자료 폴더](../../%EB%85%BC%EB%AC%B8) · [최종 원고 · HWP/PDF 단계](final.md)


<a id="layout18-table-11-row-1"></a><a id="layout18-table-11-row-2"></a><a id="layout18-table-11-row-3"></a><a id="layout18-table-11-row-4"></a><a id="layout18-table-11-row-5"></a><a id="layout18-table-11-row-6"></a><a id="layout18-table-18-row-1"></a><a id="layout18-table-18-row-2"></a><a id="layout18-table-18-row-3"></a><a id="layout18-table-18-row-4"></a><a id="layout18-table-18-row-5"></a><a id="layout18-table-18-row-6"></a><a id="layout18-table-25-row-1"></a><a id="layout18-table-25-row-2"></a><a id="layout18-table-25-row-3"></a><a id="layout18-table-25-row-4"></a><a id="layout18-table-25-row-5"></a><a id="layout18-table-25-row-6"></a><a id="layout18-table-4-row-1"></a><a id="layout18-table-4-row-2"></a><a id="layout18-table-4-row-3"></a><a id="layout18-table-4-row-4"></a><a id="layout18-table-4-row-5"></a><a id="layout18-table-4-row-6"></a>

</details>

