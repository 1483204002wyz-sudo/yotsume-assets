# 《四目神 -再会-》GitHub 图床素材包

将本文件夹内的 `cg/` 和 `scene/` 两个目录直接上传到你的 **公开（Public）GitHub 仓库根目录**（默认分支 `main`）即可。

## 目录结构（共 34 张高清 WebP）
- `cg/`：17 张 2K 超清剧情 CG（`1408×2048`，已移除无触发场景的 04 封面图）
- `scene/`：17 张 1.2 同款 `2:1` 宽幅高清场景小图（`1600×741`）

## 上传后如何接入角色卡
上传完成后，把你的仓库地址（例如 `https://github.com/你的用户名/yotsume-assets`）直接发给我即可一键绑定并重打包极速瘦身卡；
或者手动在酒馆助手脚本 `[UI] 四目神全局书卷底纹与高清图库挂载` 顶部修改：
```js
const REMOTE_CDN_BASE = 'https://testingcf.jsdelivr.net/gh/你的用户名/yotsume-assets@main';
const REMOTE_CDN_FALLBACK = 'https://cdn.jsdelivr.net/gh/你的用户名/yotsume-assets@main';
```
