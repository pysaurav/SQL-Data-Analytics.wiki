### SELECT 

SELECT <col1>,<col2> FROM <TABLENAME>

SELECT * FROM <TABLENAME> (Wildcard)



### SELECT DISTINCT 
Will select all the unique rows.

SELECT DISTINCT <col> FROM <TABLENAME>



### WHERE 
Specify condition while fetching the data from songle table or by joining multiple tables. Only returns the values if the condition is satisfied.

SELECT <col> FROM <TABLENAME> WHERE <condition>



### Logical Operators

- Used to combine multiple conditions. Also called conjunctive operators.

SELECT <col> FROM <TABLENAME> WHERE <condition1> AND|OR <condition2> 



### UDPATE 
- Modify existing records

UDPATE <TABLENAME> SET <col1>=<val1>, <col2>=<val2> WHERE <condition>



### DELETE 
- Delete existing records

DELETE FROM <TABLENAME> (to delete all rows)

DELETE FROM <TABLENAME>  WHERE <condition>

### ALTER

- Change structure of table i.e add /remove/ modify columns name/type/constraints

ALTER TABLE <TABLENAME> <ACTIONS>

Columns : Add, Drop, Modify/Rename

Constraints: Add,Drop

Index: Add, Drop

Example:

* ALTER TABLE cust add testcol varchar;

* ALTER TABLE cust drop testcol

* ALTER TABLE cust ALTER COLUMN age type varchar;

* ALTER TABLE cust RENAME COLUMN email to email_id

*ALTER TABLE cust ALTER COLUMN id SET NOT NULL

*ALTER TABLE cust ALTER COLUMN id DROP NOT NULL

*ALTER TABLE cust ADD CONSTRAINT id CHECK (id>0);

*ALTER TABLE cust ADD PRIMARY KEY (id);


## FILTERING



### IN

- Helps to reduce OR conditions

SELECT <col> FROM <TABLENAME> WHERE <condition1> IN (<val1>,<val2>)

### BETWEEN

- Retrieve values within a range

SELECT <col> FROM <TABLENAME> WHERE <condition1> BETWEEN <val1> AND <val2>

### LIKE 

- pattern matching using wildcards

SELECT <col> FROM <TABLENAME> WHERE <col> LIKE <PATTERN>

% : Match any string of any length

_  : Match on single character

A%: Anything that starts with A

%A: Anything that ends with A

A%B: Starts with A and ends with B

AB_C : Starts with AB then there is one character and then there is C