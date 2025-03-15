MVC（Model-View-Controller）是一种**设计模式**，将系统分为三个核心组件：**数据管理（Model）**、**界面展示（View）** 和 **用户交互逻辑（Controller）**，实现代码的解耦和职责分离。以下以游戏中的**背包系统**为例详细说明：

---

### 1. **Model（数据层）**
**职责**：管理背包数据（存储、增删物品、状态验证）。  
**背包系统的Model可能包括**：
- 物品列表（如 `items: [{ id: 1, name: "药水", count: 3 }, ...]`）
- 背包容量限制（如 `maxCapacity: 20`）
- **方法**：
  ```javascript
  class InventoryModel {
    addItem(item) {
      if (this.items.length < this.maxCapacity) {
        this.items.push(item);
        return true; // 添加成功
      }
      return false; // 背包已满
    }

    removeItem(itemId) {
      this.items = this.items.filter(item => item.id !== itemId);
    }

    useItem(itemId) {
      const item = this.items.find(item => item.id === itemId);
      if (item.count > 0) item.count--;
    }
  }
  ```

---

### 2. **View（视图层）**
**职责**：将背包数据可视化（UI渲染）。  
**背包系统的View可能包括**：
- 背包界面布局（图标、物品数量、滚动条等）
- 根据Model数据动态更新显示：
  ```javascript
  class InventoryView {
    render(items) {
      // 清空当前界面，重新渲染所有物品
      this.uiElement.innerHTML = items.map(item => `
        <div class="item">
          <img src="${item.icon}" />
          <span class="count">${item.count}</span>
        </div>
      `).join("");
    }

    showFullWarning() {
      alert("背包已满！");
    }
  }
  ```

---

### 3. **Controller（控制层）**
**职责**：处理用户输入（点击、拖拽等），协调Model和View。  
**背包系统的Controller可能包括**：
- 监听用户操作（如点击“使用药水”按钮）
- 调用Model修改数据，触发View更新：
  ```javascript
  class InventoryController {
    constructor(model, view) {
      this.model = model;
      this.view = view;
      // 绑定UI事件
      document.getElementById("btn-use-potion").addEventListener("click", () => {
        this.useItem(1); // 假设药水ID为1
      });
    }

    useItem(itemId) {
      this.model.useItem(itemId);
      this.view.render(this.model.items); // 更新界面
    }

    // 添加物品的交互逻辑
    onPickupItem(item) {
      const success = this.model.addItem(item);
      if (success) {
        this.view.render(this.model.items);
      } else {
        this.view.showFullWarning();
      }
    }
  }
  ```

---

### 🌰 完整交互流程（以拾取药水为例）：
1. **用户操作**：玩家在地图上捡起药水，按下“拾取”键。
2. **Controller**：调用 `controller.onPickupItem(newPotion)`。
3. **Model**：检查背包容量，添加药水数据。
4. **View**：若添加成功，刷新显示新药水图标；若失败，弹出“背包已满”提示。

---

### ✅ MVC 的优势
- **解耦**：修改界面（View）不影响数据逻辑（Model）。
- **复用**：同一Model可支持不同View（如PC端背包 vs. 手机端背包）。
- **协作**：团队成员可并行开发不同组件（美术处理View，程序员处理Model和Controller）。