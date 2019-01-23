Помимо входных параметров у компонента могут быть и свои собственные свойства. Можно принципиально разделить такие свойства на 2 группы: наблюдаемые (изменение которых вызывает перерисовку шаблона) и нет. Чтобы объявить наблюдаемое свойство достаточно написать просто свойство класса и добавить ему специальный декоратор `@field`, например,

```ts
import iBlock, { component, field } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @field()
  i: number = 0;
}
```

В этом примере мы объявили свойство `i` со стартовым значением `0` и сделали его наблюдаемым, т.е. если мы скажем начнем раз в некоторое время обновлять это свойство, то и шаблон будет обновляться:

```ts
import iBlock, { component, field } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @field()
  i: number = 0;

  mounted() {
    setInterval(() => { this.i++; }, 1e3);
  }
}
```

```
- namespace [%fileName%]

- include 'super/i-block'|b as placeholder

- template index() extends ['i-block'].index
  - block body
    < .&__result
      {{ i }}
```