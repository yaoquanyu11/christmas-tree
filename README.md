# Christmas Tree v17.6

单文件 3D 粒子圣诞树，纯 Canvas + WebAudio 实现，无任何外部依赖、无网络请求，可直接托管到 GitHub Pages。

## 文件说明

| 文件 | 用途 |
| --- | --- |
| `index.html` | 全部内容（页面、样式、脚本、合成的圣诞铃声） |

## 本地查看

双击 `index.html` 即可；也可以在本目录起一个静态服务：

```powershell
python -m http.server 8080
# 然后浏览器打开 http://localhost:8080
```

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库，例如 `christmas-tree`，可见性选 Public。
2. 上传 `index.html` 到仓库根目录（网页端 Add file → Upload files 也可以）。
3. 仓库 → Settings → Pages → Build and deployment
   - Source 选 `Deploy from a branch`
   - Branch 选 `main`，目录选 `/ (root)`，Save。
4. 等 1 分钟左右，访问：

```
https://<你的用户名>.github.io/christmas-tree/
```

### 用命令行推送（可选）

```bash
git init
git add index.html README.md
git commit -m "feat: christmas tree v17.6"
git branch -M main
git remote add origin https://github.com/<用户名>/christmas-tree.git
git push -u origin main
```

## 交互

- 自动缓慢旋转，**拖动**可手动旋转 / 上下调整视角，松手后有惯性。
- **点击**画面任意位置放烟花。
- 右上角 `♪` 按钮：WebAudio 实时合成的《Jingle Bells》铃声，可开关。

## 实现要点

- 螺旋粒子按 `u` 参数沿锥面分布，叠加分层起伏形成树枝圈；内部再补体积点，避免看起来像一张纸。
- 视角投影为手写透视：先绕 Y 轴旋转，再做 X 轴俯仰，最后 `fov / depth` 缩放。
- 所有光点用预渲染的径向渐变精灵 `drawImage` 绘制，配合 `globalCompositeOperation = "lighter"` 做辉光，避免逐帧 `shadowBlur` 的性能开销。
- 树冠剪影用投影后的锥体轮廓加 `filter: blur()` 软化成暗部，让形状可读。
- 适配 `devicePixelRatio`（上限 2）与窗口缩放；移动端自动减少雪片数量。