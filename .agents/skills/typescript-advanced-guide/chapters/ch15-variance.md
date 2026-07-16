# Chapter 15: 协变与逆变

## Core Idea
函数类型的返回值和参数沿不同方向比较：返回值通常协变，参数在严格函数类型下逆变。理解变型能解释回调为什么接受更宽参数、返回更窄结果。

## Frameworks Introduced
- **生产者—消费者判断**：
  - 只生产 T 的位置倾向协变。
  - 只消费 T 的位置倾向逆变。
  - 同时生产与消费时通常不变。
- **签名逐位比较**：先比较参数方向，再比较返回值方向，不用类继承直觉直接猜结果。

## Key Concepts
- **协变**：子类型关系方向保持不变。
- **逆变**：子类型关系方向反转。
- **双变**：两个方向都允许，安全性更弱。
- **不变**：只有相同类型才兼容。
- **strictFunctionTypes**：对大多数函数参数启用更严格的逆变检查。
- **方法例外**：部分方法签名保留双变行为以兼容常见 API。

## Mental Models
- 回调参数必须能处理调用方可能给出的所有值，因此需要更宽。
- 返回值由实现提供，越具体越安全，因此可以更窄。

## Anti-patterns
- **把参数和返回值都按同方向比较**：会得出错误兼容结论。
- **关闭 strictFunctionTypes 逃避错误**：可能允许只会处理子类型的函数接收父类型值。
- **依赖方法双变设计关键边界**：会降低回调安全性。

## Code Examples
~~~typescript
class Animal {}
class Dog extends Animal { bark() {} }

type AnimalHandler = (value: Animal) => void;
type DogHandler = (value: Dog) => void;

const handleAnimal: AnimalHandler = () => {};
const handleDog: DogHandler = handleAnimal;
~~~
- **What it demonstrates**: 能处理所有 Animal 的函数也能安全用于只会传入 Dog 的位置。

## Reference Tables
| 类型位置 | 常见变型 | 安全直觉 |
|---|---|---|
| 函数返回值 | 协变 | 可返回更具体值 |
| 函数参数 | 逆变 | 必须接受更宽值 |
| 可读容器 | 协变 | 只生产元素 |
| 可写容器 | 可能不变 | 同时读写元素 |

## Worked Example
事件系统声明回调会收到 Animal。只接受 Dog 的处理器并不安全，因为系统也可能传 Cat；接受 Animal 的处理器用于 Dog 事件则安全。参数方向因此与继承关系相反。

## Key Takeaways
1. 用生产者和消费者判断变型方向。
2. 返回值通常协变，参数通常逆变。
3. strictFunctionTypes 能发现不安全回调。
4. 方法与普通函数属性可能具有不同兼容行为。

## Connects To
- **Ch 10–11**：变型建立在结构兼容与层级关系上。
- **Ch 21**：React 回调与组件泛型中的实际应用。

