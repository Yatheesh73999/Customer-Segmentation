# Customer Segmentation

An interactive customer-segmentation notebook using exploratory analysis, K-Means clustering, PCA visualizations, and customer filters.

## Data

The customer dataset is intentionally not included. If you have permission to use it, place `customer_data.csv` in the repository root before running the notebook. The notebook expects these fields:

- Clustering: `Annual_Income`, `Customer_Age`, `Total_Amount_Spent`, `Web_Purchases`
- Dashboard and exploratory analysis: `Country`, `Membership_Tier`, `Education_Level`, `Marital_Status`, `City`, `Device_Type`

Customer data and notebook outputs are excluded from version control.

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
