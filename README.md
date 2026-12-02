<div align="center">

# CNC 밀링 공구마모 예측

**센서 시계열 데이터로 공구 마모 여부를 분류하고, 실시간 예측에 쓸 수 있는 모델을 고른 졸업논문 연구**

부산대학교 나노메카트로닉스공학과 · 2020

![Python](https://img.shields.io/badge/Python-306998?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-17335D?style=flat-square)
![LightGBM](https://img.shields.io/badge/LightGBM-0A6865?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

</div>

## Overview

CNC 밀링 가공에서 공구가 마모되면 가공 품질이 떨어지고, 작업자가 이를 늦게 발견하면 불량 부품이 나옵니다. 기존 연구들은 머신러닝 알고리즘을 소개하거나 비교하는 데 그쳤고, 실제 현장에서 필요한 것은 **지금 이 공구가 마모됐는지 실시간으로 판단하는 것**입니다.

이 연구는 CNC 밀링 센서 데이터에 **작업시간(Work Time)** 지표를 함께 두고, 9개 분류 모델을 ACC·F1·ROC-AUC·작업시간으로 비교해 실시간 공구마모 예측에 가장 효율적인 알고리즘을 도출했습니다. 덤으로 공구 마모, 불완전 공정, 육안검사 실패 각각의 주요 피처도 확인했습니다.

## Dataset

Kaggle에 공개된 CNC 밀링 데이터셋(University of Michigan SMART LAB, 2″×2″×1.5″ 왁스 블록 가공)을 사용했습니다.

| 파일 | 내용 |
| --- | --- |
| `train.csv` | 실험 설정 라벨 18행 × 7열 — `material`, `feedrate`, `clamp_pressure`, `tool_condition`(worn/unworn), `machining_finalized`, `passed_visual_inspection` |
| `experiment_01.csv` ~ `experiment_18.csv` | 실험별 시계열 센서 로그 48열 — X·Y·Z축, 스핀들(S1)의 위치·속도·가속도·전류·전압·출력, `Machining_Process`(Layer 1 Up ~ Layer 3 Down, Repositioning 등) |

두 파일을 실험 번호(`No`)로 이어 붙여 **25,286행 × 51열**의 학습 데이터프레임을 만들고, `tool_condition`을 마모 1 / 미마모 0으로 라벨링했습니다(원핫인코딩에 해당). 데이터 파일은 저작권상 저장소에 포함하지 않았습니다.

## Pipeline

```mermaid
flowchart LR
    A["train.csv<br/>실험 라벨 18건"] --> C["데이터프레임 결합"]
    B["experiment_01~18.csv<br/>센서 시계열"] --> C
    C --> D["결측치·변수형 처리<br/>라벨링 worn=1 / unworn=0"]
    D --> E["EDA<br/>feature count·pairplot·boxplot·heatmap"]
    E --> F["9개 분류 모델 학습"]
    F --> G["성과지표<br/>ACC · F1 · ROC-AUC · Work Time"]
    G --> H["ACC·시간 가중 점수로<br/>최종 모델 선정"]
```

## Key Files

| 파일 | 역할 |
| --- | --- |
| `이젠_완성_거의.ipynb` | 논문 본 실험 — EDA → 데이터프레임 제작 → 9개 모델 비교까지 한 번에 담은 노트북 |
| `졸논_EDA.ipynb` | 데이터 탐색(pairplot, boxplot, heatmap, 피처 분포) |
| `졸논과정_5개모델비교.ipynb` | RF·KNN·Logistic Regression·SVM·SGD 5개 모델 비교 |
| `졸논과정중_랜포.ipynb` | Random Forest를 3개 타깃(공구마모·가공완료·육안검사)에 적용, 피처 중요도 확인 |
| `xgboost.ipynb` | XGBoost 실험 |
| `졸논과정_마할라노비스거리법.ipynb` | 마할라노비스 거리·PCA를 이용한 이상탐지 접근 검증(이 데이터에는 부적합 결론) |
| `데이터_프레임_제작_및_NN실험__CNC.ipynb`, `케라스_모델_연습.ipynb` | Keras 신경망 비교 실험 |
| `디시젼 트리.ipynb`, `최종+1단계_실험.ipynb` | Decision Tree 및 피처 축소 후 재실험 |
| `데이터_전처리_후_결과.ipynb`, `졸업논문과정.ipynb` | 전처리 결과 정리, 발표용 정리본 |

## Results

논문 성과지표 표(작업시간 = 모델 학습에 걸린 시간, 가중 점수 = ACC 계열 순위 + 작업시간 순위):

| 모델 | Work Time (s) | ACC | F1 | AUC | 최종 순위 |
| --- | ---: | ---: | ---: | ---: | :---: |
| **LGBM** | **2.98** | **0.9957** | **0.9960** | **0.996** | **1위** |
| XGBoost | 3.76 | 0.9743 | 0.9758 | 0.973 | 2위 |
| KNN | 4.60 | 0.7555 | 0.7643 | 0.756 | 3위 |
| Decision Tree 1 | 4.64 | 0.9864 | 0.9872 | 0.986 | 3위 |
| Decision Tree 2 (튜닝) | 4.74 | 0.9909 | 0.9915 | 0.991 | 3위 |
| Random Forest | 5.17 | 0.9937 | 0.9940 | 0.993 | 4위 |
| SGD | 4.45 | 0.4779 | 0.4725 | 0.481 | 5위 |
| Logistic Regression | 4.60 | 0.5258 | 0.5764 | 0.521 | 6위 |
| Linear SVM | 4.91 | 0.5382 | 0.6029 | 0.529 | 7위 |

- **결론**: 정확도만 보면 Random Forest(0.9937)도 충분히 높지만, 학습 시간까지 반영하면 **LGBM이 1위**였습니다. XGBoost보다 가볍고 빠른 GBM 계열이라 실시간 공구마모 예측에 가장 적합하다고 판단했습니다.
- EDA에서는 결정 라벨과 유의미한 상관을 보이는 피처가 뚜렷하지 않아, 변수형 변환·라벨링 외에 스케일링 같은 특별한 전처리는 생략했습니다. 상대적으로는 **전류(current)** 관련 변수가 가공 상태와 상관이 있었습니다.
- 후속 과제로 피처 중요도 상위 변수만으로 학습, 스태킹 앙상블, 시계열 특화 모델(RNN·LSTM) 비교를 제안했습니다.

## Tech Stack

`Python` · `pandas` · `NumPy` · `scikit-learn` (RandomForest, LogisticRegression, KNN, DecisionTree, SGD, LinearSVC) · `XGBoost` · `LightGBM` · `Keras` · `matplotlib` · `seaborn` · `plotly`

## Run

노트북은 Kaggle 환경(`/kaggle/input`) 또는 같은 폴더에 `train.csv`, `experiment_01.csv` ~ `experiment_18.csv`를 둔 상태에서 실행합니다. 일부 노트북 상단에 Colab 배지가 있습니다.

## Reference

- [논문 발표자료 (PDF)](https://github.com/yjyjyjcho/BIGDataCampus_project_Remotion-/files/5660530/CNC._._._201210334.pdf)
- BenJamin Neef et al. (2018). *Tool Wear and Surface Quality Monitoring Using High Frequency CNC Machine Tool Current Signature*, IEEE INDIN 2018
- Hovhannes Sadoyan et al. (2006). *Data mining algorithm for manufacturing process control*, Int J Adv Manuf Technol 28
- 이수용, 이경중 (2011). *시계열자료의 데이터마이닝을 위한 패턴분류모델 설계 및 성능비교*, 한국지능시스템학회논문지 21(6)
