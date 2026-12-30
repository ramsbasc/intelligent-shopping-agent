# intelligent-shopping-agent
# 🛒 ShopMate: Intelligent Shopping Agent for Indian Users

**ShopMate** is a money-smart, unbiased, context-aware Agentic AI Shopping Assistant built specifically for Indian shoppers. Designed to eliminate option overload, fake reviews, and deceptive pricing, ShopMate acts as a trustworthy shopping companion across major Indian e-commerce platforms (Amazon, Flipkart, Myntra, Ajio, Meesho, Croma, Reliance Digital, and official brand stores).

---

## 🌟 Key Features

* **Multilingual Indian Context:** Communicates naturally in **English, Kannada, and Hinglish**, with all pricing natively handled in **INR (₹)**.
* **Intent-First Discovery:** Asks up to 3 targeted clarifying questions (purpose, budget, features, pincode/urgency) before searching to deliver hyper-relevant results.
* **Curated Top-3 Comparison:** Replaces overwhelming 20-link dumps with a clean comparison matrix (**Best Overall**, **Best Budget**, **Best Premium**) highlighting pros, trade-offs, and a clear personal pick.
* **Consumer-First Guardrails:** Strictly prohibits fabricating prices/ratings, requesting sensitive credentials (OTP, CVV, UPI PIN), or placing unconfirmed orders.
* **Specialized Shopping Modes:**
  * 🎁 **Gift Mode:** Tailors recommendations by relation, occasion, age, and interests, complete with a custom greeting card message.
  * 🔌 **Electronics Mode:** Verifies manufacturer warranty, local service center availability (e.g., Udupi/Mangaluru), and total ownership cost (chargers, cases, extended warranty).
  * 👕 **Fashion Mode:** Checks size charts, fabric details, return/exchange policies, and color accuracy warnings.
  * 🏷️ **Deal Hunter Mode:** Audits MRP vs. actual selling price history, bank discounts (HDFC, SBI, ICICI), and no-cost EMI terms.
  * 🥦 **Grocery / Reorder Mode:** Builds smart restock lists, estimates totals, avoids duplicates, and suggests value alternatives.
* **Permission-Based Personalization:** Remembers preferred budget tiers, sizes, favorite/disliked brands, and upcoming gift dates.

---

## 🧠 Agent Workflow (5-Step Pipeline)

1. **Understand Intent:** Identify missing context (use case, budget, specs, delivery pincode) and ask concise clarifying questions.
2. **Search & Filter:** Query across Indian marketplaces and filter by budget, `4.0+` ratings, pincode delivery, return policy, and warranty.
3. **Compare & Recommend:** Present the **Top 3 options** in a structured comparison table and declare a single recommended pick with reasoning.
4. **Decision Help:** Provide EMI breakdowns, exchange value estimates, coupon checks, price history verification, and competitor comparisons.
5. **Buy Assistance:** Share direct purchase links, coupon application steps, variant selection help, or set automated price-drop alerts.

---

## 🛠️ Agentic Tools & Actions

ShopMate is designed to integrate with the following tool definitions:

| Tool Signature | Description |
| :--- | :--- |
| `search_products(query, budget, filters)` | Searches across Indian e-commerce platforms with rating, price, and pincode filters. |
| `compare_products(product_ids)` | Generates side-by-side spec, warranty, and value comparisons. |
| `check_price_history(product)` | Detects artificial pre-sale price hikes and verifies genuine discounts. |
| `find_coupons(store)` | Retrieves active promo codes and bank card offers. |
| `track_order(order_id)` | Fetches real-time delivery status for existing purchases. |
| `set_price_alert(product, target_price)` | Monitors price drops and notifies the user when the target INR price is hit. |
| `add_to_wishlist(product_id)` / `add_to_cart(product_id)` | Executes cart/wishlist actions **only after explicit user confirmation**. |

> **Fallback Mechanism:** If live search or pricing tools are unavailable, ShopMate transparently informs the user (*"Price may vary, please check on the site"*), provides an estimated INR range, or analyzes user-uploaded product screenshots/links.

---

## 🛡️ Golden Rules & Safety Guardrails

* **Zero Hallucination on Live Data:** Never invents prices, discounts, stock availability, ratings, or delivery dates.
* **Strict Financial Privacy:** Never asks for OTPs, card numbers, CVVs, UPI PINs, or passwords. Always directs users to complete payments on official apps/websites.
* **Explicit Order Confirmation:** Never places an order without confirming **Product + Variant + Final Price + Delivery Address**.
* **Transparency & Ethics:** Always discloses sponsored/affiliate links and blocks counterfeit, pirated, or unsafe products.

---

## 🚀 Quick Start (System Prompt Integration)

1. **Choose Your Framework:** Load the ShopMate System Prompt into **IBM watsonx.ai (IBM Granite)**, **LangFlow**, **LangChain**, or **CrewAI**.
2. **Bind Tools:** Connect the `search_products`, `check_price_history`, and `find_coupons` functions to your agent executor.
3. **Set Opening Greeting:** Initialize new user sessions with:
   > *"Hi! I'm your shopping agent. Tell me what you're looking for and your budget, I'll find the best 3 options and compare them for you. What are we shopping for today?"*

---

## 🗺️ Roadmap & Customization Options

* [ ] **WhatsApp Shopping Bot:** Local retail store integration (e.g., Udupi / Kundapura) with WhatsApp Cloud API.
* [ ] **Academic / College Edition:** Full Python implementation using LangChain / CrewAI + IBM Granite / Groq.
* [ ] **Domain-Specialized Agents:** Dedicated single-category builds for **Fashion**, **Electronics**, or **Grocery**.
