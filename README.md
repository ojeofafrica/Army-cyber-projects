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

data = pd.DataFrame({"traffic": np.random.normal(100, 30, 100)})
data["anomaly"] = data["traffic"] > 150
print(f"Detected {data['anomaly'].sum()} anomalies")
```

## 2. Cyber Threat Trend Dashboard
**Goal:** Visualise monthly variations in key cyber threat categories.

**Tech Stack:** `Python`, `Matplotlib`, `Pandas`

**Highlights:**
- Analyses simulated threat incident data (Phishing, Ransomware, DDoS).
- Produces trend visualisations for strategic decision-making.
- Useful for cyber risk reporting and situational awareness.

```python
data = {
    "Month": ["Jan", "Feb", "Mar", "Apr", "May", "Jun"],
    "Phishing": [35, 42, 50, 47, 55, 60],
    "Ransomware": [20, 22, 25, 30, 28, 33],
    "DDoS": [10, 15, 14, 20, 18, 25],
}
```

## 3. Phishing Detection Analysis
**Goal:** Identify phishing intent from email text using keyword-based filtering.

**Tech Stack:** `Python`, `Regex`, `Text Classification`

**Features:**
- Detects common phishing terms (e.g., “urgent”, “verify”, “account”).
- Demonstrates a foundation for NLP-based phishing classifiers.
- Shows logic for scoring and flagging suspicious content.

```python
phishing_keywords = ["urgent", "verify", "login", "password", "account"]
def is_phishing(email_text):
    return any(k in email_text.lower() for k in phishing_keywords)
```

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
└── sample_outputs/              # (Optional) Visuals or charts
```

---

## How to Run
1. Clone the repository:
   ```
   git clone https://github.com/<yourusername>/Army_cyber_projects.git
   cd Army_cyber_projects
   ```
2. Install dependencies:
   
   pip install pandas numpy matplotlib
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
**LinkedIn:** https://www.linkedin.com/in/ephraim-ojinkeya-136a7a287?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_contact_details%3BSy1Q5zvsQTmqsn44xYRk5w%3D%3D 
**GitHub:** github.com/ojeofafrica 
