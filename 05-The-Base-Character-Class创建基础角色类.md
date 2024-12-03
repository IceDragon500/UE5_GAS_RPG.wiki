创建基础角色类
创建一个继承自ACharacter的角色类 AuraCharacterBase

在项目启动器上，添加Editor symbols for debugging
我们需要用到更多的debug情况
![image](https://github.com/user-attachments/assets/d3bca805-bcfe-4bbd-8d16-6c95f3aafff9)


我在这里添加了增强输入的一些内容

Aura.bulid.cs中添加了"EnhancedInput"
```
UPROPERTY(EditAnywhere, Category= "角色属性|增强输入")
class UInputMappingContext* InputContext;

void AAuraCharacterBase::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
	Super::SetupPlayerInputComponent(PlayerInputComponent);
	UEnhancedInputComponent* EnhancedInputComponent = CastChecked<UEnhancedInputComponent>(PlayerInputComponent);
	if(EnhancedInputComponent)
	{
		
	}

}
```