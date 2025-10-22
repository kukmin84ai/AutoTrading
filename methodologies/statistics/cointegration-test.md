# 공적분 검정 (Cointegration Test)

## 📌 개요
> 두 개 이상의 비정상 시계열이 장기적으로 안정적인 균형 관계를 가지는지 검정하는 통계적 방법

### 핵심 개념
- **목적**: 시계열 간 장기 균형 관계 파악
- **적용 분야**: 페어 트레이딩, 헤징 전략, 거시경제 분석
- **주요 특징**: 가성회귀 방지, 장기 관계 식별, 평균 회귀 특성

## 🎯 이론적 배경

### 정상성과 단위근
```
정상 시계열 (Stationary): I(0)
- 평균과 분산이 시간에 불변
- 자기공분산이 시차에만 의존

비정상 시계열 (Non-stationary): I(1)
- 단위근을 가짐
- 평균이나 분산이 시간에 따라 변함

공적분 관계:
두 I(1) 시계열 X_t, Y_t에 대해
Y_t - βX_t = ε_t ~ I(0)
이면 X_t와 Y_t는 공적분 관계
```

### 경제학적 의미
- **장기 균형**: 단기적으로 이탈하더라도 장기적으로 회귀
- **오차수정 메커니즘**: 균형에서 벗어나면 복원력 작용
- **헤징 관계**: 적절한 비율로 결합 시 정상 시계열 형성

## 🔬 주요 검정 방법

### 1. Engle-Granger 2단계 검정

#### Step 1: 공적분 회귀
```python
import statsmodels.api as sm
from statsmodels.tsa.stattools import adfuller

def engle_granger_test(y, x):
    """
    Engle-Granger 2단계 공적분 검정
    """
    # Step 1: 공적분 회귀
    x_const = sm.add_constant(x)
    model = sm.OLS(y, x_const).fit()

    # 잔차 추출
    residuals = model.resid

    # Step 2: 잔차의 단위근 검정 (ADF Test)
    adf_result = adfuller(residuals)

    return {
        'beta': model.params[1],      # 공적분 계수
        'residuals': residuals,        # 잔차
        'adf_statistic': adf_result[0],
        'p_value': adf_result[1],
        'critical_values': adf_result[4],
        'is_cointegrated': adf_result[1] < 0.05
    }
```

#### 해석 기준
```
H0: 공적분 관계 없음 (잔차가 비정상)
H1: 공적분 관계 있음 (잔차가 정상)

p-value < 0.05 → H0 기각 → 공적분 관계 존재
```

### 2. Johansen 검정

#### 특징
- 다변량 공적분 검정 가능
- 공적분 벡터 개수 파악
- VAR 모델 기반

```python
from statsmodels.tsa.vector_ar.vecm import coint_johansen

def johansen_test(data, det_order=0, k_ar_diff=1):
    """
    Johansen 공적분 검정

    det_order:
        -1: 상수항 없음
         0: 제약 상수항
         1: 비제약 상수항
    """
    result = coint_johansen(data, det_order, k_ar_diff)

    # Trace 통계량
    trace_stat = result.lr1
    trace_crit = result.cvt

    # Maximum Eigenvalue 통계량
    eigen_stat = result.lr2
    eigen_crit = result.cvm

    # 공적분 벡터
    eigenvectors = result.evec
    eigenvalues = result.eig

    # 공적분 관계 개수 판정
    n_coint = 0
    for i in range(len(trace_stat)):
        if trace_stat[i] > trace_crit[i, 1]:  # 5% 유의수준
            n_coint += 1

    return {
        'n_cointegrating': n_coint,
        'eigenvectors': eigenvectors,
        'trace_stat': trace_stat,
        'eigen_stat': eigen_stat
    }
```

### 3. Phillips-Ouliaris 검정

```python
from statsmodels.tsa.stattools import coint

def phillips_ouliaris_test(y, x):
    """
    Phillips-Ouliaris 공적분 검정
    """
    score, p_value, _ = coint(y, x, trend='c')

    return {
        'test_statistic': score,
        'p_value': p_value,
        'is_cointegrated': p_value < 0.05
    }
```

## 💡 실제 구현 가이드

### 1. 데이터 전처리
```python
def prepare_data_for_cointegration(price_series1, price_series2):
    """
    공적분 검정을 위한 데이터 준비
    """
    # 1. 로그 변환 (선택적)
    log_prices1 = np.log(price_series1)
    log_prices2 = np.log(price_series2)

    # 2. 결측치 처리
    data = pd.DataFrame({
        'series1': log_prices1,
        'series2': log_prices2
    }).dropna()

    # 3. 정상성 검정
    adf_test1 = adfuller(data['series1'])
    adf_test2 = adfuller(data['series2'])

    # 둘 다 I(1)인지 확인
    is_i1_series1 = adf_test1[1] > 0.05  # 비정상
    is_i1_series2 = adf_test2[1] > 0.05  # 비정상

    if not (is_i1_series1 and is_i1_series2):
        print("경고: 두 시계열이 모두 I(1)이 아닙니다")

    return data
```

### 2. 페어 트레이딩용 공적분 분석
```python
class CointegrationPairTrading:
    def __init__(self, lookback_period=252):
        self.lookback_period = lookback_period
        self.beta = None
        self.spread_mean = None
        self.spread_std = None

    def test_cointegration(self, price1, price2):
        """
        공적분 검정 및 스프레드 계산
        """
        # Engle-Granger 검정
        result = engle_granger_test(price1, price2)

        if result['is_cointegrated']:
            self.beta = result['beta']
            spread = price1 - self.beta * price2
            self.spread_mean = spread.mean()
            self.spread_std = spread.std()

            return {
                'cointegrated': True,
                'hedge_ratio': self.beta,
                'spread': spread,
                'z_score': (spread - self.spread_mean) / self.spread_std
            }
        else:
            return {'cointegrated': False}

    def generate_signals(self, current_price1, current_price2):
        """
        거래 시그널 생성
        """
        if self.beta is None:
            return 0

        spread = current_price1 - self.beta * current_price2
        z_score = (spread - self.spread_mean) / self.spread_std

        if z_score > 2:  # 매도 시그널
            return -1
        elif z_score < -2:  # 매수 시그널
            return 1
        elif abs(z_score) < 0.5:  # 청산 시그널
            return 0

        return None  # 홀드
```

### 3. 롤링 윈도우 공적분
```python
def rolling_cointegration(data, window_size=60, step_size=5):
    """
    시간에 따른 공적분 관계 변화 추적
    """
    results = []

    for i in range(0, len(data) - window_size, step_size):
        window_data = data.iloc[i:i+window_size]

        test_result = engle_granger_test(
            window_data.iloc[:, 0],
            window_data.iloc[:, 1]
        )

        results.append({
            'date': data.index[i+window_size],
            'p_value': test_result['p_value'],
            'beta': test_result['beta'],
            'is_cointegrated': test_result['is_cointegrated']
        })

    return pd.DataFrame(results)
```

## 📊 페어 선택 전략

### 1. 산업 기반 접근
```python
def find_cointegrated_pairs_by_sector(stock_data, sector_mapping):
    """
    섹터별 공적분 페어 찾기
    """
    cointegrated_pairs = []

    for sector, stocks in sector_mapping.items():
        # 같은 섹터 내 주식들만 비교
        for i, stock1 in enumerate(stocks):
            for stock2 in stocks[i+1:]:
                result = engle_granger_test(
                    stock_data[stock1],
                    stock_data[stock2]
                )

                if result['is_cointegrated']:
                    cointegrated_pairs.append({
                        'pair': (stock1, stock2),
                        'sector': sector,
                        'p_value': result['p_value'],
                        'beta': result['beta']
                    })

    return sorted(cointegrated_pairs, key=lambda x: x['p_value'])
```

### 2. 통계적 스크리닝
```python
def statistical_pair_screening(returns_data, n_top_pairs=10):
    """
    상관관계와 공적분을 결합한 페어 선택
    """
    pairs_analysis = []

    # 1단계: 상관계수 필터링
    corr_matrix = returns_data.corr()
    high_corr_pairs = []

    for i in range(len(corr_matrix.columns)):
        for j in range(i+1, len(corr_matrix.columns)):
            if corr_matrix.iloc[i, j] > 0.8:  # 높은 상관관계
                high_corr_pairs.append(
                    (corr_matrix.columns[i], corr_matrix.columns[j])
                )

    # 2단계: 공적분 검정
    for stock1, stock2 in high_corr_pairs:
        result = engle_granger_test(
            returns_data[stock1],
            returns_data[stock2]
        )

        if result['is_cointegrated']:
            # 추가 메트릭 계산
            spread = returns_data[stock1] - result['beta'] * returns_data[stock2]
            half_life = calculate_half_life(spread)

            pairs_analysis.append({
                'pair': (stock1, stock2),
                'correlation': corr_matrix.loc[stock1, stock2],
                'p_value': result['p_value'],
                'beta': result['beta'],
                'half_life': half_life
            })

    # 최적 페어 선택
    return sorted(pairs_analysis, key=lambda x: x['half_life'])[:n_top_pairs]
```

## 🔍 장단점 및 한계

### 장점
- ✅ 가성회귀 문제 해결
- ✅ 장기 균형 관계 식별
- ✅ 헤징 비율 제공
- ✅ 통계적 근거 명확

### 단점
- ⚠️ 구조적 변화에 취약
- ⚠️ 표본 크기에 민감
- ⚠️ 비선형 관계 포착 어려움
- ⚠️ 과거 관계가 미래 보장 안 함

### 실무 적용 시 주의사항
1. **정기적 재검정**: 공적분 관계는 시간에 따라 변할 수 있음
2. **경제적 타당성**: 통계적 관계와 경제적 논리 모두 고려
3. **다중 검정 문제**: 많은 페어 테스트 시 유의수준 조정
4. **거래 비용**: 빈번한 리밸런싱 비용 고려

## 🧪 검증 및 모니터링

### 안정성 테스트
```python
def cointegration_stability_test(price1, price2, test_periods=10):
    """
    공적분 관계의 시간적 안정성 테스트
    """
    period_length = len(price1) // test_periods
    beta_values = []
    p_values = []

    for i in range(test_periods):
        start_idx = i * period_length
        end_idx = (i + 1) * period_length

        result = engle_granger_test(
            price1[start_idx:end_idx],
            price2[start_idx:end_idx]
        )

        beta_values.append(result['beta'])
        p_values.append(result['p_value'])

    # 베타의 안정성 확인
    beta_std = np.std(beta_values)
    avg_p_value = np.mean(p_values)

    return {
        'beta_stability': beta_std < 0.1,  # 임계값
        'consistent_cointegration': avg_p_value < 0.05,
        'beta_range': (min(beta_values), max(beta_values))
    }
```

## 🔗 관련 자료

### 구현 프로젝트
- [Statistical Arbitrage Strategy](../../projects/statistical-arbitrage-strategy.md)
- [Pairs Trading](../trading-strategies/pairs-trading.md)

### 참고 문헌
- Engle & Granger (1987) - "Co-integration and Error Correction"
- Johansen (1991) - "Estimation and Hypothesis Testing of Cointegration Vectors"
- Alexander (2001) - "Market Models: A Guide to Financial Data Analysis"

## 📝 체크리스트
- [ ] 데이터 정상성 검정
- [ ] 적절한 검정 방법 선택
- [ ] 유의수준 설정
- [ ] 경제적 타당성 검토
- [ ] 안정성 테스트 수행
- [ ] 거래 비용 분석

## 🔄 업데이트 이력
- 2025-10-14: 초기 문서 작성

---
*Tags: #cointegration #pairs-trading #statistical-arbitrage #time-series #econometrics*