# Правила разработки react-компонентов

1. Предпочитаем stateless function компоненты
2. Используем [`recompose`](https://www.youtube.com/watch?v=zD_judE-bXk) библиотеку для "зарядки" stateless компонентов.
3. Обязательно описываем propTypes (eslint на страже!)


## Шаблон типичного компонента

```
import React from 'react';

import compose from 'recompose/compose';
import withHandlers from 'recompose/withHandlers';
import withState from 'recompose/withState';

// Create enhance with compose even only one helper was used!!!
const enhance = compose(
  withState('value', 'setValue', 0),
  withHandlers({
    onSomeEvent: (props) => (event) => {
      // do something here
    },
  }),
);

function SomeComponent(props) {
  const { prop1, prop2, value, onSomeEvent } = props;

  return (
    <div>...</div>
  );
}

SomeComponent.propTypes = {
  prop1: React.PropTypes.string.isRequired,
  prop2: React.PropTypes.number.isRequired,
  // from recompose
  value: React.PropTypes.number.isRequired,
  onSomeEvent: React.PropTypes.func.isRequired,
};

export default enhance(SomeComponent);
```