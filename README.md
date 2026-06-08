# 📧 Job Application Sender

Automate your job application process by sending personalized emails with your resume attached to multiple recruiters or hiring managers.

## ✨ Features

* Send personalized emails to multiple recipients
* Attach resume automatically
* Dynamic subject lines
* Dynamic email content
* Uses environment variables for security
* CSV-based recipient management
* Gmail SMTP support
* Delay between emails to reduce spam detection

---

## 📂 Project Structure

```text
Job-Application-Sender/
│
├── job_application_sender.py
├── recipient.csv
├── resume.pdf
├── .env
├── requirements.txt
└── README.md
```

---

## 🚀 Prerequisites

Before running this project, make sure you have:

* Python 3.10 or higher installed
* A Gmail account
* Gmail App Password enabled

---

## 📥 Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Job-Application-Sender.git
cd Job-Application-Sender
```

---

## 🐍 Step 2: Create Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / Mac

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 📦 Step 3: Install Dependencies

Install required packages:

```bash
pip install -r requirements.txt
```

If requirements.txt is not available:

```bash
pip install python-dotenv
```

---

## 🔑 Step 4: Create Gmail App Password

### Enable Two-Step Verification

1. Open Google Account Settings.
2. Go to Security.
3. Enable 2-Step Verification.

### Generate App Password

1. Search for "App Passwords" in Google Account.
2. Create a new app password.
3. Copy the generated password.

⚠️ Do NOT use your normal Gmail password.

---

## ⚙️ Step 5: Create `.env` File

Create a file named `.env` in the project root.

Example:

```env
SENDER_EMAIL=yourgmail@gmail.com
EMAIL_PASSWORD=your_gmail_app_password

SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587

YOUR_NAME=Your Name

RESUME_FILE_PATH=resume.pdf
RECIPIENTS_CSV_PATH=recipient.csv

EMAIL_SUBJECT_TEMPLATE=Application for {job_title} Position - {your_name}
```

---

## 📄 Step 6: Add Your Resume

Place your resume in the project directory.

Example:

```text
resume.pdf
```

If your resume has a different name, update:

```env
RESUME_FILE_PATH=YourResume.pdf
```

---

## 👥 Step 7: Create Recipient List

Create a file named:

```text
recipient.csv
```

Format:

```csv
Name,Email,Title,Company
John,john@example.com,Software Engineer,Google
Jane,jane@example.com,Data Analyst,Microsoft
Alex,alex@example.com,Frontend Developer,Amazon
```

### CSV Fields

| Column  | Description             |
| ------- | ----------------------- |
| Name    | Recruiter or HR Name    |
| Email   | Recipient Email Address |
| Title   | Job Title               |
| Company | Company Name            |

---

## ▶️ Step 8: Run the Project

```bash
python "job application sender.py"
```

or

```bash
python job_application_sender.py
```

---

## ✅ Expected Output

```text
🚀 Starting Job Application Sender...

✅ Successfully logged in to SMTP server.

📫 Preparing email 1/3 for Google...
✅ Successfully attached: resume.pdf
✅ Email sent successfully to john@example.com

⏳ Waiting for 10 seconds before next email...

🎉 All emails have been processed. Script finished.
```

---

## 🛠 Common Errors

### Error: Email credentials not found

Check your `.env` file.

---

### Error: Could not read CSV file

Verify:

* recipient.csv exists
* Column names match exactly:

```csv
Name,Email,Title,Company
```

---

### Error: Could not connect to SMTP server

Verify:

* Gmail App Password is correct
* Two-Step Verification is enabled

---

### Error: Attachment file not found

Verify:

```env
RESUME_FILE_PATH=resume.pdf
```

and ensure the file exists.

---

## 🔒 Security Notes

Never upload:

```text
.env
```

to GitHub.

Create a `.gitignore` file:

```gitignore
.env
venv/
__pycache__/
```

---

## 📜 License

This project is open-source and available under the MIT License.

---

## 👨‍💻 Author

Ashok Suthar

GitHub: https://github.com/YOUR_USERNAME
