## Guidance for writing zoo adapters

## Here are the basic steps to follow-
1. Install importer tool extension
2. Write your adapter, at location (components/com_importer/adapters/zoo.php)
3. Calling your importer adapter, here is the link - index.php?option=com_importer&view=import&adapter=zoo

## Writing a zoo adapter
## Step 1 - getCategoryData
Method to list down zoo types present in your site. Return an associative array of zoo types.

Refer format - (typeId1=>zoo_type1, typeId2=>zootype2)

Give an unique batch name, that you will need to refer further.

## Step 2 - getColumns

Fetch field names as per type selection in step1. So lets say you choose zoo_type1. Get all zoo fields under this type, that displays it as columns in handsontable. This method returns an associative array of columns data.

Ex. (field_id1=>field_name1, field_id2=>field_name2, ...)

That displays columns with heading field_name1, field_name2 so on... Copy/import data to this view.

## Step 3 - import

Start your import. Each record is processed at once.

Input required:

data - 1 row data at a time

elements_array - fields fetched from step2 (getCoulmns)

batchdetail_id - batch id from step 1 

## Step 4 - preview

Method to update any field value in case it is needed that is displayed in preview.

Input - data

Output - modified data

## Step 5 - validate

Write methods for validation for used fields.

They can be text field, date, riPro, image fields and custom validation required.

Input given to this method,

data - each record data

row id - temporary record id (created in step 3)

Returns - Invalid data