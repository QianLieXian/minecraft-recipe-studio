# Minecraft 自定义合成数据包 Studio

单文件前端：下载 `index.html`，用近期版的 Chrome / Edge 打开即可。无需运行服务器、安装 npm 依赖或登录。内置从原版纹理生成的预览图集，断网也能用；可用自己的客户端 JAR 或模组 JAR 扩充。

## 制作和安装

1. 选择 **2×2 / 3×3** 并设置配方 ID，例如 `studio:emerald_from_copper`。点击或拖动材料和产出；右键清槽。从结果槽拖到右侧也可保存。
2. 「下载当前 JSON」是单条 Minecraft 配方，需放到 `data/<命名空间>/recipe/<路径>.json`。「下载工程 JSON」保留所有配方 ID、设置和读入的附属文件。「下载数据包 ZIP」可以直接放进存档。
3. 将 ZIP（不用解压）放到 Java 版 `.minecraft/saves/<存档名>/datapacks/`。进入世界后输入 `/reload`，用 `/datapack list enabled` 查看是否启用。
4. 需要继续修改时，可导入单配方 JSON、工程 JSON 或数据包 ZIP。导入遇到已有同名配方时，保留本地版本，不静默覆盖。单条原版 JSON 不存自身 ID，从文件名还原，命名空间默认 `studio`；要完整保留请用工程或 ZIP。数据包含附属功能时，只应安装可信文件。
5. 客户端 JAR、模组 JAR 或资源 ZIP 由浏览器本机解析。模组的静态资源能帮助找 ID 和纹理；代码动态注册项、复杂模型和条件不保证自动识别。模组配方需要游戏里安装相应模组。可手填 ID 或用原始 JSON 保留模组自定义序列化格式。

## 支持及边界

- **Java 26.4**，数据包格式 **129.0**。可调新版的包格式，但不自动转换配方。支持有序、无序、转化、熔炉、高炉、烟熏炉、营火、切石、锻造升级及原始 JSON。实际兼容取决于游戏/模组端的配方类型。
- 2×2 和 3×3 是编辑布局；工作台 4×4 和普通合成的输入附魔/满耐久校验需要模组等额外机制。输出可设数量、附魔、耐久及数据组件。
- 标签用 `#minecraft:planks` 格式；一格可用一个标签，或多个具体物品。若要组合多组标签，请在数据包定义新的物品标签供配方引用。
- 物品默认使用原版纹理生成的预览图，不模拟完整的 Minecraft 3D 渲染。导入的图标只在本机缓存；工程和数据包不包含游戏 JAR、贴图或模组。
- 本地保存通过浏览器存储实现。设备、浏览器和网址之间不会自动同步；用工程 JSON 转移。删除网页数据前请先备份。
- 使用原版官方版本与游戏 JAR 校验格式。此项目是非官方工具，和 Mojang / Microsoft 无隶属关系。

## GitHub Pages

将本文件与 `index.html`、`.nojekyll` 上传至新仓库的 `main` 根目录。在 **Settings → Pages → Build and deployment** 选择 **Deploy from a branch → main → /(root) → Save**。等页面出现 GitHub 给出的访问链接。没有构建步骤。

参考：[26.4 官方发布说明](https://www.minecraft.net/zh-hans/article/minecraft-java-edition-26-4) · [原版注册表及素材索引](https://github.com/misode/mcmeta) · [GitHub Pages 发布源](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
