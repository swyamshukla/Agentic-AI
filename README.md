# Python Email Agent ✉️🤖

A secure, modular, and developer-friendly Python agent engineered to construct and dispatch human-readable, beautifully structured emails to shared contacts and stakeholders. Built entirely on standard Python libraries (`smtplib`, `email.mime`, `ssl`), requiring **zero mandatory external dependencies**.

---

## 🌟 Key Highlights

- **User-Friendly Interface Options**:
  - 🖥️ **Interactive Terminal Wizard**: Live address validation, multi-line body entry, attachment checks, and email preview.
  - 🌐 **Zero-Dependency Web UI**: Modern, responsive browser application served on `http://127.0.0.1:8080` via standard library `http.server`.
  - ⚡ **Scriptable CLI**: Direct flags for shell scripting, cron jobs, and CI/CD pipelines.
- **Human-Readable Content & Templates**: Built-in executive status report and meeting summary generators outputting both clean plain text and responsive HTML.
- **Secure SMTP Configuration**: Seamless STARTTLS and Direct SSL support across major email providers (Gmail, Outlook/Office 365, Yahoo, SendGrid, Mailgun, Amazon SES).
- **Standards-Compliant Construction**: Built using `smtplib`, `email.mime`, and RFC 5322/2047 formatting for plain text, rich HTML alternatives, and file attachments.
- **Security & Injection Defense**: Built-in protection against SMTP header injection (CRLF validation), zero credential hardcoding, masked logging, and TLS enforcement.
- **Diagnostics & Error Handling**: Differentiates authentication failures (with specific App Password guidance), DNS/connection timeouts, and rejected recipients.
- **Internationalization (i18n)**: Native UTF-8 support for non-ASCII subjects, names, and body text, with multilingual CLI prompts in **English**, **Spanish**, **French**, **German**, and **Hindi**.
- **Offline Mock SMTP Server**: Includes a local test server (`scripts/local_smtp_server.py`) to test sending and receiving emails locally without internet or external accounts.
- **Agentic AI Ready**: Ready-to-use action/tool wrapper for autonomous agents (LangChain, AutoGen, CrewAI, or standalone loops).
- **Built-in Feedback Mechanism**: Collects user experience ratings and bug reports locally or via GitHub issue templates.

---

## 🏗️ Architecture Overview

```
Agentic-Ai-EPAM/
├── email_agent/
│   ├── __init__.py           # Package exports (EmailAgent, SMTPConfig, etc.)
│   ├── agent.py              # Core EmailAgent dispatching & SMTP connection logic
│   ├── builder.py            # EmailMessageBuilder (MIME, attachments, headers, i18n)
│   ├── cli.py                # Interactive wizard, CLI parser & command dispatcher
│   ├── config.py             # SMTPConfig dataclass, .env parser, provider presets
│   ├── feedback.py           # Feedback logger & interactive review mechanism
│   ├── i18n.py               # Multilingual translations (en, es, fr, de, hi)
│   ├── security.py           # Header sanitization, email validator, credential masking
│   ├── templates.py          # Human-readable status report & meeting notes generators
│   └── web.py                # Zero-dependency browser Web UI (http.server)
├── examples/
│   ├── basic_send.py         # Minimal 10-line sending script
│   ├── provider_presets.py   # Presets for Gmail, Outlook, SendGrid, etc.
│   └── agentic_workflow.py   # AI agent telemetry & executive report workflow
├── scripts/
│   └── local_smtp_server.py  # Standalone local mock SMTP server for offline testing
├── tests/
│   ├── test_agent.py         # Mocked SMTP transmission & error handling tests
│   ├── test_builder.py       # MIME multipart, attachment & UTF-8 tests
│   ├── test_config.py        # Configuration loading & preset resolution tests
│   ├── test_feedback.py      # Feedback storage and retrieval tests
│   ├── test_security.py      # CRLF injection and email validation tests
│   ├── test_templates.py     # Template generation & HTML formatting tests
│   └── test_web.py           # Web UI REST API & endpoint tests
├── .github/ISSUE_TEMPLATE/   # Issue templates for bugs and feature requests
├── .env.example              # Configuration template for SMTP credentials
├── run_agent.py              # CLI entry point script
├── setup.py                  # Package installation file
└── README.md                 # Project documentation
```

---

## 🚀 Quick Start

### 1. Installation

The agent runs on Python 3.8+ with **no external dependencies** needed for core execution.

```bash
# Clone the repository
git clone https://github.com/swyamshukla/Agentic-Ai-EPAM.git
cd Agentic-Ai-EPAM

# Optional: Install as an editable package
pip install -e .
```

### 2. Configure SMTP Credentials

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Edit `.env` with your provider details:

```ini
# Preset provider (gmail, outlook, yahoo, sendgrid, mailgun, ses, local)
SMTP_PROVIDER=gmail

# Credentials
SMTP_USERNAME=your-email@gmail.com
SMTP_PASSWORD=your-16-char-app-password

# Sender Details
SMTP_SENDER_NAME=Agent Support
SMTP_SENDER_EMAIL=your-email@gmail.com
```

> ⚠️ **Important Security Note**: `.env` is automatically ignored in `.gitignore`. Never commit passwords or app tokens into version control.

---

## 💻 Usage Interfaces

### Mode 1: Zero-Dependency Web UI (Browser)

Launch the modern browser application:

```bash
python3 run_agent.py --web
```
Open **`http://127.0.0.1:8080`** in your browser. Features:
- Compose emails with recipient, CC, BCC, subject, and body.
- Toggle between plain text and rich HTML alternative.
- Auto-populate built-in human-readable templates (Status Report, Meeting Notes).
- One-click **"⚡ Test Connection"** to verify SMTP connectivity.
- Attach local files with automatic MIME-type detection.
- Submit user ratings and feedback directly from the browser.

---

### Mode 2: Interactive Terminal Wizard

Run without arguments for an interactive command-line experience:

```bash
python3 run_agent.py
```

*Wizard Features:*
1. Automatically detects `.env` credentials or prompts interactively.
2. Live RFC 5322 email validation for recipients.
3. Multi-line body input (finish with `.` on its own line or `Ctrl+D`).
4. Attachment file verification.
5. Formatted preview and explicit confirmation (`y/N`) before sending.

---

### Mode 3: Scriptable Command-Line (CLI)

Trigger emails from scripts, terminal pipes, or CI/CD pipelines:

```bash
# Basic send
python3 run_agent.py --to "teammate@example.com" \
                     --subject "Weekly Status Update" \
                     --body "Hi team, all deliverables were achieved on time."

# Using human-readable template
python3 run_agent.py --to "manager@example.com" \
                     --template status_report \
                     --priority high

# With file attachments, CC, and priority
python3 run_agent.py --to "client@example.com" \
                     --cc "manager@example.com" \
                     --subject "Q3 Financial Statement" \
                     --body-file "reports/q3_summary.txt" \
                     --attachment "reports/q3_sheet.csv" \
                     --priority high

# Direct provider override
python3 run_agent.py --provider outlook \
                     --smtp-user "user@company.com" \
                     --smtp-pass "SecretPass" \
                     --to "colleague@company.com" \
                     --subject "Sync Meeting" \
                     --body "See you at 3pm."
```

---

### Mode 4: Programmatic Python API

Integrate `EmailAgent` directly into Python applications or autonomous agents:

```python
from email_agent import EmailAgent, format_status_report

# 1. Initialize (loads settings from .env automatically)
agent = EmailAgent()

# 2. Generate human-readable content
subject, plain_body, html_body = format_status_report(
    project_name="Core Database Migration",
    status="Healthy",
    highlights=["0 downtime achieved", "Latencies reduced by 24%"],
    next_steps=["Decommission legacy read replicas next Tuesday"],
)

# 3. Dispatch
result = agent.send_email(
    to="stakeholder@example.com",
    subject=subject,
    body=plain_body,
    html_body=html_body,
    priority="high",
)

if result.success:
    print(f"Delivered! Message ID: {result.message_id}")
else:
    print(f"Error: {result.message} - {result.error_details}")
    if result.friendly_tip:
        print(f"Troubleshooting Tip: {result.friendly_tip}")
```

---

## 🌐 SMTP Provider Setup Guides

| Provider | Host | Port | Encryption | Auth Requirements |
| :--- | :--- | :--- | :--- | :--- |
| **Google Gmail** | `smtp.gmail.com` | 587 | STARTTLS | Requires **App Password** (2-Step Verification must be enabled). |
| **Gmail (SSL)** | `smtp.gmail.com` | 465 | Direct SSL | Requires **App Password**. |
| **Microsoft Outlook / 365** | `smtp.office365.com` | 587 | STARTTLS | Ensure SMTP AUTH is enabled on your Microsoft 365 tenant. |
| **Yahoo Mail** | `smtp.mail.yahoo.com` | 587 | STARTTLS | Requires Yahoo **App Password** from Account Security. |
| **Twilio SendGrid** | `smtp.sendgrid.net` | 587 | STARTTLS | Username is literal string `apikey`, password is API Key. |
| **Mailgun** | `smtp.mailgun.org` | 587 | STARTTLS | Domain SMTP credentials from Mailgun dashboard. |
| **Amazon SES** | `email-smtp.<region>.amazonaws.com` | 587 | STARTTLS | Dedicated SES SMTP credentials from AWS IAM console. |
| **Local Debug Server** | `localhost` | 1025 | None | Built-in test server (`scripts/local_smtp_server.py`). |

### Generating a Google App Password (Gmail):
1. Navigate to [Google Account Security](https://myaccount.google.com/security).
2. Enable **2-Step Verification**.
3. Open [App Passwords](https://myaccount.google.com/apppasswords).
4. Create an App Password (name it "Email Agent").
5. Copy the 16-character code into your `SMTP_PASSWORD` setting.

---

## 🛠️ Offline Testing with Local Mock SMTP Server

Need to test without internet or live email accounts? Use the built-in mock SMTP server:

```bash
# Terminal 1: Start local mock SMTP server (listens on localhost:1025)
python3 scripts/local_smtp_server.py --port 1025

# Terminal 2: Send email using the 'local' preset
python3 run_agent.py --provider local \
                     --to "colleague@company.internal" \
                     --subject "Offline Test" \
                     --body "This email was captured completely offline!"
```
The server will intercept and print all headers, plain text content, and attachment payloads to the console.

---

## 🤖 Agentic AI Integration Pattern

In autonomous multi-agent frameworks (LangChain, AutoGen, CrewAI, or standalone loops), `EmailAgent` acts as a reliable **dispatch tool**:

```python
from email_agent import EmailAgent

class OperationsAIOrchestrator:
    def __init__(self):
        self.email_tool = EmailAgent()

    def handle_incident(self, service_name: str, incident_data: dict, on_call_email: str):
        # 1. Synthesize clear, human-readable communication
        subject = f"[P1 Alert] Service Disruption: {service_name}"
        body = (
            f"Dear On-Call Engineer,\n\n"
            f"An anomaly was detected in service '{service_name}'.\n\n"
            f"Diagnostics:\n"
            f"- Latency Spike: {incident_data.get('latency_ms')}ms\n"
            f"- Error Rate: {incident_data.get('error_rate')}%\n"
            f"- Timestamp: {incident_data.get('time')}\n\n"
            f"Automated remediation has been initiated. Please verify status.\n\n"
            f"Sincerely,\nOperations AI Agent"
        )

        # 2. Securely dispatch email
        return self.email_tool.send_email(
            to=on_call_email,
            subject=subject,
            body=body,
            priority="high",
            custom_headers={"X-Incident-ID": incident_data.get("id", "000")},
        )
```

See [examples/agentic_workflow.py](examples/agentic_workflow.py) for a complete runnable simulation.

---

## 🔒 Security Best Practices

1. **Header Injection Prevention**: All subject lines, sender names, recipient strings, and custom header values are strictly validated for CRLF (`\r`, `\n`) sequences via `sanitize_header_value()` to prevent mail header injection.
2. **Credential Masking**: Secrets are automatically masked (e.g. `ab********yz`) during logging and preview generation.
3. **Transport Encryption**: Strict enforcement of SSL/TLS certificate validation using Python's `ssl.create_default_context()`.
4. **Restricted File Permissions**: When creating `.env` interactively on POSIX systems, file permissions are restricted to `0600` (read/write only by file owner).

---

## 🌍 Internationalization (i18n)

The agent supports multiple languages for CLI interaction and error explanations:

| Code | Language | Command Example |
| :--- | :--- | :--- |
| `en` | English (Default) | `python3 run_agent.py --lang en` |
| `es` | Spanish (Español) | `python3 run_agent.py --lang es` |
| `fr` | French (Français) | `python3 run_agent.py --lang fr` |
| `de` | German (Deutsch) | `python3 run_agent.py --lang de` |
| `hi` | Hindi (हिन्दी) | `python3 run_agent.py --lang hi` |

Full RFC 2047 UTF-8 encoding ensures that non-ASCII names (e.g. `Éléonore Martin`), accents, emoji (`🚀`), and multilingual scripts display accurately across all email clients.

---

## 🧪 Testing & Verification

Run the built-in diagnostic connection check:

```bash
python3 run_agent.py --test-connection
```

Run the unit test suite covering MIME construction, injection defense, preset configurations, and mocked SMTP communication:

```bash
python3 -m unittest discover tests
```

---

## 💬 Feedback Mechanism & Community

We welcome user suggestions, bug reports, and provider experience logs.

### Submit Feedback via CLI:
```bash
python3 run_agent.py --feedback
```
This stores structured logs locally under `feedback/feedback_log.json`.

### GitHub Issues & Community:
- Report a Bug: Use [.github/ISSUE_TEMPLATE/bug_report.md](.github/ISSUE_TEMPLATE/bug_report.md)
- Request a Feature: Use [.github/ISSUE_TEMPLATE/feedback_feature_request.md](.github/ISSUE_TEMPLATE/feedback_feature_request.md)

---

## 📄 License

This project is licensed under the MIT License.
