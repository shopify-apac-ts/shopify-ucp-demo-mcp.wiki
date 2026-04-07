# Demo

The following demo shows a full product discovery and checkout flow using this MCP server.

**Prompt used:** `American-made jeans available in Tokyo.`

The AI agent:
1. Detects "Tokyo" from the prompt and sets `ships_to: "JP"`
2. Calls `search_products` to find American-made jeans shipping to Japan
3. Calls `get_product_details` to retrieve variants, sizes, and checkout URLs
4. Initiates checkout via `create_checkout` / falls back to `checkoutUrl` if the shop is not UCP-enabled

https://github.com/user-attachments/assets/74f64ff2-506c-49eb-85c6-74bf4cd530c8

---

For the full list of sample prompts, see the [README](../blob/main/README.md#more-sample-prompts).


