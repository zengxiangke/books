下面是 **《The Linux Command Line》第 1 章：What Is the Shell?** 的 **中文学习笔记（简明 + 深度理解）**，并在最后附上 **英文高级词汇表**（含中文释义），便于你做英文输入提升。

---

# 🧵 第 1 章学习笔记：什么是 Shell？

## 1. Shell 是什么？

* **Shell = 命令行界面**（CLI）
* 它是一个**接收键盘命令并把它交给操作系统执行的程序**。
* 大多数 Linux 发行版默认使用 **bash（Bourne-Again Shell）**，是对早期 Unix shell（sh）的增强替代。

📌 **类比（analogy 类比）**
可以把操作系统想象成一个工厂，而 Shell 是“接待员”，你（用户）把指令告诉 Shell，Shell 再通知“工厂内部”的系统去执行。

---

## 2. Terminal Emulator（终端模拟器）

在图形界面下，你无法直接看到 Shell，需要一个 **终端模拟器程序** 来“打开一个窗口”与 Shell 对话。

常见例子：

* **GNOME Terminal / Terminal**
* **Konsole**
* **iTerm2（macOS）**

它们的特点不同，但核心功能一样：提供一个窗口来运行 Shell。

---

## 3. Shell Prompt（Shell 提示符）

启动终端后，你会看到类似：

```
[me@linuxbox ~]$
```

含义：

* **me**：用户名
* **linuxbox**：主机名
* **~**：当前路径（~ = home 目录）
* **$**：普通用户提示符
* **#**：管理员（root）提示符

---

## 4. 尝试敲入命令（Your first keystrokes）

输入不存在的命令，Shell 会提示错误：

```
bash: kaekfjaeifj: command not found
```

Shell 会检查是否是可执行命令，不是则报错。

---

## 5. 命令历史（Command History）

按键：

* **↑**：回到上一条命令
* **↓**：返回下一条（或空白）

（历史记录默认保存最新的 1000 条）

---

## 6. 光标移动（Cursor Movement）

你可以用：

* **← →** 在命令行中移动光标、修改命令

这让编辑长命令非常方便。

---

## 7. 鼠标操作与复制粘贴技巧

* 在 Linux GUI 下，可以：

  * **选中即复制**（无需 Ctrl+C）
  * **中键粘贴**（或滚轮按下）

⚠️ **不要用 Ctrl+C / Ctrl+V**
在终端：

* **Ctrl+C = 中断程序**
* **Ctrl+V = literal insert（插入特殊字符）**

---

## 8. Focus（焦点行为）

桌面环境可能有两种焦点策略：

1. **Click-to-focus（点击获取焦点）**
2. **Focus follows mouse（鼠标经过即获得焦点）**

后者让复制粘贴更流畅（中键粘贴无需点击窗口）。

---

## 9. 试几个简单命令（Try some simple commands）

### `date`

查看当前时间：

```
$ date
```

### `cal`

查看本月日历：

```
$ cal
```

### `df`

查看磁盘剩余空间：

```
$ df
```

### `free`

查看内存使用情况：

```
$ free
```

这些命令都属于 Linux 基本命令集，非常常用。

---

## 10. 虚拟控制台（Virtual Consoles）

即使没有 GUI，系统也提供多个隐藏的命令行会话。

快捷键：

* **Ctrl + Alt + F1~F6**：切换到命令行界面
* **Alt + F7**：回到图形界面（GUI）

适用于服务器环境或 GUI 崩溃时故障排查。

---

## 11. 结束终端会话（Ending a session）

可使用：

* 关闭窗口
* 输入 `exit`
* 按下 **Ctrl + D**（EOF）

---

## 🚀 总结（Summing Up）

你已经学会了：

* 什么是 Shell
* 怎样打开终端
* 如何输入命令
* 使用历史、光标和 copy/paste
* 执行基础命令：date、cal、df、free
* 切换虚拟控制台
* 如何退出会话

第 1 章目标是：
**让你对 Linux 命令行环境不再陌生，敢于敲命令。**

---

 