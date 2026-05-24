# 我的世界 (MyWorld)

一个从零开始构建的类似 Minecraft 的 3D 沙盒游戏引擎。

## 项目特性

✨ **核心功能**
- 基础 3D 世界渲染引擎
- 程序化方块地图生成
- 实时玩家控制和移动
- 简单的光照系统
- 方块放置和破坏机制

## 技术栈

- **Python 3.8+** - 核心编程语言
- **Pygame** - 图形渲染和事件处理
- **NumPy** - 高效的数据处理和计算
- **Perlin Noise** - 地形生成算法

## 项目结构

```
my-world/
├── README.md                 # 项目文档
├── requirements.txt          # 依赖列表
├── main.py                  # 游戏入口
├── config.py                # 配置文件
├── src/
│   ├── __init__.py
│   ├── world/
│   │   ├── __init__.py
│   │   ├── chunk.py         # 区块系统
│   │   ├── generator.py     # 地图生成器
│   │   └── block.py         # 方块定义
│   ├── render/
│   │   ├── __init__.py
│   │   ├── camera.py        # 相机系统
│   │   ├── renderer.py      # 3D 渲染引擎
│   │   └── shaders.py       # 着色器（可选）
│   ├── player/
│   │   ├── __init__.py
│   │   └── player.py        # 玩家控制
│   ├── physics/
│   │   ├── __init__.py
│   │   └── collision.py     # 碰撞检测
│   └── utils/
│       ├── __init__.py
│       ├── perlin.py        # Perlin 噪声
│       └── math_utils.py    # 数学工具
└── tests/
    └── test_generator.py    # 单元测试
```

## 快速开始

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

### 2. 运行游戏

```bash
python main.py
```

### 3. 游戏操作

| 键 | 功能 |
|---|---|
| `W/A/S/D` | 前后左右移动 |
| `Space` | 向上移动/跳跃 |
| `Shift` | 向下移动 |
| `Mouse` | 转向视角 |
| `左键点击` | 破坏方块 |
| `右键点击` | 放置方块 |
| `ESC` | 暂停/退出 |

## 架构设计

### 游戏循环

```
初始化 → 加载世界 → 游戏循环:
  ├─ 事件处理 (玩家输入)
  ├─ 更新逻辑 (物理、碰撞)
  ├─ 渲染 (3D 场景)
  └─ 帧率控制
```

### 世界系统

- **区块（Chunk）**：16×16×16 的方块集合
- **方块（Block）**：最小的游戏单位，有不同类型（石头、草地、水等）
- **地图生成器**：使用 Perlin 噪声生成逼真的地形

### 渲染系统

- 基于视锥体的剔除优化
- 纹理映射
- 简单的阴影效果

## 开发路线图

- [x] Phase 1: 基础渲染和地形生成
- [ ] Phase 2: 玩家控制和碰撞检测
- [ ] Phase 3: 方块交互（放置/破坏）
- [ ] Phase 4: 物品系统和背包
- [ ] Phase 5: 怪物和 NPC
- [ ] Phase 6: 多人联机（可选）

## 常见问题

**Q: 为什么使用 Python 而不是 C++?**
A: Python 适合快速原型开发和学习。生产级别的游戏可迁移到 C++/C# 并使用专业引擎。

**Q: 性能如何?**
A: 当前实现可在中等配置电脑上运行，渲染距离约 100-200 米。未来可通过 GPU 加速优化。

**Q: 可以导入自定义地图吗?**
A: 目前不支持，但可添加种子系统生成可重现的世界。

## 许可证

MIT License

## 贡献

欢迎提交 Pull Request 和 Issue！

## 联系方式

如有问题或建议，请通过 GitHub Issues 反馈。

---

**祝您开发愉快！🎮**
