TJReport has plugins that let you index the custom fields data created using Joomla's `com_fields` component.

Below are steps for adding those user fields data columns into an existing report.
Eg: For a plugin named `mytjreportplugin`, open plugin entry file `mytjreportplugin.php`

## Steps
1. [Setup custom fields columns](#step-1-setup-custom-fields-columns)
1. [Setup custom fields filters](#step-2-setup-custom-fields-filters)

## Step 1: Setup custom fields columns

Change constructor from

```php
public function __construct($config = array())
{			
	$this->columns = array (
		// Columns setup here
	);
	
	parent::__construct($config);
}
```

to below

```php
public function __construct($config = array())
{
	// Joomla fields integration
	// Define custom fields table, alias, and table.column to join on	
	$this->customFieldsTable       = '#__tjreports_user_fields';
	$this->customFieldsTableAlias  = 'tuf';
	$this->customFieldsQueryJoinOn = 'lt.user_id';
	
	$this->columns = array (
		// Columns setup here
	);

	parent::__construct($config);
}
```

In step 1, we define 
- `customFieldsTable`       - Custom field's indexed table in which we store duplicated data
- `customFieldsTableAlias`  - Alias for above table
- `customFieldsQueryJoinOn` - Table name and column name on which TJReport will do database query join on (TJReports' model will do query join on the custom fields table's **`record_id`** column and with the other DB table which plugin mainly runs the report on.)


## Step 2: Setup custom fields filters

Change code from

```php
public function displayFilters()
{
	// Set filters code here
	$dispFilters = array(
		array(
			// Set filters code here
		),
		array(
			// Set filters code here
		)
	);
	
	return $dispFilters;
}
```

to

```php
public function displayFilters()
{
	// Set filters code here
	$dispFilters = array(
		array(
			// Set filters code here
		),
		array(
			// Set filters code here
		)
	);

	// Joomla fields integration
	// Call parent function to set filters for custom fields
	$this->setCustomFieldsDisplayFilters($dispFilters);
	
	return $dispFilters;
}
```

In step 2, we call the parent method `setCustomFieldsDisplayFilters()`, which sets up filters for columns from custom fields to be displayed on the report.

## Conclusion

That's it, with these 2 simple steps, you will be able to easily add columns, filters, sorting on the columns form the Joomla user's custom fields.
