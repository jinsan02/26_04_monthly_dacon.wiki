# 스마트 창고 출고 지연 예측 · 설계와 검증

## 데이터 구조

창고와 로봇 기록 → 레이아웃·주문 특성 → 예측 → 제출 행. 이 그림은 기능을 설명하는 논리 데이터 구조입니다.

```mermaid
flowchart LR
    N0["창고와 로봇 기록"] --> N1["레이아웃·주문 특성"] --> N2["예측"] --> N3["제출 행"]
```

## 데이터 흐름

```mermaid
flowchart LR
    N0["창고·로봇 기록"] --> N1["파생 변수"] --> N2["LightGBM"] --> N3["제출 파일"]
```

원천 기록에 레이아웃·로봇·주문 변수를 붙입니다. v10은 중요도를 기준으로 특성을 선별해 재학습하고 세 시드의 예측을 제출 형식으로 합칩니다.

## 어디서 확인할 수 있나

| 단계 | 구현·기록 |
|---|---|
| 탐색 분석 | [src/eda_visualize.py](https://github.com/jinsan02/26_04_monthly_dacon/blob/e0fd5e316bf41b7021f21776e4bf4d0fbc6c687a/src/eda_visualize.py) |
| 중요도 비교 | [src/report_importance.py](https://github.com/jinsan02/26_04_monthly_dacon/blob/e0fd5e316bf41b7021f21776e4bf4d0fbc6c687a/src/report_importance.py) |
| 최종 제출 모델 | [src/baseline_lightgbm_v10.py](https://github.com/jinsan02/26_04_monthly_dacon/blob/e0fd5e316bf41b7021f21776e4bf4d0fbc6c687a/src/baseline_lightgbm_v10.py) |

## 검증 결과와 범위

마지막 제출은 v10 LightGBM 3시드 앙상블이며 최종 424위/607팀입니다. 창고 운영 효과를 측정한 결과는 없습니다.

[기존 상세 문서](https://github.com/jinsan02/26_04_monthly_dacon/blob/e0fd5e316bf41b7021f21776e4bf4d0fbc6c687a/README.md)

## 결과를 다시 확인하는 방법

같은 제출 버전인지 확인한 뒤 입력 열과 제출 CSV 형식을 대조합니다. 특성 중요도는 모델이 사용한 신호로 해석하고 창고 지연의 인과 효과로 해석하지 않습니다.
