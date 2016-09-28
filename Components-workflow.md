### Components vs Views
Разницу легче всего понять на примерах:

1. Component
   + Button
   + Checkbox
2. View (смотри описание ниже)

## Разработка views

1. Создай в папке `src/views/` папку с названием вьюхи (например `header`).
2. В созданной папке создай главный компонент вьюхи Header.js (c самой простой разметкой). 
3. В этой же папке создай файл с названием вьюхи и суффиксом `Stories`.
4. В этой же папке создай файл стилей с названием вьюхи.
```
views
|-- header
|   |-- Header.сss
|   |-- Header.js
|   |-- HeaderStories.js
```
4. Напиши сами `stories`, для примера смотри уже готовые.
5. Запусти `npm run storybook` если он ещё не был запущен.
6. Открой в браузере `http://localhost:9001/`, если она ещё не открыта.
7. Все изменения будут автоматически отображаться.
8. Have fun =)

### View's subcomponents

Мы придерживаемся правила, следить за "фигурой" компонентов. Когда компонент уже "не вмещается на экран", его нужно дробить. Правила для дочерних компонентов:

* Должны лежать в той же папке, что и родительский компонент.
```
views
|-- header
|   |-- Header.js
|   |-- Menu.js
```
* Допускается создание подпапки для дочернего компонента, если он в свою очередь имеет свои дочерние, свои стили и/или свои stories.
```
views
|-- header
|   |-- LeftBar
|   |   |-- LeftBar.css
|   |   |-- LeftBar.js
|   |   |-- AccountMenu.js
|   |   |-- InboxMenu.js
|   |-- Header.js
```

### Стили

Мы используем [CSS Modules](http://andrewhfarmer.com/css-modules-by-example/). Cтили должны находится в той же папке, что и компонент.
```
views
|-- header
|   |-- LeftBar
|   |   |-- LeftBar.js
|   |   |-- AccountMenu.js
|   |   |-- InboxMenu.js
|   |-- Header.js
|   |-- Header.css
```

## Разработка shared компонентов

Всё тоже самое, кроме:
* никаких redux'ов :exclamation: :exclamation: :exclamation: 