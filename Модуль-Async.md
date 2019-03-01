Современные веб-приложения - это большой клубок асинхронных вызовов, например, при изменении свойства компонента отправляется асинхронный запрос на сервер; параллельно компонент отслеживает событие прокрутки экрана и обновляет другие свойства, а также генерирует события, которые в свою очередь слушают другие компоненты и т.д.. А теперь представьте, что пользователь нажимает на ссылку и переходит на другую страницу: т.к. у нас SPA, то браузер не делает реальный переход, а вместо этого кидает сообщение нашему приложению, которое уже начинает загрузку новых модулей, но ему также нужно отменить/остановить все текущие асинхронные действия, иначе это может привести к очень сложно отлаживаемым ошибкам.

Вопрос в том, как именно реализовать "очистку" асинхронных действий. В самом худшем случае мы в ручном режиме контролируем такие действия и самостоятельно чистим их в деструкторе компонента, например,

```ts
import iBlock, { component, field, system } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @field()
  i: number = 0;

  @system()
  intervalID?: number;

  onScroll() {
    console.log('Scroll...');
  }

  mounted() {
    // mounted у компонента может вызваться несколько раз,
    // поэтому на всякий случай чистим предыдущий таймер
    clearInterval(this.intervalID);
    intervalID = setInterval(() => { this.i++; }, 1e3);

    document.removeEventListener('scroll', this.onScroll);
    document.addEventListener('scroll', this.onScroll);
  }

  beforeDestroy() {
    clearInterval(this.intervalID);
    document.removeEventListener('scroll', this.onScroll);
  }
}
```

Как видите, ручной контроль асинхронных событий очень быстро приводит к "захламлению" кода и самое главное - очень легко забыть очистить тот или иной ресурс. Для решения этой проблемы в V4 есть специальный модуль Async, который предоставляет набор методов для полного контроля любых асинхронных действий. И хотя сам модуль никак не связан с компонентами (т.е. его можно использовать и в других местах), но все наследники базового блока iBlock имеют свойство `.async` с экземпляром класса Async.

Давайте перепишем пример выше с использованием Async:

```ts
import iBlock, { component, field, system } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  @field()
  i: number = 0;

  onScroll() {
    console.log('Scroll...');
  }

  mounted() {
    // label гарантирует, что при регистрации интервала с таким же label
    // старый будет автоматически отменен
    this.async.setInterval(() => { this.i++; }, 1e3, {
      label: 'inc i'
    });

    // Аналогичная логика с label, но для события
    this.async.on(document, 'scroll', this.onScroll, {
      label: 'onScroll'
    });
  }
}
```

Как видите использование Async сводится к вызову одной из готовых оберток под нужное действие: `setTimeout`, `setInterval`, `request` и т.д.. Помимо основных параметров специфичных для каждого из методов, любой из Async методов обладает рядом необязательных параметров, которые дают более полный контроль за происходящим.

```ts
{
  label?: string | symbol;
  group?: string;
  join?: boolean | 'replace';
}
```

## label

С параметром `label` мы уже работали в предыдущем примере: он позволяет помечать асинхронное действие (далее поток) специальной меткой и если до момента завершения потока будет попытка установить новый поток с такой же меткой, то старый поток будет уничтожен (для промисов будет сгенерировано исключение). При этом следует отметить, что различные по типу потоки регистрируются в отдельных песочницах, т.е. одинаковая метка в `setTimeout` не может отменить обработчик события. Хорошей практикой считается использование символов для задания меток, т.к. это помогает избежать ситуации, когда мы случайно используем одну метку в дочернем и родительском компоненте для разных по смыслу, но одинаковых по типу потоков. В V4 есть специальной модуль для удобной генерации символов:

```ts
import symbolGenerator from 'core/symbol';
import iBlock, { component, field, system } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

// На всякий случай экспортируем объект символов,
// чтобы иметь возможность использования в дочернем компоненте
// (хотя это нужно крайне редко)
export const
  $$ = symbolGenerator();

@component()
export default class bExample extends iBlock {
  @field()
  i: number = 0;

  onScroll() {
    console.log('Scroll...');
  }

  mounted() {
    this.async.setInterval(() => { this.i++; }, 1e3, {
      // При первом обращении к свойству будет сгенерирован символ,
      // который будет возвращаться для всех последующих обращениях
      label: $$.incI
    });

    this.async.on(document, 'scroll', this.onScroll, {
      label: $$.onScroll
    });
  }
}
```

### Типы потоков

* proxy (метод `proxy`)
* promise (метод `promise`)
* request (метод `request`)
* idleCallback (метод `requestIdleCallback`, `idle`)
* timeout (метод `setTimeout`, `sleep`)
* interval (метод `setInterval`)
* immediate (метод `setImmediate`, `nextTick`)
* worker (метод `worker`)
* eventListener (метод `on`, 'dnd')
* animationFrame (метод `requestAsimationFrame`, `animationFrame`)

## join

Параметр `join` позволяет изменить стратегию работы `label`. По умолчанию старый поток уничтожается, но если задать `join: true`, то старый поток будет сохранен, а новый не будет создан (вместо этого метод вернет ссылку на старый поток). Это особенно полезно при работе с обертками над промисами, т.к. в случае использования меток без `join`, будет генерироваться исключение:

```ts
import symbolGenerator from 'core/symbol';
import iBlock, { component, field, system } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

export const
  $$ = symbolGenerator();

@component()
export default class bExample extends iBlock {
  created() {
    this.async.promise(Promise.resolve(1), {label: $$.promise})
      .catch(() => console.log('Abort!'));

    this.async.promise(Promise.resolve(2), {label: $$.promise})
      .then((r) => console.log(r));

    // Abort!
    // 2
  }
}
```

При использовании с `join: true`:

```ts
import symbolGenerator from 'core/symbol';
import iBlock, { component, field, system } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

export const
  $$ = symbolGenerator();

@component()
export default class bExample extends iBlock {
  created() {
    this.async.promise(Promise.resolve(1), {label: $$.promise})
      .then((r) => console.log(r));

    this.async.promise(Promise.resolve(2), {label: $$.promise, join: true})
      .then((r) => console.log(r));

    // 1
    // 1
  }
}
```

Последнее значение `join: 'replace'` работает только для промисов: предыдущий поток будет уничтожен, но вместо генерации исключения промис начнет ссылаться на новый поток:

```ts
import symbolGenerator from 'core/symbol';
import iBlock, { component, field, system } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

export const
  $$ = symbolGenerator();

@component()
export default class bExample extends iBlock {
  created() {
    this.async.promise(Promise.resolve(1), {label: $$.promise})
      .then((r) => console.log(r));

    this.async.promise(Promise.resolve(2), {label: $$.promise, join: 'replace'})
      .then((r) => console.log(r));

    // 2
    // 2
  }
}
```

## group

Параметр `group` позволяет задать строковую метку для любых потоков (не обязательного одного типа), а затем использовать методы очистки или приостановки по заданной группе. Это удобно для логического связывания потоков, например, логика Drag&Drop навешивает на элемент события: `mousedown`, `mouseup`, `mousemove`, `touchstart`, `touchend`, `touchmove` - их можно объединить в группу, и потом использовать для очистки.

```ts
import iBlock, { component, field, system } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  created() {
    this.async.setTimeout(() => console.log(1), 500, {group: 'foo'});
    this.async.setImmediate(() => console.log(2), {group: 'foo'});
    this.async.clearAll({group: 'foo'});
  }
}
```

### label вместе с group

Когда параметр `label` используется вместе с `group`, то его действие применяется только для потоков одного типа и одной группы.

```ts
import symbolGenerator from 'core/symbol';
import iBlock, { component, field, system } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

export const
  $$ = symbolGenerator();

@component()
export default class bExample extends iBlock {
  created() {
    this.async.promise(Promise.resolve(1), {label: $$.promise, group: '1'})
      .then((r) => console.log(r));

    this.async.promise(Promise.resolve(2), {label: $$.promise, group: '2'})
      .then((r) => console.log(r));

    // 1
    // 2
  }
}
```

## Очистка событий

У каждого метода регистрации потока есть метод для очистки, например, `setTimeout` / `clearTimeout` и т.д.. Также есть универсальный метод `clearAll`, который по умолчанию очищает все зарегистрированные потоки всех типов.

### Очистка по идентификатору

Все методы регистрации возвращают значение, которое можно использовать для точечной очистки, например,

```ts
import iBlock, { component, field, system } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  created() {
    const id1 = this.async.setTimeout(() => console.log(1), 500);
    this.async.clearTimeout(id);

    const id2 = this.async.setImmediate(() => console.log(2));
    this.async.clearAll(id2);
  }
}
```

### Очистка по label

Метку `label` также можно использовать для очистки событий: при этом если использовать `clearAll` и `label`, то удалятся потоки всех типов с заданной меткой. Также можно использовать `group` для сужения поиска.

```ts
import iBlock, { component, field, system } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  created() {
    this.async.setTimeout(() => console.log(1), 500, {label: 'foo'});
    this.async.setImmediate(() => console.log(2), {label: 'foo'});
    this.async.clearAll({label: 'foo'});
  }
}
```

### Очистка по group

По аналогии с `label` группы могут также использоваться для удаления сразу множества потоков. Также при указании группы можно использовать регулярное выражение и удалять сразу несколько групп, подходящих под условие. Также можно использовать `label` для сужения поиска.

```ts
import iBlock, { component, field, system } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  created() {
    this.async.setTimeout(() => console.log(1), 500, {group: 'foo:timer'});
    this.async.setImmediate(() => console.log(2), {group: 'foo:immediate'});
    this.async.clearAll({group: /foo/});
  }
}
```