# ptree - 目录树显示工具

一个简洁高效的目录树结构显示工具，支持自定义深度、排除文件、筛选类型及多语言切换，帮助你快速可视化目录结构。

> [基于 hubertfus/ptree 开发 ](https://github.com/hubertfus/ptree) 原README文件 -> `README_bak.md`

## 功能特点

- **多语言支持**：内置中英文双语，可通过配置默认语言
- **颜色区分**：目录和文件以不同颜色显示（需安装 colorama）
- **灵活筛选**：支持按文件类型筛选（如仅显示`.txt`、`.py`文件）
- **配置持久化**：保存默认颜色模式和语言设置到配置文件
- **友好交互**：Ctrl+C 中断时可选择继续或终止，错误提示清晰
- **跨平台兼容**：自动适配 Windows、Linux 和 macOS 的控制台编码

## 安装说明

### 从源码安装

1. 克隆或下载本项目：

   ```bash
   git clone https://github.com/yourusername/ptree.git
   cd ptree
   ```

2. 安装依赖(任选其一)：

   ```bash
   pip install colorama  # 单独安装颜色依赖
   # 或通过依赖文件安装
   pip install -r requirements.txt
   # 或者你足够仔细，已经看到了uv相关的文件，如果你也在使用uv，那么当然可以使用uv sync直接快速同步环境
   ```


## 使用方法

### 基本用法

```bash
# 显示当前目录的目录树（默认深度3）
python ptree.py

# 显示指定目录的目录树
python ptree.py /path/to/directory
```

### 进阶示例

```bash
# 显示指定目录，深度为2，排除.git和__pycache__，只显示.py文件
python ptree.py /path/to/project -d 2 -e .git __pycache__ -t py

# 禁用颜色，显示当前目录所有层级（深度不限）
python ptree.py -d 0 -n

# 临时切换为英文显示，并设置默认语言为英文
python ptree.py -l en --set-lang en
```

### 常用参数

| 参数              | 说明                             | 示例                                            | 默认值         |
| ----------------- | -------------------------------- | ----------------------------------------------- | -------------- |
| `-d, --depth`     | 设置最大遍历深度（0 表示无限制） | `python ptree.py -d 2`（只显示 2 层）           | 3              |
| `-e, --exclude`   | 排除指定名称的文件 / 目录        | `python ptree.py -e __pycache__ .git`           | 无（不排除）   |
| `-t, --types`     | 只显示指定类型的文件             | `python ptree.py -t py txt`（只显示.py 和.txt） | 无（全部显示） |
| `-n, --no-color`  | 禁用颜色显示（使用文本标识）     | `python ptree.py -n`                            | 否（默认启用） |
| `-c, --set-color` | 设置默认颜色模式（on/off）       | `python ptree.py -c off`（默认禁用颜色）        | on             |
| `-l, --set-lang`  | 设置默认语言（zh/en）            | `python ptree.py -l en`（默认英文）             | zh             |
| `-v, --version`   | 显示版本信息                     | `python ptree.py -v`                            | -              |

## 示例输出

运行 `python ptree.py ./demo -d 2 -t py txt` 可能的输出：

```plaintext
demo/
├─ docs/
│  ├─ [文件] README.txt
│  └─ [目录] examples/
└─ src/
   ├─ [文件] main.py
   └─ [文件] utils.py
```

> 说明：
>
> - 颜色模式下：目录显示为蓝色，文件显示为白色（可随终端主题调整）
> - 禁用颜色（`-n`）时：通过`[目录]`和`[文件]`文本标识区分

## 配置文件

配置文件用于保存默认设置，路径如下：

- Windows：`C:\Users\<用户名>\.ptree\config.json`
- Linux/macOS：`~/.ptree/config.json`

内容示例及说明：

```json
{
  "use_color": true,  // 是否默认启用颜色（true/false）
  "language": "zh"    // 默认语言（zh/en）
}
```

> 注意：命令行参数（如`-n`或`-l en`）会临时覆盖配置文件中的设置，`--set-color`和`--set-lang`则会永久修改配置。

## 注意事项

- Windows 系统若颜色显示异常，可按程序提示修改注册表启用 ANSI 支持
- 无 colorama 库时会自动降级为文本标识模式（[目录]/[文件]）
- 目录遍历遇到权限问题时会显示`[权限不足]`提示，不中断程序
- 特殊字符（如空格、中文）目录名会自动兼容处理，无需额外转义

## 常见问题（FAQ）

1. **Q：Windows 下颜色显示乱码？**

   A：除修改注册表外，可尝试在命令行中先执行  `chcp 65001` 切换为 UTF-8 编码。 

2. **Q：如何显示隐藏文件（如 .gitignore）？**

   A：默认显示所有文件（包括隐藏文件），若需排除可通过 `-e` 参数（如 `python ptree.py -e .gitignore`）。 

3. **Q：遍历大目录时卡顿？**

   A：建议通过 `-d` 限制深度，或用 `-e` 排除大型无关目录（如 `node_modules`、`venv`）。 

4. **Q：配置文件修改后不生效？**

   A：请检查文件格式是否为 valid JSON（注意逗号、引号语法），无效配置会自动使用默认值。

## 贡献指南

欢迎提交 Issue 或 PR 改进工具！提交前请确保：

1. 代码符合 PEP 8 规范
2. 新增功能需补充测试用例
3. 文档（如 README、参数说明）同步更新

## 许可证

本项目采用`LICENCE`开源，详见 `LICENSE`文件。




