## UCLASS(Abstract)
在头文件的UCLASS()中，填入Abstract，宏用于声明一个类为抽象类。这意味着该类不能直接实例化，只能作为基类来派生其他类。具体来说，当你在 C++ 中定义一个类并使用 UCLASS(Abstract) 时，你是在告诉引擎和编译器这个类是一个抽象类。

## 修改
因为AuraCharacterBase是一个抽象类，我们不会再里面实现Tick和输入检测等功能，所以我们删掉了之前写的东西
我们删除了输入组件，我们会在专门的Player类中实现这个功能

## 其他
创建了继承自AuraCharacterBase的角色AuraCharacter 和敌人 AuraEnemy两个类