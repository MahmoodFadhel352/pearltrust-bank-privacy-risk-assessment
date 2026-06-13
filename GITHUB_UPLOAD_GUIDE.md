# How to Upload This Project to GitHub

## Option 1 - Easiest method: Upload through the GitHub website

### Step 1: Create a new repository

1. Go to GitHub and sign in.
2. Click the **+** button in the top-right corner.
3. Click **New repository**.
4. Repository name suggestion:

```text
pearltrust-bank-privacy-risk-assessment
```

5. Description suggestion:

```text
Fictional GRC/privacy portfolio project covering data mapping, DPIA screening, privacy risk assessment, and control recommendations for a small bank.
```

6. Set the repository to **Public** if you want employers to see it.
7. Tick **Add a README file** only if you are not uploading the provided README.md. If you upload the provided README.md, you can leave this unticked.
8. Click **Create repository**.

### Step 2: Upload the files

1. Open the repository.
2. Click **Add file**.
3. Click **Upload files**.
4. Drag and drop these files:

```text
README.md
GITHUB_UPLOAD_GUIDE.md
pearltrust_micro_bank_privacy_risk_assessment.pdf
pearltrust_micro_bank_privacy_risk_assessment.docx
pearltrust_micro_bank_risk_register.xlsx
```

5. Scroll down to **Commit changes**.
6. Commit message suggestion:

```text
Add fictional bank privacy risk assessment portfolio project
```

7. Click **Commit changes**.

### Step 3: Make the repo look professional

After upload, check that the README appears nicely on the repository homepage. The PDF should be easy to find near the top of the file list.

Recommended repository topics:

```text
grc, gdpr, privacy, risk-assessment, data-protection, dpia, compliance, cybersecurity
```

To add topics:

1. Open the repo.
2. Click the gear icon next to **About** on the right side.
3. Add the topics above.
4. Save changes.

## Option 2 - Upload using Git commands

Use this if you are comfortable with Git Bash or terminal.

```bash
git clone https://github.com/YOUR-USERNAME/pearltrust-bank-privacy-risk-assessment.git
cd pearltrust-bank-privacy-risk-assessment
```

Copy the project files into the folder, then run:

```bash
git add .
git commit -m "Add fictional bank privacy risk assessment portfolio project"
git push
```

## How to add it to your CV

Use this under Projects:

```text
Data Protection Risk Assessment - Fictional Banking Scenario
- Created a GRC/privacy portfolio project for a fictional small bank, covering data inventory, ROPA-style records, DPIA screening, risk scoring, retention planning, and control recommendations.
- Identified key privacy risks related to KYC documents, third-party vendors, automated credit decisions, access control, retention, CCTV, and breach response.
- Produced a structured report and Excel-based risk register aligned with GDPR-style data protection principles.
```

## How to describe it in an interview

Say:

```text
I created a fictional privacy risk assessment for a small bank to practice GRC and data protection work. I mapped the personal data the bank processes, created a ROPA-style register, screened for DPIA triggers, scored privacy risks using likelihood and impact, and recommended controls such as access reviews, vendor due diligence, retention rules, breach response procedures, and privacy notices.
```
