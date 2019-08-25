[[/images/components/b-skeleton/skeleton.gif]]

Компонент **b-skeleton** позволяет вам создавать скелетон лейаут, он является моно-компонентом и представляет собой только верстку, анимацию, базовые шейпы, лейауты скелетонов. С помощью этих базовых шейпов возможно строить более сложную структуру скелетона.

### Базовые шейпы
Включают в себя всего 2 фигуры, **rect** и **circle**:
```
+= self.getTpl('b-skeleton/')('rect', {animation: 'm'})
+= self.getTpl('b-skeleton/')('circle', {size: 's', class: 'test'})
```

Принимаемые параметры:

**params** - Объект параметров.

- **class** – Дополнительный класс на заданный элемент.
- **size** – Идентификатор размера.
- **animation** - Скорость и дистанция полета "Светлячка".

**style** - Объект стилей которые будут установлены на фигуру.

### Базовые лейауты
```
+= self.getTpl('b-skeleton/')('column') // Скелетоны внутри будут выстроены в колонку
    *
        += self.getTpl('b-skeleton/')('rect', {animation: 'm'})

+= self.getTpl('b-skeleton/')('row') // Скелетоны внутри будут  выстроены в ряд
    *
        += self.getTpl('b-skeleton/')('rect', {animation: 'm'})
```

### Базовые хелперы
```
+= self.getTpl('b-skeleton/')('multiple', 10, 'rect', {class: 'm-rect'}) // Создаст 10 скелетонов с формой "rect"
```

### Добавляем новые фигуры

Чтобы расширить скелетон своими фигурами вы должны объявить SS файл в **modules/**.

```
└── b-skeleton/
  ├── modules/
    ├── slider.ss
    └── assets.ss
```

Пример файла такого файла

```
- namespace b-skeleton

/**
 * Заголовок
 * @param [style]
 * @param [size]
 */
- block index->title(p = {}, style = {})
	+= self.rect(Object.assign({class: 'title'}, p), style)

/**
 * Строка с текстом
 * @param [style]
 */
- block index->text(p ={}, style = {})
	+= self.rect(Object.assign({class: 'text'}, p), style)

/**
 * Параграф с текстом
 * @param [style]
 */
- block index->p(style = {})
	+= self.column()
		*
			+= self.multiple(2, 'rect', {size: 'l'}, style)
			+= self.multiple(2, 'rect', {size: 's'}, style)

/**
 * Секция с загловком и большой карточкой
 */
- block index->section()
	+= self.column()
		*
			+= self.title({size: 's', animation: 'm'})
			+= self.card({animation: 'm'})
			+= self.card({animation: 'm'})
```

Обратите внимание, **namespace** должен быть **b-skeleton**.

### Готовим скелетон лейаут
Для начала необходимо подключить наш монокомпонент к другому компоненту в котором мы хотим использоваться **b-skeleton**.
В файле **index.js** компонента укажите **b-skeleton** как зависимость.
```js
package('p-index')
	.extends('i-dynamic-page')
	.dependencies('b-skeleton');
```

В SS шаблоне компонента подключите моно-компонент.
```
- include 'base/b-skeleton/b-skeleton.ss'|b
```

Начинайте создавать скелетона
```
- namespace [%fileName%]

- include 'super/i-dynamic-page'|b as placeholder
- include 'base/b-skeleton/b-skeleton.ss'|b

- template index() extends ['i-dynamic-page'].index

	- block body
		< template v-if = !isReady
			+= self.getTpl('b-skeleton/')('row')
				*
					+= self.getTpl('b-skeleton/')('multiple', 10, 'rect')
		< template v-else
			Я загрузился!
```