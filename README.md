# 📌 Lead Enrichment & Prioritization Automation  

This project automates the process of capturing new leads, enriching their data, prioritizing them based on business rules, and notifying the sales team when a high-value lead is detected. By automatically classifying leads and initiating follow-up, it ensures faster response times and helps sales teams focus on the most important opportunities first.  

---

## 🔄 **Workflow**  

### 🎯 Lead Enrichment & Prioritization Workflow  
**Description:**  
This workflow captures new lead data from a form, enriches it with company information, determines lead priority, and routes them accordingly. High-priority leads trigger real-time notifications and personalized email outreach.  

![Lead Enrichment Workflow](lead-enrichment-automation-workflow.png)  

**Steps:**  
1. **Trigger (Webhooks by Zapier):**  
   - Catches incoming data from a Youform submission.  

2. **Formatter by Zapier:**  
   - Extracts the email domain from the lead’s email address.  

3. **Apollo (via Webhook):**  
   - Fetches company information (e.g., industry, company size, revenue) based on the email domain.  

4. **Paths:**  
   - Splits the workflow into two branches: High Priority Leads and Low Priority Leads.  

---

### 🏆 High Priority Leads Path  
1. **Path Conditions:**  
   - Checks if the lead meets the high-priority criteria (e.g., company size, role, budget).  

2. **Airtable:**  
   - Creates a new lead record in the High Priority table.  

3. **Slack:**  
   - Sends an instant notification to the sales team with lead details.  

4. **ChatGPT (OpenAI):**  
   - Generates a tailored, personalized email to engage the lead.  

5. **Gmail:**  
   - Sends the email to the lead automatically, saving the sales team time.  

---

### ⏳ Low Priority Leads Path  
1. **Path Conditions:**  
   - Identifies leads that do not meet high-priority criteria.  

2. **Airtable:**  
   - Adds the lead record to the Low Priority table for future nurturing campaigns.  

---

## 📝 **How It Works Together**  

- **Lead Capture:** All new form submissions flow directly into this automation.  
- **Data Enrichment:** Apollo provides key insights for prioritization.  
- **Lead Qualification:** Paths separate high-value opportunities from the rest.  
- **Instant Action:** Sales teams are notified immediately when a high-priority lead appears, ensuring quick engagement.  
- **Automated Follow-Up:** Personalized emails are sent instantly, reducing response lag.  

This end-to-end system improves lead management efficiency and ensures that top prospects are engaged first.  

---

## 💡 **Notes & Tips**  
- Regularly review and update your priority criteria to ensure they align with business goals.  
- Add additional enrichment steps if more data points are needed for better prioritization.  
- Consider connecting Airtable to a CRM for deeper tracking and analytics.  
- Monitor Slack notifications to avoid missing high-value opportunities.  

---

📂 Download the full documentation here:  
[**README.md**](README.md)  
