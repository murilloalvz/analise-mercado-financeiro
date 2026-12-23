# Análise de Mercado Financeiro

Dashboard em Python para análise exploratória de ativos financeiros e comparação de desempenho com um benchmark, usando dados reais de mercado.
A aplicação permite selecionar ativo, benchmark e período para acompanhar indicadores de retorno, risco e tendência.

**[Acessar aplicação online](https://market-analysis-dashboard.streamlit.app/)**

## Visão geral

![Visão geral do dashboard](images/dashboard-overview.png)

## Funcionalidades

- Consulta de dados históricos de ativos no Yahoo Finance
- Seleção de ativo principal, benchmark e período (1 mês a 5 anos)
- Cálculo de retorno no período
- Retorno diário médio e volatilidade diária
- Médias móveis de 20 e 50 períodos sobre o preço de fechamento
- Comparação de desempenho entre ativo e benchmark
- Normalização das séries para base 100
- Desempenho relativo em pontos percentuais
- Validação de ativos sem dados e de ativo igual ao benchmark

## Stack

**Python • Pandas • yfinance • Matplotlib • Streamlit**

## Fluxo da aplicação

```text
Ticker do ativo + benchmark + período
    ↓
Coleta no Yahoo Finance (yfinance)
    ↓
Validação dos dados retornados
    ↓
Indicadores: retorno, retorno diário, volatilidade, médias móveis
    ↓
Normalização base 100 e desempenho relativo
    ↓
Gráficos de preço e de comparação
```

## Formato dos dados

Os dados vêm do Yahoo Finance, coletados com `yfinance` (`auto_adjust=True`, ou seja, preços já ajustados por proventos e desdobramentos). A análise usa a coluna `Close` (fechamento) da série histórica retornada.

Colunas derivadas calculadas no projeto:

- `Retorno_Diario` — variação percentual diária do fechamento
- `Media_Movel_20` / `Media_Movel_50` — médias móveis do fechamento
- `Preco_Normalizado` — fechamento dividido pelo primeiro fechamento do período, vezes 100

Exemplos de tickers disponíveis no Yahoo Finance: `PETR4.SA` • `VALE3.SA` • `BOVA11.SA` • `AAPL` • `MSFT` • `NVDA` • `SPY`

## Estrutura

```text
analise-mercado-financeiro/
├── images/
│   ├── benchmark-comparison.png
│   └── dashboard-overview.png
├── src/
│   ├── analysis.py
│   ├── charts.py
│   └── data.py
├── .gitignore
├── app.py
├── README.md
└── requirements.txt
```

Responsabilidades: `data.py` coleta os dados, `analysis.py` concentra os cálculos e indicadores, `charts.py` monta as visualizações e `app.py` é a interface Streamlit que integra os módulos.

## Executando localmente

```bash
git clone https://github.com/murilloalvz/analise-mercado-financeiro.git
cd analise-mercado-financeiro
python -m venv venv
```

Windows (PowerShell):

```powershell
.\venv\Scripts\Activate.ps1
```

Linux/macOS:

```bash
source venv/bin/activate
```

Depois:

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Mais telas

![Comparação com benchmark](images/benchmark-comparison.png)

## Possíveis evoluções

- Testes automatizados dos cálculos em `analysis.py`
- Cache das consultas ao Yahoo Finance
- Novos indicadores de risco e tendência
- Exportação dos dados e indicadores em CSV

## Autor

**Murillo Lourenço**
ADS — FATEC Sorocaba
