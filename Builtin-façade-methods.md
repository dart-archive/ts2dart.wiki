`ts2dart` supports automatically translating "façade" methods, i.e. translating certain methods of well known types from JavaScript/TypeScript into their Dart equivalents. This mode is configurable and enabled using the option `translateBuiltins`.

Support is experimental - expect bugs.

You can find the supported, builtin façade methods [in facade_converter.ts](lib/facade_converter.ts#L88).

Currently supported:
* [x] `Array.push` ==> `List.add`
* [x] `Array.map` ==> `List.map(...).toList()`
* [x] `Array.concat` ==> `new List.from(...)..addAll(...)`
* [x] `Array.isArray` ==> `... is List`
* [x] `Map.get` ==> `...[...]`
* [x] `Map.set` ==> `...[...] = ...`
* `CONST_EXPR`, `forwardRef` as we had before, but with more precision.

Meaning you should be able to just write:

```ts
var xs: string[] = [];
xs.push('12');
var sum = 0;
xs.map((x) => parseInt(x)).forEach((x) => sum += x);
```

And for Maps:

```ts
var m = new Map<string, number>();
m.set('answer', 42);
console.log(m.get('answer'));
```