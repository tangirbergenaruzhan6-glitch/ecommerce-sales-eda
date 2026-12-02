# Processed Data



This directory contains aggregated datasets generated during the exploratory data analysis.



The files are exported from the Jupyter Notebook and contain summarized results rather than raw event-level records.



## Available Files



| File | Description | Rows |

|---|---|---:|

| `event_summary.csv` | Distribution of customer event types | 3 |

| `session_funnel.csv` | Session-level conversion funnel metrics | 1 |

| `category_performance.csv` | Product category performance summary | 10 |

| `brand_performance.csv` | Brand performance based on purchase activity | 10 |

| `category_comparison.csv` | Category-level purchase-to-view comparison | 10 |

| `hourly_activity.csv` | Customer activity by hour | 24 |

| `daily_activity.csv` | Customer activity by weekday | 7 |

| `overall_data_quality.csv` | Overall missing-value statistics | 1 |

| `data_quality_by_event.csv` | Missing category and brand values by event type | 3 |



## Data Generation



All files are generated using SQL queries executed with DuckDB and exported to CSV using Pandas.



To regenerate these files, run the analysis and export cells in:



`notebooks/01_exploratory_data_analysis.ipynb`

