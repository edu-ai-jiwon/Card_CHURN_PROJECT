# Credit Card Churn Prediction (VIP Customers)

## 📌 1. Project Overview

본 프로젝트는 2018년 7월~12월 카드 이용 데이터를 기반으로  
VIP 고객의 이탈 여부를 정의하고 예측 모델을 구축하는 것을 목표로 한다.

이탈은 단순 사용금액 0원이 아닌,  
**2개월 이상 카드 미사용 상태**로 정의하였다.

---

## 📊 2. Data Description

- 기간: 2018.07 ~ 2018.12
- 데이터 규모: 약 3,585,552 rows
- 주요 변수:
  - 이용금액 (당월, R3M, R12M)
  - 업종별 이용금액 (쇼핑, 교통, 사교활동 등)
  - 카드 보유 및 이용 정보
  - 연체 및 잔액 정보
  - VIP 등급 코드

---

## 🎯 3. Churn Definition

이탈 정의
의미:
- 0개월 → 당월 사용
- 1개월 → 일시적 미사용 가능
- **2개월 이상 → 실질적 이용 중단으로 판단**

이탈 비율: 약 10~11%

---

## 🧹 4. Data Preprocessing

- 타겟 생성: `이용후경과월_신용 >= 2`
- 데이터 누수 방지를 위해 제거한 변수:
  - 이용후경과월_신용
  - 탈회 관련 변수
  - 고객 식별자
  - 미래 정보(next_usage)
- 범주형 변수 → One-Hot Encoding 적용
- Train/Test split: 80/20 (stratified)

---

## 🤖 5. Model

- Model: RandomForestClassifier
- n_estimators: 300
- max_depth: 10
- class_weight: balanced
- random_state: 42

---

## 📈 6. Model Performance

### Overall Test Performance

| Class | Precision | Recall | F1-score |
|-------|----------|--------|----------|
| 0 (Active) | 0.97 | 0.95 | 0.96 |
| 1 (Churn)  | 0.63 | 0.72 | 0.68 |

- Accuracy: 0.93
- Churn Recall: 0.72
- Churn F1-score: 0.68

해석:
- 실제 이탈 고객의 72%를 탐지
- 이탈 예측 고객 중 63%가 실제 이탈

---

## 🔍 7. Feature Importance (Top Variables)

상위 중요 변수:

1. 이용금액_쇼핑
2. 이용금액_신용_B0M
3. 이용금액_사교활동
4. 이용금액_R3M_신용
5. 이용금액_신용_R12M

### Insight

이탈 여부는 주로 **소비 활동 감소와 밀접한 관련**을 보였다.  
특히 쇼핑 및 최근 사용금액 관련 변수가 가장 중요한 역할을 했다.

---

## 💡 8. Key Takeaways

- 단순 미사용(0원)보다 2개월 미사용이 더 안정적인 이탈 기준이었음
- 소비 패턴이 이탈 예측에 가장 큰 영향을 미침
- RandomForest 기준 F1-score 0.68로 실무 적용 가능한 수준의 성능 확보

---

## 🛠️ 9. How to Run

```bash
pip install -r requirements.txt
