# 海关汇率 API：customs-exchange-rates

[English](./README.md) | 简体中文

适用于 Node.js 和浏览器的**海关汇率**客户端。按清关国家和申报日期查询海关估价所用的官方汇率，覆盖 60 多个清关国家和地区：中国海关、德国海关、荷兰海关、法国海关、英国 HMRC、美国 CBP、加拿大 CBSA、日本海关、韩国关税厅、印度 CBIC 等。TypeScript，零依赖。

适用于报关软件、货运代理系统、关税与到岸成本计算，以及跨境电商结账。

## 为什么需要单独的海关汇率

关税和进口增值税按完税价格计算，而完税价格必须按**清关国海关规定的汇率**折算成当地货币。它不是市场汇率，通常也不等于央行当日汇率。各国的汇率表、有效期（每日、每周、每两周、每月）和格式都不同；本包用同一个调用提供全部数据，并返回所用汇率表的日期，便于随报关单留存。

**中国海关（`gacc`）：** 根据海关总署令第 272 号第十三条，计征汇率采用上一个月第三个星期三的人民币汇率中间价（该日不是交易日的，采用下一个交易日），适用于下一个自然月。API 按该规则计算，并在响应中注明依据。详见[中国海关汇率页面](https://allratestoday.com/zh/tax-authority-rates-api/gacc/)。

## 获取 API 密钥

在 [allratestoday.com/zh/register/](https://allratestoday.com/zh/register/) 注册即可获取免费 API 密钥，无需信用卡。最新汇率表适用于所有密钥；查询过去申报日期的汇率需要[付费套餐](https://allratestoday.com/zh/pricing/)。

## 安装

```bash
npm install customs-exchange-rates
```

## 用法

```ts
import { CustomsExchangeRates, authorityFor } from 'customs-exchange-rates';

const customs = new CustomsExchangeRates({ apiKey: process.env.ALLRATES_KEY! });

// 在中国申报进口、以美元计价的货物
const r = await customs.rate('CN', 'USD', 'CNY');
r.rate;       // 每 1 美元兑人民币
r.rate_date;  // 所用汇率表的日期

// 把 18,400 美元的发票折算成指定申报日期的完税价格，并返回留存凭据
const v = await customs.customsValue(18_400, 'USD', 'CN', '2026-11-12');

// 日本海关当前生效的整张汇率表
const jp = await customs.table('JP');

// 离线查询某国对应的海关机关
authorityFor('CN');
```

| 方法 | 返回内容 |
|---|---|
| `rate(country, source, target, { date?, type? })` | 今天或指定日期生效的一个货币对 |
| `table(country, { date? })` | 生效的整张海关汇率表 |
| `customsValue(amount, invoiceCurrency, country, date?)` | 折算成清关国货币的金额及凭据 |
| `next(country, { source?, target? })` | 已确定的下一期汇率（付费套餐） |
| `allCountries(source?)` | 一次获取所有国家（付费套餐） |
| `countries()` / `authorityFor(country)` / `isCovered(country)` | 离线目录查询 |

`date` 为申报接受日期；美国为出口日期。印度和韩国分别有进口和出口汇率，请传入 `{ type: 'import' }` 或 `{ type: 'export' }`。完整国家列表见[英文 README](./README.md#coverage)。

## 相关链接

- [AllRatesToday 中文官网](https://allratestoday.com/zh/)
- [汇率 API](https://allratestoday.com/zh/exchange-rate-api/) · [API 文档](https://allratestoday.com/zh/docs/) · [套餐与价格](https://allratestoday.com/zh/pricing/)
- [央行官方汇率 API](https://allratestoday.com/zh/central-bank-rates-api/) · [中国人民银行人民币汇率中间价](https://allratestoday.com/zh/central-bank-rates-api/pboc/) · [国家外汇管理局折算率](https://allratestoday.com/zh/central-bank-rates-api/safe/)
- [税务与海关汇率 API](https://allratestoday.com/zh/tax-authority-rates-api/) · [中国海关计征汇率](https://allratestoday.com/zh/tax-authority-rates-api/gacc/)
- [中国内地银行外汇牌价 API](https://allratestoday.com/zh/bank-exchange-rate-api/cn/) · [香港银行外汇牌价 API](https://allratestoday.com/zh/bank-exchange-rate-api/hk/)

## 许可证

MIT，见 [LICENSE](LICENSE)。
