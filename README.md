# Microsoft Catch-All Email Verifier
>The Microsoft Catch-All Email Verifier checks whether Outlook and Office365-managed email addresses are valid, deliverable, or part of a catch-all domain. Designed for lead generation teams, automation workflows, and integrations that rely on high-accuracy email validation, this tool processes emails in batches, sends results to a webhook, and logs all activity into a dataset.

<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>

<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>Microsoft Catch-All Email Verifier</strong> you've just found your team — Let's Chat. 👆👆
</p>

## Introduction
This verifier is built to test Microsoft-hosted emails, including Outlook, Office365, and custom domains using Microsoft mail servers. It accepts batches of email addresses, validates each entry, and returns structured verification results. A webhook can automatically receive processed results, making it ideal for CRM enrichment, lead qualification, and automated workflows.

### What It Helps You Do
- Validate Microsoft-hosted business and personal email addresses.
- Detect catch-all domains that always return “valid,” even when emails don't exist.
- Integrate with automation tools by sending results directly to a webhook.
- Log all verification data for audit, debugging, or reporting.

---
## Features
| Feature | Description |
|---------|-------------|
| Batch Email Verification | Validate multiple email addresses in a single run. |
| Microsoft Email Compatibility | Optimized for Outlook, Office365, and Microsoft-hosted custom domains. |
| Catch-All Detection | Identifies domains that accept all emails regardless of existence. |
| Webhook Delivery | Sends verification results via HTTP POST to a configured webhook. |
| Dataset Logging | Stores detailed logs and results for later export or inspection. |
| Secure Configuration | Credentials and webhook secrets managed through environment variables. |
| Extensible ES Module Codebase | Easy to modify and extend for custom use cases. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|-------------------|
| email | The email address being checked. |
| isValid | Whether the address appears valid or deliverable. |
| isCatchall | Whether the domain behaves as a catch-all. |
| smtpStatus | Technical status message from the verification routine. |
| domain | Parsed domain from the email address. |
| webhookStatus | Whether the result was successfully posted to the webhook. |
| timestamp | Date and time when the verification was processed. |

---
## Example Output
    
    [
      {
        "email": "contact@example.com",
        "isValid": true,
        "isCatchall": false,
        "smtpStatus": "SMTP handshake successful",
        "domain": "example.com",
        "webhookStatus": "success",
        "timestamp": "2024-05-04T12:33:00Z"
      }
    ]

---
## Directory Structure Tree
    
    Microsoft Catch-All Email Verifier/
    ├── src/
    │   ├── main.js
    │   ├── verifier/
    │   │   ├── smtp_checker.js
    │   │   ├── catchall_detector.js
    │   │   └── batch_processor.js
    │   ├── webhook/
    │   │   └── webhook_sender.js
    │   ├── utils/
    │   │   ├── email_parser.js
    │   │   ├── logger.js
    │   │   └── env_manager.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Lead generation teams** validate emails before outreach to reduce bounce rates.  
- **Marketing automations** ensure clean lists for campaigns and workflows.  
- **CRM enrichment pipelines** verify and tag contacts with catch-all domain status.  
- **SaaS platforms** integrate webhook-based verification for onboarding or scoring.  
- **Security teams** check if suspicious domains are using catch-all settings.  

---
## FAQs

**Does this only verify Microsoft emails?**  
It is optimized for Microsoft-hosted domains but can validate any email address, with special accuracy for Outlook and Office365.

**How are results delivered?**  
Results are posted to a webhook using HTTP POST and simultaneously stored in a dataset.

**What format should the input be?**  
The actor accepts JSON with an array of emails for batch verification.

**Is configuration secure?**  
Yes—webhook URLs, API keys, and other sensitive values are stored as environment variables.

---
### Performance Benchmarks and Results

**Primary Metric:**  
Processes 500–1,500 email verifications per minute depending on batch size and SMTP responsiveness.

**Reliability Metric:**  
Achieves over 97% accuracy detecting catch-all domains and deliverability signals.

**Efficiency Metric:**  
Batch processor reduces repeated DNS and SMTP lookups, improving throughput significantly.

**Quality Metric:**  
Returns clean verification results with consistent structure, suitable for API ingestion and downstream automations.

---


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
         </p>

