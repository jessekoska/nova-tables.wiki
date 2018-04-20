```vue
<nova-table
    :items="[
        {
            name: 'Beth', 
            role: 'Editor', 
            year: '1977'
        },
        {
            name: 'Fred', 
            role: 'Author', 
            year: '1986'
        },
        {
            name: 'Gary', 
            role: 'Tester', 
            year: '1945'
        }
    ]"
    :columns="{
        'name': 'Name', 
        'role': 'Task',
        'year': 'Born' 
    }">
</nova-table>
```

| Name |  Task  | Born |
|------|:------:|-----:|
| Beth | Editor | 1977 |
| Fred | Author | 1986 |
| Gary | Tester | 1945 |