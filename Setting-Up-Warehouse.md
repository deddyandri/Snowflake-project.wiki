
there are 2 ways to set up Warehouse

1. data interface

2. from SQL command on worksheet

First, we change our role to SYS ADMIN by clicking on the left bottom corner

<image src="https://github.com/user-attachments/assets/184b9b75-1e1b-456b-9afd-d98eb2a75942" width=30% heigh=30% />

then we click on Switch Role , change to SYSADMIN

![image](https://github.com/user-attachments/assets/52cebe88-5ff8-481b-bc47-a0f25f9af38d)

at the bottom left corner , our role has change to SYSADMIN

![image](https://github.com/user-attachments/assets/61fd076c-e722-4ad7-b88a-35ed04fb703d)

click on Admin menu then click Warehouse

![image](https://github.com/user-attachments/assets/a590c271-e00c-49d8-8352-e9aea3b09bd3)

to setup warehouse, on right upper corner, clock on Warehouse

![image](https://github.com/user-attachments/assets/f8d9ff53-3780-427d-b776-9b27e0ea5835)

a New Warehouse window will appear

![image](https://github.com/user-attachments/assets/6913403e-f949-4f84-bc79-67ae39384336)

change name of warehouse with FIRST_WAREHOUSE

then the type is Standards, and the Size is X-Small

![image](https://github.com/user-attachments/assets/be04e8cc-c8b3-4ce9-b614-30fc4eb6818d)

on the snowflake website, there are prices for the types and sizes we use.

![image](https://github.com/user-attachments/assets/410b9ff4-ad2b-47c3-94c6-2fdaf76f5ddb)

there are also an advanced options

![image](https://github.com/user-attachments/assets/6f6908bf-ccbc-445d-a0d6-18be6485fa4c)

tick everything, except for query acceleration, on auto suspend we set it at 5 minutes.

![image](https://github.com/user-attachments/assets/d6d39164-aac9-46c2-86d9-4a72c149c823)

then click Create Warehouse

the result is, name of warehouse appear, following by type, size and the important thing is our roles as SYSADMIN

![image](https://github.com/user-attachments/assets/42b79e0c-07f2-45ba-b181-5ddde358bad2)

now we move from Admin >> Warehouses to Projects >> Worksheets

![image](https://github.com/user-attachments/assets/1c68206d-a7fb-4cf5-b02a-89b66b235fcb)

click on Our first worksheet

![image](https://github.com/user-attachments/assets/8c5ce9e1-5d10-4ff5-a4e2-6786a3c3f772)

on the righ corner of Worksheet, we can see ACCOUNTADMIN role can use FIRST_WAREHOUSE warehouses 

![image](https://github.com/user-attachments/assets/266594aa-a02e-4d02-9740-0d049eed37f3)

## Manage Warehouse

WE WILL ALTER SECOND_WH warehouse with sql command 

```sql
ALTER WAREHOUSE SECOND_WH SET WAREHOUSE_SIZE = SMALL
```

after run, SECON_WH status will change from

![image](https://github.com/user-attachments/assets/18ff12c7-fe8d-4746-96f2-0b28eb879c9c)

into

![image](https://github.com/user-attachments/assets/18947d24-7a03-4057-a899-07dd5354fad8)

we can also change status from suspended into resume by typing the following

```sql
ALTER WAREHOUSE SECOND_WH RESUME
```
after click run command

the status result is Started

![image](https://github.com/user-attachments/assets/0ace12d1-5428-4263-96be-59675632e900)

we also can change autosuspend tobe 60 second

```sql
ALTER WAREHOUSE SECOND_WH SET AUTO_SUSPEND = 60
```
after run

auto suspend will change from 600 second

![image](https://github.com/user-attachments/assets/e745af45-388f-4a32-8dbc-579cc2b42574)

into 60 second

![image](https://github.com/user-attachments/assets/f0d9493d-840f-41c1-9aba-f035d8b131f7)

to drop warehouse 

```sql
DROP WAREHOUSE SECOND_WH 
```
so the warehouse named SECOND_WH has erased
 
![image](https://github.com/user-attachments/assets/fca7ab31-5b66-4acd-b9ff-3a47804095d0)

We can also see the condition of the warehouse by clicking on the snowflake logo.

then click on admin and Warehouse

![image](https://github.com/user-attachments/assets/bac90a14-5054-4930-8f81-a7580756afe5)

we can also erase the warehouse by click on 3 dot on the righ sid of warehouse name, then 
we can choose to resume, drop or edit

![image](https://github.com/user-attachments/assets/01f0cfc5-638e-44fa-90ec-36a02111aede)

