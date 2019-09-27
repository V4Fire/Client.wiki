Компонент `b-slider` – представляет собой блок определенной ширины с изменяющимся контентом. Это могут быть изображения, видео, текстовые блоки, ссылки. Компонент может работать в двух режимах, о них и пойдет речь далее.

### Режим slider

В режиме `slider` невозможно пропускать слайды, то есть попасть с первого слайда сразу на третий невозможно. Чтобы активировать этот режим установите параметр `mode` в значение `slider`.

[[/images/components/b-slider/slider-mode-slider.gif]]

### Режим scroll

В режиме `scroll` для прокручивание слайдов будет использоваться обычный скролл. Чтобы активировать этот режим
установите параметр `mode` в значение `scroll`.

[[/images/components/b-slider/slider-mode-scroll.gif]]

### Используем b-slider

Для начала необходимо подключить наш компонент как зависимость к странице, для этого открываем `index.js` файл нашей страницы и устанавливаем зависимость.

```js
package('p-index')
	.extends('i-dynamic-page')
	.dependencies('b-slider')
```

После в шаблоне вы можете использовать компонент.

```
< .&__slider &
	:mode = 'slider'
.
	< img src = https://fakeimg.pl/300x300
	< img src = https://fakeimg.pl/300x300
```

Чтобы избежать обрыва контент для `scroll` режима вы можете использовать `inline-block` элементы внутри `b-slider` или задать блоку `view` параметр `display: flex`.

Как видно из примера выше, слайды в `b-slider` можно поместить с помощью [слотов](https://ru.vuejs.org/v2/guide/components-slots.html),
но помимо этого `b-slider` расширяет абстрактный класс `i-data`, а это значит что наш слайдер может сходить за данными сам.

```
< .&__slider &
	:mode = 'slider' |
	:dataProvider = 'fake.Json' |
	:option = 'b-fake-component' |
	:optionProps = (el) => ({data: el})
.
```

В данном примере мы указали для компонента `b-slider` дополнительные параметры `dataProvider`, `option`, `optionProps`.
Параметр `option` это имя компонента который будет отрисован для каждого из слайдов,
а параметр `optionProps` – функция которая возвращает объект или объект, который будет передан как входные параметры для `b-fake-component`.
Важно понимать что компонент `b-slider` ожидает данные в виде массива для отрисовки слайдов.

### Параметры компонента

| Имя | Тип | Базовое | Описание |
| -- | --- | --- | ----------- |
| `mode` | `'scroll' \| 'slider'` | `slider` | Режим работы слайдера. |
| `option` | `string` | `undefined` | Какой компонент должен использоваться как слайды. |
| `optionKey` | `string \| ((el: unknown, i: number) => string)` | `undefined` | Уникальный ключ для директивый `v-for`. |
| `optionProps` | `Dictionary \| ((el: unknown, i: number) => Dictionary)` | `undefined` | Параметры для компонента определенного в `option` |
| `dynamicHeight` | `boolean` | `false` | `[Mode scroll]` Если `true` то высота слайдера будет расчитана автоматически, для расчета будет использоваться дополнительный элемент. |
| `circular` | `boolean` | `false` | `[Mode slider]` Если `true` то при попытке пролистнуть последний слайд на следующий, слайдер прокрутиться к самому первому слайду. |
| `align` | `'start' \| 'center' \| 'end' \| 'none'` | `center` | `[Mode slider]` Как должен выравниваться элемент когда слайдер был прокручен к нему. |
| `alignFirstToStart` | `boolean` | `true` | `[Mode slider]` Если true, то при выравнивании первого слайда будет игнорироваться значение `align` и первый элемент будет смещен к началу блока. |

### Публичное АПИ

| Метод | Описание |
| ---- | ---- |
| `slideTo(index: number, animate: boolean = false): Promise<boolean>` | `[Mode slider]` Переходит к указаному слайду. |
| `moveSlide(dir: -1 \| 1): boolean` | `[Mode slider]` Двигает слайдер в указанную сторону (-1 – предыдущий, 1 – следующий) |

| Свойство | Описание |
| ---- | ---- |
| `get current(): number` | Текущий слайд. |
| `get contentLength(): number` | Количество элементов внутри блока со слайдами. |
| `get currentOffset(): number` | Текущий отступ в PX. |
| `get content(): CanUndef<HTMLElement>` | Ссылка на DOM узел блока со слайдами. |
| `get isSlider(): boolean` | True если `mode === slider`. |
