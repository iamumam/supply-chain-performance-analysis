# Supply Chain Performance Analysis

An interactive Power BI dashboard designed to monitor supply chain performance across orders, supplier deliveries, warehouse operations, and inventory management.

## Project Overview

This project analyzes supply chain operations to identify delivery inefficiencies, supplier performance issues, and inventory risks.

The dashboard integrates purchasing and inventory indicators into a single view, helping stakeholders monitor operational performance, identify potential bottlenecks, and support data-driven decisions.

**Reporting Period:** January 1, 2024 – December 31, 2024

## Business Objectives

The analysis focuses on answering the following business questions:

1. How well is the company performing in terms of On-Time Delivery (OTD) and On-Time In-Full (OTIF)?
2. How do order volumes and delivery performance change over time?
3. Which suppliers consistently perform below the 85% on-time delivery target?
4. How are purchase orders distributed across different shipping modes?
5. Which warehouses experience lower OTIF performance and longer lead times?
6. Which product categories have inventory levels below their reorder points?
7. What are the overall inventory turnover and stockout rates?

## Dashboard Preview

![Supply Chain Performance Dashboard](images/supply_chain_dashboard.pdf)

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Orders | 46,997 |
| On-Time Delivery | 91.5% |
| OTIF | 86.2% |
| Average Lead Time | 6.3 Days |
| Inventory Turnover | 8.3x |
| Stockout Rate | 3.5% |

## Dashboard Analysis

The dashboard consists of five main analytical components:

**1. Overall Performance**
- Total Orders
- On-Time Delivery %
- OTIF %
- Average Lead Time
- Inventory Turnover
- Stockout Rate

**2. Monthly Order & Delivery Trends**

A combination chart displaying monthly order volumes alongside On-Time Delivery performance to identify fluctuations and potential delivery issues.

**3. Shipping Mode Distribution**

A donut chart showing the distribution of purchase orders across Road, Sea, Air, and Rail shipping modes.

**4. Supplier Performance**

A horizontal bar chart comparing On-Time Delivery rates across suppliers, using an 85% benchmark to highlight underperforming suppliers.

**5. Inventory & Warehouse Performance**

- Stock vs. Reorder Point by product category.
- Warehouse-level performance comparison based on total orders, OTIF, average lead time, and stockout rate.

## Key Findings

Based on the dashboard:

- Overall On-Time Delivery reached 91.5%, while OTIF stood at 86.2%, indicating that delivery timeliness and order completeness remain important operational metrics.
- Several suppliers perform below the 85% on-time delivery benchmark.
- Packaging (72.99%) and Spare Parts (67.31%) have inventory levels below their respective reorder points.
- Rotterdam recorded an OTIF rate of 83.2% and a stockout rate of 5.8%, indicating potential warehouse-level operational challenges.
- Monthly order volumes increased toward the final quarter of 2024, while On-Time Delivery performance declined toward November and December.

## Tools & Technologies

- **Power BI** – Dashboard development and data visualization.
- **Power Query** – Data cleaning and transformation.
- **DAX** – KPI calculations and analytical measures.
- **Data Modeling** – Relationships between fact and dimension tables.

## Data Structure

The project uses a dimensional data model consisting of order transactions, inventory snapshots, and supporting dimension tables.

| Table | Description |
|---|---|
| `fact_orders` | Purchase order transactions, delivery dates, quantities, and delivery performance indicators. |
| `fact_inventory` | Inventory snapshots, stock levels, reorder points, sales, and stockout indicators. |
| `dim_date` | Date dimension for time-based analysis. |
| `dim_product` | Product and product category information. |
| `dim_supplier` | Supplier information. |
| `dim_warehouse` | Warehouse information. |
| `dim_shipping_mode` | Shipping mode classifications. |

The order dataset contains **46,997 purchase orders** within the reporting period. Inventory records are analyzed separately to evaluate stock availability and inventory efficiency.

## Repository Structure

```text
supply-chain-performance-analysis/
│
├── dashboard/
│   └── supply-chain-performance.pbix
│
├── data/
│   ├── fact_orders.csv
│   ├── fact_inventory.csv
│   └── dimensions/
│
├── images/
│   └── supply-chain-dashboard.png
│
├── README.md
└── LICENSE
```

## Business Recommendations

Based on the observed performance indicators, potential improvement areas include:

- **Supplier Management:** Review suppliers below the 85% delivery target and investigate recurring delivery delays.
- **Inventory Optimization:** Reassess reorder points for Packaging and Spare Parts to reduce stockout risks.
- **Warehouse Operations:** Investigate the causes of lower OTIF and higher stockout rates in Rotterdam.
- **Delivery Monitoring:** Monitor monthly delivery performance, particularly during periods of increasing order volume.

## Disclaimer

This is a portfolio project using sample/simulated supply chain data. The findings and recommendations are intended for analytical demonstration and do not represent the actual performance of a real company.
