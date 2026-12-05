# SistemaModuloV 
# Terminal de Análisis Cuantitativo y Backtesting

## Descripción del proyecto

Proyecto final del Módulo VI del Diplomado en Finanzas Bursátiles Cuantitativas con Python, Maximiliano Franco.

El sistema permite analizar activos financieros mediante ocho familias de indicadores técnicos, 24 estrategias individuales y tres estrategias conjuntas, bajo un modelo de inversión Long-Only.

## Funcionalidades

- Escaneo automatizado y diagnóstico del mercado.
- Análisis gráfico de indicadores técnicos.
- Personalización de activos, horizontes y parámetros.
- Evaluación histórica de estrategias frente a Buy & Hold.
- Cálculo de retorno total, volatilidad anualizada, máximo drawdown y ratio de Sharpe.

## Activos analizados

AAPL, NVDA, SBUX, JPM, JNJ, XOM, AMXB.MX y BTC-USD.

## Estructura del proyecto

| Archivo | Función |
|---|---|
| src/indicators.py | Cálculo de indicadores técnicos. |
| src/strategies.py | Generación de señales y posiciones. |
| src/backtester.py | Evaluación histórica de estrategias. |
| src/scanner.py | Escaneo automatizado del mercado. |
| app.py | Interfaz interactiva en Streamlit. |
| data/ | Almacenamiento de resultados. |
| requirements.txt | Dependencias del sistema. |

## Instalación y ejecución local

```bash
git clone https://github.com/MaxFRnco21/SistemaModuloV.git
cd SistemaModuloV
pip install -r requirements.txt
python src/scanner.py
python -m streamlit run app.py
```

## Automatización

El proyecto utiliza GitHub Actions para ejecutar periódicamente el escáner y actualizar los archivos JSON y CSV.

## Aplicación web

https://sistemamodulov-3lhuywpcvppzdjcfdbsfwx.streamlit.app/

## Limitaciones

El backtesting no contempla comisiones, spreads ni slippage. Los resultados tienen fines académicos y no garantizan rendimientos futuros.

## Herramientas utilizadas

Python, Pandas, NumPy, yfinance, Plotly, Streamlit, Git y GitHub Actions.
