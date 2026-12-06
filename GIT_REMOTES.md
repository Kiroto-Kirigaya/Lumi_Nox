# 本机 Git Remote 速查

> **一句话记住**：主工作区推代码只用 `fork`，`origin` 是上游，别往上推。
> 桌面那个副本正好相反 —— 它的 `origin` 就是自己的仓库。**两个目录的 `origin` 指的不是同一个东西。**

## 本机有两个工作副本

| 路径 | 用途 |
| --- | --- |
| `C:\Users\Kirot\Lumi_Nox` | 日常改代码在这里 |
| `C:\Users\Kirot\Desktop\Lumi_Nox` | 早期从主仓库拷出去的副本，现已与主仓库同步 |

两个副本应当保持同一个 HEAD。**别在两边同时改不同的东西**，会再次分叉（2026-12 就这么分过一次，弹药系统和撤离修复各躺一边）。

## Remote 对照

### `C:\Users\Kirot\Lumi_Nox`（主工作区）

| remote | 地址 | 能不能推 |
| --- | --- | --- |
| `fork` | `git@github.com:Kiroto-Kirigaya/Lumi_Nox.git` | ✅ **推这个** |
| `origin` | `git@github.com:MIO-456/Lumi_Nox.git` | ❌ 上游别人的仓库 |
| `desktop` | `C:/Users/Kirot/Desktop/Lumi_Nox`（本地路径） | — 仅供合并用 |

### `C:\Users\Kirot\Desktop\Lumi_Nox`（桌面副本）

| remote | 地址 | 能不能推 |
| --- | --- | --- |
| `origin` | `https://github.com/Kiroto-Kirigaya/Lumi_Nox.git` | ✅ 是自己的仓库，但日常不用推 |

## 日常命令

```powershell
# 主工作区：改完就推
cd C:\Users\Kirot\Lumi_Nox
git status -sb
git add -A
git commit -m "feat(shadow_ops): 说明这次改了什么"
git push fork feat/shadow-ops-web-game

# 桌面副本：只用来同步，别改成第二个工作区
cd C:\Users\Kirot\Desktop\Lumi_Nox
git fetch origin
git merge --ff-only origin/feat/shadow-ops-web-game
```

## 危险操作清单

- ❌ 主工作区里 `git push origin` —— 会往 `MIO-456/Lumi_Nox` 塞代码
- ❌ 主工作区里 `git push --all` / `git push --mirror` —— 会把所有 remote 一起推
- ❌ 桌面副本里 `git push` 不带 remote 名 —— 那边默认推的是自己仓库，虽然安全但容易搞混
- ❌ 在两个副本里同时改同一个文件

## 网络备注

`github.com`、`api.github.com`、`codeload.github.com` 的 443 端口在本机是通的，SSH（`git@github.com`）也能连，**日常推送不需要梯子**。
2026-12 那次 `Recv failure: Connection was reset` 是临时网络抖动，重试即可，不要第一反应去开代理。

如果哪天真要走代理，给 git 单独配，别只开系统代理：

```powershell
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890
# 取消
git config --global --unset http.proxy
git config --global --unset https.proxy
```

## 换行符

两个仓库的 `core.autocrlf` 都是 `true`，工作区文件可能是 CRLF 也可能是 LF。

**判断内容有没有差异，看 git，不要看文件哈希**：

```powershell
git rev-parse HEAD:games/shadow_ops/js/core.js   # 两个仓库比这个
```

哈希对得上就是一样的，工作区字节不同只是 checkout 时机不同导致的换行符差异，不用管。
