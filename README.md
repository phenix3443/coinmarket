<!-- studio-header:start -->
<div align="center">

<a href="https://github.com/panghuli-studio"><img src="https://avatars.githubusercontent.com/u/314172019?v=4" alt="coinmarket" width="88" height="88"></a>

# coinmarket

**加密货币市场分析：通过 API 对加密货币价格进行分析。**

<a href="#overview">项目介绍</a> · <a href="https://github.com/phenix3443/coinmarket/issues">问题反馈</a>



</div>
<!-- studio-header:end -->

<a id="overview"></a>

## 项目介绍

通过 API 对加密货币价格进行分析。

- `ema_volume_monitor.py`：拉取 K 线，计算 EMA 并检测 EMA 拟合与放量，通过 Telegram、企业微信 webhook 和邮件发送提醒；附带 `/health` 健康检查接口
- `pyproject.toml`：Poetry 依赖
- `Dockerfile`、`docker-compose.yml`：容器构建与运行配置，运行配置从 `.env` 读取

<a id="support"></a>

## 支持

<!-- studio-support:start -->
<div align="center">

<a href="https://github.com/sponsors/panghuli-studio"><img src="https://img.shields.io/badge/GitHub-Sponsors-30363d?style=for-the-badge&amp;logo=githubsponsors&amp;logoColor=EA4AAA" alt="GitHub Sponsors" height="28"></a>
<a href="https://paypal.me/phenix3443"><img src="https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&amp;logo=paypal&amp;logoColor=white" alt="PayPal" height="28"></a>
<a href="https://panghuli-studio.github.io/.github/sponsor/?open=wechat"><img src="https://img.shields.io/badge/WeChat-07C160?style=for-the-badge&amp;logo=wechat&amp;logoColor=white" alt="WeChat Pay" height="28"></a>
<a href="https://panghuli-studio.github.io/.github/sponsor/?open=alipay"><img src="https://img.shields.io/badge/Alipay-1677FF?style=for-the-badge&amp;logo=alipay&amp;logoColor=white" alt="Alipay" height="28"></a>

</div>
<!-- studio-support:end -->
