# AI-Powered Automated Outreach Scheduling

This workflow automates the research, personalization, and delivery of cold outreach emails by combining Google Gemini's AI capabilities with Google Sheets and Gmail.

## Return on Investment (ROI)

### 1. Time Efficiency
Manual research and personalized drafting typically take 10 to 15 minutes per lead. This workflow completes the entire process in under 60 seconds per lead. For a volume of 500 leads per month, this saves approximately 100 hours of manual labor.

### 2. Cost Reduction
At an average SDR hourly rate of 25 USD, manual outreach costs roughly 2,500 USD per 500 leads. This workflow costs less than 10 USD in API credits for the same volume, representing a 99 percent reduction in operational costs.

### 3. Increased Conversion
Generic templates have low response rates. By using real-time website scraping and AI analysis, each email includes a unique hook based on the prospect's current business activities, significantly increasing the likelihood of a positive response.

## Demo
The following screenshot illustrates the node structure and logic flow within n8n:

![n8n workflow overview](n8n.png)

## Requirements

To run this workflow, you need the following:

1. n8n Instance: Self-hosted or Cloud version.
2. Google Cloud Project: Enabled APIs for Google Sheets and Gmail.
3. Google Gemini API Key: For the AI Chat Model node.
4. Google Spreadsheet: Must contain headers for id, first_name, last_name, company_name, email, website, and status.

## How to Use the Workflow

1. Import the JSON:
Download the workflow.json file. In n8n, click on the menu and select Import from File.

2. Configure Credentials:
- Google Sheets OAuth2 API: Connect your Google account and select the document ID of your lead list.
- Gmail OAuth2 API: Connect the account you wish to send outreach from.
- Google Gemini API: Enter your API key in the Google Palm/Gemini credential section.

3. Setup Google Sheets:
Ensure your sheet name matches the SheetName parameter in the Google Sheets nodes. The workflow is configured to look for a sheet titled Lead Lists.

4. Adjust the Prompt:
Open the Outreach Prompt node to customize the Our Company section with your specific product name and solution details.

5. Activate the Trigger:
The Schedule Trigger is currently set to an interval. Adjust this to your preferred frequency (e.g., once per hour or once per day) to manage your daily email sending limits.

6. Clean Data and Parsing:
The workflow includes two Code nodes. One cleans HTML from scraped websites to reduce token usage, and the other parses the AI JSON response to ensure the Gmail node receives clean text for the subject and body.

7. Test:
Run the workflow manually for one row to ensure the personalization logic meets your quality standards before activating the automation.