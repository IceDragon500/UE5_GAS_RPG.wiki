在 Unreal Engine 中，`EditDefaultsOnly` 和 `EditAnywhere` 是用于指定属性（property）编辑权限的元数据标签。这些标签控制了蓝图（Blueprint）和 C++ 类中属性的可编辑性范围。理解它们的不同之处对于正确设置类属性至关重要。

### EditDefaultsOnly

当一个属性被标记为 `EditDefaultsOnly` 时，这意味着该属性只能在类的默认对象（Default Object）中编辑，即只能在类的默认设置中进行修改。这类属性不会出现在由该类实例化的任何具体对象的详情面板中，因此不能针对每个实例单独调整。这通常用于那些应该对所有实例保持一致的设置，例如一些全局配置或不可变的参数。

### EditAnywhere

相对地，如果一个属性被标记为 `EditAnywhere`，那么它可以在任意地方编辑。这意味着不仅可以在类的默认对象中编辑该属性，还可以在通过该类创建的任何实例中对其进行修改。这提供了最大的灵活性，允许每个实例都有其独特的属性值。这对于那些需要根据具体情况灵活调整的属性非常有用，比如角色的生命值、速度等。

### 使用示例

假设你有一个自定义组件 `MyComponent`，其中包含一个浮点数属性 `FloatProperty`。

- 如果你想让这个属性只能在默认对象中编辑，并且所有实例都共享相同的值，你会这样声明：

  ```cpp
  UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Settings")
  float FloatProperty;
  ```

- 如果你想让每个实例都可以独立地编辑这个属性，你应该这样声明：

  ```cpp
  UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Settings")
  float FloatProperty;
  ```

### 总结

选择使用 `EditDefaultsOnly` 还是 `EditAnywhere` 取决于你希望属性具有多大的灵活性以及是否需要每个实例都能独立设置该属性。正确的使用这两个标签可以帮助你更好地组织代码，确保游戏或应用的行为符合预期。