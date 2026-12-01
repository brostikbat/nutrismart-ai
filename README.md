# NutriSmart AI
### *Eat smarter. Waste less. Spend wisely.*

> **IBM SkillsBuild AI Experiential Learning Lab — Student Project**  
> Subject: Business Management | Tool: NutriSmart AI Prototype  
> Current Version: **2.0** (US Market Localization)

---

## What is NutriSmart AI?

NutriSmart AI is a web-based Intelligent Nutrition and Meal Management Assistant. It runs entirely in your browser — no installation, no account, no internet connection required after the page loads. All your data is saved automatically using your browser's **localStorage**.

---

## How to Open the App

1. Locate the file `index.html` in this folder.
2. Right-click on `index.html`.
3. Select **"Open with"** → **Google Chrome**.
4. The app will open immediately in your browser.

> **Tip:** You can also drag and drop `index.html` directly onto an open Chrome window or tab.

No special software, server, or internet connection is needed. The app works fully offline (after the page has loaded once, to download the Google Fonts).

---

## Features

### 📊 Dashboard
- Set your personal daily calorie target (kcal).
- See calories consumed today, calories remaining, and number of food entries.
- A color-coded progress bar turns green → amber → red as you approach your target.
- Displays total macronutrients: protein, carbohydrates, and fat.
- Dates are displayed in US format (e.g., Tuesday, December 1, 2026).

### 📖 Food Diary
- Browse 50 common foods with pre-loaded nutrition data (kcal, protein, carbs, fat per 100 g).
- Choose your preferred measurement unit: **grams (g)**, **ounces (oz)**, or **pounds (lb)**.
- Calories and macros are calculated automatically and accurately regardless of the unit selected.
- Add entries to your daily diary; delete any entry with the 🗑️ button.
- Running totals shown at the bottom of the table.
- Existing diary entries saved in grams are displayed correctly with full backward compatibility.

### 🧊 My Fridge
- Check off the ingredients you currently have at home.
- Use **Select All** / **Clear All** for quick management.
- Your fridge contents are saved and used by the Meal Planner.

### 🍽️ Meal Planner
- Choose your dietary preference (Any / Vegetarian / Vegan / High-Protein / Low-Carb).
- Set a maximum calories per meal and your weekly grocery budget in **US dollars ($)**.
- Click **Find Meals** to see recipes matched to your fridge and preferences.
- Each recipe card shows:
  - Estimated calories per serving
  - Preparation time and cooking time
  - Ingredient list (✅ you have it / 🛒 you need to buy it)
  - Step-by-step cooking instructions
  - Estimated additional grocery cost in **US dollars** (clearly labeled as an estimate)
- Budget filter: recipes are screened against your weekly budget divided by 14 meals (2 meals/day × 7 days) for a realistic per-meal cost check.
- Ingredient amounts displayed in US-friendly measures (oz, cups, fl oz).

---

## About "AI" in NutriSmart AI

> ⚠️ **Important — please read before your submission:**

This app uses **rule-based logic**, not generative AI.

| Feature | Technology Used |
|---|---|
| Meal recommendations | Rule-based matching algorithm (scores recipes by fridge overlap + dietary filters) |
| Calorie calculations | Pre-programmed formulas using USDA reference data |
| Nutrition data | Static database of 50 foods (USDA FoodData Central estimates) |

**Why not real AI?**  
Genuine AI integration — such as IBM watsonx.ai, OpenAI GPT-4, or Google Gemini — requires:
- A paid API subscription (typically $0.01–$0.06 per request)
- A backend server to securely store your API key
- More complex architecture beyond a single HTML file

This prototype clearly demonstrates the *concept* of AI-assisted nutrition guidance. In a real commercial version, the rule-based engine could be replaced with a live language model that generates personalized meal plans, answers nutrition questions, and adapts to user feedback.

---

## Data Sources & Disclaimers

- **Nutrition values** are estimates based on [USDA FoodData Central](https://fdc.nal.usda.gov/) reference data.
- **Calorie figures** are per 100 g and may vary based on specific brands, cooking methods, and portion measurement accuracy.
- **Grocery cost estimates** are US dollar estimates for general US supermarket pricing and are illustrative only. They do not reflect real-time prices from any specific retailer.
- This app is for **educational and informational purposes only**. It is not medical or dietary advice. Consult a qualified nutritionist or healthcare professional for personalized guidance.

---

## Version History

| Version | Changes |
|---|---|
| **v2.0** | US market localization: USD ($) prices, $100 default weekly budget, grams/ounces/pounds unit selector with auto-conversion, American English throughout, US date format, improved budget calculation logic, US-friendly recipe ingredient amounts |
| **v1.0** | Initial release: Dashboard, Food Diary, My Fridge, Meal Planner, 50 foods, 20 recipes, localStorage |

A backup of v1.0 is preserved in the `backup-v1.0/` folder.

---

## Technical Details

| Item | Detail |
|---|---|
| File | `index.html` (single self-contained file) |
| Languages | HTML5, CSS3, Vanilla JavaScript (ES6+) |
| Framework | None — zero external dependencies |
| Data storage | Browser `localStorage` (data persists between sessions on the same device) |
| Internet required | Only for Google Fonts (Inter typeface); app logic works offline |
| Browser support | Chrome, Edge, Firefox, Safari (modern versions) |
| Foods in database | 50 items |
| Recipes in database | 20 recipes |
| Currency | US Dollars ($) |
| Measurement units | Grams, Ounces, Pounds (auto-converts to grams for calorie calculation) |
| Date format | US format (Weekday, Month Day, Year) |

---

## Project Information

- **Project Name:** NutriSmart AI
- **Slogan:** Eat smarter. Waste less. Spend wisely.
- **Program:** IBM SkillsBuild AI Experiential Learning Lab
- **Subject Area:** Business Management
- **Primary Color:** `#15803D` (Green)

---

*This README was updated for NutriSmart AI v2.0 — US Market Localization.*
