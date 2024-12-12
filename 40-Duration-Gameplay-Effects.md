# 对比了蓝图和C++的各种优势
前面提到，如果使用蓝图实现C++里面的一些内容会无法实现
无法使用到AddSourceObject这个节点，因为这个节点没有暴露给蓝图
```
	UAbilitySystemComponent* TargetASC = UAbilitySystemBlueprintLibrary::GetAbilitySystemComponent(TargetActor);//尝试查找角色上的能力系统组件，将使用AbilitySystemInterface或退回到组件搜索
	if(TargetASC == nullptr) return;

	check(GameplayEffectClass);
	FGameplayEffectContextHandle EffectContextHandle = TargetASC->MakeEffectContext();
	EffectContextHandle.AddSourceObject(this);
	FGameplayEffectSpecHandle EffectSpecHandle = TargetASC->MakeOutgoingSpec(GameplayEffectClass, 1.0f, EffectContextHandle);
	TargetASC->ApplyGameplayEffectSpecToSelf(*EffectSpecHandle.Data.Get());
```
还有一个就是

对比C++和蓝图（如下），两者看起来，蓝图的逻辑更加的清楚，不用去考虑对象传入、指针什么的
![image](https://github.com/user-attachments/assets/c3710b0c-77af-4686-a065-dda4c521237b)

并且 并没有明显的性能差异
