<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=393E46&height=100&section=header" alt="" />

<p align="center">
  <a href="https://www.linkedin.com/in/samoradc/"><img src="https://readme-typing-svg.demolab.com/?color=00bfbf&center=true&vCenter=true&width=1000&size=40&lines=I%27m+Davi+Samora;Senior+Data+Scientist;Machine+Learning+Researcher;Quantitative+Research+Fellow;HFT%2C+MFT+%26+Statistical+Arbitrage;Welcome+To+My+GitHub+%F0%9F%98%8E" alt="I'm Davi Samora, Senior Data Scientist, Machine Learning Researcher and Quantitative Research Fellow working on HFT, MFT and statistical arbitrage" /></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/samoradc/"><img src="https://img.shields.io/badge/LinkedIn-393E46?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="https://medium.com/@samora.davi"><img src="https://img.shields.io/badge/Medium-393E46?style=for-the-badge&logo=medium&logoColor=00bfbf" alt="Medium" /></a>
</p>

## About me

I'm a senior data scientist, machine learning researcher and quantitative research fellow. My research covers high-frequency trading, mid-frequency trading and statistical arbitrage, with a focus on market microstructure, statistical learning and latent market state estimation. What interests me most is telling signal from noise, so I take an idea from the first hypothesis through out-of-sample validation, cost-aware backtesting and simulated execution.

On the academic side, I take graduate courses in Operations Research and Applied Mathematics at ITA (Aeronautics Institute of Technology, Brazil) and study high-frequency strategies in the HFT School at CMF (Center of Mathematical Finance). My research is on sequential inference for evaluating volatility forecasts under measurement noise, with experiments on about 4.1 billion recorded trades.

I work mostly in Python and Rust. I qualified for the Campus Final of the Global Market Making Games and currently compete in the Numerai tournament.

## Skills

| Area | What I work with |
| :--- | :--- |
| **High-frequency trading** | Short-horizon return forecasting, order-flow and queue imbalance, Hawkes processes, markouts, maker/taker dynamics, market-making research, queue position and latency simulation |
| **Mid-frequency trading** | Momentum, trend following and mean-reversion signals, funding and carry, cross-sectional forecasting with boosted trees, liquidation-driven signals, volatility forecasting, adaptive estimation |
| **Statistical arbitrage** | Pairs trading, PCA residual reversion with s-scores, perpetual against spot basis, cash and carry, cross-exchange analysis |
| **Market microstructure** | Tick and L2 order book data, microprice, spread and liquidity dynamics, latent market states |
| **Volatility** | Realized volatility, stochastic modeling, ARIMA and GARCH, QLIKE, delta hedging, gamma scalping |
| **Statistical validation** | Sequential inference, walk-forward, purged and combinatorial cross-validation (CPCV), PBO, Deflated Sharpe Ratio, bootstrap, placebo tests, survivorship and leakage control, replication on later data |
| **Execution and risk** | Cost-aware backtesting, fees, spread, price impact and funding, simulated exchange, VaR and Expected Shortfall, risk limits, circuit breakers |
| **Machine learning for alpha** | High-dimensional feature engineering, regularized regression, gradient boosting, constrained ensembles, reinforcement learning, prediction uncertainty |

## Selected projects

These are public. My other research, on volatility and latent market states, is in private repositories.

- [**HurdleRate**](https://github.com/SamoraDC/HurdleRate): Two out-of-sample studies of trading strategies on Binance perpetual futures, after all trading costs. Order book imbalance forecasts the next five seconds, but not by enough to pay the taker fee. A daily blend of three factor strategies made 11.7% a year on a holdout from July 2024 to November 2026 (Sharpe 0.99), and the repository says why that is not yet enough to accept it. Rust trading engine with a simulated exchange and live paper trading, research pipeline in Python.
- [**AlphaOnTrial**](https://github.com/SamoraDC/AlphaOnTrial): 39 published results in quantitative finance, tested again on public data, on later years and with trading costs. Of the 17 gains that could be followed into later years, 16 got smaller. After costs, one of 36 strategies clearly gains. Theorems checked in Lean 4.
- [**Jane Street Real-Time Forecasting (Kaggle)**](https://github.com/SamoraDC/JaneStreet-RealTimeMarketDataForecasting): Research code for the competition, with causal temporal validation, tree ensembles, neural tabular models and online updates with recursive least squares.

Outside of trading:

- [RustWeatherML](https://github.com/SamoraDC/RustWeatherML): weather forecasts in Rust, updated every 3 hours.
- [AgenticRealEstateSystem](https://github.com/SamoraDC/AgenticRealEstateSystem): three agents that search homes to rent, explain a listing and prepare the visit in one conversation, with LangGraph and PydanticAI, free model providers as fallbacks and rules when none answers.
- [Cuidado em Dia](https://github.com/SamoraDC/CuidadoEmDia): assistant in Brazilian Portuguese for cervical screening reminders, where the model only chooses among six decisions and anything serious goes to a person. A study project with made-up data.
- [Tetrad](https://github.com/SamoraDC/Tetrad): MCP server in Rust, on npm and crates.io.

## Stack

<table>
  <tr>
    <td><b>Languages</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-393E46?style=flat-square&logo=python&logoColor=00bfbf" alt="Python" />
      <img src="https://img.shields.io/badge/Rust-393E46?style=flat-square&logo=rust&logoColor=00bfbf" alt="Rust" />
      <img src="https://img.shields.io/badge/C%2B%2B-393E46?style=flat-square&logo=cplusplus&logoColor=00bfbf" alt="C++" />
      <img src="https://img.shields.io/badge/SQL-393E46?style=flat-square" alt="SQL" />
      <img src="https://img.shields.io/badge/R-393E46?style=flat-square&logo=r&logoColor=00bfbf" alt="R" />
    </td>
  </tr>
  <tr>
    <td><b>Data and numerics</b></td>
    <td>
      <img src="https://img.shields.io/badge/NumPy-393E46?style=flat-square&logo=numpy&logoColor=00bfbf" alt="NumPy" />
      <img src="https://img.shields.io/badge/pandas-393E46?style=flat-square&logo=pandas&logoColor=00bfbf" alt="pandas" />
      <img src="https://img.shields.io/badge/Polars-393E46?style=flat-square&logo=polars&logoColor=00bfbf" alt="Polars" />
      <img src="https://img.shields.io/badge/SciPy-393E46?style=flat-square&logo=scipy&logoColor=00bfbf" alt="SciPy" />
      <img src="https://img.shields.io/badge/Numba-393E46?style=flat-square&logo=numba&logoColor=00bfbf" alt="Numba" />
      <img src="https://img.shields.io/badge/CuPy-393E46?style=flat-square" alt="CuPy" />
      <img src="https://img.shields.io/badge/PostgreSQL-393E46?style=flat-square&logo=postgresql&logoColor=00bfbf" alt="PostgreSQL" />
      <img src="https://img.shields.io/badge/BigQuery-393E46?style=flat-square&logo=googlebigquery&logoColor=00bfbf" alt="BigQuery" />
    </td>
  </tr>
  <tr>
    <td><b>Modeling</b></td>
    <td>
      <img src="https://img.shields.io/badge/scikit--learn-393E46?style=flat-square&logo=scikitlearn&logoColor=00bfbf" alt="scikit-learn" />
      <img src="https://img.shields.io/badge/LightGBM-393E46?style=flat-square" alt="LightGBM" />
      <img src="https://img.shields.io/badge/XGBoost-393E46?style=flat-square" alt="XGBoost" />
      <img src="https://img.shields.io/badge/PyTorch-393E46?style=flat-square&logo=pytorch&logoColor=00bfbf" alt="PyTorch" />
      <img src="https://img.shields.io/badge/ONNX-393E46?style=flat-square&logo=onnx&logoColor=00bfbf" alt="ONNX" />
    </td>
  </tr>
  <tr>
    <td><b>Research and infrastructure</b></td>
    <td>
      <img src="https://img.shields.io/badge/Jupyter-393E46?style=flat-square&logo=jupyter&logoColor=00bfbf" alt="Jupyter" />
      <img src="https://img.shields.io/badge/Matplotlib-393E46?style=flat-square" alt="Matplotlib" />
      <img src="https://img.shields.io/badge/Plotly-393E46?style=flat-square&logo=plotly&logoColor=00bfbf" alt="Plotly" />
      <img src="https://img.shields.io/badge/Linux-393E46?style=flat-square&logo=linux&logoColor=00bfbf" alt="Linux" />
      <img src="https://img.shields.io/badge/Docker-393E46?style=flat-square&logo=docker&logoColor=00bfbf" alt="Docker" />
      <img src="https://img.shields.io/badge/GitHub_Actions-393E46?style=flat-square&logo=githubactions&logoColor=00bfbf" alt="GitHub Actions" />
      <img src="https://img.shields.io/badge/AWS-393E46?style=flat-square" alt="AWS" />
      <img src="https://img.shields.io/badge/GCP-393E46?style=flat-square&logo=googlecloud&logoColor=00bfbf" alt="GCP" />
    </td>
  </tr>
</table>

## GitHub activity

<p align="center">
  <img src="./metrics/github-metrics.svg" alt="GitHub metrics: commits, repositories, most used languages and contribution calendar" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-3d-contrib/profile-night-rainbow.svg" />
  <img width="100%" src="./profile-3d-contrib/profile-green-animate.svg" alt="3D calendar of my GitHub contributions over the last year" />
</picture>

## Setup

<p>
  <img src="https://img.shields.io/badge/HP_OMEN-393E46?style=flat-square&logo=hp&logoColor=00bfbf" alt="HP OMEN" />
  <img src="https://img.shields.io/badge/AMD_Ryzen_9_8940HX-393E46?style=flat-square&logo=amd&logoColor=00bfbf" alt="AMD Ryzen 9 8940HX" />
  <img src="https://img.shields.io/badge/NVIDIA_RTX_5070-393E46?style=flat-square&logo=nvidia&logoColor=00bfbf" alt="NVIDIA RTX 5070" />
  <img src="https://img.shields.io/badge/64_GB_RAM-393E46?style=flat-square" alt="64 GB RAM" />
  <img src="https://img.shields.io/badge/Windows_11-393E46?style=flat-square" alt="Windows 11" />
  <img src="https://img.shields.io/badge/Ubuntu_24.04_LTS-393E46?style=flat-square&logo=ubuntu&logoColor=00bfbf" alt="Ubuntu 24.04 LTS" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=samoradc&label=Profile%20views&color=00bfbf&style=flat-square" alt="Profile views" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?color=00bfbf&center=true&vCenter=true&width=1000&size=30&lines=Thanks+for+Visiting+Me;Check+Out+My+Professional+Profiles+as+Well!;See+You+Around+%F0%9F%98%8A" alt="Thanks for visiting me. See you around!" />
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=393E46&height=100&section=footer" alt="" />
