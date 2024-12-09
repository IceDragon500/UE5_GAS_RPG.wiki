## Ability Actor Info
AbilitsystemComponent具有Ability Actor Info的概念
组件系统始终知道Actor的信息
因此 Abilitysystemcomponent有两个变量：OwnerActor 和 AvatarActor
![image](https://github.com/user-attachments/assets/e735e26d-f7b3-4c4f-80c5-51a170c6ab3a)

## AI的解释
在Unreal Engine的Ability System框架中，`OwnerActor` 和 `AvatarActor` 是 `AbilitySystemComponent`（ASC）中两个重要的概念，它们虽然通常指向同一个演员（Actor），但在某些情况下会有所不同，理解两者的区别对于正确配置和使用 Ability System 非常重要。

### OwnerActor

- **定义**：`OwnerActor` 是拥有并管理 `AbilitySystemComponent` 的演员。它是实际包含 ASC 的 AActor。
- **作用**：它通常是创建或持有该组件的实体。例如，在一个典型的游戏中，`OwnerActor` 可能是玩家角色（Player Character）或者是一个AI敌人。
- **网络复制**：在网络游戏中，`OwnerActor` 用于确定哪个客户端应该控制这个组件的行为。比如，只有 `OwnerActor` 的所有者（如玩家控制器）才能激活某些能力。

### AvatarActor

- **定义**：`AvatarActor` 是受 `AbilitySystemComponent` 影响的演员，即 ASC 的效果和能力将直接应用于这个演员。
- **作用**：这是 ASC 所影响的目标实体，意味着所有的属性修改、效果应用等都将发生在 `AvatarActor` 上。在大多数情况下，`AvatarActor` 与 `OwnerActor` 是同一个实体。
- **特殊情况**：当涉及到远程控制或者其他特殊的游戏机制时，`AvatarActor` 和 `OwnerActor` 可以不同。例如，如果一个玩家控制了一个无人机，那么玩家角色可能是 `OwnerActor`，而无人机则是 `AvatarActor`。在这种情况下，玩家通过自己的角色（`OwnerActor`）来控制无人机（`AvatarActor`），并且无人机受到 ASC 的直接影响。

### 示例场景

假设你有一个游戏，其中玩家可以附身到不同的生物上，并使用这些生物的独特能力。在这个例子中：

- **玩家角色** 是 `OwnerActor`，因为它持有了 `AbilitySystemComponent` 并且负责输入和命令。
- **被附身的生物** 是 `AvatarActor`，因为 ASC 的效果和能力会直接作用于这个生物。

当玩家从一个生物切换到另一个时，`AvatarActor` 会发生变化，但 `OwnerActor` 仍然是玩家的角色。这种设计允许玩家在不失去其能力的情况下，灵活地改变其所控制的实体，同时确保能力的效果始终准确地应用于当前被控制的实体。

### 总结

简单来说，`OwnerActor` 是指拥有 `AbilitySystemComponent` 的实体，而 `AvatarActor` 是指 ASC 直接影响的实体。两者通常是一致的，但在涉及远程控制、代理或其他复杂交互模式时，它们可以指向不同的演员。正确区分和设置这两个属性对实现预期的游戏玩法至关重要。