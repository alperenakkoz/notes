# Functions

## 1. SUBSTR

Extracts a substring starting at a **1-based** index (negative values count from the end):

```plsql
-- Syntax: SUBSTR(string, start_position [, length])
DECLARE
    my_string        VARCHAR2(50) := 'HelloWorld';
    extracted_string VARCHAR2(50);
BEGIN
    -- First 3 characters -> 'Hel'
    extracted_string := SUBSTR(my_string, 1, 3);
    DBMS_OUTPUT.PUT_LINE('First 3: ' || extracted_string);

    -- Last 3 characters -> 'rld'
    extracted_string := SUBSTR(my_string, -3);
    DBMS_OUTPUT.PUT_LINE('Last 3: ' || extracted_string);
END;
/
```

## 2. FLOOR / CEIL / ROUND

```plsql
DECLARE
    num1        NUMBER := 123.456;
    num2        NUMBER := 789.987;
    floor_value NUMBER;
    ceil_value  NUMBER;
    round_value NUMBER;
BEGIN
    floor_value := FLOOR(num1); -- 123
    DBMS_OUTPUT.PUT_LINE('FLOOR of ' || num1 || ' is: ' || floor_value);

    ceil_value := CEIL(num2); -- 790
    DBMS_OUTPUT.PUT_LINE('CEIL of ' || num2 || ' is: ' || ceil_value);

    -- Default is 0 decimal places -> 123
    round_value := ROUND(num1);
    DBMS_OUTPUT.PUT_LINE('ROUND of ' || num1 || ' is: ' || round_value);

    -- Round to 1 decimal place -> 790.0
    round_value := ROUND(num2, 1);
    DBMS_OUTPUT.PUT_LINE('ROUND of ' || num2 || ' (1 decimal) is: ' || round_value);
END;
/
```

## 3. REPLACE

```plsql
DECLARE
    original_salary      NUMBER := 123405.67;
    salary_without_zeros VARCHAR2(100);
BEGIN
    -- Remove all '0' characters from the formatted number
    salary_without_zeros := REPLACE(TO_CHAR(original_salary), '0', '');

    DBMS_OUTPUT.PUT_LINE('Original Salary: ' || original_salary);
    DBMS_OUTPUT.PUT_LINE('Salary without zeros: ' || salary_without_zeros);
END;
/
```

## 4. CAST

```plsql
DECLARE
    salary_str VARCHAR2(100) := '12345.67';
    salary_num NUMBER;
BEGIN
    -- Convert string to NUMBER using CAST
    salary_num := CAST(salary_str AS NUMBER);

    DBMS_OUTPUT.PUT_LINE('Salary as number: ' || salary_num);
END;
/
```

## 5. NVL / COALESCE

```plsql
-- NVL implicitly converts the second argument to the data type of the first argument
SELECT NVL('test', SYSDATE) FROM dual;

-- COALESCE requires all arguments to have compatible data types (raises ORA-00932)
SELECT COALESCE('test', SYSDATE) FROM dual;
```
