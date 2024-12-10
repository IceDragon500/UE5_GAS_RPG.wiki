## 属性
当Gameplay Abilitysystem Component和AttributeSet 共同构建时，AttributeSet 会自动注册在GAS上，GAS可以访问他和注册的所有属性集


属性数值存储在FGameplayAttributeData中，当属性需要变化时，我们使用Gameplay Effect来改变属性值

## 预测 Prediction
预测是指客户端不需要等待服务器的确认就可以立即改变属性值。客户端会立即应用属性变化，然后将这些变化通知服务器。服务器会验证这些变化的有效性，如果无效，服务器可以撤销这些变化。

## 属性值
属性由两个值组成，一个是基础值Base Value 和当前值 Current Value
