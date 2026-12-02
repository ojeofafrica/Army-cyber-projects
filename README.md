# Army Cyber Projects Portfolio

## Overview
This portfolio demonstrates my practical exploration of **cyber intelligence, anomaly detection, and data analytics**, key areas relevant to modern cyber defence operations. 
Each project simulates real-world scenarios encountered in cybersecurity environments, from network monitoring to phishing analysis. 


## 1. Fake Network Anomaly Detector
**Goal:** Detect irregular network traffic patterns that may indicate malicious activity.

**Tech Stack:** `Python`, `Pandas`, `NumPy`

**Key Features:**
- Generates mock network data to simulate normal and abnormal traffic.
- Flags anomalies exceeding statistical thresholds.
- Demonstrates fundamental concepts of intrusion detection.

```python
import pandas as pd
import numpy as np

np.random.seed(42)  # fixed seed so the run is reproducible
data = pd.DataFrame({"traffic": np.random.normal(100, 30, 100)})
data["anomaly"] = data["traffic"] > 150
print(f"Detected {data['anomaly'].sum()} anomalies")
```

With the fixed seed (42), the run reproducibly flags 1 anomaly out of 100 simulated traffic values.

## 2. Cyber Threat Trend Dashboard
**Goal:** Visualise monthly variations in key cyber threat categories.

**Tech Stack:** `Python`, `Matplotlib`, `Pandas`

**Highlights:**
- Analyses simulated threat incident data (Phishing, Ransomware, DDoS).
- Produces trend visualisations for strategic decision-making.
- Useful for cyber risk reporting and situational awareness.

```python
# --- Cyber Threat Trend Dashboard ---
import pandas as pd
import matplotlib.pyplot as plt

# Mock cyber incident data
data = {
    "Month": ["Jan", "Feb", "Mar", "Apr", "May", "Jun"],
    "Phishing": [35, 42, 50, 47, 55, 60],
    "Ransomware": [20, 22, 25, 30, 28, 33],
    "DDoS": [10, 15, 14, 20, 25, 23]
}

df = pd.DataFrame(data)

# Plot
df.plot(x="Month", kind="bar", stacked=True)
plt.title("Cyber Threat Trends (2025)")
plt.xlabel("Month")
plt.ylabel("Number of Incidents")
plt.legend(title="Attack Type")
plt.tight_layout()
plt.show()
```

## 3. Phishing Detection Analysis
**Goal:** Identify phishing intent from email text using keyword-based filtering.

**Tech Stack:** `Python`, `Regex`, `Text Classification`

**Features:**
- Detects common phishing terms (e.g., “urgent”, “verify”, “account”).
- Demonstrates a foundation for NLP-based phishing classifiers.
- Shows logic for scoring and flagging suspicious content.

```python
# Phishing Email Detection (Basic)
import re

# Common phishing indicators
phishing_keywords = [
    "urgent", "verify", "login", "password", "bank", "account",
    "click here", "update", "limited time", "suspend", "confirm"
]

def is_phishing(email_text):
    score = 0
    for keyword in phishing_keywords:
        if re.search(r'\b' + re.escape(keyword) + r'\b', email_text.lower()):
            score += 1
    if re.search(r'http[s]?://', email_text):  # suspicious links
        score += 2
    return "Phishing" if score >= 3 else "Legitimate"

# Example emails
emails = [
    "Your account has been suspended! Click here to verify your login details.",
    "Team meeting at 10AM tomorrow. Please bring your reports.",
    "Update your password immediately or your account will be locked!"
]

for e in emails:
    print(f"Email: {e}\nStatus: {is_phishing(e)}\n")
```

Each keyword found adds 1 to the score, and a link adds 2. An email is flagged as Phishing when its score reaches 3 or more. The three example emails classify as Phishing, Legitimate, and Phishing.

---

## Skills Demonstrated
- Data analytics for cybersecurity  
- Threat trend visualisation  
- Basic anomaly detection logic  
- Text classification fundamentals  
- Python automation and scripting  

---

## Repository Structure
```
├── Army_cyber_projects.ipynb   # Jupyter notebook with all implementations
├── README.md                    # Portfolio documentation
└── requirements.txt             # Python dependencies
```

---

## How to Run
1. Clone the repository:
   ```
   git clone https://github.com/ojeofafrica/Army-cyber-projects.git
   cd Army-cyber-projects
   ```
2. Install dependencies:
   ```
   pip install pandas numpy matplotlib
   ```
   Or install from the requirements file:
   ```
   pip install -r requirements.txt
   ```
3. Run the notebook:
   ```
   jupyter notebook Army_cyber_projects.ipynb
   ```

---

## Future Improvements
- Integrate real network data sources  
- Apply machine learning for advanced anomaly detection  
- Build an interactive cyber dashboard with Streamlit  

---

## Contact
**Author:** Ephraim Ojinkeya  
**Email:** onyedikachi.ephraim60@gmail.com  
**LinkedIn:** https://www.linkedin.com/in/ephraim-ojinkeya-136a7a287/  
**GitHub:** https://github.com/ojeofafrica
