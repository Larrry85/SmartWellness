# SmartWellness - Counting-calories (Project 2/3)


## 🎯 Overview

<details open><summary> </summary>
A comprehensive AI-powered wellness platform that helps users track their health metrics, receive personalized insights, and achieve their fitness goals. Features advanced AI response validation, health restriction filtering, and intelligent recommendation systems. New feature of this project is Food page.        


This is the second project in a 3-part wellness platform series:     
- **Project 1/3**: Numbers-dont-lie - Health profiles, BMI calculations, wellness scores, and AI insights
- **Project 2/3**: Counting-calories - AI-based nutrition planning and recipe generation  
- **Project 3/3**: AI Assistant - Conversational AI helper for the wellness app



</details>

---









## ✨ Features

<details><summary> </summary>


Project 2 extends the wellness platform with comprehensive nutrition features powered by advanced AI techniques.




<details>
<summary><strong>1. Meal Planning</strong></summary>

- **Purpose:** Generate and manage personalized meal plans tailored to user goals and preferences
- **AI-Powered Generation:** 5-step sequential prompting process creates daily or weekly meal plans based on user profile, health goals, dietary restrictions, allergies, and food preferences
- **Flexible Duration**: Daily or weekly meal plans
- **Customizable Structure**: 2-6 meals per day with timing preferences
- **Goal-Based Planning**: Weight loss, muscle gain, or maintenance optimization
- **Personalization**: Considers dietary preferences, allergies, calorie targets, activity level
- **Meal Customization**: Swap, regenerate, substitute ingredients, adjust portions or add custom meals
- **Nutritional Balance**: Automatic calorie and macro calculations per meal/day
- **History & Versioning**: Access and restore previous meal plan versions

---

</details>

<details>
<summary><strong>2. Recipe Management</strong></summary>

- **Purpose:** Browse, search, and filter a large database of 500+ recipes
- **Recipe Database:** All recipes include full nutritional information, ingredients, and step-by-step instructions
- **Advanced Search**: Search by name, ingredients, or cuisine
- **Two different search buttons**: Search button for SQL based search and Smart search for RAG based search
- **Smart Filtering**: Filter recipes by dietary restrictions (20 options), allergies (14: nut_free, peanut_free, tree_nut_free, shellfish_free, fish_free, egg_free, soy_free, wheat_free, sesame_free, sulfite_free, lactose_free, nightshade_free, tomato_free, apple_free), cuisine (15: mediterranean, asian, chinese, japanese, korean, thai, indian, mexican, italian, french, american, middle_eastern, greek, spanish, finnish), meal type, calories, macros, or preparation time. Cuisine filter is case-insensitive. Mediterranean is cuisine only (not dietary tag). Preferences tab and Recipe filter use same option lists.
- **Cooking Window**: Step-by-step instructions with progress tracking
- **Nutritional Visualization**: Pie charts and breakdowns per serving


- **Ingredient Substitution**: Click any ingredient to see AI-suggested alternatives.
- **Portion Adjustment:** Change serving size and see nutrition auto-recalculated. Function calling recalculates nutrition.
- **AI Recipe Generation:** Users can request the AI to generate a new, personalized recipe based on their preferences (e.g., ingredients, dietary needs).
   Note: This is separate from searching the existing recipe database.


---

</details>

<details>
<summary><strong>3. Shopping Lists</strong></summary>

- **Auto-Generation**: Automated creation from meal plans
- **Smart Categorization**: Items grouped by food category (dairy, protein, vegetables, etc.)
- **Dual View Modes**: Group by meals or by categories
- **Interactive Management**: Quantity adjustments, item removal, collection marking
- **Favorite Ingredients**: Add ingredients to favorites from shopping list
- **Favorite Lists**: Mark entire lists as favorites for quick access
- **History**: Access previous shopping lists

---

</details>

<details>
<summary><strong>4. Food Preferences</strong></summary>

- **Profile Sync**: Only 4 dietary items (vegetarian, vegan, gluten_free, dairy_free) sync between Health Profile and Food Preferences. Allergies, cuisines, and other preferences are Food-page only.
- **Additional Preferences**: Keto, intermittent fasting, paleo, meal prep, etc.
- **Macronutrient Targets**: Set calories and macros (grams or percentages)
- **Favorites & Blacklist**: Prioritize or exclude specific ingredients
- **Meal Timing**: Set meals per day (2-6) and preferred times (breakfast, lunch, dinner, snack1, snack2, snack3 — snack fields appear based on meals per day).
- **Meal Size**: Small, normal, or large portions
- **Variety Preference**: Same foods, variety, or balanced — meal plan generation avoids repeating same recipes across days when variety is preferred.
- **Prompt Aware**: Meal size & activity level preferences are highlighted in the AI strategy prompt so the generated macros and portions respect the user's energy needs.
- **Timezone**: UserFoodPreferences.timezone synced from User.notificationSettings.timezone (Settings) when missing; ensures meal times work with user's local timezone (e.g. Europe/Helsinki, America/New_York).
- **Unified Options**: Shared constants (preferenceOptions.js, foodPreferences.js) keep Preferences tab, Recipe filter, and backend in sync — 20 dietary, 14 allergies, 15 cuisines.

---

</details>

<details>
<summary><strong>5. Nutritional Analysis</strong></summary>

- **Daily & Weekly Tracking**: Calories and macros per meal/day/week
- **Visual Progress**: Progress bars with color-coded indicators
- **Macro Visualization**: Pie charts showing macro distribution
- **Deficit/Surplus Tracking**: Daily caloric balance vs. targets
- **AI-Driven Insights**: Key achievements, concerns, improvement suggestions
- **Personal vs General Mode**: Settings → Privacy toggle. Personalized uses user data; General uses generic guidelines only
- **Trend Charts**: Weekly/monthly nutrition trends
- **AI History**: Smart Analysis → AI History. Browse past insights (personalized + general), pagination, isCurrentCache per type, delete, export

---

</details>


<details>
<summary><strong>6. User Interface & Experience</strong></summary>

- **Responsive Design**: 
  - Mobile-optimized layouts (tabs adapt to screen size)
  - Tablet-friendly navigation
  - Desktop full-featured experience
  - Horizontal scrolling for compact views
- **Accessibility**: 
  - ARIA labels for screen readers
  - Keyboard navigation (1-4 for tabs, arrow keys)
  - Focus indicators
  - Semantic HTML structure
- **Dark Mode**: Full dark mode support with consistent theming
- **Export & Print**: 
  - Export meal plans to JSON
  - Print shopping lists
  - Copy to clipboard
  - Formatted text exports
- **Visual Feedback**: 
  - Loading states during AI generation
  - Toast notifications for actions
  - Empty states with helpful messages
  - Progress indicators

---  

</details>



<details>
<summary><strong>7. AI </strong></summary>


<details>
<summary>Sequential prompting</summary>

- **Sequential Prompting**: Multi-step meal plan generation (5 distinct steps)
  - **Step 1: Analyze User Profile** → Strategy
    - Input: User profile, preferences, goals, restrictions, wellness score
    - Output: Meal plan strategy (calorie distribution, macro focus, key principles, meal timing)
    - Uses: Few-shot examples (hard-coded strategy examples)
    - Parameters: Temperature 0.3, Top-p 0.9 (accuracy-focused)
  - **Step 2: Create Meal Structure** → Outline
    - Input: Strategy from Step 1
    - Output: Meal structure outline (meals per day, meal types, timing)
    - Parameters: Temperature 0.5, Top-p 0.95 (balanced)
  - **Step 3: Generate Recipes (RAG)** → Detailed recipes
    - Input: Meal structure from Step 2, user preferences
    - Output: Detailed recipes with ingredients, instructions, nutrition
    - Uses: RAG retrieval (3-5 similar recipes as few-shot examples)
    - Variety: For weekly plans, previously generated day titles passed to avoid repeating same recipes across days
    - Parameters: Temperature 0.7, Top-p 0.9 (creativity-focused)
  - **Step 4: Nutritional Analysis (Function Calling)** → Balance check
    - Input: Recipes from Step 3
    - Output: Nutritional analysis (calories, macros, balance assessment)
    - Uses: Function calling for accurate calculations
    - Parameters: Temperature 0.2, Top-p 0.8 (accuracy-critical)
  - **Step 5: Refinement** → Adjust gaps
    - Input: Recipes and nutritional analysis from Steps 3-4
    - Output: Refined recipes with adjustments for nutritional balance
    - Parameters: Temperature 0.4, Top-p 0.9 (balanced adjustments)
    - Fallback: Returns original recipes if refinement fails (graceful degradation)

---    

</details>

<details>
<summary>RAG</summary>

- **RAG (Retrieval-Augmented Generation)**: 
  - 500+ recipe database with vector embeddings (pgvector)
  - Relevance-based search using cosine similarity
  - Augmented prompt generation: augmentPrompt() combines RAG examples (formatRecipeExample) with user constraints via buildUserConstraintsFragment (allergies expanded to concrete ingredients, dietary_tags, cuisines)
  - Cuisine AI guidance: When user prefers cuisines, prompts include style guidance (typical ingredients, cooking methods, flavor profiles) and few-shot examples (e.g. Finnish → Karelian pasties, Mediterranean → Greek salad, Japanese → Miso soup) for better recipe quality
  - Reduces hallucinations and improves recipe quality
-  - **Embeddings stack**: Default vectorizer is the local `@xenova/transformers` `all-MiniLM-L6-v2` model (384 dimensions), keeping stored embeddings and pgvector columns consistent. Switching to another embedding provider (e.g., `text-embedding-3-small` with a valid `OPENAI_API_KEY`) requires rerunning `npm run reseed-recipes` (or `FORCE_RESEED=true npm run reseed-recipes`) so pgvector contains the updated vectors, but changing the Groq model does not affect embedding dimensionality.
- **Tool-calling model**: The RAG pipeline uses `GROQ_TOOL_MODEL` (default `llama-3.3-70b-versatile`) for recipe generation + function calling. You can override the env var when testing alternative Groq models; the Groq choice only affects LLM calls, not the stored embeddings.
- **Function Calling**: Accurate nutrition totals through backend helpers
  - **`executeCalculateNutrition()`**: Normalizes ingredient units (`convertIngredientsToStandard`), enriches ingredient metadata, then calls `calculateNutritionFromIngredients()`. Enforces a 30-second timeout, retries with exponential backoff (`2^attempt * 1s`), and feeds a circuit breaker that trips after repeated `ECONNREFUSED`/`ENOTFOUND`/`ETIMEDOUT` failures (holds for ~5 minutes to prevent cascading delays).
  - **`calculateNutritionFromIngredients()`**: Pure nutrition math that aggregates calories/protein/fats/carbs from normalized quantities. Used by custom meals, substitutions, portion recalculations, AI insights, and recipe portion updates.
  - **Usage highlights**: Meal plans (AI generation, meal refresh, version restore), AI insights (Step 4), recipe portion scaling, `/recipes/:id/substitute`, `/nutrition/meal-plans/:id/meals/:mealId/portion`, and `CustomMeal` saves. Swap operations only reorder meals without recalculation.
  - **Fallbacks**: When the function endpoint fails, portion adjustments scale the previous macros by the serving ratio while the circuit breaker keeps retries on a cooldown.

---  

</details>


<details>
<summary>Few-shots</summary>


- **Few-Shot Examples**: Example-based recipe generation
  - **Strategy Examples**: Hard-coded examples for Step 1 (Analyze Profile) based on common dietary patterns
  - **Recipe Examples**: RAG retrieves 3-5 similar recipes as examples for Step 3 (Generate Recipes)
  - **Cuisine Few-Shot**: When user prefers cuisines, prompts include style guidance + few-shot (Finnish → Karelian pasties, Mediterranean → Greek salad, Japanese → Miso soup) for region-accurate recipes
  - **Selection Strategy**: Recipes selected based on cosine similarity to user query, filtered by dietary restrictions and preferences
  - **Integration**: Examples formatted in prompt to guide AI response generation
  - **Fallback**: If RAG retrieval fails, generation continues without examples (graceful degradation)
- **Parameter Optimization**: Temperature and top-p adjustments for different tasks
  - **Step 1 (Analyze Profile)**: Temperature 0.3, Top-p 0.9 - Lower temperature for accurate analysis
  - **Step 2 (Create Structure)**: Temperature 0.5, Top-p 0.95 - Balanced for structured output
  - **Step 3 (Generate Recipes)**: Temperature 0.7, Top-p 0.9 - Higher temperature for creative recipe generation
  - **Step 4 (Nutritional Analysis)**: Temperature 0.2, Top-p 0.8 - Very low temperature for accuracy (uses function calling)
  - **Step 5 (Refinement)**: Temperature 0.4, Top-p 0.9 - Medium-low for balanced adjustments
  - **Rationale**: Lower temperatures (0.2-0.4) for analytical tasks, higher (0.7-0.9) for creative generation
- **Error Handling**: Graceful API error handling with recovery mechanisms
  - **Retry Logic**: Exponential backoff (1s, 2s, 4s) for transient failures
  - **Error Categorization**: VALIDATION, NETWORK, TIMEOUT, RATE_LIMIT, API_ERROR, DATABASE, UNKNOWN
  - **Caching**:  
      - Meal plans: Database cache (PostgreSQL); development 1 min TTL, production 24h TTL.
      - AI Insights (Smart Analysis, incl. nutrition insights): Database cache (AIInsights table). No TTL; returns latest matching insight per personalization type. Cache checked before AI call; cache fallback on AI failure.
  - **Graceful Degradation**: RAG continues without examples if retrieval fails; refinement returns original recipes if refinement fails
  - **Timeout Handling**: 30-second timeout for function calling operations
  - **User-Friendly Messages**: Categorized error messages with actionable guidance

---  

</details>


<details>
<summary>Model selection</summary>


The platform uses a **multi-model Groq stack**:
- Steps **1, 2, and 5** (profile analysis, structure, refinement) run on **Groq llama-3.1-8b-instant**, which is fast, free, and optimized for completion-style prompts without tool calling.
- Steps **3 (RAG recipe generation)** and **4 (function calling for nutrition analysis)** use **Groq llama-3.3-70b-versatile** (configurable via `GROQ_TOOL_MODEL`) to access tool/function calling and higher capacity for longer context windows.
Model fallback is layered: if the tool-calling model fails, the system retries with exponential backoff, falls back to cached recipes, or temporarily routes the call through the faster llama-3.1-8b-instant variant for non-tool tasks.



</details>

---

</details>













<details>
<summary><strong>8. Architecture</strong></summary>

<details>
<summary>Data Models</summary>

Project 2 introduces comprehensive nutrition-related data models using Sequelize ORM:

- **MealPlan**: Stores meal plans, including meals, nutrition, and strategy.
- **MealPlanVersions**: Saves versions of meal plans for restoring original plan.
- **Meal**: Individual meals within a plan, linked to recipes or custom meals.
- **Recipe**: 500+ recipes with full nutrition, ingredients, and preparation steps.
- **Ingredient**: 600+ ingredients with nutrition and category.
- **CustomMeal**: User-created meals.
- **ShoppingList**: Generated from meal plans, grouped by meal or category.
- **UserFoodPreferences**: Dietary preferences, allergies, targets, meal timing.
- **NutritionalLog**: Daily nutrition tracking (calories, macros).
- **RecipeEmbedding**: Vector embeddings for RAG search.

All models are documented in the `review/data_models.md` file.

---

</details>



<details>
<summary>Data Flow</summary>

Data Flow Overview:

User Input: Users enter health profile data (weight, height, goals, restrictions) in Project 1 and food preferences in Project 2.

Sync: When the Food page is accessed, Project 1’s health profile sync copies only four dietary preferences (vegetarian, vegan, gluten_free, dairy_free) into Project 2’s UserFoodPreferences; all other preferences (allergies, cuisines, mealPreparationPreferences, etc.) stay Food-page-only, and the sync always runs.

Meal Plan Generation: Both health profile and food preferences are combined and sent to the backend, where the AI generates meal plans and nutritional recommendations.

Logging & Analysis: Users log meals; these entries are stored in the NutritionalLog table. All analytics, charts, and AI insights are based on this log.

Feedback Loop: Nutrition data updates the wellness score in Project 1, and insights are shown in Home page and Smart analysis tabs.

Frontend/Backend: The frontend communicates with the backend via REST APIs for all operations; backend persists and processes all data in PostgreSQL.

See `review/data_flow.md` for detailed diagrams and flow descriptions.

---

</details>



<details>
<summary>Frontend architecture</summary>

### Frontend Architecture

- **Framework**: React 18 + Tailwind CSS
- **State Management**: React Context API (Auth, Theme)
- **Component Structure**: Modular, with reusable components for AI, nutrition, health, and layout.
- **Pages**: Route-based (Meal Plans, Recipes, Shopping Lists, Preferences)
- **Hooks**: Custom hooks for real-time updates, nutrition shortcuts, and AI insights.
- **Utils**: Nutrition calculators, text formatting, export helpers.
- **Accessibility**: ARIA labels, keyboard navigation, dark mode.

See `review/front_architechture.md` for details.

---

</details>

<details>
<summary>Backend architecture</summary>

### Backend Architecture

- **Runtime**: Node.js + Express.js
- **Database**: PostgreSQL + Sequelize ORM
- **Authentication**: JWT, Passport.js, 2FA (TOTP)
- **Security**: Helmet, rate limiting, bcrypt, AES-256 encryption
- **AI Integration**: Groq API (sequential prompting, RAG, function calling)
- **Routes**: Modular structure for auth, nutrition, AI, health, notifications
- **Utils**: Centralized error handling, AI helpers, data preparation, encryption
- **Real-time**: Socket.io for notifications and updates
- **Scheduled Tasks**: Cron jobs for reports, reminders, and data cleanup

See `review/back_architechture.md` for a full breakdown.

</details>




---

</details>








<details>
<summary><strong>9. Error handling approach</strong></summary>

**API Error Handling:**
```
| Error Type      | User Message                                 | Recovery Strategy                | Tabs Used In                |
|-----------------|----------------------------------------------|----------------------------------|-----------------------------|
| Rate Limit      | "API busy. Retrying in X seconds..."         | Retry with exponential backoff   | All (Meal Plans, Recipes..) |
| Timeout         | "Generation taking longer than expected..."  | Retry (max 3x), then fallback    | All                         |
| Network Error   | "Connection lost. Check your internet."      | Wait & retry on reconnect        | All                         |
| AI Failure      | "Could not generate plan. Try again."        | Model fallback → cache fallback  | Meal Plans, Recipes, AI Insights (Smart Analysis) |
| Validation      | "Invalid input. Please check your data."     | Show validation errors           | All forms                   |
| Search Failure  | "Search failed. Showing all recipes."        | Fallback to DB search            | Recipes                     |
| Save Failure    | "Changes not saved. Retry?"                  | Local storage backup, retry      | Shopping Lists              |
| Sync Failure    | "Could not sync with health profile."        | Manual input option  
```

- **Retry with exponential backoff:** 1s, 2s, 4s (Meal Plans, Recipes, Shopping Lists)
- **Model fallback:** If the primary AI model fails, an alternative model is used (Meal Plans, Recipes)
- **Cache fallback:** Shows the last successful result (Meal Plans, Recipes). AI Insights (Smart Analysis, including nutrition insights) also use database cache and fall back to cached insights on AI failure.
- **Local storage backup:** In the Shopping Lists tab, changes are saved to localStorage if saving fails
- **Optimistic update + rollback:** In the Preferences tab, changes are shown immediately but rolled back if saving fails
- **Partial data display:** In the Nutrition Analysis tab, if some data is missing, available data is shown (e.g., without AI insights). Note: Nutrition AI insights are generated via Smart Analysis (main AI insights) and use database cache; the daily/weekly nutrition data itself has no cache.


### Function Calling Error Handling (example)

1. **Parameter validation:**  
   - Checks for missing/invalid values (e.g., servings, ingredients)
   - Error: "Invalid input. Please check your data."
2. **try-catch in calculation:**  
   - If calculation fails, returns default values and an error message
3. **Timeout & retry:**  
   - If the function does not respond within 30 seconds, retries up to 3 times (exponential backoff)
4. **Fallback:**  
   - If all attempts fail, returns "Failed to calculate nutrition" and uses default values


**User Experience:**
- All errors are shown as clear toast notifications or inline messages.
- No blank screens: always fallback to cached or partial data.

**Centralized Error Handling Architecture**

All API and function call errors are handled through a single, centralized error handling module (`backend/utils/nutrition/errorHandling.js`).  
This module defines error categories, user-friendly messages, and recovery strategies for all nutrition-related endpoints and AI operations.

- **Consistent logic:** All tabs (Meal Plans, Recipes, Shopping Lists, Preferences, Nutrition Analysis) use the same error handling functions.
- **Single source of truth:** Error types, messages, and fallback logic are defined in one place, making maintenance and updates easy.
- **Extensible:** New error types or recovery strategies can be added centrally and will apply across the entire nutrition feature set.
- **Frontend integration:** The frontend receives standardized error responses, ensuring uniform user experience and messaging.



---

</details>







<details>
<summary><strong>10. Test Users</strong></summary>

**Test Users Food Preferences (Seeded):**

- **Sarah** (Weight Loss Journey):
  - **Dietary**: Vegetarian (profile) with Low-carb, High-fiber, Intermittent fasting extras
  - **Allergies**: Nuts
  - **Preferred cuisines**: Finnish, Mediterranean, Italian
  - **Preparation**: Cooking, Meal prep, Quick meals
  - **Targets**: 1500 kcal/day | Protein: 90g, Carbs: 150g, Fats: 50g
  - **Meals**: 4 per day (Breakfast 08:00, Lunch 12:30, Snack1 15:00, Snack2 16:30, Dinner 19:00, Snack3 20:00)
  - **Variety**: Balanced | **Size**: Normal
  - **Favorites**: Quinoa, Chickpeas, Spinach, Avocado, Sweet Potato, Lentils, Broccoli, Bell Peppers, Zucchini, Tomatoes
  - **Blacklisted**: Mushrooms, Tofu, Eggplant

- **Mike** (Muscle Building):
  - **Dietary**: High-protein, Keto, Meal prep
  - **Allergies**: Dairy
  - **Preferred cuisines**: American, Mexican, Asian
- **Preparation**: Cooking, Meal prep
  - **Targets**: 2800 kcal/day | Protein: 180g, Carbs: 40g, Fats: 180g
  - **Meals**: 4 per day (Breakfast 06:30, Snack1 10:00, Lunch 12:00, Snack2 15:00, Dinner 19:30, Snack3 21:00)
  - **Variety**: Variety | **Size**: Large
  - **Favorites**: Chicken Breast, Salmon, Eggs, Olive Oil, Avocado, Spinach, Broccoli, Almonds, Cheese, Beef
  - **Blacklisted**: Brussels Sprouts, Cabbage, Bread, Pasta, Rice, Potato, Sugar

- **Emma** (Health Maintenance):
  - **Dietary**: Gluten-free (profile) with Mediterranean-style preferences, Intermittent fasting, High-fiber
  - **Allergies**: Shellfish
  - **Preferred cuisines**: Mediterranean, Greek, Spanish
- **Preparation**: Home cooking, Quick meals
  - **Targets**: 2000 kcal/day | Protein: 120g, Carbs: 200g, Fats: 70g
  - **Meals**: 3 per day (Breakfast 08:30, Lunch 13:00, Dinner 19:30)
  - **Variety**: Variety | **Size**: Normal
  - **Favorites**: Olive Oil, Tomatoes, Feta Cheese, Whole Grain Pasta, Fish, Chickpeas, Cucumber, Red Onion, Kalamata Olives, Basil
  - **Blacklisted**: Anchovies, White Bread, Processed Meats

----

</details>


<details>
<summary><strong>11. Cross-Feature Integration</strong></summary>

**Cross-Feature Integration (Project 1 ↔ Project 2):**
- **Wellness Score Update**: Nutrition intake affects overall wellness score (adds 10% weight from nutrition score)
 - **Wellness Score Update (Project 2)**: Wellness Score now includes a dedicated Nutrition component.
  - Formula: Wellness Score = BMI Score × 27% + Activity Score × 27% + Progress Score × 18% + Habits Score × 18% + Nutrition Score × 10%.
  - API: `/api/health/wellness-score` now returns `nutrition_score` and `nutrition_weight` (e.g. `nutrition_weight: 0.1`).
  - Where visible: Smart Analysis → Progress → Wellness Score Breakdown (pie chart + progress bars), Dashboard Health Score (included in overall), Predictive Analytics (historical calculations use same formula).
- **BMI Calculation Consistency**: All views (Dashboard, Smart Analysis, Progress Charts) now calculate BMI using current weight from latest HealthMetrics entry (not startWeight from profile), ensuring consistent BMI display across the application.
- **BMI/Weight Goals**: Used to calculate calorie targets in meal plan generation
- **Activity Level**: Applied to adjust portions and macros in meal plans
- **Recipe Filtering**: Recipes filtered based on health profile data (allergies, dietary preferences)
- **Preferences Sync**: Only the 4 dietary items (vegetarian, vegan, gluten_free, dairy_free) sync between Health Profile and Food Preferences. Allergies, cuisines, and other preferences are Food-page only (UserFoodPreferences).
- **AI Architecture**: 
  - **Groq stack**: Both Project 1 and Project 2 share the same Groq client and prompting infrastructure.
  - **Model split**: Steps 1, 2, and 5 run on `llama-3.1-8b-instant` (completion-style prompts, no tool calling); Steps 3 and 4 run on `llama-3.3-70b-versatile` (RAG recipe generation plus tool/function calling).
  - `GROQ_TOOL_MODEL` controls the Step 3/4 model, while the earlier steps stay on the fast, non-tool calling variant.
- **AI Insights Integration**: Nutrition data from Project 2 used in Smart Analysis page Overview section via `ComprehensiveNutritionalInsights` component
- **Daily Progress**: Nutritional progress accessible from Health Dashboard via `DailyNutritionCard` component
- **Timezone Support**: UserFoodPreferences.timezone (IANA) synced from User.notificationSettings.timezone when missing; meal times (HH:MM) displayed in user's local time; Settings timezone affects meal plan scheduling. Test users: Sarah (Europe/Helsinki), Mike (America/New_York), Emma (Europe/London).

---

</details>



<details>
<summary><strong>12. Keyboard Shortcuts</strong></summary>

**Quick Navigation:**

- **1**: Switch to Meal Plans tab
- **2**: Switch to Recipes tab
- **3**: Switch to Shopping Lists tab
- **4**: Switch to Preferences tab
- **←**: Previous tab
- **→**: Next tab

---

</details>




<details>
<summary><strong>13. Security aspects</strong></summary>

Here are the security mechanisms used in Project 2 (Counting-calories), with their actual code locations:

1. **Hash & Salt**      

When a user registers or changes their password, the password is automatically hashed and salted using the bcryptjs library (12 salt rounds).

Where: `User.js` (beforeCreate/beforeUpdate hook), `authBasic.js` (login, password reset).     
The password is only stored as a hash, never in plain text.

Why:
Prevents password leaks: even if the database is compromised, attackers cannot retrieve the original passwords.

---

2. **JWT (JSON Web Token)**      

When a user logs in, the backend generates a JWT token containing the user's ID, which expires in 15 minutes.

Where: `middleware/auth.js` (`authenticateToken`). All `/api/nutrition` routes require JWT via `authenticateToken`.     
The token is sent to the frontend and stored in browser memory.

What it is:
A JWT is a signed, short-lived token that allows the user to prove their identity without sending their password on every request.

---

3. **Rate Limit, DoS & Brute Force + 2FA**      

Express-rate-limit restricts the number of API requests (100/min/IP).
All /api/ routes are protected, including all Project 2 nutrition endpoints.

Where: `server.js` (lines 220–226), `riskBased2FA.js`, `LoginAttempt` model.     
Login attempts are tracked. If suspicious activity is detected (e.g., multiple failed attempts, new IP/device), a 2FA code is required.

Why:
Prevents denial-of-service attacks and password guessing.

---

4. **Input Validation**    

User inputs are validated:     
- Auth routes: `express-validator` library (email format, password length, field types).
- Project 2 nutrition routes: Manual validation (required fields, enum checks, type checks, length limits).

Where (Project 2): `customMeals.js` (name length ≤255, mealType enum, ingredients array check), `mealPlans.js` (title length ≤255), `nutritionLogs.js` (date + mealType required, nutrition values required), `recipes.js` (search term, meal type, difficulty level enum checks).

Why:
Prevents invalid or malicious data from entering the system.

---

5. **Input Sanitization**     

All user-facing text fields are sanitized using `sanitize.js` (`sanitizeString` / `escapeHtml`):      
HTML special characters (`<`, `>`, `&`, `"`, `'`, `/`) are escaped to HTML entities.    
Whitespace is trimmed.      
Length limits enforced where applicable.

Where (Project 2):
- `customMeals.js`: name, instructions sanitized on create and update.
- `mealPlans.js`: meal plan title sanitized on rename.
- `shoppingLists.js`: shopping list name sanitized on update.
- `recipes.js`: search term sanitized, recipe generate title/cuisine/preferences sanitized.
- `nutritionLogs.js`: meal name sanitized before storage.
- `index.js`: ingredient search query sanitized and SQL-escaped.

What it protects against:
Prevents harmful data (e.g., XSS, injection) from being stored in the database.

---

6. **Sequelize ORM**    

All database queries use Sequelize ORM, which uses parameterized SQL.
Raw `literal()` queries use escaped inputs (single quotes doubled).

Where: All Project 2 routes (`mealPlans.js`, `recipes.js`, `shoppingLists.js`, `customMeals.js`, `preferences.js`, `nutritionLogs.js`, `index.js`).

Why:
Prevents SQL injection, as user input is never directly concatenated into SQL statements.

```
// Safe (Sequelize + parameterization)
const ingredients = await Ingredient.findAll({
  where: {
    label: { [Op.iLike]: `%${sanitizedQuery}%` }
  }
});
```
Without an ORM, someone might hand-write a query like:
```
const query = req.query.q || '';
const sql = `SELECT id, label FROM ingredients WHERE LOWER(label) LIKE '%${query.toLowerCase()}%'`;
const ingredients = await db.query(sql); // vulnerable to SQL injection if query contains `' OR '1'='1`
````
Any malicious value in query (e.g., ' OR '1'='1' --) would break out of the string and could return every row or even modify data. 

---

7. **XSS Protection**      

The backend uses the helmet middleware, which sets XSS-protective HTTP headers (Content-Security-Policy, X-Content-Type-Options, etc.).
All user inputs are sanitized before storage (see point 5).
Cookies are set as httpOnly, so JavaScript cannot access them.

Where: `server.js` (`helmet()` middleware), `sanitize.js` (input sanitization), session cookie config (`httpOnly: true`).

What it protects against:
Prevents malicious JavaScript from running in the user's browser.

---

8. **CSRF Protection**     

All session cookies are set with `sameSite: 'strict'`.
This prevents cookies from being sent in cross-site requests.

Where: `server.js` (session cookie config, line 239).

Why:
SameSite prevents CSRF attacks without a separate CSRF token.

---

9. **Data Leaks Protection (PII filtering + Encryption)**     

All data sent to AI is filtered: PII (personally identifiable information) is removed (e.g., name, email, date of birth).
Sensitive fields in the database (name, email, date of birth, health metrics) are encrypted with AES-256-GCM.
Passwords, 2FA secrets, etc. are never sent to the frontend.

Where:
- `aiDataPreparation.js` (Project 2): `prepareFoodDataForAI()` — removes userId, includes only anonymized health data and food preferences.
- `encryption.js`: AES-256-GCM encryption/decryption for User (email, firstName, lastName, dateOfBirth) and HealthMetrics (notes, blood pressure, heart rate, temperature).

Why:
Prevents personal data from leaking to third parties or AI services.

---

10. **Circuit Breaker (Project 2)**     

Function calling operations use a circuit breaker pattern that trips after 5 consecutive network failures (`ECONNREFUSED`, `ENOTFOUND`, `ETIMEDOUT`), resetting after 60 seconds to prevent cascading delays.

Where: `functionCalling.js` (lines 26–49).

Why:
Prevents cascading failures when external services are down, protecting system stability.

---

11. **Centralized Error Handling (Project 2)**     

All Project 2 API routes use `withErrorHandling` wrapper for centralized error handling with categorized error types (VALIDATION, NETWORK, TIMEOUT, RATE_LIMIT, API_ERROR, DATABASE), retry logic with exponential backoff, and cache fallback. Routes covered: meal plans, recipes, shopping lists, custom meals, nutritional analysis, preferences, nutrition logs, and ingredient search/list.

Where: `errorHandling.js` (`categorizeError`, `retryWithBackoff`, `withErrorHandling`, `withCache`). Used by all nutrition routes including `nutritionLogs.js` and `index.js` ingredient endpoints.

Why:
Ensures consistent, user-friendly error responses and graceful degradation across all nutrition features.

---

12. **Standardized Rate Limit Response (Project 2)**     

Express rate limiter returns a standardized JSON error response `{ success: false, message, errorType: 'RATE_LIMIT_ERROR', statusCode: 429 }` matching the centralized error format used by all other error paths.

Where: `server.js` (rate limiter configuration).

Why:
Ensures the frontend receives a consistent error format regardless of whether the error originates from rate limiting middleware or route-level error handling.

</details>



</details>



---














## 📖 Usage
<details><summary> </summary>
<details>
<summary><strong>** THREE-step Setup **</strong></summary>

<details>
<summary><strong>STEP 1: Install Docker</strong></summary>

| Platform | Installation |
|----------|-------------|
| **Mac** | Download [Docker Desktop](https://www.docker.com/products/docker-desktop/) → Install `.dmg` → Open Docker |
| **Windows** | Download [Docker Desktop](https://www.docker.com/products/docker-desktop/) → Install `.exe` → Restart → Open Docker |
| **Linux** | `sudo apt update && sudo apt install docker.io docker-compose` → `sudo systemctl start docker` |

---
</details>

<details>
<summary>Docker Commands info</summary>

---
Basic Commands

**Note:** Use wrapper scripts instead of `docker-compose` directly. Wrapper scripts automatically create placeholder files if they are missing.

**Scripts for different environments:**
- **Linux / macOS / WSL2:** [`./docker-compose-wrapper.sh`](docker-compose-wrapper.sh)
- **Windows (PowerShell):** [`.\docker-compose-wrapper.ps1`](docker-compose-wrapper.ps1)
- **Windows (Command Prompt):** [`.\docker-compose-wrapper.bat`](docker-compose-wrapper.bat)       


```bash
# Start (preserves data)
./docker-compose-wrapper.sh up

# Stop
./docker-compose-wrapper.sh down

# Rebuild (after code changes)
./docker-compose-wrapper.sh up --build

# Fresh start (deletes all data)
./docker-compose-wrapper.sh down -v
./docker-compose-wrapper.sh up --build

# View logs
docker-compose logs -f backend
docker-compose logs -f frontend
```

**Periodic maintenance (prevents disk space issues):**
```bash
# Remove unused Docker volumes (run monthly)
docker volume prune

# Remove unused images (optional)
docker image prune -a

# Check Docker disk usage
docker system df
```

Manual recipe reseed: 
```bash
docker compose run --rm backend npm run reseed-recipes
```
---

**Windows (PowerShell):**
```powershell
.\docker-compose-wrapper.ps1 up
.\docker-compose-wrapper.ps1 down
```

---

</details>


<details>
<summary>Windows/WSL2 Setup and Configuration if problems</summary>

**Problems with Docker:**
```powershell
# Run as Administrator
wsl --update

# Docker Desktop → Settings → Resources → WSL Integration
# Enable "Ubuntu" → Apply & Restart
```

**Problem:** Windows Firewall blocks incoming connections by default, preventing access from other devices.
**Quick Setup (PowerShell Admin):**
```powershell
# 1. Open Windows PowerShell as Administrator
#    Right-click Start → "Windows PowerShell (Admin)" or "Terminal (Admin)"

# 2. Navigate to your project directory
#    If your project is in WSL:
cd \\wsl$\Ubuntu\home\larrry\wellness-app
#    Replace "Ubuntu" with your WSL distro name if different

#    OR if cloned in Windows filesystem:
#    cd C:\Users\YourUsername\wellness-app

# 3. Run the script
.\scripts\wsl-port-forward.ps1
```

**What it does:**
- ✅ Adds Windows Firewall rules for ports 3000, 5000, 5001
- ✅ Works in all network profiles (Private, Public, Domain)
- ✅ Safe: only allows connections on your local network (not from internet)

**Security:**
- ✅ **Safe for development** - only opens specific ports
- ✅ **Local network only** - not accessible from internet
- ✅ **Windows Firewall protected** - rules restrict access
- ⚠️ **Public WiFi:** Ports accessible to devices on same network (use ngrok for public WiFi)

**Manual Setup (if script doesn't work):**
```powershell
New-NetFirewallRule -DisplayName "Wellness-App-Port-3000" -Direction Inbound -LocalPort 3000 -Protocol TCP -Action Allow -Profile Any
New-NetFirewallRule -DisplayName "Wellness-App-Port-5000" -Direction Inbound -LocalPort 5000 -Protocol TCP -Action Allow -Profile Any
New-NetFirewallRule -DisplayName "Wellness-App-Port-5001" -Direction Inbound -LocalPort 5001 -Protocol TCP -Action Allow -Profile Any
```

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| Port already in use | `docker-compose down` then try again |
| Database connection failed | `./docker-compose-wrapper.sh down -v` then `up --build` |
| SSL certificate error | Accept in browser, or regenerate: delete `certs/` folder, restart |
| Mobile can't connect | Check firewall, use Windows IP (not WSL2 IP) |
| Slow first start | Normal (~5-10 min), Docker downloads images |


**Use your Windows IP (not WSL2 IP) for mobile access:**
```powershell
# Find Windows IP
ipconfig | Select-String "IPv4"
# Look for 192.168.x.x under "WLAN" or "Ethernet" (NOT "vEthernet (WSL)")
```

---
</details>

<details>
<summary><strong>STEP 2: Clone Repository</strong></summary>

```bash
git clone https://gitea.kood.tech/lauralevisto/counting-calories.git
cd counting-calories
```
---
</details>

<details>
<summary><strong>STEP 3: Start Docker</strong></summary>


**Linux / macOS / WSL2:**
```bash
./docker-compose-wrapper.sh up
# OR
docker compose up --build
```

**Windows (without WSL2):**
```powershell
# PowerShell (recommended)
.\docker-compose-wrapper.ps1 up
# OR
docker compose up --build
```

```cmd
# OR Command Prompt (Batch)
.\docker-compose-wrapper.bat up
# OR
docker compose up --build
```

**What happens automatically when Docker starts (first time ~5-10 min):**

- ✅ Runs setup script (`./scripts/setup-env.sh`) automatically
- ✅ Copies [`env.example`](env.example) → `.env` (if `.env` doesn't exist)
- ✅ Generates `ENCRYPTION_KEY` automatically (if missing)
- ✅ Detects your IP address and updates `FRONTEND_URL` and `CLIENT_URL` in `.env`
- ✅ Creates SSL certificates automatically with your IP address (if they are missing or IP changed)

- ✅ Docker downloads base images (node:20-alpine, postgres:15-alpine)
- ✅ Docker builds backend image automatically ([`backend/Dockerfile`](backend/Dockerfile))
- ✅ Docker builds frontend image automatically ([`frontend/Dockerfile`](frontend/Dockerfile))
- ✅ PostgreSQL database is created and configured
- ✅ Database migrations run automatically ([`complete-database-schema.sql`](backend/migrations/complete-database-schema.sql))
- ✅ Recipe database seeded (500+ recipes with nutritional data).
- ✅ Backend and Frontend start
- ✅ Test users are created automatically (Sarah, Mike, Emma with food preferences)



---
</details>

<details>
<summary>Access the App</summary>

### Same Computer
```
https://localhost:3000/login
```
---

### Other Devices (Mobile, Tablet)

**No need to search your IP manually!**  
When you run `./docker-compose-wrapper.sh up`, the setup script will automatically detect your IP address and print it in the terminal output, for example:

```
Detected IP address: 192.168.1.79
✅ Set FRONTEND_URL and CLIENT_URL to (for example) https://192.168.1.79:3000
...
Certificate includes: 192.168.1.79, 127.0.0.1, localhost
```

**How to access from other devices:**
- Open a browser on your phone/tablet (connected to the same WiFi)
- Go to the address shown in the setup output, e.g.:
```
https://YOUR_IP:3000/login
```
- If you see a certificate warning, click "Advanced" → "Proceed to site" (normal for self-signed certificates)

**Note for Windows/WSL2 users:**  
If you have problems accessing the app from other devices, see [Windows/WSL2 Setup and Configuration if problems](#windowswsl2-setup-and-configuration-if-problems) for troubleshooting and correct IP usage.

---

### Public Access (ngrok)
```bash
# Install ngrok: https://ngrok.com/download
ngrok http 3000
# Use the generated https URL
```

### SSL Certificate Warning
Click "Advanced" → "Proceed to site" (normal for self-signed certificates)

**Firefox users:** Accept SSL for both ports:
- `https://YOUR_IP:3000` (frontend)
- `https://YOUR_IP:5000` (backend WebSocket)

---
</details>

<details>
<summary><strong>Three automatically created test users</strong></summary>

**Login with test users (ready-made, email already verified):**
- `sarah.test@wellness.com` / `password123`
- `mike.test@wellness.com` / `password123`
- `emma.test@wellness.com` / `password123`

**Test user characteristics:**

| User | Goal Type | Progress Pattern | Logging Pattern | Description |
|------|-----------|------------------|-----------------|-------------|
| **Sarah** | Weight Loss (85kg → 60kg) | **Fast & Steady** | Consistent | Steady weight loss (~0.11kg/day). Consistent logging with improving mood and energy as weight decreases. |
| **Mike** | Muscle Gain (85kg → 95kg) | **Slow** | Consistent | Very slow muscle gain (~0.02-0.03kg/day). Consistent logging with high energy and excellent mood. |
| **Emma** | Weight Maintenance (65kg) | **Variable** | Consistent | Variable weight pattern (14-day cycle with ups and downs around 65kg). Consistent logging with balanced mood and energy. |

**Or register your own user** using a real email address.



</details>



---
</details>

<details>
<summary><strong>** User Flow **</strong></summary>

<details>
<summary><strong>Login / Register</strong></summary>

**Option 1: Use Test Users (Recommended for Testing)**

Test users have pre-configured profiles, 90+ daily logs, and food preferences:

| User | Email | Password | Goal | Food Preferences |
|------|-------|----------|------|------------------|
| **Sarah** | `sarah.test@wellness.com` | `password123` | Weight Loss | Vegetarian, Low-carb, 1500 kcal/day |
| **Mike** | `mike.test@wellness.com` | `password123` | Muscle Gain | High-protein, Keto, 2800 kcal/day |
| **Emma** | `emma.test@wellness.com` | `password123` | Maintenance | Mediterranean, Gluten-free, 2000 kcal/day |

✅ **Ready immediately**: Profile, daily logs, food preferences all pre-configured  
✅ **AI features work**: Smart Analysis, Meal Plans, Nutritional Insights available  
✅ **Login**: Go to `/login` → Enter email & password → Click "Sign In"

**Option 2: Register New User**

1. Go to `/register` → Fill form (name, email, password) → Check "Data Consent" → Click "Register"
2. Check email for verification link (expires in 24h)
3. Click link → Account activated → Redirect to `/login`
4. Login with your credentials

⚠️ **New users must complete before AI features work**:
- **Health Profile**: Age, gender, height, weight, goals, activity level, dietary restrictions, allergies
- **At least 1 daily log**: Weight, mood, energy, sleep, water intake
- **Food Preferences** (optional): Required for personalized meal plans

---

</details>








<details>
<summary><strong>Home</strong></summary>


**Daily Nutrition Card** (Project 2 integration):

The Dashboard displays a nutrition summary card showing:
- **Calories**: Today's intake vs. target (e.g., "1450 / 1500 kcal")
- **Progress bar**: Visual indicator with color coding
  - 🟢 Green: Within target (90-110%)
  - 🟡 Yellow: Slightly off (70-90% or 110-130%)
  - 🔴 Red: Significantly off (<70% or >130%)
- **Macros**: Protein, Carbs, Fats in grams
- **Logged meals**: Count of meals logged today
- **Link** → Navigate Smart Analysis page


---
</details>






<details>
<summary><strong>Profile</strong></summary>

**How Health Profile affects Food features (Project 2):**

```
┌─────────────────────────────────────────────────────────────────┐
│ HEALTH PROFILE (Project 1)        →   FOOD FEATURES (Project 2)│
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│ Weight + Height + Age + Gender    →   TDEE Calculation         │
│ Activity Level                    →   Calorie Target (±deficit)│
│ Goals (weight_loss/gain/maintain) →   Meal Plan calorie split  │
│                                                                 │
│ Dietary Restrictions              →   Recipe Filtering (4 synced dietary preferences) │
│ Food Allergies (Food-page only)   →   Ingredient Exclusion     │
│ Preferred Cuisines (Food-page only) →   Recipe Prioritization  │
│                                                                 │
│ BMI Value                         →   Portion Size Adjustment  │
│ Wellness Score                    →   AI Recommendations       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Example (Sarah - Weight Loss):**
- Profile: 75kg, 165cm, 28yo, female, sedentary, vegetarian
- → TDEE: ~2150 kcal → Target: 1650 kcal (500 kcal deficit based on current weight/activity)
- → Meal Plans: Only vegetarian recipes, excludes allergens
- → Portions: Normal size, balanced macros

**Auto-Sync**: Only the 4 dietary items (vegetarian, vegan, gluten_free, dairy_free) sync between Health Profile and Food Preferences. Allergies, cuisines, and other preferences are set on the Food page only.


---

</details>







<details>
<summary><strong>Smart analysis</strong></summary>

<details>
<summary>Getting AI Analysis:</summary>

**⚠️ Important Disclaimer:**
- **AI can make mistakes**: AI-generated insights and recommendations are based on patterns in your data and should not replace professional medical advice
- **Not a substitute for medical care**: Always consult healthcare professionals for medical decisions
- **Use at your own discretion**: AI insights are tools to help track your wellness, not definitive health diagnoses

**Requirements for AI Analysis:**
- ✅ Complete health profile (Age, Gender, Height, Weight required)
- ✅ At least one health metric log entry

**How Food data flows to other pages:**

```
┌─────────────────────────────────────────────────────────────────┐
│ FOOD PAGE DATA                    →   WHERE IT APPEARS          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│ Logged Meals (Food → Analysis)    →   Dashboard: Nutrition Card │
│ Daily Calories/Macros             →   Smart Analysis: Overview  │
│ Weekly Nutrition Summary          →   Smart Analysis: Progress  │
│ AI Nutritional Insights           →   AI History: Food section  │
│                                                                 │
│ Nutrition Score (calculated)      →   Wellness Score (+10%)     │
│ Historical Data                   →   Progress: Nutrition Chart │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>Overview</summary>

Wellness Score Calculation:

The Wellness Score is a composite metric reflecting overall health, calculated as:
```
Wellness Score = BMI (27%) + Activity (27%) + Progress (18%) + Habits (18%) + Nutrition (10%)
```

- **BMI, Activity, Progress, Habits:** Calculated from Project 1 logs (weight, activity, habits, progress).
- **Nutrition (10%):** Calculated from Project 2’s NutritionalLog. Measures how closely daily calorie and macro intake matches targets, consistency of meal logging, and balance of nutrients.
- **Impact:** Logging meals and meeting nutrition goals in Project 2 directly improves the Nutrition Score, which in turn raises the overall Wellness Score visible in dashboards and analytics.

---

</details>



<details>
<summary>Progress</summary>


**Historical Nutrition Chart:**

1. Click **"Detailed Analytics"** button
2. Click **"Nutrition"** button in the analytics panel
3. View historical nutrition data chart

**Chart shows:**
- **X-axis**: Date range (7 days, 30 days, 90 days selectable)
- **Y-axis**: Calories (primary), Macros (secondary)
- **Lines**: 
  - Actual calories consumed (solid line)
  - Target calories (dashed line)
  - Protein trend (optional toggle)
  - Carbs trend (optional toggle)
  - Fats trend (optional toggle)

**Data Points:**
- Daily totals aggregated from logged meals
- Gaps shown for days without logged data
- Hover for detailed breakdown per day


---

</details>





<details>
<summary>Nutrition</summary>

**Views:**

| View | Data Shown | Aggregation |
|------|------------|-------------|
| **Daily** | Calories, Protein, Carbs, Fats | Today's totals vs target |
| **Weekly** | Average daily intake | 7-day averages |
| **Monthly** | Trend analysis | 30-day patterns |

**AI Analysis includes:**
- **Key Achievements**: "Protein target met 6/7 days"
- **Concerns**: "Calorie deficit too aggressive on weekends"
- **Suggestions**: "Increase fiber intake by 20%"
- **Predictions**: "At current rate, expect 0.5kg loss/week"
- **Risks**: "Low calcium intake may affect bone health"

**Charts:**
- Calorie trend line (daily values + target line)
- Macro distribution pie chart
- Deficit/surplus bar chart


</details>



---
</details>

<details>
<summary><strong>AI History</strong></summary>


**All AI analyses are automatically saved:**

| Analysis Type | Source | Saved Data |
|---------------|--------|------------|
| **Health Insights** | Smart Analysis → Generate | BMI analysis, recommendations |
| **Nutritional Insights** | Smart Analysis → Generate | Calories, macros, AI recommendations |


**Each entry shows:**
- Generation date & time
- Analysis type icon
- Summary preview (calories, key insight)
- Click to expand: Full AI analysis with suggestions, predictions, risks

---

</details>













<details>
<summary><strong>Food (Project 2)</strong></summary>


**Project 2 & Project 1 Synchronization:**

Project 2 (Food) is tightly integrated with Project 1 (Health Profile). The backend reads the latest profile metrics (weight, BMI, goals, restrictions, activity level) whenever it generates plans or insights, while only four dietary preferences (vegetarian, vegan, gluten_free, dairy_free) are synced into UserFoodPreferences. Allergies, cuisines, and other Food-page-only preferences stay within Project 2, and nutrition logs from Project 2 still directly impact the Wellness Score in Project 1, creating a seamless feedback loop between health tracking and nutrition planning.

More info [11. Cross-Feature Integration](#11-cross-feature-integration).


<details>
<summary><strong>1. Meal Plans Tab</strong></summary>

**Generate a Meal Plan:**
1. Click **"Generate Meal Plan"**
2. Set parameters:
   - **Duration**: Daily (1 day) or Weekly (7 days)
   - **Meals per day**: 2-6
   - **Goal**: Weight Loss / Weight Gain / Maintenance
   - **Start date**: Select date
3. Click **"Generate"** → Wait 10-30 seconds (5-step AI process)

**View Plan:**
- **Daily View**: All meals with calories/macros per meal
- **Weekly View**: Summary per day with daily totals

**Customize:**
- **Swap meal**: Click meal → "Swap" → Choose replacement
- **Regenerate**: Click "Refresh" icon on meal/day/week
- **Favorite**: Click heart icon → Saved for future suggestions
- **View Recipe**: Click meal → See ingredients & instructions

**Export**: JSON / Print / Clipboard

**History**: View previous versions → "Restore" to revert

---

</details>

<details>
<summary><strong>2. Recipes Tab</strong></summary>

**Search & Filter:**
- Search by name, ingredient, or cuisine
- Filter by: Dietary (Vegetarian, Vegan, Keto), Allergies (Gluten-free, Dairy-free), Calories (min/max), Prep time

**Recipe Details (Cooking Window):**
- Ingredients list with quantities
- Step-by-step instructions (mark complete as you cook)
- Nutrition pie chart per serving
- Adjust serving size → Nutrition auto-recalculates

**AI Features:**
- **Substitute Ingredient**: Click ingredient → Groq LLM (`getAIIngredientAlternatives`, temp 0.5) returns suggestions (fallback: inferred ingredient category + recipe DB lookup). Meal macros recomputed via `calculateNutritionFromIngredients()` after substitution to keep totals accurate.
- **Generate Custom Recipe**: Enter preferences → AI creates recipe
- **Portion adjustments**: Changing servings triggers `executeCalculateNutrition()` (normalizes quantities, units, then reuses `calculateNutritionFromIngredients()`). If the function-call flow fails, the backend falls back to scaling macros by the new serving ratio.

---

</details>

<details>
<summary><strong>3. Shopping Lists Tab</strong></summary>

**View Modes:**
- **By Meals**: Ingredients grouped per meal
- **By Categories**: Grouped by type (dairy, protein, vegetables)

**Actions:**
- Adjust quantity (+/-)
- Remove item (trash icon)
- Mark collected (checkbox)
- Add to favorites (heart icon)

**Export**: JSON / Print / Clipboard

---

</details>

<details>
<summary><strong>4. Preferences Tab</strong></summary>

**Auto-Synced from Profile (4 items only):**
- Dietary restrictions: vegetarian, vegan, gluten_free, dairy_free

**Food page only (not synced from Profile):**
- Allergies (14 options incl. tomato_free, apple_free)
- Preferred cuisines (15 options)
- Additional dietary preferences: Keto, Paleo, Intermittent fasting, etc.

**Additional Settings:**
- Meal preparation style: Cooking, Meal prep, Quick meals
- Variety preference: Same foods / Variety / Balanced — meal plans avoid repeating same recipes when variety is preferred
- Meal size: Small / Normal / Large

**Macronutrient Targets:**
- Daily calorie target
- Protein, Carbs, Fats (by grams or percentages)

**Favorites & Blacklist:**
- Favorite ingredients → Prioritized in meal plans
- Blacklisted ingredients → Never suggested

**Meal Timing:**
- Meals per day (2-6)
- Preferred times: breakfast, lunch, dinner, snack1, snack2, snack3 (snack fields appear based on meals per day)
- Timezone: synced from Settings when missing

**Unified options:** Preferences tab, Recipe filter, and backend use shared constants (foodPreferences.js, preferenceOptions.js) for consistent 20 dietary, 14 allergies, 15 cuisines.



</details>






</details>

---

</details>


















<details>
<summary><strong>** Reset & Close Up **</strong></summary>

---
**Stop the Application**

```bash
# Stop Docker containers
./docker-compose-wrapper.sh down

# Or  Ctrl+C 
```


---

**Clean Up**

**Option 1: Remove volumes (removes ALL data - cleanest start)**
```bash
# Stop containers and remove volumes (this deletes all database data)
./docker-compose-wrapper.sh down -v
```
⚠️ **Note:** This removes the entire database volume. All data is permanently deleted.

**Option 2: Clear database data but keep volume structure**
```bash
# Make sure containers are running first
./docker-compose-wrapper.sh up -d

# Clear all data from tables (keeps database structure)
docker exec wellness-postgres psql -U wellness_user -d wellness_app -c "TRUNCATE TABLE \"NotificationHistory\", \"Conversations\", \"AIInsights\", \"HealthMetrics\", \"HealthProfiles\", \"Users\", \"UserFoodPreferences\", \"MealPlans\", \"MealPlanVersions\", \"Meals\", \"Recipes\", \"Ingredients\", \"CustomMeals\", \"ShoppingLists\", \"NutritionalLogs\", \"RecipeEmbeddings\", \"FoodRecommendations\" CASCADE;"

# Then stop containers (optional - if you want to stop after clearing)
./docker-compose-wrapper.sh down
```

**Option 3: Remove Docker images (forces rebuild on next start)**
```bash
# Remove specific images (optional - use if you want to force rebuild)
./docker-compose-wrapper.sh down
docker rmi wellness-backend wellness-frontend 2>/dev/null || true
```
⚠️ **Note:** Use `docker rmi` (not `docker-compose rmi`) to remove images. The wrapper script handles `docker compose` vs `docker-compose` automatically.

---

**Restart**

```bash
# Rebuild everything
./docker-compose-wrapper.sh up --build
```


</details>



</details>

---

</details>










## 🛠️ Tech Stack
<details><summary> </summary>
<details>
<summary><strong>** Frontend **</strong></summary>

- **Framework**: React 18 + Tailwind CSS
- **Routing**: React Router DOM
- **State**: React Context API + Hooks
- **HTTP**: Axios
- **Forms**: React Hook Form (listed dependency, currently unused in the codebase)
- **Charts**: Recharts
- **Real-time**: Socket.io Client
---
</details>

<details>
<summary><strong>** Backend **</strong></summary>

- **Runtime**: Node.js 20+ + Express.js
- **Database**: PostgreSQL 15 + Sequelize ORM (pgvector extension)
- **Vector Search**: pgvector extension (RAG recipe retrieval)
- **Authentication**: JWT + Passport.js (Local, OAuth Google/GitHub) + 2FA (TOTP)
- **Security**: Helmet + Rate Limiting + bcrypt
- **Email**: Nodemailer
- **AI**: Groq multi-model (llama-3.1-8b-instant for Steps 1/2/5; llama-3.3-70b-versatile via GROQ_TOOL_MODEL for recipe generation & function calling)
- **AI Techniques**: Sequential Prompting, RAG, Function Calling, Few-Shot Learning
- **Real-time**: Socket.io
- **Validation**: Express Validator

---
</details>

<details>
<summary><strong>** React & Stack Notes **</strong></summary>

Current stack orchestration:

- **Frontend**: CRA with React 18 + `react-scripts`, `npm start`, `npm run build`. Tailwind and env config live under `frontend/`.
- **Backend**: Express.js API (Node 20+) with JWT auth, AI utilities, and Sequelize migrations (`backend/package.json` scripts).
- **Root helpers**: `npm run install-all` installs everything; `npm run start-dev`/`start-prod` use `concurrently` for both servers. `docker-compose.yml` builds Postgres + backend + frontend containers.
- **Migration note**: The CRA stack stays; migrate to Vite later by reusing components, updating scripts, and pointing Docker at the new Dockerfile.

</details>

</details>

---
























## 👤 Author

Laura Levistö           
2026

</details>

</details>