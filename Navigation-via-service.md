To navigate from one route to other from a component:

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
    this.router.navigateTo('/your-route');
  }
}
```
