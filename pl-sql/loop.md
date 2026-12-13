# Loops

## Basic LOOP

Requires an `EXIT` or `EXIT WHEN` statement to avoid an infinite loop:

```plsql
LOOP
    sequence_of_statements;
    EXIT WHEN condition;
END LOOP;
```

## WHILE LOOP

Repeats while `condition` evaluates to `TRUE`:

```plsql
WHILE condition LOOP
    sequence_of_statements;
END LOOP;
```

## FOR LOOP

Iterates over an integer range (the loop counter is implicitly declared as `PLS_INTEGER`):

```plsql
FOR counter IN initial_value .. final_value LOOP
    sequence_of_statements;
END LOOP;
```

### Reverse FOR LOOP

```plsql
BEGIN
    FOR a IN REVERSE 10 .. 20 LOOP
        DBMS_OUTPUT.PUT_LINE('Value of a: ' || a);
    END LOOP;
END;
/
```
