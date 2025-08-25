```mermaid
 graph 
    U([Users])
    OS[Operating System]
    HW[Underlying Hardware]
    SW([Installed Applications])
    OS-->|abstracts|HW
    OS-->|manages|SW
    SW-->|interacts with|OS
    U-->|interacts with|OS
```


