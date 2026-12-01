# 🛒 continente-mcp - Shop Continente Smarter With AI

![Download](https://img.shields.io/badge/⬇_Download-continente--mcp-ff69b4?style=for-the-badge&labelColor=4b0082)

An unofficial helper that connects your AI assistant to Continente.pt, so you can search products, compare prices, look at photos, and fill your shopping cart just by chatting — no technical skills required.

**Get it here:** https://github.com/arfendy/continente-mcp/releases

---

## 🧺 What Is This?

continente-mcp is a small companion program that works quietly in the background on your computer. It acts as a bridge between your AI assistant (like Claude Desktop) and the Continente online store.

Once it is running, you can simply type things like:

- "Find me the cheapest olive oil per litre at Continente."
- "Show me this week's promotions on laundry detergent, with pictures."
- "Add two kilos of bananas and a pack of chicken breasts to my cart."
- "What did I order last month? Reorder the same coffee."

Your assistant does the clicking and searching. You just read the results and decide. Nothing is bought automatically — you always stay in control.

---

## ✨ What You Can Do

- 🔎 **Search products** across the whole Continente catalogue without opening a browser.
- 🏷️ **See promotions** and current discounts as they appear on the site.
- ⚖️ **Compare price per kilogram or per litre**, so a big box is not automatically a bargain.
- 🖼️ **Choose with photos** — results come back with product images so you recognise what you are buying.
- ❤️ **Read your favourites** list and pick up where you left off.
- 📦 **Read your past orders** to remember exactly what you bought before.
- 🛒 **Fill your cart** with the items you approve, ready for you to review and check out yourself.

---

## 🚀 Getting Started

Getting set up takes a few minutes and only needs to be done once.

### Step 1 — Download the application

Visit this link to download the application:

**➡️ https://github.com/arfendy/continente-mcp/releases**

On that page you will see a list of versions. Pick the newest one at the top. Under its description you will find a file to save to your computer. Click it, and choose a folder you can easily find again — your **Downloads** folder is perfectly fine.

### Step 2 — Keep the file somewhere permanent

Create a folder such as `C:\continente-mcp` and move the downloaded file there. Avoid leaving it in a temporary folder, because the assistant needs to find it every time you use it.

### Step 3 — Start the application

Open the folder and start the application. A small window may appear, or it may run silently in the background. Either is normal.

Leave it running while you shop. If you close it, your assistant will lose its connection and you will need to start it again.

### Step 4 — Connect your AI assistant

Open your AI assistant's settings and look for the section about connections, extensions, or "MCP servers". Add a new connection and point it at the application you just started. The typical entry looks like this:

```json
{
  "mcpServers": {
    "continente": {
      "command": "C:\\continente-mcp\\continente-mcp.exe"
    }
  }
}
```

Replace the path with the real location of your file. Save the settings and restart your assistant. When it opens, the Continente tools should be listed and ready.

### Step 5 — Try your first request

Type something simple, for example:

> "Search Continente for milk and show me the three cheapest options per litre."

If you see a list of products with prices, everything is working.

---

## 🧠 Talking to Your Assistant

You do not need special commands. Write the way you would speak to a helpful shop assistant.

**Good requests are specific.** "Show me promotions on coffee" works better than "coffee". Mentioning a budget, a brand, or a size helps the assistant narrow things down.

**Ask for comparisons.** "Which of these is cheaper per kilo?" is exactly the kind of question this tool was built for.

**Confirm before adding.** When you ask for items to be put in the cart, review the list your assistant shows you. Nothing is final until you check out on the Continente website yourself.

---

## 🖼️ Choosing With Photos

Shopping online is easier when you can see the package. Results include product photos alongside the name, price, and unit price, so you can spot the difference between two nearly identical boxes at a glance.

This is especially handy for store-brand products, where the packaging changes often and names can be confusing.

---

## ⚖️ Price Per Kilo and Per Litre

Supermarkets are clever with sizes. A 750 g pack can cost more than a 1 kg pack that looks similar on the shelf. This tool pulls the unit price for every result, so comparing is instant.

Ask things like:

- "Rank these by price per kg."
- "Is the larger pack actually better value?"
- "Find the cheapest rice per kilo, ignoring the promotions."

---

## ❤️ Favourites and Past Orders

Your Continente account already remembers a lot. The assistant can read your favourites list, so a weekly shop becomes "add everything from my favourites except the snacks".

Past orders are readable too. That means "order the same things as last month" is a single sentence instead of twenty minutes of scrolling.

---

## 🛒 Filling Your Cart

Adding items to the cart works the same way as browsing. You ask, the assistant shows you what it found, and you confirm.

The cart is filled on your real Continente account. **You still complete the purchase yourself** on the Continente website, using your normal login and payment method. This tool never pays for anything and never stores your card details.

---

## 🧰 A Little Technical Background

For the curious: this is an MCP (Model Context Protocol) server written in TypeScript. It uses a headless browser to interact with Continente.pt the same way a person would. It is unofficial and not affiliated with Continente — it simply automates the public website using your own logged-in session.

It runs locally on your computer. Your shopping data does not pass through any third-party server operated by this project.

---

## ❓ Troubleshooting

**The assistant says it cannot find Continente tools.**
The application is probably not running, or the path in your settings is wrong. Start the application again, double-check the folder location, and restart your assistant.

**I get an error about logging in.**
Open Continente.pt in your normal browser and sign in there first. The tool uses the same session, so a fresh login usually clears it up.

**Results look out of date.**
Ask the assistant to search again. Websites change frequently, and a new search pulls the latest information.

**The window closed unexpectedly.**
Reopen the application and try the request once more. If it keeps happening, download the newest version from the releases page — updates often fix these hiccups.

**Nothing happens when I ask a question.**
Make sure you are chatting with an assistant that supports connections, and that the connection is switched on in its settings.

---

## ⬇️ Download Again

**https://github.com/arfendy/continente-mcp/releases**

Visit this link to download the application whenever you need a fresh copy or want to check for a newer version.

---

## 📋 Quick Summary

1. Visit the releases page.
2. Save the newest file into a permanent folder.
3. Start the application.
4. Add the connection in your AI assistant's settings.
5. Ask for products, compare prices, and fill your cart.

That is the whole setup. After the first time, you only need to start the application and shop.

---

Keywords: ai-agents, claude, claude-desktop, continente, groceries, mcp, mcp-apps, mcp-server, mcpb, model-context-protocol, playwright, portugal, shopping, supermarket, typescript