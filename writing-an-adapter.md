Via an adapter, you can provide bulk import feature to your Joomla extension. This document assumes that you have installed the com_importer extension on your Joomla.

## Create the adapter file
The adapter file should be placed at the location `components/com_importer/adapters/YOUR_ADAPTER.php`

## Create the following methods in your adapter


### getTypeData

On the first step of the import tool, you can optionally show a list of types. The option that a user selects is passed on to the adapter at every stage. This is suitable for cases where your adapter wants to dynamically change the fields (columns) to show for importing data. A typical use case would be for when building an adapter for Zoo, this dropdown shows the list of "item types". The fields that show up on the next page are then picked up from the fields configured for that type. Another use case is when building a Easysocial Adapter this dropdown will show a list of Profile Types, so that the next screen will show the fields applicable for the selected profile type.

This method should return an associative array of Types. Eg:

```php
Array
(
    [artists] => Artists
    [musicians] => Musicians or Bands
)
```

### getColumns ($typeid, $filter_columns)

On the second step of the import tool an empty spreadsheet is created. The first row of the spreadsheet has the columns that are needed to import data into your extension (or type). If your adapter outputs any types via the `getTypeData()` method, then the type id is passed on to this method.

This method outputs an associative array of field and field codes that are used to import data.

```php
Array
(
    [field_12] => Age
    [field_13] => Gender
    [field_14] => Interests
)
```

Data that is sent back to your adapter for validation/saving will be mapped using the field code that you provide.


### validate(&$row)

The validate method should contain code that validates a single record and marks if that record has any invalid fields. The validate methods receives a single record in the following format
```
Array
(
    [0] => Array
        (
            [field_code] => field_12
            [field_name] => Birthday
            [value] => 2016-08
            [valid] => true
        )

    [1] => Array
        (
            [field_code] => field_13
            [field_name] => Gender
            [value] => Male
            [valid] => true
        )

)
```
The validate method should validate each field and set the value of the `valid` index to false in case the field's value fails validation. The method simply updates the $row variable.

### preview($row)
The preview method is useful in cases where you expect users to type in identifiers rather than the actual value (eg: category id instead of the category name). This method accepts a single record and translates certain fields into a different display value. The methods receives a single record in the following format
```
Array
(
    [0] => Array
        (
            [field_code] => field_12
            [field_name] => Birthday
            [value] => 2016-08
            [display_value] => null
            [valid] => true
        )

    [1] => Array
        (
            [field_code] => field_13
            [field_name] => Gender
            [value] => Male
            [display_value] => null
            [valid] => true
        )

)
```
The preview method should update the value of the `display_value` index to the value that should be displayed. If you do not wish to change any values, you may skip adding this method. The method simply updates the $row variable.

### import($row)

This method should actually import data into the relevant tables. It is recommended to use the extension's save API/Model to insert data instead of using raw queries. The validate methods receives a single record in the following format
```
Array
(
    [0] => Array
        (
            [field_code] => field_12
            [field_name] => Birthday
            [value] => 2016-08
        )

    [1] => Array
        (
            [field_code] => field_13
            [field_name] => Gender
            [value] => Male
        )
)
```

It is up to the method to use the field code and value and insert it into the relevant tables. The field code is as passed from the `getColumns()` method. This method returns the id of the record that got inserted.



## Calling your importer adapter
If all is good, you can now start importing data for your extension. Just navigate to 
http://example.com/index.php?option=com_importer&view=import&adapter=[Adapter_Class]
