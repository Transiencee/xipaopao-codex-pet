# 新增桌宠约定

龙泡泡采用“一只桌宠一个独立运行包”的结构。新增桌宠时，不要修改其他桌宠的目录。

## 目录约定

为新桌宠选择唯一、稳定的小写 Pet ID，例如 `newpet`：

```text
pets/newpet/
├── pet.json
└── spritesheet.webp

previews/newpet/
├── contact-sheet.png
└── look-directions.png
```

运行目录中只放 Codex 安装所需的 `pet.json` 和 `spritesheet.webp`。展示图、动作预览或其他 QA 资料放进对应的 `previews/<pet-id>/`；不要放进安装目录。

## `pet.json` 最低要求

```json
{
  "id": "newpet",
  "displayName": "桌宠名称",
  "description": "一句简短描述。",
  "spriteVersionNumber": 2,
  "spritesheetPath": "spritesheet.webp"
}
```

目录名、`id` 和安装后的目录名必须一致。v2 图集应为 `1536 × 2288`，包含 8 列 × 11 行、单格 `192 × 208` 的完整动画帧。

## 发布前检查

1. 按 hatch-pet 流程完成 v2 图集验证和视觉 QA。
2. 确认 `pet.json` 与 `spritesheet.webp` 成对存在。
3. 将桌宠加入根目录 `README.md` 的桌宠目录。
4. 将运行文件的 SHA-256 加入根目录 `SHA256SUMS`。
5. 在仓库根目录执行 `shasum -a 256 -c SHA256SUMS`。
6. 提交前检查 `git diff --check` 和 `git status`。

## 安装命令模板

```bash
PET_ID="newpet"
PET_ROOT="${CODEX_HOME:-$HOME/.codex}/pets"
mkdir -p "$PET_ROOT"
cp -R "./pets/$PET_ID" "$PET_ROOT/"
```
