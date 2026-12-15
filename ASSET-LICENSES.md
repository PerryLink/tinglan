# 桌宠素材许可清单（2026-11-16）

用户决定：**桌宠素材统一按 CC BY-NC-SA 4.0 分发；部分汀岚素材作者已在 Pixiv 事先声明 CC0（仅部分）。**

**CC0 来源（用户 2026-11-16 明确）**：<https://www.pixiv.net/users/131049875> 的相关美术素材，暂时**只有汀岚**这一角色的素材；猫/狗/人型/UI 不在此 CC0 范围。具体帖子/文件清单仍待作者补齐。CC0 不可撤回；本仓库对桌宠包按 NC-SA 分发，但下游仍可依原 CC0 主张权利。

| 资产 | 当前位置 | 当前声明 | 备注 |
|---|---|---|---|
| 汀岚角色定义/行为/台词 | `public/characters/tinglan/*` | CC BY-NC-SA 4.0（角色文本/设定） | 本包无 final 美术/音频；final art 见下方 2026-11-22 表；**部分美术 CC0（Pixiv 131049875，待逐文件映射）** |
| 猫/狗/珍珠占位包 | `public/assets/pet/*-placeholder/` | placeholder-only；桌宠包内按 CC BY-NC-SA 4.0 分发 | 程序化占位，不是 final art |
| 其他 `public/characters/*` | `public/characters/` | 各 `character.json.license` / README | 以文件声明为准 |
| 18 个 TTS WAV | 本公开子集**不存在**（私有主仓 `public/assets/voice/pet/`） | **未确认；不随生产包分发** | 见 `docs/legal/TTS-TERMS.md` |
| 第三方参考图/同人 | `art/_placeholder/refs/` | **禁止发布** | gitignored |
| 代码 | `src/**` | PolyForm Noncommercial 1.0.0 | 非 OSI 开源；商业需书面许可 |
| 游戏基座 | 私有仓/私有目录 | 不随桌宠公开仓发布 | 保持私有 |

## 待作者确认

1. 哪些具体文件属于 Pixiv CC0 声明（列出 URL/日期/文件清单）；
2. CC0 文件是否仍希望以 CC0 分发（而非 NC-SA）；
3. 第三方字体/图标/音频是否清理（当前字体 0、TTS 待确认）；
4. 若未来商业化：CC BY-NC-SA 美术不能进付费包，需清权/换图/单独书面许可。

本清单不是法律意见；`LICENSE-ART` 是项目声明，律师审查暂缓（用户 2026-11-16 决定）。

## 2026-11-22 汀岚 final art

| 资产 | 当前位置 | 当前声明 | 备注 |
|---|---|---|---|
| 汀岚动画（human） | `public/assets/pet/anim/human/` | CC BY-NC-SA 4.0（final art） | 29 tags / 141 帧（含 12-tag 兼容别名）；AI 底稿 + 脚本精修；见 `docs/ART-REBUILD-2026-11-22.md` |
| 汀岚角色契约（anim） | `public/characters/pet-tinglan-anim/` | CC BY-NC-SA 4.0（角色文本/设定） | character/behavior/regions；bbox 已按 final art 校准 |

> 模型许可未核实（MiniMax-H3-Image，本地）；商用前由 owner 复核。cat/dog/pearl 占位包保留 placeholder-only 声明。
