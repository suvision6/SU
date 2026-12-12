# 批量交付样例（两镜示例）

本文件演示从同一份 `prompt_text` 派生四列表格、JSON 与独立 TXT 的最小结构。

## 1. 四列表格列名示例

| 组号 | 对应源镜 | 预计时长（秒） | 执行 Prompt（同源 `prompt_text`） |
| :--- | :--- | ---: | :--- |
| `G01` | `01、02` | `7` | （完整纯正文，不含画幅/时长参数与 `【未采用素材】`） |

## 2. 同源 JSON 结构与 `context.boundaries` 示例

```json
{
  "group_id": "G01",
  "source_shots": ["01", "02"],
  "duration_seconds": 7,
  "context": {
    "boundaries": [
      {"after_shot": "02", "kind": "semantic_end", "reason": "本段对峙收束，转入下一独立事项"}
    ]
  },
  "excluded_assets_outside_prompt": ["EN-04（静态全景氛围图，本组未采用）"],
  "prompt_text": "【生成目标】...\n【镜头脚本】\nCut 1｜0-3秒 ...\nCut 2｜3-7秒 ..."
}
```

## 3. 独立 TXT 派生原则
- `G01.txt` 与上方 JSON 的 `prompt_text` 以及四列表格第 4 列逐字一致。
- `excluded_assets_outside_prompt` 与执行参数（画幅、分辨率、帧率、声音开关）仅保存在 JSON 或提交说明里，不写入 `G01.txt`。
