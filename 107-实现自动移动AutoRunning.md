# 解决客户端无法进行自动跑步

当我们开启多个客户端的时候，会发现客户端无法使用导航

需要在项目设置中修改这里， 客户端导航才会有效

![image](https://github.com/user-attachments/assets/d4053e58-624d-446c-9fbb-93cb65119b50)


# 解决点击场景中某些物品，会导致一个错误的导航地点，致使角色跑向远处

当我们点击物体进行导航时，会发现无法生成一个正确的导航点，然后角色跑向远处

![image](https://github.com/user-attachments/assets/67efe651-573e-4edf-b3d3-63c7b13be492)

是因为GetHitResultUnderCursor在进行判断的时候，与点击的物体进行了一个交互，导出了一个错误结果

我们需要将物品Actor中，对于Visibility的碰撞设置为忽略

这样鼠标点击到物品时，我们会忽略这个物品 导航至物品的背后

![image](https://github.com/user-attachments/assets/c2d8deaa-35c0-494a-9bc9-f18043c275d0)

# 当我们点击一个有“巨大底座”的物品底部，会发现角色也会跑向远方

我们在AbilityInputTagRelease中，将CachedDestinaion设置为导航的最后一个点

![image](https://github.com/user-attachments/assets/a65e4345-5c13-4ed2-8268-eaaa867826d5)




