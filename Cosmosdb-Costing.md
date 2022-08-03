
Cost of cosmos db is calculated based on number of **RUs** ( **Request Units** ).

Request Unit is performance currency abstracting the system resources such as 
CPU, IOPS and memory that are required to perform database operation.

Cost for fetching single records of 1 KB from db by its ID and partition key is 1 RU.
Cost is always measured in RU, even if its write or query database.

**Calculation** : https://docs.microsoft.com/en-us/azure/cosmos-db/throughput-serverless




