## Component instance API

### Properties
- `$parent:  Component | null`
<br>Parent component of the component child. If instance is the root component this property is `null`.

- `$parentEl: HTMLElement | DocumentFragment`
<br>Parent element of the component.

- `$siblingEl: HTMLElement | null`
<br>Sibling element of the component.

- `$refs: { [refName: string]: HTMLElement | HTMLElement[] }` - **read only**
<br> Property that contains the reference elements declared in the component template. If the reference is declared inside a loop, the property will be an array of elements.

- `$slots: ObjectLike<DocumentFragment>` - **read only**
<br> Property that contains the slots declared in the component template.

- `$filters: { [filterName: string]: (...args: any[]) => any }` - **read only**
<br> Property that contains the filters declared in the component options.

- `$options: ComponentOptions` - **read only**
<br> Property that contains the component options.

- `$children: Component[]` - **read only**
<br> Property that contains the component instances declared in the component template.

- `$directives: { [directiveName: string]: DirectiveDefinition }` - **read only**
<br> Property that contains the directives declared in the component options.


### Methods

- `$get<T>(path: string): T`
- `$set<T>(keyPath:  string, value: T): void`
- `$create(): void`
- `$mount(parent: string | Element, sibling?: string | boolean | Element): void`
- `$unmount(): void`
- `$update(): void`
- `$destroy(): void`
- `$on(event: string, handler: (data?: any) => void): { $off(): void }`
- `$once(event: string, handler: (data?: any) => void): void`
- `$fire(event: string, data?: any): void`
- `$notify(key: string): void`
- `$observe(key: string | string[], handler: () => void): { $unobserve(): void }`
- `$watch(key: string, handler: (oldValue?: any, newValue?: any) => void): { $unwatch(): void }`