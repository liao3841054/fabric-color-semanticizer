# FabricColor Semanticizer

**面料颜色语义化工具**：使用 OpenAI Chat Completions，将颜色文本或一条颜色 JSON 记录转换为统一、可检索的五字段 JSON。

项目同时提供 **Python** 和 **PHP** 两个版本，二者采用相同的字段、枚举和判断规则。

## 1. 解决的问题

面料颜色数据中常见以下情况：

- `color_name_cn` 保存的是“大样、1、2、3”等内部色卡编号；
- `color_name_en` 保存的是 Pantone 编号，而不是英文颜色名称；
- 已有 Pantone、RGB/HEX 数据，但缺少可供自然语言搜索使用的颜色语义。

本工具用于补全或修正：

```json
{
  "color_family": "blue",
  "lightness": "dark",
  "chroma": "medium",
  "color_name_cn": "深蓝色",
  "color_name_en": "Dark Blue"
}
```

其中：

- `color_name_cn`、`color_name_en`：用于展示，并回写现有名称字段；
- `color_family`、`lightness`、`chroma`：用于 Agent 调用和数据库检索；
- 原始 `pantoneC`、`pantoneTpg`、`pantoneTcx`、`rgb` 等字段应继续保留。

## 2. 输入与输出

### 输入

脚本接收两个业务参数：

- `color_text`：颜色文本，或完整颜色记录序列化后的 JSON 文本；
- `language`：输入语言，例如 `zh-CN`、`en-US`、`auto`。

推荐传入完整记录：

```json
{
  "color_name_cn": "1",
  "color_name_en": "2161 C",
  "pantoneC": "2161 C",
  "pantoneTpg": "19-4048",
  "pantoneTcx": "19-4245TCX",
  "rgb": "#1F5B87"
}
```

### 输出

固定输出五个字段：

```json
{
  "color_family": "blue",
  "lightness": "dark",
  "chroma": "medium",
  "color_name_cn": "深蓝色",
  "color_name_en": "Dark Blue"
}
```

## 3. 字段枚举

### `color_family`

```text
white, black, gray,
red, red_orange, orange, yellow_orange, yellow,
yellow_green, green, blue_green, cyan, cyan_blue,
blue, blue_purple, purple, red_purple, pink,
brown, beige, unknown
```

### `lightness`

```text
light, medium, dark, unknown
```

### `chroma`

```text
low, medium, high, unknown
```

简单理解：

```text
color_family = 什么颜色
lightness    = 浅、正常还是深
chroma       = 灰柔、正常还是鲜艳
```

## 4. 环境变量

复制示例配置：

```bash
cp .env.example .env
```

脚本直接读取系统环境变量；不会自动读取 `.env` 文件。

```bash
export OPENAI_API_KEY="你的 API Key"
export OPENAI_MODEL="gpt-5.6-luna"
```

`OPENAI_BASE_URL` 为可选项，用于接入兼容网关。

## 5. Python 版本

### 环境要求

- Python 3.10+
- `openai`
- `pydantic` 2.x

### 安装

```bash
python -m pip install -r requirements.txt
```

### 命令行调用

```bash
python color_semantic.py \
  --text "深灰蓝色" \
  --language "zh-CN" \
  --pretty
```

传入完整颜色记录：

```bash
cat examples/input.json | \
  python color_semantic.py --language "zh-CN" --pretty
```

### Python 代码调用

```python
import json
from color_semantic import semanticize_color

color_record = {
    "color_name_cn": "1",
    "color_name_en": "2161 C",
    "pantoneC": "2161 C",
    "pantoneTpg": "19-4048",
    "pantoneTcx": "19-4245TCX",
    "rgb": "#1F5B87",
}

result = semanticize_color(
    color_text=json.dumps(color_record, ensure_ascii=False),
    language="zh-CN",
)

print(result)
```

## 6. PHP 版本

### 环境要求

- PHP 8.1+
- PHP cURL 扩展
- 不需要 Composer 或第三方 SDK

### 命令行调用

```bash
php color_semantic.php \
  --text="深灰蓝色" \
  --language="zh-CN" \
  --pretty
```

传入完整颜色记录：

```bash
cat examples/input.json | \
  php color_semantic.php --language="zh-CN" --pretty
```

### PHP 代码调用

```php
<?php

require_once __DIR__ . '/color_semantic.php';

$colorRecord = [
    'color_name_cn' => '1',
    'color_name_en' => '2161 C',
    'pantoneC' => '2161 C',
    'pantoneTpg' => '19-4048',
    'pantoneTcx' => '19-4245TCX',
    'rgb' => '#1F5B87',
];

$result = semanticizeColor(
    colorText: json_encode(
        $colorRecord,
        JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES
    ),
    language: 'zh-CN',
);

print_r($result);
```

## 7. 数据库回写示例

模型结果校验通过后，只更新两个现有名称字段和三个新增字段：

```sql
UPDATE fabric_color
SET
    color_name_cn = :color_name_cn,
    color_name_en = :color_name_en,
    color_family = :color_family,
    lightness = :lightness,
    chroma = :chroma
WHERE color_id = :color_id;
```

建议增加联合索引：

```sql
CREATE INDEX idx_fabric_color_semantic
ON fabric_color (color_family, lightness, chroma);
```

Agent 搜索时只需提交：

```json
{
  "color_family": "blue",
  "lightness": "dark",
  "chroma": "medium"
}
```

对应查询：

```sql
SELECT *
FROM fabric_color
WHERE color_family = :color_family
  AND lightness = :lightness
  AND chroma = :chroma
LIMIT 100;
```

## 8. 处理原则

1. 推荐优先传入 RGB/HEX，其次使用明确的中英文颜色名和 Pantone 信息。
2. “大样、1、2、3”等仅视为内部编号，不作为颜色名称。
3. 完全缺少有效颜色信息时返回 `unknown`，避免强行编造。
4. 同一批数据应固定模型版本、提示词版本和枚举规则。
5. 全量写库前先抽样复核；模型输出适合语义检索，不替代专业实物测色。

## 9. 项目文件

```text
fabric-color-semanticizer/
├── README.md
├── .env.example
├── requirements.txt
├── color_semantic.py
├── color_semantic.php
└── examples/
    ├── input.json
    └── expected-output.json
```
