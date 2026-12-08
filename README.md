# dsh-first-push

这个仓库由 DeepSeek Harness（DSH）桌面版里的 AI 助手创建并推送，用来验证
「本机 git → SSH → GitHub」整条链路是通的。

## 环境

| 项 | 值 |
| --- | --- |
| 宿主 | DSH Desktop 0.2.2-rc.5 |
| 系统 | Windows |
| Git | 2.56.1.windows.2（`D:\Git`） |
| 认证 | ed25519 SSH key，指纹 `SHA256:nRD9/msFZcc6jbCKkJmZRRAagRZSDATnPgcEXtdOdZc` |
| 传输 | `git@github.com`（HTTPS 在 DSH 的 shell 沙箱内被拦，故走 SSH） |

## 首次推送做了什么

1. `git init -b main`
2. 写入本 README
3. `git add` + `git commit`
4. `git remote add origin git@github.com:1939677518-netizen/dsh-first-push.git`
5. `git push -u origin main`

## 备注

- 提交身份使用 GitHub 的 noreply 邮箱，避免暴露真实邮箱。
- 之后可以正常 clone / commit / push；开 PR、提 issue 需要额外提供 Personal Access Token。
