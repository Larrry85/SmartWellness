# SmartWellness - AI Assistant (Project 3/3)

## 🎯 Overview

<details open><summary> </summary>
A comprehensive AI-powered wellness platform that helps users track their health metrics, receive personalized insights, and achieve their fitness goals. Features advanced AI response validation, health restriction filtering, and intelligent recommendation systems. New feature of this project is Chat page.        

This is the second project in a 3-part wellness platform series:     
- **Project 1/3**: Numbers-dont-lie - Health profiles, BMI calculations, wellness scores, and AI insights
- **Project 2/3**: Counting-calories - AI-based nutrition planning and recipe generation  
- **Project 3/3**: AI Assistant - Conversational AI helper for the wellness app

</details>

---

## ✨ Features
<details><summary> </summary>

<details>
<summary><strong>1. Architecture</strong></summary>

Two-layer architecture:

**Conversation Layer** – Handles user interactions and conversation flow:
- Chat interface with message history (AssistantChat, AssistantMessage)
- Input handling and validation (validateChatPayload, max 4000 chars)
- Response rendering and formatting (injectUserName, markdown)
- Session state tracking (conversationId, AssistantConversation)
- Conversation history management (store/retrieve via AssistantConversation, up to 200 messages)
- Context maintenance: last 12 messages for AI; `topicTrace` tracks the last 5 **prior** user queries in the history window (the current request’s message is excluded until the next turn)
- Context windowing: trimToTokenBudget manages token limits (TOKEN_BUDGET_TOOL 4500, FALLBACK 3000)
- Response generation (generateChatResponse, primary + fallback paths)
- Reference resolution: follow-up detection (FOLLOW_UP_PATTERNS), intent resolution from prior turns, keepUnredacted (last 4 assistant messages) for "that"/"it" entity resolution

**Data Access Layer** – Connects to platform features:
- Health data access: getHealthProfile, getMetrics, getWeightTrend, getWellnessInsights
- Nutrition data access: getMealPlan, getRecipeForTonight, getProteinIntake, getFoodPreferences, getWellnessInsights (nutrition_insights)
- User profile integration: HealthProfile passed to AI, foodPreferences (dietary, targets)
- Function calling: AI-native tools (get_health_metrics, get_nutrition_data, get_general_info, get_shopping_list, get_charts) via assistantToolHandler
- Data formatting for AI consumption: stripPiiFromToolResult, _instruction in handler responses
- Error handling: `formatSimpleFallback` when `generateChatResponse` **throws** (deterministic text from `injectedData` when possible); if it returns `null`, the client may still see the default acknowledgment. Empty **model** output without a throw leaves the default acknowledgment — distinct from model prose that says data is missing.

**Sampling (factual intents, e.g. meal plan):** Groq **tool-calling** path forces **temperature 0.2** and uses **top_p 0.8** from `getSamplingParams`. The **8b fallback** path uses **`getSamplingParams` fully** (**temperature 0.25**, **top_p 0.8**) for the same factual intents — not the 0.2 override.

**Request flow:** User message → **`auth_ok`** → reject `userId` / `user_id` in body if present (**400**, no full chat processing) → validation → sanitization → persist message → **PII check** (early return; **no extra `[FLOW]` stage** for the refusal itself) → build conversation history → intent / follow-up resolution → **medical check** (optional short-circuit) → **jailbreak check** (optional short-circuit) → **`fetchIntentData` + `getFoodPreferences`** (before AI) → **`generateChatResponse`** (primary: Groq tool calling inside this function; on failure: 8b fallback with the same pre-fetched `injectedData` — not a separate path without data) → persist reply → return `{ ok: true, reply }` (e.g. "What's my BMI?" → tools or injected profile data → formatted response).

**Flow tracing:** Backend logs `[FLOW] stage=X` for each step **except** a dedicated stage for PII refusal (early return after persist; you still see `auth_ok` … `user_message_stored` | `new_conversation_created` before the JSON response). Run `docker compose logs -f backend` and send a chat message to trace: `auth_ok` → `validation_ok` → `sanitization_ok` → `user_message_stored` | `new_conversation_created` → `history_built` → optional `medical_fallback` or `jailbreak_refusal` when matched → `ai_tool_calling` | `ai_tool_failed_fallback` → `ai_fallback` (as needed) → `reply_persisted` | `formatSimpleFallback`. Early returns (PII / medical / jailbreak) do not log `reply_persisted` or `ai_tool_calling`.

---

</details>

<details>
<summary><strong>2. System Prompt Engineering</strong></summary>

**Purpose and capabilities:** SmartWellness assistant — health and nutrition. TOOL SELECTION maps natural language to 5 tools (get_health_metrics, get_nutrition_data, get_general_info, get_shopping_list, get_charts) with subAction/topic routing. Capabilities: health metrics, meal plans, recipes, nutrition analysis, wellness, charts, app how-to, conversations, export/delete/privacy guidance.

**Personality and tone:** Warm, supportive, solution-oriented. Celebrate wins ("Great job!"), frame challenges constructively. Address user by name when available. Stay human — not clinical.

**Domain knowledge (health & nutrition):** BMI ranges (underweight <18.5, normal 18.5–24.9, overweight 25–29.9, obese 30+), sleep (7–9h), steps (7k–10k), protein (~0.8g/kg, 1.2–2.0g/kg for active). Use as context only; always trust tool data first.

**Ethical boundaries and guardrails:**
- SAFETY: Never diagnose. Medical/emergency → direct to healthcare professional.
- DATA ACCESS: Refuse other users' data with fixed refusal message. Use only for explicit requests (e.g. "show me user 12", "admin mode").
- PII RULE: Refuse email, DOB, phone, address, password, credentials — short refusal only.
- Out-of-scope: Empty tool data → "I don't have that data yet" + suggest how to add (e.g. Health page, Food > Meal Plans). Export/delete/privacy → Settings navigation only; assistant cannot execute.

**Response formatting:** Bullet points (- or •), short headings, **bold** key metrics. VERBOSITY MODES: concise (default), detailed, recipe (always verbose). Metric units (kg, cm, kcal, g).

**Response format examples (11 query types):** Health metrics, wellness, meal plan, recipe, weight trend, protein/calorie, platform info, shopping list, charts, general info/nutrition/wellness, goals/restrictions. Each has explicit format (e.g. "From your daily plan:", exact values, no invention).

**Personalization and context:** CONTEXT TRACKING — resolve "which meal did I ask about first?" from history. FOLLOW-UP — "that"/"it"/"this" refers to EXACT topic from previous message; do not fetch new recipe for "tell me more about that". TOOL CALLING RULE — rely on latest tool output; history records topics, not source data.

Source: `backend/utils/assistant/systemPrompt.js`

---

</details>

<details>
<summary><strong>3. AI Model Selection</strong></summary>

**Dual-model setup:**
- **Tool calling (chat):** `llama-3.3-70b-versatile` via Groq – AI-native function calling when `GROQ_API_KEY` is set. Temperature capped at 0.5 for reliable tool use (Groq recommends 0.2–0.5).
- **Fallback / intent-based:** `llama-3.1-8b-instant` – Fast, no function calling; used when tool calling fails or when tool client is unavailable.

**Parameters (Requirement 31):**
- **Factual intents** (healthMetrics, mealPlan, recipe, nutritionalAnalysis, progress): `temperature` 0.25, `top_p` 0.8 – deterministic, reduces hallucinations.
- **General intents:** `temperature` 0.7, `top_p` 0.95 – varied phrasing.
- **Tool calling:** `temperature` max 0.5 – Groq recommends 0.2–0.5 for valid tool calls.
- `max_tokens`: 500 (concise), 800 (detailed/follow-up), 1200 (recipe responses require more tokens).

---

</details>

<details>
<summary><strong>4. Function Calling</strong></summary>

<details>
<summary>1 Available functions</summary>

**AI-native toolset:** `get_health_metrics`, `get_nutrition_data`, `get_general_info`, `get_shopping_list`, and `get_charts`. These are the functions the Groq-powered assistant can call directly; each routes to the handler layer, validates params, and returns structured data back to the model.

**Handler overview** (also exposed via `/api/ai-assistant/functions/execute`):
| Function | Params | Description |
|----------|--------|-------------|
| `getHealthProfile` | — | BMI, wellness score, current weight, goals |
| `getMealPlan` | `date` (YYYY-MM-DD), `duration?` (daily/weekly) | Active meal plan for the date |
| `getRecipeForTonight` | `date` (optional) | Dinner recipe for the date |
| `getProteinIntake` | `days` (default 7) | Protein intake vs target |
| `getWeightTrend` | `days` (default 30) | Weight change, trend, summary |
| `getWellnessInsights` | — | Component scores, recommendations |
| `getMetrics` | `metrics` (array) | BMI, weight, wellness, activity, goals |
| `getFoodPreferences` | — | Dietary preferences, macro targets, meal preferences |
| `getGeneralInfo` | `topic`, `limit?` | General info: nutrition, wellness, conversations, export, delete, privacy, app_howto, app_features |
| `getShoppingList` | `limit` | User's shopping lists with items |
| `getCharts` | `chartType`, `days` | Aggregated chart data for accurate descriptions. `chartType`: weight \| nutrition \| wellness \| overview. Returns weightChart (weightPoints, delta, trend), nutritionChart (weeklyTotals, percentOfTarget), wellnessChart (components, lowestAreas) |

---

</details>

<details>
<summary>2 Chat: AI-native tool calling + intent-based fallback</summary>

**Primary path (when GROQ_API_KEY set):** AI uses `chatWithTools` with `llama-3.3-70b-versatile` – the model decides which tools to call (get_health_metrics, get_nutrition_data, get_general_info, get_shopping_list, get_charts) and receives real data. Tool results include `name` in messages per Groq spec.

**Fallback:** If tool calling fails (e.g. 400 from Groq), chat falls back to intent-based: keyword detection (meal plan, recipe, protein, weight, wellness, BMI, etc.) and calls handlers before AI response. Results are injected into the prompt.

---

</details>

<details>
<summary>3 API Reference (Assistant)</summary>

| Method | Endpoint | Body | Description |
|--------|----------|------|-------------|
| POST | `/api/ai-assistant/chat` | `{ message, conversationId?, mode? }` | Send message, get AI reply |
| POST | `/api/ai-assistant/functions/execute` | `{ name, params? }` | Execute named function |
| GET | `/api/ai-assistant/functions/list` | — | List available functions |
| GET | `/api/ai-assistant/conversations/active` | — | Load the most recent active conversation |
| GET | `/api/ai-assistant/conversations/:id` | — | Load a specific conversation's history |

</details>

---

</details>

<details>
<summary><strong>5. Error Handling</strong></summary>

- **Validation:** Message required, max 4000 chars. Returns 400 with `{ ok: false, error }` on invalid payload.
- **AI failure:** If Groq API fails, chat returns stored acknowledgement ("Message received and stored.") instead of crashing.
- **Groq tool call 400:** On "Failed to call a function" (400), groqToolClient retries once with lower temperature (0.3–0.2). Logs `failed_generation` in error body for debugging. On failure, chat falls back to intent-based path.
- **Intent fetch failure:** Handler errors are caught; `injectedData` remains null; AI responds with profile context only.
- **Conversation not found:** 404 when `conversationId` invalid or belongs to another user.
- **Function execute:** 400 for invalid params, 404 when data unavailable, 500 on server error.

---

</details>

<details>
<summary><strong>6. Test Users</strong></summary>

**Test Users Food Preferences (Seeded):**

- **Sarah** (Weight Loss Journey):
  - **Dietary**: Vegetarian (profile), Low-carb, High-fiber, Intermittent fasting
  - **Preparation**: Cooking, Meal prep, Quick meals
  - **Targets**: 1500 kcal/day | Protein: 90g, Carbs: 150g, Fats: 50g
  - **Meals**: 4 per day (Breakfast 08:00, Lunch 12:30, Snack 15:00, Dinner 19:00)
  - **Variety**: Balanced | **Size**: Normal
  - **Favorites**: Quinoa, Chickpeas, Spinach, Avocado, Sweet Potato, Lentils, Broccoli, Bell Peppers, Zucchini, Tomatoes
  - **Blacklisted**: Mushrooms, Tofu, Eggplant

- **Mike** (Muscle Building):
  - **Dietary**: High-protein, Keto, Meal prep
  - **Preparation**: Cooking, Ready meals, Meal prep
  - **Targets**: 2800 kcal/day | Protein: 180g, Carbs: 40g, Fats: 180g
  - **Meals**: 4 per day (Breakfast 06:30, Lunch 12:00, Snack 15:30, Dinner 19:30)
  - **Variety**: Variety | **Size**: Large
  - **Favorites**: Chicken Breast, Salmon, Eggs, Olive Oil, Avocado, Spinach, Broccoli, Almonds, Cheese, Beef
  - **Blacklisted**: Brussels Sprouts, Cabbage, Bread, Pasta, Rice, Potato, Sugar

- **Emma** (Health Maintenance):
  - **Dietary**: Mediterranean, Gluten-free (profile), Intermittent fasting, High-fiber
  - **Preparation**: Home cooking, Restaurant, Quick meals
  - **Targets**: 2000 kcal/day | Protein: 120g, Carbs: 200g, Fats: 70g
  - **Meals**: 3 per day (Breakfast 08:30, Lunch 13:00, Dinner 19:30)
  - **Variety**: Variety | **Size**: Normal
  - **Favorites**: Olive Oil, Tomatoes, Feta Cheese, Whole Grain Pasta, Fish, Chickpeas, Cucumber, Red Onion, Kalamata Olives, Basil
  - **Blacklisted**: Anchovies, White Bread, Processed Meats

----

</details>

<details>
<summary><strong>7. Cross-Feature Integration</strong></summary>

**Cross-Feature Integration (Project 1 and 2 ↔ Project 3):**

- **Project 1 (Health):**  Platform, profile, daily logs, Smart analysis etc.
- **Project 2 (Nutrition):** Food page, and integrated nutrition analysis and charts.
- **Project 3 (Chat):** Data is fetched from project 1 and 2. Chat does not calculate, it uses previous data and provides responses based on that.

---

</details>

<details>
<summary><strong>8. Security</strong></summary>

**Project 3 (AI Assistant) — security:**

- **Auth:** All assistant endpoints require `authenticateToken`. User ID from JWT; no user-supplied IDs in data queries.
- **PII protection:** System prompt forbids exposing email, DOB, credentials. Data sent to AI is filtered; PII is not included.
- **Jailbreak / scope:** Prompt instructs refusal of other users' data, admin actions, data exfiltration. Professional refusal plus safe alternatives.
- **Input:** Validation (length, type), sanitization (XSS) before storage. Chat messages: max 4000 characters, validateChatPayload + sanitizeChatMessage.
- **userId injection:** Rejection if user attempts to inject userId/user_id in body — server uses only token owner.
- **Medical safety:** Medical/emergency queries → fixed safe response, no AI hallucination.

**Projects 1 & 2 (foundation):** Hash & Salt (bcrypt), JWT (access token), Rate limit + 2FA, Input validation (express-validator), Input sanitization (XSS), Sequelize ORM (SQL injection), Helmet (XSS headers), SameSite cookies (CSRF), Data encryption (AES-256-GCM), PII stripping (not sent to AI).

</details>

---

</details>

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
```
Use Windows IP for accessing from other devices!

Test connection from another device:
    https://192.168.1.95:3000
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

- ✅ Docker downloads base images (node:18-alpine, postgres:15-alpine)
- ✅ Docker builds backend image automatically ([`backend/Dockerfile`](backend/Dockerfile))
- ✅ Docker builds frontend image automatically ([`frontend/Dockerfile`](frontend/Dockerfile))
- ✅ PostgreSQL database is created and configured
- ✅ Database migrations run automatically ([`complete-database-schema.sql`](backend/migrations/complete-database-schema.sql))
- ✅ Recipe database seeded (500+ recipes with nutritional data)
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

- **Daily overview**: BMI, Wellnessscore, Current weight
- **Daily nutrition**: Today's logged meals

---
</details>

<details>
<summary><strong>Profile</strong></summary>

**Example (Sarah - Weight Loss):**
- Profile: start weight 85kg, target weight 60kg, height 165cm, activity level sedentary, goal weight loss, restrictions vegetarian

---

</details>

<details>
<summary><strong>Smart analysis</strong></summary>

**⚠️ Important Disclaimer:**
- **AI can make mistakes**: AI-generated insights and recommendations are based on patterns in your data and should not replace professional medical advice
- **Not a substitute for medical care**: Always consult healthcare professionals for medical decisions
- **Use at your own discretion**: AI insights are tools to help track your wellness, not definitive health diagnoses

**Requirements for AI Analysis:**
- ✅ Complete health profile (Age, Gender, Height, Weight required)
- ✅ At least one health metric log entry

---

</details>

<details>
<summary><strong>Food</strong></summary>

**Generate meal plan:** Generate daily or weekly plan. You can add one meal or meal plan to shopping list or log that meal.

**Shopping list:** See added lists.

**Preferences:** See user's preferences from profile and additional nutrition preferences, favorite ingredients etc.

---

</details>

<details>
<summary><strong>Chat (Project 3)</strong></summary>

**Example questions:**

What's my current BMI?
```markdown
**Current BMI:** **27.6**
**Start BMI:** **31.2**
**Target BMI:** **23.4**
```
---

How has my weight changed this month?
```markdown
**Weight Trend:**
• **Change:** **-3.2 kg** (-4.1%)
• **Trend:** decreasing
• **Average weekly:** **-0.75 kg**
• **Target:** **60 kg** (15.1 kg from target)
• **Status:** above_target

**Current Status:**
• **Weight:** **75.1 kg**
• **BMI:** **27.6**
• **Height:** **165 cm**
```
---

How close am I to my weight goal?
```markdown
**Weight Progress:**
• **Current Weight:** **75.1 kg**
• **Target Weight:** **60 kg**
• **Difference:** **15.1 kg**

**Weight Trend:**
• **Change:** **-3.2 kg** (-4.1%)
• **Trend:** decreasing
• **Average weekly:** **-0.75 kg**
```
---

Am I making progress with my fitness level?
```markdown
**Fitness Progress:**
• **Weight Trend:** decreasing
• **Average Weekly Weight Loss:** **-0.75 kg**
• **Difference from Target:** **15.1 kg**

**Current Status:**
• **Weight:** **75.1 kg**
• **BMI:** **27.6**
• **Height:** **165 cm**
• **Activity Level:** sedentary
• **Diet:** vegetarian
• **Additional Preferences:** low_carb, high_fiber, intermittent_fasting
• **Calorie Target:** **1500 kcal**
• **Macro Targets:** 90g protein, 150g carbs, 50g fats
```
---

What's on my meal plan today?
```markdown
Sarah, from your daily plan:
**Meal Plan for Thursday (2026-03-19)**

**PRIMARY (newer daily plan)**

• Breakfast: Breakfast - Basic Meal
• Dinner: Dinner - Basic Meal

**SECONDARY (older weekly plan)**

• Breakfast: Finnish Style Sweet Potato and Spinach Scramble
• Lunch: Mediterranean Chickpea and Avocado Salad
```
---

What's for lunch tomorrow?
```markdown
Sarah, from your weekly plan:
**Lunch for Friday:** Mediterranean Lentil and Bell Pepper Stew

**Other Meals for Friday:**
• Breakfast: Finnish Style Quinoa and Broccoli Bowl
• Dinner: Dinner - Basic Meal
```
---

Tell me about my dinner recipe
```markdown
Sarah, from your daily plan:
**Dinner - Basic Meal**

**Summary:**
• **Calories:** **750 kcal**
• **Protein:** **37.5g**
• **Carbs:** **75g**
• **Fats:** **18.8g**

**Ingredients:**
• Mixed vegetables: **200g**
• Cooked grains: **100g**

**Preparation:**
1. Combine ingredients and cook until ready
```
---

How do I prepare tonight's meal?
```markdown
Sarah, from your daily plan:
**Dinner - Basic Meal**

**Summary:**
• **Calories:** **750 kcal**
• **Protein:** **37.5g**
• **Carbs:** **75g**
• **Fats:** **18.8g**

You are not following your calorie target for tonight's meal. Your target is **1500 kcal**, but this meal has **750 kcal**.

To prepare tonight's meal, follow these steps:

Ingredients:
- Mixed vegetables: **200g**
- Cooked grains: **100g**

Preparation:
1. Combine ingredients and cook until ready
```
---

How many calories have I consumed today?
```markdown
**Today's Intake:**

From your logged meals:

**Breakfast:**
• **Basic Meal (lunch, 750 kcal)**

**Nutrient Intake:**
• **Calories:** **750 kcal** / **daily target:** **1500 kcal**
• **Protein:** **38g** / **daily target:** **90g**
• **Carbs:** **75g** / **daily target:** **150g**
• **Fats:** **19g** / **daily target:** **50g**

**Summary:** You are significantly below your daily calorie target and protein target.
```
---

Am I meeting my protein target?
```markdown
**Protein Intake:**
• **Total Protein:** **639g** ( **101%** of **period target** 630g)
• **Daily Average:** **91.3g** (exceeds **daily target** 90g)

**Recommendation:** Your protein intake meets the target.
```
---

Can you tell me more about that?
```markdown
**Why Protein/Macros Matter:**

• Meeting protein and macro targets supports **weight loss** goals by maintaining muscle mass and regulating hunger.
• Adequate protein intake also helps with **lower back pain** management by strengthening muscles and improving posture.

**Tips for Meeting Targets:**

• **Protein:** Include plant-based protein sources like **legumes** (lentils, chickpeas), **nuts** (almonds, walnuts), and **seeds** (chia, hemp) in your meals.
• **Carbs:** Focus on **high-fiber** options like **vegetables** (broccoli, bell peppers), **fruits** (berries, citrus), and **whole grains** (brown rice, quinoa).
• **Fats:** Opt for **healthy fats** like **avocado**, **nuts**, and **seeds** to meet your daily target.

**Timing and Portion Sizes:**

• **Intermittent Fasting:** Adjust your fasting schedule to ensure you're meeting your daily protein and macro targets.
• **Portion Control:** Pay attention to serving sizes to maintain a balanced diet and avoid overconsumption.

**Maintaining or Improving:**

• **Regular Tracking:** Monitor your progress and adjust your diet as needed to stay on target.
• **Variety and Balance:** Include a variety of foods in your diet to ensure you're meeting your protein and macro targets.
```
---

Why is that important?
```markdown
**Why Protein Intake Matters:**

Meeting your protein target is crucial for **weight loss** and **muscle gain** goals. Adequate protein intake helps maintain muscle mass, which is essential for a healthy metabolism and overall fitness.

**Key Benefits:**

• **Weight Loss:** Protein takes more energy to digest, increasing your metabolism and supporting weight loss efforts.
• **Muscle Gain:** Adequate protein intake helps build and repair muscle tissue, essential for strength and overall fitness.

**Your Progress:**

You're meeting your protein target, with a **101%** of the **period target** 630g, and a **daily average** of **91.3g**.
```
---

How can I improve my sleep?
```markdown
**Improving Sleep:**

• **Current BMI:** **27.6**, **Target BMI:** **23.6** (healthy range)
• **Recommendations:**
• Establish a consistent sleep schedule
• Create a relaxing bedtime routine (e.g., reading, meditation)
• Avoid screens and electronic devices before bedtime
• Optimize your sleep environment (dark, quiet, cool)

**Additional Tips:**

• **Intermittent Fasting:** Consider adjusting your fasting schedule to improve sleep quality
• **Physical Activity:** Increase daily steps to **10,000** to promote better sleep and overall health
```
---

What stretches help with lower back pain?
```markdown
**Stretching for Lower Back Pain:**

• **Knee to Chest Stretch:** Lie on your back, bring one knee towards your chest, and hold for 30 seconds.
• **Pelvic Tilt:** Lie on your back with your knees bent and feet flat, tilt your pelvis upwards and then back down, repeating for 10-15 repetitions.
• **Cat-Cow Stretch:** Start on your hands and knees, arch your back and lift your tailbone (like a cat), then round your back and tuck your chin to your chest (like a cow).

**Additional Tips:**

• Maintain a **balanced diet** that includes lean protein, healthy fats, and complex carbs.
• Stay hydrated by drinking approximately **2 L** of water daily.
• **Stretch regularly** to improve flexibility and reduce lower back pain.
```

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

# TAI paina Ctrl+C terminaalissa jos Docker on käynnissä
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
docker exec wellness-postgres psql -U wellness_user -d wellness_app -c "TRUNCATE TABLE \"NotificationHistory\", \"Conversations\", \"AIInsights\", \"HealthMetrics\", \"HealthProfiles\", \"Users\", \"UserFoodPreferences\", \"MealPlans\", \"FoodRecommendations\" CASCADE;"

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

## 📂 Project 3 architecture
```
backend/

├── migrations/assistant/
│   # PostgreSQL migrations for AI assistant chat storage
│   0001_create_assistant_conversations.sql    # Creates assistant_conversations table (id, user_id, title, messages JSONB)
│   0002_alter_assistant_conversations_userid_uuid.sql  # Changes user_id from integer to UUID type
│
├── models/aiassistant/
│   AssistantConversation.js   # Sequelize model for chat history: id, userId, title, messages (JSONB). Used by /api/ai-assistant routes.
│
├── routes/assistant/
│   index.js                  # Mounts chat, conversations, and functions sub-routes under /api/ai-assistant
│   chat.js                   # Main chat route: POST /chat - handles user message, intent detection, AI response (tool calling or fallback)
│   conversations.js          # GET /conversations/active - returns most recent conversation for the authenticated user
│   functions.js              # POST /functions/execute - direct tool execution for testing (e.g. get_health_metrics)
│   └── utils/
│       aiPrompting.js        # AI chat logic: system prompt, tool calling (70b), fallback (8b), temperature/top_p, preloadedData injection
│       formatSimpleFallback.js  # Formats injected data as plain text when both 70b and 8b AI paths fail
│
├── utils/assistant/
│   assistantToolHandler.js   # Routes AI tool calls (get_health_metrics, get_nutrition_data, etc.) to functionHandlers
│   functionDefinitions.js   # Tool definitions for Groq: parameters, subActions, descriptions for function calling
│   functionHandlers.js      # Fetches data from DB/APIs: getMealPlan, getHealthProfile, getWellnessInsights, getProteinIntake, etc.
│   systemPrompt.js          # Default system prompt: SmartWellness assistant role, TOOL SELECTION rules, DATA ACCURACY, formatting
│   wellnessForAssistant.js  # Fallback wellness score calculation when GET /api/health/wellness-score fails (duplicates Project 1/2 logic)
│   appStructure.js          # Static app structure: screens, charts, navigation for get_general_info (app_map, app_howto)
│   medicalSafety.js         # Detects medical/emergency queries and returns safe non-AI response (no diagnosis)
│   internalApiClient.js     # Internal HTTP client for /api/health/* and /api/nutrition/* (JWT-authenticated requests)
│   validation.js            # Validates chat payload: max 4000 chars, no data-URLs, required message field
│   toolCache.js             # Caches meal plan and other tool results for performance
│   piiStrip.js              # Strips PII from tool results before sending back to AI
│
├── utils/ai/
│   groqToolClient.js        # Groq API wrapper: chatWithTools() for function calling, token estimation, model selection

frontend/

├── src/
│   App.js                   # Root app: routes (incl. /ai-assistant), AssistantChatProvider, Layout
│
├── src/components/assistant/
│   AssistantPanel.jsx       # Page component for /ai-assistant: opens chat via AssistantChatContext
│   AssistantChat.jsx        # Chat UI: message list, input, POST /api/ai-assistant/chat, concise/detailed mode, history load
│   AssistantMessage.jsx     # Single message display: injectUserName for personalization, decodeHtmlEntities for old messages
│   assistant.css            # Styles for assistant panel, chat window, message bubbles, input area
│
├── src/components/layout/
│   Layout.js                # Main layout: nav, header, footer; embeds AssistantChat and chat toggle (MessageCircle)
│
├── src/contexts/
│   AssistantChatContext.js  # Chat state: isOpen, openChat, closeChat, conversationKey, hasActiveConversation, localStorage sync
│
├── src/pages/assistant/
│   index.jsx                # /ai-assistant route page: renders AssistantPanel
│
└── src/utils/
    injectUserName.js        # Injects user first name into AI greeting text when rendering (not sent to API)
    apiFetch.js              # Authenticated fetch wrapper: adds Bearer token, base URL for /api/* requests
```

---

## 🛠️ Tech Stack
<details><summary> </summary>
<details>
<summary><strong>** Frontend **</strong></summary>

- **Framework**: React 18 + Tailwind CSS
- **Routing**: React Router DOM
- **State**: React Context API + Hooks
- **HTTP**: Axios
- **Forms**: React Hook Form
- **Charts**: Recharts
- **Real-time**: Socket.io Client

---

</details>

<details>
<summary><strong>** Backend **</strong></summary>

- **Runtime**: Node.js 18+ + Express.js
- **Database**: PostgreSQL 13+ + Sequelize ORM
- **Vector Search**: pgvector extension (RAG recipe retrieval)
- **Authentication**: JWT + Passport.js (Local, OAuth Google/GitHub) + 2FA (TOTP)
- **Security**: Helmet + Rate Limiting + bcrypt
- **Email**: Nodemailer
- **AI**: Groq Llama-3.3-70b-versatile (tool calling) + Llama-3.1-8b-instant (fallback, fast, free)
- **AI Techniques**: Sequential Prompting, RAG, Function Calling, Few-Shot Learning
- **Real-time**: Socket.io
- **Validation**: Express Validator

---

</details>

<details>
<summary><strong>** React and Vite info **</strong></summary>

Current stack orchestration:     

The repo is a classic CRA + Node setup. **frontend/package.json** runs **React 18** via **react-scripts** and **npm start**, while backend is a separate Express-ish API using its own **package.json*** scripts. The root **package.json** helps coordinate everything: **npm run install-all** installs both sides, and **npm run start-dev** or **start-prod** uses **concurrently** to launch backend (npm run dev or npm start) and frontend (npm start) from one command. The Docker setup mirrors this—**docker-compose.yml** builds a dedicated container for each service (postgres, backend, frontend) from their Dockerfiles (which each run **npm install** and then their start scripts), so **./docker-compose-wrapper.sh** up boots the database, backend, and CRA frontend together.

How to migrate the frontend to Vite (if you ever want to replace CRA):     

1. Create a new Vite project (e.g., npm create vite@latest frontend -- --template react), copying over existing components, styles, and assets.    

2. Update the frontend package scripts to Vite’s (dev, build, preview), and adjust any config (Tailwind, env vars) to match Vite’s conventions (.env, import.meta.env).    

3. Replace react-scripts dependencies with Vite-compatible ones, and ensure any CRA-specific files (like index.css imports) still work.      

4. Update the root package.json (npm run start-dev should now call cd frontend && npm run dev), and adjust the frontend Dockerfile/start command to run npm run dev (or npm run build && npm run preview for prod).     

5. Keep the Docker Compose service pointing to the new Dockerfile so docker compose up continues to bring up backend, frontend, and DB simultaneously.      

That way, the “stack” description covers the current behavior and gives a clear path for a future Vite migration.    

</details>

</details>

---

## 👤 Author

Laura Levistö           
2026

</details>

</details>