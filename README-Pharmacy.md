# Pharmacy Automation

A pharmacy operations project by **Muhammed Henna**. It covers two related tasks. The pharmacy bots handle product requests, checkout, delivery, and staff operations. The supplier claim workflows read statement images and reconcile invoices and returns against purchase records. Both projects use **n8n** and **Microsoft SQL Server**. The C# desktop applications provide the operational screens for pharmacy staff.

## Contents

- [Architecture](#architecture)
- [Project files](#project-files)
- [Pharmacy bots](#pharmacy-bots)
- [Supplier claim reconciliation](#supplier-claim-reconciliation)
- [Desktop applications](#desktop-applications)
- [Setup and deployment](#setup-and-deployment)
- [Monitoring and troubleshooting](#monitoring-and-troubleshooting)
- [Acceptance tests](#acceptance-tests)
- [Data handling](#data-handling)

## Architecture

```mermaid
flowchart TB
    TG["Telegram customers, couriers, staff and suppliers"] --> BOT["n8n pharmacy workflows 01–17"]
    IMG["Supplier statement images"] --> OCR["n8n OCR and claim reconciliation"]
    BOT --> STATE[("workflow")]
    OCR --> STATE
    BOT -->|Reads pharmacy records| STOCK[("stock")]
    OCR -->|Reads purchase records| STOCK
    OCR --> REPORT["Word and Excel reports"]
    REPORT --> DESK["PharmacyBotAdmin"]
    DESK --> STATE
    SALES["PharmacySales or existing ERP"] -->|Saves sales and customers| STOCK
```

| Component | Responsibility |
| --- | --- |
| `stock` | Existing ERP and sales database. Contains catalog, unit, inventory, customer, employee, POS invoice, and purchase records. The n8n workflows read these records. |
| `workflow` | Bot-owned SQL database. Holds conversation state, checkout and order records, delivery tracking, Telegram profiles, complaints, procurement, policy publication metadata, and operational logs. The OCR cache is installed here separately. |
| Telegram | Three bot channels using the existing n8n credentials `Pharmacy Customers`, `Pharmacy Delivery`, and `Pharmacy Employees`. Supplier representatives use the staff bot after approval. |
| Search and AI | SearXNG supplies external search results. OpenRouter supplies the chatbot model, configured as GPT-4o mini in the reviewed workflows. Chroma stores the published policy index. The reviewed OCR export includes a Gemini configuration. |
| Desktop applications | `PharmacyBotAdmin` handles operational queues, approvals, reporting, and bot database setup. `PharmacySales` is a separate POS application that writes sales and customer records to `stock`. |

Some Admin actions edit ERP customer fields when the Windows account has the explicitly required permissions. Routine bot accounts should receive only the `workflow` roles and the `stock` reads required by their workflows.

## Project files

The project is distributed as separate packages. Extract them into separate folders to avoid mixing old and new copies.

| Package | Contents |
| --- | --- |
| [Pharmacy_Chat_Split_Workflows.zip](https://chatgpt.com/library?file_id=libfile_c89a620aefd881919cd4077774524132&account_id=personal) | `workflows/` with exports 01–17, `sql/` with install and verification scripts, `policy/` with the policy PDF and Chroma Compose fragment, and the n8n installer and linker. |
| [PharmacyBotAdmin_VisualStudio.zip](https://chatgpt.com/library?file_id=libfile_9f028076b77c8191ba1aff5b29cda1fc&account_id=personal) | Windows administration solution, its SQL setup resources, and the claim report interface. Open `PharmacyBotAdmin.sln`. |
| [PharmacySales_VisualStudio.zip](https://chatgpt.com/library?file_id=libfile_f7297a49431c8191a4c5848126703755&account_id=personal) | Windows point-of-sale solution and customer editor. Open `PharmacySales.sln`. |
| [pharmacy_ocr_error_logging.zip](https://chatgpt.com/library?file_id=libfile_9bb4b1a6593c8191be2135a00e8c6897&account_id=personal) | Docker and Windows Node.js OCR workflow exports with error logging, plus `ocr_error_logger.json`. |
| [PharmacyClaim_NodeJS_Test.zip](https://chatgpt.com/library?file_id=libfile_6e8303887d7c819180c033771b4c1aaf&account_id=personal) | Windows test launcher, local Excel service and test script, and `Install_Claim_OCR_Cache.sql`. Use the newer Windows workflow export from the OCR logging package if diagnostics are required. |

For a visual overview, see the [English project infographic](https://chatgpt.com/library?file_id=libfile_f8b26b4e145c81919424b27de4f85e85&account_id=personal).

## Pharmacy bots

### Customer journey

1. The customer sends a message or taps a Telegram button. Workflow 01 records the update and directs it to the appropriate workflow. A choice is checked against the saved session and question before it is applied.
2. The bot looks for each requested item in SQL Server. On a miss, it can try names returned by SearXNG and use AI-generated spelling candidates where configured. A suggested name must match a catalog row before it can become an order line.
3. The bot narrows the selection by dosage form, strength, pack size, and available sale units. It asks for missing details and retains quantities explicitly supplied by the customer. Unfinished items can be resumed or removed.
4. The customer can edit the cart, combine matching product and unit lines, and maintain separate orders. Checkout collects the required contact and delivery details and can reuse a saved Telegram profile. Location sharing and an alternate WhatsApp number are optional. The customer can review the proposed address and saved details before submission. The bot links a saved Telegram identity to an ERP customer when the phone number uniquely identifies the customer, and leaves ambiguous links for review.
5. Checkout uses the catalog sale price and the selected unit conversion, stores the quoted prices, and creates a preparation request. Delivery tracking, feedback, complaints, and pharmacist review can continue in the same bot.

The bot provides general medical information and can refer a question to a pharmacist. It uses the active product to interpret related follow-up questions. A general health question can be routed independently. Policy answers use passages from a reviewed PDF index in Chroma.

### Delivery and staff operations

- A submitted order appears in **Awaiting Preparation** in PharmacyBotAdmin. Workflow 13 checks ERP invoices on a schedule. It can link a uniquely matching pending ERP invoice by saved reference or by customer and invoice lines. An ambiguous match remains available for staff review and explicit linking.
- An eligible courier sees available, assigned, and completed orders. Accepting an available order in Telegram opens a **pickup request**. Pharmacy staff confirm pickup and dispatch in PharmacyBotAdmin. The customer receives dispatch details after that confirmation, including the courier phone if recorded.
- Order updates can include the order and invoice references, items and prices, and the timeline. A matched final ERP invoice supports the completion update. Disappearance from the pending table alone does not establish completion. Return and cancellation are separate outcomes. Delivered orders can receive a rating or complaint.
- Staff review courier and supplier registrations, manage Telegram account links, reply to complaints, and update operational queues. A courier approval can produce a welcome message. Customer data and courier access are tied to their respective records and permissions.
- Supplier representatives submit available products through the staff bot. Workflow 15 reuses the catalog search in 09. Confirmed items can be evaluated for replenishment. Unrecognized or uncertain items go to staff review before ordering.

### Replenishment calculation

Use the last **three completed calendar months**, with each month displayed separately. Calculate net sales from sales quantities and returns, using `Sales_details.insert_date` for sales and `update_date` for returns. Convert quantities to the primary product unit before comparing them with the pharmacy store's on-hand balance. The target is the average monthly net sales over the three months, counting months with no activity as zero. On the newer purchasing path, subtract recorded open purchase quantities before generating a new requirement.

```text
Suggested quantity = round up(max(0, monthly average - on hand - recorded open quantity))
```

For example, monthly net sales of 12, 18, and 15 give an average of 15. With 9 on hand and 2 already on order, the suggested quantity is 4 primary units. Confirm stock scope, unit conversions, and outstanding purchases when deploying against a different ERP installation.

### Workflow map

| ID | Workflow | Input → output |
| --- | --- | --- |
| 01 | Customers - Telegram Router | Telegram message or callback → deduplicated customer update, routed action, and final reply or next step. |
| 02 | Customers - Customer Input | Customer update → normalized message or validated saved choice, with recognized customer actions processed. |
| 03 | Customers - Checkout Routing | Message and checkout context → contextual confirmation, checkout continuation, or handoff to 12. |
| 04 | Customers - Pharmacist Intake | Direct or classified request → pharmacist question, follow-up route, or handoff to 10 or 11. |
| 05 | Customers - Product and Intent Routing | Message and session → product, policy, medical, or general route. Calls 07 or 09 where appropriate. |
| 06 | Customers - Cart | Cart command → list, quantity change, item removal, or separate-cart action. |
| 07 | Customers - Policy Search | Policy question → grounded response from the active Chroma collection or a fallback response. |
| 08 | Customers - Telegram Reply and Log | Reply and choices → Telegram message, interaction buttons, and outbound log. |
| 09 | Customers - Product Search and Selection | Product query and earlier choices → matched items, the next disambiguation step, or a request to verify the name or provide a photo. |
| 10 | Customers - Medical Inquiry | General or drug-related question → scoped general information or pharmacist review. |
| 11 | Customers - Product Alternatives | Alternative request → candidates checked against the inventory or referred for review. |
| 12 | Customers - Delivery Checkout | Cart and recipient details → validated, priced preparation order and confirmation. |
| 13 | Delivery - Reconciliation and Notices | Scheduled scan of ERP and queued events → delivery links, status transitions, and Telegram notices. Also sends queued complaint replies and courier welcome messages. |
| 14 | Delivery - Courier Telegram | Courier Telegram action → eligibility check, order lists, pickup request, or recorded delivery action. |
| 15 | Staff and Suppliers - Telegram | Staff commands, supplier messages, or scheduled work → registration, catalog lookup, purchase processing, or outgoing messages. |
| 16 | Policy - Chroma Index | Manual run with reviewed policy passages → validated Chroma collection and active policy publication. |
| 17 | Pharmacy Workflow Errors | Error event or scheduled queue check → SQL failure or queue-health record for investigation. |

## Supplier claim reconciliation

### Processing flow

1. Put original statement images into a claim folder and add a marker with a name beginning with `_READY`. Start the workflow from its n8n chat entry.
2. The workflow identifies the supplier and statement period. In the Docker workflow, `vendor.txt` is available for supplier-code fallback. The Windows test export has a narrower SQL vendor gate for codes **29 and 38**.
3. The workflow looks for a saved OCR result using a derived page key. New images go through OCR and JSON validation. After a successful save, a processed image can be renamed with a `done_` prefix. A later run can reuse the database result instead of requesting OCR again.
4. Pages are aggregated and compared with `stock.dbo.purchase_header`. The SQL lookup scopes the records by supplier and dates. The Docker export can read a three-day post-period window and marks those rows as grace-period candidates.
5. The report groups matches, amount differences, and entries present on only one side. It includes a summary and detail by invoice or return notice. The Docker path generates a local Word report and can generate Excel through the report service, with Google Drive upload when configured.

### Matching rules

| Case | Docker workflow behavior |
| --- | --- |
| Ordinary invoice | Match by normalized document number. An absolute amount difference of up to **EGP 5** is classified as exact under the project rule. Above EGP 5 and up to EGP 10 is a small difference. Above EGP 10 is a large difference. |
| Supplier 29 | Prefix `20` to the claim document identifier before comparison. This applies to invoice numbers and to the return notice when it is the selected identifier. |
| Return | When a return notice is present, use the notice as the document identifier for the return. Exact return matches require zero difference. Other matched returns are grouped by the EGP 10 threshold. |
| Missing or unclear record | Report entries found only in the claim or only in purchases. Review unreadable notice numbers, ambiguous results, and uncertain full or partial returns against the original document. |

The **Windows Node.js test export** uses an older comparison implementation in which an exact match means a zero difference. Use the Docker export to test the EGP 5 invoice tolerance and the return notice matching rules described above.

### Runtime variants

| Setting | Docker | Windows Node.js test |
| --- | --- | --- |
| OCR export | `pharmacy_claim_reconciliation_docker.json` | `pharmacy_claim_reconciliation_nodejs.json` |
| Input root | `/data/captures` inside the container | `D:/Captures/NodeJsTest` |
| Report folder | `/data/captures/Reports` | `D:/Captures/NodeJsTest/Reports` |
| Excel service | `http://excel-service:8000/generate` | `http://127.0.0.1:8000/generate` |
| Result files | Local Word report and Excel when the service is configured | Local TXT and Excel |
| Error log | Shared logger in that n8n project | Shared logger in the Windows n8n project |

The Excel request sends `output_filename`, `summary`, and `sheets`. The Docker validator accepts the supported file response or a valid JSON success response for the expected shared output path. Sheet names must match the workbook template. A representative Docker filename is `29_IBN SINA_06092026_03102026.xlsx`, using supplier code, supplier name, and the statement period in day-month-year order.

## Desktop applications

| Application | Daily use |
| --- | --- |
| **PharmacyBotAdmin** | Run database setup and checks, bind SQL account roles, manage customer and Telegram records, review courier and supplier registrations, handle complaints, view and merge preparation orders, link invoices, approve pickup, reassign couriers, handle returns or cancellations, review replenishment, and open claim reports. |
| **PharmacySales** | Enter items by product code, choose the unit and expiry batch in the grid, set quantity, manage customers, and save or finalize invoices. Use **Insert** in the product grid to advance to the next entry row. |

PharmacyBotAdmin reads employee credentials from `stock.dbo.Employee` for application sign-in. The database connection itself uses the current Windows identity. The **Claims** tab filters reports by supplier and period, and shows matched invoices, unregistered invoices, matched and unmatched returns, and charts. The default report folder is `D:\Captures\Reports`. Set `ClaimReportsDirectory` in the Admin app configuration if the files are elsewhere. Reconciliation views prefer readable results from Word and can fall back to Excel.

PharmacySales uses `Settings.txt` with `DB: stock`. A customer ID greater than zero saves to `Sales_delivery_header` and `Sales_delivery_details`. Customer ID zero saves directly to `Sales_header` and `Sales_details`. Finalizing a pending invoice uses its saved customer and store, records `class = 2`, and removes the pending rows after a successful transfer in the same transaction. Verify `sale_unit_change`, table constraints, and inventory behavior against the test ERP before enabling production writes.

## Setup and deployment

### 1. Prepare SQL Server and the desktop tools

1. Use a SQL Server instance with the existing `stock` database. Prepare a test copy of `stock` before validating the sales application or seeing how the ERP handles invoice finalization.
2. On Windows, install Visual Studio's **.NET desktop development** workload and the **.NET Framework 4.8 targeting pack**. Extract each solution, set its WinForms project as the startup project, and rebuild. For each application, configure the `Settings.txt` shipped with the executable.

   ```text
   server name: YOUR_SQL_SERVER
   DB: workflow
   ```

   Use `DB: workflow` for PharmacyBotAdmin and `DB: stock` for PharmacySales.
3. In PharmacyBotAdmin, open the **workflow Database** tab. Check read access to the required `stock` tables, use **Install or Update**, and then verify the schema. Installation creates or upgrades the bot database objects.
4. Bind the SQL Server logins used by n8n to the appropriate workflow roles in the same tab. An n8n credential uses a **SQL Server login**, not an `Employee` username. For workflows that access both databases, use `workflow` as the initial catalog and grant the required read permissions on the referenced `stock.dbo.*` objects to that login. The Windows installer account and the n8n service login must be checked separately.
5. The OCR cache has its own script, `Install_Claim_OCR_Cache.sql`, in the Windows test package. Have the database administrator apply it to `workflow` through the approved SQL deployment process. Confirm `dbo.ClaimOcrPageCache`, `dbo.ClaimOcrPageGet`, and `dbo.ClaimOcrPageSave` exist, and grant the OCR login the required procedure execution and purchase-table read access. The reviewed Admin installer does not include this standalone OCR migration.

Common workflow account mappings include:

| Purpose | Role in `workflow` |
| --- | --- |
| Customer and medical bot | `PharmacyDeliveryBot` and `PharmacyMedicalBot` |
| Delivery reconciliation and operational error logging | `PharmacyDeliverySyncRole` |
| Courier bot | `PharmacyCourierBotRole` |
| Staff and supplier bot | `PharmacyStaffTelegramRole` |
| Policy publishing | `PharmacyPolicyPublisher` |
| Desktop delivery desk and medical review | `PharmacyDeliveryDeskRole` and `PharmacyMedicalReviewer` as appropriate |

### 2. Prepare services and n8n credentials

- Use Docker for the self-hosted n8n deployment. The Windows OCR test launcher pins n8n **2.47.7** and the test package specifies **Node.js 24**. Check import compatibility when using a different build.
- Configure the public HTTPS webhook URL for Telegram. Create the three Telegram credentials with the exact names used by the installer. Keep one active Telegram trigger per bot.
- Create the Microsoft SQL credentials for the relevant roles and configure OpenRouter, the OCR model credential, and Google Drive if used. Test both `workflow` access and the cross-database `stock` queries.
- Allow n8n to reach the SearXNG JSON search endpoint used by the workflow. Check the container hostname and port from n8n's network. Configure the reverse-geocoding service used by 12 if using text resolution for shared locations.
- Run Chroma from the included `policy/compose.chroma.yml` or connect the configured equivalent. The included fragment expects an external Docker network named `pharmacy-rag`, a persistent volume, and Chroma reachable as `http://chroma:8000`. Connect n8n to the same network. Review **Policy PDF Passages** in 16 when changing the PDF, run 16 manually, and test 07 after publishing the verified index.

### 3. Import and link the pharmacy workflows

Run the installer from the extracted package root, where `Install-Pharmacy-n8n.ps1` and `workflows/` are next to each other. Review the downloaded script. If Windows marks the reviewed script as blocked, unblock it before launching it under your normal policy.

```powershell
Unblock-File -LiteralPath .\Install-Pharmacy-n8n.ps1
.\Install-Pharmacy-n8n.ps1
```

The helper prompts for an n8n API key if `N8N_API_KEY` is absent. It maps the Telegram credentials by name, uses the actual IDs for **Call** nodes, and assigns Workflow 17 as the error handler. It updates existing workflows by exact name. SQL, model, and other credentials still need to be verified or assigned where no existing binding can be preserved.

- Use `-Container` when the container name differs from `n8n_docker`.
- Use `-Publish` after checking credentials for a new deployment. Use `-PublishExisting` to publish updated links in an existing deployment. Use `-ApplyPackage` when intentionally replacing older workflow definitions with the package definitions.
- For a manual import, remap each **Call** node, validate the three trigger credentials, and select **17 - Pharmacy Workflow Errors** under **Settings → Error workflow** for 01–16. Publish the customer router, courier and staff bot triggers, and delivery reconciliation after testing. Workflow 16 is run manually. Enable 17's periodic trigger if queue checks are wanted.

### 4. Deploy OCR and its logger

1. Choose the Docker or Windows test export. Bind SQL and the model credentials. Check that the runner can read input images, rename processed copies, and write to the configured report directory.
2. On Docker, mount the host capture folder at `/data/captures` and share the report folder with the Excel service. Set n8n's file-access restrictions to allow the required capture paths. Verify the mount and write access separately for n8n and the Excel service.
3. For the Windows test, use the supplied `excel-service.cjs` and `start-n8n.cmd`. You can run `node .\test-excel.cjs` against the service before attempting the whole OCR flow. Use copies of source images in the test folder.
4. Import `ocr_error_logger.json` into the same n8n project as the OCR workflow. Run **Initialize Error Table** once, then select **OCR Error Logger** in the OCR workflow's **Settings → Error workflow**. Repeat on the other server if the two variants run on separate instances.
5. Run a sample claim containing a known invoice, a return, and an unmatched entry. Verify the report files and then point PharmacyBotAdmin at the same report location.

## Monitoring and troubleshooting

| Symptom | Where to look |
| --- | --- |
| The Telegram bot does not reply | Verify the active trigger and published version. In 01, follow the incoming update, the SQL update claim, and the call to 02. Check that the bot's credential points to the intended Telegram bot. |
| `EXECUTE permission was denied` | Check the SQL account on the failing node. For `PharmacyDeliveryReconcile` use the synchronization account and its role. For `PharmacyCourierDeskBot` check the courier account and its role. A working connection does not prove procedure permissions. |
| An installer object is missing or a collation conflict occurs | Use **Verify Schema** in the latest Admin build and inspect the first failed installer stage. Check the database and SQL Server names before running the update again. |
| The customer does not receive a delivery update | Check invoice-to-order linking, the mapped Telegram chat, pickup or final invoice state, and the notice claim/send/acknowledgement steps in 13. An ambiguous link needs review. |
| OCR reports `Could not find stored procedure 'undefined'` | Check that the OCR SQL nodes are configured for a query invoking the expected procedures, and that the OCR cache schema exists on the connected server. |
| OCR returns incomplete or invalid JSON | Inspect the failed page and retry outcome. Check `pharmacy_ocr_execution_errors` in n8n Data Tables and resolve blocked claims before approving output. |
| Excel returns HTTP 400, a missing sheet, or a file access error | Compare the payload sheet names with the template. Verify the response type expected by the variant and confirm that the actual service process can write to the configured folder. |
| A report is missing from the Admin Claims tab | Verify the report folder, the supplier and period selectors, and the existence of a readable Word or Excel report for that period. |

The workflow exports enable saving failed executions. Review n8n **Executions** for the execution ID and node. Workflow 17 records pharmacy failures in SQL, while OCR uses the separate **pharmacy_ocr_execution_errors** data table. A workflow that handles a failure and continues can finish with a successful execution status while leaving a diagnostic record. Error Trigger and manual-run history are separate sources. Check the instance's retention policy for execution records.

## Acceptance tests

| Test | Expected result |
| --- | --- |
| Request two items with explicit units and strengths | Both items are routed separately; the requested form, strength, and unit are preserved where unambiguous. |
| Tap an expired choice or replay the same update | The old choice does not change a newer session; processing reuses the saved update state where applicable. |
| Edit a cart line, then start a separate order | Only the selected cart changes. Checkout uses the quantity and unit confirmed for that cart. |
| Submit checkout with a missing phone or address | The bot requests the missing field and saves the preparation order only after required information is complete. |
| Link a pending ERP invoice, accept it as courier, then approve pickup in Admin | The customer receives the preparation update when linked and the dispatch update after staff approval. A receipt or completion notice follows the recorded final state. |
| Send a medical follow-up and a complaint | The drug question uses the current product when relevant. The complaint is visible to staff and the reply goes to the original chat. |
| Submit a known product and an unknown item as an approved supplier | The known item uses catalog and restock calculations. The unknown item appears for staff review. |
| Reconcile an invoice difference of EGP 5, an EGP 6 difference, and a missing notice in Docker | The first is classified as exact under the project rule, the second as a small difference, and the missing notice is available for review. |
| Re-run an OCR claim whose pages were saved | The workflow retrieves cached OCR for the saved pages. |
| Trigger a controlled error in a test execution | The failed execution is inspectable. A linked automatic failure produces a record in the relevant error handler. |

## Data handling

- Keep tokens, API keys, SQL passwords, connection strings, and live customer or supplier records out of package exports and public screenshots. Use credentials or deployment-specific secret settings.
- Treat Telegram identifiers, contact details, addresses, locations, and order history as operational customer data. Use sample contacts and anonymized statement images for demonstrations.
- Limit pharmacist review and staff approvals to the accounts assigned those responsibilities. Review medicines and claim discrepancies through the designated human review process before making decisions that depend on them.
- Back up `stock` and `workflow` before an upgrade. Preserve the Chroma data volume and the reports folder if they are needed for recovery. Use a test environment before running destructive resets or validating ERP writes.
