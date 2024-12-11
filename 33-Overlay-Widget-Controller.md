# 问题

## 以下两段代码有什么区别
```
UEnhancedInputLocalPlayerSubsystem* Subsystem = ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(GetLocalPlayer());
	if(Subsystem)
	{
		Subsystem->AddMappingContext(AuraContext, 0);
	}


UEnhancedInputLocalPlayerSubsystem* Subsystem = ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(GetLocalPlayer());
	Check(Subsystem)
	Subsystem->AddMappingContext(AuraContext, 0);
```

## AI回答
这两段代码的主要区别在于它们处理可能的空指针（`Subsystem` 为 `nullptr`）的方式不同。具体来说：

### 第一段代码

```cpp
UEnhancedInputLocalPlayerSubsystem* Subsystem = ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(GetLocalPlayer());
if (Subsystem)
{
    Subsystem->AddMappingContext(AuraContext, 0);
}
```

- **检查和安全调用**：在这段代码中，使用了一个 `if` 语句来显式地检查 `Subsystem` 是否不是 `nullptr`。如果 `Subsystem` 是有效的（非空），则继续执行 `AddMappingContext` 方法。
- **安全性**：这种方法是安全的，因为它防止了在 `Subsystem` 为空时尝试访问其成员函数，避免了潜在的空指针异常或崩溃。

### 第二段代码

```cpp
UEnhancedInputLocalPlayerSubsystem* Subsystem = ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(GetLocalPlayer());
Check(Subsystem);
Subsystem->AddMappingContext(AuraContext, 0);
```

- **强制检查**：这里的 `Check` 宏是在虚幻引擎中用于调试目的的一个断言宏。它会在 `Subsystem` 为 `nullptr` 的情况下触发一个断点或抛出一个错误，这取决于构建配置（例如，在编辑器中会弹出一个对话框，在控制台版本可能会导致程序终止）。
- **行为差异**：
  - 在开发或调试模式下，如果 `Subsystem` 是 `nullptr`，`Check` 宏会导致游戏暂停，并显示一条消息指出哪里发生了问题，这对于调试非常有用。
  - 然而，在发布版本中，`Check` 宏通常会被编译器优化掉，因此不会有任何运行时开销。但是，如果确实出现了 `nullptr`，那么接下来对 `Subsystem` 的直接调用将会导致未定义的行为，很可能导致程序崩溃。

### 总结

- **第一段代码** 更加健壮且适合生产环境，因为它确保了只有当 `Subsystem` 不为空时才会尝试调用其方法，从而避免了潜在的运行时错误。
- **第二段代码** 主要用于调试期间快速定位问题，但不适合直接部署到生产环境中，除非你确信 `Subsystem` 永远不会是 `nullptr`，或者你已经在其他地方做了充分的保障措施。

在实际开发中，推荐使用第一种方式，即通过条件判断来保证代码的安全性。如果你想要保留断言以辅助调试，可以在 `if` 语句内部添加 `Check` 或者使用 `ensure` 宏，这样既可以进行调试也可以保证生产的稳定性。例如：

```cpp
UEnhancedInputLocalPlayerSubsystem* Subsystem = ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(GetLocalPlayer());
if (Subsystem)
{
    Check(Subsystem); // 可选，仅用于额外的安全性验证
    Subsystem->AddMappingContext(AuraContext, 0);
}
else
{
    UE_LOG(LogTemp, Warning, TEXT("Subsystem was not found."));
}
```

这种方式结合了两者的优点，既提供了调试信息也保证了代码的安全性。

# 问题原因
这里主要是给出了一个问题

在AuraCharacter中，InitAbilityActorInfo()方法中初始化AuraPlayerController是否会导致问题？

这个涉及到多人游戏中，在服务器拥有所有玩家的PlayerController，并且是有效的

玩家在本地会有自己的PlayerController，并且是有效的

但是在本地也存有其他玩家的pawn副本，这些pawn副本没有PlayerController

如果这里使用cheak断言来检查获得的PlayerController，在编译发布版本中，将无法检查这个点是否有效，会导致崩溃

应该使用if()来检查

同样的

在AAuraPlayerController中的BeginPlay()中

也应该使用if来检查Subsystem是否有效