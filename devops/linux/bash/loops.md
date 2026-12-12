# Loops

You can use **continue** and **break** in them.

#### For loop <a href="#d40d" id="d40d"></a>

```bash
for (( i=0; i < ${#arr[*]}; i++)); do
  ....
done

for arg in [list]; do
  ....
done
```

#### While loop <a href="#id-455e" id="id-455e"></a>

```bash
# runs until false
while [ condition ]; do
  ....
done
```

#### Until loop <a href="#d55a" id="d55a"></a>

```bash
# opposite of while loop. runs UNTIL true
until [ true-condition ] ; do
  ....
done
```
