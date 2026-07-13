# Demo

This page includes two Claude mobile demos using this MCP server as a custom connector.

---

## Demo 1: Product Discovery And Checkout Handoff

**Initial prompt used:**

| Language | Prompt |
|---|---|
| Japanese | `中年男性向けの夏のシャツをUCPで探して` |
| English | `Find summer shirts for a middle-aged man using UCP.` |

**Follow-up prompts shown in the video:**

| Step | Japanese | English |
|---|---|---|
| Product images | `商品画像` | `Product images.` |
| Product selection | `リネンシャツ` | `Linen shirt.` |
| Variant selection | `ブラックM` | `Black, size M.` |
| Buyer details | `名前は山田太郎、メールアドレスは test@example.com 配送先は東京都のWeWork アイスバーグで。` | `My name is Taro Yamada, my email address is test@example.com, and the shipping destination is WeWork Iceberg in Tokyo.` |
| Full address | `1F, 6丁目-12-18 神宮前 渋谷区 東京都 150-0001` | `1F, 6-12-18 Jingumae, Shibuya-ku, Tokyo 150-0001.` |
| Phone number | `氏名は山田太郎、電話番号は、09012345678` | `The name is Taro Yamada, and the phone number is 09012345678.` |

**Flow shown:**

1. `search_products`
2. `get_product_details`
3. Variant selection
4. `create_checkout`
5. Hosted checkout handoff

https://github.com/user-attachments/assets/18a35d41-172e-491f-87bd-e0f778f1d52a

---

## Demo 2: Image Similarity Search And Checkout Handoff

This demo shows a buyer taking a photo of shoes at home, asking Claude mobile to find similar shoes through UCP, selecting an image/result, choosing a size, and opening the merchant checkout.

**Initial prompt used:**

| Language | Prompt |
|---|---|
| Japanese | `この写真と似たシューズをUCPで探して。` |
| English | `Find shoes similar to this photo using UCP.` |

**Follow-up prompts shown in the video:**

| Step | Japanese | English |
|---|---|---|
| Image selection | `1の画像` | `Image 1.` |
| Image selection | `2の画像` | `Image 2.` |
| Size selection | `27cmサイズで` | `In size 27 cm.` |

**Flow shown:**

1. Attached shoe photo is checked and encoded as base64
2. `search_products` is used for image similarity search
3. Claude compares similar shoe images/results
4. Buyer selects a preferred image/result
5. Buyer specifies `27cm`
6. Claude provides a merchant cart/checkout link
7. Hosted checkout opens in the in-app browser


https://github.com/user-attachments/assets/509d4e3e-c904-4195-bcfa-9dd7ecc5fc62



---

## Source And Docs

- [README](../blob/main/README.md#more-sample-prompts)
- [MCP server source](../blob/main/src/server.ts)
- [Catalog wrapper source](../blob/main/src/catalog.ts)
- [Checkout wrapper source](../blob/main/src/checkout.ts)
- [Shopify Global Catalog](https://shopify.dev/docs/agents/catalog/global-catalog)
- [Shopify Cart and Checkout](https://shopify.dev/docs/agents/carts-and-checkout)

## Page

https://shopify-apac-ts.github.io/shopify-ucp-demo-mcp/docs/