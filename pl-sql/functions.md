# Functions

#### 1- SUBSTR

```plsql
-- SUBSTR function in PL/SQL

-- Syntax:
-- SUBSTR(string, start_position, [length])
-- start_position: The position where the extraction starts (1-based index).

DECLARE
    my_string VARCHAR2(50) := 'HelloWorld';
    extracted_string VARCHAR2(50);
BEGIN
-- Example 1: Extracting the first 3 characters from a string
    extracted_string := SUBSTR(my_string, 1, 3); -- Extracts 'Hel'
    -- Example 2: Extracting the last 3 characters from a string
    extracted_string := SUBSTR(my_string, -3); -- Extracts 'rld'
    DBMS_OUTPUT.PUT_LINE('Extracted string: ' || extracted_string);
END;
```

#### 2- Floor / Ceil / Round

```plsql
DECLARE
    -- Declare variables to store the results
    num1 NUMBER := 123.456;
    num2 NUMBER := 789.987;
    floor_value NUMBER;
    ceil_value NUMBER;
    round_value NUMBER;
BEGIN
    -- Using FLOOR function to round down
    floor_value := FLOOR(num1);  -- Rounds down 123.456 to 123
    DBMS_OUTPUT.PUT_LINE('FLOOR of ' || num1 || ' is: ' || floor_value);

    -- Using CEIL function to round up
    ceil_value := CEIL(num2);    -- Rounds up 789.987 to 790
    DBMS_OUTPUT.PUT_LINE('CEIL of ' || num2 || ' is: ' || ceil_value);
    
    -- Using ROUND function to round to nearest integer (default is 0 decimal places)
    round_value := ROUND(num1);  -- Rounds 123.456 to 123
    DBMS_OUTPUT.PUT_LINE('ROUND of ' || num1 || ' is: ' || round_value);

    -- Using ROUND function to round to 1 decimal place
    round_value := ROUND(num2, 1);  -- Rounds 789.987 to 790.0
    DBMS_OUTPUT.PUT_LINE('ROUND of ' || num2 || ' to 1 decimal place is: ' || round_value);
    
END;
```

#### 3- Replace

```plsql
DECLARE
    original_salary NUMBER := 123405.67;
    salary_without_zeros VARCHAR2(100);
BEGIN
    -- Removing zeros from the salary using REPLACE
    salary_without_zeros := REPLACE(TO_CHAR(original_salary), '0', '');
    
    -- Output the result
    DBMS_OUTPUT.PUT_LINE('Original Salary: ' || original_salary);
    DBMS_OUTPUT.PUT_LINE('Salary without zeros: ' || salary_without_zeros);
END;
```

#### 4-Cast

```plsql
DECLARE
    salaryy VARCHAR2(100) := '12345.67';
    salary NUMBER;
BEGIN
    -- Converting the salary string back to a number using CAST
    salary_with_zeros := CAST(salary_without_zeros AS NUMBER);
    
    -- Output the result
    DBMS_OUTPUT.PUT_LINE('Salary as number: ' || salary_with_zeros);
END;
```

#### 5- NVL / Coalesce

```plsql
--NVL will do an implicit conversion to the datatype of the first 
--parameter, so the following does not error
select nvl('test',sysdate) from dual;

--ERROR
select coalesce('test',sysdate) from dual;
```

