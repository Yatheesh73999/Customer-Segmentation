# Customer Segmentation

An interactive customer-segmentation notebook using exploratory analysis, K-Means clustering, PCA visualizations, and customer filters.

## Data

The repository includes `customer_data.csv`, a synthetic dataset confirmed by the project owner. The notebook expects these fields:

- Clustering: `Annual_Income`, `Customer_Age`, `Total_Amount_Spent`, `Web_Purchases`
- Dashboard and exploratory analysis: `Country`, `Membership_Tier`, `Education_Level`, `Marital_Status`, `City`, `Device_Type`

Notebook outputs are cleared. Generated cluster/segment exports are ignored by Git.

## Run locally

From the repository root, create and activate a virtual environment, then install the dependencies:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

Open `customer_segmentation.ipynb` in Jupyter and run the cells in order. The interactive dashboard uses `ipywidgets`.

## Methods

- Customer distributions and numeric-feature correlation
- Elbow and silhouette methods for exploring the number of clusters
- Standardized K-Means clustering with PCA visualization
- Interactive country, membership-tier, income, and age filters
