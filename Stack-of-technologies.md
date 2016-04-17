# ES6 (ES2015) with some TypeScript features over Babel

## Decorators/annotations

* Class decorators
```js
@Component({ selector: 'hello' })
class HelloComponent {}
```

* Class property decorators with initializers
```js
@Component({ /* ... */ })
class HelloComponent {
  @Output() foo = new EventEmitter();`
}
```

* Class property decorators with no initializer
```js
@Component({ /* ... */ })
class HelloComponent {
  @Input() bar;
}
```

## Flow types

* Type annotations for constructor parameters
```js
class Hello {
  constructor(foo: Foo, bar: Bar) {
    this.foo = foo;
    this.bar = bar;
  }
}
```
**Notice:** Generic types are ignored as same as in TypeScript e.g. QueryList<RouterLink> is treated as QueryList

## Class fields & static properties

* Class instance fields
```js
class MyClass {
  myProp = 42;

  constructor() {
    console.log(this.myProp); // Prints '42'
  }
}
```

* Class static properties
```js
class MyClass {
  static myStaticProp = 42;

  constructor() {
    console.log(MyClass.myStaticProp); // Prints '42'
  }
}
```

# Angular2
# Webpack
# Karma with PhantomJS and Jasmine