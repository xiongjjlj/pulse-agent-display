# Agent Supervisor Display — Hardware BOM Cost Research

研究范围：为 Agent 监督屏（桌面 8-13″ 固定屏 + 随身 5-7″ 对比款）做 100K 量级量产 BOM 成本调研。今天 2026-05-26，下方数据均为 2025-Q4 至 2026-Q2 公开可查的最新价格点。

> 术语速注：**BOM** = Bill of Materials（物料清单成本）；**NRE** = Non-Recurring Engineering（一次性研发/开模费）；**ODM/EMS** = Original Design Manufacturer / Electronic Manufacturing Service（深圳/华南代工模式）；**SoC** = System on Chip（主控芯片）；**MOQ** = Minimum Order Quantity（最低起订量）。

---

## 1. 显示屏成本（100K 量级 OEM 报价）

| 屏幕 | 典型零售/小批量价 | 100K 量级估算 BOM 价 | 备注 / 来源 |
|---|---|---|---|
| 7″ IPS LCD 1024×600 + 电容触摸 | $38.5/件 @ MOQ 5K | **$10–14** | 国产屏厂主流规格，10K+ 起降到 1/3 [Alibaba](https://m.alibaba.com/product/60821945366/7-inch-IPS-TFT-LCD-1024X600.html) |
| 7″ IPS 1280×800 | 模组 $50-70 零售 | **$15–22** | Rabbit R1 整机 BOM ~$100，屏占 ~$10 [danpalmer.me](https://danpalmer.me/2024-05-05-rabbit-r1-pricing/) |
| 8″ IPS 1280×800 触摸（Echo Show 8 同尺寸） | Waveshare $79 零售 | **$18–25** | Echo Show 8 3rd Gen 整机 BOM $138.79 [TechInsights](https://www.techinsights.com/blog/deep-dive-teardown-amazon-echo-show-8-3rd-gen-r855d6-smart-display) |
| 10.3″ E-ink Carta 1300 单色 | reMarkable 2 整机 $399 | **$55–75** | E Ink 面板厂垄断（E Ink + AUO） |
| 10.3″ Kaleido 3 彩色 e-ink | Boox Note Air 3 C 整机 $499 | **$80–110** | 彩色滤光膜额外 30-40% 溢价 [Boox](https://shop.boox.com/products/boox-note-air3) |
| 13.3″ E-ink Carta 1300 + 前光 | Good Display $400+ 零售 | **$130–170** | A4 大尺寸，单产线低良率 |
| 8.3″ OLED（iPad mini 类） | Samsung/BOE Gen 8.6 量产 2026 中 | **$45–60** | BOE 在 2026 年正式量产 Gen 8.6 IT-OLED [GSMArena](https://www.gsmarena.com/boe_is_trying_to_lure_samsung_with_lowerpriced_galaxy_s27_series_oled_panels-news-72950.php) |
| 13″ OLED 平板面板（iPad Pro M4 同档） | 整机 $1299 起 | **$130–180** | 串联 OLED，高端 SKU 唯一选择 |
| Livepaper / Sharp 反射式 IGZO 10.5″ | DC-1 整机 $729 | **$60–90** | 量产产能受限于夏普日本工厂 |

---

## 2. 主控芯片 / SoC

| 芯片 | 100K 量级单价估算 | 来源 |
|---|---|---|
| Rockchip RK3588（8 核 A76+A55，6 TOPS NPU） | **$35–45** chip-only；模组 $60-80 | LCSC 单价 $59.85 [LCSC](https://www.lcsc.com/product-detail/C7422743.html) |
| Qualcomm QCM6490（Kryo 670，12 TOPS） | **$45–60** chip-only；模组 $80-100 | Radxa Dragon Q6A 4GB SBC $59.50 [CNX Software](https://www.cnx-software.com/2025/10/27/radxa-dragon-q6a-a-qualcomm-qcs6490-edge-ai-sbc-with-gbe-wifi-6-three-camera-connectors/) |
| MediaTek Genio 700（6nm，A78+A55，4 TOPS） | **$30–40** | [MediaTek](https://www.mediatek.com/iot/products/genio-700-evk) |
| MediaTek Helio P35（Rabbit R1 用） | **$8–12** | 退役产品，库存价 |
| ESP32-S3（仅作蓝牙/Wi-Fi 协处理器） | **$2–4** | [Espressif](https://www.espressif.com/en/products/socs/esp32-s3) |
| Raspberry Pi 5 8GB（MVP 用整板） | $95 零售/$75-80 wholesale | |
| Raspberry Pi CM5（8GB 工业模组） | **$95** 起 | [RPi News](https://www.raspberrypi.com/news/compute-module-5-on-sale-now/) |

---

## 3. 其他关键 BOM 部件

| 部件 | 100K 量级单价 | 来源 |
|---|---|---|
| 4-mic XMOS XVF3800 远场阵列方案（含 DSP） | **$12–18** | [XMOS XVF3800](https://www.xmos.com/xvf3800) |
| 6-mic 阵列 | **$8–12** | Echo Show 8 teardown |
| 物理大按键 + 触觉反馈（Cherry MX/Kailh 级） | **$0.5–1.5** | [Kailh](https://www.kailh.net/) |
| Wi-Fi 6 + BT 5.2 模组（MT7921 / RTL8852） | **$3.5–6** | |
| 5000 mAh LiPo 单芯（带 PCM） | **$5–8** | [BSLBATT](https://bslbatt.com/blogs/lithium-battery-price-2025-current-costs-trends-and-changes/) |
| 5V 3A USB-C 适配器（桌面款） | **$2.5–4** | |
| ABS 注塑外壳（含 EMI 喷涂） | **$1.5–3** | [RapidDirect](https://www.rapiddirect.com/blog/injection-molding-costs/) |
| CNC 铝合金外壳（高配/小批量） | **$12–25** | |
| 8GB LPDDR4X + 64GB eMMC（套装） | **$14–20** | |
| 双扬声器 2W × 2（智能音箱级） | **$2.5–4** | |
| 主板 PCB 6 层 + SMT | **$5–8** | |

---

## 4. 行业 BOM 参考

- **Rabbit R1**（$199 零售）：landed BOM ≈ **$100** [danpalmer.me](https://danpalmer.me/2024-05-05-rabbit-r1-pricing/) / [iFixit teardown](https://www.ifixit.com/News/95474/rabbit-r1-and-humane-ai-pin-teardown-the-beginning-of-a-new-device-category)
- **Humane AI Pin**（$699 零售）：估算 BOM **$180-220**（高于 R1 但仍亏损）
- **Echo Show 8 3rd Gen**（$149 零售）：**BOM $138.79**，Amazon 贴本卖、靠服务赚回 [TechInsights](https://www.techinsights.com/blog/deep-dive-teardown-amazon-echo-show-8-3rd-gen-r855d6-smart-display)
- **reMarkable 2**（$399 零售）：估算 BOM **$110-140** [iFixit](https://www.ifixit.com/Device/reMarkable_2)
- **Daylight DC-1**（$729）：估算 BOM **$200-260**
- **iPad mini 7**（$499 起）：Apple 整机 BOM 推断 **$220-260** [AppleInsider](https://appleinsider.com/articles/24/10/27/2024-ipad-mini-teardown-reveals-minimal-internal-changes)
- **零售加价规则**：消费电子 BOM × 2.5–4 = 零售价是行业共识 [PredictableDesigns](https://predictabledesigns.com/how-to-price-your-new-electronic-hardware-product/)

---

## 5. 制造与 NRE

| 项 | 5K 小批量 | 100K 中批量 |
|---|---|---|
| 注塑模具（双件套外壳） | $5K–15K | $30K–60K |
| PCBA NRE / 治具 / 测试 | $15K–30K | $40K–80K |
| 认证（FCC/CE/3C/UL） | $30K–60K | 同上 |
| ID/ME 工业设计 | $40K–120K | 同上 |
| 整机 NRE 合计 | **$90K–225K** | **$150K–280K** |
| 单台组装人工 + 包装 | $8-15 | $3-5 |

中国 EMS 比美/欧节省 40-60% 综合成本。

---

## 三档 SKU BOM 估算

### (A) Pulse Dev Kit — 现成模块拼合 / 零售 $399 / BOM < $150

| # | 部件 | 单价 |
|---|---|---|
| 1 | Raspberry Pi CM5 4GB + IO Board | $65 |
| 2 | 7″ IPS 1024×600 + 电容触摸（HDMI）| $20 |
| 3 | reSpeaker 4-mic HAT | $18 |
| 4 | 单只 3W 喇叭 + 功放板 | $4 |
| 5 | 物理大按键 + 旋钮（Kailh） | $2 |
| 6 | 5V 3A USB-C 电源适配器 | $3 |
| 7 | 32GB microSD（系统盘） | $4 |
| 8 | ABS 3D 打印 / 简易注塑外壳 | $8 |
| 9 | 线材 + 螺丝 + 包装 | $5 |
| 10 | 组装 + QC（小批量 EMS） | $13 |
| **合计** | | **$142** |

零售 $399 ÷ BOM $142 ≈ 2.8× — 偏紧但 DTC 模式可承受。

---

### (B) Pulse Desk — 8″ 彩色 e-ink / 零售 $799 / BOM < $250

| # | 部件 | 单价 |
|---|---|---|
| 1 | Rockchip RK3588S 模组 + 4GB LPDDR4X + 32GB eMMC | $48 |
| 2 | 8″ Kaleido 3 彩色 e-ink + 触摸 | $85 |
| 3 | 4-mic 阵列（XVF3800 + 4× MEMS mic） | $13 |
| 4 | 双 2W 扬声器 + Class-D 功放 | $4 |
| 5 | Wi-Fi 6 + BT 5.2 模组 | $5 |
| 6 | 物理确认/取消按键 + 触觉马达 | $2.5 |
| 7 | 5V 3A 桌面适配器 | $3.5 |
| 8 | PCB 6 层 + SMT | $6 |
| 9 | ABS 注塑外壳 + 金属支架 | $5 |
| 10 | 线材/包装/标签/说明书 | $4 |
| 11 | 组装人工 + 测试 + DC 物流 | $7 |
| 12 | 备用：摄像头模组（720p，可选） | $3 |
| **合计** | | **$186** |

零售 $799 ÷ BOM $186 ≈ 4.3× — 健康，可承受渠道分销 + 软件订阅。

---

### (C) Pulse Studio — 13″ OLED + 高端拾音 + 强 SoC / 零售 $1299 / BOM < $400

| # | 部件 | 单价 |
|---|---|---|
| 1 | Qualcomm QCM6490 模组 + 8GB LPDDR5 + 128GB UFS | $115 |
| 2 | 13″ OLED 触摸面板（BOE Gen 8.6） | $150 |
| 3 | 6-mic 阵列 + XVF3800 DSP + AEC | $20 |
| 4 | 双 5W 全频扬声器 + 被动振膜 + 高端功放 | $10 |
| 5 | Wi-Fi 6E + BT 5.3 模组 | $7 |
| 6 | 实体按键 + 旋钮 + LRA 振动马达 | $5 |
| 7 | 65W USB-C PD 适配器 | $6 |
| 8 | PCB 8 层 HDI + SMT | $11 |
| 9 | CNC 阳极氧化铝外壳 + 玻璃前盖 | $28 |
| 10 | 4K BSI 摄像头 + ToF 传感器 | $9 |
| 11 | 包装（精品盒） + 配件（保护套） | $9 |
| 12 | 组装 + 全机校准 + 物流 | $12 |
| **合计** | | **$382** |

零售 $1299 ÷ BOM $382 ≈ 3.4× — 高端品牌定位可成立。

---

## 关键风险点

1. **OLED 13″ 面板供应**：BOE Gen 8.6 IT-OLED 2026 中刚量产，初期产能争夺激烈，价格波动±20%。
2. **彩色 e-ink 单一供应商**：Kaleido 3 由 E Ink 独家，议价空间极小；建议同时设计 LCD 备份版本 [E Ink Kaleido 3](https://www.eink.com/brand/detail/Kaleido3)。
3. **DRAM 涨价周期**：2025 年末 AI 基建抢内存导致涨价，BOM 内存项需预留 ±15% 缓冲。
4. **MVP 版 5×→DTC 2.8×**：A 档售价 $399 偏低，建议要么提价至 $499 要么砍配置。
