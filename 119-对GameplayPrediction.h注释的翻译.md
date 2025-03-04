```cpp
// Copyright Epic Games, Inc. All Rights Reserved.

#pragma once

#include "Engine/NetDriver.h"
#include "Engine/NetSerialization.h"
#include "Net/Serialization/FastArraySerializer.h"
#include "GameplayPrediction.generated.h"

class UAbilitySystemComponent;
namespace UE::Net
{
	struct FPredictionKeyNetSerializer;
}

DECLARE_DELEGATE(FPredictionKeyEvent);

/**
 *	
 *	Gameplay Ability Prediction 系统概述
 *	
 *	高层次目标:
 *	在 GameplayAbility 层级（实现一个技能时），预测对开发者是透明的。技能只需声明 "执行 X->Y->Z"，系统会自动预测可行的部分。
 *	我们希望在技能逻辑中避免出现类似 "如果是权威端：执行 X；否则：执行预测版 X" 的显式分支。
 *	
 *	当前系统虽未解决所有场景，但提供了坚实的客户端预测框架。
 *
 *	所谓"客户端预测"特指客户端预测游戏模拟状态。某些完全客户端的行为（如脚步声）不属于此系统范畴。
 *	而客户端预测法力值从 100 降为 90 的操作则属于预测系统。
 *		
 *	当前支持的预测内容：
 *	- GameplayAbility 的初始激活（及链式激活，有条件限制）
 *	- 触发事件
 *	- GameplayEffect 的应用：
 *		- 属性修改（例外：Execution 类效果不预测，仅属性修饰器）
 *		- GameplayTag 修改
 *	- Gameplay Cue 事件（来自预测性 GameplayEffect 或独立触发）
 *	- 蒙太奇动画
 *	- 移动（由 UE 的 UCharacterMovement 内置支持）
 *	
 *	暂不支持的预测内容：
 *	- GameplayEffect 的移除
 *	- GameplayEffect 的周期性效果（如持续伤害）
 *	
 *	系统解决的核心问题：
 *	1. "能否执行？" —— 预测的基本协议
 *	2. "回滚" —— 预测失败时如何撤销副作用
 *	3. "重做" —— 如何避免重复执行已预测但被服务器复现的副作用
 *	4. "完整性" —— 确保预测覆盖所有副作用
 *	5. "依赖" —— 管理预测事件的依赖链
 *	6. "覆盖" —— 如何预测性覆盖服务器复制的状态
 *	
 *	---------------------------------------------------------
 *	
 *	实现细节
 *	
 *	*** 预测键（FPredictionKey）***
 *	
 *	核心概念：预测键是客户端生成的唯一 ID，用于标识预测操作及其副作用。客户端将预测键发送至服务器，
 *	服务器可接受/拒绝该键，并将服务器端副作用与此键关联。
 *	
 *	重要特性：FPredictionKey 仅单向复制（客户端->服务器），当服务器向客户端复制时，仅发送给生成该键的客户端。
 *	其他客户端接收到的预测键将无效（0 值）。
 *	
 *	
 *	*** 技能激活 ***
 *	
 *	技能激活是首要预测行为，生成初始预测键。客户端预测激活技能时，会显式询问服务器并接收显式响应。
 *	预测窗口（即预测键有效期）仅限于 ActivateAbility 的调用栈期间，不跨帧预测。
 *	
 *	流程：
 *	1. 客户端调用 TryActivateAbility，生成新 FPredictionKey 并调用 ServerTryActivateAbility
 *	2. 客户端继续执行 ActivateAbility，关联预测键
 *	3. 在 ActivateAbility 结束前产生的副作用均关联此键
 *	4. 服务器决定是否允许激活，通过 ClientActivateAbility 响应
 *	5. 若收到 ClientAbilityFailed，客户端立即终止技能并回滚相关副作用
 *	6. 若激活成功，客户端需等待属性复制完成后再移除预测副作用
 *	
 *	
 *	*** GameplayEffect 预测 ***
 *	
 *	GameplayEffects 被视为技能激活的副作用，不单独验证：
 *	1. 客户端仅在存在有效预测键时应用 GameplayEffect
 *	2. 属性、GameplayCue 和 GameplayTag 均被预测
 *	3. FActiveGameplayEffect 存储预测键
 *	4. 服务器生成的 FActiveGameplayEffect 复制回客户端时，若预测键匹配则跳过重复逻辑
 *	5. 预测键同步完成后，客户端移除预测副作用
 *	
 *	
 *	*** 属性预测 ***
 *	
 *	将瞬时修改视为"无限持续时间的修饰器"来解决回滚问题：
 *	1. 预测性瞬时效果被处理为持续效果
 *	2. 属性 RepNotify 始终触发（使用 REPNOTIFY_Always）
 *	3. 在 RepNotify 中基于服务器值重新计算最终值
 *	
 *	示例代码：
 *	void UMyHealthSet::GetLifetimeReplicatedProps(...) 中使用 DOREPLIFETIME_CONDITION_NOTIFY
 *	并在 OnRep_Health 中调用 GAMEPLAYATTRIBUTE_REPNOTIFY
 *	
 *	*** Gameplay Cue 事件 ***
 *	
 *	独立于 GameplayEffect 的 Cue 需处理预测：
 *	1. 权威端执行时广播多播事件（带预测键）
 *	2. 客户端预测执行时跳过已预测的事件
 *	
 *	
 *	*** 触发事件预测 ***
 *	
 *	当前未完全解决回滚问题，需通过标签系统设计规避。
 *	
 *	---------------------------------------------------------
 *	
 *	高级主题
 *	
 *	*** 依赖链 ***
 *	
 *	通过 Base PredictionKey 管理依赖关系：
 *	- 链式激活（X->Y->Z）中，每个技能生成新预测键，但继承基础键
 *	- 客户端通过 FPredictionKeyDelegates::AddDependency 注册依赖委托
 *	- 服务器无法感知依赖链，需通过标签系统设计确保依赖有效性
 *	
 *	
 *	*** 扩展预测窗口 ***
 *	
 *	通过 FScopedPredictionWindow 在技能内创建新预测窗口：
 *	1. 客户端创建新作用域并生成预测键
 *	2. 服务器在相同作用域内使用该键处理副作用
 *	3. 保证客户端与服务器的操作原子性
 *	
 *	示例：UAbilityTask_WaitInputRelease::OnReleaseCallback 中的处理流程
 *	
 *	---------------------------------------------------------
 *	
 *	未解决问题/TODO
 *	
 *	- 触发事件未显式复制，跨玩家/AI 事件支持待完善
 *	- 链式激活的回滚支持不足（需通过标签系统设计规避）
 *	- 无法预测"元属性"（如伤害/治疗值）
 *	- 持续性百分比加成效果的预测误差问题
 *	- "弱预测"模式的构想：仅预测部分副作用（如粒子特效）
 *	
 *	
 */

/** 
 *	FPredictionKey 是 GameplayAbility 系统中客户端预测的通用标识机制。
 *	关键特性：
 *	- 唯一 ID 及依赖链管理（Current 和 Base 值）
 *	- 专属的 NetSerialize 实现，确保预测键仅对生成客户端可见
 *	- 支持副作用回滚与同步
 */
PRAGMA_DISABLE_DEPRECATION_WARNINGS // PredictiveConnection
USTRUCT()
struct GAMEPLAYABILITIES_API FPredictionKey
{
	GENERATED_USTRUCT_BODY()

	typedef int16 KeyType;
	FPredictionKey() = default;

	/** 预测键的唯一 ID */
	UPROPERTY()
	int16	Current = 0;

	/** 基础预测键（依赖链中的父键，不复制） */
	UPROPERTY(NotReplicated)
	int16	Base = 0;

	/** 是否为服务器生成的键（不可用于预测） */
	UPROPERTY()
	bool bIsServerInitiated = false;

	/** 创建新预测键（无依赖） */
	static FPredictionKey CreateNewPredictionKey(const UAbilitySystemComponent*);

	/** 创建服务器发起的键 */
	static FPredictionKey CreateNewServerInitiatedKey(const UAbilitySystemComponent*);

	/** 生成依赖预测键 */
	void GenerateDependentPredictionKey();

	/** 注册预测被拒的委托 */
	FPredictionKeyEvent& NewRejectedDelegate();

	/** 注册同步完成的委托 */
	FPredictionKeyEvent& NewCaughtUpDelegate();
	
	/** 注册通用委托（被拒或同步时触发） */
	void NewRejectOrCaughtUpDelegate(FPredictionKeyEvent Event);
	
	bool NetSerialize(FArchive& Ar, class UPackageMap* Map, bool& bOutSuccess);

	/** 有效性检查 */
	bool IsValidKey() const { return Current > 0; }

	/** 是否为本地客户端生成的键 */
	bool IsLocalClientKey() const { return Current > 0 && !bIsServerInitiated; }

	/** 是否为服务器生成的键 */
	bool IsServerInitiatedKey() const { return bIsServerInitiated; }

	// 其他成员方法及运算符...

private:
	// 私有成员及友元声明...
};
PRAGMA_ENABLE_DEPRECATION_WARNINGS

// 结构体特性声明...

// -----------------------------------------------------------------

/** 预测键委托管理器 */
struct FPredictionKeyDelegates
{
public:
	struct FDelegates
	{
		TArray<FPredictionKeyEvent>	RejectedDelegates;  // 预测被拒委托列表
		TArray<FPredictionKeyEvent>	CaughtUpDelegates;  // 同步完成委托列表
	};

	static FPredictionKeyDelegates& Get();
	// 委托管理方法...
};

// -----------------------------------------------------------------

/** 作用域预测窗口 */
struct GAMEPLAYABILITIES_API FScopedPredictionWindow
{
	/** 服务器端构造函数（接收客户端预测键） */
	FScopedPredictionWindow(UAbilitySystemComponent* ASC, FPredictionKey InKey, bool bSetReplicatedKey = true);

	/** 客户端端构造函数（生成新预测键） */
	FScopedPredictionWindow(UAbilitySystemComponent* ASC, bool bCanGenerateNewKey = true);

	~FScopedPredictionWindow();

private:
	// 内部成员...
};

// -----------------------------------------------------------------

/** 用于复制预测键的快速数组结构 */
USTRUCT()
struct FReplicatedPredictionKeyItem : public FFastArraySerializerItem
{
	GENERATED_USTRUCT_BODY()
	
	UPROPERTY()
	FPredictionKey PredictionKey;
	
	// 复制回调处理...
};

/** 预测键映射的快速数组序列化 */
USTRUCT()
struct FReplicatedPredictionKeyMap : public FFastArraySerializer
{
	GENERATED_USTRUCT_BODY()

	UPROPERTY()
	TArray<FReplicatedPredictionKeyItem> PredictionKeys;

	// 网络同步方法...
};
```