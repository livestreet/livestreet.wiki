Виджеты позволяют легко создавать плагины для jQuery. В LiveStreet в качестве базового виджета используется виджет `lsComponent`, который расширяет функционал [Widget](http://api.jqueryui.com/1.12/jQuery.widget/)'а из `jQuery UI`. Для начала рекомендуется ознакомиться с док-ей базового виджета `jQuery UI`.

# Опции

Список зарезервированных опций в lsComponent:

| Параметр | Описание |
| :-- | :-- |
| urls | Список url'ов, используются методами `_load`, `_submit`, `_form` |
| classes | Список классов, используются методами `_hasClass`, `_addClass`, `_removeClass` |
| selectors | Список локальных селекторов, [подробнее](#getelement) |
| params | Список параметров отправляемых при каждом аякс запросе |
| i18n | Список текстовок, используется методом `_i18n` |

# Методы

Методы добавленные в lsComponent:

| Параметр | Описание |
| :-- | :-- |
| [getData](#getdata)       | Получает список атрибутов с префиксом равным названию виджета |
| [getElement](#getelement) | Получает локальный элемент по его имени |
| [_load](#_load)           | Отправка ajax запроса |
| [_submit](#_submit)       | Отправка формы (ajax) |
| [_form](#_form)           | Подготавливает форму для ajax сабмита |
| [_hasClass](#_hasclass)   | Проверяет наличие класса |
| [_i18n](#_i18n)           | Работа с локализацией |

# Описание методов

## getData

Получает список data-атрибутов с префиксом равным названию виджета


### Аргументы

```
getData([element], [prefix]);
```

| Параметр | Тип | Описание |
| :-- | :-- | :-- |
| `element` | `jQuery` | Элемент (опционально), по умолчанию = this.element |
| `prefix`  | `String` | Префикс (опционально), по умолчанию равняется названию виджета |

Возвращает объект, со значениями data-атрибутов.

### Пример использования

```js
// myWidget (my-widget.js)

// <div class="js-mywidget" data-mywidget-text="My Text"></div>
// Вернет: { text: "My Text" }
this.getData();

// <div class="js-mywidget" data-myprefix-text="My Text"></div>
// Вернет: { text: "My Text" }
this.getData('myprefix');

// <div class="js-mywidget">
//     <div class="js-myelement" data-mywidget-text="My Text"></div>
// </div>
// Вернет: { text: "My Text" }
this.getData(this.elements.myelement);
this.getData(this.elements.myelement, 'mywidget');
```


## getElement

Получает локальный элемент виджета (который находится внутри виджета). Для того чтобы получить элемент, его селектор должен быть объявлен в опции `selectors` виджета:

```
options: {
    selectors: {
        text: '.js-mywidget-text',
        outside: '@.js-my-outside-element',
        // Селекторы могут быть вложенные
        actions: {
            remove: '.js-mywidget-remove',
            refresh: '.js-mywidget-refresh'
        }
    }
}
```

Для получения элемента вне виджета, необходимо добавить в начало селектора символ `@`. Элементы внутри виджета так же можно получить через перменную `this.elements`.

### Аргументы

```
getElement(name);
```

| Параметр | Тип | Описание |
| :-- | :-- | :-- |
| `name` | `String` | Название элемента, которое соответстует названию его selector'а из опций. Вложенные элементы разделяются точкой `.` |

Возвращает `jQuery` элемент.

### Пример использования

```js
// myWidget (my-widget.js)
// Используются опции из описания

// <div class="js-mywidget">
//     <div class="js-mywidget-text">Hello</div>
//     <div class="js-mywidget-remove">Remove</div>
//     <div class="js-mywidget-refresh">Refresh</div>
// </div>

// Вернет: "Hello"
$('.js-mywidget').myWidget('getElement', 'text').text();

// Получение элементов в коде виджета
// Вернет: "Hello"
this.elements.text.text();

// Получение вложенных элементов
$('.js-mywidget').myWidget('getElement', 'actions.remove');
this.elements.actions.remove;
```


## _hasClass

Проверяет наличие класса. Классы определяются в опциях виджета в параметре `classes`. Метод работает аналогично методам `_addClass` и `_removeClass` базового виджета.

### Аргументы

```
_hasClass([element], key);
```

| Параметр | Тип | Описание |
| :-- | :-- | :-- |
| `element` | `jQuery` | Элемент у которго проверяется наличие класса, по умолчанию `this.element` |
| `key` | `String` | Класс |

Возвращает `true` если класс есть у элемента, `false` если нету.

### Пример использования

```js
// myWidget (my-widget.js)
// Используются опции из описания

// <div class="js-mywidget myactiveclass">
//     <div class="js-mywidget-text">Hello</div>
//     <div class="js-mywidget-remove myactiveclass">Remove</div>
//     <div class="js-mywidget-refresh">Refresh</div>
// </div>

// Опции виджета
options: {
    selectors: {
        ...
    },
    classes: {
        active: 'myactiveclass'
    }
}

// Вернет: true
this._hasClass('active');
this._hasClass(this.elements.actions.remove, 'active');

// Вернет: false
this._hasClass(this.elements.text, 'active');
```


## _load

Выполняет ajax запрос. Автоматически отправляет CSRF токен (параметр `security_ls_key`). Перед выполнением запроса необходимо объявить список url'ов которые будут использоваться в опции `urls` виджета. Параметры перечисленные в опции `params` будут автоматически отправлятся при выполнении ajax запроса.

```
options: {
    urls: {
        // aRouter содержит url'ы всех экшенов
        toggle: aRouter['ajax'] + 'toggle/',
        upload: aRouter['ajax'] + 'media/upload/',
        submit: aRouter['ajax'] + 'save-my-form/'
    },
    // Параметры перечисленные в этой опции будут автоматически отправлятся при выполнении ajax запроса.
    params: {
        id: 1
    }
}
```

### Аргументы

```
_load(url, [params], [callback], [more]);
```

| Параметр | Тип | Описание |
| :-- | :-- | :-- |
| `url` | `String` | Название url, которое соответстует названию url'а из опций |
| `params` | `Object` | Список параметров для передачи |
| `callback` | `Function|String` | Коллбэк выполняемый при успешном выполнении запроса, если указана строка, то выполнится указанный метод из виджета |
| `more` | `Object` | Дополнительные опции |
| `more.showNotices` | `Boolean` | Показывать или нет уведомления из параметров `sMsgTitle` и `sMsg` ответа (по умолчанию `true`) |
| `more.showProgress` | `Boolean` | Показывать или нет прогресс выполнения запроса вверху страницы (по умолчанию `true`) |
| `more.onError` | `Function` | Коллбэк выполняемый при ошибке выполнения запроса |
| `more.onComplete` | `Function` | Коллбэк выполняемый при завершении выполнении запроса |

Возвращает `jqXHR`.

### Пример использования

```js
// myWidget (my-widget.js)
// Используются опции из описания

// Отправятся параметры: { security_ls_key: '...', id: 1 }
this._load('toggle');

// Отправятся параметры: { security_ls_key: '...', id: 1 }
this._load('toggle', function (response) {
    // Выполнится при успешном выполнении запроса
    console.log(response);
});

// Отправятся параметры: { security_ls_key: '...', id: 1 }
// В качестве коллбэка будет использован метод из виджета:
// this._onToggleSuccess = function(response) { console.log(response) }
this._load('toggle', '_onToggleSuccess');

// Отправятся параметры: { security_ls_key: '...', id: 1, target_id: 10 }
this._load('toggle', { target_id: 10 });

// Отправятся параметры: { security_ls_key: '...', id: 1, target_id: 10 }
// Не будут показываться уведомления и прогресс
this._load('toggle', { target_id: 10 }, '_onToggleSuccess', {
    showProgress: false,
    showNotices: false
});
```


## _submit

Отправляет форму с помощью ajax. Механизм работы такой же как и у `_load`. Поддерживает отправку файлов.

### Аргументы

```
_submit(url, form, [callback], [more]);
```

| Параметр | Тип | Описание |
| :-- | :-- | :-- |
| `url` | `String` | Название url, которое соответстует названию url'а из опций |
| `form` | `jQuery|String` | Форма для отправки, если указана строка, то она будет использована как селектор |
| `callback` | `Function|String` | Коллбэк выполняемый при успешном выполнении запроса, если указана строка, то выполнится указанный метод из виджета |
| `more` | `Object` | Дополнительные опции |
| `more.lock` | `Boolean` | Блокировать форму во время отправки запроса или нет (по умолчанию `true`) |
| `more.params` | `Object` | Список дополнительных параметров для передачи |
| `more.validate` | `Boolean` | Валидировать форму или нет (Для валидация используется `Parsley`) (по умолчанию `true`) |
| `more.showNotices` | `Boolean` | Показывать или нет уведомления из параметров `sMsgTitle` и `sMsg` ответа (по умолчанию `true`) |
| `more.showProgress` | `Boolean` | Показывать или нет прогресс выполнения запроса вверху страницы (по умолчанию `true`) |
| `more.onValidateFail` | `Function` | Коллбэк выполняемый при ошибке валидации |
| `more.onError` | `Function` | Коллбэк выполняемый при ошибке выполнения запроса |
| `more.onComplete` | `Function` | Коллбэк выполняемый при завершении выполнении запроса |

### Пример использования

```js
// myWidget (my-widget.js)
// Используются опции из описания

// <div class="js-mywidget">
//     <form class="js-mywidget-form">
//         <input type="text" name='login'>
//         <input type="text" name='password'>
//     </form>
// </div>

// Отправятся параметры: {security_ls_key: '...',  name: 'vasya', password: 'mypassword' }
this._submit('submit', this.elements.form);
```


## _form

Подготавливает форму к ajax отправке. Ajax запрос будет отправлен если, например, будет нажата кнопка submit'а формы.

### Аргументы

```
_form(url, form, [callback], [more]);
```

Аргументы такие же как и у метода `_submit`.

### Пример использования

```js
// myWidget (my-widget.js)
// Используются опции из описания

this._form('submit', this.elements.form);
```


## _i18n

Метод для работы с лок-ей виджета. Перед использованием метода необходимо прописать текстовки в опции `i18n` виджета:

```
options: {
    i18n: {
        signin: 'Войти',
        blog: '@blog',
        welcome => 'Добро пожаловать, %%user%%!',
        users: '%%count%% пользователь;%%count%% пользователя;%%count%% пользователей;'
    }
}
```

### Аргументы

```
_i18n(key, [params], [count]);
```

| Параметр | Тип | Описание |
| :-- | :-- | :-- |
| `key` | `String` | Название текстовки из опции `i18n`, если значение текстовки начинается с символа `@`, то она считается ключом и будет взята из глобального массива текстовок (загруженные с помощью метода `ls.lang.load()`) |
| `params` | `Object` | Параметры для замены в текстовке |
| `count` | `Number` | Кол-во объектов, если число указано, то текстовка считается списком сущ. разделенных знаком `;` |

### Пример использования

```js
// myWidget (my-widget.js)
// Используются опции из описания

// Вернет: 'Войти'
this._i18n('signin');

// Значение возьмется из глобального списка текстовок
// Вернет: 'Блог'
this._i18n('blog');

// Замена параметров текстовки
// Вернет: 'Добро пожаловать, Петя!'
this._i18n('welcome', { user: 'Петя' });

// Склонение сущ. после числительных
// Вернет: '3 пользователя'
this._i18n('users', 3);
```


# Пример

Пример простого виджета:

```js
// <div class="js-mywidget">
//     My Widget!
//     <button class="js-mywidget-close">Close</button>
// </div>

// Виджет необходимо унаследовать от lsComponent
$.widget("livestreet.myWidget", $.livestreet.lsComponent, {
    /**
     * Дефолтные опции
     */
    options: {
        selectors: {
            // Селектор кнопки закрытия виджета
            close: '.js-mywidget-close'
        }
    },

    /**
     * Конструктор
     */
    _create: function() {
        // Вызываем конструктор родительского виджета
        this._super();

        // Ивенты
        this._on(this.elements.close, { click: 'hide' });
    },

    /**
     * Скрывает виджет
     */
    hide: function () {
        this.element.hide();
    },

    /**
     * Показывает виджет
     */
    show: function () {
        this.element.show();
    }
});

// Иниц-ия виджета
$(function () {
    $('.js-mywidget').myWidget();
});
```