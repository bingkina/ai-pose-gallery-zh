# AI 角色四合一参考库

项目已部署到 Cloudflare Pages。[打开线上图库](https://ai-pose-gallery-zh-agv.pages.dev/)

## Codex 接入 MCP

本项目的 Pages 部署使用 `https://ai-pose-gallery-zh-agv.pages.dev/api/mcp`。服务采用 Streamable HTTP，公开只读，免 API Key。该域名的 `/mcp` 路径实测对初始化请求返回 HTTP 405。

先运行 `codex mcp get ai-pose-gallery` 检查配置。首次接入时执行以下命令，然后新开一个 Codex 对话。

```bash
codex mcp add ai-pose-gallery --url https://ai-pose-gallery-zh-agv.pages.dev/api/mcp
```

## 在对话中使用图库

用户要从本项目找图、查看详情或组合生图提示词时，优先调用 `ai-pose-gallery`。支持中文和英文检索，默认启用 SFW 筛选。用户要看图时，搜索传入 `include_preview: true`，每次最多附带 4 张缩略图。查看单张详情时用 `include_image: true`。

| 工具 | 用途 |
| --- | --- |
| `get_gallery_stats` | 查看图库数量、分类、姿势视角、服装来源和发型目录。 |
| `search_characters` | 按关键词、分类或风格找角色卡，获取穿搭描述和色卡。 |
| `search_poses` | 按动作和视角找姿势，返回白模图和深度图链接。用 `use_depth: true` 将深度图设为主图。 |
| `search_costumes` | 按来源、分类或关键词找服装，获取参考图和英文关键词。 |
| `search_portraits` | 按发型、发长或关键词找人像。 |
| `get_item_detail` | 用 `type` 和 `id` 查看单张详情、原图和同组视角。 |
| `compose_character_recipe` | 组合「角色卡 + 姿势」或「人像 + 服装 + 姿势」，按顺序返回原图链接和中英文提示词。 |
| `build_character_sheet_prompt` | 按 `outfit`、`lineup`、`studio` 或 `classic` 版式编写 2K 角色设定卡提示词。 |

### 对话示例

> 用 ai-pose-gallery 找 3 张国风雅韵角色卡和 3 张侧面坐姿深度图。每张都显示预览、名称和 ID，等我选好再组合。

用户选图后，按实际返回的 ID 调用 `compose_character_recipe`。按 `reference_images` 的顺序列出原图链接和用途，再给出 `prompt`。例如：

> 用角色卡 char_006 和姿势 full_single_P001_side 的深度图，按上传顺序列出原图链接，给我一段适合 GPT Image 的中文提示词。

MCP 返回参考图和提示词。用户要求生成成品图时，将选定的参考图和提示词交给图像生成工具。
