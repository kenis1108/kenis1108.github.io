# Shopify Checkout 草稿预览中的指定商品测试

在加拿大店测试结账扩展时，可以用 Shopify 的购物车链接（cart permalink）直接指定变体和数量。先从后台进入目标结账草稿的预览，再在同一个浏览器标签页打开购物车链接。跳转后，检查底部的 **Draft** 标记和草稿名称，再核对订单摘要里的变体和件数。

## 购物车链接怎么来的

购物车链接可以手动拼接，由店铺前台域名、商品变体 ID 和购买数量组成。[Shopify 购物车链接文档](https://shopify.dev/docs/apps/build/checkout/create-cart-permalinks)

```text
https://<店铺前台域名>/cart/<变体ID>:<数量>
```

加拿大站这次测试用的是 [DELTA 2 套装购物车链接](https://ca.ecoflow.com/cart/52453291786611:1)。

```text
https://ca.ecoflow.com/cart/52453291786611:1
```

| 链接部分 | 含义 | 怎么填 |
| --- | --- | --- |
| `ca.ecoflow.com` | 店铺前台域名 | 用与草稿对应的站点域名。加拿大店用 `ca.ecoflow.com` |
| `/cart/` | Shopify 购物车链接路径 | 固定格式 |
| `52453291786611` | 商品变体 ID | 从 Shopify 后台该变体的网址里复制数字 ID |
| `:` | 分隔符 | 分开变体 ID 和数量 |
| `1` | 购买数量 | 填正整数。购买两套时把末尾改成 `:2` |

变体 ID 和数量都写在 URL 路径里，因此单个变体的链接无需加 `?`。多个变体用逗号隔开，例如 `/cart/<变体A的ID>:1,<变体B的ID>:2`，表示 A 买一件、B 买两件。

## 当前测试店铺示例

这次使用的是 **EcoFlow CA** 店铺里的 **附加费** 结账草稿。后台店铺路径是 `/store/ecoflow-canada`，拼购物车链接时用前台域名 `ca.ecoflow.com`。测试商品选 **DELTA 2 + DELTA 2 Smart Extra Battery**，变体 ID 为 `52453291786611`。[打开后台测试变体](https://admin.shopify.com/store/ecoflow-canada/products/7440912449690?variantId=52453291786611)

| 测试场景 | 完整购物车链接 | 命中偏远邮编时的预期 |
| --- | --- | --- |
| 买一套 DELTA 2 | [`https://ca.ecoflow.com/cart/52453291786611:1`](https://ca.ecoflow.com/cart/52453291786611:1) | 计费 `2` 件，附加费 `386 CAD` |
| 买两套 DELTA 2 | [`https://ca.ecoflow.com/cart/52453291786611:2`](https://ca.ecoflow.com/cart/52453291786611:2) | 计费 `4` 件，附加费 `772 CAD` |

打开后台 **⋯ → Preview** 后，把所需链接粘贴到**同一个预览标签页**。收货地址可填 `17 Main St, Forteau, Newfoundland and Labrador (NL), A0K 2P0, Canada`，然后在订单摘要里找附加费商品行。表里的金额均为附加费，税费由 Shopify 在结账时计算。

**2026-12-17 草稿实测**。已确认生效的应用版本是 `ecoflow-custom-checkout-95`，预览也加载了这一版。用一套链接进入后，订单摘要显示正确套装和数量，底部显示 **Draft**。填写 `A0K 2P0` 后，商品小计只有 `999 CAD`，未显示预期的 `386 CAD` 附加费。这次验证通过的是指定商品和草稿预览流程，附加费仍待排查。两套示例中的金额为预期值。

## 怎么获取变体 ID

1. 在对应店铺的 Shopify 后台打开 **Products**，进入测试商品。
2. 在 **Variants** 下点选要测试的具体变体。先确认变体名称，例如 **DELTA 2 + DELTA 2 Smart Extra Battery**。
3. 看浏览器地址栏。如果网址长得像 `.../products/7440912449690?variantId=52453291786611`，复制 `variantId=` 后的数字。如果网址用的是 `.../products/7440912449690/variants/52453291786611`，复制 `/variants/` 后的数字。购物车链接使用 `52453291786611`，它对应上面选中的具体套装。[Shopify 变体 ID 查找说明](https://shopify.dev/docs/api/usage/product-variant-id)

## 怎么在草稿里换成指定商品

1. 在加拿大店后台打开 **Settings → Checkout**，进入要测试的草稿配置，点击 **⋯ → Preview**。
2. 在打开的结账预览标签页里，把地址栏换成购物车链接并回车，例如 `https://ca.ecoflow.com/cart/52453291786611:1`。
3. 等 Shopify 跳到 Checkout 后，确认底部仍显示目标草稿的名称和 **Draft**，再核对订单摘要是否显示指定套装及数量。草稿预览状态来自第 1 步打开的预览，购物车链接只指定要测试的商品。若底部没有 **Draft**，从后台重新打开目标草稿的预览后再试。
4. 测试偏远附加费时，可以用已命中清单的邮编 `A0K 2P0`。测试套装的变体计费件数填 `2`，买一套时，订单摘要预期新增 **386 CAD** 的附加费商品行，税费另计。

也可以沿用手动流程。从草稿 Checkout 点击店铺 Logo → 在前台搜索商品 → 选变体并加购 → 重新进入 Checkout。两种流程都以底部的 **Draft** 和目标草稿名称确认预览状态，再以订单摘要确认选对商品。
