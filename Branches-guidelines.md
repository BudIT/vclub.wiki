### Наменование ветки

```
feature/branch_name/your_name
fix/branch_name/your_name
support/branch_name/your_name
```

### Релиз ветки

1. `npm run lint`
2. `npm run test`
3. `git rebase master` (не забудьте потом сделать `npm install`) 
4. Убрать `in process` (если он был у ветки ранее) label у PR
5. Поставить `Needs review` label у PR
6. Сообщить наставнику любым удобным способом :)