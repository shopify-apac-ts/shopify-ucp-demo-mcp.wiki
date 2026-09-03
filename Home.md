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

https://github.com/user-attachments/assets/dadf695d-17ac-4469-bd24-5557715a7012



---

## Demo 2: Image Similarity, Metadata Comparison, And Checkout Handoff

This demo shows a buyer using a photo of shoes to search for similar new products available in Japan. Claude compares product metadata, checks size availability and purchase options, displays the selected product image, and prepares checkout before handing the buyer off to hosted checkout.

**Initial prompt used:**

| Language | Prompt |
|---|---|
| Japanese | `この写真に似たシューズをUCPで探して。日本に配送可能な新品に限定し、素材、特徴、在庫、購入方法を比較して。商品画像も表示して。` |
| English | `Find shoes similar to this photo using UCP. Limit the results to new products that can be shipped to Japan, compare their materials, features, availability, and purchase methods, and show product images.` |

**Follow-up prompts shown in the video:**

| Step | Japanese | English |
|---|---|---|
| Size and availability | `27cmで在庫がありAI内で購入を進められる候補を探して。` | `Find an in-stock option in size 27 cm for which the purchase can be progressed within the AI.` |
| Product image | `商品画像を表示して` | `Show the product image.` |
| Variant and buyer details | `白で。山田太郎。test@example.com 1F, 6丁目-12-18 神宮前 渋谷区 東京都 150-0001` | `White. Taro Yamada. test@example.com. 1F, 6-12-18 Jingumae, Shibuya-ku, Tokyo 150-0001.` |

**Flow shown:**

1. The attached shoe photo is used for image similarity search
2. `search_products` returns candidates that can ship to Japan
3. Claude compares materials, features, availability, and purchase methods using Global Catalog metadata
4. `get_product_details` checks for an in-stock option around size 27 cm
5. Claude identifies available colors and displays the selected product image
6. The buyer selects white and provides contact and delivery details
7. `create_checkout` creates the checkout
8. Payment cannot be completed inside the AI, so Claude escalates to hosted checkout
9. Hosted checkout opens with buyer information prefilled
10. `complete_checkout` is not called inside Claude

https://github.com/user-attachments/assets/c3dbdac0-8fb0-4e03-b71a-ce5a9b0abe5b



---

## Source And Docs

- [README](../blob/main/README.md)
- [MCP server source](../blob/main/src/server.ts)
- [Catalog wrapper source](../blob/main/src/catalog.ts)
- [Checkout wrapper source](../blob/main/src/checkout.ts)
- [Shopify Global Catalog](https://shopify.dev/docs/agents/catalog/global-catalog)
- [Shopify Global Catalog extension](https://shopify.dev/docs/agents/catalog/global-catalog-extension)
- [Shopify Cart and Checkout](https://shopify.dev/docs/agents/carts-and-checkout)

## Page (UCP Concept / Overview / FAQ)

https://shopify-apac-ts.github.io/shopify-ucp-demo-mcp/docs/