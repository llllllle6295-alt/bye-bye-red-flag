# V3.4 · 分享与作品支持版

[立即试玩](https://llllllle6295-alt.github.io/bye-bye-red-flag/v3.4/)

在 V3.3 基础上增量加入作者与 GitHub 入口、官方公开 API 的真实 Stars/Forks、一小时本机缓存、复制链接、浏览器分享回退及1080×1440本机战绩卡。卡片含当前本轮有效击打、最高连击、卡通造型、作者和游戏二维码，不上传战绩或捏脸参数。

Cloudflare Web Analytics 接入模块已经准备，当前没有账号的真实站点代码，故保持关闭。不能将预留接入写成已产生真实运营数据。统计后台登录及 Beacon/后台接收验收待完成。

作者区放在全屏游戏下方，不固定覆盖画布；游戏底部可直接分享战绩。旧版文件与入口保留，仍使用现有免费 GitHub Pages，不新增账号、付费服务、实时在线或数据库。

[可复用模块与运营记录模板](site-kit-sources.zip)（含源文件、配置说明、统计口径、空白CSV及二维码编码器MIT许可）。压缩包中的 reference/build-v34.py 是本项目接入参考，未来项目需按 site-kit/README.md 替换宿主绘图 adapter，不是独立游戏源码；完整游戏始终在本目录 index.html。

本机 Chrome/WebKit 已实测分享、卡片下载、API失败回退和断网后100次输入；二维码使用系统 Vision 独立解码。Cloudflare后台接收、真实 iPhone Safari、微信内置浏览器及内地运营商网络尚未验证。
