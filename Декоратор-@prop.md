Декоратор `@prop` используется для декларации входных параметров компонента. Мы уже коротко рассматривали их в главе про [базовое создания компонента](https://github.com/V4Fire/Client/wiki/%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B5-%D1%81%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BA%D0%BE%D0%BC%D0%BF%D0%BE%D0%BD%D0%B5%D0%BD%D1%82%D0%B0).

На входные параметры накладываются ограничения установленные в Vue:

* Параметр должен иметь явно декларируемый тип данных;
* Параметр может иметь значение по умолчанию;
* Параметр не может быть изменен внутри компонента.

## Тип данных

Тип данных может быть задан как аргумент декоратора: для этого нужно передать конструктор типа или, если типов может быть несколько, то массив конструкторов. Также можно передать значение типа в параметр `type` объекта настроек декоратора, например,

```ts
import iBlock, { component, prop } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @prop(Number)
  a?: number;

  @prop([String, Array])
  b?: string | string[];

  @prop({type: Date})
  с?: Date;
}
```

## Значение по умолчанию

Значения по умолчанию задаются по аналогии с [`@field` полями](https://github.com/V4Fire/Client/wiki/%D0%94%D0%B5%D0%BA%D0%BE%D1%80%D0%B0%D1%82%D0%BE%D1%80-@field#%D0%97%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D0%BE-%D1%83%D0%BC%D0%BE%D0%BB%D1%87%D0%B0%D0%BD%D0%B8%D1%8E), однако вместо параметра `init`, который задает функцию инициализатор, в декоратор нужно передавать свойство `default`. Это свойство может быть функцией, и тут возможно 2 поведения:

* Если тип параметра может быть `Function`, то функция из `default` установится как значение;
* В остальных случаях функция будет вызвана (функция не принимает никаких параметров), а ее результат установлен как значение.

Если у входного параметра нет значения по умолчанию, то он считается обязательным, но это поведение можно отключить передав параметр `required: false`.

```ts
import iBlock, { component, prop } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @prop(Number)
  a!: number = 1;

  @prop({
    type: [String, Array], 
    default: () => Math.random().toString()
  })

  b!: string | string[];

  @prop({
    type: Function,
    default: (v) => Math.round(v)
  })

  с!: Function;

  @prop({type: Date, required: false})
  d?: Date;
}
```

## Наблюдение за свойством

Декоратор `@prop` может принимать параметр `watch`, по [аналогии с `@field`](https://github.com/V4Fire/Client/wiki/%D0%94%D0%B5%D0%BA%D0%BE%D1%80%D0%B0%D1%82%D0%BE%D1%80-@field#%D0%9D%D0%B0%D0%B1%D0%BB%D1%8E%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B7%D0%B0-%D1%81%D0%B2%D0%BE%D0%B9%D1%81%D1%82%D0%B2%D0%BE%D0%BC).

## Соглашения об именовании и линковка

Как у же говорилось ранее, входные параметры компонента не могут быть изменены изнутри компонента. Однако, очень часто существует потребность в нарушении этого правила, например, у нас есть компонент поля ввода `b-input`, который может принимать некоторое начальное значение, но в процессе работы может изменить его (пользователь ввел новый текст). Технически реализовать такое можно с помощью 2-х параметров: входного `initialValue` и внутреннего `value`, который получает свое начальное значение от `initialValue`. Далее мы устанавливаем наблюдение за входным параметром, т.к. логично, что если значение компонента меняется "снаружи", то должно обновиться и внутренне значение.

Один из способов реализации описанного выше заключается в использовании метода `watch` и функции инициализатора для наблюдаемого поля, например,

```ts
import iBlock, { component, prop, field } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bInput extends iBlock {
  @prop(String)
  initialValue: string = '';

  @prop({
    type: String,
    init: (o) => {
      o.watch('initialValue', (v) => o.value = v);
      return o.initialValue;
    }
  })

  value!: string;
}
```

Данный код работает, однако, у него есть ряд недостатков:

1. Если бы к значению `initialValue` нужно было бы применить некоторую логику (например конвертацию типов или нормализацию), то пришлось бы дублировать ее сразу в 2-х местах или выносить в функцию;

```ts
import iBlock, { component, prop, field } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bInput extends iBlock {
  @prop(String)
  initialValue: string = '';

  @prop({
    type: Date,
    init: (o) => {
      o.watch('initialValue', (v) => o.value = Date.parse(v));
      return Date.parse(o.initialValue);
    }
  })

  value!: Date;
}
```

2. Приходится явно указывать установку поля (`(v) => o.value = v`) при задании функции наблюдения;
3. Избыточность при вызове компонента: снаружи мы передаем `initialValue`, а внутри используем `value`.

Для решения этих проблем в V4 есть специальный метод `link`, который, по сути, делает описанный выше механизм, но прячет его "под капот". Давайте перепишем наш пример с использованием `link`.

```ts
import iBlock, { component, prop, field } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bInput extends iBlock {
  @prop(String)
  initialValue: string = '';

  @prop({
    type: Date,
    init: (o) => o.link('initialValue', (v) => Date.parse(v))
  })

  value!: Date;
}
```

Как видите, метод принимает первым параметром строку с наблюдаемым свойством (можно указывать сложный путь `foo.bar.bla`), а вторым функцию конвертор. При этом сам метод возвращает стартовое значение наблюдаемого свойства.

Итак, проблемы 1 и 2 решены, но как быть третье проблемой? У нас до сих пор 2 свойства и они имеют разные названия, о которых нам нужно помнить. Однако, в V4 есть простое соглашение: если название входного параметра конфликтует с названием поля или геттера, который от него зависит, то к названию входного параметра добавляется `Prop`, т.е. в нашем случае будет `valueProp`.