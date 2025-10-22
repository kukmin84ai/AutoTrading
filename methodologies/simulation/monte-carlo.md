# 몬테카를로 시뮬레이션 (Monte Carlo Simulation)

## 📌 개요
> 무작위 샘플링을 통해 복잡한 금융 시스템의 확률적 결과를 추정하는 계산 알고리즘

### 핵심 개념
- **목적**: 불확실성 하에서의 의사결정 지원 및 리스크 정량화
- **적용 분야**: 옵션 가격 결정, VaR 계산, 포트폴리오 최적화, 리스크 관리
- **주요 특징**: 확률적 접근, 대량 시나리오 생성, 분포 추정

## 🎯 이론적 배경

### 기본 원리
대수의 법칙(Law of Large Numbers)에 기반하여, 충분히 많은 무작위 샘플을 생성하면 실제 분포에 수렴합니다.

### 수학적 모델

#### 1. 기하 브라운 운동 (Geometric Brownian Motion)
```
dS_t = μS_t dt + σS_t dW_t

이산화:
S_{t+Δt} = S_t × exp((μ - σ²/2)Δt + σ√Δt × Z)

여기서:
- S_t: 시점 t의 자산 가격
- μ: 드리프트(기대수익률)
- σ: 변동성
- Z: 표준정규분포 난수
- W_t: 위너 과정
```

#### 2. 경로 생성
```python
def generate_price_paths(S0, mu, sigma, T, dt, n_paths):
    """
    S0: 초기 가격
    mu: 연간 수익률
    sigma: 연간 변동성
    T: 만기 (년)
    dt: 시간 간격
    n_paths: 시뮬레이션 경로 수
    """
    n_steps = int(T / dt)
    paths = np.zeros((n_paths, n_steps + 1))
    paths[:, 0] = S0

    for t in range(1, n_steps + 1):
        Z = np.random.standard_normal(n_paths)
        paths[:, t] = paths[:, t-1] * np.exp(
            (mu - 0.5 * sigma**2) * dt +
            sigma * np.sqrt(dt) * Z
        )
    return paths
```

### 관련 이론
- 확률론과 확률과정
- 이토 적분 (Ito's Calculus)
- 중심극한정리 (Central Limit Theorem)
- 분산 감소 기법 (Variance Reduction)

## 💡 핵심 컴포넌트

### 1. 난수 생성기 (Random Number Generator)
- **역할**: 품질 높은 무작위 수 생성
- **특징**: 유사난수, 준난수(Quasi-Random)
- **고려사항**:
  - Mersenne Twister
  - Sobol 수열
  - 재현가능성을 위한 시드 설정

### 2. 확률 모델
- **역할**: 기초 자산의 움직임 모델링
- **특징**: GBM, Jump Diffusion, Stochastic Volatility
- **고려사항**:
  - 모델 선택의 적절성
  - 파라미터 추정
  - 모델 리스크

### 3. 수렴성 검증
- **역할**: 시뮬레이션 정확도 확인
- **특징**: 표준오차 계산, 신뢰구간
- **고려사항**:
  - 충분한 시뮬레이션 횟수
  - 수렴 속도
  - 계산 효율성

## 📊 금융 응용 사례

### 1. 옵션 가격 결정
```python
def monte_carlo_option_price(S0, K, r, sigma, T, n_simulations, option_type='call'):
    """
    유럽형 옵션 가격 계산
    """
    # 만기 시점 주가 시뮬레이션
    ST = S0 * np.exp(
        (r - 0.5 * sigma**2) * T +
        sigma * np.sqrt(T) * np.random.standard_normal(n_simulations)
    )

    # 페이오프 계산
    if option_type == 'call':
        payoffs = np.maximum(ST - K, 0)
    else:
        payoffs = np.maximum(K - ST, 0)

    # 현재가치로 할인
    option_price = np.exp(-r * T) * np.mean(payoffs)
    std_error = np.std(payoffs) / np.sqrt(n_simulations)

    return option_price, std_error
```

### 2. Value at Risk (VaR) 계산
```python
def calculate_var_monte_carlo(portfolio_value, returns_params, confidence_level=0.95, n_simulations=10000):
    """
    포트폴리오 VaR 계산
    """
    # 수익률 시뮬레이션
    simulated_returns = np.random.normal(
        returns_params['mean'],
        returns_params['std'],
        n_simulations
    )

    # 포트폴리오 가치 계산
    portfolio_values = portfolio_value * (1 + simulated_returns)

    # VaR 계산
    var = np.percentile(portfolio_values, (1 - confidence_level) * 100)
    cvar = portfolio_values[portfolio_values <= var].mean()

    return var, cvar
```

### 3. 델타 헤징 시뮬레이션
```python
def delta_hedging_simulation(option_params, hedge_frequency, n_paths):
    """
    델타 헤징 PnL 시뮬레이션
    """
    pnl_results = []

    for path in range(n_paths):
        # 주가 경로 생성
        price_path = generate_price_path(option_params)

        # 헤징 실행
        hedging_pnl = execute_hedging(price_path, hedge_frequency)

        pnl_results.append(hedging_pnl)

    return analyze_pnl_distribution(pnl_results)
```

## 🔧 분산 감소 기법

### 1. 대조 변량법 (Antithetic Variates)
```python
def antithetic_monte_carlo(S0, K, r, sigma, T, n_simulations):
    Z = np.random.standard_normal(n_simulations // 2)
    Z_anti = -Z  # 대조 변량
    Z_all = np.concatenate([Z, Z_anti])

    ST = S0 * np.exp((r - 0.5 * sigma**2) * T + sigma * np.sqrt(T) * Z_all)
    payoffs = np.maximum(ST - K, 0)

    return np.exp(-r * T) * np.mean(payoffs)
```

### 2. 제어 변량법 (Control Variates)
```python
def control_variate_monte_carlo(target_function, control_function, known_mean):
    X = target_function()
    Y = control_function()

    # 상관계수 계산
    cov_XY = np.cov(X, Y)[0, 1]
    var_Y = np.var(Y)
    c = -cov_XY / var_Y

    # 조정된 추정치
    X_cv = X + c * (Y - known_mean)

    return np.mean(X_cv)
```

### 3. 중요도 샘플링 (Importance Sampling)
- 관심 영역에 더 많은 샘플 할당
- 희귀 사건 시뮬레이션에 유용

## 📊 성능 최적화

### 병렬 처리
```python
from multiprocessing import Pool

def parallel_monte_carlo(func, n_simulations, n_cores):
    simulations_per_core = n_simulations // n_cores

    with Pool(n_cores) as pool:
        results = pool.map(func, [simulations_per_core] * n_cores)

    return np.concatenate(results)
```

### GPU 가속
```python
import cupy as cp  # CUDA 지원

def gpu_monte_carlo(S0, K, r, sigma, T, n_simulations):
    # GPU에서 난수 생성
    Z = cp.random.standard_normal(n_simulations)

    # GPU에서 계산
    ST = S0 * cp.exp((r - 0.5 * sigma**2) * T + sigma * cp.sqrt(T) * Z)
    payoffs = cp.maximum(ST - K, 0)

    # CPU로 결과 전송
    return cp.asnumpy(cp.exp(-r * T) * cp.mean(payoffs))
```

## 🔍 장단점 분석

### 장점
- ✅ 복잡한 금융상품 가격 결정 가능
- ✅ 경로 의존적 옵션 처리 가능
- ✅ 다차원 문제 해결 가능
- ✅ 직관적이고 유연함
- ✅ 병렬화 용이

### 단점
- ⚠️ 계산 집약적
- ⚠️ 수렴 속도가 느림 (O(1/√n))
- ⚠️ 난수 품질에 민감
- ⚠️ 바이어스 가능성
- ⚠️ 모델 리스크

### 적용 시 주의사항
- 충분한 시뮬레이션 횟수 확보
- 난수 생성기 품질 검증
- 수렴성 확인 필수
- 분산 감소 기법 활용

## 🧪 검증 방법

### 벤치마크 비교
```python
def validate_monte_carlo():
    # Black-Scholes 해석해와 비교
    bs_price = black_scholes_price(S0, K, r, sigma, T)
    mc_price, std_error = monte_carlo_option_price(S0, K, r, sigma, T, 100000)

    error = abs(mc_price - bs_price)
    confidence_interval = 1.96 * std_error

    assert error < confidence_interval, "몬테카를로 오차가 신뢰구간을 벗어남"
```

### 수렴성 테스트
```python
def convergence_test(n_simulations_list):
    results = []

    for n in n_simulations_list:
        price, _ = monte_carlo_option_price(S0, K, r, sigma, T, n)
        results.append(price)

    # 수렴 그래프 플로팅
    plt.plot(n_simulations_list, results)
    plt.axhline(y=true_price, color='r', linestyle='--')
    plt.xlabel('시뮬레이션 횟수')
    plt.ylabel('옵션 가격')
```

## 🔗 관련 자료

### 구현 프로젝트
- [Options Finance Analysis](../../projects/options-finance-analysis.md) - 델타 헤징 시뮬레이션

### 참고 문헌
- Glasserman, P. (2003) - "Monte Carlo Methods in Financial Engineering"
- Jäckel, P. (2002) - "Monte Carlo Methods in Finance"

### 추가 학습 자료
- [Python Monte Carlo Tutorial](https://github.com/quantecon/quantecon-notebooks-python)
- [QuantLib Monte Carlo Examples](https://www.quantlib.org/)

## 💬 실무 적용 노트

### 시뮬레이션 횟수 가이드라인
| 용도 | 권장 시뮬레이션 수 | 정확도 |
|-----|-------------------|--------|
| 초기 테스트 | 1,000 - 10,000 | ±5% |
| 일반 분석 | 10,000 - 100,000 | ±1% |
| 정밀 계산 | 100,000 - 1,000,000 | ±0.3% |
| 리스크 관리 | 1,000,000+ | ±0.1% |

### 계산 시간 최적화 팁
1. 벡터화 연산 활용
2. 불필요한 중간 저장 최소화
3. 적절한 분산 감소 기법 선택
4. 병렬 처리 구현

## 📝 체크리스트
- [ ] 확률 모델 선택 및 검증
- [ ] 파라미터 추정 완료
- [ ] 난수 생성기 품질 테스트
- [ ] 수렴성 확인
- [ ] 분산 감소 기법 적용
- [ ] 벤치마크 비교 검증
- [ ] 계산 효율성 최적화

## 🔄 업데이트 이력
- 2025-10-14: 초기 문서 작성

---
*Tags: #monte-carlo #simulation #options-pricing #risk-management #stochastic-modeling*