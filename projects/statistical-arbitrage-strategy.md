# Statistical Arbitrage Strategy Project

## 프로젝트 정보
- **Repository**: https://github.com/nirajdsouza/statistical-arbitage-strategy
- **목적**: 페어 트레이딩을 통한 통계적 차익거래 전략 구현 및 백테스팅
- **기술 스택**: Python, Pandas, NumPy, Matplotlib
- **상태**: 교육용 프로젝트 (완료)

## 📊 핵심 개념

### 1. 페어 트레이딩 (Pairs Trading)
- **정의**: 장기적 가격 관계를 가진 두 자산 간의 스프레드를 거래하는 전략
- **기본 원리**: 평균 회귀(Mean Reversion) 활용
- **예시**: Coca-Cola (KO) vs PepsiCo (PEP)

### 2. 공적분 검정 (Cointegration Testing)
- **목적**: 두 자산 간 장기적 균형 관계 확인
- **기준**: p-value < 0.05
- **의미**: 두 시계열이 장기적으로 함께 움직임

### 3. 스프레드 모델링
- **계산 방법**: 선형 회귀를 통한 스프레드 도출
- **스프레드 = 실제 가격 - 예측 가격**
- **정규화**: Z-score 변환으로 표준화

## 💡 거래 전략 메커니즘

### 진입/청산 시그널
1. **진입 조건**
   - Long: 스프레드 < (평균 - 2σ)
   - Short: 스프레드 > (평균 + 2σ)

2. **청산 조건**
   - 스프레드가 평균으로 회귀 시 포지션 청산

3. **리스크 관리**
   - 스탑 로스: 3σ 이상 이탈 시
   - 포지션 사이징: 켈리 공식 적용 가능

## 🔬 백테스팅 프레임워크

```python
# 의사코드 - 통계적 차익거래 전략
class StatisticalArbitrage:
    def __init__(self, asset1, asset2, entry_threshold=2, exit_threshold=0):
        self.asset1 = asset1
        self.asset2 = asset2
        self.entry_z = entry_threshold
        self.exit_z = exit_threshold

    def test_cointegration(self):
        # ADF 테스트로 공적분 검정
        # p-value < 0.05 확인
        pass

    def calculate_spread(self):
        # 선형 회귀로 헤지 비율 계산
        # spread = asset1 - hedge_ratio * asset2
        pass

    def generate_signals(self, spread):
        # Z-score 기반 시그널 생성
        z_score = (spread - mean) / std
        return trading_signals

    def backtest(self, initial_capital):
        # 과거 데이터로 전략 시뮬레이션
        # 수익률, 샤프 비율 계산
        pass
```

## 📈 성과 지표

### 주요 평가 메트릭
1. **수익성 지표**
   - 총 수익률
   - 연환산 수익률
   - 샤프 비율

2. **리스크 지표**
   - 최대 낙폭(MDD)
   - 베타 중립성
   - 변동성

3. **거래 효율성**
   - 승률
   - 평균 수익/손실 비율
   - 거래 빈도

## 🔗 관련 방법론

### 추출 가능한 방법론
1. [페어 트레이딩 전략](../methodologies/trading-strategies/pairs-trading.md) (작성 예정)
2. [공적분 검정 방법](../methodologies/statistics/cointegration-test.md) (작성 예정)
3. [평균 회귀 전략](../methodologies/trading-strategies/mean-reversion.md) (작성 예정)
4. [통계적 차익거래](../methodologies/trading-strategies/statistical-arbitrage.md) (작성 예정)

## 🎯 실무 활용 방안

### 적용 가능 시장
1. **주식 시장**
   - 동종 업계 주식 페어
   - ETF 페어 트레이딩

2. **암호화폐**
   - 거래소 간 차익거래
   - 유사 토큰 페어 트레이딩

3. **선물 시장**
   - 캘린더 스프레드
   - 상품 간 스프레드

### 확장 가능성
- **다중 페어**: 3개 이상 자산의 바스켓 트레이딩
- **머신러닝 통합**: 동적 임계값 조정
- **고빈도 거래**: 실시간 스프레드 모니터링

## 💬 실무 적용 노트

### 성공 요인
1. 적절한 페어 선택 (높은 상관관계, 공적분)
2. 거래 비용 최소화
3. 적절한 레버리지 사용

### 주의사항
- 구조적 변화로 인한 관계 붕괴 리스크
- 과최적화 방지
- 유동성 리스크 관리

## 📚 추가 학습 자료
- Gatev, Goetzmann, and Rouwenhorst (2006) - "Pairs Trading: Performance of a Relative-Value Arbitrage Rule"
- Vidyamurthy (2004) - "Pairs Trading: Quantitative Methods and Analysis"

## 🏷️ Tags
#pairs-trading #statistical-arbitrage #cointegration #mean-reversion #backtesting #quantitative-trading

---
*Last Updated: 2025-10-14*