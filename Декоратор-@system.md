Декоратор `@system` позволяет создавать свойства компонента, изменение которых не приводит к обновлению шаблона.
По своему API декоратор полностью идентичен [`@field`](https://github.com/V4Fire/Client/wiki/%D0%94%D0%B5%D0%BA%D0%BE%D1%80%D0%B0%D1%82%D0%BE%D1%80-@field). Однако, системные свойства инициализируются до входных параметров или `@field` свойств, поэтому при инициализации мы не можем ссылаться на их значения, но мы можем использовать [`sync.link`](https://github.com/V4Fire/Client/wiki/%D0%94%D0%B5%D0%BA%D0%BE%D1%80%D0%B0%D1%82%D0%BE%D1%80-@prop#%D0%A1%D0%BE%D0%B3%D0%BB%D0%B0%D1%88%D0%B5%D0%BD%D0%B8%D1%8F-%D0%BE%D0%B1-%D0%B8%D0%BC%D0%B5%D0%BD%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B8-%D0%B8-%D0%BB%D0%B8%D0%BD%D0%BA%D0%BE%D0%B2%D0%BA%D0%B0) для связи свойств или хук `beforeDataCreate`.

```ts
import iBlock, { component, prop, system, hook } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bInput extends iBlock {
  @prop(String)
  valueProp: string = '';

  @system({
    type: String,
    init: (o) => o.sync.link()
  })

  value!: string;
}
```

## Наблюдение за изменениями

Несмотря на то, что изменение `@system` поля не приводит к перерендеру шаблона, у нас по прежнему может быть необходимость следить за изменениями этого поля из кода компонента. Сделать это можно с помощью тех же декораторов `@watch`, `@field` и т. д. Однако, в таком случае наблюдение будет только за самим значением, а не его структурой, например, добавление нового элемента в массив не вызовет обработчик, поэтому нужно всегда изменять исходную ссылку:

```ts
import iBlock, { component, system } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @system({watch: 'onAChange'})
  a: number[] = [];

  onAChange(value: number, oldValue: number) {
    console.log(value, oldValue);
  }

  mounted() {
    // Так обработчик не вызовется
    this.a.push(1);

    // А вот так вызовется
    this.a = this.a.concat(1);
  }
}
```