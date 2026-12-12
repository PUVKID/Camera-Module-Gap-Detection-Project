<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="references.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Camera-Module-Gap-Detection-Project&amp;view=doc&amp;file=docs%2Frevisions%2Freferences.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="#reading-level-1"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="#reading-level-2"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="#reading-level-3"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="#reading-level-4"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="#reading-level-5"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a id="-참고자료--이진화-연구노트와-외부-논문"></a>

# 참고자료 · 이진화 연구노트와 외부 논문

<!-- reading-levels17:start -->
읽기 수준 · [LEVEL 1](#user-content-reading-level-1) · [LEVEL 2](#user-content-reading-level-2) · [LEVEL 3](#user-content-reading-level-3) · [LEVEL 4](#user-content-reading-level-4) · [LEVEL 5](#user-content-reading-level-5)

<details open>
<summary><strong>LEVEL 1 · Beginner — 목적과 동작부터</strong></summary>

<a id="reading-level-1"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 1 - Beginner

<a id="semantic-references-level-1"></a>

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 84 쪽 Binarization 연구노트는 임계값·필터·ROI·프로젝션 관련 개념과 Python 예시를 모은 자료입니다. |
| **변경** | 갭 검출 연구의 방법을 이해하는 독립 참고자료 묶음입니다.<br>이전 원고·최종 원고와 별도 목적의 자료로 연결합니다. |
| **조건** | 사진의 두 기준점을 찾아 기울기를 맞춘 뒤 측정할 영역을 고릅니다.<br>그 안에서 여섯 줄을 따라 밝고 어두운 구간을 읽어 틈 길이를 구합니다.<br>이 순서가 달라지면 서로 다른 위치를 비교할 수 있습니다. |
| **동작** | 1.<br>노트 앞부분에서 이진화 종류와 필터 분류를 읽습니다. |
| **결과** | 노트는 개념·코드 예시의 모음이며 하나의 실행 가능한 실험 프로젝트나 새 논문 성과로 세지 않습니다. |

### LEVEL 1 · 연구노트와 외부 논문의 역할

**노트는 여러 흑백 변환 방법을 배우는 자료이고 외부 논문은 다른 저자의 연구입니다.**

참고 자료가 있다고 검사 앱이 완성된 것은 아닙니다. 원고에서 어려운 임계값·필터·투영 용어를 찾아 노트와 비교해 보세요.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-1-row-1"></a> 84 쪽 Binarization 연구노트 | 전역 임계값·Otsu·적응형·반전·삼진화, 공간/주파수/BM3D 필터와 흰 픽셀의 1D 투영을 모은 개념·Python 예시 자료입니다.<br>하나의 완성된 장비 실행 프로젝트가 아닙니다. |
| <a id="layout18-table-1-row-2"></a> 21 쪽 외부 참고 논문 | 외부 저자의 Electronics 논문 DOI 10.3390/electronics14173455입니다.<br>원저자 표시와 CC BY4.0 라이선스를 유지하며 이 저장소 저자의 새 연구 실적으로 합치지 않습니다. |
| <a id="layout18-table-1-row-3"></a> 원고와 노트의 연결 | 연구노트는 임계값 선택·필터·투영 개념을 이해하는 보조 자료입니다.<br>노트의 흰 픽셀 투영 설명과 갭 원고의 검정 연속구간 측정을 같은 구현이라고 단정하지 않습니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)


</details>

<details>
<summary><strong>LEVEL 2 · Explorer — 구성과 연결 원리</strong></summary>

<a id="reading-level-2"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 2 - Explorer

<a id="semantic-references-level-2"></a>

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 84 쪽 Binarization 연구노트는 임계값·필터·ROI·프로젝션 관련 개념과 Python 예시를 모은 자료입니다. |
| **변경** | 갭 검출 연구의 방법을 이해하는 독립 참고자료 묶음입니다.<br>이전 원고·최종 원고와 별도 목적의 자료로 연결합니다. |
| **조건** | YOLO의 left_top·right_top 키포인트로 회전·위치를 정렬합니다.<br>ROI에 필터와 이진화를 적용하고 6개 샘플 라인의 1D 투영을 읽습니다.<br>투영은 한 방향의 픽셀 정보를 줄 형태로 모아 경계를 찾는 과정입니다. |
| **동작** | 1.<br>노트 앞부분에서 이진화 종류와 필터 분류를 읽습니다. |
| **결과** | 노트는 개념·코드 예시의 모음이며 하나의 실행 가능한 실험 프로젝트나 새 논문 성과로 세지 않습니다. |

### LEVEL 2 · 연구노트와 외부 논문의 역할

**전역/Otsu/적응형은 기준값을 고르는 방식, 반전/삼진화는 밝기 표현을 바꾸는 방식입니다.**

필터는 그 앞의 영상 상태를 바꾸고 투영은 결과를 한 축으로 읽습니다. 외부 논문은 이 개념을 비교하는 별도 출처입니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-6-row-1"></a> 84 쪽 Binarization 연구노트 | 전역 임계값·Otsu·적응형·반전·삼진화, 공간/주파수/BM3D 필터와 흰 픽셀의 1D 투영을 모은 개념·Python 예시 자료입니다.<br>하나의 완성된 장비 실행 프로젝트가 아닙니다. |
| <a id="layout18-table-6-row-2"></a> 21 쪽 외부 참고 논문 | 외부 저자의 Electronics 논문 DOI 10.3390/electronics14173455입니다.<br>원저자 표시와 CC BY4.0 라이선스를 유지하며 이 저장소 저자의 새 연구 실적으로 합치지 않습니다. |
| <a id="layout18-table-6-row-3"></a> 원고와 노트의 연결 | 연구노트는 임계값 선택·필터·투영 개념을 이해하는 보조 자료입니다.<br>노트의 흰 픽셀 투영 설명과 갭 원고의 검정 연속구간 측정을 같은 구현이라고 단정하지 않습니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)


</details>

<details>
<summary><strong>LEVEL 3 · Practitioner — 준비·실행·결과 확인</strong></summary>

<a id="reading-level-3"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 3 - Practitioner

<a id="semantic-references-level-3"></a>

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 84 쪽 Binarization 연구노트는 임계값·필터·ROI·프로젝션 관련 개념과 Python 예시를 모은 자료입니다. |
| **변경** | 갭 검출 연구의 방법을 이해하는 독립 참고자료 묶음입니다.<br>이전 원고·최종 원고와 별도 목적의 자료로 연결합니다. |
| **조건** | 상 단 Anisotropic 필터·임계값 100, 하단 Wiener 필터·임계값 130 같은 원고 예를 확인하세요. 5 픽셀 병합 기준은 초기 배치 실험의 경험적 설정입니다.<br>환경별 최적 기준이 입증됐다고 가정하지 않습니다. |
| **동작** | 1.<br>노트 앞부분에서 이진화 종류와 필터 분류를 읽습니다. |
| **결과** | 노트는 개념·코드 예시의 모음이며 하나의 실행 가능한 실험 프로젝트나 새 논문 성과로 세지 않습니다. |

### LEVEL 3 · 연구노트와 외부 논문의 역할

**참고 자료 단계에서는 84 쪽 노트의 필요한 예시를 먼저 고르고 원고 ROI와 다른 입력·픽셀 색 조건을 확인하세요.**

외부 논문을 인용할 때 DOI·원저자·라이선스를 함께 유지합니다. 여러 예시를 일괄 실행하는 설치 패키지로 사용하지 않습니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-11-row-1"></a> 84 쪽 Binarization 연구노트 | 전역 임계값·Otsu·적응형·반전·삼진화, 공간/주파수/BM3D 필터와 흰 픽셀의 1D 투영을 모은 개념·Python 예시 자료입니다.<br>하나의 완성된 장비 실행 프로젝트가 아닙니다. |
| <a id="layout18-table-11-row-2"></a> 21 쪽 외부 참고 논문 | 외부 저자의 Electronics 논문 DOI 10.3390/electronics14173455입니다.<br>원저자 표시와 CC BY4.0 라이선스를 유지하며 이 저장소 저자의 새 연구 실적으로 합치지 않습니다. |
| <a id="layout18-table-11-row-3"></a> 원고와 노트의 연결 | 연구노트는 임계값 선택·필터·투영 개념을 이해하는 보조 자료입니다.<br>노트의 흰 픽셀 투영 설명과 갭 원고의 검정 연속구간 측정을 같은 구현이라고 단정하지 않습니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)


</details>

<details>
<summary><strong>LEVEL 4 · Advanced — 구현·설계·실패 처리</strong></summary>

<a id="reading-level-4"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 4 - Advanced

<a id="semantic-references-level-4"></a>

| 항목 | 이 차수의 내용 |
| :---: | :--- |
| **목적** | 84 쪽 Binarization 연구노트는 임계값·필터·ROI·프로젝션 관련 개념과 Python 예시를 모은 자료입니다. |
| **변경** | 갭 검출 연구의 방법을 이해하는 독립 참고자료 묶음입니다.<br>이전 원고·최종 원고와 별도 목적의 자료로 연결합니다. |
| **조건** | 공간·주파수·비국소 필터와 순차 조합을 비교합니다.<br>정렬·ROI·임계값이 계측 결과에 함께 작용하므로 필터 단독 차이와 시스템 전체 효과를 구분합니다. 1D 투영과 그룹 병합 규칙의 경계 조건도 원문에서 확인합니다. |
| **동작** | 1.<br>노트 앞부분에서 이진화 종류와 필터 분류를 읽습니다. |
| **결과** | 노트는 개념·코드 예시의 모음이며 하나의 실행 가능한 실험 프로젝트나 새 논문 성과로 세지 않습니다. |

### LEVEL 4 · 연구노트와 외부 논문의 역할

**개념 노트의 연산과 측정 파이프라인 구현을 구분해야 합니다.**

예를 들어 흰 픽셀 투영과 검정 그룹 길이는 대상과 연산 목적이 다릅니다. 외부 논문의 설계 선택을 가져와도 이 저장소에서 검증된 변경으로 간주할 수 없습니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-16-row-1"></a> 84 쪽 Binarization 연구노트 | 전역 임계값·Otsu·적응형·반전·삼진화, 공간/주파수/BM3D 필터와 흰 픽셀의 1D 투영을 모은 개념·Python 예시 자료입니다.<br>하나의 완성된 장비 실행 프로젝트가 아닙니다. |
| <a id="layout18-table-16-row-2"></a> 21 쪽 외부 참고 논문 | 외부 저자의 Electronics 논문 DOI 10.3390/electronics14173455입니다.<br>원저자 표시와 CC BY4.0 라이선스를 유지하며 이 저장소 저자의 새 연구 실적으로 합치지 않습니다. |
| <a id="layout18-table-16-row-3"></a> 원고와 노트의 연결 | 연구노트는 임계값 선택·필터·투영 개념을 이해하는 보조 자료입니다.<br>노트의 흰 픽셀 투영 설명과 갭 원고의 검정 연속구간 측정을 같은 구현이라고 단정하지 않습니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)


</details>

<details>
<summary><strong>LEVEL 5 · Expert — 근거·프로토콜·한계 검토</strong></summary>

<a id="reading-level-5"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 5 - Expert

<a id="semantic-references-level-5"></a>

### LEVEL 5 · 연구노트와 외부 논문의 역할

**연구노트·자체 원고·외부저자 논문의 출처 경계를 유지합니다.**

노트 예시는 재현 명세나 성능 증거를 대체하지 않으며, 외부논문의 DOI/CC BY4.0/저자 표시와 이 프로젝트의 관측 범위를 분리해 검토합니다.

| 조건·자료 | 의미와 확인 방법 |
| :--- | :--- |
| <a id="layout18-table-21-row-1"></a> 84 쪽 Binarization 연구노트 | 전역 임계값·Otsu·적응형·반전·삼진화, 공간/주파수/BM3D 필터와 흰 픽셀의 1D 투영을 모은 개념·Python 예시 자료입니다.<br>하나의 완성된 장비 실행 프로젝트가 아닙니다. |
| <a id="layout18-table-21-row-2"></a> 21 쪽 외부 참고 논문 | 외부 저자의 Electronics 논문 DOI 10.3390/electronics14173455입니다.<br>원저자 표시와 CC BY4.0 라이선스를 유지하며 이 저장소 저자의 새 연구 실적으로 합치지 않습니다. |
| <a id="layout18-table-21-row-3"></a> 원고와 노트의 연결 | 연구노트는 임계값 선택·필터·투영 개념을 이해하는 보조 자료입니다.<br>노트의 흰 픽셀 투영 설명과 갭 원고의 검정 연속구간 측정을 같은 구현이라고 단정하지 않습니다. |

[동일 수준 프로젝트 안내](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)

<!-- reading-levels17:end -->

84 쪽 Binarization 연구노트는 임계값·필터·ROI·프로젝션 관련 개념과 Python 예시를 모은 자료입니다.

21 쪽 Electronics 논문은 외부 저자의 연구 참고 문헌입니다.

분야: 연구 참고자료 › 이진화·필터 학습 노트 / 외부 구조 결함 연구

[목적](#purpose) · [기능](#features) · [입출력](#flow) · [구성](#files) · [준비](#setup) · [사용법](#usage) · [결과](#results) · [제약](#limits) · [변경](#changes)

<a name="purpose"></a>

<a id="-이-단계에서-하는-일"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 연구 목적

**두 자료는 목적이 다릅니다.**

노트의 코드와 개념을 최종 갭 검출 원고의 방법에 연결해 읽되, 외부 논문의 저자·출처와 연구 성과는 해당 논문에 귀속합니다.

<a name="features"></a>

<a id="-주요-기능과-처리-방식"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 방법과 구현

| 구성 | 실제 역할 |
| :---: | :--- |
| <a id="layout18-table-22-row-1"></a> 이진화 종류 | 전역 임계값·Otsu·적응형·반전·삼진화 등 방법을 비교합니다. |
| <a id="layout18-table-22-row-2"></a> 필터와 ROI | 공간·주파수·BM3D 등 필터와 ROI 내 흰 픽셀의 1D 투영 예시를 읽습니다. |
| <a id="layout18-table-22-row-3"></a> 외부 연구 | 스마트폰 소형 모듈의 구조 결함을 실시간·노이즈 강건 방식으로 분류한 비지도 연구를 참고합니다. |
| <a id="layout18-table-22-row-4"></a> 출처 보존 | 외부 논문의 DOI10.3390/electronics14173455와 CC BY4.0·원 저자 표기를 유지합니다. |


<a name="flow"></a>

<a id="-입력--처리--출력"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 입력·처리·출력

| 입력 | 처리 | 출력 |
| :---: | :--- | :--- |
| **이진화·필터 개념** | 노트의 설명과 코드 예시를 비교 | 전처리 방식의 차이 |
| **ROI와 투영 예시** | 측정에 어떤 픽셀·방향을 사용하는지 읽기 | 갭 측정 방법을 이해할 기반 |
| **외부 논문** | 방법·ROI·복원오차 기반 분류와 한계 확인 | 관련 연구와 본 연구의 차이 |

<a name="files"></a>

<a id="-파일과-핵심-처리"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 파일별 역할

| 파일 | 이용 방법 |
| :--- | :--- |
| **[참고자료/Binarization_연구노트.pdf](../../%EC%B0%B8%EA%B3%A0%EC%9E%90%EB%A3%8C/Binarization_%EC%97%B0%EA%B5%AC%EB%85%B8%ED%8A%B8.pdf)** | 전체 원문·도표 읽기 |
| **[참고자료/electronics-14-03455.pdf](../../%EC%B0%B8%EA%B3%A0%EC%9E%90%EB%A3%8C/electronics-14-03455.pdf)** | 전체 원문·도표 읽기 |
| **[작성·게재 상태](../%EB%85%BC%EB%AC%B8%EC%83%81%ED%83%9C.md)** | **원고 비공개** · 작성·게재 상태 확인 |

<a name="setup"></a>

<a id="️-환경과-설정"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 실행 환경과 설정

| 항목 | 조건·기본값 |
| :---: | :--- |
| **연구노트** | 84 쪽 PDF·첫 기록 2025-02-18 |
| **외부 논문** | Electronics2025,14,3455·21쪽 |
| **이용 조건** | 외부 논문 원문의 CC BY4.0와 출처 확인 |

<a name="usage"></a>

<a id="-읽고-활용하는-순서"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 원고 읽기

1.

노트 앞부분에서 이진화 종류와 필터 분류를 읽습니다.
2. ROI·투영·갭 길이 예시에서 입력과 출력의 의미를 확인합니다.
3. 필요한 코드 예시의 경로·패키지·영상 조건을 따로 준비합니다.
4. 외부 논문의 서론·방법·결과·한계를 읽으며 최종 갭 검출 원고와 문제·평가 기준을 비교합니다.

<a name="results"></a>

<a id="-결과를-읽는-방법"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 결과와 해석

노트는 개념·코드 예시의 모음이며 하나의 실행 가능한 실험 프로젝트나 새 논문 성과로 세지 않습니다.

외부 논문은 Sehun Lee·Taehoon Kim·Sookyun Kim·Junho Ahn·Namgi Kim의 연구입니다. 예시·인용에는 원저자와 출처를 함께 표시합니다.

<a name="limits"></a>

<a id="️-알려진-제약과-확인-지점"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 제약과 확인 사항

| 상황 | 확인할 내용 |
| :---: | :--- |
| **코드 예시** | 한 PDF의 여러 예시를 설정 확인 없이 연속 실행하는 구성으로 보지 않습니다. |
| **실적 구분** | 외부 논문을 이 프로젝트 저자의 연구 실적으로 합치지 않습니다. |
| **입력 영상** | 제조 원영상 전체를 제공하는 자료가 아닙니다. |

<a name="changes"></a>

<a id="-이전-단계와의-변화"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 직전 단계와 비교

**갭 검출 연구의 방법을 이해하는 독립 참고자료 묶음입니다.**

이전 원고·최종 원고와 별도 목적의 자료로 연결합니다.

[직전 단계 전체 비교·구성](../revision-diffs/references-%EC%97%B4%EB%9E%8C.md) · [전체 파일 크기·해시](../revision-manifests/references.json)

<details>
<summary><strong>이 단계의 파일 기록과 전체 해시</strong></summary>

아래 내용는 해당 단계가 기록될 당시의 파일 정보입니다. 현재 첨부는 [프로젝트 자료 안내](../PAPERS.md)에서 확인할 수 있습니다.

| 파일 | 종류 | 바이트 | SHA-256 |
| :--- | :--- | ---: | :--- |
| <a id="layout18-table-27-row-1"></a> `참고자료/Binarization_연구노트.pdf` | .pdf | 15825642 | `085e7f5224e555aa6e4a2006ed865c695be778f7726442a31882932d7d08fe83` |
| <a id="layout18-table-27-row-2"></a> `참고자료/electronics-14-03455.pdf` | .pdf | 3269089 | `1b5d7c09cec6b7afab978f01b569f75bd763bc3b458d9e87cd50727317458659` |
| <a id="layout18-table-27-row-3"></a> [참고자료/ATTRIBUTION.md](../../%EC%B0%B8%EA%B3%A0%EC%9E%90%EB%A3%8C/ATTRIBUTION.md) | .md | 822 | `bf9bc7c4357a90fc6f98998dbbfe3d942bed0bb3bc11889b798fa1303d6a2e8b` |


</details>

---

[프로젝트](../../README.md) · [전체 차수](../REVISION_INDEX.md) · [자료 폴더](../../%EC%B0%B8%EA%B3%A0%EC%9E%90%EB%A3%8C)


<a id="layout18-table-12-row-1"></a><a id="layout18-table-12-row-2"></a><a id="layout18-table-12-row-3"></a><a id="layout18-table-12-row-4"></a><a id="layout18-table-17-row-1"></a><a id="layout18-table-17-row-2"></a><a id="layout18-table-17-row-3"></a><a id="layout18-table-17-row-4"></a><a id="layout18-table-2-row-1"></a><a id="layout18-table-2-row-2"></a><a id="layout18-table-2-row-3"></a><a id="layout18-table-2-row-4"></a><a id="layout18-table-7-row-1"></a><a id="layout18-table-7-row-2"></a><a id="layout18-table-7-row-3"></a><a id="layout18-table-7-row-4"></a>

</details>

