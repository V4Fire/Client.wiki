Директива `v-attrs` позволяет отобразить объект на входные параметры тега или компонента. При этом директива поддерживает как атрибуты, так и события с директивами (в отличии от стандартных `v-on` и `v-bind`). Также разрешается использовать модификаторы в событиях (кроме клавишных `key`, `left`, `right`, `middle`) и директивах.

```ts
import iBlock, { component } from 'super/i-block/i-block';
export * from 'super/i-block/i-block';

@component()
export default class bExample extends iBlock {
  get attrs() {
    return {
      'data-value': 'bla',
      '@click.prevent': () => console.log('click'),
      'v-show': true
    };
  }
}
```

```
- namespace [%fileName%]

- include 'super/i-block'|b as placeholder

- template index() extends ['i-block'].index
  - block body
    < .&__bla :v-attrs = attrs
```

Обратите внимание, что директиву следует использовать как `:v-attrs`, а не `v-attrs`.

В случае конфликтов между явно заданным параметром и значением из `v-attrs` отдается предпочтение явно заданному параметру.