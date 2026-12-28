# Employment status

**How many employees are active at this snapshot?**

2,458 of 3,000 employees were active (81.9%). Another 86 were on leave.

![Employees by status](preview.svg)

[Notebook](analysis.ipynb) · [Grouped data](data.csv) · [Power BI project](Dashboard.pbip)

## Data and interpretation

This is a point-in-time distribution. It cannot be used to calculate an annual turnover rate. The public table contains 5 groups by EmployeeStatus. It excludes personal identifiers and individual profiles.

## Open the report

Download and extract the full repository. Open `Dashboard.pbip` in Power BI Desktop and select **Refresh**. The model contains a self-contained Power Query table with the same grouped values as `data.csv`. The public report uses a rebuilt layout and excludes the private model cache.

## Run the analysis

From the project folder, install the dependencies and open the notebook.

```bash
python -m pip install -r requirements.txt
jupyter lab analysis.ipynb
```
