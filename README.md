# Portfolio Risk and Return Analysis - NSE Stocks
## Stocks Used (8)
RELIANCE, TCS, HDFCBANK, INFY, ITC, TITAN, SBIN, TATAMOTORS

## Period
5 Years - Daily Data from Yahoo Finance

## Method
- Daily Returns -> Annual Return = Mean * 252
- Annual Volatility = Std * sqrt(252)
- Risk Free Rate = 6%
- Sharpe Ratio = (Return - Risk Free) / Volatility
- 5000 Random Portfolios Simulated - Efficient Frontier

## Results

### Individual Stocks
| Stock | Return | Volatility | Sharpe |
| TITAN | 18.38% | 23.43% | 0.45 |
| SBIN | 16.72% | 26.66% | 0.34 |
| ITC | 9.46% | 20.07% | 0.17 |

### Max Sharpe Portfolio
Return: 15.05% | Risk: 17.28% | Sharpe: 0.52
SBIN 49.1% | TITAN 23.2% | RELIANCE 9.4%

### Minimum Risk Portfolio
Return: 7.60% | Risk: 14.05% | Sharpe: 0.11
ITC 27.0% | TCS 20.8% | HDFCBANK 15.6%

## Conclusion
Diversification reduces risk. Max Sharpe portfolio gives best risk-adjusted return. SBIN and TITAN drove returns, while ITC and TCS reduced risk.
