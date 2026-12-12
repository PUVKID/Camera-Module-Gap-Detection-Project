<!-- ky-reader:start -->
<p><a href="../README.md">프로젝트</a> &nbsp;·&nbsp; <a href="README.md">한국어</a> &nbsp;·&nbsp; <a href="../en/README.md">English overview</a> &nbsp;·&nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Camera-Module-Gap-Detection-Project&amp;view=doc&amp;file=%EC%B0%B8%EA%B3%A0%EC%9E%90%EB%A3%8C%2FREADME.md">웹에서 보기 ↗</a></p>
<p><a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md">LEVEL 1</a> &nbsp;·&nbsp; <a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md">LEVEL 2</a> &nbsp;·&nbsp; <a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md">LEVEL 3</a> &nbsp;·&nbsp; <a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md">LEVEL 4</a> &nbsp;·&nbsp; <a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md">LEVEL 5</a></p>
<!-- ky-reader:end -->

<a id="-참고자료"></a>

# 참고자료

<!-- reading-levels17:start -->
<details>
<summary><strong>읽기 수준 선택</strong></summary>

| 레벨 | 읽는 목적 |
| :---: | :--- |
| **[LEVEL 1 - Beginner](../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)** | 목적과 입력·출력을 쉬운 말로 이해하기 |
| **[LEVEL 2 - Explorer](../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)** | 주요 기능과 전체 처리 흐름 살펴보기 |
| **[LEVEL 3 - Practitioner](../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)** | 설정·실행 순서와 결과 확인하기 |
| **[LEVEL 4 - Advanced](../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)** | 구현 선택과 조건·한계 비교하기 |
| **[LEVEL 5 - Expert](../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)** | 세부 근거와 재현 조건 검토하기 |

</details>
<!-- reading-levels17:end -->

84 쪽 Binarization 연구노트는 임계값·필터·ROI·프로젝션 관련 개념과 Python 예시를 모은 자료입니다.

21 쪽 Electronics 논문은 외부 저자의 연구 참고 문헌입니다.

| 주요 구성 | 내용 |
| :---: | :--- |
| <a id="layout18-table-1-row-1"></a> 이진화 종류 | 전역 임계값·Otsu·적응형·반전·삼진화 등 방법을 비교합니다. |
| <a id="layout18-table-1-row-2"></a> 필터와 ROI | 공간·주파수·BM3D 등 필터와 ROI 내 흰 픽셀의 1D 투영 예시를 읽습니다. |
| <a id="layout18-table-1-row-3"></a> 외부 연구 | 스마트폰 소형 모듈의 구조 결함을 실시간·노이즈 강건 방식으로 분류한 비지도 연구를 참고합니다. |
| <a id="layout18-table-1-row-4"></a> 출처 보존 | 외부 논문의 DOI10.3390/electronics14173455와 CC BY4.0·원 저자 표기를 유지합니다. |

<a id="-이용-순서"></a>

## 이용 순서

1.

노트 앞부분에서 이진화 종류와 필터 분류를 읽습니다.
2. ROI·투영·갭 길이 예시에서 입력과 출력의 의미를 확인합니다.
3. 필요한 코드 예시의 경로·패키지·영상 조건을 따로 준비합니다.
4. 외부 논문의 서론·방법·결과·한계를 읽으며 최종 갭 검출 원고와 문제·평가 기준을 비교합니다.

| 차수·단계 | 주요 내용 | 자료 | 직전 비교 |
| :--- | :--- | :---: | :---: |
| **[이진화 연구노트·외부 참고논문](../docs/revisions/references.md)** | <a id="layout18-table-2-row-1-field-1"></a>84 쪽 Binarization 연구노트는 임계값·필터·ROI·프로젝션 관련 개념과 Python 예시를 모은 자료입니다. 21 쪽 Electronics 논문은 외부 저자의 연구 참고 문헌입니다. | [폴더](.) | [전체 비교](../docs/revision-diffs/references-%EC%97%B4%EB%9E%8C.md) |

[프로젝트](../README.md) · [전체 차수](../docs/REVISION_INDEX.md)
