# ============================================
# CRÉATION DU NOUVEAU DASHBOARD.PY
# ============================================

dashboard_code = '''
import streamlit as st
import yfinance as yf
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from datetime import datetime
import warnings
warnings.filterwarnings('ignore')

st.set_page_config(page_title="ML Portfolio Optimizer", page_icon="📈", layout="wide")

st.markdown("""
<style>
.main-header {
    font-size: 2.5rem;
    color: #1f77b4;
    text-align: center;
    margin-bottom: 1rem;
}
</style>
""", unsafe_allow_html=True)

@st.cache_data(ttl=3600)
def load_data(tickers, start_date, end_date):
    """Charge les données financières de manière robuste"""
    data_dict = {}
    failed = []
    
    for ticker in tickers:
        try:
            temp = yf.download(ticker, start=start_date, end=end_date, progress=False)
            
            if temp is None or temp.empty:
                failed.append(ticker)
                continue
            
            # Gestion propre des colonnes
            if isinstance(temp.columns, pd.MultiIndex):
                # Cas MultiIndex
                if 'Adj Close' in temp.columns.get_level_values(1):
                    idx = temp.columns.get_level_values(1) == 'Adj Close'
                    series = temp.iloc[:, idx].squeeze()
                elif 'Close' in temp.columns.get_level_values(1):
                    idx = temp.columns.get_level_values(1) == 'Close'
                    series = temp.iloc[:, idx].squeeze()
                else:
                    series = temp.iloc[:, 0]
            else:
                # Cas simple
                if 'Adj Close' in temp.columns:
                    series = temp['Adj Close']
                elif 'Close' in temp.columns:
                    series = temp['Close']
                else:
                    series = temp.iloc[:, 0]
            
            if isinstance(series, pd.DataFrame):
                series = series.iloc[:, 0]
            
            data_dict[ticker] = series
            print(f"✅ {ticker}")
        except Exception as e:
            failed.append(ticker)
    
    if not data_dict:
        return None, failed
    
    # Aligner les index
    common_index = None
    for series in data_dict.values():
        if common_index is None:
            common_index = series.index
        else:
            common_index = common_index.intersection(series.index)
    
    data = pd.DataFrame({ticker: data_dict[ticker].loc[common_index] for ticker in data_dict})
    data = data.dropna()
    
    return data, failed

st.sidebar.markdown("# 📊 Configuration")

default_tickers = ["AAPL", "MSFT", "JPM", "TLT", "GLD"]
tickers_input = st.sidebar.text_input("Tickers", value=",".join(default_tickers))
ticker_list = [t.strip().upper() for t in tickers_input.split(",")]

start_date = st.sidebar.date_input("Date début", value=datetime(2020, 1, 1))
end_date = st.sidebar.date_input("Date fin", value=datetime(2024, 12, 31))

run_button = st.sidebar.button("🚀 Lancer l'analyse", type="primary")

st.markdown('<h1 class="main-header">📈 ML Portfolio Optimizer</h1>', unsafe_allow_html=True)

if run_button:
    with st.spinner("Chargement..."):
        data, failed = load_data(ticker_list, start_date, end_date)
        
        if data is None:
            st.error("Erreur de chargement")
            st.stop()
        
        tickers_ok = list(data.columns)
        if failed:
            st.warning(f"⚠️ Ignorés: {failed}")
        
        st.success(f"✅ {len(tickers_ok)} actifs, {len(data)} jours")
        
        # Graphique
        normalized = data / data.iloc[0] * 100
        fig, ax = plt.subplots(figsize=(12, 5))
        for ticker in tickers_ok:
            ax.plot(normalized.index, normalized[ticker], label=ticker, linewidth=1.5)
        ax.set_title("Évolution des prix")
        ax.legend()
        ax.grid(True, alpha=0.3)
        st.pyplot(fig)
        
        # Métriques
        returns = data.pct_change().dropna()
        annual_return = returns.mean() * 252
        annual_vol = returns.std() * np.sqrt(252)
        sharpe = annual_return / annual_vol
        
        col1, col2, col3 = st.columns(3)
        with col1:
            st.metric("Sharpe moyen", f"{sharpe.mean():.2f}")
        with col2:
            st.metric("Rendement annualisé", f"{annual_return.mean():.2%}")
        with col3:
            st.metric("Volatilité", f"{annual_vol.mean():.2%}")
        
        # Portefeuille égalitaire
        weights = np.ones(len(tickers_ok)) / len(tickers_ok)
        portfolio_returns = returns.dot(weights)
        cumul = (1 + portfolio_returns).cumprod()
        
        fig2, ax2 = plt.subplots(figsize=(12, 5))
        ax2.plot(cumul.index, cumul, linewidth=2)
        ax2.set_title("Performance du portefeuille égalitaire")
        ax2.grid(True, alpha=0.3)
        st.pyplot(fig2)

st.info("👈 Configure et lance l'analyse")
'''

# Sauvegarder le fichier
with open("dashboard.py", "w", encoding="utf-8") as f:
    f.write(dashboard_code)

print("✅ NOUVEAU dashboard.py créé avec succès !")
print("🚀 Lance dans le terminal : streamlit run dashboard.py")
