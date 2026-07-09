# Schema — Product Hunt

Entity type: `product` · Key field: `slug`

| Column | Type | Description |
| --- | --- | --- |
| `url` | string |  |
| `logo` | string |  |
| `name` | string |  |
| `tags` | array |  |
| `rating` | number |  |
| `source` | string |  |
| `reviews` | number |  |
| `tagline` | string |  |
| `category` | string |  |
| `launches` | number |  |
| `followers` | number |  |
| `categories` | array |  |
| `description` | string |  |
| `is_top_product` | boolean |  |
| `last_launch_at` | string |  |

_Nested fields (arrays/objects) are serialised as JSON in the CSV and kept as native JSON in `data.json`._
