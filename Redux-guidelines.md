### Использование Redux

* Подключаем вьюху к стору в главном файле вьюхи

> **NOTE:** Дочерние компоненты не должны подключаться к стору. Если дочерний компонент, настолько самостоятельный и/или независимый, то есть смысл подумать о том чтобы выделить его в самостоятельный view

* когда используем `connect` из `react-redux` передаем только функцию `mapStateToProps`, т.е. `actions` в `connect` не передаем.
* как получить `actions`? Подключите их с помощью `import'a`.
```
import { someActionCreator } from `redux/club/module`;
...
withHandlers({
  onSomeEvent: (props) => (data) => {
    props.dispatch(someActionCreator(data));
  },
}),
...
```
* так как мы не передаем `mapStateToProps` в `connect`, то по умолчанию у нас становится доступным `dispatch` метод в `props`.
* один коннект на одну вьюху.
* никаких коннектов и dispatch в shared компонентах.
