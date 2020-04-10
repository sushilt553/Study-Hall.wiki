### `user`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | string    | not null, primary key |
| `username`      | string    | not null, unique      |
| `password`      | string    | not null              |
| `masteryPoints` | number    | default: 0            |
| `date`          | datetime  | not null              |

### `category`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | string    | not null, primary key |
| `name`          | string    | not null              |
| `date`          | datetime  | not null              |

### `question`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | string    | not null, primary key |
| `title`     | string    | not null, unique      |
| `category`  | string    | not null, foreign key |
| `options`   | string    | not null, foreign key |
| `answer`    | string    | not null, foreign key |
| `date`      | datetime  | not null              |
* `category` references `category` table
* `options` references `option` table
* `answer` references `answer` table

### `option`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | string    | not null, primary key |
| `title`     | string    | not null              |
| `date`      | datetime  | not null              |

### `answer`
| column Name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | string    | not null, primary key |
| `title`         | string    | not null              |
| `date`          | datetime  | not null              |
