## Set Up Warehouse use SQL

first click on the Worksheets, then Our first worksheet

![image](https://github.com/user-attachments/assets/b1035a55-9d53-4176-bf1f-55765ea77c87)

we change our role into SYSADMIN (This is just an example) 

![image](https://github.com/user-attachments/assets/dbe01be6-d930-43c1-a074-9c8cf60392bd)

then write the following query

```sql
CREATE or REPLACE WAREHOUSE SECOND_WH
WITH
WAREHOUSE_SIZE = XSMALL
MIN_CLUSTER_COUNT = 1
MAX_CLUSTER_COUNT = 3
COMMENT ='This is our second warehouse'
```
then SHIFT + Enter

the result is the new warehouse has successfully created

![image](https://github.com/user-attachments/assets/80ff0fc6-bcc3-46b7-8bc8-cbc88bce34a0)

and also on the right side, we will see name of new warehouse appear

![image](https://github.com/user-attachments/assets/8a2f535f-8475-4512-8786-ef2a2f906848)


