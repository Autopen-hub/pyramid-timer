# Pyramid Timer

一个跑在浏览器里的健身节奏计时器，单文件 HTML，手机优先。
A single-file HTML workout timer that runs in the browser, built mobile-first.

在线地址（开启 GitHub Pages 后）/ Live URL (after enabling GitHub Pages):
`https://Autopen-hub.github.io/pyramid-timer/`

---

## What it does / 功能

- Three built-in routines: 6-Step Morning Routine, Home Calisthenics Routine (3 rounds), Matrix 1-Hour Cable Routine.
  内置三套训练：6 步晨练、居家徒手循环（3 轮）、器械绳索一小时。
- Switch routines from the dropdown; the overview page lists every step and the estimated total time.
  顶部下拉切换训练套，总览页列出全部步骤和预估总时长。
- Rep-based exercises run a count-up clock; timed exercises run a countdown ring.
  按次数的动作走正计时，按时长的动作走倒计时圆环。
- Automatic rest countdown (10 / 20 / 30 s) with a beep and vibration at the end of each rest.
  组间休息自动倒数，可选 10 / 20 / 30 秒，结束时响提示音并振动。
- Pause, previous step, skip rest, reset.
  支持暂停、上一步、跳过休息、重置。

## How to use / 怎么用

Open `index.html` directly in a browser — nothing to install. Host it on GitHub Pages to use it on your phone.
直接用浏览器打开 `index.html` 即可，不需要安装任何东西；放到 GitHub Pages 上就能手机访问。

Pick a routine, check the estimated duration and rest setting on the overview page, then press Start. The first tap unlocks browser audio, so the beep only works after you have pressed Start once.
先在下拉框选一套训练，在总览页确认预估时长和休息设置，再按开始。第一次点开始时浏览器才会解锁音频权限，之后才有提示音。

## Files / 文件结构

```
pyramid-timer/
├── index.html    # All code: markup + styles + logic, ~1000 lines / 全部代码：结构、样式、逻辑
├── README.md     # This file / 本文件
└── LICENSE       # MIT / MIT 许可
```

Inside `index.html` / 文件内部四块：

| Location / 位置 | Content / 内容 |
| --- | --- |
| `<head>` | Tailwind CDN, fonts, custom styles / 引入 Tailwind CDN 与字体、自定义样式 |
| `<body>` (first half) | Page skeleton: title, status bar, overview panel, exercise card / 页面骨架 |
| `<script>` data | `ROUTINES` (the three routines) and `state` (current progress) / 训练数据与当前进度 |
| `<script>` logic | Timing, rendering, canvas stick-figure animation / 计时、渲染、canvas 火柴人动画 |

## Adding your own routine / 加一套自己的训练

Add an entry to `ROUTINES`. No logic changes needed.
在 `ROUTINES` 里新增一项即可，不用改任何逻辑代码。

```js
myRoutine: {
  title: 'My 20-Minute Routine',
  routine: [
    { name: 'Push-ups', reps: '10 REPS', desc: 'Upper body', type: 'reps' },
    { name: 'Plank',    reps: '60 SECS', desc: 'Core hold', type: 'timer', duration: 60 }
  ]
}
```

Fields / 字段说明:

- `type: 'timer'` requires `duration` in seconds and runs a countdown.
  `type: 'timer'` 时必须给 `duration`（秒），会走倒计时。
- `type: 'reps'` — the app tries to parse sets and reps from the `reps` string to estimate time.
  `type: 'reps'` 时，程序会尝试从 `reps` 文字里解析组数和次数来估算时长。
- If the string cannot be parsed (e.g. `3 SETS to Near Failure`), add an explicit `seconds` field with the estimated total seconds — the estimate becomes exact instead of guessed.
  如果 `reps` 的文字解析不出来（例如 `3 SETS to Near Failure`），请手动加一个 `seconds` 字段给出估算总秒数，估算会更准。

## v1.1 changes / v1.1 改动

Four minimal fixes, no change to the existing interaction flow.
四处最小修补，不改变原有交互。

1. Progress is saved to `localStorage`; a refresh, an accidental close, or the OS killing the tab will resume where you left off. Saved states older than 12 hours are not restored.
   训练进度写入 `localStorage`，刷新、误关页面或被系统回收后重开可以接着练；12 小时以前的旧存档不再恢复。
2. The alert sound now has a vibration fallback, so you still get a cue when the browser blocks audio.
   提示音增加振动兜底，音频被浏览器拦截时仍有提醒。
3. A `visibilitychange` listener recalibrates the moment you return from the background, so the display no longer freezes on a stale value.
   新增 `visibilitychange` 监听，从后台切回立刻校准，界面不再停在离开前的数值。
4. Duration estimation now accepts an explicit `seconds` field instead of relying only on regex parsing.
   时长估算支持显式 `seconds` 字段，不再完全依赖正则解析文字。

## Known limitations / 已知限制

- Styles depend on external CDNs (Tailwind and Google Fonts); layout degrades when offline.
  样式依赖外部 CDN（Tailwind 与 Google 字体），断网时排版会退化。
- Interface is English only.
  界面目前只有英文。
- Progress lives in this browser only — no sync across devices, single user.
  进度存在本机浏览器，换设备不同步，也不支持多人。
- No automated tests.
  没有自动化测试。

## Next steps / 后续计划

- Inline the styles for full offline use / 把样式本地化，做到完全离线可用
- Add a language switcher / 加语言切换
- Extract the canvas animation into its own module, or replace it with ready-made exercise illustrations / 把 canvas 动画抽成独立模块，或换成现成的动作图示资源
- Use GitHub Actions for deployment and basic checks / 用 GitHub Actions 做部署和基础检查

## License

MIT — see [LICENSE](LICENSE).
