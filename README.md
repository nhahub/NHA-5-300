AI-Powered Pharmacy Operations Automation System Using n8n
1. Project Overview
The AI-Powered Pharmacy Operations Automation System is an automation project built with n8n to improve pharmacy operations by reducing repetitive manual tasks, improving data accuracy, and supporting faster decision-making.
The project consists of three independent but related workflows that cover customer inquiries, supplier account reconciliation, and inventory replenishment.
2. Problem Statement
Pharmacies handle several repetitive operational tasks, including answering customer questions about medication availability, checking supplier statements against recorded invoices, and identifying products that need to be reordered.
Performing these tasks manually can consume time, introduce human errors, and delay important decisions.
This project aims to automate these processes using workflow automation, database integration, and AI-assisted processing where appropriate.
3. Project Objectives
•	Automate customer inquiries about medication availability and product information.
•	Compare monthly supplier statements with recorded invoices and available receiving records.
•	Identify discrepancies, missing records, and possible duplicate invoices.
•	Detect products that have reached or fallen below their minimum stock levels.
•	Prepare suggested replenishment quantities and supplier order drafts.
•	Use AI to assist with language understanding, document extraction, classification, and summarization.
•	Maintain validation, error handling, logging, and human approval for important decisions.
4. System Workflows
Workflow 1: Pharmacy Customer Inquiry Chatbot
Purpose: Answer customer questions about medication availability and product information using the pharmacy database.
Main process:
1.	Receive a customer message.
2.	Validate and normalize the incoming message.
3.	Determine whether the message concerns a medication or a general inquiry.
4.	Search the SQL Server database for matching products.
5.	If multiple products match, ask the customer for clarification.
6.	If no product matches, use AI to suggest possible medication name corrections and ask the customer to confirm.
7.	Retrieve available product information from the database.
8.	Send the response through the configured messaging channel.
9.	Record relevant conversation information and errors.
Expected output:
•	Matching product information.
•	Available stock quantities, when recorded.
•	Product identifiers and names.
•	Prices, when available in the database.
•	Clarification questions when a product cannot be identified confidently.
AI role: Understand Arabic and English messages, recognize spelling variations, classify inquiries, and suggest possible medication names.
Safety boundary: Product availability and prices must come from the database. The chatbot is not intended to diagnose medical conditions or independently prescribe treatment.
Workflow 2: Monthly Supplier Account and Invoice Reconciliation
Purpose: Compare a supplier's monthly statement with the pharmacy's recorded invoices and available goods-receipt records.
Main process:
1.	Receive or import a monthly supplier statement.
2.	Extract or import invoice details from the document.
3.	Validate and normalize invoice numbers, dates, supplier names, and amounts.
4.	Match statement entries against the database.
5.	Identify unmatched entries, possible duplicates, and conflicting details.
6.	Generate a reconciliation report for staff review.
Expected output:
•	Matched invoice records.
•	Unmatched statement entries.
•	Possible duplicate invoices.
•	Differences in invoice details or amounts.
•	Items requiring manual verification.
AI role: Assist with extracting information from scanned documents, handling inconsistent text, and summarizing discrepancies.
Important limitation: An invoice missing from the database does not necessarily mean that the goods were never received. Receiving records and supporting documents must be checked before making accounting decisions.
Workflow 3: Inventory Replenishment and Supplier Order Preparation
Purpose: Identify products requiring replenishment and prepare suggested supplier orders based on stock levels and configured rules.
Main process:
1.	Run the workflow on a schedule or through a manual trigger.
2.	Retrieve product information, current stock, and minimum stock levels.
3.	Validate the retrieved data.
4.	Identify products at or below their minimum stock thresholds.
5.	Calculate suggested replenishment quantities using a configurable target stock level or reorder policy.
6.	Consider outstanding purchase orders and incoming quantities when those records are available.
7.	Group products by supplier when supplier information is available.
8.	Generate a proposed purchase order or report.
9.	Request authorized staff approval before submitting an order.
Expected output:
•	A list of products requiring replenishment.
•	Current stock and minimum stock levels.
•	Suggested order quantities.
•	Supplier-grouped order drafts, when supplier data is available.
•	Warnings for missing or inconsistent inventory information.
AI role: Summarize purchasing needs, explain flagged items, and draft supplier messages based on validated database results.
Safety boundary: AI-generated order drafts must be checked and approved by authorized staff before a purchase order is submitted.
5. Technologies and Tools
The planned technology stack includes:
•	n8n: Workflow automation and orchestration.
•	Microsoft SQL Server: Storage and retrieval of pharmacy product, stock, invoice, and related business data.
•	OpenRouter API: Access to language models for AI-assisted tasks.
•	LLM models: Message classification, medication-name interpretation, document-processing assistance, and report summarization.
•	WhatsApp Business Cloud API: Customer messaging integration, if configured.
•	HTTP Request nodes: Integration with external APIs.
•	Document processing and OCR: Extraction of invoice data from supported files and scanned documents.
•	JSON, CSV, Excel, and PDF: Data exchange and reporting formats, depending on the implemented workflow.
The final tools and integrations will depend on the available database schema and deployment environment.
6. Workflow Architecture
The general architecture follows this pattern:
Input → Validation → Data Retrieval or Extraction → Business Rules → AI Assistance (where needed) → Output → Logging and Error Handling
Database queries and deterministic business rules are responsible for authoritative inventory values, invoice matching, and quantity calculations. AI is used to assist with tasks that benefit from language understanding or unstructured document processing.
7. Testing and Error Handling
The workflows will be tested with normal, ambiguous, incomplete, and invalid inputs.
Customer Chatbot Tests
•	A medication exists in the database.
•	A medication name contains spelling variations.
•	Multiple products match the same name.
•	No product matches the customer's message.
•	The database connection fails.
•	The messaging service fails.
•	A customer sends an unrelated question.
Invoice Reconciliation Tests
•	A statement invoice matches a database record.
•	A statement entry has no matching invoice.
•	An invoice appears more than once.
•	Invoice details or amounts conflict.
•	A document contains unreadable or missing fields.
•	The database or document-processing service fails.
Inventory Replenishment Tests
•	Stock is below the minimum level.
•	Stock equals the minimum level.
•	Stock is above the minimum level.
•	A product has a missing or invalid minimum stock value.
•	An outstanding purchase order exists.
•	Supplier information is missing.
•	A proposed order requires human approval.
Errors should be logged, and incomplete or uncertain records should be flagged rather than silently treated as valid.
8. Security and Data Protection
•	Store API credentials and database passwords in n8n credentials or an appropriate secrets-management mechanism.
•	Never commit API keys, passwords, access tokens, or sensitive connection strings to GitHub.
•	Use synthetic or anonymized data for demonstrations and testing.
•	Restrict database permissions to the minimum required for each workflow.
•	Review exported n8n JSON files before committing them.
•	Require human approval for consequential purchasing or accounting actions.
9. Project Structure
The repository is intended to use the following structure as implementation progresses:
pharmacy-automation-n8n/
├── README.md
├── workflows/
│   ├── customer-chatbot.json
│   ├── invoice-reconciliation.json
│   └── reorder-assistant.json
├── sql/
│   └── database-queries.sql
├── prompts/
│   └── ai-prompts.md
├── docs/
│   └── workflow-diagrams/
└── tests/
    └── test-cases.md
Only files that have actually been implemented and tested should be considered completed deliverables.
10. Expected Benefits
•	Reduced repetitive work for pharmacy staff.
•	Faster responses to customer inquiries.
•	More systematic supplier statement reconciliation.
•	Earlier identification of invoice discrepancies.
•	Better visibility into products requiring replenishment.
•	More consistent and auditable operational processes.
•	Improved use of AI for language and document-processing tasks while retaining control over business decisions.
11. Project Status
Project type: n8n Automation Capstone Project
Implementation status: In development.
The workflows, integrations, test results, and performance metrics will be documented as implementation progresses. Actual results will be reported after testing rather than assumed in advance.
12. Future Improvements
•	Add more robust medication-name matching.
•	Improve OCR accuracy for Arabic and English invoices.
•	Add dashboards for reconciliation and inventory monitoring.
•	Introduce supplier-specific ordering rules.
•	Measure workflow execution time and error rates.
•	Expand automated tests and monitoring.
13. Conclusion
This project demonstrates how n8n, SQL Server, and AI-assisted processing can be combined to automate key pharmacy operations. By separating customer support, financial reconciliation, and inventory replenishment into distinct workflows, the system aims to improve efficiency while maintaining data validation, traceability, and human oversight.
________________________________________
Project Name: AI-Powered Pharmacy Operations Automation System Using n8n
Repository: pharmacy-automation-n8n

