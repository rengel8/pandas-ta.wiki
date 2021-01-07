Implementation status comparison between _**TA-lib**_, _**tulip**_, _**bfx-hf-indicators**_ and _**Pandas TA**_. This table was generated from a spreadsheet converted to [Markdown](https://www.tablesgenerator.com/markdown_tables), using some [icons](https://gist.github.com/rxaviers/7360908).

This table is not intended to emphasize deviations of quantity between the mentioned frameworks. It's more about knowing conventions and comparing algorithms with implementation-quality in mind. As of Jan. 2021 there are 169 entries in the table below.


| Abbreviation | Indicator Name | TA-lib | tulip | bfx-hf-indicators | Pandas TA |
|:-:|:-:|:-:|:-:|:-:|:-:|
| abberation | Aberration | :x: | :x: | :x: | :heavy_check_mark: |
| accbands | Acceleration Bands | :x: | :x: | Acceleration ? | :heavy_check_mark: |
| ad | (Chaikin) Accumulation/Distribution Line | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| adosc | (Chaikin) Accumulation/Distribution Oscillator | :heavy_check_mark: | :heavy_check_mark: | Accumulative Swing Index ? | :heavy_check_mark: |
| adx | Average Directional Movement Index | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| adxr | Average Directional Movement Rating | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: |
| alma | Arnoud Legoux Moving Average | :x: | :x: | :heavy_check_mark: | :x: |
| amat | Archer Moving Averages Trends | :x: | :x: | :x: | :heavy_check_mark: |
| ao | Awesome Oscillator | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| aobv | Archer On-Balance Volume | :x: | :x: | :x: | :heavy_check_mark: |
| apo | Absolute Price Oscillator | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| aroon | Aroon | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| aroonosc | Aroon Oscillator | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: |
| atr | Average True Range | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| avgprice | Average Price | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: |
| bbands | Bollinger Bands | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| beta | Beta | :heavy_check_mark: | :x: | :x: | :x: |
| bias | Bias | :x: | :x: | :x: | :heavy_check_mark: |
| bop | Balance of Power | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| brar | BRAR | :x: | :x: | :x: | :heavy_check_mark: |
| cci | Commodity Channel Index | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| cfo | Chande Forecast Oscillator | :x: | fosc ? | :x: | :heavy_check_mark: |
| cg | Center of Gravity | :x: | :x: | :x: | :heavy_check_mark: |
| chop | Choppiness Index | :x: | :x: | :x: | :heavy_check_mark: |
| cksp | Chande Kroll Stop | :x: | :x: | :x: | :heavy_check_mark: |
| cmf | Chaikin Money Flow | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: |
| cmo | Chande Momentum Oscillator | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| coppock | Coppock Curve | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: |
| correl | Pearson's Correlation Coefficient | :heavy_check_mark: | :x: | :x: | :x: |
| cvi | Chaikins Volatility | :x: | :heavy_check_mark: | :x: | :x: |
| decay | Linear Decay | :x: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| decreasing | Decreasing | :x: | :x: | :x: | :heavy_check_mark: |
| dema | Double Exponential Moving Average | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| di | Directional Indicator (plus/minus) | PLUS_DI, MINUS_DI | :heavy_check_mark: | :x: | :x: |
| dm | Directional Movement (plus/minus) | PLUS_DM, MINUS_DM | :heavy_check_mark: | :x: | :x: |
| donchian | Donchian Channel | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: |
| dpo | Detrended Price Oscillator | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| dx | Directional Movement Index | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: |
| edecay | Exponential Decay | :x: | :heavy_check_mark: | :x: | :x: |
| efi | Elder's Force Index | :x: | :x: | :x: | :heavy_check_mark: |
| ema | Exponential Moving Average | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| emv | Ease of Movement | :x: | :heavy_check_mark: | :heavy_check_mark: | :x: |
| entropy | Entropy over Period | :x: | :x: | :x: | :heavy_check_mark: |
| envelope  | Envelope | :x: | :x: | :heavy_check_mark: | :x: |
| eom | Ease of Movement | :x: | :x: | :x: | :heavy_check_mark: |
| er | Efficiency Ratio | :x: | :x: | :x: | :heavy_check_mark: |
| eri | Elder Ray Index | :x: | :x: | :x: | :heavy_check_mark: |
| fisher | Fisher Transform | :x: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| fosc | Forecast Oscillator | :x: | :heavy_check_mark: | :x: | cfo ? |
| fwma | Fibonacci's Weighted Moving Average | :x: | :x: | :x: | :heavy_check_mark: |
| ha | Heikin-Ashi | :x: | :x: | :x: | :heavy_check_mark: |
| hilo | Gann High-Low Activator | :x: | :x: | :x: | :heavy_check_mark: |
| hl2 | High-Low Average | :x: | :x: | :x: | :heavy_check_mark: |
| hlc3 | High-Low-Close Average (Typical Price) | typprice | typprice | :x: | :heavy_check_mark: |
| hma | Hull Moving Average | :x: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| ht_dcperiod | Hilbert Transform - Dominant Cycle Period | :heavy_check_mark: | :x: | :x: | :x: |
| ht_dcphase | Hilbert Transform - Dominant Cycle Phase | :heavy_check_mark: | :x: | :x: | :x: |
| ht_phaser | Hilbert Transform - Phasor Components | :heavy_check_mark: | :x: | :x: | :x: |
| ht_sine | Hilbert Transform - SineWave | :heavy_check_mark: | :x: | :x: | :x: |
| ht_trendline | Hilbert Transform - Instantaneous Trendline | :heavy_check_mark: | :x: | :x: | :x: |
| ht_trendmode | Hilbert Transform - Trend vs Cycle Mode | :heavy_check_mark: | :x: | :x: | :x: |
| ichimoku | Ichimoku Kinkō Hyō | :x: | :x: | :x: | :heavy_check_mark: |
| increasing | Increasing | :x: | :x: | :x: | :heavy_check_mark: |
| inertia | Inertia | :x: | :x: | :x: | :heavy_check_mark: |
| kama | Kaufman Adaptive Moving Average | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| kc | Keltner Channel | :x: | :x: | :x: | :heavy_check_mark: |
| kdj | KDJ | :x: | :x: | :x: | :heavy_check_mark: |
| kst | KST Oscillator | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: |
| kurtosis | Kurtosis over Period | :x: | :x: | :x: | :heavy_check_mark: |
| kvo | Klinger Volume Oscillator | :x: | :heavy_check_mark: | :x: | :x: |
| linearreg | Linear Regression | :heavy_check_mark: | LINREG | :x: | linreg |
| linearreg_angle | Linear Regression Angle | :heavy_check_mark: | :x: | :x: | :x: |
| linearreg_intercept | Linear Regression Intercept | :heavy_check_mark: | LINREGINTERCEPT | :x: | :x: |
| linearreg_slope | Linear Regression Slope | :heavy_check_mark: | LINREGSLOPE | :x: | :x: |
| log_return | Log Return | :x: | :x: | :x: | :heavy_check_mark: |
| long_run | Long Run | :x: | :x: | :x: | :heavy_check_mark: |
| macd | Moving Average Convergence/Divergence | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| macdext | MACD with controllable MA type | :heavy_check_mark: | :x: | :x: | :x: |
| mad | Mean Absolute Deviation over Period | :x: | :x: | :x: | :heavy_check_mark: |
| mama | MESA Adaptive Moving Average | :heavy_check_mark: | :x: | :x: | :x: |
| marketfi | Market Facilitation Index | :x: | :heavy_check_mark: | :x: | :x: |
| mass | Mass Index | :x: | :heavy_check_mark: | :heavy_check_mark: | massi |
| max | Maximum In Period | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: |
| maxindex | Index of Highest Value of Period | :heavy_check_mark: | :x: | :x: | :x: |
| md | Mean Deviation Over Period | :x: | :heavy_check_mark: | :x: | variance |
| median | Median over Period | medprice | medprice | :x: | :heavy_check_mark: |
| mfi | Money Flow Index | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| midpoint | Midpoint | :x: | :x: | :x: | :heavy_check_mark: |
| midprice | Midprice | :x: | :x: | :x: | :heavy_check_mark: |
| min | Minimum In Period | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: |
| minindex | Index of Lowest Value of Period | :heavy_check_mark: | :x: | :x: | :x: |
| minmax | Lowest and highest values of Period | :heavy_check_mark: | :x: | :x: | :x: |
| minmaxindex | Indices of Lowest and highest values of Period | :heavy_check_mark: | :x: | :x: | :x: |
| mom | Momentum | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| msw | Mesa Sine Wave | :x: | :heavy_check_mark: | :x: | :x: |
| natr | Normalized Average True Range | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| nvi | Negative Volume Index | :x: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| nvol | Net Volume | :x: | :x: | :heavy_check_mark: | :x: |
| obv | On Balance Volume | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| ohlc4  | Open-High-Low-Close Average | :x: | :x: | :x: | :heavy_check_mark: |
| pchan | Price Channel | :x: | :x: | :heavy_check_mark: | :x: |
| pdist | Price Distance | :x: | :x: | :x: | :heavy_check_mark: |
| percent_return | Percent Return | :x: | :x: | :x: | :heavy_check_mark: |
| pgo | Pretty Good Oscillator | :x: | :x: | :x: | :heavy_check_mark: |
| posc | Price Oscillator | :x: | :x: | :heavy_check_mark: | :x: |
| ppo | Percentage Price Oscillator | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| psar | Parabolic SAR | SAR | :heavy_check_mark: | :x: | :heavy_check_mark: |
| psarext | Parabolic SAR - Extended | SAREXT | :x: | :x: | :x: |
| psl | Psychological Line | :x: | :x: | :x: | :heavy_check_mark: |
| pvi | Positive Volume Index | :x: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| pvo | Percentage Volume Oscillator | :x: | :x: | :x: | :heavy_check_mark: |
| pvol | Price-Volume | :x: | :x: | :x: | :heavy_check_mark: |
| pvt | Price Volume Trend  | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: |
| pwma | Pascal's Weighted Moving Average | :x: | :x: | :x: | :heavy_check_mark: |
| qqe | Quantitative Qualitative Estimation | :x: | :x: | :x: | :heavy_check_mark: |
| qstick | Qstick | :x: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| quantile | Quantile over Period | :x: | :x: | :x: | :heavy_check_mark: |
| roc | Rate of Change : ((price/prevPrice)-1)*100 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| rocp | Rate of change Percentage: (price-prevPrice)/prevPrice | :heavy_check_mark: | :x: | :x: | :x: |
| rocr | Rate of Change Ratio: (price/prevPrice) | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: |
| rocr100 | Rate of Change Ratio 100 scale: (price/prevPrice)*100 | :heavy_check_mark: | :x: | :x: | :x: |
| rsi | Relative Strength Index | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| rsx | Relative Strength Xtra | :x: | :x: | :x: | :heavy_check_mark: |
| rvgi | Relative Vigor Index | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: |
| rvi | Relative Volatility Index | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: |
| short_run | Short Run | :x: | :x: | :x: | :heavy_check_mark: |
| sinwma | Sine Weighted Moving Average | :x: | :x: | :x: | :heavy_check_mark: |
| skew | Skew over Period | :x: | :x: | :x: | :heavy_check_mark: |
| slope | Slope | :x: | :x: | :x: | :heavy_check_mark: |
| sma | Simple Moving Average | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| smi | SMI Ergodic  | :x: | :x: | :x: | :heavy_check_mark: |
| squeeze | Squeeze | :x: | :x: | :x: | :heavy_check_mark: |
| ssf | Ehler's Super Smoother Filter  | :x: | :x: | :x: | :heavy_check_mark: |
| stddev | Standard Deviation Over Period | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | stdev |
| stderr | Standard Error Over Period | :x: | :heavy_check_mark: | :x: | :x: |
| stoch | Stochastic Oscillator | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| stochf | Stochastic Fast | :heavy_check_mark: | :x: | :x: | :x: |
| stochrsi | Stochastic Relative Strength Index | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| sum | Sum Over Period | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: |
| supertrend | Supertrend | :x: | :x: | :x: | :heavy_check_mark: |
| swma | Symmetric Weighted Moving Average | :x: | :x: | :x: | :heavy_check_mark: |
| t3 | Triple Exponential Moving Average (T3) | :heavy_check_mark: | :x: | :x: | :heavy_check_mark: |
| tema | Triple Exponential Moving Average | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| thermo | Elder's Thermometer | :x: | :x: | :x: | :heavy_check_mark: |
| trange | True Range | :heavy_check_mark: | TR | :x: | true_range |
| trend_return | Trend Return  | :x: | :x: | :x: | :heavy_check_mark: |
| trima | Triangular Moving Average | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| trix | Trix | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| tsf | Time Series Forecast | :heavy_check_mark: | :heavy_check_mark: | :x: | cfo ? |
| tsi | True Strength Index  | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: |
| ttm_trend | TTM Trend  | :x: | :x: | :x: | :heavy_check_mark: |
| typprice | Typical Price | :heavy_check_mark: | :heavy_check_mark: | :x: | hlc3 |
| ui | Ulcer Index | :x: | :x: | :x: | :heavy_check_mark: |
| ultosc | Ultimate Oscillator | :heavy_check_mark: | :heavy_check_mark: | :x: | uo |
| var | Variance Over Period | :heavy_check_mark: | :heavy_check_mark: | :x: | variance |
| vidya | Variable Index Dynamic Average | :x: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| volatility | Annualized Historical Volatility | :x: | :heavy_check_mark: | :x: | :x: |
| vortex | Vortex | :x: | :x: | :x: | :heavy_check_mark: |
| vosc | Volume Oscillator | :x: | :heavy_check_mark: | :heavy_check_mark: | :x: |
| vp | Volume Profile  | :x: | :x: | :x: | :heavy_check_mark: |
| vwap | Volume Weighted Average Price | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: |
| vwma | Volume Weighted Moving Average | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| wad | Williams Accumulation/Distribution | :x: | :heavy_check_mark: | :x: | :x: |
| wclprice | Weighted Close Price | :heavy_check_mark: | WCPRICE | :x: | wcp ? |
| wilders | Wilders Smoothing (WildeR's Moving Average?) | :x: | :heavy_check_mark: | :x: | rma ? |
| willr | Williams %R | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| wma | Weighted Moving Average | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| zlema | Zero-Lag Exponential Moving Average | :x: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| zscore | Z Score | :x: | :x: | :x: | :heavy_check_mark: |

**Sources:**
* https://www.ta-lib.org/function.html, 138 entries (excl. 61 candle pattern)
* https://tulipindicators.org/list, 104 indicators (vector functions were not included)
* https://github.com/bitfinexcom/bfx-hf-indicators, 45 indicators