# 自定义代码示例

下面 9 段代码可以直接粘贴到 **设置 → 自定义代码** 使用，也可以作为编写自己代码的参考。每段都是完整、独立的一条，包含自己需要的 style 和 script，不需要先粘贴公共代码，彼此可以任意组合。9 段合计约 4.2 万个字符，全部添加也在 10 万字符的上限之内。

> ⚠️ 自定义代码与 2FA 页面同源运行，可以读取账户数据、发送网络请求。粘贴前先读一遍代码，只添加自己理解和信任的内容。

## 使用方法

1. 打开 **设置 → 自定义代码**，点击 **添加代码**。
2. 填写名称，把示例代码完整粘贴到代码框中，包括 `<style>` 和 `<script>` 标签。
3. 每个效果单独添加一条，例如「随机背景」和「点击烟花」各一条，方便单独开关。

修改会自动保存，停止输入约 2 秒后页面自动刷新生效。关闭某一条的开关可以停用这个效果并保留代码，不再需要时删除该条。代码导致页面无法操作时，访问 `/?safeMode=1` 临时停用全部自定义代码和主题，在设置中修改后再退出安全模式，见[安全模式](Themes#安全模式)。

## 示例一览

| 示例                      | 效果                                                 | 说明                               |
| ------------------------- | ---------------------------------------------------- | ---------------------------------- |
| [随机背景](#随机背景)     | 每次打开页面随机换一张背景图，加载失败时显示渐变背景 | 先把图片地址换成自己的             |
| [毛玻璃样式](#毛玻璃样式) | 搜索框、卡片、分组标题和页脚变成半透明毛玻璃         | 只有样式，和随机背景搭配效果更明显 |
| [雪花飘落](#雪花飘落)     | 飘落的白色雪花                                       |                                    |
| [樱花飘落](#樱花飘落)     | 飘落的粉色花瓣                                       |                                    |
| [点击爱心](#点击爱心)     | 点击或轻点后向上浮动的爱心                           |                                    |
| [点击波纹](#点击波纹)     | 点击或轻点后向外扩散的圆形波纹                       |                                    |
| [鼠标星星](#鼠标星星)     | 鼠标移动时留下星星拖尾                               | 触屏不显示                         |
| [IP 信息](#ip-信息)       | 在页脚显示当前访问的 IP、地区和 ASN                  | 会请求第三方查询服务               |
| [点击烟花](#点击烟花)     | 点击或轻点后彩色粒子向四周爆开                       |                                    |

## 共同说明

- 动画画在一层透明画布上，位于弹窗下层，不拦截点击和触摸。
- 点击类效果（爱心、波纹、烟花）响应鼠标左键和手机轻点；滑动、拖动、长按，以及在输入框、弹窗和菜单里的点击都不会触发。
- 动画最多每秒约 30 帧。系统开启「减少动态效果」或页面切到后台时，动画暂停；手机等窄屏上飘落的雪花和花瓣约为桌面的一半。
- 除毛玻璃样式外，每段都会在页面上留一个控制对象，名称写在代码里（例如 `TwoFASnow`、`TwoFAFireworks`）。在浏览器控制台中用 `getState()` 查看状态、`destroy()` 临时移除效果，刷新页面后恢复。同一段代码重复添加时，后加载的一份会先移除前一份，效果不会叠加。
- 颜色、数量和速度都写在代码里，可以按需修改，例如雪花和花瓣的数量在 `CONFIG.count`。

## 与主题一起使用

这些示例按官方界面编写：

- 雪花、樱花、点击爱心、点击波纹、鼠标星星和点击烟花覆盖在整个页面上，官方界面和完整（v2）主题下都能显示。
- 随机背景、毛玻璃样式和 IP 信息修改的是官方界面的背景、卡片和页脚。使用完整（v2）主题时，界面由主题绘制，毛玻璃和 IP 信息不会出现，背景通常也会被主题遮住；v1 主题下的效果取决于主题自己的背景和卡片样式。

## 随机背景

每次打开页面，从 `BACKGROUNDS` 中随机挑选图片作为背景，每张最多等待 4 秒；全部加载失败时保留渐变背景。浅色和深色模式各加一层半透明遮罩，保持文字清晰，遮罩深浅由 `--twofa-background-shade` 控制。

使用前把 `BACKGROUNDS` 中的示例地址换成自己的图片地址：使用 HTTPS 且允许其他网站引用的图片，条数可以增减。图片所在的网站能看到访问者的 IP。

<details>
<summary>展开代码</summary>

```html
<!-- 随机背景：可单独粘贴使用。仅更换页面背景，不开启毛玻璃或其他特效。
每次刷新随机尝试 BACKGROUNDS 中的图片；每张最多等待 4 秒，全部失败时保留渐变背景。
控制台：TwoFABackground.getState() 查看状态，TwoFABackground.destroy() 临时移除背景。 -->
<style id="twofa-background-style">
body.fluent-app:has(> #twofa-background-marker) {
  --twofa-background-shade: rgba(244, 247, 252, .32);
  --twofa-background-fallback: linear-gradient(135deg, #dce6f4, #eee1ed 55%, #d7e8e7);
  background-color: #dce6f4;
  background-image: linear-gradient(var(--twofa-background-shade), var(--twofa-background-shade)),
    var(--twofa-background-image, linear-gradient(transparent, transparent)), var(--twofa-background-fallback);
  background-repeat: no-repeat;
  background-position: center;
  background-size: cover;
  background-attachment: fixed;
}
[data-theme="dark"] body.fluent-app:has(> #twofa-background-marker) {
  --twofa-background-shade: rgba(13, 18, 29, .62);
  --twofa-background-fallback: linear-gradient(135deg, #1d2a3e, #352838 55%, #203b3a);
  background-color: #1d2a3e;
}
</style>
<script>
(() => {
  'use strict';
  window.TwoFABackground?.destroy();
  const BACKGROUNDS = [
    // 换成自己的图片地址（HTTPS），可以增减条数。
    'https://example.com/backgrounds/1.jpg',
    'https://example.com/backgrounds/2.jpg',
    'https://example.com/backgrounds/3.jpg'
  ];
  const listeners = new AbortController();
  let body = null;
  let marker = null;
  let destroyed = false;
  let background = 'waiting';
  let source = '';
  let cancelImage = () => {};

  async function start() {
    if (destroyed || !document.body?.matches('.fluent-app')) return;
    body = document.body;
    document.getElementById('twofa-background-marker')?.remove();
    marker = document.createElement('span');
    marker.id = 'twofa-background-marker';
    marker.hidden = true;
    marker.setAttribute('aria-hidden', 'true');
    body.appendChild(marker);
    background = 'gradient';
    const candidates = [...BACKGROUNDS];
    for (let index = candidates.length - 1; index > 0; index--) {
      const swap = Math.floor(Math.random() * (index + 1));
      [candidates[index], candidates[swap]] = [candidates[swap], candidates[index]];
    }
    for (const url of candidates) {
      if (destroyed) return;
      const loaded = await new Promise(resolve => {
        const image = new Image();
        let settled = false;
        let timer = 0;
        const finish = success => {
          if (settled) return;
          settled = true;
          clearTimeout(timer);
          image.onload = null;
          image.onerror = null;
          if (!success) image.src = '';
          resolve(success);
        };
        cancelImage = () => finish(false);
        image.referrerPolicy = 'no-referrer';
        image.onload = () => finish(image.naturalWidth > 0);
        image.onerror = () => finish(false);
        timer = window.setTimeout(() => finish(false), 4000);
        image.src = url;
      });
      if (destroyed) return;
      if (loaded) {
        body.style.setProperty('--twofa-background-image', 'url("' + url + '")');
        source = url;
        background = 'image';
        return;
      }
    }
  }

  const controller = {
    getState() { return { background, source, active: Boolean(marker?.isConnected), destroyed }; },
    destroy() {
      if (destroyed) return;
      destroyed = true;
      listeners.abort();
      cancelImage();
      marker?.remove();
      body?.style.removeProperty('--twofa-background-image');
      background = 'disabled';
      source = '';
      if (window.TwoFABackground === controller) delete window.TwoFABackground;
    }
  };
  window.TwoFABackground = controller;
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', start, { once: true, signal: listeners.signal });
  } else {
    void start();
  }
})();
</script>
```

</details>

## 毛玻璃样式

把搜索框、显示与排序按钮、账户卡片、分组标题、空列表提示和页脚改成半透明毛玻璃，只有样式，不运行脚本。验证码颜色、倒计时和页脚内容保持不变；打开卡片菜单时，菜单仍显示在其他卡片上方。手机上透明度略低，保证文字可读。

页面背景是纯色时效果不明显，适合和[随机背景](#随机背景)一起使用。

<details>
<summary>展开代码</summary>

```html
<!-- 毛玻璃样式：可单独粘贴使用，也可以和任意背景、特效组合。
保留验证码颜色、倒计时、原页脚，以及卡片菜单的正常层级。 -->
<style id="twofa-glass-style">
body.fluent-app {
  --twofa-glass-surface: rgba(255, 255, 255, .86);
  --twofa-glass-border: rgba(255, 255, 255, .76);
  --twofa-glass-shadow: 0 8px 28px rgba(32, 49, 79, .08);
}
[data-theme="dark"] body.fluent-app {
  --twofa-glass-surface: rgba(31, 35, 43, .91);
  --twofa-glass-border: rgba(255, 255, 255, .16);
  --twofa-glass-shadow: 0 8px 28px rgba(0, 0, 0, .16);
}
body.fluent-app .secret-card {
  --card-bg: var(--twofa-glass-surface);
  --card-border: var(--twofa-glass-border);
  --card-shadow: var(--twofa-glass-shadow);
  backdrop-filter: blur(14px);
  -webkit-backdrop-filter: blur(14px);
}
/* 毛玻璃会创建层叠上下文，打开菜单的卡片需要高于后续卡片。 */
body.fluent-app .secret-card:has(.card-menu-dropdown.show) { z-index: 1003; }
body.fluent-app :is(.search-input-wrapper, .sort-trigger, .service-group-header, .empty-state) {
  background: var(--twofa-glass-surface);
  backdrop-filter: blur(14px);
  -webkit-backdrop-filter: blur(14px);
}
body.fluent-app .service-group-header {
  padding: 9px 12px;
  border: 1px solid var(--twofa-glass-border);
  border-radius: 10px;
}
body.fluent-app .empty-state { border-radius: 16px; }
body.fluent-app .search-stats:not(:empty) {
  width: fit-content;
  max-width: 100%;
  padding: 4px 8px;
  border-radius: 4px;
  background: var(--twofa-glass-surface);
}
body.fluent-app .page-footer {
  background: var(--twofa-glass-surface);
  border-top-color: var(--twofa-glass-border);
  backdrop-filter: blur(14px);
  -webkit-backdrop-filter: blur(14px);
}
@media (max-width: 600px) {
  body.fluent-app { --twofa-glass-surface: rgba(255, 255, 255, .92); }
  [data-theme="dark"] body.fluent-app { --twofa-glass-surface: rgba(31, 35, 43, .95); }
}
</style>
```

</details>

## 雪花飘落

飘落的白色雪花，不需要外部资源。桌面上 48 片，手机等窄屏约一半。

<details>
<summary>展开代码</summary>

```html
<!-- 雪花飘落：可单独粘贴，也可与其他模块连续粘贴；无需外部资源。 -->
<script>
(() => {
  'use strict';
  const CONFIG = { count: 48, mobileFactor: .45 };
  window.TwoFASnow?.destroy();

  const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
  const smallScreen = window.matchMedia('(max-width: 600px)');
  const cleanups = [];
  let canvas = null;
  let context = null;
  let started = false;
  let destroyed = false;
  let enabled = true;
  let frame = 0;
  let previousFrame = null;
  let width = 0;
  let height = 0;
  let snow = [];

  function listen(target, type, handler, options) {
    target.addEventListener(type, handler, options);
    cleanups.push(() => target.removeEventListener(type, handler, options));
  }

  function makeFlake(initial) {
    return {
      x: Math.random() * width,
      y: initial ? Math.random() * height : -8,
      size: .8 + Math.random() * 2.6,
      speed: 13 + Math.random() * 27,
      phase: Math.random() * Math.PI * 2
    };
  }

  function resize() {
    width = Math.max(1, window.innerWidth);
    height = Math.max(1, window.innerHeight);
    const ratio = Math.min(window.devicePixelRatio || 1, 2);
    canvas.width = Math.round(width * ratio);
    canvas.height = Math.round(height * ratio);
    context?.setTransform(ratio, 0, 0, ratio, 0, 0);
    const factor = smallScreen.matches ? CONFIG.mobileFactor : 1;
    snow = Array.from({ length: Math.round(CONFIG.count * factor) }, () => makeFlake(true));
  }

  function mayAnimate() {
    return context && enabled && !destroyed && !document.hidden && !reducedMotion.matches;
  }

  function render(delta, timestamp) {
    context.clearRect(0, 0, width, height);
    context.fillStyle = 'rgba(255,255,255,.82)';
    for (const flake of snow) {
      flake.y += flake.speed * delta;
      flake.x += Math.sin(timestamp / 1800 + flake.phase) * 7 * delta;
      if (flake.y > height + 8) Object.assign(flake, makeFlake(false));
      context.beginPath();
      context.arc(flake.x, flake.y, flake.size, 0, Math.PI * 2);
      context.fill();
    }
  }

  function animate(timestamp) {
    frame = 0;
    if (!mayAnimate()) return;
    const elapsed = previousFrame === null ? 1000 / 30 : timestamp - previousFrame;
    // 最多 30fps；从后台恢复时不补算离开的时间。
    if (elapsed >= 1000 / 30) {
      render(Math.min(elapsed / 1000, .06), timestamp);
      previousFrame = timestamp;
    }
    frame = requestAnimationFrame(animate);
  }

  function syncAnimation() {
    cancelAnimationFrame(frame);
    frame = 0;
    previousFrame = null;
    if (mayAnimate()) frame = requestAnimationFrame(animate);
    else context?.clearRect(0, 0, width, height);
  }

  function start() {
    if (destroyed || started || !document.body) return;
    started = true;
    canvas = document.createElement('canvas');
    canvas.id = 'twofa-snow-canvas';
    canvas.setAttribute('aria-hidden', 'true');
    // 装饰在菜单和弹窗下方，鼠标与触屏操作直接穿透。
    Object.assign(canvas.style, {
      position: 'fixed', inset: '0', width: '100%', height: '100%',
      zIndex: '900', pointerEvents: 'none', userSelect: 'none'
    });
    document.body.appendChild(canvas);
    context = canvas.getContext('2d');
    listen(window, 'resize', () => { resize(); syncAnimation(); }, { passive: true });
    listen(smallScreen, 'change', () => { resize(); syncAnimation(); });
    listen(reducedMotion, 'change', syncAnimation);
    listen(document, 'visibilitychange', syncAnimation);
    resize();
    syncAnimation();
  }

  const controller = {
    setEnabled(value) {
      if (destroyed) return;
      enabled = Boolean(value);
      syncAnimation();
    },
    getState() {
      return {
        enabled, destroyed, running: Boolean(frame), snow: snow.length,
        reducedMotion: reducedMotion.matches, hidden: document.hidden
      };
    },
    destroy() {
      if (destroyed) return;
      destroyed = true;
      cleanups.splice(0).forEach(cleanup => cleanup());
      cancelAnimationFrame(frame);
      frame = 0;
      snow = [];
      canvas?.remove();
      context = null;
      if (window.TwoFASnow === controller) delete window.TwoFASnow;
    }
  };
  window.TwoFASnow = controller;
  if (document.readyState === 'loading') listen(document, 'DOMContentLoaded', start, { once: true });
  else start();
})();
</script>
```

</details>

## 樱花飘落

飘落并缓慢旋转的粉色花瓣，不需要外部资源。桌面上 14 片，窄屏约一半。可以和雪花同时使用。

<details>
<summary>展开代码</summary>

```html
<!-- 樱花飘落：可单独粘贴，也可与其他模块连续粘贴；无需外部资源。 -->
<script>
(() => {
  'use strict';
  const CONFIG = { count: 14, mobileFactor: .45 };
  window.TwoFASakura?.destroy();

  const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
  const smallScreen = window.matchMedia('(max-width: 600px)');
  const cleanups = [];
  let canvas = null;
  let context = null;
  let started = false;
  let destroyed = false;
  let enabled = true;
  let frame = 0;
  let previousFrame = null;
  let width = 0;
  let height = 0;
  let petals = [];

  function listen(target, type, handler, options) {
    target.addEventListener(type, handler, options);
    cleanups.push(() => target.removeEventListener(type, handler, options));
  }

  function makePetal(initial) {
    return {
      x: Math.random() * width,
      y: initial ? Math.random() * height : -12,
      size: 3 + Math.random() * 3,
      speed: 19 + Math.random() * 23,
      angle: Math.random() * Math.PI * 2,
      drift: 8 + Math.random() * 14
    };
  }

  function resize() {
    width = Math.max(1, window.innerWidth);
    height = Math.max(1, window.innerHeight);
    const ratio = Math.min(window.devicePixelRatio || 1, 2);
    canvas.width = Math.round(width * ratio);
    canvas.height = Math.round(height * ratio);
    context?.setTransform(ratio, 0, 0, ratio, 0, 0);
    const factor = smallScreen.matches ? CONFIG.mobileFactor : 1;
    petals = Array.from({ length: Math.round(CONFIG.count * factor) }, () => makePetal(true));
  }

  function mayAnimate() {
    return context && enabled && !destroyed && !document.hidden && !reducedMotion.matches;
  }

  function render(delta) {
    context.clearRect(0, 0, width, height);
    for (const petal of petals) {
      petal.y += petal.speed * delta;
      petal.x += Math.sin(petal.angle) * petal.drift * delta;
      petal.angle += delta * .65;
      if (petal.y > height + 12) Object.assign(petal, makePetal(false));
      context.save();
      context.translate(petal.x, petal.y);
      context.rotate(petal.angle);
      context.fillStyle = 'rgba(244,158,184,.72)';
      context.beginPath();
      context.ellipse(0, 0, petal.size, petal.size * .5, 0, 0, Math.PI * 2);
      context.fill();
      context.restore();
    }
  }

  function animate(timestamp) {
    frame = 0;
    if (!mayAnimate()) return;
    const elapsed = previousFrame === null ? 1000 / 30 : timestamp - previousFrame;
    // 最多 30fps；从后台恢复时不补算离开的时间。
    if (elapsed >= 1000 / 30) {
      render(Math.min(elapsed / 1000, .06));
      previousFrame = timestamp;
    }
    frame = requestAnimationFrame(animate);
  }

  function syncAnimation() {
    cancelAnimationFrame(frame);
    frame = 0;
    previousFrame = null;
    if (mayAnimate()) frame = requestAnimationFrame(animate);
    else context?.clearRect(0, 0, width, height);
  }

  function start() {
    if (destroyed || started || !document.body) return;
    started = true;
    canvas = document.createElement('canvas');
    canvas.id = 'twofa-sakura-canvas';
    canvas.setAttribute('aria-hidden', 'true');
    // 装饰在菜单和弹窗下方，鼠标与触屏操作直接穿透。
    Object.assign(canvas.style, {
      position: 'fixed', inset: '0', width: '100%', height: '100%',
      zIndex: '900', pointerEvents: 'none', userSelect: 'none'
    });
    document.body.appendChild(canvas);
    context = canvas.getContext('2d');
    listen(window, 'resize', () => { resize(); syncAnimation(); }, { passive: true });
    listen(smallScreen, 'change', () => { resize(); syncAnimation(); });
    listen(reducedMotion, 'change', syncAnimation);
    listen(document, 'visibilitychange', syncAnimation);
    resize();
    syncAnimation();
  }

  const controller = {
    setEnabled(value) {
      if (destroyed) return;
      enabled = Boolean(value);
      syncAnimation();
    },
    getState() {
      return {
        enabled, destroyed, running: Boolean(frame), sakura: petals.length,
        reducedMotion: reducedMotion.matches, hidden: document.hidden
      };
    },
    destroy() {
      if (destroyed) return;
      destroyed = true;
      cleanups.splice(0).forEach(cleanup => cleanup());
      cancelAnimationFrame(frame);
      frame = 0;
      petals = [];
      canvas?.remove();
      context = null;
      if (window.TwoFASakura === controller) delete window.TwoFASakura;
    }
  };
  window.TwoFASakura = controller;
  if (document.readyState === 'loading') listen(document, 'DOMContentLoaded', start, { once: true });
  else start();
})();
</script>
```

</details>

## 点击爱心

在点击或轻点的位置出现一颗粉色爱心，向上浮动后淡出。

<details>
<summary>展开代码</summary>

```html
<!-- 点击爱心：本段可单独使用，也可与其他分段按任意顺序一起粘贴。
鼠标点击和手机轻点均可触发；拖动、滚动、长按及键盘操作不触发。
不覆盖弹窗/菜单/文本输入区域，不拦截页面操作；减少动态效果或切到后台时暂停。
-->
<style>
#twofa-hearts-canvas {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 900;
  pointer-events: none;
  user-select: none;
}
@media (prefers-reduced-motion: reduce) { #twofa-hearts-canvas { display: none; } }
</style>
<script>
(() => {
  'use strict';
  window.TwoFAHearts?.destroy();
  const listeners = new AbortController();
  const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
  const MAX_PARTICLES = 32;
  const SKIP = '.modal, .modal-overlay, [role="dialog"], dialog, input, textarea, select, option, label, [role="textbox"], [contenteditable]:not([contenteditable="false"]), .action-submenu, .sort-menu, .card-menu-dropdown, [role="menu"], [role="listbox"]';
  let canvas = null;
  let context = null;
  let width = 0;
  let height = 0;
  let particles = [];
  let frame = 0;
  let previousFrame = 0;
  let destroyed = false;
  let enabled = true;
  let tap = null;

  function listen(target, event, handler, capture = false) {
    target.addEventListener(event, handler, { passive: true, capture, signal: listeners.signal });
  }
  function mayAnimate() {
    return Boolean(context && enabled && !destroyed && !document.hidden && !reducedMotion.matches);
  }
  function allowed(event) {
    const target = event.target instanceof Element ? event.target : event.target?.parentElement;
    return mayAnimate() && target && !target.closest(SKIP);
  }
  function stop() {
    cancelAnimationFrame(frame);
    frame = 0;
    previousFrame = 0;
    particles = [];
    tap = null;
    context?.clearRect(0, 0, width, height);
  }
  function resize() {
    stop();
    width = window.innerWidth;
    height = window.innerHeight;
    const ratio = Math.min(window.devicePixelRatio || 1, 2);
    canvas.width = Math.round(width * ratio);
    canvas.height = Math.round(height * ratio);
    context?.setTransform(ratio, 0, 0, ratio, 0, 0);
  }
  function render(delta) {
    context.clearRect(0, 0, width, height);
    for (const particle of particles) particle.age += delta;
    particles = particles.filter(particle => particle.age < particle.life);
    for (const particle of particles) {
      const progress = particle.age / particle.life;
      const size = particle.size;
      particle.y -= delta * 42;
      context.save();
      context.translate(particle.x, particle.y);
      context.globalAlpha = (1 - progress) * .85;
      context.fillStyle = '#ef7597';
      context.beginPath();
      context.moveTo(0, size * .7);
      context.bezierCurveTo(-size * 1.5, -size * .2, -size * .7, -size * 1.4, 0, -size * .5);
      context.bezierCurveTo(size * .7, -size * 1.4, size * 1.5, -.2 * size, 0, size * .7);
      context.fill();
      context.restore();
    }
  }
  function animate(timestamp) {
    frame = 0;
    if (!mayAnimate()) { stop(); return; }
    const elapsed = previousFrame ? timestamp - previousFrame : 1000 / 30;
    if (elapsed >= 1000 / 30) {
      render(Math.min(elapsed / 1000, .06));
      previousFrame = timestamp;
    }
    if (particles.length) frame = requestAnimationFrame(animate);
    else previousFrame = 0;
  }
  function addParticle(x, y) {
    particles.push({ x, y: y - 8, age: 0, life: .95,
      size: 8, rotation: Math.random() * Math.PI });
    if (particles.length > MAX_PARTICLES) particles.splice(0, particles.length - MAX_PARTICLES);
    if (!frame) frame = requestAnimationFrame(animate);
  }
  function onDown(event) {
    tap = null;
    if (!event.isPrimary || event.button !== 0 || !allowed(event)) return;
    tap = { id: event.pointerId, x: event.clientX, y: event.clientY, time: performance.now() };
  }
  function onMove(event) {
    if (tap && event.pointerId === tap.id && Math.hypot(event.clientX - tap.x, event.clientY - tap.y) > 10) tap = null;
  }
  function onUp(event) {
    const start = tap;
    tap = null;
    if (!start || !event.isPrimary || event.button !== 0 || event.pointerId !== start.id || !allowed(event)) return;
    if (performance.now() - start.time > 650 || Math.hypot(event.clientX - start.x, event.clientY - start.y) > 10) return;
    addParticle(event.clientX, event.clientY);
  }

  const controller = {
    setEnabled(value) {
      enabled = Boolean(value);
      stop();
    },
    getState() {
      return { enabled, destroyed, hidden: document.hidden, reducedMotion: reducedMotion.matches,
        running: Boolean(frame), particles: particles.length, maxParticles: MAX_PARTICLES };
    },
    destroy() {
      destroyed = true;
      listeners.abort();
      stop();
      canvas?.remove();
      if (window.TwoFAHearts === controller) delete window.TwoFAHearts;
    }
  };
  window.TwoFAHearts = controller;
  function start() {
    if (destroyed || !document.body?.matches('.fluent-app')) return;
    canvas = document.createElement('canvas');
    canvas.id = 'twofa-hearts-canvas';
    canvas.setAttribute('aria-hidden', 'true');
    document.body.appendChild(canvas);
    context = canvas.getContext('2d');
    resize();
    listen(window, 'resize', resize);
    listen(window, 'blur', stop);
    listen(document, 'visibilitychange', stop);
    listen(reducedMotion, 'change', stop);
    // 只监听指针事件，避免触摸后的兼容 click 造成双触发。
    listen(document, 'pointerdown', onDown);
    listen(document, 'pointermove', onMove);
    listen(document, 'pointerup', onUp);
    listen(document, 'pointercancel', () => { tap = null; });
    listen(document, 'scroll', () => { tap = null; }, true);
  }
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', start, { once: true, signal: listeners.signal });
  } else start();
})();
</script>
```

</details>

## 点击波纹

在点击或轻点的位置出现一圈淡蓝色波纹，向外扩散后淡出。

<details>
<summary>展开代码</summary>

```html
<!-- 点击波纹：本段可单独使用，也可与其他分段按任意顺序一起粘贴。
鼠标点击和手机轻点均可触发；拖动、滚动、长按及键盘操作不触发。
不覆盖弹窗/菜单/文本输入区域，不拦截页面操作；减少动态效果或切到后台时暂停。
-->
<style>
#twofa-ripples-canvas {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 900;
  pointer-events: none;
  user-select: none;
}
@media (prefers-reduced-motion: reduce) { #twofa-ripples-canvas { display: none; } }
</style>
<script>
(() => {
  'use strict';
  window.TwoFARipples?.destroy();
  const listeners = new AbortController();
  const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
  const MAX_PARTICLES = 32;
  const SKIP = '.modal, .modal-overlay, [role="dialog"], dialog, input, textarea, select, option, label, [role="textbox"], [contenteditable]:not([contenteditable="false"]), .action-submenu, .sort-menu, .card-menu-dropdown, [role="menu"], [role="listbox"]';
  let canvas = null;
  let context = null;
  let width = 0;
  let height = 0;
  let particles = [];
  let frame = 0;
  let previousFrame = 0;
  let destroyed = false;
  let enabled = true;
  let tap = null;

  function listen(target, event, handler, capture = false) {
    target.addEventListener(event, handler, { passive: true, capture, signal: listeners.signal });
  }
  function mayAnimate() {
    return Boolean(context && enabled && !destroyed && !document.hidden && !reducedMotion.matches);
  }
  function allowed(event) {
    const target = event.target instanceof Element ? event.target : event.target?.parentElement;
    return mayAnimate() && target && !target.closest(SKIP);
  }
  function stop() {
    cancelAnimationFrame(frame);
    frame = 0;
    previousFrame = 0;
    particles = [];
    tap = null;
    context?.clearRect(0, 0, width, height);
  }
  function resize() {
    stop();
    width = window.innerWidth;
    height = window.innerHeight;
    const ratio = Math.min(window.devicePixelRatio || 1, 2);
    canvas.width = Math.round(width * ratio);
    canvas.height = Math.round(height * ratio);
    context?.setTransform(ratio, 0, 0, ratio, 0, 0);
  }
  function render(delta) {
    context.clearRect(0, 0, width, height);
    for (const particle of particles) particle.age += delta;
    particles = particles.filter(particle => particle.age < particle.life);
    for (const particle of particles) {
      const progress = particle.age / particle.life;
      const size = particle.size;
      context.save();
      context.translate(particle.x, particle.y);
      context.globalAlpha = (1 - progress) * .85;
      context.strokeStyle = '#9aaff5';
      context.lineWidth = 1.8;
      context.beginPath();
      context.arc(0, 0, 5 + progress * 30, 0, Math.PI * 2);
      context.stroke();
      context.restore();
    }
  }
  function animate(timestamp) {
    frame = 0;
    if (!mayAnimate()) { stop(); return; }
    const elapsed = previousFrame ? timestamp - previousFrame : 1000 / 30;
    if (elapsed >= 1000 / 30) {
      render(Math.min(elapsed / 1000, .06));
      previousFrame = timestamp;
    }
    if (particles.length) frame = requestAnimationFrame(animate);
    else previousFrame = 0;
  }
  function addParticle(x, y) {
    particles.push({ x, y: y, age: 0, life: .65,
      size: 4 + Math.random() * 3, rotation: Math.random() * Math.PI });
    if (particles.length > MAX_PARTICLES) particles.splice(0, particles.length - MAX_PARTICLES);
    if (!frame) frame = requestAnimationFrame(animate);
  }
  function onDown(event) {
    tap = null;
    if (!event.isPrimary || event.button !== 0 || !allowed(event)) return;
    tap = { id: event.pointerId, x: event.clientX, y: event.clientY, time: performance.now() };
  }
  function onMove(event) {
    if (tap && event.pointerId === tap.id && Math.hypot(event.clientX - tap.x, event.clientY - tap.y) > 10) tap = null;
  }
  function onUp(event) {
    const start = tap;
    tap = null;
    if (!start || !event.isPrimary || event.button !== 0 || event.pointerId !== start.id || !allowed(event)) return;
    if (performance.now() - start.time > 650 || Math.hypot(event.clientX - start.x, event.clientY - start.y) > 10) return;
    addParticle(event.clientX, event.clientY);
  }

  const controller = {
    setEnabled(value) {
      enabled = Boolean(value);
      stop();
    },
    getState() {
      return { enabled, destroyed, hidden: document.hidden, reducedMotion: reducedMotion.matches,
        running: Boolean(frame), particles: particles.length, maxParticles: MAX_PARTICLES };
    },
    destroy() {
      destroyed = true;
      listeners.abort();
      stop();
      canvas?.remove();
      if (window.TwoFARipples === controller) delete window.TwoFARipples;
    }
  };
  window.TwoFARipples = controller;
  function start() {
    if (destroyed || !document.body?.matches('.fluent-app')) return;
    canvas = document.createElement('canvas');
    canvas.id = 'twofa-ripples-canvas';
    canvas.setAttribute('aria-hidden', 'true');
    document.body.appendChild(canvas);
    context = canvas.getContext('2d');
    resize();
    listen(window, 'resize', resize);
    listen(window, 'blur', stop);
    listen(document, 'visibilitychange', stop);
    listen(reducedMotion, 'change', stop);
    // 只监听指针事件，避免触摸后的兼容 click 造成双触发。
    listen(document, 'pointerdown', onDown);
    listen(document, 'pointermove', onMove);
    listen(document, 'pointerup', onUp);
    listen(document, 'pointercancel', () => { tap = null; });
    listen(document, 'scroll', () => { tap = null; }, true);
  }
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', start, { once: true, signal: listeners.signal });
  } else start();
})();
</script>
```

</details>

## 鼠标星星

鼠标或触控笔移动时留下金色星星拖尾。手指触摸、按住拖动时不显示，只有触屏的设备上不启用。

<details>
<summary>展开代码</summary>

```html
<!-- 鼠标星星：本段可单独使用，也可与其他分段按任意顺序一起粘贴。
仅在精细指针（鼠标/触控笔）移动时显示，手机触摸不显示。
不覆盖弹窗/菜单/文本输入区域，不拦截页面操作；减少动态效果或切到后台时暂停。
-->
<style>
#twofa-stars-canvas {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 900;
  pointer-events: none;
  user-select: none;
}
@media (prefers-reduced-motion: reduce) { #twofa-stars-canvas { display: none; } }
</style>
<script>
(() => {
  'use strict';
  window.TwoFAStars?.destroy();
  const listeners = new AbortController();
  const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
  const finePointer = window.matchMedia('(pointer: fine)');
  const MAX_PARTICLES = 32;
  const SKIP = '.modal, .modal-overlay, [role="dialog"], dialog, input, textarea, select, option, label, [role="textbox"], [contenteditable]:not([contenteditable="false"]), .action-submenu, .sort-menu, .card-menu-dropdown, [role="menu"], [role="listbox"]';
  let canvas = null;
  let context = null;
  let width = 0;
  let height = 0;
  let particles = [];
  let frame = 0;
  let previousFrame = 0;
  let destroyed = false;
  let enabled = true;
  let lastStar = -Infinity;

  function listen(target, event, handler, capture = false) {
    target.addEventListener(event, handler, { passive: true, capture, signal: listeners.signal });
  }
  function mayAnimate() {
    return Boolean(context && enabled && !destroyed && !document.hidden && !reducedMotion.matches && finePointer.matches);
  }
  function allowed(event) {
    const target = event.target instanceof Element ? event.target : event.target?.parentElement;
    return mayAnimate() && target && !target.closest(SKIP);
  }
  function stop() {
    cancelAnimationFrame(frame);
    frame = 0;
    previousFrame = 0;
    particles = [];
    lastStar = -Infinity;
    context?.clearRect(0, 0, width, height);
  }
  function resize() {
    stop();
    width = window.innerWidth;
    height = window.innerHeight;
    const ratio = Math.min(window.devicePixelRatio || 1, 2);
    canvas.width = Math.round(width * ratio);
    canvas.height = Math.round(height * ratio);
    context?.setTransform(ratio, 0, 0, ratio, 0, 0);
  }
  function render(delta) {
    context.clearRect(0, 0, width, height);
    for (const particle of particles) particle.age += delta;
    particles = particles.filter(particle => particle.age < particle.life);
    for (const particle of particles) {
      const progress = particle.age / particle.life;
      const size = particle.size;
      particle.y -= delta * 18;
      context.save();
      context.translate(particle.x, particle.y);
      context.globalAlpha = (1 - progress) * .85;
      context.fillStyle = '#e9b954';
      context.rotate(particle.rotation);
      context.beginPath();
      for (let point = 0; point < 10; point++) {
        const angle = point * Math.PI / 5 - Math.PI / 2;
        const radius = (point % 2 ? size * .42 : size) * (1 - progress * .6);
        if (point === 0) context.moveTo(Math.cos(angle) * radius, Math.sin(angle) * radius);
        else context.lineTo(Math.cos(angle) * radius, Math.sin(angle) * radius);
      }
      context.closePath();
      context.fill();
      context.restore();
    }
  }
  function animate(timestamp) {
    frame = 0;
    if (!mayAnimate()) { stop(); return; }
    const elapsed = previousFrame ? timestamp - previousFrame : 1000 / 30;
    if (elapsed >= 1000 / 30) {
      render(Math.min(elapsed / 1000, .06));
      previousFrame = timestamp;
    }
    if (particles.length) frame = requestAnimationFrame(animate);
    else previousFrame = 0;
  }
  function addParticle(x, y) {
    particles.push({ x, y: y, age: 0, life: .95,
      size: 4 + Math.random() * 3, rotation: Math.random() * Math.PI });
    if (particles.length > MAX_PARTICLES) particles.splice(0, particles.length - MAX_PARTICLES);
    if (!frame) frame = requestAnimationFrame(animate);
  }
  function onMove(event) {
    if (event.pointerType === 'touch' || event.buttons !== 0 || !allowed(event)) return;
    const now = performance.now();
    if (now - lastStar < 65) return;
    lastStar = now;
    addParticle(event.clientX, event.clientY);
  }

  const controller = {
    setEnabled(value) {
      enabled = Boolean(value);
      stop();
    },
    getState() {
      return { enabled, destroyed, hidden: document.hidden, reducedMotion: reducedMotion.matches,
        running: Boolean(frame), particles: particles.length, maxParticles: MAX_PARTICLES, finePointer: finePointer.matches };
    },
    destroy() {
      destroyed = true;
      listeners.abort();
      stop();
      canvas?.remove();
      if (window.TwoFAStars === controller) delete window.TwoFAStars;
    }
  };
  window.TwoFAStars = controller;
  function start() {
    if (destroyed || !document.body?.matches('.fluent-app')) return;
    canvas = document.createElement('canvas');
    canvas.id = 'twofa-stars-canvas';
    canvas.setAttribute('aria-hidden', 'true');
    document.body.appendChild(canvas);
    context = canvas.getContext('2d');
    resize();
    listen(window, 'resize', resize);
    listen(window, 'blur', stop);
    listen(document, 'visibilitychange', stop);
    listen(reducedMotion, 'change', stop);
    listen(finePointer, 'change', stop);
    listen(document, 'pointermove', onMove);
  }
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', start, { once: true, signal: listeners.signal });
  } else start();
})();
</script>
```

</details>

## IP 信息

在页脚追加一行当前访问的 IP、地区和 ASN（自治系统编号），例如「访问 IP：… | 国家 · 地区 · 城市 | AS…」。

- 先请求 `ipapi.co`，失败时改用 `api.ip.sb`，每个最多等待 4 秒，都失败时显示「IP 信息暂不可用」。
- 这两个第三方服务会看到访问者的 IP；请求不带 Cookie，也不发送来源页面地址。
- 显示的文字固定为中文，不随界面语言切换。

<details>
<summary>展开代码</summary>

```html
<!-- IP 信息：可单独粘贴使用。追加到原页脚，不改变背景或毛玻璃样式。
访问 ipapi.co 查询当前访问者 IP，失败时尝试 api.ip.sb；每个接口最多等待 4 秒。
控制台：TwoFAIPInfo.getState() 查看状态，TwoFAIPInfo.destroy() 临时移除信息。 -->
<style id="twofa-ip-info-style">
#twofa-ip-info {
  width: fit-content;
  max-width: 100%;
  box-sizing: border-box;
  margin: 12px auto 0;
  padding: 8px 12px;
  border: 1px solid rgba(112, 128, 160, .24);
  border-radius: 10px;
  color: var(--workspace-text, #424d65);
  font-weight: 500;
  font-size: 12px;
  line-height: 1.7;
  overflow-wrap: anywhere;
  text-align: center;
}
#twofa-ip-info[data-state="ready"] { color: #424d9b; }
[data-theme="dark"] #twofa-ip-info {
  border-color: rgba(255, 255, 255, .16);
  color: var(--workspace-text, #dce2f0);
}
[data-theme="dark"] #twofa-ip-info[data-state="ready"] { color: #c0cbff; }
@media (max-width: 600px) { #twofa-ip-info { padding: 6px 8px; } }
</style>
<script>
(() => {
  'use strict';
  window.TwoFAIPInfo?.destroy();
  const listeners = new AbortController();
  let destroyed = false;
  let widget = null;
  let activeRequest = null;
  let timer = 0;
  let ip = 'waiting';
  let source = '';

  async function start() {
    if (destroyed || !document.body?.matches('.fluent-app')) return;
    document.getElementById('twofa-ip-info')?.remove();
    widget = document.createElement('div');
    widget.id = 'twofa-ip-info';
    widget.setAttribute('role', 'status');
    widget.setAttribute('aria-live', 'polite');
    widget.dataset.state = ip = 'loading';
    widget.textContent = '正在查询 IP 信息…';
    (document.querySelector('.page-footer .footer-content') || document.querySelector('.page-footer') || document.body).appendChild(widget);
    const providers = [
      { url: 'https://ipapi.co/json/', countryField: 'country_name' },
      { url: 'https://api.ip.sb/geoip', countryField: 'country' }
    ];
    for (const provider of providers) {
      if (destroyed) return;
      const request = new AbortController();
      activeRequest = request;
      timer = window.setTimeout(() => request.abort(), 4000);
      try {
        const response = await fetch(provider.url, {
          signal: request.signal, credentials: 'omit', referrerPolicy: 'no-referrer'
        });
        if (!response.ok) throw new Error('IP query failed');
        const data = await response.json();
        if (data.error || typeof data.ip !== 'string' || !data.ip) throw new Error('Invalid IP response');
        if (destroyed) return;
        const location = [...new Set([data[provider.countryField], data.region, data.city]
          .filter(value => typeof value === 'string' && value))].join(' · ');
        const asn = data.asn ? 'AS' + String(data.asn).replace(/^AS/i, '') : '未知 ASN';
        widget.textContent = ['访问 IP：' + data.ip, location || '未知地区', asn].join(' | ');
        widget.dataset.state = ip = 'ready';
        source = provider.url;
        return;
      } catch {
        if (destroyed) return;
      } finally {
        clearTimeout(timer);
        activeRequest = null;
      }
    }
    widget.textContent = 'IP 信息暂不可用';
    widget.dataset.state = ip = 'unavailable';
  }

  const controller = {
    getState() { return { ip, source, active: Boolean(widget?.isConnected), destroyed }; },
    destroy() {
      if (destroyed) return;
      destroyed = true;
      listeners.abort();
      activeRequest?.abort();
      clearTimeout(timer);
      widget?.remove();
      ip = 'disabled';
      source = '';
      if (window.TwoFAIPInfo === controller) delete window.TwoFAIPInfo;
    }
  };
  window.TwoFAIPInfo = controller;
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', start, { once: true, signal: listeners.signal });
  } else {
    void start();
  }
})();
</script>
```

</details>

## 点击烟花

在点击或轻点的位置爆开一圈彩色粒子和一道光环，手机轻点时粒子略少。

<details>
<summary>展开代码</summary>

```html
<!-- 点击烟花爆开：可单独使用，也可与爱心、波纹等代码拼接。鼠标点击和手机轻点均可触发，滑动不触发。 -->
<style id="twofa-fireworks-style">
#twofa-fireworks-canvas {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 900;
  pointer-events: none;
  user-select: none;
}
@media (prefers-reduced-motion: reduce) {
  #twofa-fireworks-canvas { display: none; }
}
</style>
<script>
(() => {
  'use strict';

  function start() {
    if (!document.body.matches('.fluent-app')) return;
    window.TwoFAFireworks?.destroy();

    // 每次点击向四周散开的彩色粒子，手机端略微减量。
    const COLORS = ['#f98baf', '#ffd166', '#74d9d0', '#91b9ff', '#c5a0f5'];
    const MAX_PARTICLES = 160;
    const canvas = document.createElement('canvas');
    canvas.id = 'twofa-fireworks-canvas';
    canvas.setAttribute('aria-hidden', 'true');
    document.body.appendChild(canvas);
    const context = canvas.getContext('2d');
    const listeners = new AbortController();
    const reducedMotion = matchMedia('(prefers-reduced-motion: reduce)');
    let particles = [];
    let rings = [];
    let gesture = null;
    let frame = 0;
    let previousFrame = 0;
    let destroyed = false;
    let enabled = true;
    let burstCount = 0;
    let width = 0;
    let height = 0;

    function listen(target, event, handler) {
      target.addEventListener(event, handler, { capture: true, passive: true, signal: listeners.signal });
    }

    function mayAnimate() {
      return !!context && enabled && !destroyed && !document.hidden && !reducedMotion.matches;
    }

    function allowedTarget(target) {
      return target instanceof Element && !target.closest(
        '.modal, [role="dialog"], input, textarea, select, [contenteditable], .action-submenu, .sort-menu, .card-menu-dropdown'
      );
    }

    function clear() {
      cancelAnimationFrame(frame);
      frame = 0;
      previousFrame = 0;
      particles = [];
      rings = [];
      gesture = null;
      context?.clearRect(0, 0, width, height);
    }

    function resize() {
      clear();
      width = innerWidth;
      height = innerHeight;
      const ratio = Math.min(devicePixelRatio || 1, 2);
      canvas.width = Math.round(width * ratio);
      canvas.height = Math.round(height * ratio);
      context?.setTransform(ratio, 0, 0, ratio, 0, 0);
    }

    function burst(x, y, pointerType) {
      if (!mayAnimate()) return;
      burstCount += 1;
      const count = pointerType === 'touch' ? 18 : 26;
      for (let index = 0; index < count; index++) {
        const angle = Math.PI * 2 * index / count + (Math.random() - .5) * .2;
        const speed = 95 + Math.random() * 145;
        particles.push({
          x, y, vx: Math.cos(angle) * speed, vy: Math.sin(angle) * speed,
          age: 0, life: .55 + Math.random() * .4, size: 1.5 + Math.random() * 1.8,
          color: COLORS[index % COLORS.length]
        });
      }
      if (particles.length > MAX_PARTICLES) particles.splice(0, particles.length - MAX_PARTICLES);
      rings.push({ x, y, age: 0 });
      if (rings.length > 8) rings.shift();
      if (!frame) {
        previousFrame = 0;
        frame = requestAnimationFrame(animate);
      }
    }

    function render(delta) {
      context.clearRect(0, 0, width, height);
      for (const ring of rings) {
        ring.age += delta;
        context.globalAlpha = Math.max(0, 1 - ring.age / .4) * .6;
        context.strokeStyle = '#b9ccff';
        context.lineWidth = 1.4;
        context.beginPath();
        context.arc(ring.x, ring.y, 3 + ring.age * 110, 0, Math.PI * 2);
        context.stroke();
      }
      for (const particle of particles) {
        particle.age += delta;
        const x = particle.x;
        const y = particle.y;
        particle.vx *= Math.exp(-2.3 * delta);
        particle.vy = particle.vy * Math.exp(-2.3 * delta) + 62 * delta;
        particle.x += particle.vx * delta;
        particle.y += particle.vy * delta;
        context.globalAlpha = Math.max(0, 1 - particle.age / particle.life);
        context.strokeStyle = particle.color;
        context.fillStyle = particle.color;
        context.lineWidth = particle.size;
        context.lineCap = 'round';
        context.beginPath();
        context.moveTo(x, y);
        context.lineTo(particle.x, particle.y);
        context.stroke();
        context.beginPath();
        context.arc(particle.x, particle.y, particle.size * .65, 0, Math.PI * 2);
        context.fill();
      }
      context.globalAlpha = 1;
      rings = rings.filter(ring => ring.age < .4);
      particles = particles.filter(particle => particle.age < particle.life);
    }

    function animate(timestamp) {
      frame = 0;
      if (!mayAnimate()) { clear(); return; }
      const elapsed = previousFrame ? timestamp - previousFrame : 34;
      if (elapsed >= 32) {
        render(Math.min(elapsed / 1000, .06));
        previousFrame = timestamp;
      }
      if (particles.length || rings.length) frame = requestAnimationFrame(animate);
      else context.clearRect(0, 0, width, height);
    }

    listen(document, 'pointerdown', event => {
      gesture = null;
      if (!event.isPrimary || event.button !== 0 || !mayAnimate() || !allowedTarget(event.target)) return;
      gesture = { id: event.pointerId, x: event.clientX, y: event.clientY, time: performance.now(), moved: false };
    });
    listen(document, 'pointermove', event => {
      if (gesture?.id === event.pointerId && Math.hypot(event.clientX - gesture.x, event.clientY - gesture.y) > 12) {
        gesture.moved = true;
      }
    });
    listen(document, 'pointerup', event => {
      const tap = gesture;
      gesture = null;
      if (!tap || tap.id !== event.pointerId || tap.moved || performance.now() - tap.time > 800) return;
      if (!allowedTarget(event.target) || Math.hypot(event.clientX - tap.x, event.clientY - tap.y) > 12) return;
      burst(event.clientX, event.clientY, event.pointerType);
    });
    listen(document, 'pointercancel', () => { gesture = null; });
    listen(document, 'scroll', () => { gesture = null; });
    listen(document, 'visibilitychange', clear);
    listen(reducedMotion, 'change', clear);
    listen(window, 'resize', resize);
    listen(window, 'blur', () => { gesture = null; });

    const controller = {
      getState() {
        return { enabled, running: !!frame, particles: particles.length, bursts: burstCount, reducedMotion: reducedMotion.matches };
      },
      setEnabled(value) { enabled = Boolean(value); clear(); },
      destroy() {
        if (destroyed) return;
        destroyed = true;
        clear();
        listeners.abort();
        canvas.remove();
        if (window.TwoFAFireworks === controller) delete window.TwoFAFireworks;
      }
    };
    window.TwoFAFireworks = controller;
    resize();
  }

  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', start, { once: true });
  else start();
})();
</script>
```

</details>

## 参考来源

- [主题与自定义代码](Themes#自定义代码)：条目数、长度限制和安全模式
- [页面加载自定义代码](https://github.com/wuzf/2fa/blob/main/src/ui/page.js)、[自定义代码校验](https://github.com/wuzf/2fa/blob/main/src/utils/settings.js)、[设置自动保存与自定义代码](https://github.com/wuzf/2fa/blob/main/src/ui/scripts/settings.js)

[返回首页](Home) · [主题与自定义代码](Themes) · [安全与隐私](Security)
