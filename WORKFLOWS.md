# 工作流对照表

一个项目一个文件，用输入项 `task` 选任务，其余输入项名称不变。

```
gh workflow run <新文件> -R readori/test-env-setup -f task=<任务> -f <原来的输入项>=...
```

`mode` 留空或选 `default`，就是该任务原来的默认值。给错组合时只有 `check` 会运行并报错，任务本身不会启动。

| 原文件 | 新文件 | task |
|---|---|---|
| airtrack-ci.yml | airtrack.yml | `ci` |
| airtrack-testflight-info.yml | airtrack.yml | `testflight-info` |
| airtrack-push-state.yml | airtrack.yml | `push-state` |
| airtrack-ios.yml | airtrack.yml | `ios` |
| airtrack-deploy.yml | airtrack.yml | `deploy` |
| cloudmail-android.yml | cloudmail.yml | `android` |
| cloudmail-ios.yml | cloudmail.yml | `ios` |
| cloudmail-deploy-ci.yml | cloudmail.yml | `deploy` |
| cloudmail-push-gateway-deploy.yml | cloudmail.yml | `push-gateway` |
| radio-ci.yml | radio.yml | `ci` |
| radio-android.yml | radio.yml | `android` |
| radio-ios.yml | radio.yml | `ios` |
| radio-cloudflare.yml | radio.yml | `cloudflare` |
| radio-oracle.yml | radio.yml | `oracle` |
| readori-legado-reference.yml | readori-tools.yml | `legado-reference` |
| readori-voice-packs.yml | readori-tools.yml | `voice-packs` |
| readori-source-validator-cloudflare.yml | readori-tools.yml | `source-validator` |
| readori-bot V2.yml | readori-tools.yml | `bot` |
| youxi-accounts.yml | youxi-apps.yml | `accounts` |
| youxi-ios.yml | youxi-apps.yml | `ios` |
| youxi-rooms.yml | youxi-apps.yml | `rooms` |
| shopcms-ci.yml | shopcms.yml | `ci` |
| shopcms-deploy.yml | shopcms.yml | `deploy` |
| paobuwan-ios.yml | paobuwan.yml | `ios` |
| paobuwan-worker.yml | paobuwan.yml | `worker` |
| remohop-desktop-app.yml | remohop-ops.yml | `desktop-app` |
| remohop-xunine.yml | remohop-ops.yml | `xunine` |
| remohop-license-xunine.yml | remohop-ops.yml | `license` |
| remohop-tag.yml | remohop-ops.yml | `tag` |
| readori-ba-spike.yml | 已删除（一次性试验，2026-11-03 之后没有改动） | |

没有列出的文件没有变。
