# image-hosting

个人通用图床。图片按项目/文章分目录存放，通过 jsDelivr CDN 引用，内外网均可访问。

## 用法

把图片放进对应目录后，按下面格式引用（`@main` 跟随主分支最新内容，jsDelivr 缓存约 12h）：

```
https://cdn.jsdelivr.net/gh/Octane0411/image-hosting@main/<目录>/<文件名>
```

如需永久不可变链接，可改用提交后的 tag，例如 `@v1`。

国内访问 jsDelivr 偶有波动时，可换镜像域名（路径不变）：

- `https://fastly.jsdelivr.net/gh/...`
- `https://gcore.jsdelivr.net/gh/...`

## 目录

- `loop-engineering/` — Loop Engineering 文章配图
