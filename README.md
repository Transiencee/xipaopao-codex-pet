# 夕泡泡（Xipaopao）— Codex v2 Pet

夕泡泡是一个面向 Codex Desktop 的非官方自定义动画 Pet。她采用圆滚贴纸风格，拥有清冷的橙色半垂眼、青绿色角与卷尾、红绳符牌，以及工作和审阅时使用的毛笔。

![夕泡泡完整动作预览](preview/contact-sheet.png)

## 兼容性

- Codex Desktop 自定义 Pet
- `spriteVersionNumber: 2`
- 8 列 × 11 行
- 单格尺寸：`192 × 208`
- 图集尺寸：`1536 × 2288`
- 透明 WebP 图集

当前 Codex 版本中，row 9–10 的16方向观察帧跟随 **Computer Use 虚拟光标**，不会跟随用户的真实系统鼠标。

## 文件结构

```text
xipaopao-codex-pet/
├── README.md
├── LICENSE.md
├── NOTICE.md
├── SHA256SUMS
├── preview/
│   ├── contact-sheet.png
│   └── look-directions.png
└── xipaopao/
    ├── pet.json
    └── spritesheet.webp
```

Codex 实际运行只需要 `xipaopao/` 文件夹中的两个文件。`preview/` 仅用于 GitHub 展示。

## 安装

### macOS / Linux

1. 下载并解压 Release，或者克隆仓库。
2. 将整个 `xipaopao` 文件夹复制到 Codex Pet 目录：

```bash
PET_ROOT="${CODEX_HOME:-$HOME/.codex}/pets"
mkdir -p "$PET_ROOT"
cp -R ./xipaopao "$PET_ROOT/"
```

3. 完全退出并重新打开 Codex。
4. 在 Codex 的 Pet/外观设置中选择“夕泡泡”。

如果目标位置已经存在 `xipaopao`，请先自行备份；上述命令可能合并或替换同名文件。

### Windows PowerShell

```powershell
$PetRoot = if ($env:CODEX_HOME) { Join-Path $env:CODEX_HOME "pets" } else { Join-Path $HOME ".codex\pets" }
New-Item -ItemType Directory -Force -Path $PetRoot | Out-Null
Copy-Item -Recurse -Force ".\xipaopao" $PetRoot
```

随后完全退出并重新打开 Codex，再在 Pet/外观设置中选择“夕泡泡”。Windows 上的自定义 Pet 可用性取决于当前 Codex Desktop 版本。

## 更新

备份现有目录后，用新版 `xipaopao/` 替换：

```text
~/.codex/pets/xipaopao/
```

重新启动 Codex 使缓存刷新。

## 卸载

退出 Codex，然后删除：

```text
~/.codex/pets/xipaopao/
```

再次打开 Codex，并选择其他 Pet。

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
| 9–10 | `look directions` | Computer Use 虚拟光标的16方向观察 |

## 校验

下载后可以检查 `spritesheet.webp` 的 SHA-256：

```bash
shasum -a 256 xipaopao/spritesheet.webp
```

结果应与仓库中的 `SHA256SUMS` 一致。

## English

Xipaopao is an unofficial custom animated pet for Codex Desktop. The runtime package is the `xipaopao/` directory containing `pet.json` and `spritesheet.webp`.

### Install on macOS or Linux

```bash
PET_ROOT="${CODEX_HOME:-$HOME/.codex}/pets"
mkdir -p "$PET_ROOT"
cp -R ./xipaopao "$PET_ROOT/"
```

Fully quit and reopen Codex, then select Xipaopao in the Pet/appearance settings.

### Install on Windows PowerShell

```powershell
$PetRoot = if ($env:CODEX_HOME) { Join-Path $env:CODEX_HOME "pets" } else { Join-Path $HOME ".codex\pets" }
New-Item -ItemType Directory -Force -Path $PetRoot | Out-Null
Copy-Item -Recurse -Force ".\xipaopao" $PetRoot
```

This package uses the Codex v2 `1536 × 2288` sprite atlas contract. In the current Codex implementation, rows 9–10 react to the Computer Use virtual cursor rather than the user's physical mouse.

## License and redistribution notice

The repository owner's original contributions are shared under [CC BY-NC-ND 4.0](LICENSE.md): attribution is required, commercial use is prohibited, and modified versions may not be distributed. The license does not cover the underlying character or other third-party intellectual property.

This repository is an unofficial fan-made custom Pet and is not affiliated with OpenAI or the owner of the underlying character/IP. See [NOTICE.md](NOTICE.md) before public redistribution.

## 许可与再分发

仓库所有者对本包所作的原创贡献采用 [CC BY-NC-ND 4.0](LICENSE.md) 内容许可：需要署名、禁止商业使用、不得分发修改版本。该许可不覆盖原角色或其他第三方知识产权。

本项目是非官方同人自定义 Pet，与 OpenAI 或原角色权利人不存在关联。公开再分发前请同时阅读 [NOTICE.md](NOTICE.md)。
