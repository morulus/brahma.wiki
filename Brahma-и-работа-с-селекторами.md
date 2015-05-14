### Базовое объяснение работы с селекторами через функцию Brahma(selector)
```js
Brahma("#foo"); // Gets element with id "foo"
Brahma(".foo"); // Gets element with className "foo"
Brahma("[foo]"); // Gets element with attribute name "foo"
```
Функция Brahma() принимает строку-селектор, возвращая объект с псевдо-массивом полученных через селектор элементов, так же как jQuery. Полученный объект полностью совместим с jQuery. Т.е. запись `jQuery(Brahma("div.foo"))` не вызовет проблем, так же как и Brahma(JQuery("div.foo")). Это сделано для возможности перевода сайтов с JQuery на Brahma. Хотя уходя глубже совместимость теряется (т.е. будет недостаточно присвоить $ ссылку на Brahma), но большую часть работы этот трюк может сэкономить.

```javascript
var body = Brahma("body");
// body.length = 1
var firstdiv = body.find("div:first-child");
firstdiv.append(Brahma('<div />')); // Ошибка: (...).append is not a function
```
Целью Brahma не было воссоздать функционал jQuery. В принципе создавая систему селекторов в Brahma я вообще не ориентировался на jQuery. Лишь позже мне пришла идея обеспечения их совместимости между собой, так как множество моих старых сайтов было построено на jQuery, но мне требовалось внедрить Brahma, для работы с уже существующими объектами jQuery.

Обработчик селекторов Brahma поддерживает все современные браузеры, IE9+ включительно. Поддержка IE8- была исключена в пользу размеров самого файла (был исключен Sizzle). Селекторы обрабатываются нативно через функцию  jquerySelector объекта document и соответственно поддерживает его синтаксис. Однако есть и дополнения, позволяющие работать с особенностями селекторами, привычными для пользователя JQuery.

### Расширенный синтаксис селекторов

#### scope:
IE не поддерживает scope: в querySelector, поэтому поддержку поиска элемента через селектор в контексте другого элемента, пришлось обеспечивать программно. Я использовал полифил от автора Larry Davis scopedQuerySelectorShim.
```
document.querySelector('h1', document.querySelector('content'));
```

#### Поиск непосредственного дочернего элемента
document.querySelector не поддерживает такой синтаксис как маркер непосредственного дочернего элемента >, который указывается вначале селектора. Это очень привычный трюк, который используется в Sizzle, но отсутствует нативно, поэтому пришлось обернуть querySelector в предобработчик для символа >.
```javascript
document.querySelector('h1', document.querySelector('content')); // +
document.querySelector('>h1', document.querySelector('content')); // Uncaught SyntaxError: Failed to execute 'querySelector' on 'Document': '>h1' is not a valid selector.
Brahma('content').find('>h1'); // +
```