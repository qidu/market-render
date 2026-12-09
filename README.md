# Market Prices & Volumes

A single-page CSV dashboard with two interactive charts:

- **Price vs. volume by participant:** each point is a CSV record. Circles are **providers**, and rectangles are **customers**. Provider contracts are light green, customer contracts are green, provider intents have yellow outlines, and customer intents have orange outlines. Contract markers are solid and intent markers are hollow. Tooltips include the product, entity, date, volume, and price.
- **Daily volume & weighted average price:** stacked green/orange bars show total daily volume, while blue/purple lines show volume-weighted provider/customer prices.

Product, participant, status, and date-range filters apply to both charts. When the filtered data covers multiple months, shared **Previous month** and **Next month** controls appear above the charts. The latest month is shown initially, and both charts stay on the same selected month. Controls are disabled at the first and last month; a month without records shows an empty-chart message.

The built-in example and downloadable template contain 48 records across 12 dates in November and December 2026, with 24 records in each month.

## Open the dashboard

Open `index.html` in a browser, or serve the directory locally:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`. PapaParse and Chart.js load from unpkg, so an internet connection is required.

## CSV file format

The required header is:

```csv
date,product,side,entity,volume,price,status
```

| Column | Required value |
| --- | --- |
| `date` | Real calendar date in `YYYY-MM-DD` or `YYYY/M/D` format. An optional trailing time is ignored, and the date is normalized to ISO format without timezone conversion |
| `product` | Product name |
| `side` | `Provider` or `Customer` (case-insensitive) |
| `entity` | Provider or customer name |
| `volume` | Number greater than zero, in v. Blank values default to `1000`; invalid values also load as `1000` with a row-specific warning |
| `price` | Number zero or greater, in $/v; blank defaults to `1.00` |
| `status` | `Contract` or `Intent` (case-insensitive) |

Example:

```csv
date,product,side,entity,volume,price,status
2026-11-10,Tomatoes,Provider,Farm A,450,1.30,Contract
2026-11-10,Tomatoes,Customer,Supermarket X,500,2.50,Contract
2026-12-09,Tomatoes,Provider,Farm C,200,1.60,Intent
2026-12-09,Tomatoes,Customer,Grocer Z,150,3.10,Intent
```

Blank volume and price cells use their defaults. Volume ranges separated by `~` or `-` use the maximum: `1000~2000` becomes `2000`, `1-200` becomes `200`, and `100000~150000TPM` becomes `150000`. Units are accepted before or after the range. Numeric prefixes and suffixes such as `1000v`, `v1000`, `$1.00`, and `1.00$` are also accepted. Thousands separators and ambiguous values with digits on both sides of other characters are not supported. Every row must have all seven columns. If validation fails, the page reports the row number and keeps the previous valid dataset active.

## Add or edit data

- Drag a `.csv` file onto the upload area, or select **Choose CSV file**.
- Select **Download CSV template** for a populated, editable example.
- Select **Load example data** to restore the built-in example.
- Open **Edit CSV** to paste or edit data directly, then select **Validate & update charts**.

Uploaded data stays in the browser; the page does not send it to a server.
