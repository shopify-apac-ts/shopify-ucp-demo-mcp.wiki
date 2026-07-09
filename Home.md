# Demo

The following demo shows Claude mobile using this MCP server as a custom connector for product discovery and checkout handoff.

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

The AI agent:
1. Calls `search_products` to find summer shirt options
2. Responds to image and product-selection follow-ups
3. Calls `get_product_details` to retrieve variants, sizes, images, and checkout URLs
4. Confirms the selected black / M variant
5. Initiates checkout via `create_checkout` after the buyer provides shipping and contact details
6. Hands the buyer off to the hosted checkout page for payment

https://github.com/user-attachments/assets/18a35d41-172e-491f-87bd-e0f778f1d52a

---


https://github.com/user-attachments/assets/777aaa74-5622-4e18-9d01-77231b235737



For the full list of sample prompts, see the [README](../blob/main/README.md#more-sample-prompts).

# Page
https://shopify-apac-ts.github.io/shopify-ucp-demo-mcp/docs/