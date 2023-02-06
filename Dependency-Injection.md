### Intro
Angular 14 introduced a new function called [[inject|https://angular.io/api/core/inject]] as an alternative way of DI.  
Going forward you should use this function and the patterns described in the examples below instead of declaring dependencies in the constructor's parameters.

### Examples
#### Basic usage
:white_check_mark: Do:
```ts
class MyComponent {
  readonly service = inject(Service);
}
```

:x: Don't:
```ts
class MyComponent {
  constructor(readonly service: Service) { }
}
```

#### Better typings for InjectionToken
:white_check_mark: Do:
```ts
const MY_TOKEN = new InjectionToken<string>('token');

class MyComponent {
  readonly value = inject(MY_TOKEN); // Type of `string` is inferred
}
```

:x: Don't:
```ts
const MY_TOKEN = new InjectionToken<string>('token');

class MyComponent {
  constructor(
    @Inject(MY_TOKEN) readonly value: number // Whoops! Wrong type not caught
  ) { }
}
```

:white_check_mark: Do:
```ts
class MyComponent {
  readonly optionalService = inject(Service, { optional: true }); // Type is `Service | null`
}
```

:x: Don't:
```ts
class MyComponent {
  constructor(
    @Optional() readonly optionalService: Service // Whoops! Maybe null if not found
  ) { }
}
```

