# SmartWellness - Numbers-dont-lie (Project 1/3)


## 🎯 Overview

<details open><summary> </summary>
A comprehensive AI-powered wellness platform that helps users track their health metrics, receive personalized insights, and achieve their fitness goals. Features advanced AI response validation, health restriction filtering, and intelligent recommendation systems.

This is the first project in a 3-part wellness platform series:
- **Project 1/3**: Numbers-dont-lie - Health profiles, BMI calculations, wellness scores, and AI insights
- **Project 2/3**: Counting-calories - AI-based nutrition planning and recipe generation  
- **Project 3/3**: AI Assistant - Conversational AI helper for the wellness app



</details>

---









## ✨ Features

<details><summary> </summary>
<details>
<summary><strong>** Security, Privacy, Authentications **</strong></summary>

- User registration with email verification
- Multiple authentication options (email/password + OAuth)
- JWT-based session management with refresh tokens
- **Two-Factor Authentication (2FA)**: Complete implementation with risk-based security
  - QR code generation for authenticator apps (Google Authenticator, Authy, etc.)
  - TOTP (Time-based One-Time Password) verification
  - Manual entry key for accessibility
  - **User-Controlled**: Users can freely enable/disable 2FA in Settings → Security
  - **Secure Disable**: Password verification required to disable 2FA
  - **Real-time Status**: Live 2FA status display (Enabled/Disabled)
  - **Risk-Based Activation**: 2FA is only required when suspicious activity is detected (new IP, new device, multiple failed attempts on untrusted devices)
  - **Trusted Device Logic**: After successful 2FA login, devices are marked as trusted - subsequent logins from the same device/IP don't require 2FA
  - **Smart Protection**: Normal logins from trusted devices/locations don't require 2FA, but suspicious logins do
- Password reset via email
- **Data Privacy & Consents**: Clear data usage consents with granular user controls
- **Data Anonymization**: PII removed before AI processing
- **API Rate Limiting**: 100 requests/minute per IP to prevent abuse
- **Security Headers**: Comprehensive security middleware (Helmet.js)
- **Privacy & Compliance**:
  - **Data Anonymization**: PII removal for AI processing
  - **User Consent**: Clear data sharing preferences
  - **GDPR Compliance**: User data control and deletion
  - **Secure Storage**: Encrypted data at rest and in transit
  - **Access Control**: Role-based permissions and authentication
  - **Flexible Data Collection**: Users control what information to share
- ⚠️ **Production Note**: HTTPS/TLS and database encryption at rest require configuration
---
</details>

<details>
<summary><strong>** User Data, Health Metrics, Profile Collection **</strong></summary>

- Comprehensive health data collection
- Basic demographics (age, gender)
- Physical metrics (height, weight) with automatic BMI calculation
- Lifestyle indicators and activity levels
- Dietary preferences and restrictions
- Fitness goals and target setting
- Initial fitness assessment
- **"Leave Empty" Functionality**: All dropdown fields support optional selection
- **Flexible Profile Completion**: Users can skip non-essential fields
- **Database Schema**: ENUM fields converted to VARCHAR for better flexibility
- **Enhanced Validation**: Proper handling of empty string values
- Data normalization and anonymization for AI processing

**Weight Tracking System**

- **Start Weight (Profile)**: Baseline weight when user began their journey (stays constant)
- **Current Weight (Daily Logs)**: Most recent weight from daily health metrics (can fluctuate)
- **Target Weight (Profile)**: Goal weight set by user
- **Progress Calculation**: `(startWeight - currentWeight) / (startWeight - targetWeight) * 100`
- **Milestone Tracking**: Dynamic milestones (1/3, 2/3, and goal) based on user's specific target with visual progress
- **Real-time Updates**: Progress automatically updates when new weight is logged
- **Data Sources**: 
  - [`HealthProfile.startWeight`](backend/models/HealthProfile.js) = Starting point (constant)
  - [`HealthMetrics.weight`](backend/models/HealthMetrics.js) = Current weight (from latest daily log)
  - [`HealthProfile.targetWeight`](backend/models/HealthProfile.js) = Goal weight (user-defined)
---
</details>

<details>
<summary><strong>** Health Analytics **</strong></summary>

- **Wellness Score Calculation**: 0-100 score based on BMI, activity level, and health metrics
- **Progress Tracking**: Goal proximity calculations and milestone tracking
- **Weekly/Monthly Summaries**: Automated health trend analysis
- **Health Trends**: Analysis of daily log patterns over time
- **Activity Analysis**: Exercise frequency and consistency tracking
- **Sleep Pattern Analysis**: Sleep quality and duration trends
- **Mood & Energy Tracking**: Wellness indicators and patterns
- **BMI Monitoring**: Automatic BMI calculation and category tracking
- **Calorie Tracking**: Activity-based calorie burn calculations
---
</details>

<details>
<summary><strong>** AI Data Preparation **</strong></summary>

- **PII Removal**: Automatic anonymization of personal data for AI processing
- **Data Normalization**: Unit conversion and standardization (kg, cm, etc.)
- **Data Structuring**: Organized data format for AI consumption
- **Recent Activity Limiting**: Optimized data selection (last 15 entries) to stay within token limits
- **Calculated Metrics**: Pre-computed progress and trends before AI processing
- **Goal Context Extraction**: Identifies primary and secondary goals from profile
- **Restriction Compilation**: Aggregates all health restrictions for filtering
- **Demographic Data**: Age and gender included (calculated from date of birth if needed)
- **Activity Pattern Analysis**: Summarizes exercise frequency and types
- **Token Optimization**: Reduces data payload to stay within 6000 token limit
---
</details>


<details>
<summary><strong>** AI Insights: Smart Analysis **</strong></summary>


<details>
<summary><strong>AI Logic</strong></summary>

- **AI Model Support**: Groq Llama-3.1-8b-instant (fast, free)
- **Personalized Health Insights**: Dynamic AI recommendations based on user goals and fitness level
- **Smart Analysis Page**: Comprehensive AI-powered health analysis including:
  - Current health status and progress evaluation
  - **My Goal**: Goal-specific recommendation section that provides targeted advice exclusively for the user's primary goal (weight loss, muscle gain, or weight maintenance)
  - Personalized AI recommendations with validation
  - Health trends and trend analysis
  - **Enhanced Progress Tracking**: Weight charts, BMI progress, milestone tracking
  - **Detailed Risk Analysis**: Health risk factors with preventive recommendations
- **AI Insights History**: Browse and compare previous AI-generated suggestions
- **Response Validation System**: Filters out recommendations that conflict with user's health restrictions (see Data Flow section for details)
- **AI Response Caching**: Intelligent caching for faster insights and reduced API costs
- **Zero-Shot vs Few-Shot Prompting**: Dynamic prompting approach based on user fitness level


**Data Sources → AI Processing → Personalized Insights**

For detailed architecture and data flow, see "App Architecture & Data Flow" section below.

---
</details>
<details>
<summary><strong>How Data Affects AI Insights</strong></summary>


| **Data Source** | **Affects AI Output** | **Impact** |
|-----------------|----------------------|------------|
| **Profile Goals** | Recommendation focus | Weight loss → calorie deficit advice<br>Muscle gain → strength training focus |
| **Profile Restrictions** | Recommendation filtering | Vegetarian → plant-based alternatives<br>Knee injury → low-impact exercises |
| **Daily Weight** | Progress tracking | Weight trends → goal proximity analysis |
| **Daily Activity** | Exercise recommendations | Activity patterns → personalized workout plans |
| **Daily Sleep/Mood** | Wellness insights | Sleep quality → recovery recommendations<br>Mood patterns → mental health insights |
| **Activity Frequency** | Fitness level assessment | Exercise consistency → adjusted difficulty levels |

**Data Requirements & Timeline**

- **Minimum for Basic Insights**: Any profile data + 1+ daily log
- **Optimal for Comprehensive Insights**: Complete profile + 10+ daily logs
- **Timeline**:
  - **Day 1**: Profile created → AI has baseline data
  - **Day 2-9**: Daily logs added → AI builds trend patterns
  - **Day 10+**: Comprehensive insights → Fully personalized recommendations

**AI Intelligence Features**

1. **Goal Recognition** → All recommendations tailored to user's primary goals
2. **Restriction Filtering** → Removes unsafe/inappropriate suggestions
3. **Trend Analysis** → Identifies progress patterns and issues
4. **Progressive Recommendations** → Adjusts advice based on fitness level and progress
5. **Contextual Awareness** → Considers time, environment, and user preferences

**Example: AI Recommendation Flow**

**User Profile:**
- Goal: Weight Loss
- Restrictions: Vegetarian, Knee Injury
- Daily Logs: 5 days cardio, 2 days strength

**AI Processing:**
1. Identifies weight loss as primary goal
2. Recognizes vegetarian dietary restriction
3. Notes knee injury limitation
4. Analyzes recent activity patterns

**AI Output:**
- **My Goal Section**: "Focus on sustainable calorie deficit strategies for weight loss" (goal-specific recommendation)
- ✅ "Focus on plant-based protein for weight loss"
- ✅ "Include swimming for cardio (knee-friendly)"
- ✅ "Track daily calories for weight loss goal"
- ❌ "Include running" (filtered - knee injury)
- ❌ "Eat lean chicken" (filtered - vegetarian)
---
</details>

<details>
<summary><strong>API Reliability</strong></summary>

- **Timeout Handling**: 45-second timeout for AI API calls with graceful fallback
- **Cached Insights Fallback**: Automatically uses cached insights if API fails or times out
- **Error Recovery**: Frontend timeout (60 seconds) with cached data fallback
- **User-Friendly Messages**: Clear error messages for timeouts, API unavailability, and configuration issues
- **Intelligent Caching**: Cached insights stored in localStorage (checked first, indefinite duration) and database (24h dedupe window, fallback) for instant access
- **Retry Logic**: Frontend automatically retries with cached data on timeout
---
</details>

<details>
<summary><strong>Context in AI Interactions</strong></summary>

- **Personalization Context**: Dynamic context based on user's personalization preference (personalized vs. general)
- **Goal-Specific Prompts**: Tailored prompts based on primary and secondary goals
- **Data Preparation**: Comprehensive data anonymization and normalization before AI processing
- **Primary/Secondary Goals**: AI considers primary goal as main focus, secondary goals as additional objectives
- **Restrictions Handling**: All restrictions (dietary, physical, medical) are included in AI context
- **Fitness Assessment**: Context includes fitness level, exercise frequency, and activity patterns
- **Trend Analysis Context**: Recent activity patterns and progress trends included in AI prompts
---
</details>

<details>
<summary><strong>Data Flow</strong></summary>

**Data Collection → AI Processing → Personalized Insights**

1. **Data Collection & Anonymization**:
   - Removes PII (personally identifiable information)
   - Normalizes units and structures data
   - Generates anonymized session identifiers

2. **AI Prompting**:
   - Goal-specific prompts based on user's primary/secondary goals
   - Personalized or general prompts based on user preference
   - Context includes restrictions, fitness level, and activity patterns

3. **Response Validation**:
   - **Health Restriction Filtering**: Automatically filters out AI recommendations that conflict with user's health restrictions
   - **12+ Restriction Types Supported**:
     - **Dietary**: Vegetarian, vegan, gluten-free, dairy-free, low-carb, low-sodium
     - **Physical**: Knee injury, back injury, shoulder injury
     - **Medical**: Diabetes, hypertension, asthma
   - **Smart Pattern Matching**: Detects forbidden terms in AI recommendations
   - **Validation Metadata**: Tracks filtering statistics and applied restrictions
   - **Real-time Filtering**: Works automatically with all AI-generated recommendations
   - Validates response quality and structure
   - Ensures goal references are present

4. **Caching & Storage**:
   - **Frontend cache (localStorage)**: Stores insights indefinitely until cleared (checked first, never expires automatically)
   - **Backend cache (database)**: Stores AI insights for 24 hours (dedupe window, used as fallback if localStorage empty)
   - **Cache priority**: localStorage → backend database → AI generation
   - Returns to frontend for display
---
</details>

<details>
<summary><strong>Predictive Analytics</strong></summary>

- **Smart Analysis Predictions Tab**: Comprehensive predictive analytics accessible through the Smart Analysis page
- **Health Score Predictions**: AI-powered predictions for 7-day, 30-day, and 1-year health score trends based on historical data
  - Uses weighted historical data analysis (more weight to recent data)
  - Considers user's current wellness score and activity level
  - Applies realistic constraints (max ±0.5 points/day change, max ±15 points in 30 days)
  - Adjusts predictions based on activity factor (sedentary=0.5, extremely_active=1.5) and wellness factor (0.7-1.3)
- **Weight Predictions**: Predictive weight trends for 7-day, 30-day, and 1-year periods
  - Based on historical weight data and current trends
  - Considers user's primary goal (weight loss, muscle gain, or maintenance)
  - Adapts to different scenarios (e.g., target already achieved, realistic progress rates)
- **AI Predictions Analysis**: Verbal AI analysis of predictions that explains what might happen based on current trends
  - Combines program-calculated predictions with AI analysis
  - Provides justifications and context for predicted outcomes
  - Starts with "Nykytilanteen mukaan nämä ovat ennustukset perusteluineen" (According to the current situation, these are the predictions with justifications)
- **Data Requirements**: 
  - Minimum 7 days of valid data for predictions
  - Uses up to 365 days of historical data (limited to 1000 records max to prevent memory issues)
  - Recent activity data (last 30 days) weighted more heavily
- **Risk Assessment**: Comprehensive health risk analysis (obesity, inactivity, hypertension, sleep deprivation)
- **Trend Analysis**: Advanced trend calculation with weighted historical data analysis
- **Preventive Recommendations**: Personalized recommendations to mitigate identified health risks
- **Confidence Scoring**: Prediction confidence levels based on data consistency and volume
- **Risk-Based Alerts**: Priority-based recommendations (urgent, high, medium, low)
- **Future Health Insights**: Predictive analytics for weight, activity, sleep, and overall wellness trends
- **Integrated Experience**: All predictive features accessible through the Smart Analysis page Predictions tab

**Prediction Logic:**
1. **Data Collection**: Gathers historical health metrics (weight, activity, sleep, wellness score) from user's daily logs
2. **Trend Calculation**: Calculates weighted trends (more weight to recent data) for health score and weight
3. **Activity Adjustment**: Adjusts predictions based on user's average activity level (last 30 days)
4. **Wellness Adjustment**: Adjusts predictions based on current wellness score (higher score = more sustainable progress)
5. **Realistic Constraints**: Applies realistic maximum change rates to prevent unrealistic predictions
6. **AI Analysis**: AI analyzes the calculated predictions and provides verbal explanation of what might happen
7. **Display**: Shows predictions in both chart format (curves) and table format (Current, 7d, 30d, 1y) on Smart Analysis Predictions tab

</details>

---
</details>

<details>
<summary><strong>** Data Visualization **</strong></summary>

- Interactive health dashboard
- BMI visualization with color-coded categories
- Wellness score circular gauge
- **Progress Charts**: Weight tracking over time with progress bars and goal indicators
- **Comparison Views**: Current vs target metrics with progress indicators
- **Milestone Tracking**: Visual progress indicators for goal achievement
- **Dashboard Layout**: Latest Task card repositioned below main metrics
- **Smart Analysis**: Enhanced progress tracking and comparison views
- **Weight Progress Charts**: Visual progress bars with gradient colors
- **BMI Progress Visualization**: Current vs. target BMI comparison
- **Enhanced Progress Tracking**: Detailed weight charts and BMI tracking
- **Risk Assessment Visualization**: Health risk factors with preventive recommendations
- Activity level heatmaps
- Goal progress tracking with milestones
- **Custom CSS Visualization**: Lightweight, performant charts without external dependencies
- **Mobile-responsive design**
---
</details>

<details>
<summary><strong>** Real-Time Features **</strong></summary>

**Real-Time WebSocket Features (All Active):**

1. **In-App Notifications** (✅ Easy to test):
   - **Display Location**: Notifications are shown only on Dashboard/Home page (not on Smart Analysis page)
   - **Notification Button**: Notifications are hidden by default and can be opened by clicking the Bell icon with notification count in the welcome bar
   - **Control**: Controlled by "In-app notifications" checkbox in Settings → Notifications
   - Test notifications: Settings → Notifications → "Send Test Notification"
   - Daily health tips: Automatically sent at 12 PM UTC (configurable in `backend/utils/scheduler.js`)
   - Health alerts: Triggered when significant health changes are detected (rapid weight changes, fever, etc.)
   - All notifications are stored in database (`NotificationHistory`) and synchronized across all devices
   - Dismissal status is stored in `User.dismissedNotifications` (JSONB) to prevent reappearing after page refresh

2. **Health Score Updates** (⚠️ Requires Dashboard to be open):
   - Real-time updates when you save a daily log entry with weight via Daily Log page
   - Broadcasts to all connected devices via WebSocket
   - **How to test**: 
     1. Open Dashboard in one tab/window
     2. Open Daily Log in another tab/window
     3. Save a new weight entry
     4. Health score should update immediately on Dashboard (check browser console for "📊 Health score update received" log)
   - **Note**: Health score update only works if Dashboard is open and WebSocket connection is active

3. **Milestone Achievements** (⚠️ Harder to test - requires actual progress):
   - **Weight Loss**: User-dependent milestones (1/3, 2/3, and goal reached) based on user's specific target weight
   - **Muscle Gain**: User-dependent milestones (1/3, 2/3, and goal reached) based on user's specific target weight
   - **Maintenance**: Based on logging days (30 days = bronze, 60 days = silver, 90 days = gold)
   - **How to test**: Set a start weight and target weight in Health Profile, then log weight changes that reach these thresholds

4. **Health Alerts** (⚠️ Harder to test - requires significant changes):
   - Rapid weight changes (>2kg/week gain or loss)
   - Fever detection (temperature ≥38°C)
   - Triggers when daily log entries show significant health metric changes

**Technical Details:**
- **Connection Status**: Live indicator showing real-time WebSocket connection status
- **Multi-Device Sync**: All notifications and milestones synchronized across all user devices via WebSocket
- **Database Persistence**: All notifications stored in `NotificationHistory` table, dismissed notifications in `User.dismissedNotifications` (JSONB)
- **Error Handling**: Graceful error handling without page reloads
---
</details>

<details>
<summary><strong>** Light/Dark Mode **</strong></summary>

- **Light Mode**: Warm cream background, turquoise primary, rose accents
- **Dark Mode**: Dark background, light text, maintained color harmony
- **Theme Toggle**: Navigation bar button for instant switching
- **Persistence**: Remembers user preference across sessions
---
</details>

<details>
<summary><strong>** Error Handling **</strong></summary>

- **API Error Handling**: Graceful error handling with user-friendly messages
- **Timeout Handling**: 45-second timeout for AI API calls with cached fallback
- **Validation Errors**: Clear validation messages for form inputs
- **Network Errors**: Automatic retry logic with cached data fallback
- **Authentication Errors**: Clear 401/403 error messages with redirect to login
- **Database Errors**: Graceful error handling without exposing internal details
- **WebSocket Errors**: Automatic reconnection with connection status indicator
- **Error Recovery**: Frontend automatically falls back to cached data on errors

</details>



</details>

---














## 📖 Usage
<details><summary> </summary>
<details>
<summary><strong>** THREE-step Setup **</strong></summary>

<details>
<summary><strong>STEP 1: Install Docker</strong></summary>

**Mac:**
1. Download [Docker Desktop](https://www.docker.com/products/docker-desktop/)
2. Install `.dmg` file
3. Open Docker → Wait for whale icon in menu bar

**Windows:**
1. Download [Docker Desktop](https://www.docker.com/products/docker-desktop/)
2. Install `.exe` file
3. Restart if prompted → Open Docker Desktop

**Linux:**
```bash
# Docker Compose V2 (new, recommended - Docker Desktop included)
# Docker Desktop installation: https://docs.docker.com/desktop/install/linux-install/

# OR Docker Compose V1 (old)
sudo apt update && sudo apt install docker.io docker-compose
sudo systemctl start docker
sudo usermod -aG docker $USER  # Optional: avoid sudo
# Log out and back in for group change
```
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


**Linux / macOS / WSL2: Recommended workflow:**
```bash
# Daily development (data preserved)
./docker-compose-wrapper.sh down
./docker-compose-wrapper.sh up

# When you want fresh start (data deleted)
./docker-compose-wrapper.sh down -v
./docker-compose-wrapper.sh up --build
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

---

**Windows (PowerShell):**
```powershell
# Start everything
.\docker-compose-wrapper.ps1 up

# Start in background (detached mode)
.\docker-compose-wrapper.ps1 up -d

# Stop everything (keeps database data)
.\docker-compose-wrapper.ps1 down

# Stop and remove volumes (DELETES database data - clean start)
.\docker-compose-wrapper.ps1 down -v
```

**Windows (Command Prompt):**
```cmd
# Start everything
.\docker-compose-wrapper.bat up

# Start in background (detached mode)
.\docker-compose-wrapper.bat up -d

# Stop everything (keeps database data)
.\docker-compose-wrapper.bat down

# Stop and remove volumes (DELETES database data - clean start)
.\docker-compose-wrapper.bat down -v

# View logs
docker-compose logs

# View logs for specific service
docker-compose logs backend
docker-compose logs frontend
docker-compose logs postgres

# Rebuild after code changes
./docker-compose-wrapper.sh up --build

# Restart a specific service
docker-compose restart backend
docker-compose restart frontend
```
---

</details>

<details>
<summary>WSL Setup in Windows (if problems using WSL)</summary>

```
cmd run as admin

wsl --update

Open Docker Desktop → Settings → Resources → WSL Integration

Make sure Ubuntu is selected.
(If not, enable "Enable integration with my default WSL distro" and check "Ubuntu".)
Press Apply & Restart.
```

---
</details>

<details>
<summary>Windows/WSL2 Firewall Configuration (for mobile/other devices access)</summary>

**⚠️ Optional:** Only needed if you want to access the app from other devices (mobile, another computer) on your network.

**Problem:** Windows Firewall blocks incoming connections by default, preventing access from other devices.

**Solution:** Add Windows Firewall rules to allow connections on ports 3000, 5000, 5001.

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

**Linux vs Windows/WSL:**

| Platform | Port Forwarding | Notes |
|----------|----------------|-------|
| **Linux** | ✅ Not needed | Docker ports are directly accessible from network |
| **macOS** | ✅ Not needed | Docker ports are directly accessible from network |
| **Windows/WSL** | ⚠️ May need script | Windows Firewall may block connections |

**Why Windows needs port forwarding:**
- Windows Firewall blocks incoming connections by default
- WSL (Windows Subsystem for Linux) runs in virtualized environment
- Port forwarding script opens firewall rules for ports 3000, 5000, 5001

**When to run port forwarding script (Windows):**
- First time setting up on Windows
- After Windows updates (firewall rules may reset)
- If mobile access stops working (firewall may have blocked ports)

**Linux users:** You can skip the port forwarding script - it's not needed!

---
</details>

<details>
<summary><strong>STEP 2: Clone Repository</strong></summary>

**Linux / macOS / WSL2:**
```bash
git clone https://gitea.kood.tech/lauralevisto/wellness-app.git
cd wellness-app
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

**What the wrapper script does automatically (before starting Docker):**
- ✅ Runs setup script (`./scripts/setup-env.sh`) automatically
- ✅ Copies [`env.example`](env.example) → `.env` (if `.env` doesn't exist)
- ✅ Generates `ENCRYPTION_KEY` automatically (if missing)
- ✅ Detects your IP address and updates `FRONTEND_URL` and `CLIENT_URL` in `.env`
- ✅ Creates SSL certificates automatically with your IP address (if they are missing or IP changed)
- ✅ Everything ready to use!

**What happens automatically when Docker starts (first time ~5-10 min):**
- ✅ Docker downloads base images (node:18-alpine, postgres:15-alpine)
- ✅ Docker builds backend image automatically ([`backend/Dockerfile`](backend/Dockerfile))
- ✅ Docker builds frontend image automatically ([`frontend/Dockerfile`](frontend/Dockerfile))
- ✅ PostgreSQL database is created and configured
- ✅ Database migrations run automatically ([`complete-database-schema.sql`](backend/migrations/complete-database-schema.sql))
- ✅ Backend and Frontend start
- ✅ Test users are created automatically (Sarah, Mike, Emma)
- ✅ HTTPS works automatically (SSL certificates created automatically by wrapper script)
- ✅ Encryption works automatically (ENCRYPTION_KEY generated by wrapper script)

**Wait for:** "🚀 Wellness App Server running on HTTP port 5000"

**Note:** Docker Compose builds images automatically - no need to build separately!


Open the app in the browser.

**Get your IP address:**

**Linux / macOS:**
```bash
hostname -I | awk '{print $1}'
# OR
ip addr show | grep "inet " | grep -v "127.0.0.1" | grep "192\.168\." | awk '{print $2}' | cut -d/ -f1 | head -1
```

**Windows / WSL2:**
```powershell
# In Windows PowerShell - find your Windows IP (NOT WSL2 IP)
.\scripts\get-windows-ip.ps1
# OR
ipconfig
# Look for "IPv4 Address" under "WLAN" or "Ethernet" adapter (NOT "vEthernet (WSL)")
```

**⚠️ Important for Windows/WSL2 users:**
- `.env` file shows WSL2 IP (e.g., `192.168.157.100`) - this is for Docker internal use
- For network access (mobile/other devices), use **Windows IP** (e.g., `192.168.1.94`)
- Run `scripts/get-windows-ip.ps1` to find your Windows IP

**Access the app:**
- **Same computer:** `https://localhost:3000/login`
- **Other devices (same network):** `https://YOUR_IP:3000/login`

**⚠️ Windows/WSL2 users - IP Address Confusion:**
- `.env` file shows **WSL2 IP** (e.g., `192.168.157.100`) - this is for Docker internal use
- For network access (mobile/other devices), use **Windows IP** (e.g., `192.168.1.94`)
- Run `scripts/get-windows-ip.ps1` to find your Windows IP
- The port forwarding script (`wsl-port-forward.ps1`) will show both IPs and tell you which one to use

**Accept the SSL certificate warning:**
   - Click "Advanced" or "Lisäasetukset"
   - Click "Proceed to site" or "Jatka sivustoon"
   - This is normal for self-signed certificates in development

**Note** Accept SSL in Firefox for both ports:

✅ https://192.168.68.53:3000 - (frontend)          
✅ https://192.168.68.53:5000 - (backend WSS)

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

---

</details>

<details>
<summary>SSL Certificate Setup info (if IP Changes)</summary>

**⚠️ Important about SSL certificates:**
- **Certificates are IP-specific** → Each cloner must create their own certificates with their IP address
- **Cannot share certificates** → If IP address changes (different WiFi, different location), new certificates must be created
- **Setup script creates certificates automatically** → No need to do manually on first time
- **If IP changes later:** 


Remove env. file and run the setup script again, which creates certificates automatically:
```bash
./scripts/setup-env.sh
```

**OR:** Create new certificates *manually* with the following commands:

```bash
# 1. Find current IP address
YOUR_IP=$(ip addr show | grep "inet " | grep -v "127.0.0.1" | grep -v "172\." | awk '{print $2}' | cut -d/ -f1 | head -1)
echo "Your IP address: $YOUR_IP"

# 2. Remove old certificates
rm -f backend/ssl/key.pem backend/ssl/cert.pem

# 3. Create new certificates with your IP address
cd backend/ssl
openssl req -x509 -newkey rsa:4096 \
  -keyout key.pem \
  -out cert.pem \
  -days 365 \
  -nodes \
  -subj "/C=FI/ST=State/L=City/O=Organization/CN=$YOUR_IP" \
  -addext "subjectAltName=IP:$YOUR_IP,IP:127.0.0.1,DNS:localhost"

# 4. Set correct permissions
chmod 600 key.pem
chmod 644 cert.pem

# 5. Restart Docker
cd ../..
docker-compose restart backend
```
And then save *key.pem* and *cert.pem* in backend/ssl folder, and add new IP *env.* file.

---
</details>


<details>
<summary>Environment Configuration info</summary>

---
What Docker Does Automatically

**Automatic configuration:**
- ✅ **Database**: PostgreSQL automatically created, configured and started
- ✅ **Database migrations**: Automatically run on first startup
- ✅ **Test users**: Automatically created in development mode (Sarah, Mike, Emma)
- ✅ **JWT Secrets**: Default values in development mode (change in production)
- ✅ **Backend/Frontend**: Automatically built and started
- ✅ **Environment variables**: Docker Compose automatically reads `.env` file (all settings from `.env` file)

**Application works without `.env` file:**
- ✅ User registration and login (email/password)
- ✅ Health profile management
- ✅ Health metrics tracking
- ✅ Database operations
- ✅ Dashboard and all basic features
- ✅ Test users (email already verified)

**What does NOT work without configuration:**
- 📧 Email verification (does not send emails)
- 🤖 AI insights (shows "API key required" message)
- 🔐 OAuth login (buttons do not work)

---
What Developer Must Do (Once)

**Developer tasks (individual settings):**

1. **API Keys (AI Features):**
   - Get Groq API key (free)
   - Add to `.env` file

2. **OAuth Credentials (Google/GitHub Login):**
   - Register Google OAuth App (Google Cloud Console)
   - Register GitHub OAuth App (GitHub Settings)
   - Add credentials to `.env` file

3. **Email Credentials (Email Verification):**
   - Create Gmail App Password (Google Account)
   - Add to `.env` file

4. **Production Secrets (Only in Production):**
   - Create strong JWT_SECRET and SESSION_SECRET
   - Do not use development default values in production

---
Why Settings Cannot Be in Repository?

**Personal and paid:**
- API keys: Paid, personal (each pays their own)
- OAuth credentials: Registered to specific domain (localhost different for each developer)
- Email credentials: Gmail accounts personal
- Security secrets: Unique and strong in production

**Solution:**
- Each developer configures their own credentials in `.env` file (or leaves them unused)
- `.env` file is in [`.gitignore`](.gitignore) → **does not go to Git repository** → cloners cannot see your keys


---
`.env` File - Configuration Option*

```bash
# 1. Copy example file
cp env.example .env

# 2. Add settings you need
# Email (optional)
EMAIL_USER=smartwellnessapp@gmail.com
EMAIL_PASS=your-16-character-app-password

# AI (optional)
GROQ_API_KEY=your-groq-api-key          # Free

# OAuth (optional)
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
GITHUB_CLIENT_ID=your-github-client-id
GITHUB_CLIENT_SECRET=your-github-client-secret

# 3. Docker Compose automatically reads .env
./docker-compose-wrapper.sh up
```

**🔒 Security:**
- ✅ `.env` file is in [`.gitignore`](.gitignore) → **does not go to Git repository**
- ✅ Keys stay only locally on your machine
- ✅ Cloners cannot see your keys

---
Who Needs Configuration?

**NOT NEEDED (For Testers):**
- ✅ Use test users (email already verified)
- ✅ Basic features work without configuration

**NEEDED (For Developers):**
- 🤖 AI features → API key (Groq)
- 📧 Email verification → Gmail credentials
- 🔐 OAuth login → Google/GitHub OAuth credentials
- 🔒 Production → Strong JWT/Session secrets
---
</details>


<details>
<summary>Email Configuration info</summary>

---
What Docker Does Automatically

- ✅ **SMTP configuration**: Backend automatically uses Gmail SMTP when `EMAIL_USER` and `EMAIL_PASS` are provided
- ✅ **Email sending**: Backend sends emails automatically when settings are configured
- ✅ **Backend routing**: Email routes automatically active when credentials are provided

**Email works without configuration:**
- ❌ Does not send emails without Gmail credentials
- ✅ Test users are automatically verified (no need for email settings for testing)

---
What Developer Must Do (Once)

**Step 1: Gmail App Password**

1. **Enable 2-Factor Authentication:**
   - [Google Account](https://myaccount.google.com/) → Security
   - Enable 2-Step Verification

2. **Generate App Password:**
   - Google Account → Security → App passwords
   - Select "Mail" → Copy 16-character password

**Step 2: Configure Email**

Add to `.env` file:
```bash
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-16-character-app-password
```

**Step 3: Start Docker**

```bash
# Use wrapper script (recommended)
./docker-compose-wrapper.sh up

# OR directly docker compose
docker compose up --build
```

Backend automatically reads email settings and configures SMTP.

---
Email Features (For Users)

**Account Verification:**
- User registers → System sends verification email → User clicks link → Account activated

**Password Reset:**
- Login page → "Forgot Password?" → System sends reset email → User sets new password

**Email Templates:**
- Verification email (24h expiration)
- Password reset email (secure link)
- Password change confirmation
---
</details>


<details>
<summary>OAuth Login info (Google & GitHub)</summary>

---
What Docker Does Automatically

- ✅ **OAuth callback URL**: Automatically configured `https://localhost:5000/api/auth/google/callback` (or `http://localhost:5000/api/auth/google/callback` if using HTTP)
- ✅ **Backend routes**: OAuth routes automatically active when credentials are provided
- ✅ **Passport.js configuration**: Backend automatically configures OAuth strategies

**OAuth works without configuration:**
- ❌ OAuth buttons do not work without credentials
- ✅ Email/password login always works

---
What Developer Must Do (Once)

**Google OAuth Setup:**

1. **Google Cloud Console:**
   - Go to [Google Cloud Console](https://console.cloud.google.com/)
   - Create new project → Enable Google+ API

2. **OAuth Consent Screen:**
   - APIs & Services → OAuth consent screen
   - Choose "External" → Fill app info → Add your email to test users

3. **OAuth Credentials:**
   - APIs & Services → Credentials → Create OAuth 2.0 Client ID
   - Web application
   - **Authorized redirect URI**: `https://localhost:5000/api/auth/google/callback` (or `http://localhost:5000/api/auth/google/callback` if using HTTP)
   - Copy Client ID and Client Secret

4. **Configure in `.env` file:**
```bash
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
```

**GitHub OAuth Setup:**

1. **GitHub OAuth App:**
   - GitHub → Settings → Developer settings → OAuth Apps
   - New OAuth App
   - **Application name**: SmartWellness
   - **Homepage URL**: `https://localhost:3000` (or `http://localhost:3000` if using HTTP)
   - **Authorization callback URL**: `https://localhost:5000/api/auth/github/callback` (or `http://localhost:5000/api/auth/github/callback` if using HTTP)
     - ⚠️ **Important**: Use `localhost`, NOT your IP address (e.g., `192.168.x.x`)
     - `localhost` works on all machines, IP addresses are machine-specific
     - Each developer must create their own GitHub OAuth App with `localhost` callback URL
   - Copy Client ID and Client Secret

2. **Configure in `.env` file:**
```bash
GITHUB_CLIENT_ID=your-github-client-id
GITHUB_CLIENT_SECRET=your-github-client-secret
```

---
User Instructions

**OAuth Login:**
1. Click "Login with Google/GitHub"
2. Authorize in popup
3. Redirected back → Logged in

**OAuth Management:**
- Settings → Connected Accounts → Link/Unlink OAuth
- OAuth users can set password to enable unlinking

**Requirements:**
- Google: Verified email account
- GitHub: Public or verified email (make public in GitHub settings if needed)

**OAuth Account Linking:**
- OAuth accounts can be linked to existing email/password accounts
- **Email normalization**: Gmail address variations are handled automatically (e.g., `user.name@gmail.com` = `username@gmail.com`)
- **Search order**: System searches by OAuth ID first, then by email (with normalization)
- OAuth IDs are automatically linked when email matches existing account
- Users can unlink OAuth accounts in Settings → Security → Connected Accounts

**OAuth Cross-Device Support:**
- **OAuth ID is stored in user account, not browser/device** - works seamlessly across all devices/browsers
- If user links Google/GitHub on one device, they can log in from any device using the same OAuth account
- OAuth uses `prompt: 'select_account'` to show account selector but doesn't force re-consent if permission already granted
- This allows automatic login on different browsers/devices without asking for permission again

**OAuth Security:**
- OAuth does NOT create new users automatically - users must register first with email/password
- This ensures explicit consent for health data collection (GDPR compliance)
- Prevents spam registrations and ensures users understand what they're signing up for
---

</details>

---
</details>

<details>
<summary><strong>** User Flow **</strong></summary>

<details>
<summary><strong>Registration</strong></summary>

**How to register:**

1. Fill in the registration form:

   **Data Consent** (required checkbox - must agree to data usage terms)

3. Click "Register" button

- ✅ User account is created in the database
- ✅ Email verification token is generated
- ✅ Verification email is sent (if email is configured in `.env`)
- ✅ User is redirected to Dashboard

   **Note: Test users do not need email verification**

**Email verification:**

- **Email configuration is required for registration** - if email sending fails, the user account is deleted and registration is cancelled
- This prevents users from being stuck in an unverified state where they cannot log in
- If email is configured: User receives verification link in email
- Verification link expires after 24 hours
- After clicking verification link, user can log in normally

**Validation rules:**

- Email must be unique (not already registered)
- Password must be at least 8 characters (frontend validation)
- All fields are required
- Data consent checkbox must be checked

---
</details>

<details>
<summary><strong>Log in</strong></summary>

Test Users Credentials:
- `sarah.test@wellness.com` / `password123`
- `mike.test@wellness.com` / `password123`
- `emma.test@wellness.com` / `password123`

Forgot Password:
- Click "Forgot Password?" on login page
- Enter your email address
- Check your email for password reset link
- Click link to set new password
---
</details>
<details>
<summary><strong>Home</strong></summary>

**First Time View:**
- Welcome message
- Instructions to complete profile and start logging
- Quick access to Profile page

**Old User View:**
- Dashboard with quick view of latest data
- Quick actions (add daily log, view smart analysis)
- **Notifications**: Click the Bell icon with notification count in the welcome bar to view all notifications (hidden by default)
---
</details>

<details>
<summary><strong>Profile</strong></summary>

- Complete health profile with mandatory fields (Age, Gender, Height, Weight)
- Optional fields for enhanced AI accuracy (Activity Level, Fitness Goals, Health Restrictions, etc.)
- Auto-calculated age from date of birth from Settings page
- Update profile anytime to reflect changes in goals or restrictions
---
</details>

<details>
<summary><strong>Daily Logging</strong></summary>

```
Record daily data:

   MANDATORY FOR AI INSIGHTS:
   ✅ At least ONE field per day (any combination)
   
   📊 Weight
   💓 Blood pressure 
   ❤️ Heart rate
   😴 Sleep hours
   👟 Steps taken
   😊 Mood
   ⚡ Energy level
   
   🏃 Activity type
   ⏱️ Duration
   🔥 Intensity

   📖 Notes. Do not share personal data here - even this is not being send to AI.
   
3. Save entry
```

**View entry history:**
- View all past health metric entries
- Edit or delete previous entries
- Export health data in JSON/CSV format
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

**What you see based on your data:**

**No Profile:**
- Message: "Complete Your Health Profile First"
- Button: "Complete Profile" (redirects to Health Profile page)

**Profile Complete, No Logs:**
- Message: "Start Logging Your Health Data"
- Button: "Start Logging" (redirects to Health Metrics page)

**Ready for AI (Profile + Logs):**
- Full personalized AI analysis with 5 scrollable tabs:
  1. **Overview** - Health score and status analysis
  2. **Recommendations** - Priority-based actionable advice
  3. **Progress** - Progress evaluation and charts
  4. **Predictions** - 30-day health predictions
  5. **Risks** - Health risk assessment

**Data Quality Indicators:**
- **Reliability Percentage**: Shows analysis reliability based on log count and profile completeness
- **Data Quality**: Excellent (30+ logs), Good (15+ logs), Fair (5+ logs), Poor (<5 logs)
- More data = better accuracy and more reliable insights

</details>

<details>
<summary>Overview</summary>

**What's shown in Overview tab:**

1. **AI Health Score** (Wellness Score Gauge):
   - Overall wellness rating (0-100)
   - Visual circular gauge with color coding
   - Based on your health metrics and profile

2. **AI Health Analysis** (Status Analysis):
   - AI's interpretation of your current health status
   - Personalized assessment based on your data
   - Explains what your current metrics indicate

**AI Personalization:**
- Analysis is based on your profile (age, gender, goals, restrictions)
- Analyzes your daily log patterns (last 15 entries)
- Tailors assessment to your specific health goals
- Filters out recommendations that conflict with your restrictions

</details>

<details>
<summary>Recommendations</summary>

**What's shown in Recommendations tab:**

1. **"My Goal" Section** (if available):
   - Goal-specific recommendation unique to your primary goal (weight loss, muscle gain, or weight maintenance)
   - Not mentioned in general recommendations
   - Only displayed when user has a primary goal set
   - Styled with rose/teal color scheme

2. **AI Smart Recommendations** (3-5 recommendations):
   - Specific, actionable advice based on your health data
   - Each recommendation is categorized (Fitness Focus, Nutrition Boost, Sleep Optimization, etc.)
   - Priority badges: **High Priority**, **Medium Priority**, **Low Priority**
   - Goal context: Shows which goal each recommendation relates to (Primary/Secondary)

**Priority System:**
- **High Priority** (Red): Urgent recommendations requiring immediate attention
- **Medium Priority** (Yellow): Important but not urgent
- **Low Priority** (Teal): General improvements

**Smart Filtering:**
- Automatically filters out recommendations that conflict with your health restrictions
- Respects dietary restrictions (vegetarian, vegan, etc.)
- Considers health conditions and limitations

</details>

<details>
<summary>Progress</summary>

**What's shown in Progress tab:**

1. **Progress Evaluation**:
   - AI's assessment of how you're progressing toward your goals
   - Personalized evaluation based on your data patterns

2. **Progress Charts**:
   - Weight progress bar showing progress toward goal
   - For weight loss: Shows remaining weight to lose
   - For muscle gain: Shows remaining weight to gain
   - For weight maintenance: Shows current weight deviation from start weight
   - Activity trends, sleep patterns, and other metrics
   - Interactive charts with tabs (Trends, Activity, etc.)

3. **Milestone Progress**:
   - Visual progress indicators for goal achievement
   - Dynamic milestones based on goal type:
     - **Weight Loss**: Bronze (1/3 of goal), Silver (2/3 of goal), Gold (goal achieved)
     - **Muscle Gain**: Bronze (1/3 of goal), Silver (2/3 of goal), Gold (goal achieved)
     - **Weight Maintenance**: Bronze (1/3 of target days), Silver (2/3 of target days), Gold (target days achieved)

4. **Progress Comparison**:
   - Weekly progress summary (last 7 days)
   - Monthly progress summary (last 30 days)
   - Yearly progress summary (last 365 days)
   - Side-by-side comparison of different time periods

**Visual Features:**
- Progress bar with color-coded indicators
- Labels: "Start" and "Goal" (for weight loss/muscle gain), "Maintenance" (for weight maintenance)
- Color-coded progress indicators
- Responsive charts that resize on mobile devices

</details>

<details>
<summary>Predictions</summary>

**What's shown in Predictions tab:**

1. **30-Day Health Score Prediction**:
   - AI-powered prediction of your health score 30 days ahead
   - Trend indicator: Improving, Declining, or Stable
   - Confidence percentage based on data consistency and volume
   - Visual progress bar showing predicted score

2. **Weight Predictions**:
   - Weekly prediction (7 days)
   - Monthly prediction (30 days)
   - Yearly prediction (1 year)
   - Line chart visualization showing current → predictions
   - Prediction title adapts to goal type: "Weight Loss Predictions", "Weight Gain Predictions", or "Maintenance Predictions"

3. **Key Factors**:
   - Top factors influencing your predictions
   - Shows what's driving your health trends
   - Helps understand why predictions are improving/declining

**Data Requirements:**
- Requires at least 3-5 days of logged data for accurate predictions
- More historical data = higher confidence in predictions
- If insufficient data: Shows message "Not Enough Data for Predictions"

</details>

<details>
<summary>Risks</summary>

**What's shown in Risks tab (Health Risk Assessment):**

1. **Overall Risk Level**:
   - Visual indicator: **HIGH RISK**, **MEDIUM RISK**, or **LOW RISK**
   - Color-coded risk bar (Red = High, Yellow = Medium, Green = Low)
   - Percentage indicator showing risk level
   - Summary message explaining your current risk profile

2. **Identified Risks**:
   - Individual risk assessments with descriptions:
     - **Obesity Risk**: Based on BMI > 30
     - **Inactivity Risk**: Based on sedentary lifestyle
     - **Hypertension Risk**: Based on blood pressure readings
     - **Sleep Deprivation Risk**: Based on sleep hours < 6
     - **Underweight Risk**: Based on BMI < 18.5
   - Each risk shows:
     - Risk type and level (high/medium/low)
     - Description of the risk
     - Priority badge
     - Preventive recommendation

3. **Risk-Based Recommendations**:
   - Personalized recommendations to mitigate identified risks
   - Priority-based (High/Medium/Low)
   - Actionable steps to reduce health risks

**Risk Assessment Logic:**
- Analyzes current profile (BMI, activity level)
- Reviews recent health metrics (blood pressure, sleep, mood, energy)
- Identifies patterns that indicate health risks
- Provides evidence-based preventive strategies

</details>

---
</details>



<details>
<summary><strong>AI history</strong></summary>

- View past AI analyses in "AI History"
- Compare insights over time
- See how recommendations evolve
- Track your progress journey
- Filter by personalized vs. general insights
- View "Current Cache" tag for most recent matching insight
---
</details>
<details>
<summary><strong>Settings</strong></summary>

<details>
<summary>Auto calculating age</summary>

- Age is automatically calculated from date of birth if not explicitly set
- Date of birth remains encrypted and is never sent to AI
- Age (calculated value) is included in AI data for personalized recommendations

</details>

<details>
<summary>FA, reset password, OAuth</summary>

**Security Tab:**
- **2FA Enable/Disable**: Complete user control over 2FA
- **QR Code Setup**: Easy authenticator app integration
- **Manual Entry**: Accessibility option for 2FA setup
- **Secure Disable**: Password verification required to disable 2FA
- **Real-time Status**: Live 2FA status display (Enabled/Disabled)
- **Risk-Based 2FA**: 2FA is automatically required only when suspicious login activity is detected
  - New IP address (no successful login from this IP in last 30 days)
  - New device (different browser/device, no successful login with this device in last 30 days)
  - Multiple failed attempts (3+ failed login attempts in last 15 minutes on untrusted devices)
- **Trusted Device**: After successful 2FA login, the device is marked as trusted - subsequent logins from the same device/IP don't require 2FA
- **Password Change**: Change password with security logout (redirects to login page)

**Profile Tab:**
- **OAuth Account Linking**: Link/unlink Google/GitHub accounts
- **OAuth Management**: Unlink OAuth accounts (requires password if OAuth-only account)
- **Personal Details**: Update name, email, phone, date of birth

</details>

<details>
<summary>Privacy: share data, use personal data/general data</summary>

**Privacy Tab:**
- **Data Sharing Preferences**: Control what data is shared
- **Personalized Recommendations**: Toggle between personalized (uses your data) and general (no personal data) AI insights
- **Data Sharing Controls**: Manage data sharing preferences

</details>

<details>
<summary>Notifications: email, in app</summary>

**Notifications Tab:**

**Email Notifications:**
- **Email notifications**: Master switch for all email notifications
- **Weekly Reports**: Enable/disable weekly health reports (sent every Monday at 9:00 AM UTC)
- **Goal Reminders**: Enable/disable goal reminders (daily at 10:00 AM UTC if no metrics logged)
- **Health Tips**: Enable/disable health tips (daily at 11:00 AM UTC)
- All email notification types require "Email notifications" to be enabled

**In-App Notifications:**
- **"In-app notifications" checkbox**: Controls in-app notifications
  - When enabled: Backend sends in-app notifications via WebSocket
  - When disabled: No in-app notifications are sent (backend checks this setting before sending)
  - Notifications appear in Dashboard bell icon and are synchronized across all devices
  - All notifications are stored in database and synchronized across devices

**Important Notes:**
- **In-app notifications** are the primary notification method (shown in Dashboard bell icon)
- **Email notifications** are separate and work independently
- All notifications are stored in database and synchronized across devices

</details>

<details>
<summary>Export data, GDPR</summary>

**Data Tab:**
- **Health Data Export**: Export historical metrics in JSON/CSV format
- **Data Quality Indicators**: AI accuracy feedback based on data completeness
- **View Detailed Metrics History**: View and manage historical data
- **Delete Old Entries**: Remove old health metric entries
- **Account Deletion**: Delete account and all associated data (GDPR compliance)
- **Data Management**: Full control over your health data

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











## 📱 Mobile Setup for testing (Optional)
<details><summary> </summary>
<details>
<summary><strong>** Mobile Testing Architecture **</strong></summary>

```
┌─────────────────────────────────────────────────────────────┐
│                    MOBILE DEVICE                           │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                Mobile Browser                       │    │
│  │  (Chrome, Safari, Firefox, etc.)                   │    │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ HTTPS/WiFi
                              │
┌─────────────────────────────────────────────────────────────┐
│                 COMPUTER (Development)                      │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Wellness App Server                    │    │
│  │  (Frontend: 3000, Backend: 5000)                   │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```
---
</details>
<details>
<summary><strong>** Mobile Setup Instructions **</strong></summary>

Start the app via Docker.

Find Your Computer's IP Address**

```bash
# Linux/Mac (recommended)
hostname -I | awk '{print $1}'

# Alternative (Linux/Mac)
ip addr show | grep "inet " | grep -v "127.0.0.1" | grep -v "172\." | awk '{print $2}' | cut -d/ -f1 | head -1

# Mac alternative
ifconfig | grep "inet " | grep -v "127.0.0.1" | awk '{print $2}' | head -1

# Windows
ipconfig
# Look for "IPv4 Address" under your WiFi adapter
```

**Access from Your Phone**
1. Use **same WiFi network** as your computer
Example: `https://192.168.68.53:3000`

   **Accept the SSL certificate warning:**
   - Click "Advanced" or "Lisäasetukset"
   - Click "Proceed to site" or "Jatka sivustoon"
   - This is normal for self-signed certificates in development

**⚠️ If mobile shows "ERR_ADDRESS_UNREACHABLE" or connection works intermittently:**

**Common Causes of Intermittent Mobile Connection Issues:**

1. **WiFi Router AP Isolation (Client Isolation)**
   - Many routers enable this by default
   - Blocks devices on same WiFi from communicating
   - **Symptom**: Works sometimes, fails other times (depends on router state)

2. **IP Address Changes (DHCP)**
   - Router assigns new IP when device reconnects
   - **Symptom**: Worked yesterday, doesn't work today (IP changed)
   - **Solution**: Check IP again: `hostname -I` (Linux) or `ipconfig` (Windows)

3. **Windows Firewall (Windows/WSL only)**
   - Firewall rules may reset after Windows updates
   - **Symptom**: Works on Linux, doesn't work on Windows
   - **Solution**: Re-run port forwarding script: `.\scripts\wsl-port-forward.ps1`

4. **Docker Port Mapping Issues**
   - Ports may not be properly mapped after Docker restart
   - **Symptom**: Works after `docker-compose up`, stops after restart
   - **Solution**: Restart Docker: `docker-compose restart`

5. **Network Interface Changes**
   - Computer switches between WiFi/Ethernet
   - Different network interfaces have different IPs
   - **Symptom**: Works on WiFi, doesn't work on Ethernet (or vice versa)
   - **Solution**: Use correct IP for current network interface

6. **Browser Cache/SSL Certificate Issues**
   - Browser cached old certificate or connection
   - **Symptom**: Works in incognito, doesn't work in normal browser
   - **Solution**: Clear browser cache or use incognito mode

7. **Router/Network Restart**
   - Router assigns new IPs after restart
   - **Symptom**: Worked before router restart, doesn't work after
   - **Solution**: Check IP again and update if needed

**Diagnostic Steps:**

```bash
# 1. Check current IP address
hostname -I | awk '{print $1}'  # Linux
ipconfig  # Windows (look for IPv4 Address)

# 2. Test if mobile can reach computer
# From mobile, try: ping [COMPUTER_IP]
# If no response → AP Isolation or firewall blocking

# 3. Test if ports are accessible
# From mobile browser, try: https://[COMPUTER_IP]:3000
# If connection refused → firewall or Docker port mapping issue

# 4. Check Docker containers are running
docker-compose ps
# All containers should show "Up"

# 5. Check Docker port mapping
docker-compose ps | grep -E "3000|5000|5001"
# Should show port mappings
```

**Quick Fixes (Try in Order):**

1. **Check IP hasn't changed** (most common)
   ```bash
   hostname -I | awk '{print $1}'  # Linux
   # Update mobile browser URL with new IP if changed
   ```

2. **Restart Docker containers**
   ```bash
   docker-compose restart
   ```

3. **Re-run Windows Firewall script** (Windows only)
   ```powershell
   .\scripts\wsl-port-forward.ps1
   ```

4. **Clear browser cache** (mobile)
   - Settings → Clear browsing data → Cached images and files

5. **Use Ngrok** (bypasses all network issues)
   ```bash
   ngrok http https://localhost:3000
   # Use ngrok URL in mobile browser
   ```

**Test if AP Isolation is enabled:**
```bash
# From your computer, ping your mobile's IP
ping -c 3 [MOBILE_IP_ADDRESS]

# If 100% packet loss → AP Isolation is blocking traffic
```

**Solutions:**

| Solution | Difficulty | Description |
|----------|------------|-------------|
| **1. Use Ngrok** | Easy ✅ | Tunnels through internet, bypasses AP Isolation and all network issues |
| **2. Disable AP Isolation** | Medium | Router settings → Wireless → AP Isolation → Disable |
| **3. Use phone hotspot** | Medium | Connect computer to phone's hotspot |
| **4. Static IP (Router)** | Advanced | Set static IP for computer in router settings |

**Linux vs Windows:**

- **Linux**: Usually works without extra steps (Docker ports directly accessible)
- **Windows/WSL**: May need port forwarding script (`wsl-port-forward.ps1`)
- **Both**: Can have AP Isolation issues (router-dependent)

---
</details>

<details>
<summary><strong>** Ngrok **</strong></summary>

Ngrok tunnel enables application use without the same WiFi network. This is useful when:
- Mobile and computer are not on the same WiFi network
- You want to test remotely (from different network)
- Router AP Isolation prevents device-to-device communication

**Step 1: Install Ngrok**

```bash
# Linux (Ubuntu/Debian)
wget https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-linux-amd64.tgz
tar -xzf ngrok-v3-stable-linux-amd64.tgz
sudo mv ngrok /usr/local/bin/

# Mac
brew install ngrok/ngrok/ngrok

# Windows
# Download: https://ngrok.com/download
```

**Step 2: Register with Ngrok (Free)**

1. Go to: https://ngrok.com/signup
2. Register (free account)
3. Copy authtoken from dashboard
4. Set token:
   ```bash
   ngrok config add-authtoken YOUR_AUTH_TOKEN
   ```

**Step 3: Start Ngrok Tunnel**

```bash
# Start ngrok for frontend
ngrok http https://localhost:3000
```

Ngrok gives you an address, e.g.:
```
Forwarding: https://cbf861870e10.ngrok-free.app -> https://localhost:3000
```

**Step 4: Set Ngrok Address in .env File**

Copy the ngrok adresses and set in `.env` file:

```bash
# IP address works on both desktop and mobile (localhost redirects work)
# After changing IP, regenerate SSL certificates (see README)
# FRONTEND_URL=https://192.168.68.53:3000
# CLIENT_URL=https://192.168.68.53:3000

# If using Ngrok, comment out the adresses above and use these kind of adresses:
CLIENT_URL=https://cbf861870e10.ngrok-free.app
FRONTEND_URL=https://cbf861870e10.ngrok-free.app
```
**NOTE:** Ngrok address changes every time ngrok is restarted (on free plan). Update `.env` whenever ngrok address changes.

**Step 5: Restart Backend**

```bash
docker-compose restart backend
```

**Step 6: Open on Mobile**

1. Open in mobile browser: `https://cbf861870e10.ngrok-free.app`
2. Accept certificates (if required)
3. Application should now work!

---
</details>




<details>
<summary><strong>** Mobile Features **</strong></summary>

**Implemented Features:**

- **Responsive Design**: 
  - Optimized for mobile screens using Tailwind CSS responsive breakpoints
  - Adaptive layouts (stack on mobile, side-by-side on desktop)
  - Charts and visualizations resize without data loss on mobile devices

- **Touch-Friendly**: 
  - Large buttons and touch targets (minimum 44x44px)
  - Intuitive navigation with mobile-optimized menu
  - Swipe-friendly interfaces

- **Offline Support**: 
  - Service Worker registered for offline functionality
  - Online/Offline status indicator in Dashboard
  - Basic functionality available without internet connection

- **Progressive Web App (PWA)**: 
  - `manifest.json` configured for app installation
  - Can be installed as native app on iOS and Android
  - Standalone display mode

- **Cross-Platform**: 
  - Works on iOS (Safari, Chrome)
  - Works on Android (Chrome, Firefox)
  - Works on desktop (Chrome, Firefox, Safari, Edge)

**Note:** PWA installation and offline features require HTTPS (which is enabled by default in this app).




</details>


---
</details>







## 🏗️ App Architecture & Data Flow
<details><summary> </summary>
<details>
<summary><strong>** System Architecture with Data Flow **</strong></summary>

```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                            FRONTEND (React.js)                                      │
├─────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                     │
│  📱 PAGES (User Interface)                                                         │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐            │
│  │   AUTH       │ │  DASHBOARD   │ │ AI INSIGHTS  │ │  SETTINGS    │            │
│  │ Login/Reg    │ │ Health View  │ │ Smart Analysis│ │ Profile/Data │            │
│  │ OAuth/2FA    │ │ Metrics      │ │ History      │ │ Security     │            │
│  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘            │
│         │                │                │                │                       │
│         └────────────────┴────────────────┴────────────────┘                       │
│                            ↓                                                       │
│  🔧 COMPONENTS + HOOKS + CONTEXTS                                                  │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐            │
│  │ AI/Health    │ │ useAIInsights│ │ AuthContext  │ │ API Utils    │            │
│  │ Components   │ │ useHealth    │ │ ThemeContext │ │ Realtime     │            │
│  │ Common/Forms │ │ useRealtime  │ │ State Mgmt   │ │ Helpers      │            │
│  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘            │
│                                                                                     │
└─────────────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │ HTTP/HTTPS + WebSocket
                    ┌───────────────┼───────────────┐
                    │               │               │
                    ↓               ↓               ↓
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                        BACKEND (Node.js + Express)                                 │
├─────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                     │
│  🛡️ MIDDLEWARE                                                                     │
│  ┌──────────────┐  Auth → Security → Rate Limit → CORS                            │
│  └──────────────┘                                                                  │
│         │                                                                           │
│         ↓                                                                           │
│  🛣️ ROUTES (Modular Structure)                                                    │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐            │
│  │ /api/auth/   │ │ /api/health  │ │  /api/ai/     │ │ /api/predict │            │
│  │ (auth/index) │ │ health.js    │ │ (ai/index)   │ │ predictive.js│            │
│  │ - authBasic  │ │              │ │ - aiInsights │ │              │            │
│  │ - authOAuth  │ │              │ │ - aiChat*    │ │              │            │
│  │ - auth2FA    │ │              │ │ - aiNutrition*│              │            │
│  │ - authProfile│ │              │ │ - aiValidation│              │            │
│  │              │ │              │ │              │ │              │            │
│  │ * = placeholder│              │ │ * = placeholder│              │            │
│  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘            │
│         │                │                │                │                       │
│         │                │                │                │                       │
│         ↓                ↓                ↓                ↓                       │
│  📦 MODELS            💾 DATABASE (PostgreSQL)                                    │
│  ┌──────────────┐ ┌──────────────────────────────────────────────────────┐      │
│  │ User         │ │  USERS  │ HEALTH_PROFILES │ HEALTH_METRICS │ AI... │      │
│  │ HealthProfile│ │  Auth   │ Demographics    │ Daily Logs     │ Cached│      │
│  │ HealthMetrics│ │  2FA    │ Goals/Re        │ Activities     │ Hist. │      │
│  │ AIInsights   │ │ OAuth   │ Restrictions    │ Progress       │ Meta  │      │
│  └──────────────┘ └──────────────────────────────────────────────────────┘      │
│                                                                                     │
└─────────────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │
                    ┌───────────────┼───────────────┐
                    │               │               │
                    ↓               ↓               ↓
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                    AI PROCESSING PIPELINE (Backend Utils)                           │
├─────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                     │
│  1️⃣ Data Preparation (aiDataPreparation.js)                                       │
│     → Removes PII, normalizes units, structures data                               │
│                                                                                     │
│  2️⃣ AI Prompting (aiPrompting.js)                                                 │
│     → Goal-specific prompts → Groq API                                           │
│                                                                                     │
│  3️⃣ Response Validation (responseValidation.js)                                   │
│     → Filters restrictions → Validates quality → Goal references                  │
│                                                                                     │
│  4️⃣ Caching & Storage                                                              │
│     → Stores in AIInsights model → Returns to frontend                             │
│                                                                                     │
└─────────────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ↓
                    ┌───────────────────────────────┐
                    │   PERSONALIZED AI OUTPUT      │
                    │   (Back to Frontend via API)   │
                    └───────────────────────────────┘
```
---
</details>

<details>
<summary><strong>** Data Flow Explained **</strong></summary>


**1. User Registration & Authentication**
```
User → Frontend (Register.js) → Backend (/api/auth/register) 
→ Database (Users table) → Email Verification → Profile Creation
```

**2. Health Data Entry**
```
User → Frontend (HealthMetrics.js) → Backend (/api/health) 
→ Database (HealthMetrics table) → BMI Calculation → Wellness Score Update
```

**3. AI Insights Generation**
```
User → Frontend (AIInsights.js) → Check localStorage cache first
→ If cache exists: Use immediately (no API call)
→ If no cache: Backend (/api/ai/insights)
  → Check database cache (if cachedOnly=true or no forceRefresh)
  → If no cache: Data Preparation (PII removal, anonymization, last 15 entries)
  → AI Prompting (Groq API - Llama-3.1-8b-instant)
  → Response Validation (restriction filtering, quality check, goal references)
  → Database (AIInsights table) → Store in localStorage → Frontend Display
```

**4. Real-time Updates**
```
Backend → WebSocket (Socket.io) → Frontend (useRealtime hook)
→ Live health score updates → Milestone notifications → UI refresh
```

**5. Progress Tracking**
```
Database (HealthMetrics) → Backend (/api/health) 
→ Trend Analysis → Goal Monitoring → Recommendation Updates → Frontend Dashboard
```
---
</details>
<details>
<summary><strong>** Architecture Overview **</strong></summary>

**Frontend Architecture:**
- **Modular Component Structure**: 
  - **Pages**: Route components organized by feature (auth/, dashboard/, ai/, health/, settings/)
  - **Components**: Reusable UI components (ai/, health/, common/, layout/, notifications/)
  - **Hooks**: Custom hooks for data management (useAIInsights, useHealthMetrics, useRealtime, useProfile, useSecurity)
  - **Contexts**: Global state management (AuthContext, ThemeContext)
  - **Utils**: Helper functions (pushNotifications, textFormatter)

**Backend Architecture:**
- **Modular Route Structure**:
  - **auth/**: Modular auth routes (authBasic, authOAuth, auth2FA, authProfile) → `/api/auth/*`
  - **ai/**: Modular AI routes (aiInsights, aiChat*, aiNutrition*, aiValidation) → `/api/ai/*`
  - **health.js**: Health data routes → `/api/health/*`
  - **predictive.js**: Predictive analytics → `/api/predictive/*`
  - **notifications.js**: Notification history → `/api/notifications/*`
- **Utils**: Helper functions (realtime.js, scheduler.js, predictiveAnalytics.js, email.js, jwt.js)
- **Models**: Database models (User, HealthProfile, HealthMetrics, AIInsights, NotificationHistory, Conversations*)
- **Middleware**: Authentication and security (auth.js)

* = Placeholder for future features

**Benefits:**
- **Enhanced Maintainability**: Clear separation of concerns, reusable logic, centralized state
- **Performance**: Component-level caching, efficient re-rendering, optimized bundle splitting
- **Developer Experience**: Logical file organization, clear hierarchy, easy debugging
- **Scalability**: Modular structure supports easy feature additions

</details>


</details>

---









## ❓ Things explained
<details><summary> </summary>

<details>
<summary><strong>** Development Setup: Proxy, CORS, SSL Certificates**</strong></summary>

<details>
<summary><strong>Why setupProxy.js? (Development Only)</strong></summary>

**What is it?**
- `setupProxy.js` is a React Dev Server configuration file
- It proxies API requests from frontend (port 3000) to backend (port 5000)
- **Only used in development** - React Dev Server uses it automatically
- **Not used in production** - Built React app doesn't use Dev Server

**Why is it needed?**
1. **CORS Prevention**: Without proxy, browser blocks API calls (different ports = different origins)
2. **Relative URLs**: Frontend can use `/api/*` instead of `https://localhost:5000/api/*`
3. **Easier Development**: No need to configure CORS for every endpoint
4. **Docker Compatibility**: Works seamlessly in Docker network

**How it works:**
```
Frontend (localhost:3000) → /api/health → Proxy → Backend (localhost:5000/api/health)
```

**Files:**
- `frontend/src/setupProxy.js` - Main proxy configuration
- `frontend/craco.config.js` - CRACO configuration (also handles proxy)

---
</details>

<details>
<summary><strong>What is CORS? (Cross-Origin Resource Sharing)</strong></summary>

**What is it?**
- Browser security mechanism that blocks JavaScript from making requests to different origins
- **Origin** = protocol + domain + port (e.g., `https://localhost:3000` vs `https://localhost:5000`)

**Why is it needed?**
- Frontend runs on `localhost:3000` (React Dev Server)
- Backend runs on `localhost:5000` (Express server)
- Different ports = different origins → browser blocks requests

**How it's configured:**
- Backend sets `Access-Control-Allow-Origin` header
- Allows: localhost, IP addresses (192.168.x.x), Ngrok domains
- `credentials: true` → allows cookies/tokens to be sent

**Allowed Origins (Development):**
- `http://localhost:3000`
- `https://localhost:3000`
- `https://192.168.x.x:3000` (IP addresses)
- `https://xxxx.ngrok-free.app` (Ngrok domains)

**Production:**
- Only specific domain allowed (e.g., `https://wellness-app.com`)
- Stricter CORS policy for security

---
</details>

<details>
<summary><strong>Why Self-Signed SSL Certificates?</strong></summary>

**What are they?**
- SSL certificates that are not signed by a trusted Certificate Authority (CA)
- Created locally using `openssl` command
- **Not trusted by browsers** → shows security warning

**Why use them in development?**
1. **No Domain Required**: Let's Encrypt requires a real domain name
2. **IP Addresses**: Cannot get Let's Encrypt certificates for IP addresses (192.168.x.x)
3. **Localhost**: Cannot get Let's Encrypt certificates for localhost
4. **Quick Setup**: Generated automatically by setup script
5. **Free**: No cost, works immediately

**How they're generated:**
```bash
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes
```

**Browser Warning:**
- Shows "Your connection is not private" warning
- Click "Advanced" → "Proceed to site" (development only)
- **This is normal** - expected behavior with self-signed certificates

**Production:**
- Use Let's Encrypt (free, trusted by browsers)
- Requires real domain name (e.g., `wellness-app.com`)
- No browser warnings

---
</details>

<details>
<summary><strong>Why NODE_TLS_REJECT_UNAUTHORIZED=0?</strong></summary>

**What is it?**
- Node.js environment variable that disables SSL certificate verification
- **Default**: Node.js rejects self-signed certificates (security feature)
- **With this flag**: Node.js accepts self-signed certificates

**Why is it needed?**
- Frontend (React Dev Server) makes HTTPS requests to backend
- Backend uses self-signed certificates
- Without this flag, Node.js rejects the connection → proxy fails

**Security Warning:**
- ⚠️ **Only for development** - Never use in production
- ⚠️ **Disables certificate validation** - Accepts any certificate (even invalid ones)
- ⚠️ **Security risk** - Could allow man-in-the-middle attacks

**Where it's set:**
- `docker-compose.yml` (frontend service): `NODE_TLS_REJECT_UNAUTHORIZED=0`
- Only affects frontend → backend communication (Docker network)
- Browser → frontend still validates certificates (browser security)

**Production:**
- Remove this flag
- Use proper SSL certificates (Let's Encrypt)
- Node.js will validate certificates correctly

---
</details>

<details>
<summary><strong>Why Are SSL Keys Shared in Repository?</strong></summary>

**What are they?**
- `backend/ssl/key.pem` - Private key
- `backend/ssl/cert.pem` - SSL certificate
- Both files are committed to Git repository

**Why share them?**
1. **Quick Setup**: Cloners don't need to generate their own certificates
2. **One Command**: `docker-compose up` → everything works immediately
3. **No Manual Steps**: No need to run `openssl` commands
4. **Consistent Testing**: All testers use same certificates

**Is it safe?**
- ✅ **Yes, for development** - Self-signed certificates are not secret
- ✅ **No security risk** - Anyone can create identical certificates
- ✅ **IP-specific** - Certificates are tied to specific IP addresses
- ⚠️ **Not for production** - Production uses Let's Encrypt (not in repo)

**What if IP changes?**
- Regenerate certificates: `./scripts/generate-ssl-certificates.sh`
- Or use different IP in certificate generation

**Production:**
- Certificates are NOT in repository
- Generated on server using Let's Encrypt
- Stored securely on server (not in Git)

---
</details>

<details>
<summary><strong>Why Socket.io Uses Port 5001 (HTTP) Instead of Port 5000 (HTTPS)?</strong></summary>

**Current Setup:**
- **Port 5000**: HTTPS server (for API calls) - secure, encrypted
- **Port 5001**: HTTP server (for Socket.io WebSocket) - development only

**Why two ports?**
1. **Self-Signed Certificate Issues**: 
   - Firefox blocks WSS (WebSocket Secure) connections with self-signed certificates
   - Chrome/Safari show warnings, but may still work
   - HTTP WebSocket (WS) works immediately without certificate issues

2. **Development Convenience**:
   - HTTP WebSocket works reliably across all browsers
   - No certificate warnings or connection failures
   - Faster development iteration

3. **Production Ready**:
   - In production with proper SSL certificates (Let's Encrypt), Socket.io works fine on HTTPS
   - Can use single port (5000) for both API and WebSocket

**Technical Details:**
- Socket.io automatically converts `https://` → `wss://` and `http://` → `ws://`
- Frontend detects connection type and uses appropriate port
- Backend creates separate HTTP server only in development mode

**Future Improvement:**
- Can be changed to use HTTPS (port 5000) for Socket.io
- Requires testing with self-signed certificates in all browsers
- Production will use HTTPS anyway (proper certificates)

---
</details>

<details>
<summary><strong>What Happens When You Run `docker-compose up`?</strong></summary>

**Complete Startup Flow:**

1. **PostgreSQL Database Starts**
   - Container: `wellness-postgres`
   - Port: `5436:5432` (host:container)
   - Database: `wellness_app`
   - Health check: Waits for database to be ready

2. **Backend Server Starts**
   - Container: `wellness-backend`
   - Waits for PostgreSQL to be healthy
   - Loads environment variables from `.env`
   - Connects to database
   - Syncs Sequelize models (creates tables if needed)
   - **HTTPS Server**: Starts on port 5000 (if SSL certificates found)
   - **HTTP Server**: Starts on port 5001 (for Socket.io, development only)
   - Initializes Socket.io on HTTP server
   - Creates test users (if development mode)
   - Logs: `🚀 Wellness App Server running on HTTPS port 5000`

3. **Frontend Server Starts**
   - Container: `wellness-frontend`
   - Waits for backend to be ready
   - Loads environment variables
   - **React Dev Server**: Starts on port 3000
   - **HTTPS Enabled**: Uses SSL certificates from `backend/ssl/`
   - **Proxy Configured**: `setupProxy.js` proxies `/api/*` to backend
   - **CORS Configured**: Allows localhost, IP addresses, Ngrok
   - Logs: `✅ HTTPS configured with custom SSL certificates`

4. **Network Configuration**
   - All containers on `wellness-network` (Docker bridge network)
   - Frontend → Backend: `https://backend:5000` (Docker service name)
   - Frontend → Backend Socket.io: `http://backend:5001` (HTTP for WebSocket)
   - Mobile → Frontend: `https://192.168.x.x:3000` (host IP)

5. **Ready to Use**
   - **Desktop**: Open `https://localhost:3000` (accept certificate warning)
   - **Mobile**: Open `https://192.168.x.x:3000` (accept certificate warning)
   - **Ngrok**: Open `https://xxxx.ngrok-free.app` (if configured)

**All Features Work:**
- ✅ API calls (HTTPS port 5000)
- ✅ WebSocket connections (HTTP port 5001)
- ✅ OAuth login (Google/GitHub)
- ✅ Email verification
- ✅ Real-time notifications
- ✅ Health score updates

**One Command, Everything Works:**
```bash
docker-compose up
```

No manual configuration needed - everything is automated!


</details>

<details>
<summary><strong>What is JWT? (JSON Web Token)</strong></summary>

**What is it?**
- JWT (JSON Web Token) is a compact, URL-safe token format used for authentication
- Contains encoded information about the user (user ID, expiration time, etc.)
- Signed with a secret key to prevent tampering
- Stateless: Server doesn't need to store session data

**Token Structure:**
```
Header.Payload.Signature
```
- **Header**: Token type and signing algorithm (e.g., HS256)
- **Payload**: User data (user ID, expiration time, issued at)
- **Signature**: Cryptographically signed to verify authenticity

**How it works in this app:**

1. **Login Process:**
   ```
   User logs in → Backend validates credentials → Generates JWT tokens
   → Returns access token (15 min) + refresh token (7 days) → Frontend stores tokens
   ```

2. **Token Types:**
   - **Access Token**: Short-lived (15 minutes) for API authentication
     - Used in `Authorization: Bearer <token>` header for all API requests
     - Expires quickly for security (reduces risk if stolen)
   - **Refresh Token**: Long-lived (7 days) for token renewal
     - Used to get new access tokens without re-login
     - Stored securely in localStorage (frontend)

3. **Token Usage:**
   ```
   Frontend → API Request → Authorization: Bearer <access_token>
   → Backend verifies token → Extracts user ID → Processes request
   ```

4. **Token Refresh:**
   ```
   Access token expires → Frontend uses refresh token
   → Backend validates refresh token → Issues new access token
   → User stays logged in without re-authentication
   ```

5. **Security Features:**
   - **Signed with secret**: Only server can create valid tokens
   - **Expiration**: Tokens expire automatically (access: 15 min, refresh: 7 days)
   - **Stateless**: No server-side session storage needed
   - **Tamper-proof**: Signature prevents token modification

**Code Locations:**
- **Token Generation**: `backend/utils/jwt.js` (generateToken, generateRefreshToken)
- **Token Verification**: `backend/middleware/auth.js` (authenticateToken)
- **Token Storage**: `frontend/src/contexts/AuthContext.js` (localStorage)

**Environment Variables:**
- `JWT_SECRET`: Secret key for signing tokens (must be strong in production)
- `JWT_EXPIRES_IN`: Access token expiration (default: 15m)
- `JWT_REFRESH_EXPIRES_IN`: Refresh token expiration (default: 7d)

**Why JWT?**
- **Stateless**: Server doesn't need to store session data
- **Scalable**: Works across multiple servers without shared session storage
- **Secure**: Cryptographically signed, tamper-proof
- **Standard**: Industry-standard authentication method
- **Mobile-friendly**: Works well with mobile apps and SPAs

**Security Considerations:**
- ⚠️ **JWT_SECRET must be strong** in production (not default values)
- ⚠️ **Tokens stored in localStorage** (vulnerable to XSS attacks)
- ✅ **Short access token duration** reduces risk if stolen
- ✅ **Refresh token rotation** can be implemented for additional security
- ✅ **HTTPS required** in production to protect tokens in transit

---

</details>

---

</details>




<details>
<summary><strong>** WebSocket Connections & Security info**</strong></summary>

<details>
<summary><strong>Understanding WS vs WSS (WebSocket vs WebSocket Secure)</strong></summary>

**WebSocket Protocol Types:**
- **WS** (`ws://`): Unencrypted WebSocket connection (used with HTTP)
- **WSS** (`wss://`): Encrypted WebSocket connection (used with HTTPS)

**Critical Security Rule:**
- ✅ **HTTPS pages MUST use WSS** - Browsers block WS connections from HTTPS pages (Mixed Content error)
- ✅ **HTTP pages can use WS** - No encryption, but works for development
- ✅ **Socket.io automatically converts** `https://` → `wss://` and `http://` → `ws://`

**Backend Architecture:**
- **Port 5000**: HTTPS server (for API calls) - secure, encrypted
- **Port 5001**: HTTP server (for Socket.io WebSocket) - development only
- **Why two ports?** Self-signed SSL certificates cause WebSocket connection issues in some browsers (especially Firefox), so HTTP port 5001 is used for Socket.io in development. This ensures reliable WebSocket connections without certificate warnings. In production with proper SSL certificates (Let's Encrypt), Socket.io can use HTTPS (port 5000) on a single port.

**WebSocket Transport Strategy (Automatic Selection)**

The application **automatically selects** the best transport strategy based on your connection type:

| Connection Type | Transport Strategy | Protocol | Reason |
|----------------|-------------------|----------|--------|
| **Ngrok** | `polling` only | HTTPS → WSS (via polling) | Ngrok HTTP tunnel doesn't support WebSocket upgrade |
| **IP + HTTPS** (e.g., `192.168.x.x:3000`) | `polling` → `websocket` | HTTPS → WSS | Firefox blocks WSS with self-signed certificates, so starts with polling |
| **localhost + HTTPS** | `websocket` → `polling` | HTTPS → WSS | Full WebSocket support (browser trusts localhost more) |
| **HTTP** | `websocket` → `polling` | HTTP → WS | Full WebSocket support (no certificate issues) |

**How Transport Selection Works:**
1. **Connection Detection**: App detects if you're using ngrok, IP address, or localhost
2. **Protocol Detection**: App detects if frontend uses HTTPS or HTTP
3. **Automatic Selection**: App chooses the best transport strategy automatically
4. **Upgrade Attempt**: If WebSocket fails, automatically falls back to polling

---
</details>

<details>
<summary><strong>WebSocket via Ngrok</strong></summary>

**Limitation:** Ngrok HTTP tunnel does NOT support WebSocket upgrade protocol.

**Current Behavior:**
- Socket.io automatically uses **polling mode** (HTTP long-polling)
- Works reliably, but slower than native WebSocket
- All real-time features work (notifications, health updates, milestones)

**Alternative (Advanced):**
If you need faster WebSocket with ngrok (not free):
1. Start ngrok TCP tunnel: `ngrok tcp 5000`
2. Set in `.env`: `REACT_APP_SOCKET_URL=tcp://0.tcp.ngrok.io:12345`
3. Restart frontend: `docker-compose restart frontend`

---
</details>

<details>
<summary><strong>Multi-Device Notification Support</strong></summary>

**How It Works:**
- Same user logged in on multiple devices/tabs receives notifications on **ALL devices**
- Backend uses `Map<userId, Set<socket>>` to track all user connections
- Each device/tab gets its own WebSocket connection
- Notifications include unique IDs for deduplication (prevents duplicates on same device)

**Example:**
- User logs in on: Desktop Chrome, Mobile Safari, Tablet Firefox
- All three devices receive real-time health score updates simultaneously
- No duplicate notifications on the same device

---
</details>

<details>
<summary><strong>Security Architecture</strong></summary>

**1. Frontend → Backend (Docker Network):**
- ✅ **HTTPS (Port 5000)**: All API calls encrypted
- ✅ **HTTP (Port 5001)**: Socket.io WebSocket (development only)
- ✅ **Self-signed certificates**: Work fine between Docker containers
- ✅ **Data encrypted in transit**: Passwords, health data, tokens protected

**2. Mobile/Desktop → Frontend:**
- ✅ **HTTPS (Port 3000)**: All frontend traffic encrypted
- ⚠️ **Self-signed certificates**: Show security warning in browsers
- ✅ **Accept warning**: Click "Advanced" → "Proceed to site" (development only)
- ✅ **This is normal**: Self-signed certificates are expected in development

**3. WebSocket Security:**
- ✅ **WSS (with HTTPS)**: Encrypted WebSocket connection
- ✅ **JWT Authentication**: All WebSocket connections require valid JWT token
- ✅ **CORS Protection**: Only allowed origins can connect
- ✅ **Origin Validation**: Backend validates connection origin

**4. Why HTTPS Everywhere?**
- ✅ **Encryption**: All data encrypted in transit (passwords, health data, tokens, WebSocket messages)
- ✅ **Best Practice**: Even in development, use HTTPS to catch issues early
- ✅ **Production-Ready**: Same setup as production (just different certificates)
- ✅ **Security Compliance**: Meets security standards for health data

**5. Development vs Production:**

**Development (Current Setup):**
- ✅ **Self-signed certificates** (created automatically by setup script)
  - **Why self-signed?** Let's Encrypt only works with domain names, not IP addresses
  - **IP addresses** (192.168.x.x) cannot get Let's Encrypt certificates
  - **Each cloner** gets their own certificates automatically (different IP addresses)
  - **No manual setup needed** - setup script handles everything
  - Valid for 365 days, IP-specific (must regenerate if IP changes)
  - Show browser warnings (normal for development)

**Production (When Deployed):**
- ✅ **Let's Encrypt** (free SSL certificates from trusted CA)
  - **Requires**: A real domain name (e.g., `wellness-app.com`)
  - **Cannot use**: IP addresses (Let's Encrypt doesn't support IP-only certificates)
  - **Automatic renewal**: Certbot can auto-renew certificates
  - **No cost**: Completely free and widely used
  - **No browser warnings**: Trusted by all browsers
- **Alternative**: Commercial certificates (not required, Let's Encrypt is sufficient)

**Why Each Cloner Needs Their Own Certificates:**
- Each developer has a **different IP address** (192.168.x.x varies by network)
- SSL certificates are **IP-specific** (or domain-specific)
- **Cannot share certificates** between different IP addresses
- **Setup script automatically creates** certificates for each cloner's IP
- **No manual work needed** - just run `./scripts/setup-env.sh`

**Same Code**: No code changes needed between dev and production (just swap certificates)


</details>

</details>



</details>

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
- **Build**: Create React App
---
</details>

<details>
<summary><strong>** Backend **</strong></summary>

- **Runtime**: Node.js 18+ + Express.js
- **Database**: PostgreSQL 13+ + Sequelize ORM
- **Authentication**: JWT + Passport.js (Local, OAuth Google/GitHub) + 2FA (TOTP)
- **Security**: Helmet + Rate Limiting + bcrypt
- **Email**: Nodemailer
- **AI**: Groq Llama-3.1-8b-instant (primary, fast, free)
- **Real-time**: Socket.io
- **Validation**: Express Validator
---
</details>

<details>
<summary><strong>** Database & Data **</strong></summary>

- PostgreSQL 13+ with Sequelize ORM
- Custom SQL migrations
- UUID, JSON, Timestamps
---
</details>

<details>
<summary><strong>** AI & Analytics **</strong></summary>

- **Models**: Groq Llama-3.1-8b-instant (primary, fast, free)
- **Features**: Health insights, predictive analytics, risk assessment, response validation
---
</details>
<details>
<summary><strong>** Development & Testing **</strong></summary>

- **Tools**: npm, Git, ESLint
- **Database GUI**: DBeaver
- **API Testing**: Postman
- **Testing**: React Testing Library, Jest, Postman collections
- **Infrastructure**: Docker, localhost development (ports: 3000, 5000, 5432)


</details>

</details>

---












## 🧪 Postman Testing for Endpoints (Optional)
<details><summary> </summary>
<details>
<summary><strong>** Postman Installation **</strong></summary>

```bash
cd ~/Downloads
flatpak install flathub com.getpostman.Postman
flatpak run com.getpostman.Postman
```
</details>
<details>
<summary><strong>** Postman Quick Start **</strong></summary>

**New request → POST → URL:** `https://localhost:5000/api/auth/login` (tai `http://localhost:5000/api/auth/login` jos käytät HTTP:ää)

**Headers:**
```
Content-Type: application/json
```

**Body → raw → JSON:**
```json
{
  "email": "you@example.com",
  "password": "your_password"
}
```

**Send → 200 OK expected.** Response should include `accessToken` (and possibly user).

**Tallenna token ympäristömuuttujaksi:**
- Tests -välilehti:
```javascript
let data = pm.response.json();
pm.environment.set("accessToken", data.accessToken);
```

**Käytä seuraavissa pyynnöissä:**
- Headers: `Authorization: Bearer {{accessToken}}`

</details>
<details>
<summary><strong>** API Testing with Postman **</strong></summary>

**Authentication Flow:**
1. **Register**: `POST /api/auth/register`
2. **Verify Email**: Check email and click verification link
3. **Login**: `POST /api/auth/login`
4. **Get Token**: Copy JWT token from response
5. **Use Token**: Add `Authorization: Bearer <token>` to headers

**Health Data Flow:**
1. **Create Profile**: `POST /api/health/profile`
2. **Add Metrics**: `POST /api/health/metrics`
3. **Get Insights**: `GET /api/ai/insights`
4. **View History**: `GET /api/ai/insights/history`
</details>
<details>
<summary><strong>** Postman Collection Setup **</strong></summary>

1. Import the provided [`postman_collection.json`](postman_collection.json)
2. Set environment variables:
   - `base_url`: `https://localhost:5000` (tai `http://localhost:5000` jos käytät HTTP:ää)
   - `token`: (your JWT token)
3. Run the collection in order
</details>
<details>
<summary><strong>** Authentication **</strong></summary>

- **Register**: Create new account
- **Login**: Get JWT token
- **Refresh**: Renew expired tokens
- **Logout**: Invalidate current token
</details>
<details>
<summary><strong>** Health Management **</strong></summary>

- **Profile**: Create/update health profile
- **Metrics**: Add health measurements
- **Insights**: Get AI recommendations
- **Export**: Download user data

</details>
<details>
<summary><strong>** AI Insights **</strong></summary>

- `GET /api/ai/insights` - Get AI health insights with response validation
- `GET /api/ai/insights/history` - Get paginated AI insights history (Bonus)
- `GET /api/ai/insights/history/:id` - Get specific AI insight details (Bonus)
 - Notes on storing insights:
      - To avoid duplicate history entries, the backend only stores at most one AI insight per user per configured dedupe window (default 24 hours).
      - This window is configurable with the environment variable `AI_INSIGHTS_DEDUP_WINDOW_MS` (milliseconds).
      - Development/testing convenience: you can bypass dedupe in three ways:
         1. Add the query parameter `?bypassDedup=true` (or `?allowMultiplePerDay=true`) to a single request to force storage for that call (dev/test only).
         2. Set the environment variable `AI_INSIGHTS_DEV_BYPASS=true` on your local/dev backend to globally bypass dedupe while developing (only takes effect when `NODE_ENV` is not `production`). This makes it easy for testers to create multiple AI history rows without adding query params every time.
         3. Use `?forceRefresh=true&bypassDedup=true` to both regenerate and force saving in a single call (again: test/dev only).
      - IMPORTANT: `AI_INSIGHTS_DEV_BYPASS` should NOT be set in production. The default production behavior is to keep dedupe enabled to avoid history spam.
- `GET /api/ai/test-validation` - Test response validation system (no auth required)
- `GET /api/ai/summary` - Get weekly health summary
- `POST /api/ai/recommendations` - Get goal-specific recommendations
- **Data Quality Indicators**: AI accuracy feedback based on data completeness
- **Persistent Caching**: AI insights cached in localStorage (indefinite duration) and database (24h dedupe window) until manual refresh
</details>

</details>

---










## 🔓 Security
<details><summary> </summary>
<details>
<summary><strong>** Hash and Salt **</strong></summary>

**Technology**: `bcryptjs` (bcrypt algorithm)

**Implementation**:
- Passwords are automatically hashed using bcrypt with 12 salt rounds (configurable via `BCRYPT_ROUNDS` env var)
- Salt is automatically generated and stored with each password hash
- Hashing occurs in `User` model's `beforeCreate` hook before saving to database
- Password comparison uses `bcrypt.compare()` for secure verification

**Code Location**: 
- `backend/models/User.js` - `beforeCreate` hook
- `backend/routes/auth/authBasic.js` - Password comparison

**Security**: bcrypt is a proven, industry-standard password hashing algorithm that automatically handles salt generation.

</details>
<details>
<summary><strong>** JWT **</strong></summary>

**Technology**: `jsonwebtoken`

**Implementation**:
- **Access tokens**: Short-lived (15 minutes, configurable via `JWT_EXPIRES_IN`)
- **Refresh tokens**: Long-lived (7 days, configurable via `JWT_REFRESH_EXPIRES_IN`)
- Tokens are signed with `JWT_SECRET` from environment variables
- Tokens are verified on every protected route request
- Automatic token refresh mechanism for seamless user experience

**Code Location**: 
- `backend/utils/jwt.js` - Token generation and verification
- `backend/middleware/auth.js` - Token validation middleware
- `frontend/src/contexts/AuthContext.js` - Automatic token refresh

**Security**: JWT tokens are cryptographically signed and verified, preventing tampering. Short-lived access tokens minimize exposure if compromised.

</details>
<details>
<summary><strong>** Rate Limit **</strong></summary>


</details>
<details>
<summary><strong>** Input validation **</strong></summary>

**Technology**: `express-validator`

**Implementation**:
- **Email**: `.isEmail().normalizeEmail()` - Validates email format and normalizes
- **Password**: `.isLength({ min: 6 })` - Ensures minimum password length
- **Required fields**: `.notEmpty().trim()` - Validates presence and trims whitespace
- **Numeric fields**: `.isInt()`, `.isFloat()` - Validates number types and ranges
- **Enums**: `.isIn([...])` - Validates against allowed values
- All validation errors are returned with user-friendly messages

**Code Location**: 
- `backend/routes/auth/authBasic.js` - Registration, login, password reset
- `backend/routes/health.js` - Profile and metrics endpoints

**Security**: All user inputs are validated before processing, preventing invalid data from entering the system and reducing attack surface.

</details>
<details>
<summary><strong>** Input Sanitization **</strong></summary>

**Technology**: Custom sanitization utility (`backend/utils/sanitize.js`)

**Implementation**:
- **HTML Escaping**: Converts HTML special characters (`<`, `>`, `&`, `"`, `'`, `/`) to HTML entities
- **Whitespace Trimming**: Removes leading/trailing whitespace from string inputs
- **Field-Specific Sanitization**: 
  - User registration: `firstName`, `lastName`
  - Health metrics: `notes` field
  - AI chat: `message` content
- **Automatic Application**: Sanitization applied before data is stored in database

**Code Location**: 
- `backend/utils/sanitize.js` - Sanitization utility functions
- `backend/routes/auth/authBasic.js` - User registration (firstName, lastName)
- `backend/routes/health.js` - Health metrics (notes field)
- `backend/routes/ai/aiChat.js` - AI chat messages

**Difference from XSS Sanitization**:
- **Input Sanitization** (this): Cleans ALL user inputs before storage (backend)
  - Prevents malicious data from entering the database
  - Escapes HTML characters, trims whitespace
  - Applied: Before data enters the system
  
- **XSS Sanitization** (frontend): Prevents XSS attacks in rendered content
  - Removes/escapes HTML/JavaScript when displaying data
  - Applied: When displaying data to users (frontend)
  - Example: DOMPurify library for HTML content

**Both are important**: Input sanitization prevents bad data from entering, XSS sanitization prevents bad data from executing when displayed.

**Security**: Input sanitization is the first line of defense, preventing malicious content from being stored. Combined with XSS sanitization on the frontend, provides comprehensive protection.

</details>
<details>
<summary><strong>** SQL Injection **</strong></summary>

**Technology**: Sequelize ORM (parameterized queries)

**Implementation**:
- All database queries use Sequelize ORM methods (no raw SQL with user input)
- Sequelize automatically escapes and parameterizes all queries
- User input is never directly concatenated into SQL queries
- Operators like `Op.between`, `Op.gte`, `Op.like` are used safely

**Code Location**: All route files using Sequelize models (e.g., `backend/routes/health.js`, `backend/routes/auth/authBasic.js`)

**Example**:
```javascript
// ✅ Safe - Sequelize escapes automatically
HealthMetrics.findAll({
  where: { 
    userId: req.user.id,  // Safe - from authenticated user
    recordedAt: { [Op.gte]: thirtyDaysAgo }  // Safe - Sequelize parameterizes
  }
})

// ❌ Never done - Raw SQL with user input
// const query = `SELECT * FROM users WHERE email = '${userInput}'`; // DANGEROUS!
```

**Security**: Sequelize ORM provides built-in protection against SQL injection by using parameterized queries, which is the industry standard.

</details>
<details>
<summary><strong>** Brute Force **</strong></summary>

**Technology**: Custom implementation with `LoginAttempt` model + Risk-based 2FA

**Implementation**:
- **Login Attempt Tracking**: All login attempts are recorded (IP, user agent, success/failure, timestamp)
- **Risk Assessment**: System detects suspicious activity:
  - **New IP**: No successful login from this IP in last 30 days
  - **New Device**: Different browser/device, no successful login with this device in last 30 days
  - **Multiple Failures**: 3+ failed attempts in last 15 minutes (on untrusted devices)
- **2FA Trigger**: When risk is detected and user has 2FA enabled, 2FA code is required
- **Trusted Devices**: After successful 2FA login, device is marked as "trusted" and doesn't require 2FA for subsequent logins
- **Automatic Cleanup**: Old login attempt records (30+ days) are automatically cleaned up

**Code Location**: 
- `backend/models/LoginAttempt.js` - Model for tracking attempts
- `backend/utils/riskBased2FA.js` - Risk assessment logic
- `backend/routes/auth/authBasic.js` - Login endpoint integration

**Protection**: Prevents automated password guessing attacks. Even if an attacker has a stolen password, they cannot access the account from a new device/IP without the 2FA code.

</details>
<details>
<summary><strong>** XSS **</strong></summary>

**Technology**: `helmet` middleware + `httpOnly` cookies

**Implementation**:
- **Helmet Security Headers**:
  - `X-Content-Type-Options: nosniff` - Prevents MIME type sniffing
  - `X-Frame-Options: DENY` - Prevents clickjacking
  - `X-XSS-Protection: 1; mode=block` - Enables browser XSS filter
  - `Content-Security-Policy` - Restricts resource loading (default Helmet policy)
- **HttpOnly Cookies**: Session cookies are `httpOnly: true`, preventing JavaScript access (XSS protection)
- **Secure Cookies**: Cookies are `secure: true` in production/HTTPS environments

**Code Location**: `backend/server.js` (line 149 - Helmet, line 234 - httpOnly cookies)

**Status**: ✅ Implemented
- **Server-side**: Helmet security headers + httpOnly cookies
- **Input Sanitization**: ✅ Implemented - All user inputs are sanitized before storage (see "Input Sanitization" section)
  - User registration fields (firstName, lastName)
  - Health metrics notes
  - AI chat messages
- **Frontend Recommendation**: Consider adding DOMPurify for additional XSS protection when rendering user-generated HTML content

**Security**: Helmet provides comprehensive protection against common XSS vectors. HttpOnly cookies prevent XSS attacks from stealing session tokens. Input sanitization prevents malicious content from being stored in the database.

</details>
<details>
<summary><strong>** CSRF **</strong></summary>

**Technology**: `sameSite: 'strict'` cookies

**Implementation**:
- **SameSite Cookies**: Session cookies use `sameSite: 'strict'` attribute
  - Prevents cookies from being sent in cross-site requests
  - Blocks CSRF attacks by ensuring cookies are only sent with same-site requests
- **HttpOnly**: Cookies are `httpOnly: true` (prevents JavaScript access)
- **Secure**: Cookies are `secure: true` in production/HTTPS (only sent over HTTPS)

**Code Location**: `backend/server.js` (line 232-237)

**Status**: ✅ Partially implemented
- **Current**: SameSite cookies provide good CSRF protection for most scenarios
- **Recommendation**: Add explicit CSRF tokens for additional security (e.g., `csurf` middleware for state-changing operations)

**Security**: SameSite cookies are effective against most CSRF attacks. Modern browsers support this standard, making it a reliable protection mechanism.

</details>
<details>
<summary><strong>** Data Leaks **</strong></summary>

**Technology**: Custom implementation + Encryption

**Implementation**:

**1. PII Removal for AI**:
- All personally identifiable information (PII) is removed before sending data to AI services
- `prepareDataForAI()` function explicitly excludes: email, firstName, lastName, dateOfBirth, userId
- Only calculated age (number) is sent, never the actual birth date
- Session ID is hashed (SHA-256) and cannot be reversed to userId
- HealthMetrics `notes` field is explicitly skipped (may contain PII)

**2. Safe User Objects**:
- `toSafeObject()` method removes sensitive fields before sending to frontend:
  - `password` - Never sent to frontend
  - `twoFactorSecret` - TOTP secret kept private
  - `emailVerificationToken` - Not exposed
  - `passwordResetToken` - Not exposed

**3. Encryption at Rest**:
- PII fields are encrypted in database: email, firstName, lastName, dateOfBirth
- Uses AES-256-GCM encryption with authentication tags
- Automatic encryption/decryption via Sequelize hooks

**4. Encryption in Transit**:
- HTTPS/TLS encryption when SSL certificates are configured
- Data encrypted during transmission between client and server

**Code Location**: 
- `backend/models/User.js` - `toSafeObject()` method
- `backend/routes/ai/utils/aiDataPreparation.js` - PII removal for AI
- `backend/utils/encryption.js` - Field-level encryption

**Security**: Multiple layers of protection prevent data leaks: PII removal, safe object methods, encryption at rest, and encryption in transit.

</details>

</details>

---






## 👤 Author

Laura Levistö           
2025

</details>

</details>