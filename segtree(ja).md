## constructor

$S$ のみジェネリクス型とし、それ以外は`constructor`に渡してください。

### 例
C++
```cpp
segtree<int, op, e> seg(a);
```
TypeScript
```ts
const seg = new Segtree<number>(op, e, a);
```