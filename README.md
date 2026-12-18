# kr2-bootstrap-shop
# Верный друг — Bootstrap
## Автор
ФИО: Полина Войвиченко
Группа: ЭФБО-12-25

## Контрольная работа №2
Тема: «CSS-фреймворки: разработка интерфейса на Bootstrap или альтернативном CSS-фреймворке».

## Описание проекта
Многостраничный сайт приюта по раздаче собак «Верный друг», реализованный на Bootstrap 5. Предметная область — каталог животных с формой заявки. Все собаки отдаются бесплатно в добрые руки.

## Используемый CSS-фреймворк
Bootstrap 5.3.

## Способ подключения Bootstrap
Bootstrap подключён локально, без использования CDN. Файлы фреймворка размещены в папке `vendor/bootstrap/`:
- `vendor/bootstrap/css/bootstrap.min.css`
- `vendor/bootstrap/js/bootstrap.bundle.min.js`

Собственный файл `css/custom.css` подключается после Bootstrap.

## Структура проекта
![Uploading image.png…]()


## Страницы проекта
- `index.html` — главная: navbar, hero, часто просматриваемые собаки, преимущества, accordion с вопросами.
- `catalog.html` — каталог собак с сеткой Bootstrap, карточками, бейджами и фильтром по породе.
- `product.html` — карточка собаки Мило: изображение, описание, таблица характеристик, кнопка заявки, модальное окно поддержки.
- `order.html` — форма заявки на Bootstrap: `form-control`, `form-select`, `input-group`, `form-check`, `alert`.

## Реализованные Bootstrap-компоненты
- сетка: `container`, `row`, `col-12`, `col-md-*`, `col-lg-*`, `g-*`;
- навигация: `navbar` с раскрывающимся мобильным меню;
- карточки: `card`, `card-body`, `card-title`, `card-text`;
- кнопки: `btn`, `btn-success`, `btn-outline-success`, `btn-outline-secondary`;
- значки: `badge`, `bg-success`, `bg-danger`, `badge--soft`;
- сообщения: `alert`, `alert-info`, `alert-success`;
- модальное окно: `modal`, `modal-dialog`, `modal-content`;
- формы: `form-control`, `form-select`, `input-group`, `input-group-text`, `form-check`;
- дополнительный компонент: `accordion` (частые вопросы на главной).

## Самостоятельные доработки
- Bootstrap подключён локально (файлы в `vendor/bootstrap/`), а не через CDN.
- Собственная тема проекта — приют по раздаче собак.
- 4 разных фото собак (Мило, Луна, Рекс, Белла)(сворованно из первой работы(в первой работе они сгенерированны яндекс алисой ии)).
- Фильтр каталога по породе (JS, класс `d-none`).
- Модальное окно поддержки приюта с реквизитами.
- Accordion с частыми вопросами.
- Форма заявки с Bootstrap-валидацией и сообщением `alert`.
- Адаптивность: карточки перестраиваются на разных ширинах (`col-12 col-md-6 col-lg-4`).
- Кнопка «Наверх» (фиксированная, `position: fixed`).

