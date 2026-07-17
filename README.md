# 龙泡泡（Longpaopao）— Codex Pets

龙泡泡是一个收录个人制作 Codex Desktop 动画桌宠的非官方同人项目。每只桌宠都有独立、可直接安装的运行包。当前收录夕泡泡、年泡泡和令泡泡。

## 桌宠目录

| 桌宠 | Pet ID | 风格与特点 | 安装包 |
| --- | --- | --- | --- |
| 夕泡泡 | `xipaopao` | 圆滚贴纸风格；清冷橙色半垂眼、青绿色角与卷尾；工作和审阅时使用毛笔 | [`pets/xipaopao`](pets/xipaopao) |
| 年泡泡 | `nianpaopao` | 暖橙白配色的圆滚龙；率性顽皮，工作时挥锤冶铸 | [`pets/nianpaopao`](pets/nianpaopao) |
| 令泡泡 | `lingpaopao` | 淡紫色四足圆滚龙；携酒葫芦，神态洒脱悠然 | [`pets/lingpaopao`](pets/lingpaopao) |

![夕泡泡完整动作预览](previews/xipaopao/contact-sheet.png)

![年泡泡完整动作预览](previews/nianpaopao/contact-sheet.png)

![令泡泡完整动作预览](previews/lingpaopao/contact-sheet.png)

## 项目结构

```text
longpaopao/
├── README.md
├── ADDING_PETS.md
├── LICENSE.md
├── NOTICE.md
├── SHA256SUMS
├── pets/
│   ├── xipaopao/{pet.json,spritesheet.webp}
│   ├── nianpaopao/{pet.json,spritesheet.webp}
│   └── lingpaopao/{pet.json,spritesheet.webp}
└── previews/
    ├── xipaopao/{contact-sheet.png,look-directions.png}
    ├── nianpaopao/{contact-sheet.png,look-directions.png}
    └── lingpaopao/{contact-sheet.png,look-directions.png}
```

`pets/<pet-id>/` 只保存 Codex 实际运行需要的文件，`previews/<pet-id>/` 保存 GitHub 展示和视觉检查图片。以后每只新桌宠都使用自己的 `<pet-id>` 子目录，互不覆盖。

## 安装桌宠

选择一个 Pet ID：`xipaopao`、`nianpaopao` 或 `lingpaopao`。以下示例安装年泡泡。

### macOS / Linux

克隆或下载仓库后，在仓库根目录执行：

```bash
PET_ID="nianpaopao"
PET_ROOT="${CODEX_HOME:-$HOME/.codex}/pets"
mkdir -p "$PET_ROOT"
cp -R "./pets/$PET_ID" "$PET_ROOT/"
```

完全退出并重新打开 Codex，然后在 Pet/外观设置中选择对应桌宠。如果目标位置已经存在同名 Pet ID，请先自行备份。

### Windows PowerShell

```powershell
$PetId = "nianpaopao"
$PetRoot = if ($env:CODEX_HOME) { Join-Path $env:CODEX_HOME "pets" } else { Join-Path $HOME ".codex\pets" }
New-Item -ItemType Directory -Force -Path $PetRoot | Out-Null
Copy-Item -Recurse -Force ".\pets\$PetId" $PetRoot
```

随后完全退出并重新打开 Codex，再在 Pet/外观设置中选择对应桌宠。Windows 上的自定义 Pet 可用性取决于当前 Codex Desktop 版本。

## 更新与卸载

更新时，备份现有目录后，用仓库中的新版目录替换：

```text
~/.codex/pets/<pet-id>/
```

卸载时退出 Codex，删除上述目录，再重新打开 Codex 并选择其他 Pet。

## 兼容性

- Codex Desktop 自定义 Pet
- `spriteVersionNumber: 2`
- 8 列 × 11 行
- 单格尺寸：`192 × 208`
- 图集尺寸：`1536 × 2288`
- 透明 WebP 图集

当前 Codex 版本中，row 9–10 的 16 方向观察帧跟随 **Computer Use 虚拟光标**，不会跟随用户的真实系统鼠标。

## 动作对应

| Row | 状态 | 触发场景 |
| ---: | --- | --- |
| 0 | `idle` | 空闲、其他动作结束 |
| 1 | `running-right` | 向右拖动 Pet |
| 2 | `running-left` | 向左拖动 Pet |
| 3 | `waving` | 首次唤醒问候 |
| 4 | `jumping` | 鼠标悬停 Pet |
| 5 | `failed` | 任务失败或受阻 |
| 6 | `waiting` | 等待批准、权限或用户输入 |
| 7 | `running` | Codex 正在处理任务；毛笔出现 |
| 8 | `review` | 有待查看的完成结果；毛笔出现 |
| 9–10 | `look directions` | Computer Use 虚拟光标的 16 方向观察 |

## 新增桌宠

新增桌宠时请使用唯一、稳定的小写 Pet ID，并同时加入运行包、预览图和校验值。具体约定见 [ADDING_PETS.md](ADDING_PETS.md)。

## 文件校验

在仓库根目录执行：

```bash
shasum -a 256 -c SHA256SUMS
```

## English

Longpaopao is an unofficial collection of fan-made animated pets for Codex Desktop. It currently includes Xipaopao, Nianpaopao, and Lingpaopao. Each pet has an independent installable package under `pets/<pet-id>/`, while visual previews live under `previews/<pet-id>/`.

To install a pet on macOS or Linux, choose `xipaopao`, `nianpaopao`, or `lingpaopao` as `PET_ID`:

```bash
PET_ID="nianpaopao"
PET_ROOT="${CODEX_HOME:-$HOME/.codex}/pets"
mkdir -p "$PET_ROOT"
cp -R "./pets/$PET_ID" "$PET_ROOT/"
```

Fully quit and reopen Codex, then select the pet in the Pet/appearance settings.

## License and redistribution notice

The repository owner's original contributions are shared under [CC BY-NC-ND 4.0](LICENSE.md): attribution is required, commercial use is prohibited, and modified versions may not be distributed. The license does not cover underlying characters or other third-party intellectual property.

This repository is an unofficial fan-made custom Pet collection and is not affiliated with OpenAI or the owners of the underlying characters/IP. See [NOTICE.md](NOTICE.md) before public redistribution.

## 许可与再分发

仓库所有者对本项目所作的原创贡献采用 [CC BY-NC-ND 4.0](LICENSE.md) 内容许可：需要署名、禁止商业使用、不得分发修改版本。该许可不覆盖原角色或其他第三方知识产权。

本项目是非官方同人自定义 Pet 合集，与 OpenAI 或原角色权利人不存在关联。公开再分发前请同时阅读 [NOTICE.md](NOTICE.md)。
