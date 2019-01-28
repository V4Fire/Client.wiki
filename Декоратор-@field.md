Помимо входных параметров у компонента могут быть и свои собственные свойства. Можно принципиально разделить такие свойства на 2 группы: наблюдаемые (изменение которых вызывает перерисовку шаблона) и нет. Чтобы объявить наблюдаемое свойство достаточно просто написать свойство класса и добавить ему специальный декоратор `@field`, например,

```ts
import iBlock, { component, field } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @field()
  i: number = 0;
}
```

Здесь мы объявили свойство `i` со стартовым значением `0` и сделали его наблюдаемым, т.е. если мы скажем начнем раз в некоторое время обновлять это свойство, то и шаблон будет обновляться:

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

## Значение по умолчанию

Простейший способ добавить значение по умолчанию - это поставить его как значение свойства (пример выше), однако следует помнить, что при таком подходе не примитивные значения (объекты, массивы и т.д.) будут автоматически клонироваться от базового используя функцию `Object.fastClone`. Такое поведение необходимо, чтобы у каждого экземпляра было свое собственное значение свойства, а иначе бы они бы все ссылались на один и тот же объект. Иногда создаваемый объект достаточно сложен, для простого клонирования или необходимо выполнить некоторую дополнительную логику при создании свойства, поэтому есть другой способ задания стартового значения: можно передать функция внутрь декоратора, которая возвращает значение (это значение уже не клонируется).

Сигнатура этой функции такая:

```ts
(ctx: T, data: Dictionary): unknown
```

Где:

1. **ctx** - ссылка на сам экземпляр блока;

2. **data** - ссылка на таблицу с другими `@field` свойствами.

Функцию можно передать в декоратор как напрямую, так и как свойство `init`.

```ts
import iBlock, { component, field } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @field(() => Math.random())
  a!: number;

  @field({init: () => Math.random()})
  b!: number;
}
```

## Порядок инициализации свойств

Т.к. вторым входным параметром функция `init` принимает ссылку на объект данных, то мы можем генерировать значения свойств от других свойств, однако если мы просто напишем как то так:

```ts
import iBlock, { component, field } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @field()
  a: number = 1;

  @field({init: (o, d) => d.a + 1})
  b!: number;
}
```

То нет никакой гарантии, что данный код сработает как надо. Дело в том, что значения свойств могут инициализировать в случайном для пользователя порядке и может выйти так, что нужное нам свойство еще не готово. Чтобы решить эту проблему, мы должны явно декларировать зависимости: необходимо передать в декоратор `@field` параметр `after`, который может быть названием ожидаемого свойства или массивом имен.

```ts
import iBlock, { component, field } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @field()
  a: number = 1;

  @field({
    after: 'a',
    init: (o, d) => d.a + 1
  })

  b!: number;
}
```

Теперь все будет работать как надо. Следует заметить, что в `after` указываются только имена других `@field` свойств, т.е. указать `@prop` или `@system` нельзя, но это не проблема, т.к. к моменту инициализации `@field` свойств остальные свойства уже будут готовы.

### atom свойства

Есть такие свойства, которые гарантированно не имеют зависимостей от других, но сами являются обязательными для большинства. Писать в каждом месте `after` было бы очень утомительно, тем более, что таких свойств может быть много. Поэтому есть другой способ: нужно пометить свойство параметром `atom` и оно будут всегда гарантированно инициализироваться до не атомов, например:

```ts
import iBlock, { component, field } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @field({atom: true})
  basis: number = 2;

  @field((o, d) => d.basis * 2)
  a!: number;

  @field((o, d) => d.basis * 4)
  a!: number;
}
```