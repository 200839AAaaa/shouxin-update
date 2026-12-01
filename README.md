# 守心 · 更新源

这个仓库只干一件事：给手机上已经装好的「守心」提供更新清单和安装包。

## 里面有什么

| 文件 | 作用 |
| --- | --- |
| `update.json` | 更新清单，App 的「检查更新」会读它 |
| `shouxin.apk` | 当前发布版本的安装包 |

`update.json` 长这样：

```json
{
  "versionCode": 7,
  "versionName": "0.7.0",
  "url": "https://cdn.jsdelivr.net/gh/USER/REPO@main/shouxin.apk",
  "notes": "这版改了什么"
}
```

- `versionCode` 必须比手机上装的大，App 才会认成新版本（只比数字，不比 0.7.0 这种名字）。
- `url` 是 APK 的完整下载地址。

## 发布新版本（三步）

1. 本地把新包改名成 `shouxin.apk`，覆盖仓库里这个文件。
2. 改 `update.json`：`versionCode` +1，`versionName` 写新版本号，`notes` 写这次改了什么。
3. 提交后等 1 分钟（jsDelivr 有缓存），手机上点「检查更新」→「下载并安装」。

手机上只需一次性在「设置 → 版本与更新 → 更新源」里填清单地址，之后就不用再管。

## 地址怎么填

两个都能用，任选其一填进 App：

- jsDelivr（国内直连一般更稳）：
  `https://cdn.jsdelivr.net/gh/USER/REPO@main/update.json`
- GitHub raw：
  `https://raw.githubusercontent.com/USER/REPO/main/update.json`

把 `USER` 换成你的用户名，`REPO` 换成仓库名。

## 几个坑，先说在前面

- **仓库必须是公开的**，私有仓库的 raw / jsDelivr 地址在外面拿不到。
- **签名要一致**：新包必须和手机上已装的用同一套签名，否则系统会拒绝覆盖安装，只能卸载重装。现在每版都是 debug 签名，所以能一路覆盖。
- **jsDelivr 有缓存**：换文件后大约十几分钟才更新，急着试可以加 `?v=8` 这种查询串绕开缓存。
- **raw.githubusercontent.com 在国内经常连不上**，所以清单里建议优先用 jsDelivr。
