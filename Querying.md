_Redivis connects researchers to massively scaleable, high performance compute resources, allowing for interrogation of billion-record datasets in real time. This is done by using a graphical interface within the context of a Redivis "Project". You can also read about [creating new projects](./discovery) and [managing your existing projects](./management)._

## The Project Tool
Decomposes your querying into concrete steps. Add datasets, create transforms and joins, and export results. More info coming soon.

## Transforms
A transform executes on one table, operating on its variables and records to output a result table. In this example, we will use the [CMS Public Outpatient Charges](https://www.redivis.com/StanfordPHS/CMS-Public/Medicare-Outpatient-Charges) dataset to walk through the different components of a transform. A Transform is made up of several steps, all of which are optional (though a transform must have at least one outputted variable to be valid).

### 1. Select Variables  
Choose the variables that will be persisted to the output table. You can select multiple variables to move by holding down the shift and command keys.

![Select variables screenshot](../../meta/raw/master/assets/querying_selectVariables.png)

### 2. Create new variables  
New variables can be persisted to the output table, and also used in additional queries. Perform operations against existing variables using a wide array of functions. Documentation on the various functions can be found within the [Big Query Documentation](https://cloud.google.com/bigquery/docs/reference/standard-sql/functions-and-operators).

For example, if we wanted to look at the ratio between total payments and billed charges for a given record, we could divide `average_total_payments` by `average_estimated_submitted_costs`:

![Create variable screenshot](../../meta/raw/master/assets/querying_createVariable.png)

### 3. Filter rows
This section specifies conditions on which rows will be kept in the output table. You can specify a series of comparisons; on the left hand side, select from all of your variables (including newly created variables), and on the right side provide any number of values and variables to compare against. 

This example below selects all records where `provider_state` is `CA` or `AZ` **and** where the `average_total_payment` is greater than `1000`.

![Filter rows screenshot](../../meta/raw/master/assets/querying_filterRows.png)

### 4. Drop duplicates
Dropping duplicates allows for you to combine and collapse the rows in your table. By turning this option on, all records that are identical in the variables that you have selected will be collapsed into one record.

In the below example, records will be collapsed where our selected variables (`provider_name`, `provider_street_address`) are identical. 

![Drop duplicates screenshot](../../meta/raw/master/assets/querying_dropDuplicates.png)

### 5. Create aggregate variables  
An aggregate variable can only be created when dropping duplicates — it allows for us to capture additional information from the rows that have been collapsed. For example, if multiple records all contained the same `provider_name` and `provider_street_address`, we could average the reimbursement_ratio across all of those records to obtain a new `aggregated_average_reimbursement_ratio` field:

![Aggregate variables screenshot](../../meta/raw/master/assets/querying_aggregateVariables.png)
**Note:** currently, the "Over" and "Distinct" toggles are not implemented and should be left off.

### 6. Filter on aggregate variables  
Finally, we can filter the records in the output table based on the result from their aggregation. For example, we could decide to only look at those providers who have a reimbursement ratio that is greater than 0.5:

![Aggregate filters screenshot](../../meta/raw/master/assets/querying_aggregateFilters.png)

## Joins
Documentation coming soon
