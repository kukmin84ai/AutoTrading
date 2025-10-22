# 페어 트레이딩 (Pairs Trading)

## 📌 개요
> 상관관계가 높은 두 자산 간의 가격 괴리를 이용한 시장 중립적 차익거래 전략

### 핵심 개념
- **목적**: 일시적 가격 괴리에서 수익 창출
- **적용 분야**: 주식, ETF, 선물, 암호화폐
- **주요 특징**: 베타 중립적, 평균 회귀 기반

## 🎯 이론적 배경

### 기본 원리
페어 트레이딩은 두 자산 간의 장기적 균형 관계가 일시적으로 이탈했을 때, 다시 균형으로 돌아올 것이라는 가정에 기반합니다.

### 수학적 모델
```
Spread(t) = Price_A(t) - β * Price_B(t)
Z-Score = (Spread - μ) / σ

여기서:
- β: 헤지 비율 (선형 회귀로 도출)
- μ: 스프레드의 평균
- σ: 스프레드의 표준편차
```

### 관련 이론
- 평균 회귀 이론 (Mean Reversion)
- 공적분 이론 (Cointegration Theory)
- 통계적 차익거래 (Statistical Arbitrage)

## 💡 핵심 컴포넌트

### 1. 페어 선택 (Pair Selection)
- **역할**: 거래할 자산 쌍 식별
- **특징**: 높은 상관관계, 공적분 관계
- **고려사항**:
  - 동종 업계 주식 선호
  - 유동성 확인 필수
  - 구조적 변화 가능성 검토

### 2. 공적분 검정 (Cointegration Test)
- **역할**: 장기적 균형 관계 검증
- **특징**: ADF 테스트, Johansen 테스트 활용
- **고려사항**: p-value < 0.05 기준

### 3. 스프레드 모니터링
- **역할**: 거래 시그널 생성
- **특징**: Z-score 기반 진입/청산
- **고려사항**: 동적 임계값 조정 필요

## 📊 적용 전략

### 구현 단계
1. **Phase 1: 데이터 수집 및 전처리**
   - 과거 가격 데이터 수집
   - 결측치 처리, 정규화

2. **Phase 2: 페어 분석**
   - 상관계수 계산
   - 공적분 검정 수행
   - 헤지 비율 도출

3. **Phase 3: 거래 실행**
   - 스프레드 모니터링
   - 시그널 생성
   - 포지션 관리

### 파라미터 설정
| 파라미터 | 설명 | 기본값 | 범위 |
|---------|------|--------|------|
| entry_threshold | 진입 Z-score | 2.0 | 1.5-3.0 |
| exit_threshold | 청산 Z-score | 0.0 | -0.5-0.5 |
| stop_loss | 손절 Z-score | 3.0 | 2.5-4.0 |
| lookback_period | 평균/표준편차 계산 기간 | 60일 | 30-120일 |

## 🔍 장단점 분석

### 장점
- ✅ 시장 중립적 (베타 헤지)
- ✅ 명확한 진입/청산 규칙
- ✅ 백테스팅 용이
- ✅ 리스크 관리 체계적

### 단점
- ⚠️ 관계 붕괴 리스크
- ⚠️ 거래 비용 민감도
- ⚠️ 제한된 수익 기회
- ⚠️ 과최적화 위험

### 적용 시 주의사항
- 정기적인 페어 관계 재검증 필요
- 거래 비용을 고려한 임계값 설정
- 극단적 시장 상황에서의 스탑 로스 필수

## 🧪 검증 방법

### 백테스팅 전략
```python
# 백테스팅 프레임워크
1. 훈련 기간과 테스트 기간 분리
2. Walk-forward 분석으로 과최적화 방지
3. 거래 비용 및 슬리피지 반영
4. 다양한 시장 환경에서 테스트
```

### 성능 지표
- **Sharpe Ratio**: > 1.0 목표
- **Maximum Drawdown**: < 20%
- **Win Rate**: 55-65%
- **Profit Factor**: > 1.5

## 🔗 관련 자료

### 구현 프로젝트
- [Statistical Arbitrage Strategy](../../projects/statistical-arbitrage-strategy.md) - nirajdsouza의 구현 예제

### 참고 문헌
- Gatev, Goetzmann, and Rouwenhorst (2006) - "Pairs Trading: Performance of a Relative-Value Arbitrage Rule"
- Vidyamurthy (2004) - "Pairs Trading: Quantitative Methods and Analysis"

### 추가 학습 자료
- [Quantopian Lecture Series - Pairs Trading](https://www.quantopian.com/lectures/introduction-to-pairs-trading)
- [Python for Finance - Pairs Trading Implementation](https://github.com/datacamp/courses-introduction-to-python-for-finance)

## 💬 실무 적용 노트

### 성공 사례
- **사례 1**: KO/PEP 페어 (2015-2020)
  - 연평균 수익률: 12%
  - 샤프 비율: 1.4
  - 최대 낙폭: 8%

### 실패 사례 및 교훈
- **사례**: 기술주 페어 (2020 팬데믹)
  - 구조적 변화로 관계 붕괴
  - 교훈: 정기적 관계 재검증 필수

## 📝 체크리스트
- [ ] 데이터 품질 검증
- [ ] 공적분 관계 확인
- [ ] 거래 비용 분석
- [ ] 백테스팅 완료
- [ ] 리스크 관리 규칙 설정
- [ ] 실시간 모니터링 시스템 구축

## 🔄 업데이트 이력
- 2025-10-14: 초기 문서 작성

---
*Tags: #pairs-trading #statistical-arbitrage #mean-reversion #cointegration #market-neutral*