# 백테스팅 프레임워크 (Backtesting Framework)

## 📌 개요
> 과거 데이터를 사용하여 트레이딩 전략의 성과를 시뮬레이션하고 평가하는 체계적인 방법론

### 핵심 개념
- **목적**: 전략 검증, 리스크 평가, 파라미터 최적화
- **적용 분야**: 퀀트 트레이딩, 알고리즘 매매, 포트폴리오 관리
- **주요 특징**: 과거 데이터 기반, 시뮬레이션 환경, 성과 측정

## 🎯 백테스팅 유형

### 1. 벡터화 백테스팅 (Vectorized Backtesting)
```python
class VectorizedBacktest:
    """
    빠른 실행 속도, 단순 전략에 적합
    """
    def __init__(self, data, strategy):
        self.data = data
        self.strategy = strategy

    def run(self):
        # 전체 시그널을 한 번에 계산
        signals = self.strategy.generate_signals(self.data)

        # 벡터 연산으로 수익률 계산
        returns = self.data['returns'] * signals.shift(1)

        return {
            'returns': returns,
            'cumulative_returns': (1 + returns).cumprod(),
            'final_return': (1 + returns).cumprod().iloc[-1] - 1
        }
```

### 2. 이벤트 드리븐 백테스팅 (Event-Driven Backtesting)
```python
class EventDrivenBacktest:
    """
    복잡한 전략, 실제 거래 환경 시뮬레이션
    """
    def __init__(self, data_handler, strategy, portfolio, execution):
        self.data = data_handler
        self.strategy = strategy
        self.portfolio = portfolio
        self.execution = execution
        self.events_queue = queue.Queue()

    def run(self):
        while True:
            # 데이터 업데이트
            if self.data.continue_backtest:
                self.data.update_bars()
            else:
                break

            # 이벤트 처리
            while not self.events_queue.empty():
                event = self.events_queue.get()

                if event.type == 'MARKET':
                    self.strategy.calculate_signals(event)
                elif event.type == 'SIGNAL':
                    self.portfolio.update_signal(event)
                elif event.type == 'ORDER':
                    self.execution.execute_order(event)
                elif event.type == 'FILL':
                    self.portfolio.update_fill(event)

        return self.portfolio.get_performance()
```

## 💡 핵심 컴포넌트

### 1. 데이터 관리자 (Data Handler)
```python
class DataHandler:
    """
    과거 데이터 관리 및 제공
    """
    def __init__(self, symbol_list, start_date, end_date):
        self.symbol_list = symbol_list
        self.start_date = start_date
        self.end_date = end_date
        self.data = {}

    def load_data(self):
        """데이터 로드 및 전처리"""
        for symbol in self.symbol_list:
            # 가격 데이터 로드
            df = pd.read_csv(f'data/{symbol}.csv', index_col='Date', parse_dates=True)

            # 조정 종가 계산
            df['adj_close'] = df['Close'] * df['Adj Close'] / df['Close']

            # 수익률 계산
            df['returns'] = df['adj_close'].pct_change()

            # 기술적 지표 추가
            df['SMA_20'] = df['adj_close'].rolling(20).mean()
            df['SMA_50'] = df['adj_close'].rolling(50).mean()
            df['RSI'] = self.calculate_rsi(df['adj_close'])

            self.data[symbol] = df[self.start_date:self.end_date]

    def get_latest_bars(self, symbol, N=1):
        """최근 N개 바 데이터 반환"""
        return self.data[symbol].iloc[-N:]
```

### 2. 전략 모듈 (Strategy)
```python
class Strategy(ABC):
    """
    트레이딩 전략 기본 클래스
    """
    @abstractmethod
    def generate_signals(self, data):
        """시그널 생성 로직"""
        pass

class MovingAverageCrossover(Strategy):
    """
    이동평균 교차 전략 예시
    """
    def __init__(self, short_window=20, long_window=50):
        self.short_window = short_window
        self.long_window = long_window

    def generate_signals(self, data):
        signals = pd.DataFrame(index=data.index)
        signals['signal'] = 0

        # 이동평균 계산
        signals['short_ma'] = data['close'].rolling(self.short_window).mean()
        signals['long_ma'] = data['close'].rolling(self.long_window).mean()

        # 시그널 생성
        signals.loc[signals['short_ma'] > signals['long_ma'], 'signal'] = 1
        signals.loc[signals['short_ma'] <= signals['long_ma'], 'signal'] = -1

        # 포지션 변화 시점
        signals['positions'] = signals['signal'].diff()

        return signals
```

### 3. 포트폴리오 관리자 (Portfolio)
```python
class Portfolio:
    """
    포지션 및 성과 관리
    """
    def __init__(self, initial_capital=100000):
        self.initial_capital = initial_capital
        self.current_capital = initial_capital
        self.positions = {}
        self.trades = []
        self.equity_curve = []

    def update_position(self, symbol, quantity, price):
        """포지션 업데이트"""
        if symbol not in self.positions:
            self.positions[symbol] = {'quantity': 0, 'avg_price': 0}

        current_qty = self.positions[symbol]['quantity']
        current_avg = self.positions[symbol]['avg_price']

        # 새로운 평균 가격 계산
        if current_qty + quantity != 0:
            new_avg = (current_qty * current_avg + quantity * price) / (current_qty + quantity)
        else:
            new_avg = 0

        self.positions[symbol] = {
            'quantity': current_qty + quantity,
            'avg_price': new_avg
        }

        # 자본 업데이트
        self.current_capital -= quantity * price

        # 거래 기록
        self.trades.append({
            'timestamp': datetime.now(),
            'symbol': symbol,
            'quantity': quantity,
            'price': price,
            'type': 'BUY' if quantity > 0 else 'SELL'
        })

    def calculate_portfolio_value(self, current_prices):
        """포트폴리오 가치 계산"""
        portfolio_value = self.current_capital

        for symbol, position in self.positions.items():
            if position['quantity'] != 0:
                portfolio_value += position['quantity'] * current_prices[symbol]

        self.equity_curve.append(portfolio_value)
        return portfolio_value
```

### 4. 실행 관리자 (Execution Handler)
```python
class ExecutionHandler:
    """
    주문 실행 및 슬리피지/수수료 처리
    """
    def __init__(self, commission_rate=0.001, slippage_rate=0.0005):
        self.commission_rate = commission_rate
        self.slippage_rate = slippage_rate

    def execute_order(self, order):
        """주문 실행 시뮬레이션"""
        # 슬리피지 적용
        if order.direction == 'BUY':
            fill_price = order.price * (1 + self.slippage_rate)
        else:
            fill_price = order.price * (1 - self.slippage_rate)

        # 수수료 계산
        commission = abs(order.quantity * fill_price * self.commission_rate)

        # 체결 이벤트 생성
        fill_event = FillEvent(
            timestamp=order.timestamp,
            symbol=order.symbol,
            exchange='BACKTEST',
            quantity=order.quantity,
            direction=order.direction,
            fill_price=fill_price,
            commission=commission
        )

        return fill_event
```

## 📊 성과 측정 지표

### 1. 수익률 지표
```python
class PerformanceMetrics:
    """
    백테스트 성과 측정
    """
    def __init__(self, returns, benchmark_returns=None):
        self.returns = returns
        self.benchmark = benchmark_returns

    def calculate_metrics(self):
        metrics = {}

        # 기본 수익률
        metrics['total_return'] = (1 + self.returns).cumprod().iloc[-1] - 1
        metrics['annual_return'] = self.returns.mean() * 252

        # 변동성
        metrics['volatility'] = self.returns.std() * np.sqrt(252)

        # 샤프 비율
        risk_free_rate = 0.02
        metrics['sharpe_ratio'] = (metrics['annual_return'] - risk_free_rate) / metrics['volatility']

        # 최대 낙폭
        cumulative = (1 + self.returns).cumprod()
        running_max = cumulative.expanding().max()
        drawdown = (cumulative - running_max) / running_max
        metrics['max_drawdown'] = drawdown.min()

        # 승률
        metrics['win_rate'] = len(self.returns[self.returns > 0]) / len(self.returns)

        # 손익비
        avg_win = self.returns[self.returns > 0].mean()
        avg_loss = abs(self.returns[self.returns < 0].mean())
        metrics['profit_loss_ratio'] = avg_win / avg_loss if avg_loss != 0 else np.inf

        # 칼마 비율
        metrics['calmar_ratio'] = metrics['annual_return'] / abs(metrics['max_drawdown'])

        # 소르티노 비율
        downside_returns = self.returns[self.returns < 0]
        downside_deviation = downside_returns.std() * np.sqrt(252)
        metrics['sortino_ratio'] = (metrics['annual_return'] - risk_free_rate) / downside_deviation

        # 베타 (벤치마크 대비)
        if self.benchmark is not None:
            covariance = self.returns.cov(self.benchmark)
            benchmark_variance = self.benchmark.var()
            metrics['beta'] = covariance / benchmark_variance

            # 알파
            metrics['alpha'] = metrics['annual_return'] - (risk_free_rate +
                               metrics['beta'] * (self.benchmark.mean() * 252 - risk_free_rate))

        return metrics
```

### 2. 거래 분석
```python
def analyze_trades(trades_df):
    """
    거래 상세 분석
    """
    analysis = {}

    # 거래 횟수
    analysis['total_trades'] = len(trades_df)
    analysis['avg_trades_per_day'] = len(trades_df) / trades_df['date'].nunique()

    # 보유 기간
    analysis['avg_holding_period'] = trades_df.groupby('trade_id')['holding_days'].mean().mean()

    # 거래당 수익
    analysis['avg_profit_per_trade'] = trades_df['profit'].mean()
    analysis['max_profit'] = trades_df['profit'].max()
    analysis['max_loss'] = trades_df['profit'].min()

    # 연속 승/패
    analysis['max_consecutive_wins'] = calculate_max_consecutive(trades_df['profit'] > 0)
    analysis['max_consecutive_losses'] = calculate_max_consecutive(trades_df['profit'] < 0)

    return analysis
```

## 🔧 고급 기법

### 1. Walk-Forward 분석
```python
class WalkForwardAnalysis:
    """
    파라미터 과최적화 방지
    """
    def __init__(self, data, strategy_class, optimization_window, test_window):
        self.data = data
        self.strategy_class = strategy_class
        self.optimization_window = optimization_window
        self.test_window = test_window

    def run(self):
        results = []
        total_periods = len(self.data) // self.test_window

        for period in range(total_periods):
            # 최적화 구간
            opt_start = period * self.test_window
            opt_end = opt_start + self.optimization_window

            # 테스트 구간
            test_start = opt_end
            test_end = test_start + self.test_window

            # 파라미터 최적화
            best_params = self.optimize_parameters(
                self.data[opt_start:opt_end]
            )

            # 테스트
            strategy = self.strategy_class(**best_params)
            backtest = VectorizedBacktest(
                self.data[test_start:test_end],
                strategy
            )
            performance = backtest.run()

            results.append({
                'period': period,
                'params': best_params,
                'performance': performance
            })

        return results
```

### 2. 몬테카를로 분석
```python
def monte_carlo_analysis(returns, n_simulations=1000, n_periods=252):
    """
    미래 성과 분포 시뮬레이션
    """
    results = []

    for _ in range(n_simulations):
        # 부트스트랩 샘플링
        simulated_returns = np.random.choice(returns, size=n_periods, replace=True)

        # 누적 수익률
        cumulative_return = (1 + simulated_returns).prod() - 1

        results.append(cumulative_return)

    # 통계 분석
    percentiles = np.percentile(results, [5, 25, 50, 75, 95])

    return {
        'mean_return': np.mean(results),
        'std_return': np.std(results),
        'percentiles': dict(zip([5, 25, 50, 75, 95], percentiles)),
        'probability_of_loss': len([r for r in results if r < 0]) / n_simulations
    }
```

### 3. 시장 체제 필터링
```python
class MarketRegimeFilter:
    """
    시장 상황별 전략 적용
    """
    def __init__(self, volatility_threshold=0.2):
        self.volatility_threshold = volatility_threshold

    def identify_regime(self, data):
        """시장 체제 식별"""
        # 변동성 계산
        volatility = data['returns'].rolling(20).std() * np.sqrt(252)

        # 추세 계산
        trend = data['close'].rolling(50).mean()
        trend_slope = trend.diff()

        # 체제 분류
        regime = pd.Series(index=data.index, dtype=str)
        regime[volatility < self.volatility_threshold] = 'low_vol'
        regime[volatility >= self.volatility_threshold] = 'high_vol'
        regime[trend_slope > 0] = regime + '_uptrend'
        regime[trend_slope <= 0] = regime + '_downtrend'

        return regime

    def apply_regime_filter(self, signals, regime):
        """체제별 시그널 필터링"""
        filtered_signals = signals.copy()

        # 고변동성 시장에서는 포지션 축소
        filtered_signals[regime.str.contains('high_vol')] *= 0.5

        # 하락 추세에서는 롱 포지션 제한
        filtered_signals[(regime.str.contains('downtrend')) & (signals > 0)] = 0

        return filtered_signals
```

## 🔍 주의사항 및 함정

### 1. 과최적화 (Overfitting)
```python
def detect_overfitting(in_sample_performance, out_sample_performance):
    """
    과최적화 탐지
    """
    # 성과 차이 계산
    performance_gap = abs(in_sample_performance - out_sample_performance)

    # 과최적화 지표
    overfitting_score = performance_gap / in_sample_performance

    warnings = []
    if overfitting_score > 0.3:
        warnings.append("높은 과최적화 위험")

    if in_sample_performance > 0.5 and out_sample_performance < 0:
        warnings.append("In-sample과 out-sample 성과 역전")

    return {
        'overfitting_score': overfitting_score,
        'warnings': warnings
    }
```

### 2. 생존자 편향 (Survivorship Bias)
```python
def adjust_for_survivorship_bias(data, delisted_stocks):
    """
    상장폐지 종목 포함
    """
    # 상장폐지 종목 데이터 추가
    for stock in delisted_stocks:
        if stock['delist_date'] >= data.index[0]:
            # 상장폐지 이전 데이터만 포함
            stock_data = stock['data'][:stock['delist_date']]
            data = pd.concat([data, stock_data])

    return data
```

### 3. 미래 정보 누출 (Look-ahead Bias)
```python
def prevent_lookahead_bias(data, signal_delay=1):
    """
    미래 정보 누출 방지
    """
    # 시그널 지연 적용
    signals = generate_signals(data)
    signals = signals.shift(signal_delay)  # 최소 1일 지연

    # 데이터 가용성 확인
    for indicator in ['earnings', 'economic_data']:
        # 실제 발표일 기준으로 데이터 사용
        data[indicator] = data[indicator].shift(get_release_lag(indicator))

    return signals
```

## 📋 백테스팅 체크리스트

### 데이터 품질
- [ ] 조정 종가 사용 (배당/분할 조정)
- [ ] 상장폐지 종목 포함
- [ ] 거래 정지 기간 처리
- [ ] 데이터 정확성 검증

### 거래 비용
- [ ] 브로커 수수료
- [ ] 슬리피지
- [ ] 시장 충격 비용
- [ ] 세금 고려

### 리스크 관리
- [ ] 포지션 크기 제한
- [ ] 최대 낙폭 제한
- [ ] 레버리지 제한
- [ ] 분산 투자 규칙

### 검증
- [ ] Out-of-sample 테스트
- [ ] Walk-forward 분석
- [ ] 몬테카를로 시뮬레이션
- [ ] 다양한 시장 환경 테스트

## 🔗 관련 자료

### 구현 프로젝트
- [Statistical Arbitrage Strategy](../../projects/statistical-arbitrage-strategy.md)
- [Options Finance Analysis](../../projects/options-finance-analysis.md)

### 참고 문헌
- Prado, M. L. (2018) - "Advances in Financial Machine Learning"
- Chan, E. P. (2009) - "Quantitative Trading"
- Aronson, D. (2007) - "Evidence-Based Technical Analysis"

### 오픈소스 프레임워크
- [Zipline](https://github.com/quantopian/zipline)
- [Backtrader](https://github.com/mementum/backtrader)
- [PyAlgoTrade](https://github.com/gbeced/pyalgotrade)
- [VectorBT](https://github.com/polakowo/vectorbt)

## 🔄 업데이트 이력
- 2025-10-14: 초기 문서 작성

---
*Tags: #backtesting #quantitative-trading #strategy-validation #performance-metrics #risk-management*