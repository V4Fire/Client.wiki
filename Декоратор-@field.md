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

Здесь мы объявили свойство `i` со стартовым значением `0` и сделали его наблюдаемым, т. е. если мы скажем начнем раз в некоторое время обновлять это свойство, то и шаблон будет обновляться:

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

Простейший способ добавить значение по умолчанию — это поставить его как значение свойства (пример выше), однако следует помнить, что при таком подходе не примитивные значения (объекты, массивы и т. д.) будут автоматически клонироваться от базового используя функцию `Object.fastClone`. Такое поведение необходимо, чтобы у каждого экземпляра было свое собственное значение свойства, а иначе бы они бы все ссылались на один и тот же объект. Иногда создаваемый объект достаточно сложен для простого клонирования или необходимо выполнить некоторую дополнительную логику при создании свойства, поэтому есть другой способ задания стартового значения: можно передать функция внутрь декоратора, которая возвращает значение (это значение уже не клонируется).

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

Т.к. вторым входным параметром функция `init` принимает ссылку на объект данных, то мы можем генерировать значения свойств от других свойств, однако если мы просто напишем как-то так:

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

Теперь все будет работать как надо. Следует заметить, что в `after` указываются только имена других `@field` свойств, т. е. указать `@prop` или `@system` нельзя, но это не проблема, т. к. к моменту инициализации `@field` свойств остальные свойства уже будут готовы.

### atom свойства

Есть такие свойства, которые являются обязательными для большинства других свойств. Писать в каждом месте `after` было бы очень утомительно, тем более, что таких свойств может быть много. Поэтому есть другой способ: нужно пометить такое свойство параметром `atom` и оно будет всегда гарантированно инициализироваться до не атомов, например,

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
  b!: number;
}
```

Атом может также использовать `after`, однако в качестве зависимостей могут использоваться только другие атомы (т.к. иначе получается dead-lock).

## Цикл инициализации и асинхронные операции

Все свойства компонента инициализируются синхронно, т. е. нельзя, скажем, вернуть из `init` функции Promise и ожидать, что компонент не будет инициализирован до тех пор, пока он не зарезолвится. Такое бы поведение могло бы иметь катастрофические последствия для производительности. Однако, технически функция инициализации может вернуть как Promise, так и ничего не возвращать, а потом модифицировать себя. Пока данные грузятся компонент может показывать индикатор загрузки или еще как-то обыгрывать эту ситуацию. Такой подход вполне может считаться идиоматическим, т. к. нет непредсказуемых последствий, например, примерно так и реализовано свойство `db` у наследников `iData`. Однако, следует заметить, что все асинхронные «перестановки» свойства должны быть записаны с помощью метода `setField` или напрямую в экземпляр (первый параметр функции `init`).

```ts
import iBlock, { component, field } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @field((o) => {
    // Регистрируем таймер через специальное прокси,
    // чтобы он автоматически очистился при смерти компонента
    o.async.setTimeout(() => o.a = 1, 100);
  })
  
  a!: number;
}
```

## Наблюдение за свойством

Декоратор `@field` позволяет добавлять обработчики на изменение свойства с помощью параметра `watch`. Параметр может принимать названия метода, который вызовется при изменении свойства (также можно указать массив названий).
При вызове методы получат 2 аргумента: новое и старое значение свойства.

```ts
import iBlock, { component, field } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @field({watch: 'onAChange'})
  a: number = 1;

  onAChange(value: number, oldValue: number) {
    console.log(value, oldValue);
  }
}
```

Также, возможно сразу добавить функцию или массив функций, как обработчики изменения свойства. В отличии от вызова метода такая функция получит первым параметром ссылку на экземпляр класса, а 2-м и 3-м новое и старое значение соответственно.

```ts
import iBlock, { component, field } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @field({watch: (o, value, oldValue) => console.log(value, oldValue)})
  a: number = 1;
}
```

Следует заметить, что в «чистом» Vue если наблюдаемое поле является «сложным», например массив или объект, то функция наблюдения получит одинаковые значения первого и второго параметра:

```ts
import iBlock, { component, field } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @field()
  a: number[] = [];

  created() {
    this.$watch('a', (newValue, oldValue) => {
      console.log(newValue === oldValue); // true
    });

    this.a.push(1);
  }
}
```

Это происходит потому, что исходный объект не изменился, а изменилось его содержимое, т. е. ссылки на исходный объект совпадают. Для решения это проблемы рекомендуют использовать immutable структуры данных и библиотеки для работы с ними (например, [Immutable.js](https://immutable-js.github.io/immutable-js/)). Однако, когда мы создаем наблюдения за объектом через публичные методы V4 (декораторы `@watch`, `@field` и т. д., а также метод `.watch`), то V4 автоматически создаст для нас копию объекта и передаст функции обработчику уже разные ссылки:

```ts
import iBlock, { component, field } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @field()
  a: number[] = [];

  created() {
    this.watch('a', (newValue, oldValue) => {
      console.log(newValue === oldValue); // false
    });

    this.a.push(1);
  }
}
```

Следует заметить, что V4 сделает копирование только при необходимости: 

* Только для массивов и объектов;
* Если параметр явно указан в функции обработчике:

```ts
import iBlock, { component, field } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @field()
  a: number[] = [];

  created() {
    this.watch('a', fucntion (newValue) {
      console.log(newValue === arguments[1]); // true
    });

    this.a.push(1);
  }
}
```

* Тип копирования (глубокое или нет) зависит от параметра `deep` метода наблюдения;
* Копирование делается один раз для всех обработчиков.

Параметры наблюдения можно настраивать передав объект как значение параметра `watch` (массив объектов также поддерживается):

```ts
{
  // Название вызываемого метода или функция
  fn: string | ((ctx: this, value: unknown, oldValue: unknown) => void);

  // Если true, то обработчик будет также вызван при первичной инициализации свойства
  immediate?: boolean;

  // Если true, то наблюдение будет также идти за внутренней структурой объекта
  deep?: boolean;

  // Если false, то функции обработчику не будут передаваться аргументы
  provideArgs?: boolean;

  // Если true, то событие или изменение свойства будет обработано только один раз
  single?: boolean;

  // Параметры Async
  group?: string;
  label?: string | symbol;
  join: boolean | 'replace';
}
```

```ts
import iBlock, { component, field } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @field({watch: {
    immediate: true, 
    field: (o, value, oldValue) => console.log(value, oldValue)
  }})

  a: number = 1;
}
```