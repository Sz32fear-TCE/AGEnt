# AGEnt (Age Estimator)

**AGEnt** is an experimental, privacy-first age-estimation platform designed to estimate a user's age bracket or generational cohort without relying on invasive methods like government ID checks, facial recognition, or personally identifiable information (PII). 

Built as an open-source alternative to biometric age gates, AGEnt uses a dual-engine algorithmic model that combines **generational internet culture literacy** with **cognitive and behavioral performance metrics**.

🌐 **Live Demo:** [agent-ageestimator.web.app](https://agent-ageestimator.web.app)

---

## 🎯 Core Mission
> *"Creating an open-source product that can estimate age using internet culture and behavioral trial questions without the use of ID or face verification."*

As online safety regulations increasingly push platforms toward invasive KYC document uploads and facial scans, AGEnt explores a zero-PII, non-biometric approach to lightweight age assurance.

---

## 🧠 How AGEnt Works

AGEnt evaluates users through an adaptive, multi-phase testing session (capped at 144 maximum trials, terminating dynamically as soon as the model isolates a single age bracket).

### 1. The Dual-Engine Assessment
* **Internet Culture & Vocabulary (2/3 of trials):** Draws from a randomized, 1,000-item multiple-choice database covering internet culture, memes, slang, pop-culture touchstones, gaming, and crystallized vocabulary. Each cultural item is tagged with its exact single **peak cultural year** (e.g., `1985`, `2007`, `2016`, `2024`) to map historical awareness across eras.
* **Cognitive & Behavioral Trials (1/3 of trials):** Evaluates visual reaction speed (measured in milliseconds) and untimed screen-to-type working memory recall accuracy ($\text{Correct Characters} \div 8$) to establish a baseline cognitive profile and resolve overlaps between adjacent cohorts.

### 2. Eight-Bracket Age Classification
Rather than relying solely on broad generational labels, AGEnt narrows candidates down across **8 developmental and generational age brackets**:

| Age Group | Age Range | Key Cultural & Cognitive Indicators |
| :--- | :---: | :--- |
| **Child** | 5–8 | Basic everyday vocabulary, current kid media/games, developing motor speed & working memory. |
| **Kid** | 9–12 | Fluency in Gen Alpha core slang, Roblox tropes, fast-improving visual reflexes. |
| **Teenager** | 13–14 | Current TikTok/Shorts trends, ironic emoji syntax, rapid UI processing speed. |
| **Adolescent** | 15–17 | Fast-evolving social trends, early-2020s nostalgia, near-peak visual-motor response. |
| **Young Adult** | 18–25 | Biological prime for reaction speed & working memory; bridges TikTok/Gen Z with Vine & 2010s memes. |
| **Unc** | 26–40 | High crystallized vocabulary; deep golden-era web lore (AIM, MySpace, Flash, early YouTube). |
| **Elder** | 41–69 | Peak formal vocabulary; 80s/90s pop culture and early tech milestones (VHS, 56k modems). |
| **Old** | 70–80 | Rich classic vocabulary; foundational television, analog media, and historical milestones. |

### 3. Anti-Cheat & Session Integrity
To prevent users from looking up answers via search engines or AI tools during testing, AGEnt enforces browser-level integrity checks:
* **Tab & Window Focus Monitoring:** JavaScript `visibilitychange` and `blur` event listeners detect tab-switching, window minimization, or split-view multitasking, automatically disqualifying the session.
* **Dynamic Question Randomization:** Non-repeating random sampling from the master question bank ensures every session is unique.
* **Latency & Timing Controls:** Monitors response latencies and strictly limits stimulus display windows during memory and reaction trials.

---

## 🛠️ Tech Stack & Architecture

* **Core Logic Engine:** TurboWarp / Scratch (`.sb3`) utilizing JSON array parsing (`List Tools` extension) for dynamic question loading and elimination-based/Bayesian bracket convergence.
* **Frontend & Anti-Cheat:** HTML5, CSS3, and Vanilla JavaScript (`index.html` / `index.js`).
* **Backend & Hosting:** Firebase Realtime Database and Firebase Hosting.

### Question Database Schema
Questions are structured as an 8-column JSON array of lists compatible with TurboWarp's List Tools:
```json
[
  [
    "Category",
    "Question Text",
    "Option A",
    "Option B",
    "Option C",
    "Option D",
    "Correct Answer (A-D or 0-3)",
    "Peak Cultural Year"
  ]
]
```

---

## ⚠️ Disclaimer & Limitations
**AGEnt is an experimental MVP and research prototype.** While cognitive trajectories and cultural touchstones show strong statistical correlations with chronological age, individual differences in education, internet exposure, and test-taking speed mean results are probabilistic estimates—not scientifically or legally validated age verification.

---

## 🤝 Contributing & Community
AGEnt is an open-source initiative. Contributions to expand regional cultural datasets, refine Bayesian scoring weights, and improve frontend accessibility are welcome!
