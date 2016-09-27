# Redux

* когда используем `connect` из `react-redux` передаем только функцию `mapStateToProps`, т.е. `actions` в `connect` не передаем.
* как получить `actions`? Подключите их с помощью `import'a` у components & views.
* диспатчим экшены так `props.dispatch(someCreator(params))`
* один коннект на одну вьюху
* никаких коннектов и dispatch в shared компонентах
* 
