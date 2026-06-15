# K-Means Clustering in R

> Implementation of the K-Means clustering algorithm in R using the built-in **USArrests** dataset.

## Project Overview

This project applies unsupervised machine learning to group U.S. states based on crime-related indicators from the `USArrests` dataset. The work was developed as an academic R programming project focused on statistical data processing and clustering.

The main objective is to implement and visualize the **K-Means clustering algorithm**, determine an appropriate number of clusters using the **Gap Statistic**, and interpret the resulting segmentation.

## Dataset

The project uses the built-in R dataset `USArrests`, which contains statistics for 50 U.S. states in 1973.

| Variable | Description |
|---|---|
| `Murder` | Murder arrests per 100,000 residents |
| `Assault` | Assault arrests per 100,000 residents |
| `UrbanPop` | Percentage of the population living in urban areas |
| `Rape` | Rape arrests per 100,000 residents |

## Methodology

The analysis follows these steps:

1. Load the `USArrests` dataset.
2. Remove missing values using `na.omit()`.
3. Standardize the variables with `scale()`.
4. Estimate the optimal number of clusters using the Gap Statistic.
5. Apply K-Means clustering with `k = 4`.
6. Visualize the final clusters using principal component projection.

## Results

### Optimal Number of Clusters

The Gap Statistic method suggests **4 clusters** as a suitable segmentation of the dataset.

![Optimal number of clusters using Gap Statistic](assets/gap-statistic.png)

### Cluster Visualization

The final K-Means model groups the U.S. states into four clusters based on similarities in the standardized crime and urbanization indicators.

![K-Means cluster visualization](assets/cluster-visualization.png)

## Technologies Used

| Category | Tools |
|---|---|
| Programming language | R |
| Environment | RStudio |
| Dataset | USArrests |
| Clustering | K-Means |
| Validation | Gap Statistic |
| Visualization | factoextra, ggplot2-based plots |

## How to Run

Install the required R packages:

```r
install.packages("factoextra")
install.packages("cluster")
```

Run the script:

```r
source("scripts/kursak.R")
```

## Repository Structure

```text
kmeans-clustering-r/
├── README.md
├── LICENSE
├── .gitignore
├── scripts/
│   └── kursak.R
├── assets/
│   ├── gap-statistic.png
│   └── cluster-visualization.png
└── docs/
    └── project_summary.md
```

## Skills Demonstrated

- R programming for statistical analysis
- Data preprocessing and standardization
- Unsupervised machine learning
- K-Means clustering
- Gap Statistic for cluster selection
- Data visualization and interpretation

## Author

**Manassé Makuikila Lusaku**  
Applied Computer Science · RTU MIREA  
2023

## License

MIT License
