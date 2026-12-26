# 自建插件仓库（静态站）

这是小米智能存储「插件市场」可直接添加的签名插件仓库。整个目录就是仓库根，丢到任意静态托管（GitHub Pages / Cloudflare Pages / 对象存储）即可。

## 仓库信息

| 项 | 值 |
|---|---|
| 仓库名 | JeremyRhys 插件仓库 |
| 已部署地址 | `https://jeremyrhys.github.io/minas-plugin-repo/` |
| 源码仓库 | `https://github.com/JeremyRhys/minas-plugin-repo` |
| 公钥指纹（SHA-256） | `0d92c24c7b96ff55a068058d8cfd6c80dc494f2698dcbf6dbe2eeae06bdf63e1` |
| 签名算法 | ECDSA P-256 + SHA-256（分离签名） |
| 插件 | `hacenter` 1.1.4 HA 控制中心 · `mediahub` 1.0.4 影视库 · `nasmonitor` 1.0.2 性能监控 · `quarkdrive` 1.6.2 夸克网盘 · `swapmanager` 1.0.1 Swap 管理 |

> 指纹以 `repository-public.sha256` 为准。别人添加时看到的第一串指纹必须和这里**逐字一致**，否则不要确认。

## 插件说明

- **影视库（mediahub，原「影视助手」；1.0.3 起显示名缩短为 3 字以适配桌面端图标格宽度）**：只读「我的文件 / 媒体库」，按剧名 · 季 · 文件夹归类片库（例如 死神·千年血战篇 的 4 季 50 集不再散成「其他」）；合并官方影视已刮削的海报/评分/时长/播放进度；支持继续观看；**1.0.4 修复电脑端/手机端界面裁切（片库自适应列数、「还在看」桌面换行、手机详情海报/按钮通栏），并新增「选择打开方式」**：系统播放器（桌面 openvideo / 手机·TV videoWall_playVideo）、网页播放器（内置）、打开所在文件夹、复制 NAS 路径；默认每次询问，可记住或页脚切换默认方式；投影仪/TV 方向键导航。
- **夸克网盘（quarkdrive 1.6.2）**：扫码/Cookie 登录夸克网盘；网盘浏览、当前文件夹搜索框、点击表头按名称/修改时间/大小排序（移动端下拉）；下载到 NAS（16MB 有界 Range × 8 条 keep-alive 连接，断点续传、暂停/继续、删除任务）；**下载按类型自动归类（默认开）**：视频 → `我的文件/媒体库/影视`，音频 → `我的文件/媒体库/音乐`，其他格式 → `我的文件/夸克下载`（可改；文件夹按内部占比整体归类，字幕/封面随文件夹走；可在网盘页/设置关闭）；**下载交互重做**：点下载先弹框确认目录（按文件类型自动推荐影视/音乐/夸克下载，可自定义，批量只确认一次）；列表按钮显示等待/进度/完成，完成后再点检查文件存在→提示重新下载并覆盖或直接重下；移除已传输标记与常驻目录条；NAS 目录 → 夸克增量备份（手动/间隔/每日定时）；手机/桌面统一头部（返回/关闭）与自愈；下载/备份本地目录仅限「我的文件（文件 App 可见）」下的目录（根目录或子目录）。
- **HA 控制中心（hacenter）**：把 Home Assistant 集成进全部应用（设备级列表、主开关打分、扫地机/空调汉化）。
- **性能监控（nasmonitor）**：CPU/内存/温度/磁盘/网络/硬盘健康实时看板，异常自动标红；没启用 Swap 的设备不显示该区块。
- **Swap 管理（swapmanager）**：给 4GB 内存的 NAS 加 Swap 兜底，避免 OOM 杀掉中枢网关；一键创建 1/2/4GB、启停、删除，设置 swappiness，自动开机自启。

## 文件

```
catalog.json               插件清单（名称、版本、sha256、相对路径）
catalog.json.sig           catalog.json 的分离签名
repository-public.pem      仓库公钥（发布用，不含私钥）
repository-public.sha256    公钥指纹
bundles/<id>-<ver>.bundle.zip{,.sig}   插件包 + 各自签名
icons/<id>.png            插件图标
```

**私钥不在这里**。私钥只在制作者的 `keys/repo-key.pem`，丢失 = 必须换钥、所有使用者重新导入指纹。

## 部署到 GitHub Pages

1. 新建仓库（公开），把本目录**全部内容**放到仓库根（不是子目录）。
2. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)`，保存。
3. 等 1–2 分钟，地址形如 `https://<用户名>.github.io/<仓库名>/`。
4. 用浏览器打开 `<地址>/catalog.json`，能看到 JSON 即成功。

## 部署到 Cloudflare Pages

1. Cloudflare Dashboard → Workers & Pages → Create → Pages → Upload assets。
2. 把本目录整个上传（或连 Git 仓库，构建命令留空，输出目录填 `/`）。
3. 得到 `https://<项目名>.pages.dev/`。

## 别人怎么添加

小米智能存储客户端 → 全部应用 → 插件市场 → **来源** 标签 → **添加签名源**：

1. 填仓库地址，**以 `/` 结尾**，例如 `https://example.github.io/plugin-repo/`。
2. 点「验证地址」，核对显示的公钥指纹与上面一致。
3. 点「确认添加」。之后「精选」里会出现本仓库的插件。

添加只接受 HTTPS；商店会拒绝解析到内网/回环的地址，也不会跟随重定向。

## 更新仓库

1. 改插件源码 → 跑 `python build_repo.py --source plugins/<id> --name "<名称>" --summary "<一句话>"`（版本号必须递增）。
2. 用新生成的 `catalog.json`、`catalog.json.sig`、`bundles/`、`icons/` 覆盖本目录对应文件。
3. 推送到托管。使用者的商店刷新后即可看到新版本；已装插件的升级仍走同一个验签流程。

## 安全说明

- 包是声明式 `bundle-v1`：只有 `manifest.json` / `runtime/` / `ui/` / `icon/` / `config/<service>` / `config/<nginx>`，没有安装 shell。
- 商店安装前会校验：catalog 签名 → 包 SHA-256 → 包签名 → manifest 规则 → 健康检查，任一步失败自动回滚。
- 仓库内各插件安装后都是独立应用，不依赖系统中心，也不会互相覆盖；安装前会校验清单签名、包 SHA-256、包签名与健康检查，失败自动回滚。
