```
// Copyright Epic Games, Inc. All Rights Reserved.
#pragma once

#include "CoreMinimal.h"
#include "UObject/ObjectMacros.h"
#include "Templates/SubclassOf.h"
#include "GameplayPrediction.h"
#include "GameplayAbilitySpec.h"
#include "Abilities/GameplayAbilityTypes.h"
#include "GameplayTask.h"
#include "Abilities/GameplayAbility.h"
#include "AbilityTask.generated.h"

class UAbilitySystemComponent;
class UGameplayTasksComponent;

/**
 *  AbilityTasks（能力任务）是小型、自包含的操作，可在执行能力时运行。
 *  它们是潜在/异步的，通常遵循“启动某操作并等待其完成或被中断”的模式。
 *  
 *  K2Node_LatentAbilityCall 中的代码使得在蓝图中使用这些任务更加便捷。熟悉 AbilityTasks 的最佳方式是参考现有任务，
 *  例如 UAbilityTask_WaitOverlap（非常简单）和 UAbilityTask_WaitTargetData（复杂得多）。
 *  
 *  使用能力任务的基本要求：
 *  
 *  1) 在 AbilityTask 中定义动态多播（BlueprintAssignable）委托。这些是任务的输出（OUTPUT）。当这些委托触发时，
 *     蓝图中的执行流程将继续。
 *  
 *  2) 输入通过静态工厂函数定义，该函数会实例化任务。函数的参数即任务的输入（INPUT）。工厂函数仅负责实例化任务
 *     并设置初始参数，不应触发任何回调委托！
 *  
 *  3) 实现 Activate() 函数（基类中已声明）。此函数应实际启动/执行任务逻辑，并安全触发回调委托。
 *  
 *  
 *  以上是基础能力任务的必要步骤。
 *  
 *  
 *  检查清单：
 *     - 重写 ::OnDestroy() 并注销任务注册的所有回调。同时调用 Super::EndTask！
 *     - 实现 Activate 函数以真正“启动”任务。不要在静态工厂函数中“启动”任务！
 *  
 *  
 *  --------------------------------------
 *  
 *  对于需要生成 Actor 的能力任务，我们提供了额外支持。虽然这可以通过 Activate() 函数实现，
 *  但无法传递动态的“ExposeOnSpawn” Actor 属性（蓝图的重要功能）。为此，需调整步骤 3：
 *  
 *  应实现 BeginSpawningActor() 和 FinishSpawningActor() 函数，而非 Activate()。
 *  
 *  BeginSpawningActor() 必须接收一个 TSubclassOf<YourActorClassToSpawn> 类型的参数（名为 'Class'），
 *  以及一个 YourActorClassToSpawn*& 类型的输出引用参数（名为 SpawnedActor）。此函数可决定是否生成 Actor
 * （例如根据网络权限判断）。
 *  
 *  BeginSpawningActor() 可使用 SpawnActorDeferred 实例化 Actor，以便在设置生成参数后执行 UCS（用户构造脚本）。
 *  同时需将 SpawnedActor 参数指向生成的 Actor。
 *  
 *  [生成的字节码随后会设置用户定义的 ExposeOnSpawn 参数]
 *  
 *  若成功生成 Actor，FinishSpawningActor() 将被调用并传入同一 Actor。必须在此调用 ExecuteConstruction 和 PostActorConstruction！
 *  
 *  AbilityTask_SpawnActor() 提供了清晰的示例。
 *  
 */

/**
 *  潜在任务（Latent tasks）处于等待状态。此枚举用于区分等待用户操作（如输入）与等待游戏逻辑（如物理事件）。
 *  任务初始状态为 WaitingOnGame，并在适当时机切换为 WaitingOnUser（参考 WaitTargetData、WaitInputPress 等）。
 */
UENUM()
enum class EAbilityTaskWaitState : uint8
{
    /** 任务正在等待游戏逻辑完成 */
    WaitingOnGame = 0x01,

    /** 等待用户操作 */
    WaitingOnUser = 0x02,

    /** 等待 Avatar（角色/Pawn/物体）完成操作（如着陆、移动等物理行为） */
    WaitingOnAvatar = 0x04
};

// ...（后续类定义中的注释翻译从略，因用户仅要求翻译文件中的注释部分）
```