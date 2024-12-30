
# 认识代码
我们需要仔细看一下AbilitysystemComponent.h文件中的一些注释，里面会详细提到他能干什么，有什么作用 

开头的注释

/** 
 * UAbilitySystemComponent	
 *
 * 一个组件，可轻松连接 AbilitySystem 的 3 个方面：
 *	
 * 游戏能力：
 * 提供一种方法来赋予/分配可使用的能力（例如由玩家或人工智能使用的能力）
 * 提供对实例化能力的管理（必须有东西来保管它们）
 * 提供复制功能
 * 能力状态必须始终在 UGameplayAbility 本身上复制，但 UAbilitySystemComponent 提供了 RPC 复制功能
 * 用于实际激活能力
 *			
 * 游戏效果
 * 提供一个 FActiveGameplayEffectsContainer 来保存活动的游戏效果
 * 提供将游戏效果应用于目标或自身的方法
 * 提供用于查询 FActiveGameplayEffectsContainers 中信息（持续时间、幅度等）的包装器
 * 提供清除/删除游戏效果的方法
 *		
 * 游戏属性
 * 提供分配和初始化属性集的方法
 * 提供获取属性集的方法
 *  
 */

# 代码1


例如

```
/** Called when the duration of a gameplay effect has changed */
/** 当游戏效果的持续时间改变时调用 */
virtual void OnGameplayEffectDurationChange(struct FActiveGameplayEffect& ActiveEffect);

/** Called on server whenever a GE is applied to self. This includes instant and duration based GEs. */
/** 每当对自身应用 GE 时，都会在服务器上调用。这包括基于即时和持续时间的 GE*/
FOnGameplayEffectAppliedDelegate OnGameplayEffectAppliedDelegateToSelf;

/** Called on server whenever a GE is applied to someone else. This includes instant and duration based GEs. */
/** 每当对他人应用 GE 时，都会在服务器上调用。这包括基于即时和持续时间的 GE */
FOnGameplayEffectAppliedDelegate OnGameplayEffectAppliedDelegateToTarget;

/** Called on both client and server whenever a duration based GE is added (E.g., instant GEs do not trigger this). */
/** 每当添加基于持续时间的通用信息时，客户端和服务器都会调用（例如，即时通用信息不会触发此功能）*/
FOnGameplayEffectAppliedDelegate OnActiveGameplayEffectAddedDelegateToSelf;

/** Called on server whenever a periodic GE executes on self */
/** 每当在自身上执行周期性 GE 时，在服务器上调用 */
FOnGameplayEffectAppliedDelegate OnPeriodicGameplayEffectExecuteDelegateOnSelf;

/** Called on server whenever a periodic GE executes on target */
/** 每当在目标机上执行周期性 GE 时，在服务器上调用 */
FOnGameplayEffectAppliedDelegate OnPeriodicGameplayEffectExecuteDelegateOnTarget;
```
# 示例
我们尝试来使用
```
/** Called on server whenever a GE is applied to self. This includes instant and duration based GEs. */
/** 每当对自身应用 GE 时，都会在服务器上调用。这包括基于即时和持续时间的 GE*/
FOnGameplayEffectAppliedDelegate OnGameplayEffectAppliedDelegateToSelf;
```

点击FOnGameplayEffectAppliedDelegate 跳转到
```
/** Delegate for when an effect is applied */
DECLARE_MULTICAST_DELEGATE_ThreeParams(FOnGameplayEffectAppliedDelegate, UAbilitySystemComponent*, const FGameplayEffectSpec&, FActiveGameplayEffectHandle);
```

我们需要创建一个对应的方法来绑定这个delegate委托