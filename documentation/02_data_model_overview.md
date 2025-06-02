## 🧩 Chinook Database – Data Model Overview

The Chinook database is a digital media store schema designed to simulate a real-world online music store.

### 🔑 Key Tables Used

| Table          | Description                                              |
|----------------|----------------------------------------------------------|
| `Customer`     | Stores customer details, country, and contact info       |
| `Invoice`      | Records of customer purchases (headers)                  |
| `InvoiceLine`  | Line items per invoice (individual track purchases)      |
| `Track`        | Information on all tracks sold in the store              |
| `Genre`        | Music genre categories linked to each track              |
| `Artist`       | Music artists                                            |
| `Album`        | Collections of tracks grouped into albums                |

### 📊 Relationships

- `Customer` → `Invoice` (1-to-many)
- `Invoice` → `InvoiceLine` (1-to-many)
- `InvoiceLine` → `Track` (many-to-1)
- `Track` → `Genre`, `Album` (many-to-1)
- `Album` → `Artist` (many-to-1)

This relational structure allows for detailed customer behavior analysis, including purchases by time, region, genre, and artist.
