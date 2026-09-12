# 个人主页

[minghaoguo20.github.io](https://minghaoguo20.github.io)

首次 clone 要带上子模块：

```bash
git clone --recurse-submodules git@github.com:minghaoguo20/minghaoguo20.github.io.git
```

已经 clone 过、但还没有子模块时：

```bash
git submodule update --init --recursive
```

GitHub Pages 用 `.github/workflows/pages.yml` 发布，checkout 时不拉 Overleaf 子模块。仓库 Settings → Pages → Source 需选 **GitHub Actions**。
