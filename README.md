# EnergyPlotlyDashboards

A Python-based framework for forecasting NordPool spot prices with external data sources.

Data ingestion from external APIs (obsolete -- today they should be redirected to Volue APIs) and web scraping mechanism (for what used to be Point Carbon data).

A series of Python classes to build hourly demand and supply marked curves, modified by forecasts for tomorrow's changes in weather conditions, etc...

A data model (implemented in PostgreSQL) for storing external data and forecasts.

A Python-based linear algebra solver for market-clearing price and quantity for each hour.

An extensive Dash/Plotly dashboard system running on Flask server for interactive forecast work.

Code will not be added due to sensitive information. Screenshots, however, are in the PDF.
