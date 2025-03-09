# UE5.4中使用
因为教程用的是UE5.2，我们自己用的是UE5.4，GE在5.4中已经有了大的更新详细介绍下面有个大佬的链接

我们在5.4中使用的功能，对应教程中5.2的，应该是这个（中文）

![image](https://github.com/user-attachments/assets/6f2e39ed-5a90-4664-9adc-0855f5958b9c)

英文：

![image](https://github.com/user-attachments/assets/86bf5621-a09f-4933-bf70-b43a3be53c5e)


# 大改动1
在UE5.4和 UE5.3中，GE都有相当大的改动，现在以5.4为例

![image](https://github.com/user-attachments/assets/b9544420-c182-4e9b-add2-8a98b95212c4)

大佬的文章介绍

https://blog.csdn.net/m0_38110586/article/details/137972247


# 大改动2
教程中提到(10:40秒前后)，如果当一个GameplayEffect的效果中，持续时间设置为实时
UE5.2的界面：

![image](https://github.com/user-attachments/assets/c893a57d-f587-4ad2-9025-15b4b396d2c3)

在UE5.2中，蓝图可以正常的编辑，我们进入游戏后测试发现，触发配置的道具，我们没有看到debug界面有增加的Tag，因为添加立刻又被删除了

但是如果在UE5.4中，蓝图编译就会报错，会提示我们这两个选项冲突，也就是这样设置是没有意义的

![image](https://github.com/user-attachments/assets/c1419aed-ca79-4f8c-a575-4daa20cb0d3c)
