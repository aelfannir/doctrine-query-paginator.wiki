```json
{
  "filter": {
    "operator": "AND",
    "filters": [
      {
        "property": "role",
        "operator": "RELATION.EQ",
        "value": 26
      }
    ]
  },
	"search": "",
  "pagination": {
    "page": 1,
    "perPage": 100
  },
  "sorts": [
    {
      "property": "id",
      "direction": "ASC"
    }
  ],
  "join": [
    {
      "table": "role"
    }
  ]
}
```

# Filter

Filters describe conditions on table property values to include in the results from a database query.

A filter can be a **property filter** or it can be a compound filter formed by joining mtuliple **property filters** using a logical `"AND"` or `"OR"` operation. 

**Compound filters** can be nested.

## Property filters

### `property`

Type `string`,  The name or ID of the property to filter on.

### `operator`

Type `string`,  The name or ID of the property to filter on. Possible values include;

- **Text filter condition**
    - `STRING.EQ`
    - `STRING.NEQ`
    - `STRING.IS_NULL`
    - `STRING.IS_NOT_NULL`
    - `STRING.IN`
    - `STRING.NOT_IN`
    - `STRING.CONTAINS`
    - `STRING.DOES_NOT_CONTAIN`
    - `STRING.STARTS_WITH`
    - `STRING.ENDS_WITH`
    - `STRING.DOES_NOT_START_WITH`
    - `STRING.DOES_NOT_END_WITH`
- **Number filter condition**
    - `NUMBER.EQ`
    - `NUMBER.NEQ`
    - `NUMBER.IS_NULL`
    - `NUMBER.IS_NOT_NULL`
    - `NUMBER.GT`
    - `NUMBER.GTE`
    - `NUMBER.LT`
    - `NUMBER.LTE`
    - `NUMBER.IN`
    - `NUMBER.NOT_IN`
- **Datetime filter condition**
    - `DATETIME.EQ`
    - `DATETIME.NEQ`
    - `DATETIME.IS_NULL`
    - `DATETIME.IS_NOT_NULL`
    - `DATETIME.GT`
    - `DATETIME.GTE`
    - `DATETIME.LT`
    - `DATETIME.LTE`
    - `DATETIME.IN`
    - `DATETIME.NOT_IN`
- **Boolean filter condition**
    - `BOOL.EQ`
- **Relation filter condition**
    - `RELATION.EQ`
    - `RELATION.NEQ`
    - `RELATION.IS_NULL`
    - `RELATION.IS_NOT_NULL`

### `value`

Can be

- `number`:

## Compound filters

A **compound filter** object combines several database **property filters** together. A **compound filter** can even be combined within a **compound filter.** 

The **compound filter** object contains one of the following keys:

### `operator`

The condition used to combine `filters`, can be `"AND"` or `"OR"`

### `filters`

`array` of **property filters**

# Search

Type `string`, search in the target table root's properties

### Example

```json
{
	"search": "foo"
}
```

# Pagination

Type `object` should contain the metadata that required for the datatable pagination to work.

### `pagination.page`

Type `number`, The current page number.

### `pagination.pages`

Type `number`, Total number of pages available in the server.

### `pagination.perPage`

Type `number`, The current page number.

### `pagination.total`

Type `number`, Total all records number available in the server

### Example

- Request

    ```json
    {
      "pagination": {
        "page": 1,
        "perPage": 10
      }
    }
    ```

- Response

    ```json
    {
      "pagination": {
        "page": 1,
        "perPage": 10,
    		"total": 100,
    		"pages": 10,
      }
    }
    ```

# Sorts

Sort objects describe the order of database query results. The Query a database endpoint accepts an `array` of sort objects in the sorts body parameter. In the array, the lower index object takes precedence. Each sort object contains the following keys

### `sorts.*.property`

Type `string`, The name of the property to sort against.

### `sorts.*.direction`

The direction to sort. Possible values include `"ASC"` and `"DESC"`.

### Example

```json
 "sorts": [
    {
      "property": "firstName",
      "direction": "ASC"
    },
		{
      "property": "lastName",
      "direction": "DESC"
    }
  ]
```

# Join

### `table`

Type `string`, join table name.

### `alias`

Type `string`, note that when alias is undifined table's value is used as ajoin table's alias

### `join`

`array` of **join** conditions, 

### Example

```json
"join": [
	{
		"table": "role"
		"join": [
			"table": "routes",
			"alias": "route"
		]
	}
]
```