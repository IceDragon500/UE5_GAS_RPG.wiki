## 角色蓝图设置

在AuraCharacterBase中添加了Weapon的Mesh
```
private:
	UPROPERTY(EditAnywhere, Category= "角色|Combat")
	TObjectPtr<USkeletalMeshComponent> Weapon;
```
并且在构造函数中进行了初始化
```
	Weapon = CreateDefaultSubobject<USkeletalMeshComponent>(TEXT("Weapon"));
	Weapon->SetupAttachment(GetMesh(), FName("WeaponHandSocket"));
	Weapon->SetCollisionEnabled(ECollisionEnabled::NoCollision);
```

## 角色和敌人
添加了继承自AuraCharacter的角色蓝图，添加了模型
添加了继承自AuraEnemy的敌人角色蓝图，添加了模型