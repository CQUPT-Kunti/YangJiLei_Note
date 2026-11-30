# ALL 设计模式（速查 + 复习卡）

> **用法**：先看第 0 章的表定位模式，再看第 2 章的复习卡回忆"意图 + 结构 + 代码骨架 + 坑"；需要展开时跳到分类笔记：
> [[创建型模式]] · [[结构型模式]] · [[行为型模式]]

---

## 0. 一张表记住 23 个模式

| # | 模式 | 分类 | 一句话 | 关键词 |
| ---- | ---- | ---- | ---- | ---- |
| 1 | 单例 Singleton | 创建型 | 全局只有一个实例，并提供统一访问点 | 私有构造 / 静态实例 |
| 2 | 工厂方法 Factory Method | 创建型 | 父类定义创建接口，子类决定造哪个产品 | 一个产品 / 延迟到子类 |
| 3 | 抽象工厂 Abstract Factory | 创建型 | 一个工厂造一整**套**配套产品 | 产品族 / 成套替换 |
| 4 | 建造者 Builder | 创建型 | 分步组装复杂对象，构建与表示分离 | 链式调用 / 多可选参数 |
| 5 | 原型 Prototype | 创建型 | 克隆已有对象得到新对象 | clone / 深拷贝 |
| 6 | 适配器 Adapter | 结构型 | 转换接口，让不兼容的两方合作 | 已有类 / 接口不兼容 |
| 7 | 桥接 Bridge | 结构型 | 两个独立变化的维度用组合拆开 | 抽象与实现分离 |
| 8 | 组合 Composite | 结构型 | 单个对象与容器对象统一对待 | 树形 / 递归 |
| 9 | 装饰器 Decorator | 结构型 | 包一层加功能，可层层叠加 | 同接口 / 动态增强 |
| 10 | 外观 Facade | 结构型 | 把多个子系统的复杂调用收成一个入口 | 简化调用 |
| 11 | 享元 Flyweight | 结构型 | 共享不可变的内在状态，外部状态外传 | 对象池 / 大量相似对象 |
| 12 | 代理 Proxy | 结构型 | 用替身控制对真实对象的访问 | 懒加载 / 权限 / 远程 |
| 13 | 责任链 Chain of Responsibility | 行为型 | 请求沿链传递，谁处理谁停 | 多级审批 / 中间件 |
| 14 | 命令 Command | 行为型 | 把"请求"封装成对象，可排队/撤销/记录 | 撤销 / 队列 / 事务 |
| 15 | 解释器 Interpreter | 行为型 | 用类表示文法规则，递归解释句子 | DSL / 表达式树 |
| 16 | 迭代器 Iterator | 行为型 | 统一方式遍历，不暴露内部结构 | begin/end / 泛型 |
| 17 | 中介者 Mediator | 行为型 | 对象之间不直接通信，统一走中介 | 星型拓扑 / 解耦 N×N |
| 18 | 备忘录 Memento | 行为型 | 保存/恢复对象状态，不破坏封装 | 撤销 / 快照 |
| 19 | 观察者 Observer | 行为型 | 状态变化自动通知所有依赖者 | 发布订阅 / 回调表 |
| 20 | 状态 State | 行为型 | 状态决定行为，用类替换 if-else | 状态机 / 转移 |
| 21 | 策略 Strategy | 行为型 | 算法族可互换，运行期选择 | 支付方式 / 排序策略 |
| 22 | 模板方法 Template Method | 行为型 | 父类定流程骨架，子类填步骤 | 钩子函数 / 固定流程 |
| 23 | 访问者 Visitor | 行为型 | 结构稳定、操作多变时把操作外置 | 双重分派 / 加操作不改类 |

> 补充：**简单工厂**不是 GoF 23 之一，但工程里最常用——一个函数按参数 new 不同子类。

---

## 1. 怎么选（30 秒判断）

```text
要解决的问题是什么？
├─ 对象创建太乱 / 想解耦 new
│   ├─ 只造一种产品，且未来可能加子类 ────────→ 工厂方法
│   ├─ 造一整套配套产品，要成套替换 ──────────→ 抽象工厂
│   ├─ 参数太多、可选、要分步组装 ────────────→ 建造者
│   ├─ 创建成本高 / 想复制已有对象 ───────────→ 原型
│   └─ 全局只能有一个 ────────────────────────→ 单例
├─ 类与类之间"接不上"或"结构太乱"
│   ├─ 接口不兼容、老代码不能改 ──────────────→ 适配器
│   ├─ 两个维度都在变，子类爆炸 ──────────────→ 桥接
│   ├─ 树形结构，整体与部分一致对待 ──────────→ 组合
│   ├─ 要动态加功能、不能改原类 ──────────────→ 装饰器
│   ├─ 子系统太多、调用太啰嗦 ────────────────→ 外观
│   ├─ 海量相似对象占内存 ────────────────────→ 享元
│   └─ 要控制访问（懒加载/权限/远程/缓存）────→ 代理
└─ 对象之间"怎么交互"
    ├─ 多个处理者依次尝试 ────────────────────→ 责任链
    ├─ 请求要能排队/撤销/记录 ────────────────→ 命令
    ├─ 状态不同行为不同，if-else 爆炸 ────────→ 状态
    ├─ 算法可互换 ────────────────────────────→ 策略
    ├─ 流程固定、步骤可变 ────────────────────→ 模板方法
    ├─ 一对一变化，多人关心 ──────────────────→ 观察者
    ├─ 多对多网状依赖 ────────────────────────→ 中介者
    ├─ 要保存历史、能回滚 ────────────────────→ 备忘录
    ├─ 遍历方式要统一 ────────────────────────→ 迭代器
    ├─ 语法/规则要可组合 ─────────────────────→ 解释器
    └─ 结构稳定但操作不断增加 ────────────────→ 访问者
```

---

## 2. 复习卡

### 2.1 创建型

#### ① 单例 Singleton

- **意图**：保证一个类只有一个实例，并提供全局访问点。
- **结构**：`static 私有实例 + 私有构造 + static getInstance()`。
- **C++（C++11 起最推荐，线程安全由语言保证）**：

```cpp
class Config {
public:
    static Config& instance() {
        static Config inst;   // 局部静态：首次调用才构造，线程安全
        return inst;
    }
    Config(const Config&) = delete;
    Config& operator=(const Config&) = delete;
private:
    Config() = default;
};
```

- **坑**：饿汉式在 main 前构造（顺序不确定、启动慢）；懒汉式手写双检锁容易写错（要 `atomic` + 内存序）；静态局部变量方案天然规避这些问题；析构顺序在程序退出时仍要小心。
- **易混**：vs 全局变量（前者可控构造时机、可测试性更好）、vs 全静态类（单例可继承/可实现接口）。

#### ② 工厂方法 Factory Method

- **意图**：定义创建对象的接口，让子类决定实例化哪个类。
- **结构**：`Creator::create()` 纯虚 → `ConcreteCreator` 返回 `ConcreteProduct`。
- **C++**：

```cpp
struct Button { virtual void draw() = 0; virtual ~Button() = default; };
struct WinButton : Button { void draw() override; };

struct Dialog {
    virtual std::unique_ptr<Button> createButton() = 0;   // 工厂方法
    void render() { auto b = createButton(); b->draw(); }
    virtual ~Dialog() = default;
};
struct WinDialog : Dialog {
    std::unique_ptr<Button> createButton() override { return std::make_unique<WinButton>(); }
};
```

- **坑**：每加一个产品就要加一个工厂类（类数增长）；产品少时直接 `make_unique` 更简单。
- **易混**：vs 简单工厂（一个函数 switch，加产品要改函数，违反开闭）、vs 抽象工厂（一个产品 vs 一整套）。

#### ③ 抽象工厂 Abstract Factory

- **意图**：创建一系列相关/相互依赖的对象，而不指定具体类。
- **结构**：`AbstractFactory` 多个 `createX()` → `ConcreteFactory`（Win/Mac）产出同族产品。
- **C++**：

```cpp
struct GUIFactory {
    virtual std::unique_ptr<Button>  makeButton()  = 0;
    virtual std::unique_ptr<Checkbox> makeCheckbox() = 0;
    virtual ~GUIFactory() = default;
};
struct WinFactory : GUIFactory { /* 返回 Win 系列 */ };
```

- **坑**：新增"一**种**产品"（如 Slider）要改所有工厂接口；新增"一**族**产品"（Linux）只需加一个工厂。
- **易混**：与工厂方法的关系——抽象工厂内部的方法通常就是工厂方法。

#### ④ 建造者 Builder

- **意图**：把复杂对象的构建过程与表示分离，同样的构建过程能造出不同表示。
- **结构**：`Builder` 接口（`buildPartX()`）+ `Director`（可选，编排顺序）+ `getResult()`。
- **C++**：

```cpp
class HttpRequest {
public:
    class Builder {
    public:
        Builder& url(std::string u) { url_ = std::move(u); return *this; }
        Builder& timeout(int t)     { timeout_ = t;          return *this; }
        HttpRequest build() &&       { return HttpRequest(*this); }
    private:
        std::string url_; int timeout_ = 3000;
    };
private:
    explicit HttpRequest(const Builder& b);
};
// 用法：auto req = HttpRequest::Builder{}.url("...").timeout(500).build();
```

- **坑**：参数少时是过度设计；`build()` 要做参数校验；链式返回引用要注意临时对象生命周期。
- **易混**：vs 多参构造（易错位）、vs 工厂（工厂关心"造哪个"，建造者关心"怎么一步步造"）。

#### ⑤ 原型 Prototype

- **意图**：用原型实例指定创建对象的种类，通过克隆创建新对象。
- **结构**：`virtual clone()` → 各子类返回自己的深拷贝。
- **C++**：

```cpp
struct Shape {
    virtual std::unique_ptr<Shape> clone() const = 0;
    virtual ~Shape() = default;
};
struct Circle : Shape {
    int r; std::vector<int> pts;            // 有堆数据
    std::unique_ptr<Shape> clone() const override {
        return std::make_unique<Circle>(*this);   // 深拷贝由成员语义保证
    }
};
```

- **坑**：浅拷贝会共享指针（悬空/双释放）；`clone()` 的返回类型协变要注意；有资源句柄时要自定义拷贝语义。
- **易混**：vs 拷贝构造（多态场景拿不到具体类型，只能靠虚 clone）、vs 建造者（复制已有 vs 从零组装）。

### 2.2 结构型

#### ⑥ 适配器 Adapter

- **意图**：把一个类的接口转换成客户期望的另一个接口。
- **两种形态**：**对象适配器**（持有一个被适配对象，推荐）/ **类适配器**（多继承，C++ 可做但耦合紧）。
- **C++**：

```cpp
class OldPrinter { public: void printRaw(const char* s); };      // 老接口
struct IPrinter   { virtual void print(const std::string&) = 0; virtual ~IPrinter() = default; };

class PrinterAdapter : public IPrinter {
public:
    explicit PrinterAdapter(OldPrinter& p) : old_(p) {}
    void print(const std::string& s) override { old_.printRaw(s.c_str()); }
private:
    OldPrinter& old_;
};
```

- **坑**：适配器只做接口转换，别在里面塞业务逻辑（否则变成"胖适配器"）。
- **易混**：vs 装饰器（不改接口、只加功能）、vs 代理（接口相同、控制访问）、vs 外观（简化多个子系统，不转换单一接口）。

#### ⑦ 桥接 Bridge

- **意图**：把抽象部分与实现部分分离，使它们可以独立变化。
- **结构**：`Abstraction`（持 `Implementor*`）↔ `Implementor` 接口；两侧各有继承体系。
- **C++**：

```cpp
struct Renderer { virtual void drawCircle(float r) = 0; virtual ~Renderer() = default; };
struct GL  : Renderer { void drawCircle(float) override; };
struct SVG : Renderer { void drawCircle(float) override; };

struct Shape {
    explicit Shape(Renderer& r) : r_(r) { }
    virtual void draw() = 0;
    virtual ~Shape() = default;
protected:
    Renderer& r_;
};
struct Circle : Shape { float rad; void draw() override { r_.drawCircle(rad); } };
```

- **坑**：维度只有 1 个时是过度设计；要识别"真正独立的两个变化维度"。
- **易混**：vs 策略（策略替换算法，桥接拆分两个继承体系）、vs 适配器（适配器是事后补救，桥接是事前设计）。

#### ⑧ 组合 Composite

- **意图**：把对象组合成树形结构，让单个对象与组合对象被一致对待。
- **结构**：`Component` 抽象；`Leaf` 无子节点；`Composite` 持 `vector<Component*>` 并递归转发。
- **C++**：

```cpp
struct Node {
    virtual ~Node() = default;
    virtual void dump(int depth = 0) const = 0;
};
struct File : Node { std::string name; void dump(int d) const override; };
struct Dir : Node {
    std::vector<std::unique_ptr<Node>> kids;
    void dump(int d) const override { for (auto& k : kids) k->dump(d + 1); }
};
```

- **坑**：接口里放 `add/remove` 会让叶子也要实现（可用空实现或分离接口）；递归深度过大要防爆栈。
- **易混**：vs 装饰器（都是"包一层、同接口"，但组合是 1→N 树，装饰是 1→1 链）。

#### ⑨ 装饰器 Decorator

- **意图**：动态给对象添加职责，比继承更灵活。
- **结构**：`Decorator : Component` 且持有一个 `Component`，层层包装。
- **C++**：

```cpp
struct Stream { virtual void write(const std::string&) = 0; virtual ~Stream() = default; };
struct FileStream : Stream { void write(const std::string&) override; };

struct Buffered : Stream {
    explicit Buffered(std::unique_ptr<Stream> s) : inner_(std::move(s)) {}
    void write(const std::string& d) override { /* 先缓冲 */ inner_->write(d); }
    std::unique_ptr<Stream> inner_;
};
// auto s = std::make_unique<Buffered>(std::make_unique<FileStream>());
```

- **坑**：包装顺序影响行为；每层一次虚调用（极少场景才在意）；析构要虚。
- **易混**：vs 继承（编译期 vs 运行期组合）、vs 代理（代理控制访问、不加功能）、vs 适配器（改接口 vs 不改接口）。

#### ⑩ 外观 Facade

- **意图**：为子系统中的一组接口提供一致的简化入口。
- **结构**：`Facade` 持多个子系统引用，提供 1~N 个高层方法；子系统不知道 Facade。
- **C++**：

```cpp
class VideoConverter {          // 外观
public:
    bool convert(const std::string& in, const std::string& out) {
        if (!probe_.load(in)) return false;
        auto stream = decode_.run(in);
        return encode_.run(stream, out) && mux_.write(out);
    }
private:
    Prober probe_; Decoder decode_; Encoder encode_; Muxer mux_;   // 子系统
};
```

- **坑**：容易变成"上帝类"，什么都往里塞；它不阻止你直接调子系统（不是强制封装）。
- **易混**：vs 中介者（中介处理对象间双向通信，外观只做单向简化调用）、vs 适配器（外观不改接口语义，只是收口）。

#### ⑪ 享元 Flyweight

- **意图**：共享大量细粒度对象的**内在状态**，外部状态由调用方传入。
- **结构**：`FlyweightFactory`（哈希表缓存）+ `Flyweight`（不可变内在状态）+ 客户端传 extrinsic 参数。
- **C++**：

```cpp
struct Glyph {                 // 内在状态：字体、字形，不可变
    char ch; int fontSize;
    void draw(int x, int y) const;   // x,y 是外在状态
};
class GlyphPool {
public:
    const Glyph& get(char c, int size) {
        auto key = std::to_string(c) + ":" + std::to_string(size);
        auto it = pool_.find(key);
        if (it == pool_.end()) it = pool_.emplace(key, Glyph{c, size}).first;
        return it->second;
    }
private:
    std::unordered_map<std::string, Glyph> pool_;
};
```

- **坑**：只能共享**不可变**部分，否则要加同步；池本身要考虑淘汰策略（否则变内存泄漏）。
- **易混**：vs 对象池（复用可变对象 vs 共享不可变数据）、vs 单例（1 个 vs 一组）。

#### ⑫ 代理 Proxy

- **意图**：为其他对象提供一种代理以控制对这个对象的访问。
- **形态**：远程代理（RPC stub）、虚拟代理（懒加载）、保护代理（权限）、缓存代理、智能指针本身就是代理。
- **C++**：

```cpp
struct Image { virtual void show() = 0; virtual ~Image() = default; };
class LazyImage : public Image {
public:
    explicit LazyImage(std::string path) : path_(std::move(path)) {}
    void show() override {
        if (!real_) real_ = std::make_unique<RealImage>(path_);   // 首次才加载
        real_->show();
    }
private:
    std::string path_;
    std::unique_ptr<RealImage> real_;
};
```

- **坑**：与真实对象接口必须一致（否则客户端要区分）；代理层别做过重逻辑导致延迟叠加。
- **易混**：vs 装饰器（装饰加功能，可多层；代理控访问，通常单层）、vs 适配器（改接口）、vs 外观（多子系统收口）。

### 2.3 行为型

#### ⑬ 责任链 Chain of Responsibility

- **意图**：把处理者连成链，请求沿链传递直到被处理。
- **结构**：`Handler` 持 `next`；`handle()` 内决定"处理 or 转交"。
- **C++**：

```cpp
class Handler {
public:
    Handler& setNext(Handler* n) { next_ = n; return *this; }
    virtual bool handle(const Request& r) {
        if (next_) return next_->handle(r);
        return false;
    }
    virtual ~Handler() = default;
protected:
    Handler* next_ = nullptr;
};
struct AuthHandler : Handler {
    bool handle(const Request& r) override {
        return checkToken(r) ? Handler::handle(r) : false;   // 不通过就中断
    }
};
```

- **坑**：链太长会拖延迟；没人处理时要明确兜底（默认拒绝 or 报错）；`next` 的生命周期/所有权要清楚（用裸指针+外部持有，或 `shared_ptr`）。
- **易混**：vs 装饰器（都链式，但装饰必执行、责任链可中断）、vs 流水线（见下表 4.6）。

#### ⑭ 命令 Command

- **意图**：把请求封装成对象，从而可参数化、排队、记录日志、撤销。
- **结构**：`Command`（`execute/undo`）+ `ConcreteCommand`（持 Receiver 引用）+ `Invoker`（持命令队列）+ `Receiver`。
- **C++**：

```cpp
struct Command { virtual void execute() = 0; virtual void undo() = 0; virtual ~Command() = default; };

class TypeCommand : public Command {           // Receiver = Editor
public:
    TypeCommand(Editor& e, char c) : e_(e), c_(c) {}
    void execute() override { e_.insert(c_); }
    void undo()    override { e_.eraseLast(); }
private:
    Editor& e_; char c_;
};
```

- **坑**：`undo` 要能精确逆操作（复杂命令需要保存前后状态）；命令对象长期驻留要注意内存。
- **易混**：vs 策略（策略是"怎么做"的选择，命令是"做什么"的封装）、vs 备忘录（命令负责逆操作，备忘录负责状态快照）。

#### ⑮ 解释器 Interpreter

- **意图**：给定语言，定义文法表示 + 解释器，用类树解释句子。
- **结构**：`Expression`（`interpret(Context&)`）+ 终结符（数字/变量）+ 非终结符（Add/And/Or，持子表达式）。
- **C++**：

```cpp
struct Expr { virtual int eval() const = 0; virtual ~Expr() = default; };
struct Num : Expr { int v; int eval() const override { return v; } };
struct Add : Expr {
    std::unique_ptr<Expr> l, r;
    int eval() const override { return l->eval() + r->eval(); }
};
// 1 + (2 + 3) → Add{Num{1}, Add{Num{2}, Num{3}}}
```

- **坑**：复杂文法导致类爆炸（生产里多用 AST + 访问者 或 parser generator）；只适合**小型** DSL。
- **易混**：vs 组合（结构相同，但解释器强调"递归求值语义"）。

#### ⑯ 迭代器 Iterator

- **意图**：提供顺序访问聚合元素的方法，而不暴露其内部表示。
- **结构**：`Iterator`（`hasNext/next`）+ `Aggregate`（`createIterator()`）。C++ 里更推荐 STL 风格（`begin/end` + 迭代器类别）。
- **C++**：

```cpp
template <class T>
class RingBuffer {
public:
    class iterator {                        // 前向迭代器
    public:
        using iterator_category = std::forward_iterator_tag;
        using value_type = T; using difference_type = std::ptrdiff_t;
        using pointer = T*; using reference = T&;
        reference operator*() const { return buf_->at(i_); }
        iterator& operator++() { i_ = (i_ + 1) % buf_->cap_; return *this; }
        bool operator!=(const iterator& o) const { return i_ != o.i_; }
    private:
        RingBuffer* buf_; size_t i_;
    };
    iterator begin() { return {this, head_}; }
    iterator end()   { return {this, (head_ + size_) % cap_}; }
};
```

- **坑**：迭代期间容器被修改（失效）；环形容器的 begin/end 语义要写清；const 迭代器要单独提供。
- **易混**：vs 访问者（遍历 vs 对每个元素施加操作）。

#### ⑰ 中介者 Mediator

- **意图**：用一个中介对象封装一系列对象交互，使它们不显式互相引用。
- **结构**：`Mediator` 接口 + `ConcreteMediator`（持有各 colleague）+ `Colleague`（只认中介）。
- **C++**：

```cpp
class Mediator;
struct Widget { Mediator& m; virtual void changed() = 0; virtual ~Widget() = default; };

class Mediator {
public:
    void registerWidget(Widget* w) { ws_.push_back(w); }
    void notify(Widget* from) { for (auto* w : ws_) if (w != from) w->onPeerChanged(); }
private:
    std::vector<Widget*> ws_;
};
```

- **坑**：中介者容易变成"上帝对象"（逻辑全堆在它身上）；单点故障。
- **易混**：vs 外观（外观是单向简化，中介是双向协调）、vs 观察者（观察者是 1→N 广播，中介是多对多集中协调）。

#### ⑱ 备忘录 Memento

- **意图**：不破坏封装地捕获并恢复对象内部状态。
- **结构**：`Originator`（`createMemento/restore`）+ `Memento`（只读快照，窄接口）+ `Caretaker`（保存历史栈）。
- **C++**：

```cpp
class Editor {
public:
    struct Memento { std::string text; };          // 内部可见，外部只当句柄
    Memento save() const { return {text_}; }
    void restore(const Memento& m) { text_ = m.text; }
    void type(const std::string& s) { text_ += s; }
private:
    std::string text_;
};
class History {                                     // Caretaker
public:
    void push(Editor::Memento m) { stack_.push_back(std::move(m)); }
    Editor::Memento pop() { auto m = stack_.back(); stack_.pop_back(); return m; }
private:
    std::vector<Editor::Memento> stack_;
};
```

- **坑**：大对象快照内存爆炸（用增量/写时复制/压缩）；Memento 要不可变。
- **易混**：vs 命令的 undo（命令记录"逆操作"，备忘录记录"完整状态"）。

#### ⑲ 观察者 Observer

- **意图**：定义一对多依赖，被观察者状态变化时自动通知所有观察者。
- **结构**：`Subject`（`attach/detach/notify`）+ `Observer`（`update()`）。
- **C++**：

```cpp
struct Observer { virtual void update(const Event&) = 0; virtual ~Observer() = default; };

class Subject {
public:
    void subscribe(Observer* o)   { obs_.push_back(o); }
    void unsubscribe(Observer* o) { std::erase(obs_, o); }
    void notify(const Event& e)   { for (auto* o : obs_) o->update(e); }
private:
    std::vector<Observer*> obs_;
};
```

- **坑**：通知过程中增删观察者（遍历失效，先拷贝列表或用代际标记）；循环通知；观察者生命周期（用 `weak_ptr`/token 防悬空）；通知要快，重活丢队列。
- **易混**：vs 发布订阅（有 broker/主题解耦，观察者直接持有引用）、vs 中介者（多对多协调 vs 一对多广播）。

#### ⑳ 状态 State

- **意图**：允许对象在内部状态改变时改变行为，看起来像换了类。
- **结构**：`Context` 持 `State*`；`State` 接口定义 `handle()`，各状态可触发 `ctx.setState(...)`。
- **C++**：

```cpp
class TcpConn;
struct State {
    virtual void onOpen(TcpConn&)  = 0;
    virtual void onClose(TcpConn&) = 0;
    virtual ~State() = default;
};
struct Closed : State {
    void onOpen(TcpConn& c) override;      // 切到 Established
    void onClose(TcpConn&) override {}     // 已关闭，忽略
};
class TcpConn {
public:
    void setState(State* s) { st_ = s; }
    void open()  { st_->onOpen(*this); }
    void close() { st_->onClose(*this); }
private:
    State* st_;
};
```

- **坑**：状态转移散落在各状态类里，容易漏（可集中到转移表）；状态对象可做成单例/享元避免频繁 new。
- **易混**：vs 策略（策略由客户端选且不自动切换；状态由内部事件自动转移，策略对象通常知道彼此）。

#### ㉑ 策略 Strategy

- **意图**：定义算法族，分别封装，使它们可互换。
- **结构**：`Context` 持 `Strategy*`；`ConcreteStrategy` 实现 `doAlgorithm()`。
- **C++**：

```cpp
struct SortStrategy { virtual void sort(std::vector<int>&) const = 0; virtual ~SortStrategy() = default; };
struct QuickSort : SortStrategy { void sort(std::vector<int>&) const override; };

class Sorter {
public:
    explicit Sorter(std::unique_ptr<SortStrategy> s) : s_(std::move(s)) {}
    void run(std::vector<int>& v) const { s_->sort(v); }
private:
    std::unique_ptr<SortStrategy> s_;
};
```

- **坑**：策略多时用小对象/函数对象（`std::function` 就够，不必上类）；策略间共享数据要显式传。
- **易混**：vs 状态（见上）、vs 模板方法（运行期组合 vs 编译期继承）、vs 桥接（策略是"换算法"，桥接是"拆维度"）。

#### ㉒ 模板方法 Template Method

- **意图**：父类定义算法骨架，把某些步骤延迟到子类。
- **结构**：非虚的 `templateMethod()` 调 `step1()`（虚）、`step2()`（虚）、`hook()`（可选的钩子）。
- **C++**：

```cpp
class DataExporter {
public:
    void exportData(const std::string& out) {          // 骨架，非虚：不许改流程
        auto rows = query();
        validate(rows);
        write(rows, out);
        if (wantCompress()) compress(out);              // 钩子
    }
    virtual ~DataExporter() = default;
protected:
    virtual std::vector<Row> query() const = 0;
    virtual void write(const std::vector<Row>&, const std::string&) const = 0;
    virtual bool wantCompress() const { return false; }  // 默认钩子
    void validate(const std::vector<Row>&) const { /* 通用校验 */ }
};
```

- **坑**：骨架方法必须 `final`/非虚，否则子类改流程；构造/析构里别调虚函数（子类还没构造好）。
- **易混**：vs 策略（继承替换步骤 vs 组合替换算法）；vs 工厂方法（工厂方法常是模板方法里的一个步骤）。

#### ㉓ 访问者 Visitor

- **意图**：在不改变元素类的前提下，定义作用于这些元素的新操作。
- **结构**：`Visitor`（每个元素类型一个 `visit(ConcreteElement&)`）+ `Element::accept(Visitor&)` 里 `v.visit(*this)`（**双重分派**）。
- **C++（员工 / 经理 例子）**：

```cpp
struct Employee; struct Manager;
struct Visitor {
    virtual void visit(Employee&) = 0;
    virtual void visit(Manager&)  = 0;
    virtual ~Visitor() = default;
};
struct Staff {
    virtual void accept(Visitor& v) = 0;
    virtual ~Staff() = default;
};
struct Employee : Staff {
    std::string name; double base;
    void accept(Visitor& v) override { v.visit(*this); }
};
struct Manager : Staff {
    std::string name; double base; double bonus;
    void accept(Visitor& v) override { v.visit(*this); }
};

// 新增"绩效计算"：只加一个访问者，不改 Employee/Manager
struct PerfVisitor : Visitor {
    double total = 0;
    void visit(Employee& e) override { total += e.base * 1.0; }
    void visit(Manager& m)  override { total += m.base * 1.2 + m.bonus; }
};
```

- **坑**：新增**元素类型**要改所有访问者（这是它最大的代价）；访问者常需要有状态（遍历中累计）；元素内部数据要暴露给访问者（friend 或 getter）。
- **易混**：vs 策略（策略替换同一算法，访问者给一组异构元素加操作）、vs 解释器（访问者常用于遍历 AST）。

---

## 3. 易混对比（考试/面试高频）

### 3.1 工厂三兄弟

| 维度 | 简单工厂 | 工厂方法 | 抽象工厂 |
| ---- | ---- | ---- | ---- |
| 谁决定创建 | 一个函数按参数 switch | 子类（每个子类一个产品） | 具体工厂（一整个产品族） |
| 加新产品 | 改函数（违反开闭） | 加子类（符合开闭） | 加一族工厂；加"一种"产品要改所有工厂 |
| 产品数量 | 单一产品 | 单一产品 | 多个相关产品 |
| 复杂度 | 最低 | 中 | 最高 |

### 3.2 代理 / 装饰器 / 适配器 / 外观

| 模式 | 接口是否变化 | 是否加功能 | 典型动机 |
| ---- | ---- | ---- | ---- |
| 代理 | 不变 | 不加（只控制） | 懒加载、权限、远程、缓存 |
| 装饰器 | 不变 | 加（可多层） | 动态增强 |
| 适配器 | **变**（转换） | 不加 | 老接口接入 |
| 外观 | 简化（收口） | 不加 | 子系统太复杂 |

### 3.3 组合 vs 装饰器

| 维度 | 组合 | 装饰器 |
| ---- | ---- | ---- |
| 结构 | 1 → N（树） | 1 → 1（链） |
| 目的 | 整体与部分一致对待 | 叠加职责 |
| 递归方向 | 向下遍历子节点 | 向内调用被包装者 |

### 3.4 策略 vs 状态 vs 模板方法

| 维度 | 策略 | 状态 | 模板方法 |
| ---- | ---- | ---- | ---- |
| 变化点 | 算法 | 状态对应的行为 | 流程中的某几步 |
| 谁切换 | 客户端 | 对象内部（事件驱动） | 编译期（子类） |
| 实现手段 | 组合 | 组合 + 状态转移 | 继承 + 虚函数 |
| 是否相互感知 | 策略之间通常不知道彼此 | 状态通常知道其它状态 | 子类只知道自己 |

### 3.5 观察者 vs 中介者 vs 发布订阅

| 维度 | 观察者 | 中介者 | 发布订阅 |
| ---- | ---- | ---- | ---- |
| 拓扑 | 1 → N | N ↔ N（星型集中） | 通过 broker/主题 |
| 耦合 | Subject 知道 Observer 列表 | Colleague 只知道中介 | 双方都不认识对方 |
| 典型实现 | 回调表 | 中央协调对象 | 消息队列 |

### 3.6 责任链 vs 流水线

| 对比 | 责任链 | 流水线 |
| ---- | ---- | ---- |
| 传递方式 | 当前节点直接调用下一个 | 交给下一阶段的任务队列 |
| 并发 | 通常同步（也可异步） | 各阶段可并发 |
| 中断 | 可以（不满足就停） | 也可以（丢弃任务） |
| 目的 | 解耦处理者、可插拔 | 提高吞吐、削峰 |

### 3.7 命令 vs 备忘录 vs 事务

| 维度 | 命令 | 备忘录 | 事务 |
| ---- | ---- | ---- | ---- |
| 记录什么 | 操作 + 逆操作 | 完整状态快照 | 一组操作的原子提交 |
| 撤销方式 | 执行 undo | 恢复快照 | 回滚日志 |
| 内存代价 | 小 | 大（整份状态） | 中（redo/undo log） |

---

## 4. 面试速答模板

被问到"用过什么设计模式"时，按这个结构答（30 秒）：

1. **场景**："我们在 XX 模块里有 N 种 YY，原来用 if-else/switch 判断。"
2. **痛点**："每加一种就要改这个函数，违反开闭，还容易漏。"
3. **做法**："抽象出 `IYY` 接口 + 工厂/注册表，把每种实现独立成类。"
4. **收益**："新增只加类不改调用方；单测可以独立替换。"
5. **代价**："多了一层间接，类数变多；简单场景不值得。"

三个"反模式"提醒（说出来加分）：

- 模式不是目的，**变化点**才是；没有变化的地方不要抽象。
- 优先用**语言特性**替代模式：`std::function` 替策略、模板替模板方法、`std::variant`+`visit` 替访问者的一部分场景。
- 模式用错比不用更糟：单例滥用 → 全局状态；抽象工厂滥用 → 接口爆炸。

---

## 相关笔记

- [[高频面试模式]]（工厂 / 单例 / 装饰 / 策略 / 代理 / 观察者 的面试答法）
- [[创建型模式]]
- [[结构型模式]]
- [[行为型模式]]
- [[学习|C++ 学习地图]]
