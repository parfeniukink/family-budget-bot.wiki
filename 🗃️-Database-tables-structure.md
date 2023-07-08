```mermaid

erDiagram

    Table1 {
        int id
    }

    Table2 {
        int id
        int table_1_id
    }

 Table1||--o{ Table2 : ""
```
