# 浇水倒计时

一个单文件的浇水时间计算器，纯前端，没有任何依赖：打开网页就能用，数据不上传。

## 在线使用

https://qwer-asdf21.github.io/watering-timer/

## 它算什么

输入「当前剩余时间」和「水分维持」，页面给出：

- 五个成熟度节点（9/10、18/25、27/50、23/64、0）各自的到达时刻
- 此刻浇水能减掉多少时间
- 一直不浇水、干到成熟的时刻，以及最后浇一次水能省下的时间
- 从现在起到底需要浇几次水、每次在什么时候

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 入口，自动跳到 `watering-timer.html` |
| `watering-timer.html` | 页面本体，所有逻辑都在这一个文件里 |

## 本地打开

直接双击 `watering-timer.html`，用浏览器打开即可，不需要起服务。

## 更新

改完 `watering-timer.html` 后：

```bash
git add watering-timer.html
git commit -m "说明这次改了什么"
git push
```

推送后 GitHub Pages 会自动重新发布，等一两分钟刷新页面就能看到新版。

## 许可

MIT License，随便用。
