# 🛵 GigShield — AI-Powered Parametric Income Insurance for Food Delivery Partners

> **DEVTrails 2026 | Guidewire University Hackathon**  
> **Persona:** Food Delivery Partners (Zomato / Swiggy)  
> **Theme:** Seed → Scale → Soar

---

## ✅ Golden Rules Compliance

| Rule | GigShield Status |
|------|-----------------|
| Persona | Food delivery partners only — Zomato & Swiggy |
| Coverage scope | Loss of income only. No health, accident, or vehicle repair payouts |
| Pricing model | Strictly weekly premium, auto-deducted from platform wallet |

---

## 🗺️ Must-Have Features Coverage

| Must-Have Feature | GigShield Implementation |
|------------------|-------------------------|
| AI-Powered Risk Assessment | Dynamic weekly premium via XGBoost; predictive risk profiling at onboarding |
| Intelligent Fraud Detection | Isolation Forest + multi-signal validation (GPS, accelerometer, network, cluster analysis) |
| Parametric Automation | 6 real-time triggers + automatic claim initiation + instant UPI payout |
| Integration Capabilities | OpenWeatherMap, Open-Meteo, AQICN/CPCB, GDELT, NewsAPI, Razorpay sandbox, mock platform API |

---

## 📹 Phase 1 Video

> 🎬 **Strategy Video (2 min):** [Link to be added before March 20 EOD]

---

## 1. The Problem

India has over 5 million food delivery partners working for platforms like Zomato and Swiggy. They earn ₹600–₹1,200 per day, paid weekly, with zero income protection. When external disruptions occur — a sudden downpour, a severe pollution spike, a surprise curfew — they simply stop earning. No safety net. No recourse.

**GigShield** is an AI-enabled parametric income insurance platform that automatically detects these disruptions and pays the worker — without them ever filing a claim.

---

## 2. Personas & Scenarios

### Our Users — Four Real Faces of the Gig Economy

| Name | Age | Platform | City | Daily Earnings | Zone |
|------|-----|----------|------|---------------|------|
| Raju | 28 | Zomato | Bangalore | ₹800 | Koramangala, HSR Layout |
| Meena | 24 | Swiggy | Chennai | ₹650 | Anna Nagar, T. Nagar |
| Arjun | 31 | Zomato | Mumbai | ₹950 | Andheri, Bandra |
| Priya | 26 | Swiggy | Delhi | ₹720 | Dwarka, Janakpuri |

All four are enrolled on GigShield. None of them has ever filed a claim manually — they never need to.

---

### Persona-Based Scenarios

#### Scenario 1 — Heavy Rain (Environmental) | Raju, Bangalore
> *It's a Tuesday afternoon in July. Heavy rainfall hits Bangalore with intensity > 15mm/hr. Orders drop 70%. Raju parks his bike and waits. He earns ₹0 for 4 hours.*

**GigShield Response:** OpenWeatherMap API detects trigger threshold crossed. System automatically logs 4 disrupted hours. By 11 PM, ₹200 is credited to Raju's UPI ID — no action needed from him.

---

#### Scenario 2 — Severe Air Pollution (Environmental) | Priya, Delhi
> *AQI in Dwarka spikes to 390 (Severe category) during peak winter smog. Local authorities issue an outdoor advisory. Order volumes fall 65%. Priya chooses to stay home to protect her health.*

**GigShield Response:** CPCB/AQICN API detects AQI breach in Priya's registered zone. System initiates automatic income protection payout. Priya receives ₹230 via SMS + UPI credit within the hour.

---

#### Scenario 3 — Local Curfew / Bandh (Social) | Arjun, Mumbai
> *An unannounced political bandh is declared across Andheri. Roads are blocked and restaurant shutters are down. Arjun cannot reach any pickup point for 6 hours on what should have been his busiest Friday.*

**GigShield Response:** GDELT + NewsAPI + traffic signal cross-validated. Arjun's zone marked as disrupted. ₹317 payout triggered after fraud check passes.

---

#### Scenario 4 — Platform App Outage (Operational) | Meena, Chennai
> *Swiggy experiences a regional server outage for 3 hours on a Saturday peak evening in Chennai. Meena is logged in, helmet on, bike ready — but zero orders come through.*

**GigShield Response:** Platform API detects zero order assignments despite Meena's active availability signal. Outage confirmed. ₹111 income protection credited instantly.

---

## 3. Application Workflow

```
Worker Onboarding
       │
       ▼
Risk Profile Assessment (AI/ML)
       │
       ▼
Weekly Policy Issued (Dynamic Premium)
       │
       ▼
Real-Time Disruption Monitoring (APIs — every 30 min)
       │
   Trigger Hit?
    /        \
  YES         NO
   │           │
   ▼           ▼
Fraud Scoring   Continue Monitoring
   │
 Score?
  /       |       \
<0.2   0.2–0.6   >0.6
 │        │        │
 ▼        ▼        ▼
Auto   Hold 2hrs  Reject +
Payout + Audit   Appeal path
   │
   ▼
Worker Notified (SMS / In-app)
Solidarity Pool updated
```

---

## 4. Weekly Premium Model

As required by the DEVTrails 2026 problem statement, our financial model is strictly structured on a weekly basis to match the gig worker's payout cycle. A weekly premium deducted automatically from the platform wallet means zero friction — workers never need to "pay" separately.

### Premium Tiers

| Tier | Weekly Earnings | Weekly Premium | Coverage Cap |
|------|----------------|---------------|-------------|
| Basic | Up to ₹3,000 | ₹29 | ₹600/week |
| Standard | ₹3,000–₹5,000 | ₹49 | ₹1,000/week |
| Pro | ₹5,000–₹8,000 | ₹79 | ₹1,600/week |

### Three-Stage Premium Evolution

**Stage 1 — Rule-Based (Weeks 1–4):** Zone × platform multiplier derived from IMD historical flood frequency, OpenAQ 4-year AQI averages, and IMD heat wave climatology. Workers with morning-only shifts get −8% on the heat trigger component even in Stage 1.

**Stage 2 — Credibility Weighting (Weeks 5–12):** Blends zone rate with individual rate using actuarial credibility theory.
```
credibility = n / (n + 26)   where n = weeks of worker data
premium = (credibility × individual_rate) + ((1 − credibility) × zone_rate)
```
This is transparent, regulator-defensible, and improves automatically as data accumulates — no ML required.

**Stage 3 — ML-Enhanced (Week 13+):** XGBoost replaces individual rate component only. Zone rate remains as a permanent actuarial floor. Model retrained weekly on rolling 12-week window; only replaces rules when RMSE beats rule-based model for 3 consecutive validation weeks.

### Dynamic Adjustment Factors

| Factor | Effect |
|--------|--------|
| Zone flood/waterlogging history | +5% to +15% |
| AQI average in worker's zone (last 4 weeks) | +3% to +10% |
| Worker's active hours per week | −2% to −8% (reward) |
| Historical false claim signals | +10% (risk flag) |
| Worker tenure on platform | −5% (loyalty discount) |
| Morning-only shift (heat component) | −8% |

---

## 5. Parametric Triggers

Payouts are triggered **automatically** when objective, real-world thresholds are breached. No manual claim required.

| Trigger | Disruption | Primary API | Threshold | Payout Rate |
|---------|-----------|-------------|-----------|-------------|
| T-01 | Heavy Rain | OpenWeatherMap / Open-Meteo | Rainfall > 15mm/hr for 2 consecutive polls | 50% of hourly avg × disrupted hours |
| T-02 | Flooding | IMD RSS + Google Maps Traffic | T-01 active AND zone road data closed/flooded | 60% of hourly avg × disrupted period |
| T-03 | Extreme Heat | OpenWeatherMap / Open-Meteo | Feels-like > 46°C OR wet bulb > 32°C for 3+ hrs | 30% of hourly avg × disrupted hours |
| T-04 | Severe Pollution | AQICN / CPCB / OpenAQ | Avg AQI (2 stations) > dynamic city threshold | 40% of hourly avg × disrupted hours |
| T-05 | Curfew / Bandh | GDELT + NewsAPI + Maps Traffic | 2-of-3 signals: news + traffic + ZCS | 50% of hourly avg × disrupted hours |
| T-06 | Platform Outage | HTTP health check + Downdetector | Platform degraded AND worker active AND zero orders 45+ min | 40% of hourly avg × outage duration |

**Coverage Rule:** Loss of income only. No health, vehicle repair, or accident payouts.

**Multi-disruption rule:** If multiple triggers are active simultaneously, the highest payout rate applies — no double-counting.

---

## 6. Zone Consensus Signal (ZCS)

GigShield introduces a proprietary ground-truth layer called the **Zone Consensus Signal (ZCS)** — a behavioural corroboration mechanism that uses collective worker activity as a distributed sensor network.

When N or more active workers in the same delivery zone simultaneously show zero order activity within the same time window, the system generates a ZCS for that zone and period.

**ZCS is never a standalone trigger.** It functions exclusively as a corroborating signal alongside at least one external API trigger. A ZCS without an API signal routes to the fraud review queue, not the payout engine.

> If OpenWeatherMap reports 18mm/hr rainfall AND 22 workers in Koramangala all show zero activity in the same 2-hour window — the disruption is independently verified from two completely separate data sources.

### ZCS Abuse Prevention

| Control | Mechanism | Consequence if bypassed |
|---------|-----------|------------------------|
| Primary gate: ZCS ≠ trigger | ZCS alone never fires a payout. Requires ≥1 external API signal | Collusion without a real event produces zero payout |
| Baseline normalization | ZCS evaluated against 4-week rolling baseline for zone × day × hour | Workers cannot pick a time window without knowing the baseline |
| Merchant-side cross validation | Restaurant order acceptance tracked independently | Requires colluding with restaurants — far larger coordination problem |
| Social graph anomaly detection | Isolation Forest on worker co-occurrence matrix | Pattern surfaces within 3–4 fraudulent events |
| Stake & cooldown | Confirmed fraudulent ZCS claim → 30-day suspension + 12-week +10% premium surcharge | Economic downside exceeds upside for any rational actor |

**Cold start fix:** Pre-populate zone baselines from IMD historical delivery proxies and OpenAQ seasonal patterns. Flag all ZCS events in first 4 weeks as MEDIUM confidence — route to human review, not auto-payout.

---

## 7. AI / ML Integration Plan

### 7.1 Dynamic Premium Calculation
- **Model:** XGBoost (Stage 3 only — see Section 4 for full three-stage model)
- **Inputs:** Zone risk composite, active hours, tenure, loss ratio, seasonal exposure, shift pattern
- **Target variable:** Individual loss ratio (claims paid / premium collected)
- **Retraining:** Weekly, rolling 12-week window

### 7.2 Risk Profiling at Onboarding
- **Model:** Logistic Regression + Rule-based scoring
- **Inputs:** Worker's zone, delivery platform, average hours, tenure, city tier, shift pattern
- **Output:** Risk score (Low / Medium / High) → maps to base premium tier
- **Inference:** Real-time at onboarding (< 2 seconds)

### 7.3 Fraud Detection
- **Approach:** Isolation Forest anomaly detection
- **Signals:** GPS + accelerometer + network type + platform order rate + ZCS corroboration + historical claim velocity + device fingerprint + social graph co-occurrence
- **Output:** Fraud score < 0.2 auto-approve, 0.2–0.6 flag + audit, > 0.6 reject
- **New workers:** Rule-based check only for first 4 weeks; threshold loosened to 0.35

### 7.4 Predictive Disruption Forecasting (Admin Dashboard)
- **Model:** Prophet / LSTM time-series forecasting
- **Purpose:** Predict next week's likely claim volume for insurer reserve management
- **Inputs:** Weather forecasts, historical disruption patterns, festival/event calendar

---

## 8. Adversarial Defense & Anti-Spoofing Strategy

### The Crisis
A syndicate of 500 delivery workers exploited a beta parametric insurance platform by using GPS-spoofing apps to fake their location inside severe weather zones — draining the liquidity pool. Simple GPS verification is officially obsolete.

### Genuine Worker vs. Bad Actor

| Signal | Genuine Worker | GPS Spoofer |
|--------|---------------|-------------|
| Device motion (accelerometer) | Erratic — rain, road bumps | Stationary or unnaturally smooth |
| Platform app activity | Online, accepting/rejecting orders | No order activity |
| Network type | Fluctuating mobile data in bad weather | Stable WiFi at home |
| Historical zone pattern | Worker's usual delivery zone | Zone inconsistent with history |
| Claim timing vs. trigger onset | Gradual income drop as rain builds | Instant claim at exact trigger moment |

### Multi-Signal Fraud Detection — Beyond GPS

- **Accelerometer & gyroscope** — spoofed devices are stationary; real workers move through rain
- **Network type at claim time** — WiFi at home vs. mobile data in the field
- **Platform order rate** — genuine workers show visible order drop; fraudsters have no platform signal
- **DBSCAN cluster analysis** — 20+ simultaneous claims from one zone within 5 min → coordinated ring flag
- **Device fingerprint** — cross-check device ID, SIM ID, IP geolocation
- **Historical claim velocity** — sudden spike from zero-claim history flagged
- **Telegram/social NLP** (Phase 3) — public fraud ring coordination surfaced early

### UX Balance — Protecting Honest Workers

```
Fraud Score < 0.2   →  Auto-approve + instant payout
Fraud Score 0.2–0.5 →  Provisional payout in 2 hours, secondary checks run
Fraud Score 0.5–0.7 →  Human review; worker notified; one passive proof requested
Fraud Score > 0.7   →  Rejected + plain-language reason + one-tap appeal (72hr SLA)
```

Network drops during storms are **never penalised**. Workers build a trust score over time — long-tenured clean-history workers get a lower fraud sensitivity threshold.

---

## 9. Platform Choice: Web (Progressive Web App)

We are building a **mobile-first Progressive Web App (PWA)** rather than a native mobile app.

**Justification:**
- No app install friction — delivery partners access via browser
- **Offline-capable via service workers** — critical for workers with intermittent mobile data in bad weather; policy status and last payout visible even without connectivity
- Single codebase for worker-facing app and insurer admin dashboard
- Faster to build and iterate across the 6-week timeline

---

## 10. Tech Stack

### Frontend
| Layer | Technology |
|-------|-----------|
| Framework | React.js (PWA) |
| Styling | Tailwind CSS |
| Charts/Analytics | Recharts |
| State Management | Zustand |

### Backend
| Layer | Technology |
|-------|-----------|
| Runtime | Node.js + Express |
| Database | PostgreSQL (primary) + Redis (caching, TTL 35min) |
| Auth | JWT + OTP (simulated via Twilio) |
| Queue | Bull (async payout processing) |

### AI / ML
| Component | Technology |
|-----------|-----------|
| Premium Model | XGBoost (Stage 3) / Actuarial credibility (Stage 2) |
| Fraud Detection | Isolation Forest + DBSCAN (scikit-learn) |
| Model Serving | FastAPI (Python microservice) |

### Integrations
| Service | API | Mode |
|---------|-----|------|
| Weather (primary) | OpenWeatherMap | Live (free tier) |
| Weather (fallback) | Open-Meteo | Live (unlimited, free) |
| Pollution | AQICN + CPCB Sameer | Live (free) |
| Pollution history | OpenAQ | Live (unlimited, free) |
| Social disruptions | GDELT + NewsAPI | Live (free tiers) |
| Flood alerts | IMD Mausam RSS | Live (free) |
| Road conditions | Google Maps Traffic | $200/month credit |
| Payment | Razorpay | Test/Sandbox mode |
| Platform Activity | Mock API | Simulated |

### Infrastructure
| Component | Technology |
|-----------|-----------|
| Hosting | Railway / Render (free tier) |
| CI/CD | GitHub Actions |
| Storage | Supabase (PostgreSQL + file storage) |

---

## 11. Loss Aversion Onboarding — Behavioural Design

Standard insurance onboarding asks: "Would you like to buy coverage?" — framing it as a spending choice. GigShield reframes using **loss aversion** (Kahneman-Tversky: losses feel ~2× as painful as equivalent gains feel good).

```
Screen 1: "Where do you deliver?" → Zone selection

Screen 2: "What did last month's disruptions cost you?"
          → Auto-calculated from zone's historical weather data:

  "In your zone last month:
   🌧 3 heavy rain events (avg 4 hrs each)
   🌫 6 high-AQI days

   Estimated income lost: ₹680
   GigShield Standard would have paid: ₹510
   Your weekly premium: ₹49 (₹196/month)

   Net protection value last month: +₹314"

Screen 3: Policy selection → enroll
```

The worker sees what they already lost **before** they see any price. Implementable immediately using Open-Meteo and OpenAQ historical data — no ML required.

---

## 12. The Solidarity Pool — Trust Through Transparency

Standard insurance is opaque. GigShield restructures this as a **transparent mutual aid pool**, inspired by the chit fund model that has built financial trust in India for generations.

Every week, every enrolled worker sees:

```
┌─────────────────────────────────────┐
│  This Week's GigShield Pool         │
│                                     │
│  Workers contributing:  1,247       │
│  Disruption events:     3           │
│  Workers paid out:      89          │
│  Total paid:            ₹34,600     │
│  Pool health:           ✅ Strong   │
│                                     │
│  Your contribution:     ₹49         │
│  Your coverage:         Active      │
└─────────────────────────────────────┘
```

**Why this works:** Workers see real money flowing to real people in their zone. The psychological cost of fraud increases significantly — gaming a community pool feels different from gaming a faceless insurer. This is the mechanism that made chit funds, SHGs, and cooperative credit societies work in India at scale for decades.

**Pool health** uses a 3-tier traffic light (Strong / Stable / Protected) — no raw reserve number shown. "Protected" triggers a pre-negotiated reinsurance buffer draw. Workers never see a "Low" state.

---

## 13. Business Model — Platform-First Go-To-Market

### The B2B2C Flip

| Model | What it requires | Why it's hard |
|-------|-----------------|---------------|
| B2C (worker pays) | Convince 5M individual workers to opt in | Trust, literacy, friction, churn |
| **B2B2C (platform pays)** | Convince 5 platforms to embed GigShield | One contract = hundreds of thousands of covered workers |

When a disruption hits and workers earn nothing, **worker churn spikes**. A delivery partner who loses a full week's income is 3× more likely to permanently leave the platform. Recruiting a replacement costs platforms ₹2,000–3,000 per worker. GigShield's Standard premium is ₹49/week — retaining one worker pays for 40+ weeks of coverage.

The worker sees "GigShield Protection: Active" inside their existing platform earnings screen. No separate app. No separate payment. No friction.

### Regulatory Alignment

India's **Code on Social Security, 2020 (Section 114)** mandates platforms to contribute 1–2% of annual turnover to a Platform Worker Social Security Fund. Rajasthan's **Gig Workers Welfare Act, 2023** has operationalized this at state level.

GigShield is the execution layer this legislation created but did not build. Platform contributions flow through GigShield — platforms achieve statutory compliance, workers receive real-time income protection.

### Revenue Streams

| Stream | Description |
|--------|-------------|
| Platform SaaS fee | Per-worker weekly contribution from Zomato/Swiggy |
| Government welfare fund | Direct tie-in to state gig worker welfare boards |
| Insurer white-label | License GigShield infrastructure to traditional insurers |

MVP targets 2 platforms maximum to manage concentration risk.

---

## 14. Full Data Flow — End to End

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
LAYER 1 — DATA COLLECTION (every 30 min per zone)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  OpenWeatherMap  → rain.1h, feels_like
  Open-Meteo      → wet_bulb_temp, precipitation (fallback)
  AQICN           → avg_aqi (2-station), dominant_pollutant
  GDELT           → event keyword scan for city (every 15 min)
  NewsAPI         → corroboration scan (every 15 min)
  Maps Traffic    → arterial road score (on T-01/T-05 alert only)
  IMD RSS         → flood / cyclone district alerts
                        ↓
           Stored in Redis (TTL = 35 min)
           Written to PostgreSQL for baseline history

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
LAYER 2 — WORKER ACTIVITY (real-time, mock API)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Mock Platform API → order_count, active_status,
                       last_order_ts, gps_coords
                        ↓
           Aggregated per zone → idle_ratio vs baseline
           ZCS generated if idle_ratio threshold breached

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
LAYER 3 — TRIGGER EVALUATION (every 30 min)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Run T-01 through T-06 rule checks
  Apply multi-disruption stacking rule
  Assign confidence: HIGH / MEDIUM / LOW
  LOW → hold, re-poll in 10 min
  MEDIUM/HIGH → proceed to fraud check

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
LAYER 4 — FRAUD SCORING (per affected worker)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  GPS + accelerometer + network + order rate
  + claim history + social graph + ZCS + merchant signal
  → Fraud score → auto-approve / hold / reject

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
LAYER 5 — PAYOUT (sub-60 min from trigger)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  hourly_rate = (earnings_last_28_days / 28) / avg_daily_hours
  raw_payout  = hourly_rate × disrupted_hours × trigger_rate
  final       = min(raw_payout, remaining_weekly_cap)

  Razorpay Sandbox → UPI transfer
  SMS notification → Worker dashboard updated
  Solidarity Pool counters updated
  Insurer dashboard reserves updated
```

---

## 15. Worked Payout Examples

### Raju | Standard | Bangalore (T-01: Heavy Rain)
```
Daily avg: ₹800 / 8 hrs = ₹100/hr
Disrupted: 4 hours | Rate: 50%
Payout: ₹100 × 4 × 0.50 = ₹200 ✅
Weekly cap remaining: ₹1,000 → ₹800 after payout
Time to UPI: < 45 minutes
```

### Priya | Standard | Delhi (T-04: Severe AQI)
```
Daily avg: ₹720 / 7.5 hrs = ₹96/hr
AQI: 390 (both stations > 300 → HIGH confidence)
Disrupted: 6 hours | Rate: 40%
Payout: ₹96 × 6 × 0.40 = ₹230 ✅
```

### Arjun | Pro | Mumbai (T-05: Bandh)
```
Daily avg: ₹950 / 9 hrs = ₹105.55/hr
Disrupted: 6 hours | Rate: 50%
Raw payout: ₹317
Prior payouts this week: ₹150
Cap remaining (Pro ₹1,600): ₹1,450 → Final: ₹317 ✅
```

### Meena | Basic | Chennai (T-06: Platform Outage)
```
Daily avg: ₹650 / 7 hrs = ₹92.85/hr
Disrupted: 3 hours | Rate: 40%
Payout: ₹92.85 × 3 × 0.40 = ₹111 ✅
Weekly cap (Basic ₹600): within limit
```

---

## 16. Development Plan

### Phase 1 (Weeks 1–2): Ideation & Foundation ✅
- [x] Define personas, scenarios, and use case
- [x] Design system architecture and data flow
- [x] Set up GitHub repo, README, CI/CD pipeline
- [ ] Build basic onboarding UI with loss aversion flow
- [ ] Integrate OpenWeatherMap + Open-Meteo APIs
- [ ] Define and document all 6 parametric triggers
- [ ] Prototype rule-based premium calculation
- [ ] Record and submit 2-minute strategy video

### Phase 2 (Weeks 3–4): Automation & Protection
- [ ] Complete registration + risk profiling flow
- [ ] Insurance policy creation with dynamic weekly premium
- [ ] Build disruption monitoring engine (Redis + Bull queue)
- [ ] Implement automated claim initiation on trigger breach
- [ ] ZCS implementation + basic fraud detection
- [ ] Claims dashboard (worker view) + Solidarity Pool display
- [ ] Razorpay sandbox payout integration
- [ ] Record and submit 2-minute demo video

### Phase 3 (Weeks 5–6): Scale & Optimise
- [ ] Upgrade to ML-based fraud detection (Isolation Forest + DBSCAN)
- [ ] XGBoost premium model (Stage 3)
- [ ] Dual-view intelligent dashboard (worker + insurer/admin)
- [ ] Predictive analytics for insurer reserve management
- [ ] Telegram NLP fraud signal monitoring
- [ ] Final pitch deck preparation
- [ ] Record and submit 5-minute demo video

---

## 17. Risks & Mitigations

| Risk | Severity | Mitigation |
|------|----------|-----------|
| Free API rate limits exhausted during mass disruption | HIGH | Open-Meteo (unlimited) as OWM fallback; Redis caching prevents redundant calls; zone polling staggers by 3-min offset |
| Worker registers false zone to claim from another city's disruption | HIGH | Zone validated at onboarding via address + live GPS; zone changes require 7-day cooldown + GPS re-validation |
| GPS spoofing syndicate attack | HIGH | Multi-signal fraud detection — spoofer must simultaneously fake accelerometer, network, platform activity, and claim timing |
| ML model flags new workers (no history = anomalous) | MEDIUM | New workers use rule-based check only for 4 weeks; fraud threshold loosened to 0.35 for auto-approve |
| GDELT misses regional language bandh announcement | MEDIUM | ZCS + traffic signal weight increased when news signal absent; routes to 2-hour hold review |
| Razorpay sandbox unavailable during demo | MEDIUM | Payout record created in DB as "pending settlement" — never shows as failed; SMS confirmation sent regardless |
| Dynamic AQI threshold set incorrectly at launch | LOW | Configurable in admin dashboard without code deploy; first 30 days flagged for manual review |
| Worker appeals rejected claim with no recourse | LOW | Every auto-rejection generates appeal token; reviewed within 72 hours; retroactive payout if overturned |
| PWA offline sync conflict on reconnect | LOW | Service worker caching strategy with explicit conflict resolution on reconnect |

---

## 18. Competitive Edge

| Advantage | Detail |
|-----------|--------|
| Low burn rate | Stack runs on Railway/Render free tier + Supabase — operational costs near zero |
| ZCS proprietary layer | No competing team has a worker-collective corroboration mechanism |
| B2B2C positioning | Platform-first go-to-market bypasses individual worker trust barrier entirely |
| Regulatory tailwind | Code on Social Security 2020 makes platforms legally motivated to adopt |
| Fraud architecture depth | GPS-spoofing syndicate scenario fully addressed at architecture level |
| Community earnings | Quiz, CTF, Dev blog, Peer help, Fail Night all actively pursued |
| Submission discipline | Always submit on time — late penalty always worse than imperfect submission |

---

## 19. Team

| Name | Role |
|------|------|
| Sidharth R Krishna | Frontend + UX |
| Deon Sajan | Backend |
| Tanmay Jayanthi | Research |
| Yadhu Vipin | API Integration + DevOps |
| Sai Sailesh Reddy | ML |

---

*Built with ❤️ for India's gig workers. GigShield — because the rain shouldn't end your week.*
