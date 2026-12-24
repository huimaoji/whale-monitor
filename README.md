# Hyperliquid 鲸鱼监控（iPhone 主屏幕版）

## 文件
- index.html：完整监控界面和逻辑
- manifest.webmanifest：PWA 应用信息
- sw.js：离线缓存
- icon-192.png / icon-512.png：应用图标

## 部署（必须使用 HTTPS）
推荐 GitHub Pages：
1. 在 GitHub 新建一个公开仓库，例如 `whale-monitor`。
2. 上传本文件夹内的全部文件（不要只上传 zip）。
3. 仓库 Settings → Pages → Deploy from a branch → 选择 `main` 和 `/ (root)` → Save。
4. 等待部署完成，打开 GitHub Pages 给出的 HTTPS 地址。

也可以部署到支持静态网页和 HTTPS 的其他托管服务。

## iPhone 安装
1. 用 iPhone 的 Safari 打开部署后的 HTTPS 地址。
2. 点击 Safari 分享按钮。
3. 选择“添加到主屏幕”。
4. 将名称设为“鲸鱼监控”，点击添加。

## 功能
- 默认 6 个地址；添加/删除钱包；钱包列表保存在本机浏览器 localStorage。
- 查询 clearinghouseState、frontendOpenOrders、userFills。
- 持仓方向、仓位价值、开仓价、标记价、浮动盈亏、爆仓距离、止盈止损信息。
- 最近 3 笔合约订单（按 oid 合并）。
- 前台每 60 秒刷新；切回应用时立即刷新。

## 重要限制
- 需要网络连接；页面调用 Hyperliquid 公共 Info API，不提交私钥、不下单。
- iOS 可能暂停后台网页，锁屏或切换 App 时不保证每分钟刷新；重新打开会刷新。
- PWA 不是 App Store 原生应用，也不能保证后台持续运行。
- API 返回字段或浏览器跨域策略变化时，可能需要更新程序。
- “爆仓距离”是按标记价格与 liquidationPx 的比例计算，仅供参考，不是风险保证。
