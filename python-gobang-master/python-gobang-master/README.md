# python-gobang-master（pygame 五子棋：联机 / 人机）

本项目是一个基于 **pygame** 的五子棋小游戏，包含两套入口程序：

- `gobang_service/main.py`：**房主/服务端**（监听 TCP 端口，等待客户端连接）
- `gobang_client/main.py`：**客户端**（通过 Tkinter 输入服务端 IP 连接对局）

除“玩家 vs 玩家（联机）”外，也支持“玩家 vs 电脑（AI）”模式。棋子绘制与落子吸附都基于棋盘像素坐标系（15×15 交点）。

> 说明：仓库里还有一个 `gobang_service/corner_widget.py`（PyQt5 的 QWidget），它不是 pygame 体系，因此原始项目中不会被调用。本项目目前使用 pygame 方式实现了同等的“鼠标指向角标/落子吸附”功能（见 `snap_to_board` / `draw_corner_marker`）。

---

## 目录结构

```
python-gobang-master/
  gobang_service/
    main.py            # 服务端入口（也可单机人机）
    storn.py           # 棋子精灵类（黑/白）
    corner_widget.py   # PyQt5 角标控件（未用于 pygame 逻辑）
    image/             # 资源（bg.png, storn_black.png, storn_white.png, ...）
    sound/             # 音效/音乐（bg_music.mp3, ...）
    font/              # 字体（12345.TTF）
  gobang_client/
    main.py            # 客户端入口（可联机 / 可单机人机）
    storn.py
    image/ sound/ font/
  LICENSE
```

资源路径大量使用相对路径（如 `image/bg.png`、`font/12345.TTF`），因此**建议在对应目录下运行**（见下文）。

---

## 环境依赖

- Python 3.x
- `pygame`
- （仅客户端用于输入 IP）`tkinter`（Windows 自带，通常无需额外安装）

安装 pygame：

```bash
pip install pygame
```

---

## 如何运行

### 1) 联机对战（玩家 vs 玩家）

1. 在一台机器上启动服务端（房主）：

```bash
cd gobang_service
python main.py
```

2. 在另一台机器（或同机）启动客户端：

```bash
cd gobang_client
python main.py
```

3. 客户端进入“玩家与玩家”后会弹出输入框，输入服务端 IP，点击连接。

> 端口固定为 `21578`（TCP）。

### 2) 人机对战（玩家 vs 电脑）

服务端或客户端都内置了“玩家与电脑”模式（本地单机）。在主菜单选择“玩家与电脑”即可。

---

## 核心数据结构与坐标系统

### 棋盘交点坐标

棋盘为 **15×15** 个交点，交点像素坐标为：

- 起点：\(28\)
- 间距：\(40\)
- 取值集合：`[28, 68, 108, ..., 588]`

源码中用两个数组表示：

- `x`: 所有交点 x 坐标
- `y`: 所有交点 y 坐标

### 棋盘状态 `map_chess`

`map_chess` 是一个字典，键为 `"x|y"` 字符串（例如 `"28|28"`），值为：

- `0`：空
- `1`：白棋
- `2`：黑棋

该结构既用于判定能否落子（空/非空），也用于 AI 评估与胜负判定。

### 鼠标坐标 → 交点吸附

落子与角标提示都使用“吸附到最近交点”的逻辑：

- 如果鼠标离某个交点在 x/y 方向的距离都小于阈值（默认 20 像素），则认为选中了该交点。
- 否则返回 `None`（不允许落子，也不绘制角标）。

对应函数为 `snap_to_board(pos, threshold=20)`。

---

## 联机协议（非常简化）

双方通过 TCP 互发 UTF-8 字符串，主要有两类消息：

### 1) 落子消息

发送一个 Python 元组字符串，例如：

- `"(268, 308)"`

接收端用 `eval(data)` 解析为 `(x, y)`，再构造棋子对象并落到棋盘上。

> 注意：`eval` 在安全性上并不推荐，但此项目假设对手可信、协议极简，所以直接使用。

### 2) 控制消息（复盘/拒绝等）

固定字符串：

- `"again"`：请求再来一局
- `"yes"`：同意再来一局
- `"no"`：拒绝/退出到菜单

---

## 代码整体如何运作（高层流程）

下面以服务端 `gobang_service/main.py` 为例说明主循环（客户端结构相似，但连接发起方式不同）：

1. **初始化资源与状态**
   - 初始化 `map_chess`（`init()`）
   - 初始化 pygame 窗口、加载背景图片与音乐
   - 初始化列表：`white_chesses / black_chesses / chesses`
   - 初始化大量状态标记（是否选择模式、是否轮到我、是否已结束等）

2. **主循环 `while running:`**
   - 先 `blit` 背景图
   - 根据状态绘制菜单/提示文本
   - 若联机模式：用 `select.select` 非阻塞轮询 socket
     - 接受连接 / 接收落子 / 接收控制消息
   - 处理 pygame 事件（尤其是鼠标点击）
     - 菜单点击：选择模式、开关声音
     - 棋盘点击：吸附到交点→构造棋子→判断空位→更新 `map_chess`→（联机时）发送给对手
   - 若人机模式且轮到 AI：调用 `ai()` 选点落子
   - 绘制棋子精灵（`screen.blit(i.image, i.image_rect())`）
   - 绘制鼠标角标提示（如果轮到当前玩家且位置可落）
   - 判定胜负（`is_win` / `iswin`）
   - 处理“再来一局”的状态重置
   - `pygame.display.flip()` 刷新画面
   - `clock.tick(60)` 控制帧率

---

## 逐文件 / 逐函数说明

### `gobang_service/main.py`（服务端/房主）

#### 全局常量与变量

- **`bg_size = (615, 615)`**：窗口尺寸（与资源图一致）
- **`x`, `y`**：棋盘 15 个交点的像素坐标数组（步长 40，从 28 到 588）
- **`map_chess`**：棋盘状态字典（见上文）
- **`HOST = ''`、`POST = 21578`**：TCP 监听地址/端口
- **`tcpsersock`、`inputs`**：服务端 socket 与 `select` 轮询列表

#### `snap_to_board(pos, threshold=20)`

- **作用**：把鼠标像素坐标 `pos=(mx, my)` 吸附到最近的棋盘交点 `(gx, gy)`。
- **参数**：
  - `pos`：鼠标坐标（像素）
  - `threshold`：吸附阈值（默认 20 像素）
- **返回**：
  - `(gx, gy)`：棋盘交点坐标（像素）
  - `None`：鼠标不在任何交点附近
- **调用点**：
  - 鼠标点击落子
  - 鼠标悬停绘制角标提示

#### `draw_corner_marker(screen, center, color=RED, size=30, thickness=3, inset=8)`

- **作用**：在 `center=(x, y)` 周围绘制一个红色角标框（8 条短线），用于提示“当前鼠标指向的可落子交点”。
- **参数**：
  - `screen`：pygame Surface（主屏幕）
  - `center`：交点中心坐标
  - `color/size/thickness/inset`：样式参数
- **调用点**：每帧渲染阶段（若轮到当前玩家且该点为空）

#### `is_empty(me)`

- **作用**：判断交点 `me=(x, y)` 是否已有棋子。
- **返回**：
  - `True`：有棋子（非空）
  - `False`：无棋子（空）
- **注意**：函数名容易误解，它返回的是“是否被占用”，而不是“是否为空”。
- **依赖**：读取全局 `map_chess`。

#### `is_win(targert)`

- **作用**：胜负判定。遍历某一方的棋子列表 `targert`，对每个棋子在 4 个方向统计连续数量（横/竖/两条对角线），若任一方向连续数 ≥ 5 则胜利。
- **参数**：
  - `targert`：棋子对象列表（元素需实现 `.location()` 返回交点坐标）
- **返回**：`True/False`
- **实现细节**：
  - 每个方向用 `±40` 的步进在像素坐标网格上查找相邻棋子。
  - 通过遍历 `targert` 列表比较 `.location()` 是否等于目标坐标。

#### `point_value(pos, identify1, identify2)`

- **作用**：AI 的局部估值函数。对“如果在 `pos` 落子”进行评分，依据 8 个方向的邻近棋型模式加权（活四、死四、活三等）。
- **参数**：
  - `pos`：候选落子点（交点像素坐标）
  - `identify1`：当前评估方的棋子标识（白=1 或 黑=2）
  - `identify2`：对方棋子标识
- **返回**：整数分值（越大越好）
- **依赖**：大量调用 `get_point` 在某方向取偏移位置的棋盘状态。

#### `ai()`

- **作用**：AI 选点。分别计算：
  - **进攻**：假设自己落子（`identify1=1, identify2=2`）时每个空点的 `point_value`，取最大值点 `pos1`
  - **防守**：假设对手落子（`identify1=2, identify2=1`）时每个空点的 `point_value`，取最大值点 `pos2`
  - 最终比较 `max1` 与 `max2`，返回更需要的点（进攻更强则进攻，否则防守）。
- **返回**：选中的交点坐标 `(x, y)`
- **注意**：
  - 服务端里 AI 以 **白棋**身份落子（见主循环里 `Storn_White(ai())`）。

#### `get_point(pos, src, offset)`

- **作用**：给定一个起点 `pos=(x, y)`，在第 `src` 个方向上取 `offset` 步（每步 40 像素）的棋盘状态。
- **参数**：
  - `src`：1..8（对应 8 个方向向量）
  - `offset`：整数，可正可负
- **返回**：
  - 若越界：`5`（作为“边界/不可用”的哨兵值）
  - 否则：`map_chess[...]` 的值（0/1/2）
- **用途**：主要服务于 `point_value`（棋型评估）。

#### `init()`

- **作用**：初始化/重置棋盘 `map_chess`，把每个交点键 `"x|y"` 设为 `0`。
- **调用点**：
  - 程序启动
  - 再来一局（清空棋子列表后重置棋盘）

#### `main()`

- **作用**：程序入口与主循环。负责：
  - 创建窗口、加载资源、播放背景音乐
  - 维护对局状态（菜单选择、联机连接、轮到谁、是否结束、再来一局等）
  - 网络收发（作为服务端监听并接收客户端消息）
  - 鼠标事件处理（菜单与落子）
  - 人机模式调用 `ai()` 落子
  - 每帧绘制棋子与角标提示、判定胜负、刷新屏幕

---

### `gobang_service/storn.py`（棋子精灵类）

该文件定义了两个 pygame 精灵类，负责“棋子图片 + 坐标吸附 + 绘制矩形位置计算”。

#### `class Storn_Black(pygame.sprite.Sprite)`

- **`__init__(self, pos)`**
  - **作用**：加载黑棋图片 `image/storn_black.png`，保存鼠标原始 `pos`。
- **`location(self)`**
  - **作用**：把 `self.pos` 吸附到交点坐标（与主程序同阈值：20px）。
  - **返回**：`(pos_x, pos_y)`（若不在交点附近可能为 `None`）
- **`image_rect(self)`**
  - **作用**：将棋子图片的左上角对齐到交点中心（居中绘制）。
  - **返回**：用于 `screen.blit` 的 `(left, top)`。

#### `class Storn_White(pygame.sprite.Sprite)`

与 `Storn_Black` 对称，只是图片为 `image/storn_white.png`。

> 注意：服务端版本的 `Storn_White.location()` 默认 `pos_x/pos_y` 初始为 `0`，而不是 `None`。因此更推荐在主程序中使用 `snap_to_board` 先过滤无效落点（本项目已这样做）。

---

### `gobang_client/main.py`（客户端）

客户端与服务端主循环非常相似，但网络角色不同：

- 客户端主动 `connect` 到服务端
- 用 `Tkinter` 弹窗让用户输入服务端 IP
- 在“玩家 vs 玩家”时通过 socket 收发消息

函数含义与服务端基本一致，这里只列差异点：

#### `snap_to_board` / `draw_corner_marker`

与服务端同名同功能。

#### `is_empty(me)` / `get_point` / `point_value` / `ai()`

与服务端逻辑同构。

#### `iswin(targert)`

与服务端 `is_win` 同功能（命名不同，内部实现也基本一致）。

#### `main()`（含 Tkinter 子函数）

`main()` 内部定义了一个 GUI 函数用于输入 IP：

- **`gui()`**：创建 Tk 窗口、输入框、按钮
  - **`fun()`**：按钮回调。读取输入框 IP，尝试 `tcpclisock.connect((HOST, 21578))`，并在窗口中显示“已连接/连接失败”。

客户端中：

- 本地玩家在联机模式下默认先手（`is_play = True`）
- 本地玩家落子使用 `Storn_White`（白棋），对手落子使用 `Storn_Black`（黑棋）
- 接收消息后用 `eval(data)` 解析坐标并落子

---

### `gobang_client/storn.py`

与服务端版本类似，但 `location()` 每次都会重新生成 `x/y` 列表（功能正确但效率略低）。接口与 `screen.blit(i.image, i.image_rect())` 的使用方式一致。

---

### `gobang_service/corner_widget.py`（未使用）

这是一个 PyQt5 的 `QWidget`：

- `CornerWidget.paintEvent` 用 `QPainter` 画了一个 30×30 的红色角标框

由于主程序使用 pygame，没有 Qt 事件循环，因此它不会被调用；当前项目用 pygame 的 `draw_corner_marker` 实现了等价效果。

---

## 常见问题（Troubleshooting）

### 资源找不到（如 `FileNotFoundError: font/12345.TTF`）

请确保在对应目录下运行：

- 服务端：在 `gobang_service/` 目录执行 `python main.py`
- 客户端：在 `gobang_client/` 目录执行 `python main.py`

因为图片/字体/音频使用的是相对路径。

### 为什么不建议用 `eval`？

`eval` 会执行任意字符串表达式，有安全风险。真实项目建议改成 JSON（例如 `json.loads`）并做严格校验。本项目为教学/简化实现，使用 `eval` 解析 `(x, y)`。

---

## 你可以从哪里继续改进

- 把联机协议改为 JSON，并移除 `eval`
- 把 `map_chess` 从 `"x|y"` 字符串键改为 `(x, y)` 元组键
- 优化胜负判定（从 O(n²) 遍历改为基于 `map_chess` 的直接查表）
- 优化 AI 估值（加入禁手/更完整棋型/更深搜索）

