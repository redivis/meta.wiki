_Redivis connects researchers to massively scaleable, high performance compute resources, allowing for interrogation of billion-record datasets in real time. This is done by using a graphical interface within the context of a Redivis "Project". You can also read about [creating new projects](./discovery) and [managing your existing projects](./management)._

## The Project Tool
Decomposes your querying into concrete steps. Add datasets, create transforms and joins, and export results. More info coming soon.

## Transforms
A transform executes on one table, operating on its variables and records to output a result table. A Transform is made up of several steps:

### 1. Select Variables  
Choose the variables that will be persisted to the output table

### 2. Create new variables  
New variables can be persisted to the output table, and also used in additional queries. Perform operations against existing variables using a wide array of functions. Documentation on the various functions can be found [here](https://cloud.google.com/bigquery/docs/reference/standard-sql/functions-and-operators)

### 3. Filter rows
Only keep rows where the various conditions are met

### 4. Drop duplicates
Documentation coming soon

### 5. Create aggregate variables  
Documentation coming soon

### 6. Filter on aggregate variables  
Documentation coming soon

## Joins
Documentation coming soon
