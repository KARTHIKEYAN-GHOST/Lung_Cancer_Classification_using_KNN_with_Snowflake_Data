# KNN Classification using Snowflake Data

This project demonstrates a K-Nearest Neighbors classifier that reads a `CANCER` table from Snowflake, encodes categorical columns, and predicts the `LUNG_CANCER` target field.

## Data source

The script connects to Snowflake and runs:

```sql
SELECT * FROM "CANCER" LIMIT 5
```

It expects the returned table to contain a `LUNG_CANCER` target column and feature columns such as `AGE`. The repository also contains a local `Cancer.csv`, but the current script does not load that CSV; it reads from Snowflake.

## Workflow

1. Connect to Snowflake using the configured account credentials.
2. Query the `CANCER` table and load the result into pandas.
3. Print sample rows and unique values.
4. Apply `LabelEncoder` to each column except `AGE`.
5. Separate `LUNG_CANCER` as the target.
6. Split the data using `test_size=0.3` and `random_state=42`.
7. Train `KNeighborsClassifier(n_neighbors=3)`.
8. Print accuracy on the test split.

## Technology

- Python
- Snowflake Connector for Python
- pandas
- scikit-learn

## Setup

```bash
git clone https://github.com/KARTHIKEYAN-GHOST/Lung_Cancer_Classification_using_KNN_with_Snowflake_Data.git
cd Lung_Cancer_Classification_using_KNN_with_Snowflake_Data

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install pandas snowflake-connector-python scikit-learn
```

## Configure Snowflake

Update the connection placeholders in `knn_implemeantation_snowflake.py` with your Snowflake username, password, account, database, schema, and warehouse. Do not commit real credentials. The script should be changed to read secrets from environment variables or a secrets manager before sharing or deploying it.

Run:

```bash
python knn_implemeantation_snowflake.py
```

## Important limitations

- The query fetches only five rows because it uses `LIMIT 5`; this is not enough data for a meaningful classifier evaluation.
- The local `Cancer.csv` appears to have a different schema (including a `diagnosis` column) and is not used by this script. Confirm that the Snowflake table contains the expected `LUNG_CANCER` field.
- The current code references `conn.close` without calling it; change this to `conn.close()`.
- KNN is distance-based, but the current script does not scale the features. Add scaling (typically in a scikit-learn pipeline) and evaluate more than accuracy before drawing conclusions.
- This is a learning exercise, not a medical diagnostic tool.
