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

we can also add auto suspended time and scaling policy

![image](https://github.com/user-attachments/assets/e7b33f43-b731-4b58-8258-32b5c8a12672)

the result we can see by clicking 3 row icon beside Run on warehouse

![image](https://github.com/user-attachments/assets/428c9cfb-6405-414a-ad9d-c43b0d6ff3a5)

after that we can see status of SECOND_WH warehouses

![image](https://github.com/user-attachments/assets/7883562a-7b4b-4c50-8606-8ada26720eb2)

