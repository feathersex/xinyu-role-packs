# 新余四中·催眠APP 拓展角色仓库

本仓库用于为《新余四中·催眠APP v4.4》提供**云端拓展角色包**。
以后想新增拓展角色、调整星光点定价、修改人设或更新立绘，**只需要更新本仓库并推送到 GitHub**，无需重新打包或重新导入角色卡。

## 一、首次上传到 GitHub（3 分钟搞定）

1. 在 GitHub 上新建一个 **Public（公开）** 仓库，例如：`xinyu-role-packs`（不要勾选私有，否则 jsDelivr 加速节点无法拉取）。
2. 把本文件夹里的全部文件（`index.json`、`.nojekyll`、`README.md`、`packs/`、`assets/`）上传或 `git push` 到仓库的 `main` 分支：
   ```bash
   git init
   git branch -M main
   git add .
   git commit -m "init: xinyu role packs"
   git remote add origin https://github.com/你的用户名/xinyu-role-packs.git
   git push -u origin main
   ```
3. 打开 SillyTavern → 打开悬浮手机 → 进入 **邂逅 → 设置 → 云端拓展角色仓库**：
   - 输入框填入 `你的用户名/xinyu-role-packs`（直接粘贴 GitHub 仓库完整网址也行）；
   - 点击 **保存并同步**。
   - 同步成功后，云端角色包会自动缓存在浏览器本地（IndexedDB），平时临时断网也能继续玩已同步的包。

> **关于国内访问速度与更新生效**：手机前端会自动先向 GitHub 查询最新提交哈希，再依次通过 `testingcf.jsdelivr.net` → `fastly.jsdelivr.net` → `gcore.jsdelivr.net` → `cdn.jsdelivr.net` → `raw.githubusercontent.com` 拉取，兼顾国内秒开速度与推送后立刻生效。

## 二、目录结构说明

```text
xinyu-role-packs/
├── index.json                      ← 仓库总清单（登记所有角色包）
├── .nojekyll                       ← 防止 GitHub Pages 忽略文件
├── packs/
│   ├── orjenrn-role-pack.json      ← 新余四中·两位母亲角色包（沈美织、温皋月，定价 8）
│   ├── wangfeng-role-pack.json     ← 新余学院·大学城角色包（俞纱绫、林佳惠、柳柚，定价 12）
│   └── xinyu-arts-duo-pack.json    ← 新余四中·艺体双姝角色包（珞珈、芳泽霞，定价 10）
└── assets/
    ├── shen-meizhi.webp
    ├── wen-gaoyue.webp
    ├── yu-shaling.webp
    ├── lin-jiahui.webp
    └── liu-you.webp
```

## 三、以后怎么给珞珈/芳泽霞补立绘，或新增更多拓展角色？

### 1. 给已有角色加立绘（例如给珞珈加图）
1. 把立绘转成 `.webp` 或 `.png` 放进 `assets/`（建议用纯英文/拼音文件名，如 `assets/luojia.webp`）。
2. 打开 `packs/xinyu-arts-duo-pack.json`，把珞珈的 `"image"`、`"imageDataUrl"` 改成 `"assets/luojia.webp"`，`"images"` 改成 `["assets/luojia.webp", "", "", ""]`（如果有多张皮肤图，最多可填 4 张）。
3. 推送到 GitHub 后，在酒馆手机「邂逅 → 设置」点 **立即刷新** 即可。

### 2. 新增一个全新角色包
1. 在 `packs/` 下复制任意一个 `.json` 改名，例如 `packs/my-new-pack.json`；
2. 修改里面的 `id`（全局唯一英文 ID）、`name`、`intro`、`price`（合包星光点定价）以及 `roles` 数组；
3. 打开根目录 `index.json`，在 `"packages"` 数组里加上一条记录：
   ```json
   {
     "id": "my-new-pack",
     "name": "我的新角色包",
     "path": "packs/my-new-pack.json",
     "version": "1.0.0",
     "price": 10
   }
   ```
4. 推送到 GitHub，在手机「邂逅 → 设置」点 **立即刷新** 即可上线。
