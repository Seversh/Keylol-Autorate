# Keylol-Autorate（1.2.7 兼容性修复版）

> 原项目：[DreamNya/Keylol-Autorate](https://github.com/DreamNya/Keylol-Autorate)（已归档）
> 本仓库为社区兼容性维护版本，修复了 keylol 当前页面下的运行问题，保留原作者署名与 MIT 协议。

## 更新内容（1.2.7）

- 修复没有符合“已加体力/全部体力”格式的收藏时，读取收藏说明导致 `undefined.quote` 崩溃的问题
- 脚本在 `keylol.com` 全站生效，帖子页、板块页等页面也可以直接看到并使用 Autorate 按钮
- 兼容当前论坛的 UID、用户组、评分响应、回复列表与收藏说明解析
- 没有有效收藏目标时给出清晰提示，并自动清理运行状态与冷却时间
- 自动更新地址指向本仓库

## 安装

1. 安装 [Tampermonkey](https://tampermonkey.net/)（Edge / Chrome / Firefox 均可）
2. [点击安装脚本](https://github.com/Seversh/Keylol-Autorate/raw/DreamNya-patch-1/keylol-autorate.user.js)
3. 打开 [keylol.com](https://keylol.com/)，登录后右上角出现 `Autorate` 按钮即安装成功

## 使用

1. 收藏需要加体力用户的任意帖子，并将“收藏说明”按 `已加体力/全部体力` 格式填写，例如 `0/100`
2. 打开 keylol 任意页面，点击导航栏中的 `Autorate` 按钮即可查看面板、手动执行或查看剩余冷却时间
3. 脚本会根据用户组自动分配体力，并同步更新收藏说明；首次使用或更换目标后，建议在面板里点击一次“手动执行脚本”

![Autorate](./img/button.png)

![rate_result](./img/rate_result.png)

## Q&A

1. Q: 收藏帖有其他帖子可以吗？
   A: 不影响收藏功能。脚本只会筛选收藏说明为 `<数字>/<数字>` 格式的帖子。

2. Q: 加体力分配原则是什么？
   A: 尽量平分体力到多个目标收藏帖，无法平均时优先加快完成的帖子。

3. Q: 提示“未找到正确格式的收藏帖子”怎么办？
   A: 说明当前收藏里没有 `0/100` 这类数字格式的收藏说明。请收藏目标用户的帖子并把收藏说明改成 `0/100` 后再手动执行。

更多说明：见原作者发布帖 https://keylol.com/t630781-1-1

## 致谢

- 原作者：[DreamNya](https://github.com/DreamNya)、[ohperhaps](https://github.com/ohperhaps)
- 协议：MIT License
