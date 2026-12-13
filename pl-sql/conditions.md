# Conditions

## IF / ELSIF / ELSE

```plsql
IF boolean_expression_1 THEN
    S1; -- Executes when boolean_expression_1 is true
ELSIF boolean_expression_2 THEN
    S2; -- Executes when boolean_expression_2 is true
ELSIF boolean_expression_3 THEN
    S3; -- Executes when boolean_expression_3 is true
ELSE
    S4; -- Executes when none of the above conditions is true
END IF;
```

## CASE Statement

### Simple CASE

Compares a single selector expression against candidate values:

```plsql
CASE selector
    WHEN 'value1' THEN S1;
    WHEN 'value2' THEN S2;
    WHEN 'value3' THEN S3;
    ELSE Sn; -- Default case
END CASE;
```

### Searched CASE

Evaluates independent boolean conditions in order:

```plsql
CASE
    WHEN selector = 'value1' THEN S1;
    WHEN selector = 'value2' THEN S2;
    WHEN selector = 'value3' THEN S3;
    ELSE Sn; -- Default case
END CASE;
```
