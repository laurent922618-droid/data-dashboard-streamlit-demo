# Data Analytics Dashboard — Streamlit + Pandas + AI Insights

> Interactive business intelligence dashboard with real-time data visualization, automated reporting, and AI-powered anomaly detection.

![Python](https://img.shields.io/badge/Python-3.11-blue) ![Streamlit](https://img.shields.io/badge/Streamlit-1.35-red) ![Pandas](https://img.shields.io/badge/Pandas-2.2-green) ![Plotly](https://img.shields.io/badge/Plotly-5.22-purple)

## Features

- Real-time KPI dashboard with auto-refresh (configurable interval)
- 15+ chart types: line, bar, scatter, heatmap, funnel, sankey
- AI-powered anomaly detection on time series data
- Automated weekly/monthly report generation (PDF export)
- Multi-source data connectors: PostgreSQL, BigQuery, S3, APIs
- Role-based access control and multi-tenant support

## Core Dashboard

```python
# dashboard.py
import streamlit as st
import pandas as pd
import plotly.express as px
import plotly.graph_objects as go
from openai import OpenAI
from datetime import datetime, timedelta
import numpy as np

client = OpenAI()

st.set_page_config(
    page_title='Analytics Dashboard',
    page_icon='📊',
    layout='wide',
    initial_sidebar_state='expanded'
)

@st.cache_data(ttl=300)  # Cache for 5 minutes
def load_data(source: str, date_range: tuple) -> pd.DataFrame:
    from data_connectors import get_connector
    connector = get_connector(source)
    return connector.fetch(date_range[0], date_range[1])

def detect_anomalies(df: pd.DataFrame, column: str) -> pd.DataFrame:
    mean = df[column].mean()
    std = df[column].std()
    df['is_anomaly'] = (df[column] - mean).abs() > 2 * std
    df['anomaly_score'] = ((df[column] - mean) / std).abs()
    return df

def ai_insights(df: pd.DataFrame, metric: str) -> str:
    stats = df[metric].describe().to_string()
    response = client.chat.completions.create(
        model='gpt-4o',
        messages=[
            {'role': 'system', 'content': 'You are a data analyst. Provide 3 key insights in bullet points.'},
            {'role': 'user', 'content': f'Analyze these stats for {metric}:\n{stats}'}
        ],
        max_tokens=300
    )
    return response.choices[0].message.content

# Sidebar controls
with st.sidebar:
    st.title('Dashboard Controls')
    data_source = st.selectbox('Data Source', ['PostgreSQL', 'BigQuery', 'CSV Upload'])
    date_range = st.date_input('Date Range', value=[datetime.now() - timedelta(days=30), datetime.now()])
    auto_refresh = st.checkbox('Auto-refresh (5 min)', value=True)
    metric_focus = st.selectbox('Primary Metric', ['Revenue', 'Users', 'Conversion', 'Churn'])

# Main dashboard
st.title('Business Intelligence Dashboard')
df = load_data(data_source, date_range)
df = detect_anomalies(df, metric_focus)

# KPI Row
col1, col2, col3, col4 = st.columns(4)
with col1:
    current = df[metric_focus].iloc[-1]
    prev = df[metric_focus].iloc[-8] if len(df) > 7 else current
    delta = ((current - prev) / prev * 100) if prev != 0 else 0
    st.metric(metric_focus, f'{current:,.0f}', f'{delta:+.1f}%')
with col2:
    anomalies = df['is_anomaly'].sum()
    st.metric('Anomalies Detected', anomalies, delta_color='inverse')
with col3:
    st.metric('Avg (30d)', f'{df[metric_focus].mean():,.0f}')
with col4:
    st.metric('Peak Value', f'{df[metric_focus].max():,.0f}')

# Time series with anomaly markers
fig = px.line(df, x='date', y=metric_focus, title=f'{metric_focus} Over Time')
anomaly_points = df[df['is_anomaly']]
fig.add_scatter(
    x=anomaly_points['date'], y=anomaly_points[metric_focus],
    mode='markers', marker=dict(color='red', size=10, symbol='x'),
    name='Anomaly'
)
st.plotly_chart(fig, use_container_width=True)

# AI Insights section
with st.expander('AI Insights', expanded=True):
    if st.button('Generate AI Analysis'):
        with st.spinner('Analyzing data...'):
            insights = ai_insights(df, metric_focus)
            st.markdown(insights)
```

## Data Connectors

```python
# data_connectors.py
import pandas as pd
from sqlalchemy import create_engine
from google.cloud import bigquery
import boto3

def get_connector(source: str):
    connectors = {
        'PostgreSQL': PostgreSQLConnector(),
        'BigQuery': BigQueryConnector(),
        'CSV Upload': CSVConnector()
    }
    return connectors[source]

class PostgreSQLConnector:
    def fetch(self, start_date, end_date) -> pd.DataFrame:
        engine = create_engine('postgresql://user:pass@host/db')
        query = f'SELECT * FROM metrics WHERE date BETWEEN {start_date!r} AND {end_date!r}'
        return pd.read_sql(query, engine)

class BigQueryConnector:
    def fetch(self, start_date, end_date) -> pd.DataFrame:
        client = bigquery.Client()
        query = f'SELECT * FROM `project.dataset.metrics` WHERE date >= @start AND date <= @end'
        config = bigquery.QueryJobConfig(query_parameters=[
            bigquery.ScalarQueryParameter('start', 'DATE', start_date),
            bigquery.ScalarQueryParameter('end', 'DATE', end_date)
        ])
        return client.query(query, job_config=config).to_dataframe()
```

## Quick Start

```bash
pip install streamlit pandas plotly openai sqlalchemy

export OPENAI_API_KEY='sk-...'
streamlit run dashboard.py --server.port 8501
# Open http://localhost:8501
```

---

*Built by [David Ben Adiba](https://www.freelance.de) — Data/AI Engineer | Available immediately*
