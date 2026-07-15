# 游小侠 · Youxia — Codex Pet

> 中文 | [English](#english)

游小侠是知名旅游公司游侠客的吉祥物。这个项目将游小侠制作成了 Codex v2 动画宠物，包含 9 组标准状态动画和 16 个环视方向。

![游小侠动作预览](preview.png)

## 中文

### 动画亮点

- 工作中：坐在电脑前专注打字
- 失败：被雷劈后逐渐灰飞烟灭
- 完整支持 Codex v2：9 组状态动画、16 个环视方向

| 工作中 | 失败 |
| --- | --- |
| ![工作动画](previews/running.gif) | ![失败动画](previews/failed.gif) |

### 拉取并安装

```bash
git clone https://github.com/kim-wing/youxiaoxia-codex-pet.git
mkdir -p ~/.codex/pets/youxiaoxia
cp youxiaoxia-codex-pet/youxiaoxia/pet.json youxiaoxia-codex-pet/youxiaoxia/spritesheet.webp ~/.codex/pets/youxiaoxia/
```

重新打开 Codex，然后在宠物选择中启用“游小侠”。

### 更新到最新版

```bash
git -C youxiaoxia-codex-pet pull
cp youxiaoxia-codex-pet/youxiaoxia/pet.json youxiaoxia-codex-pet/youxiaoxia/spritesheet.webp ~/.codex/pets/youxiaoxia/
```

### ZIP 安装

从仓库下载 `youxiaoxia-codex-pet-v2.zip`，解压后将 `youxiaoxia` 文件夹复制到 `~/.codex/pets/youxiaoxia`。

### 文件说明

- `youxiaoxia/pet.json`：宠物清单，使用 `spriteVersionNumber: 2`
- `youxiaoxia/spritesheet.webp`：`1536 × 2288` 动画图集
- `preview.png`：完整动作与方向预览
- `previews/failed.gif`：失败动画预览
- `previews/running.gif`：工作动画预览

---

## English

Youxia is the mascot of Youxiake, a well-known travel company in China. This project turns Youxia into a Codex v2 animated pet with nine standard state animations and sixteen look directions.

### Animation highlights

- Working: sits at a computer and types with focus
- Failed: gets struck by lightning and gradually disintegrates into ash
- Full Codex v2 support: 9 state animations and 16 look directions

### Clone and install

```bash
git clone https://github.com/kim-wing/youxiaoxia-codex-pet.git
mkdir -p ~/.codex/pets/youxiaoxia
cp youxiaoxia-codex-pet/youxiaoxia/pet.json youxiaoxia-codex-pet/youxiaoxia/spritesheet.webp ~/.codex/pets/youxiaoxia/
```

Restart Codex, then select “游小侠” from the pet picker.

### Update to the latest version

```bash
git -C youxiaoxia-codex-pet pull
cp youxiaoxia-codex-pet/youxiaoxia/pet.json youxiaoxia-codex-pet/youxiaoxia/spritesheet.webp ~/.codex/pets/youxiaoxia/
```

### ZIP installation

Download `youxiaoxia-codex-pet-v2.zip`, extract it, and copy the included `youxiaoxia` folder to `~/.codex/pets/youxiaoxia`.

### Package contents

- `youxiaoxia/pet.json`: Codex pet manifest with `spriteVersionNumber: 2`
- `youxiaoxia/spritesheet.webp`: `1536 × 2288` animation atlas
- `preview.png`: complete animation and direction preview
- `previews/failed.gif`: failed-animation preview
- `previews/running.gif`: working-animation preview
