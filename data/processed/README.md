\# Processed Data



This directory contains aggregated datasets generated during the exploratory data analysis.



The files are exported from the Jupyter Notebook and contain summarized results rather than raw event-level records.



\## Available Files



| File | Description | Rows |

|---|---|---:|

| `event\\\_summary.csv` | Distribution of customer event types | 3 |

| `session\\\_funnel.csv` | Session-level conversion funnel metrics | 1 |

| `category\\\_performance.csv` | Product category performance summary | 10 |

| `brand\\\_performance.csv` | Brand performance based on purchase activity | 10 |

| `category\\\_comparison.csv` | Category-level purchase-to-view comparison | 10 |

| `hourly\\\_activity.csv` | Customer activity by hour | 24 |

| `daily\\\_activity.csv` | Customer activity by weekday | 7 |

| `overall\\\_data\\\_quality.csv` | Overall missing-value statistics | 1 |

| `data\\\_quality\\\_by\\\_event.csv` | Missing category and brand values by event type | 3 |



\## Data Generation



All files are generated using SQL queries executed with DuckDB and exported to CSV using Pandas.



To regenerate these files, run the analysis and export cells in:



`notebooks/01\\\_exploratory\\\_data\\\_analysis.ipynb`

