# 开发文档 (Development Guide)

## 项目结构

```
Tile-Matching-Game/
├── index.html              # 主游戏文件
├── package.json            # 项目配置文件
├── README.md              # 项目说明文档
├── DEVELOPMENT.md         # 开发文档
└── docs/                  # 文档目录
    ├── API.md            # API文档
    ├── CHANGELOG.md      # 更新日志
    └── CONTRIBUTING.md   # 贡献指南
```

## 技术架构

### 核心类结构

1. **SoundManager** - 音效管理器
   - 使用Web Audio API生成音效
   - 支持开关控制
   - 提供点击、成功、失败、胜利音效

2. **GameState** - 游戏状态管理
   - 管理界面切换
   - 保存当前游戏实例
   - 处理难度选择

3. **LianLianKan** - 游戏核心逻辑
   - 棋盘生成和渲染
   - 匹配检测算法
   - 分数计算系统
   - 计时和暂停功能

### 数据结构

#### 游戏配置 (DIFFICULTY_CONFIG)
```javascript
{
  easy: {
    rows: 6,           // 行数
    cols: 8,           // 列数
    symbolCount: 12,   // 图案种类
    timeLimit: 0,      // 时间限制(秒)
    hints: 5,          // 提示次数
    name: '简单'       // 难度名称
  }
}
```

#### 方块数据结构
```javascript
{
  symbol: '🍎',      // 图案符号
  matched: false,    // 是否已匹配
  selected: false,   // 是否被选中
  hint: false        // 是否显示提示
}
```

## 游戏逻辑

### 1. 棋盘生成算法
1. 根据难度计算总方块数
2. 选择对应数量的图案符号
3. 创建成对的方块数组
4. 使用Fisher-Yates算法洗牌
5. 填充到二维数组中

### 2. 匹配检测
当前使用简化算法：
- 只检查图案是否相同
- 不进行复杂的路径计算
- 确保游戏可玩性

### 3. 分数计算
- **基础分数**: 10分/对
- **连击加分**: (连击数-1) × 5分
- **时间奖励**: 剩余时间 × 2分
- **提示惩罚**: -5分/次
- **重排惩罚**: -10分/次

### 4. 本地存储
使用localStorage保存排行榜数据：
```javascript
{
  score: 150,           // 得分
  difficulty: 'medium', // 难度
  date: '2024/12/19',  // 日期
  time: '14:30:25',    // 时间
  pairs: 20,           // 消除对数
  maxCombo: 5          // 最大连击
}
```

## 开发环境设置

### 1. 本地开发
```bash
# 使用简单HTTP服务器
npx http-server . -p 8080 -o

# 或使用live-server (支持热重载)
npx live-server --port=8080 --open=index.html
```

### 2. 代码结构
- **HTML**: 语义化结构，响应式布局
- **CSS**: 模块化样式，动画效果
- **JavaScript**: ES6+语法，面向对象设计

## 性能优化

### 1. 渲染优化
- 使用CSS Grid布局
- 动态计算瓦片大小
- 避免频繁DOM操作

### 2. 内存管理
- 及时清理定时器
- 避免内存泄漏
- 合理使用事件监听器

### 3. 响应式设计
- 移动端适配
- 触摸事件支持
- 灵活的布局系统

## 扩展功能建议

### 1. 高级连接算法
实现真正的三折线连接检测：
- 直线连接（0折线）
- 一折线连接
- 二折线连接
- 边界扩展连接

### 2. 更多游戏模式
- 限步模式
- 闯关模式
- 多人对战模式
- 自定义关卡

### 3. 视觉增强
- 粒子效果
- 更丰富的动画
- 主题皮肤系统
- 背景音乐

### 4. 数据分析
- 游戏统计
- 成就系统
- 进度追踪
- 云端同步

## 调试技巧

### 1. 控制台调试
```javascript
// 查看当前游戏状态
console.log(gameState.game);

// 查看棋盘数据
console.table(gameState.game.board);

// 强制胜利（测试用）
gameState.game.board.forEach(row => 
  row.forEach(tile => tile.matched = true)
);
```

### 2. 本地存储调试
```javascript
// 查看排行榜数据
console.log(JSON.parse(localStorage.getItem('tileMathingGameScores')));

// 清空排行榜
localStorage.removeItem('tileMathingGameScores');
```

## 部署说明

### 1. 静态部署
项目为纯静态文件，可部署到：
- GitHub Pages
- Netlify
- Vercel
- 任何静态文件服务器

### 2. 构建优化
- 压缩CSS和JavaScript
- 优化图片资源
- 启用Gzip压缩
- 设置缓存策略

## 贡献指南

1. Fork项目
2. 创建功能分支
3. 提交更改
4. 创建Pull Request
5. 等待代码审查

## 许可证

MIT License - 详见LICENSE文件
