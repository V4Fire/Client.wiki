Компонент **b-content-switcher** реализует переключение между 2 элементами, он имеет 2 [слота](https://ru.vuejs.org/v2/guide/components-slots.html) `placeholder` и `content`, все, что вы поместите в слот `placeholder`, будет отображаться до тех пор, пока указанные как параметры стратегии не будут возвращать `true`, подробнее о этих стратегиях расскзывается ниже. Компонент может понадобиться вам когда необходимо показывать какую-то заглушку до тех пор, пока загружаются данные внутри блока `content`.

### Стратегия mutation

Стратегия `mutation` будет смотреть за мутациями DOM дерева внутри элемента слота `content` с аттрибутом `b-switcher-content` и когда внутри элемента с аттрибутом `b-switcher-content` будет хотя бы один дочерний
элемент – стратегия вернет `true` и сможет спрятать placholder.

Использовать эту стратегию стоит когда компонент мутирует DOM в обход `Vue`. Ниже пример:

```
- namespace [%fileName%]

- include 'super/i-data'|b as placeholder
- include 'base/b-skeleton/b-skeleton.ss'|b

- template index() extends ['i-data'].index

	- block body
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

### Стратегия semaphore

### Переключение вручную

У `b-content-switcher` присутствует возможность переключать отображение вручную, используя публичные методы `hidePlaceholder`, `showPlaceholder`.

[[/images/components/b-content-switcher/manual.gif]]

### Используем b-switcher