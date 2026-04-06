1. Agentic Natural Language Query (F-05)
Our Moat: Chat with your finance data securely. 

Instead of writing complex SQL or PowerBI dashboards, users can ask: "Which SaaS subscriptions renew in 30 days?".

How it works: We use LangGraph to manage the agent's memory and tool-calling capabilities.

Security First: Before the prompt hits Claude, Microsoft Presidio intercepts the query, tokenizes vendor names (e.g., Atlassian → [VENDOR_A]) and exact amounts (e.g., ₹1,42,340 → [AMOUNT_MED]). The LLM reasons over tokens, and the middleware resolves them back into real data before showing the user.
+1

2. Smart OCR & Categorization (F-03)
No more manual data entry. 
+1

How it works: Users upload a receipt (e.g., AWS Bill). We use Unstructured.io to clean and parse the document layout, which is then passed to Claude Vision.

Classification: A local ML pipeline (TF-IDF + Logistic Regression) trained on historical seeded data forces categorization rules (e.g., AWS is always 'Cloud Infrastructure') ensuring 100% accuracy on known vendors.

3. Multi-Signal Anomaly Detection (F-06)
Stop duplicate payments and unapproved vendors before they hit the ledger. 
+2

Every invoice passes through our Celery-powered anomaly pipeline:

Outlier Detection: PyOD runs an Isolation Forest model to catch abnormal invoice amounts based on historical vendor velocity.
+2

Fuzzy Duplicate Check: Levenshtein distance matching catches double-submitted Jira bills.
+1

Automated Action: Critical anomalies auto-trigger a Microsoft Teams webhook notification for the CFO.
+1

4. Cash Flow Forecasting (F-04)
See around the corner.

Using NeuralProphet (Deep Learning time-series forecasting), we project the 90-day cash position.
+2

Known Regressors: The model doesn't just guess; it uses known future events (like an upcoming ₹12L software renewal on May 10th) as deterministic inputs.
+2

CFO Narrative: Claude generates a 3-sentence, boardroom-ready summary of the cash position, highlighting critical floor breaches.