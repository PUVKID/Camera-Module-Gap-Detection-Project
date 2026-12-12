<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="external-electronics-reference.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Camera-Module-Gap-Detection-Project&amp;view=doc&amp;file=docs%2Flatest%2Fexternal-electronics-reference.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a id="-electronics-14-03455-외부-참고논문"></a>

# electronics-14-03455 외부 참고논문

<!-- reading-levels17:start -->
<details>
<summary><strong>읽기 수준 선택</strong></summary>

| 레벨 | 읽는 목적 |
| :---: | :--- |
| **[LEVEL 1 - Beginner](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)** | 목적과 입력·출력을 쉬운 말로 이해하기 |
| **[LEVEL 2 - Explorer](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)** | 주요 기능과 전체 처리 흐름 살펴보기 |
| **[LEVEL 3 - Practitioner](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)** | 설정·실행 순서와 결과 확인하기 |
| **[LEVEL 4 - Advanced](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)** | 구현 선택과 조건·한계 비교하기 |
| **[LEVEL 5 - Expert](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)** | 세부 근거와 재현 조건 검토하기 |

</details>
<!-- reading-levels17:end -->

84 쪽 Binarization 연구노트는 임계값·필터·ROI·프로젝션 관련 개념과 Python 예시를 모은 자료입니다.

21 쪽 Electronics 논문은 외부 저자의 연구 참고 문헌입니다.

[목적·구성·사용법·결과의 상세 안내](../revisions/references.md) · [프로젝트](../../README.md) · [전체 차수](../REVISION_INDEX.md)

<a id="-이-자료를-읽는-순서"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 이 자료를 읽는 순서

1.

노트 앞부분에서 이진화 종류와 필터 분류를 읽습니다.
2. ROI·투영·갭 길이 예시에서 입력과 출력의 의미를 확인합니다.
3. 필요한 코드 예시의 경로·패키지·영상 조건을 따로 준비합니다.
4. 외부 논문의 서론·방법·결과·한계를 읽으며 최종 갭 검출 원고와 문제·평가 기준을 비교합니다.

<a id="-연결된-내용"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 연결된 내용

| 구성 | 읽을 내용 |
| :---: | :--- |
| <a id="layout18-table-1-row-1"></a> 이진화 종류 | 전역 임계값·Otsu·적응형·반전·삼진화 등 방법을 비교합니다. |
| <a id="layout18-table-1-row-2"></a> 필터와 ROI | 공간·주파수·BM3D 등 필터와 ROI 내 흰 픽셀의 1D 투영 예시를 읽습니다. |
| <a id="layout18-table-1-row-3"></a> 외부 연구 | 스마트폰 소형 모듈의 구조 결함을 실시간·노이즈 강건 방식으로 분류한 비지도 연구를 참고합니다. |
| <a id="layout18-table-1-row-4"></a> 출처 보존 | 외부 논문의 DOI10.3390/electronics14173455와 CC BY4.0·원 저자 표기를 유지합니다. |


<a id="-해석-범위"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 해석 범위

노트는 개념·코드 예시의 모음이며 하나의 실행 가능한 실험 프로젝트나 새 논문 성과로 세지 않습니다.

<details>
<summary><strong>파일·크기·SHA-256과 자료 연결</strong></summary>

| 원문 파일 | 바이트 | SHA-256 |
| :--- | ---: | :--- |
| <a id="layout18-table-2-row-1"></a> [electronics-14-03455.pdf](../../%EC%B0%B8%EA%B3%A0%EC%9E%90%EB%A3%8C/electronics-14-03455.pdf) | 3269089 | `1b5d7c09cec6b7afab978f01b569f75bd763bc3b458d9e87cd50727317458659` |


</details>

[전체 설명으로 이동](../revisions/references.md)
