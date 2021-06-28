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
      "table": "role",
			"alias": "role"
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

Type `string`,  The operator ID used to generate comparision expression. Possible values include;

[Operators](https://www.notion.so/d0193913ea6e43a0913815edb7d76c6f)

### `value`

Can be one of the following types `array`, `string` or `number`

### Examples

```json
{
  "filter": {
    "operator": "AND",
    "filters": [
      {
        "property": "createdAt",
        "operator": "DATETIME.GTE",
        "value": "2021-01-01 00:00"
      },
			{
        "property": "createdAt",
        "operator": "DATETIME.LT",
        "value": "2022-01-01 00:00"
      }
    ]
  }
}
```

## Compound filters

A **compound filter** object combines several database **property filters** together. A **compound filter** can even be combined within a **compound filter.** 

The **compound filter** object contains one of the following keys:

### `operator`

The condition used to combine /link `filters`, can be `"AND"` or `"OR"`

### `filters`

`array` of **property filters**

### Examples

```json
{
  "filter": {
    "operator": "OR",
    "filters": [
      {
        "property": "firstName",
        "operator": "STRING.EQ",
        "value": "Mohammed"
      },
			{
		    "operator": "AND",
		    "filters": [
		      {
		        "property": "createdAt",
		        "operator": "DATETIME.GTE",
		        "value": "2021-01-01 00:00"
		      },
					{
		        "property": "createdAt",
		        "operator": "DATETIME.LT",
		        "value": "2022-01-01 00:00"
		      }
		    ]
		  }
    ]
  }
}
```

# Search

Type `string`, search in the target table root's properties

### Example

```json
{
	//...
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

### `property`

Type `string`, The name of the property to sort against.

### `direction`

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

optional, type `string`, note that when alias is undifined table's value is used as ajoin table's alias

### `join`

optional, `array` of **join** conditions, 

### Example

```json
"join": [
	{
		"table": "category"
		"join": [
			"table": "parent",
			"alias": "subCategory",
			"join": [
				"table": "parent",
				"alias": "subCategory2"
			]
		]
	}
]
```