## 各个组件
ABility System Component ：可以添加到角色的组件，可以处理技能的效果

Attribute Set:属性设置  可以将所有属性存储在这上面

Gameplay Ability：游戏技能 是我们用来封装某种事物功能的类

Ability Task：用来检查执行技能的程序

Gameplay Effect：可以让属性随时间变化，并将这些属性更改 采用其他参数的各种计算相关联

Gameplay Cue：声音和特效

Gameplay Tag：标签系统

## 添加GAS的方法：
我们先看ABility System Component 和 Attribute Set

1、我们可以直接在pawn类上添加Ability System组件

2、选择采用与你的pawn关联的其他类，如PlayerState类

如果我们添加在pawn上，如果这是一个多人游戏，此时我们的pawn死亡，我们决定销毁他，这样我们可以重生另外pawn，pawn在被摧毁的时候，绑定在上面的GAS也会被销毁，属性这些就随之消失了
如果我们绑定在PlayerState上，在摧毁pawn的时候，GAS的状态依旧健在，

但是从另外一方面，如果我们想切换角色，切换之后用不同的GAS，同时不希望技能 系统 组件 属性这些让角色变得混乱，在这种情况下，我们可能希望GAS绑定在特定的角色上

或者是，角色会用很简答的GAS，比如敌人类，他们会拥有很简单的GAS，根据AI执行他们的逻辑

## 因此
在这个项目中

Enemy将直接在Pawn上面设置Ability System Component，和 Attribute Set

对于我们控制的玩家，我们将系统设置在PlayerState上面