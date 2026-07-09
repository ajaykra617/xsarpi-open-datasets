# Schema — Startup Intelligence

Entity type: `company` · Key field: `slug`

| Column | Type | Description |
| --- | --- | --- |
| `jobs` | array |  |
| `name` | string |  |
| `news` | array |  |
| `tags` | array |  |
| `batch` | string |  |
| `stage` | string |  |
| `social` | object |  |
| `status` | string |  |
| `yc_url` | string |  |
| `country` | string |  |
| `website` | string |  |
| `industry` | string |  |
| `location` | string |  |
| `one_liner` | string |  |
| `team_size` | number |  |
| `yc_partner` | string |  |
| `description` | string |  |
| `subindustry` | string |  |
| `year_founded` | number |  |

_Nested fields (arrays/objects) are serialised as JSON in the CSV and kept as native JSON in `data.json`._
