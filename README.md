# 3分钟内侧部署“给妈妈的生日惊喜”到云端

## 方案一：Vercel（推荐，国内可尝试 / 海外秒上）
1. 把 `index.html` 丢到一个新文件夹里，例如 `birthday-heart/`
2. 打开终端进入该文件夹：
   ```bash
   cd birthday-heart
   npm init -y
   npm i -g vercel
   vercel --prod
   ```
3. 终端会给一个 `https://birthday-heart.vercel.app` 的网址，直接浏览器或微信里打开即可。

## 方案二：Netlify（拖放部署）
1. 打开 https://app.netlify.com/drop
2. 把包含 `index.html` 的文件夹 **直接拖进网页**
3. 得到一个 `https://xxx.netlify.app` 网址。

## 方案三：GitHub Pages（免费）
1. 新建一个 public 仓库，把 `index.html` push 进去
2. Settings → Pages → Source 选 main branch
3. 访问 `https://用户名.github.io/仓库名/`

---

## 微信自定义分享配置清单

| 配置项 | 示例值 |
|---------|--------|
| **页面标题** | ❤️ 生日快乐，妈妈！ |
| **分享描述** | 给最爱的妈妈一份温暖的生日惊喜 |
| **分享封面** | 建议 900×500 px 的温馨合照 URL |
| **JS安全域名** | 部署后绑定的域名（需备案） |
| **AppID** | 公众号 AppID（仅认证服务号可用） |

### 微信JSSDK 接入步骤
1. 配置公众号后台的JS接口安全域名
2. 后端计算签名（`wx.config` 中的 signature）
3. 在页面内引入：`https://res.wx.qq.com/open/js/jweixin-1.6.0.js`
4. 调用：
   ```js
   wx.config({ debug: false, appId, timestamp, nonceStr, signature, jsApiList: ['updateAppMessageShareData','updateTimelineShareData'] });
   wx.ready(function(){
     wx.updateAppMessageShareData({ title:'❤️ 生日快乐', desc:'给最爱的妈妈一份温暖', link:'https://你的域名.com/', imgUrl:'https://你的域名.com/cover.jpg' });
     wx.updateTimelineShareData({ title:'❤️ 生日快乐', link:'https://你的域名.com/', imgUrl:'https://你的域名.com/cover.jpg' });
   });
   ```

**注意**：
- 如果没做微信认证，朋友圈分享无法自定义卡片（链接打开仍是正常H5）。
- 单文件HTML无法直接嵌入JS-SDK签名逻辑，需要后端接口配合。

---

## 真机测试 Checklist

### 安全区域
- [ ] iPhone X/11/12/13/14/15 等刘海屏：顶部内容未被刘海遮挡
- [ ] 底部是否被 Home Indicator 遮挡
- [ ] `env(safe-area-inset-bottom)` 是否生效

### 微信内置浏览器兼容
- [ ] iOS Safari（微信内）：点击事件、transform 动画流畅
- [ ] 安卓微信：video/audio 标签能否自动播放（内置播放按钮兜底）
- [ ] `clip-path` 在部分安卓机兼容性 — 如需降级可改为 background-image + 三角形 SVG

### 分享失效排查
- [ ] 链接是否在外链白名单内
- [ ] 签名是否过期（timestamp 超过1小时会报错）
- [ ] debug=true 测试时查看 console
- [ ] iOS 微信 8.0+ 有时需要 `updateAppMessageShareData` 才能覆盖缓存

---

## 访问示例

用以下任一方式访问：
```
https://your-domain.com/?name=妈妈&age=50&likes=旅行,美食&photo_urls=https://xxx.jpg,https://yyy.jpg
```

### 语雀 / Notion 跳转
如果是发微信里给单个人，可以把生成的网址发过去。微信内置浏览器中：
- 链接正常进入就是加载动画 → 信封 → 炫酷展开
- 长按3秒：全屏烟花
- 偏下方有个输入框：选日期 → 樱花祝福雨
