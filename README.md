# Supply Chain Delivery Analysis (EDA)

Exploratory analysis of about **10,000 health-commodity shipment records (33 fields)** to understand demand, vendor performance, shipment modes, delivery delays and cost drivers.

> Learning project, individual contribution.

## Business questions

1. Which markets and product groups drive demand and value?
2. Which vendors contribute most, and how concentrated is supply?
3. Which shipment modes are used where, and where do deliveries run late?
4. What drives freight and insurance cost?

## Key findings

| Area | Finding | So what |
|---|---|---|
| Demand | **Nigeria** has the highest product demand | Prioritise capacity and stock planning there |
| Vendors | **SCMS from RDC** contributes the largest share of value | High dependence on one channel; a concentration risk worth managing |
| Shipment mode | **Air** is the most used mode across countries | Fast but costly; review where sea or truck would meet the delivery date |
| Delays | Delays cluster in specific countries | Target root-cause work country by country rather than network-wide |
| Product mix | **ARV** products have the highest and most variable line-item value | Tighter controls and forecasting for the highest-value group |
| Cost drivers | Line-item value correlates strongly with quantity (0.86) and insurance cost (0.96) | Insurance is effectively a function of order value, so negotiate rates on value bands |

## Approach

1. **Understand the data:** shape, types, missing values, duplicates.
2. **Clean:** parse dates and drop rows with missing values.
3. **Analyse:** 13 charts (bar, pie, line, histogram, stacked bar, heatmap, box plot, area, pair plot), each with the question it answers, the insight and the business impact.
4. **Conclude:** recommendations on vendors, shipment mode, delay hotspots and cost.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook supply_chain_delivery_eda.ipynb
```

## Data

Supply Chain Shipment Pricing Data (USAID SCMS delivery history), publicly available from the USAID Development Data Library and on Kaggle. Download the CSV and save it next to the notebook as `SCMS_Delivery_History_Dataset.csv`. The data is not stored in this repository.

## Tools

Python · pandas · NumPy · Matplotlib · seaborn · Jupyter
