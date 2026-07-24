# 基础 Prompt 模板

## 原始锚点 prompt（固定视觉语法，不要偏离）

```
A colossal hand gripping an enormous vintage fountain pen, captured in vertical portrait format (9:16), writing on endless textured paper that fills the frame. Where the ink flows, the story of [BOOK_NAME] bursts into vivid life — [SCENES]. The miniature world cascades downward across the page as the pen moves, characters frozen mid-story, ink still wet at the edges where they emerge. Extreme close-up of the enormous pen nib touching paper, ink bleeding into fiber, fingertips with visible skin texture. Warm amber and soft golden light raking across the paper surface, deep shadows, cinematic depth of field, magical realism, hyper-detailed, photorealistic, 8K, --ar 9:16
```

## 可调参数替换表

| 占位符/位置 | 变量 | 选项 |
|---|---|---|
| "vintage fountain pen" | 书写工具 | vintage fountain pen / antique quill pen with feather / traditional Chinese calligraphy brush |
| "Warm amber and soft golden light" | 光线基调 | Warm amber and soft golden light / cool pale moonlight / soft misty morning light |
| "cascades downward across the page" | 展开方向 | cascades downward across the page / radiates outward from the nib in concentric ripples / flows along a winding diagonal river across the page |
| "endless textured paper" | 纸张质感 | endless textured watercolor paper / aged parchment paper with visible fiber / yellowed antique book page |
| "fingertips with visible skin texture" | 手部呈现范围 | fingertips with visible skin texture / hand and wrist with visible skin texture and rolled-up sleeve |

## 拼装说明

1. [BOOK_NAME] 替换为作品名（英文或保留原文均可，取决于生成工具对中文的支持程度，如效果不佳建议用英文译名）
2. [SCENES] 替换为阶段一确认的场景组合，每个场景用具体细节描述（材质、颜色、姿态），不要写成情节概括。例如：
   - 差：「一只狐狸」
   - 好：「a small silver-grey fox with pointed ears sitting patiently, mid-transformation from wild to tame」
3. 场景之间用分号或逗号连接，控制在 3~5 个，避免堆砌过多导致画面拥挤
4. 如需输出多个变体，保持 [BOOK_NAME] 和 [SCENES] 不变，只替换参数表中的 1 项做对比（例如只换光线，或只换书写工具），方便用户 A/B 对比而不是每次都全部推翻重来
