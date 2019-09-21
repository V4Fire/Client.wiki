Директива **in-view** – необходима если вам нужно отслеживать появление чего-либо в области видимости. Она подразделяется на 3 стратегии, каждая из стратегий использует свой подход к определению
нахождения элемента в области видимости.

### Стратегия Intersection Observer
Работает для всех современных платформ (которые поддерживают [Intersection Observer v1](https://w3c.github.io/IntersectionObserver)). Использует Intersection Observer
для отслеживания вхождения элемента в область видимости.

### Стратегия Mutation Observer
Если платформа не поддерживает Intersection Observer то будет использоваться другая стратегия, а точнее, Mutation Observer стратегия. В этом случае директива **in-view** будет
строить карту положений элементов и при изменении DOM дерева эта карта будет перестроена. Когда происходит скролл in-view смотрит в эту карту и ищет пересечения элементов.

### Стратегия Polling
Используется если в параметры директивы было передан свойство `polling: true`. Если это свойство передано и платформа не поддерживает Intersection Observer то для определения вхождение элементов в область видимости будет
использоваться опрос и метод [getBoundingClientRect](https://developer.mozilla.org/ru/docs/web/api/element/getboundingclientrect). Эта стратегия идеально подходит если вам нужно определить вхождение элемента в область видимости и при этом
элемент имеет `position: fixed` или находится внутри другого элемента который тоже скроллиться. Будьте осторожны и не злоупотребляйте этой возможностью, так как она может повлиять на производительность вашего приложения.

### Используем директиву
Для начала необходимо проверить что директива подключена через runtime флаг в вашем файле конфигураций, gосле чего директива будет доступна во всех ваших шаблонах.

```js
runtime() {
	return {
		'directives/in-view': true
	};
}
```

Устанавливаем директиву на элемент:

```
< .&__class v-in-view = { &
	threshold: 0.7,
	delay: 2000,
	callback: () => emit('elementInViewport'),
	onEnter: () => emit('elementEnterViewport'),
	onLeave: () => emit('elementLeaveViewport')
} .
```

Или "руками" (не рекомендуется использовать данный метод):

```ts
import { InView } from 'core/component/directives/in-view';

export default class bFullScreenView extends iBlock implements iLockPageScroll {
	@hook('mounted')
	initInView(): void {
		// InView может не иметь adaptee если отсутствует
		// поддержка Mutation Observer и Intersection Observer
		if (!InView) {
			return;
		}

		InView.observer(this.$el, {
			threshold: 0.7,
			delay: 2000,
			callback: () => this.emit('elementInViewport'),
			onEnter: () => this.emit('elementEnterViewport'),
			onLeave: () => this.emit('elementLeaveViewport')
		})
	}
}
```

### Параметры директивы

| Имя | Тип | Базовое | Описание |
| -- | --- | --- | ----------- |
| threshold | `number` | `1` | Число, указывающее, при каком проценте видимости целевого элемента должен сработать `callback`. Например threshold установлено в значение 0.25, в этом случае `callback` функция будет вызываться при появлении в зоне видимости каждый 25% целевого элемента. |
| callback | `Function` | `undefined` | Функция, которая будет вызвана, если элемент преодолел процент видимости заданный в `threshold` и был в области видимости отрезок времени заданный в `delay`. |
| delay | `number` | `0` | Время в мс. которое должен быть элемент в области видимости чтобы была вызвана функция переданная в `callback`. |
| onEnter | `Function` | `undefined` | Функция, которая будет вызвана, если элемент преодолел процент видимости заданный в `threshold`. |
| onLeave | `Function` | `undefined` | Функция, которая будет вызвана, если элемент стал виден в области видимости на меньший процент чем задано в `threshold`. |
| once | `boolean` | `undefined` | \[Модификатор\] Если значение установленно в `true` то после того как `callback` был вызван наблюдение за элементом прекратиться (поведение изменчиво в зависимости от `removeStrategy`). |
| removeStrategy | `'remove' \| 'deactivate'` | `'remove'` | Как должно прекращаться наблюдение за элементом. В случае `remove` после того как `callback` был вызван `in-view` полностью перестанет отслеживать элемент и удалит ссылку на элемент. В случае с `deactivate` директива `in-view` перестанет отслеживать элемент но возобновить отслеживание можно в любой момент времени с помощью метода `InView.activate('groupName')`. |
| group | `string` | `'inView-base'` | К какой группе отнести элемент, после с помощью этой группы можно активировать/деактивировать наблюдение. |
| root | `(() => HTMLElement) \| HTMLElement` | `undefined` | Относительно какого элемента строить карту положений элементов для Mutation Strategy. Для Intersection Observer можно [прочесть здесь](https://w3c.github.io/IntersectionObserver/#dom-intersectionobserver-root) |
| handleTransitionEnd | `boolean` | `undefined` | \[Mutation Observer Strategy\] Если установлено в `true` то на обозреваемый элемент будет установлен обработчик события `transitionend` и в этом обработчике дополнительно будет вызвана проверка положений элементов. |

### Становимся мастерами in-view