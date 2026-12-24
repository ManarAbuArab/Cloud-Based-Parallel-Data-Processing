 
# Cloud-Based Parallel Data Processing Service

A cloud-based parallel data processing service developed using **Apache Spark (PySpark)** on **Databricks** as part of the Cloud and Distributed Systems course at the Islamic University of Gaza.

The project demonstrates how large-scale datasets can be processed and analyzed in a cloud environment using distributed computing techniques.

## Project Overview

The system provides a notebook-based data processing pipeline that allows users to load datasets, validate and preprocess data, perform descriptive analysis, execute machine learning tasks, and evaluate performance under different Spark partition levels.

The implementation uses the SUSY dataset, which contains approximately five million records and 19 numeric columns.

## Key Features

- Load datasets from Databricks Volumes.
- Support CSV, JSON, and Parquet formats.
- Validate dataset structure and required columns.
- Preprocess data and prepare numeric features.
- Generate descriptive statistics and data quality results.
- Perform machine learning and analytics tasks.
- Detect outliers using the IQR method.
- Benchmark Spark workloads using different partition levels.
- Visualize performance results using Plotly.
- Store generated outputs in Databricks Volumes.

## Technologies

| Technology | Purpose |
|---|---|
| Python | Programming language |
| PySpark | Distributed data processing |
| Apache Spark | Processing engine |
| Databricks | Cloud platform |
| Spark MLlib | Machine learning |
| Plotly | Data visualization |
| Databricks Volumes | Data and results storage |

## Dataset

**SUSY Dataset**

- Source: UCI Machine Learning Repository
- Records: Approximately 5 million
- Columns: 19 numeric columns
- Target column: `label`
- Features: `feature_1` to `feature_18`
- Format: CSV

Dataset source: [UCI SUSY Dataset](https://archive.ics.uci.edu/dataset/279/susy)

## Notebook Configuration

The Databricks notebook provides seven interactive widgets:

| Widget | Description |
|---|---|
| `dataset_path` | Input dataset path |
| `file_type` | Dataset format |
| `kmeans_k` | Number of KMeans clusters |
| `ml_sample_fraction` | Sampling fraction for ML |
| `run_benchmark` | Enable or disable benchmarking |
| `run_stats` | Enable or disable descriptive statistics |
| `run_ml` | Enable or disable ML jobs |

## Machine Learning and Analytics

The implemented workloads include:

1. **Logistic Regression:** Classification using the `label` column.
2. **Linear Regression:** Prediction of a numeric feature.
3. **KMeans:** Unsupervised clustering.
4. **IQR Outlier Detection:** Identifying outliers in numeric columns.

## Performance Benchmarking

The system evaluates performance using four Spark partition levels:

- 1 partition
- 2 partitions
- 4 partitions
- 8 partitions

Execution time is measured for different workloads. Speedup and efficiency are calculated to evaluate the effect of Spark parallelism.

### Benchmark Results

Execution time in seconds:

| Workload | 1 | 2 | 4 | 8 |
|---|---:|---:|---:|---:|
| Classification | 0.542 | 0.566 | 0.581 | 0.564 |
| KMeans | 10.540 | 6.981 | 5.734 | 5.829 |
| Outliers | 1.071 | 1.226 | 1.164 | 1.162 |
| Regression | 0.501 | 0.538 | 0.544 | 0.539 |

The results show that KMeans achieved its best execution time at four partitions. Other workloads did not show performance improvements from increasing the partition count, mainly due to execution and scheduling overhead.

**Note:** Partition levels represent Spark data partitioning and do not represent physical worker machines. The project runs on Databricks Free Edition Serverless, where the underlying compute resources are managed by the platform.

## Output Storage

The project uses Databricks Volumes to store the dataset and generated results.

**Dataset path:**

```text
/Volumes/workspace/default/cloud_project_data/SUSY.csv
```

**Results directory:**

```text
/Volumes/workspace/default/cloud_project_data/results
```

Generated outputs include:

- `prepared_data`
- `missing_values`
- `outlier_counts`
- `schema`
- `ml_results`
- `benchmark_results`
- `job_history`

Each execution is stored in a separate run directory to keep results organized.

## Repository Structure

```text
Cloud-Based-Parallel-Data-Processing/
│
├── code/
│   └── Project source code and notebook files
│
├── screenshots/
│   └── Project screenshots
│
└── README.md
```

## How to Run

The project is designed to run on Databricks.

1. Open your Databricks workspace.
2. Upload the SUSY dataset to Databricks Volumes.
3. Import the project notebook.
4. Set the dataset path and file type using the notebook widgets.
5. Configure the required execution options.
6. Run the notebook.
7. Review the generated statistics, machine learning results, and benchmark charts.
8. Access saved outputs from the results directory in Databricks Volumes.

## Project Limitations

- Databricks Free Edition Serverless does not provide direct control over physical worker-node configuration.
- Execution times may vary depending on available cloud resources.
- Higher partition counts do not always improve performance.
- Some machine learning tasks use sampling to reduce processing overhead.

## Future Improvements

- Test additional large-scale datasets.
- Add more machine learning algorithms.
- Improve data partitioning and caching strategies.
- Extend performance evaluation.
- Enhance visualization and execution monitoring.

## Project Information

**Course:** Cloud and Distributed Systems (SICT 4313)  
**Institution:** The Islamic University of Gaza  
**Instructor:** Dr. Rebhi S. Baraka  
**Platform:** Databricks Free Edition Serverless  
**Processing Engine:** Apache Spark (PySpark)

---

**Academic Project – Cloud and Distributed Systems**
