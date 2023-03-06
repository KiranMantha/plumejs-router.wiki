There may be usecases where devs need to pass complex objects without using route params. This provision is added in new router package. to pass and read state:

```typescript
import { Component } from '@plumejs/core';
import { Router } from '@plumejs/router';

@Component({
  selector: 'your-selector',
  deps: [Router]
})
class YourClass {
  constructor(private router: Router) {}

  onclick() {
    this.router.navigateTo('/your-route', { <some-complex-object> });
  }
}

//in other route component
@Component({
  selector: 'other-comp',
  deps: [Router]
})
class OtherComponent{
  constructor(private router: Router) {}

  mount() {
    const currentRoute = this.router.getCurrentRoute();
    const state = currentRoute.state; // returns empty obj by default.
  }
}
```
