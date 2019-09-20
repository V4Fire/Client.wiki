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
		// InView может не иметь adaptee если отсутствует поддержка Mutation Observer и Intersection Observer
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

`threshold: CanArray[number]` – Число или массив чисел, указывающий, при каком проценте видимости целевого элемента должен сработать callback. Например, в этом случае callback функция будет вызываться при появлении в зоне видимости каждый 25% целевого элемента:  [0, 0.25, 0.5, 0.75, 1].

`count: () => boolean` – Функция, которая будет вызвана перед `callback` и если функция вернет `false`, `callback` не будет вызван.

`removeStrategy: 'deactivate | 'remove'` –

`polling: boolean` – Если true, то для платформа не поддерживающих Intersection Observer будет использоваться стратегия опроса.

`wait: CanUndef<Function>` –

`delay: number` – Количество времени (мс) которое должен находится элемент в области видимости для вызова функции заданной в параметре `callback`.

`root: HTMLElement | () => HTMLElement` – Элемент который используется в качестве области просмотра для проверки видимости целевого элемента. Должен быть предком целевого элемента. По умолчанию используется область видимости браузера если не определён или имеет значение null.

`trackVisibility: boolean` – Отслеживание реальной видимости элемента, работает только для платформа поддерживающих Intersection Observer v2, узнать больше про trackVisibility можно здесь https://w3c.github.io/IntersectionObserver/v2/#dom-intersectionobserver-trackvisibility

`handleTransitionEnd: boolean` – Если установлено в `true` то для стратегии Mutation на элемент будет установлен обработчик transitionEnd и в этом обработчике будет вызвана
проверка нахождения элемента в области видимости.

`once: boolean` – Если `true`, то после вызова функции `callback` отслеживание положения элемента будет приостановлено.

`group: string` – В какую группу должен попасть отслеживаемый элемент. После вы сможете активировать/деактивировать наблюдение за элементов по этой группе.

`callback: Function` – Функция, которая будет вызвана если элемент находился в области видимости время установлено параметром `delay`.

`onEnter: Function` – Функция, которая будет вызвана при появлении элемента в области видимости.

`onLeave: Function` – Функция, которая будет вызвана при выходе элемента из области видимости.

### Становимся мастерами in-view