# WSDOT LRS Spatial ETL Pipeline

An ETL pipeline for Washington State Department of Transportation (WSDOT) datasets, transitioning raw ArcGIS REST services into a PostGIS database.

---

## Features

* **Parallelized Bounding-Box Ingestion:** Splits statewide extents into a spatial grid and uses multi-threading (`ThreadPoolExecutor`) for high-speed extraction.
* **Smart Geometry Parsing:** Automatically handles `Point`, `LineString`, `MultiLineString`, and `MultiPolygon` types by inspecting Esri JSON structures (`paths`, `rings`, `x`, `y`).
* **Resilient Pagination & Retries:** Automatically manages large feature layers, M-value support (`returnM=true`), and network fluctuations.

---

## Stack

* **Language:** Python & SQL 
* **Spatial Libraries:** GeoPandas, Shapely, SQLAlchemy, Psycopg
* **Database:** PostgreSQL & PostGIS
* **Package Management:** `uv`
* **Data Source:** [WSDOT ArcGIS REST Services](https://data.wsdot.wa.gov/arcgis/rest/services)

---

![Bridge_Tunnel](images/Bridge_Tunnel.png)
![Dig_Once](images/dig_once.png)


## Quickstart

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/freecircuit/wsdot_lrs.git](https://github.com/freecircuit/wsdot_lrs.git)
   cd wsdot_lrs

   ```

2. **Install dependencies and configure `.env`:**
   ```bash
   uv sync

   ```


Create a `.env` file in the repository root with your PostgreSQL/PostGIS connection parameters:
   ```env
   DB_USERNAME=your_username
   DB_PASSWORD=your_password
   DB_HOST=127.0.0.1
   DB_PORT=5432
   DB_NAME=your_database

   ```  


3. **Run the pipeline:**
```bash
uv run wsdot

```



