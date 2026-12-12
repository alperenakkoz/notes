# LOOP

```plsql
--An EXIT statement or an EXIT WHEN statement is required to break the loop.
LOOP 
   Sequence of statements; 
END LOOP; 
------------------------------------
WHILE condition LOOP 
   sequence_of_statements 
END LOOP; 
-----------------------------------
FOR counter IN initial_value .. final_value LOOP 
   sequence_of_statements; 
END LOOP;

--reverse
DECLARE 
   a number(2) ; 
BEGIN 
   FOR a IN REVERSE 10 .. 20 LOOP 
      dbms_output.put_line('value of a: ' || a); 
   END LOOP; 
END; 
/
```

<br>
