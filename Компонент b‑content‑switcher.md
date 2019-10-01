Компонент **b-content-switcher** реализует переключение между 2 элементами, он имеет 2 [слота](https://ru.vuejs.org/v2/guide/components-slots.html) `placeholder` и `content`, все, что вы поместите в слот `placeholder`, будет отображаться до тех пор, пока указанные как параметры стратегии не будут возвращать `true`, подробнее о этих стратегиях расскзывается ниже. Компонент может понадобиться вам когда необходимо показывать какую-то заглушку до тех пор, пока загружаются данные внутри блока `content`.

### Стратегия mutation

Стратегия `mutation` будет смотреть за мутациями DOM дерева внутри элемента слота `content` с аттрибутом `b-switcher-content` и когда внутри элемента с аттрибутом `b-switcher-content` будет хотя бы один дочерний
элемент – стратегия вернет `true` и сможет спрятать placholder.

Использовать эту стратегию стоит когда компонент мутирует DOM в обход `Vue`. Ниже пример:

```
< b-switcher &
	:resolve = ['mutation'] |
	:animation = 'fade'
.
	< template #placeholder
		+= self.getTpl('b-skeleton/')('row')
			*
				+= self.getTpl('b-skeleton/')('rect', {animation: 'm'})

	< template #content = o
		< .&__test -switcher-content | ref = target
```

```ts
@component()
class AwesomeClass extends iBlock {
	@hook('mounted')
	@wait('ready')
	async updateTarget(): CanPromise<void> {
		await this.async.sleep(1200);

		const {target} = this.$refs,
			t = document.createElement('img');

		t.src = 'https://fakeimg.pl/200x200';
		t.onload = () => target.appendChild(t);
	}
}
```
В этом случае `placeholder` будет спрятан после того как будет загружена и вставлена в DOM картинка.

[[/images/components/b-content-switcher/mutation.gif]]

### Стратегия ready

В этой стратегии для скрытия `placeholder` необходимо чтобы все компоненты внутри блока `data-switcher-content` перешли в [статус `ready`](https://github.com/V4Fire/Client/wiki/%D0%96%D0%B8%D0%B7%D0%BD%D0%B5%D0%BD%D0%BD%D1%8B%D0%B9-%D1%86%D0%B8%D0%BA%D0%BB-%D0%BA%D0%BE%D0%BC%D0%BF%D0%BE%D0%BD%D0%B5%D0%BD%D1%82%D0%B0.-%D0%94%D0%B5%D0%BA%D0%BE%D1%80%D0%B0%D1%82%D0%BE%D1%80%D1%8B-@hook-%D0%B8-@wait#%D0%A1%D1%82%D0%B0%D1%82%D1%83%D1%81-%D0%BA%D0%BE%D0%BC%D0%BF%D0%BE%D0%BD%D0%B5%D0%BD%D1%82%D0%B0)

### Стратегия semaphore

В этой стратегии для скрытия `placeholder` необходимо чтобы все значения переданные в `semaphoreKeys` имели значение `true`, для того, чтобы переключить значения, необходимо использовать специальный метод `setSemaphoreKeyState`.

### Переключение вручную

У `b-content-switcher` присутствует возможность переключать отображение вручную, используя публичные методы `hidePlaceholder`, `showPlaceholder`.

[[/images/components/b-content-switcher/manual.gif]]

### Параметры компонента

| Имя | Тип | Базовое | Описание |
| -- | --- | --- | ----------- |
| `resolve` | `Array<'semaphore' \| 'mutation' \| 'components'>` | `undefined` | Массив стратегий которые решают может ли скрыться `placeholder` и показаться `content`. |
| `resolveStrategy` | `'every' \| 'some'` | `every` | Если установлено в `every`, контент будет показать тогда, когда все стратегии переданные в `resolve` будут возвращать `true`. Если установлено в `some` контент отобразиться тогда, когда Хотя бы одна из стратегий будут возвращать `true`. |
| `resolveOnce` | `boolean` | `false` | Если установлено в `true` то `placeholder` может быть показан опять если стратегия вернула `false`. |
| `semaphoreKeys` | `Dictionary<unknown>` | `undefined` | Ключи, которые должны возвращать `true,` для стратегии `semaphore`. |
| `animation` | `'none' \| 'fade'` | `none` | Анимация переключения состояния отображения. |

### Публичное АПИ

| Метод | Описание |
| ---- | ---- |
| `setSemaphoreKeyState(prop: string \| number \| symbol, value: boolean): boolean` | Устанавливает готовность переданного ключа. |
| `showPlaceholder(): boolean` | Прячет `content`, отображает `placeholder`, игнорируя состояние готовности стратегий. |
| `hidePlaceholder(): boolean` | Прячет `placeholder`, отображает `content`, игнорируя состояние готовности стратегий. |

| Свойство | Описание |
| ---- | ---- |
| `get contentLength(): number` | Количество DOM узлов внутри `content`. |
| `get content(): CanPromise<HTMLElement>` | Ссылка на DOM узел который содержит контент. |

### События компонента

| Событие | Описание |
| ---- | ---- |
| `change(isHidden: boolean)` | Изменение состояния готовности стратегий. |
| `contentMutation()` | Изменение контента внутри блока с контентом. |