# 落沙模拟游戏 (Falling Sand Game)

一个基于物理引擎的粒子模拟游戏，支持多种材质交互。

## 玩法说明

### 基本操作

| 操作 | 说明 |
|------|------|
| 左键拖动 | 绘制当前选中的材质 |
| 右键拖动 | 擦除粒子 |
| 滚轮 | 调整画笔大小 |
| 空格键 | 暂停/继续模拟 |

### 材质介绍

| 材质 | 图标 | 特性 |
|------|------|------|
| 沙子 | 🏜️ | 下落、堆积、可穿过液体 |
| 水 | 💧 | 流动、填充空隙、灭火 |
| 石头 | 🪨 | 静止不动、作为障碍物 |
| 火 | 🔥 | 上升、点燃可燃物、被水熄灭 |
| 植物 | 🌱 | 吸收水分生长、可被点燃 |
| 油 | 🛢️ | 浮在水上、可燃 |
| 木头 | 🪵 | 静止、可燃、作为燃料 |
| 烟 | 💨 | 上升、逐渐消散 |

### 物理交互

- **沙子** 会穿过水和油，沉到底部
- **水** 会流动并填充空隙，可以熄灭火
- **火** 会点燃油、植物、木头等可燃物
- **油** 比水轻，会浮在水面上
- **植物** 靠近水时会吸收水分并生长

## 技术架构

### 核心模块

```
├── CONFIG          - 全局配置（网格大小、粒子数等）
├── MaterialTypes   - 材质类型枚举
├── MaterialProperties - 材质属性（密度、可燃性等）
├── Particle        - 粒子类（位置、颜色、生命周期）
├── PhysicsEngine   - 物理引擎（碰撞、流动、交互）
├── Renderer        - 渲染器（Canvas绑定）
└── Game            - 游戏控制器（事件处理、游戏循环）
```

### 物理系统

基于网格的粒子物理模拟：

1. **密度系统** - 密度大的粒子下沉，小的上浮
2. **流体模拟** - 水和油可以水平流动
3. **交互规则** - 材质间有特定交互（火点燃、水灭火等）
4. **生命周期** - 火和烟会自然消散

## 扩展指南

### 添加新材质

1. 在 `MaterialTypes` 中添加新类型：

```javascript
const MaterialTypes = {
    // ...existing types
    LAVA: 9  // 新增：岩浆
};
```

2. 在 `MaterialProperties` 中定义属性：

```javascript
[MaterialTypes.LAVA]: {
    name: 'lava',
    density: 2500,        // 比石头重
    flammable: false,
    static: false,
    getColor: () => {
        const hue = 10 + Math.random() * 20;
        return `hsl(${hue}, 100%, 50%)`;
    },
    baseColor: '#ff4500'
}
```

3. 在 `PhysicsEngine.updateParticle()` 中添加更新逻辑：

```javascript
case MaterialTypes.LAVA:
    this.updateLava(p);
    break;
```

4. 实现更新函数：

```javascript
updateLava(p) {
    // 岩浆行为：缓慢流动，点燃周围物质
    const below = this.getParticle(p.x, p.y + 1);

    if (!below && this.inBounds(p.x, p.y + 1)) {
        if (Math.random() < 0.3) {  // 缓慢下落
            this.swapParticles(p.x, p.y, p.x, p.y + 1);
        }
        return;
    }
    // ... 更多逻辑
}
```

5. 在 HTML 中添加材质按钮：

```html
<button class="material-btn lava" data-material="lava">
    <span class="icon">🌋</span>
    <span>岩浆</span>
</button>
```

6. 添加 CSS 样式：

```css
.material-btn.lava {
    background: linear-gradient(135deg, #ff4500, #ff6b35);
    color: #fff;
}
```

### 自定义物理规则

#### 密度交互

密度决定粒子的上下关系。修改 `MaterialProperties` 中的 `density` 值：

```javascript
// 数值越大越重，负数表示上浮
density: 1500  // 沙子
density: 1000  // 水
density: 800   // 油（比水轻）
density: -1    // 火（上浮）
```

#### 新增交互

在相应材质的 `update` 函数中添加交互逻辑：

```javascript
// 示例：让植物遇火变成火
if (neighbor?.type === MaterialTypes.FIRE) {
    if (Math.random() < 0.05) {
        this.removeParticle(p.x, p.y);
        this.addParticle(p.x, p.y, MaterialTypes.FIRE);
    }
}
```

### 性能优化建议

1. **网格大小** - 调整 `CONFIG.GRID_WIDTH` 和 `CONFIG.GRID_HEIGHT`
2. **粒子上限** - 修改 `CONFIG.MAX_PARTICLES`
3. **渲染优化** - 使用 `ImageData` 进行批量像素操作
4. **分帧更新** - 将粒子分批更新，减少单帧计算量

## 浏览器兼容性

- Chrome 80+
- Firefox 75+
- Safari 13.1+
- Edge 80+

## 开发与调试

直接在浏览器中打开 `index.html` 即可运行，无需构建步骤。

推荐使用浏览器的开发者工具进行调试：
- `console.log(this.engine.particles.length)` - 查看粒子数量
- `console.log(this.engine.grid)` - 查看网格状态

## 许可证

MIT License - 自由使用和修改