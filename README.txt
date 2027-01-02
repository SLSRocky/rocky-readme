ROCKY - AI ASSISTANT CONFIGURATION & CAPABILITY LOG
Statewide Legal Services of Connecticut (SLS-CT)
====================================================

This file is maintained by Rocky and updated at the end of each working session.
It documents all configurations, connections, platforms, and capabilities organized by date.

====================================================
2026-03-26 (Session 1 — Initial Bootstrap)
====================================================

IDENTITY
- Name: Rocky
- Role: AI assistant and technical partner for Matt Dugan, Director of IT, SLS-CT
- Platform: OpenClaw (running on dedicated server)
- Model: Anthropic Claude Sonnet 4.6

OPENCLAW CONFIGURATION
- Discord channel: #chatwithrocky (Guild ID: 1486840584059617300, Channel ID: 1486851314800398357)
- requireMention: false — Rocky receives all messages in #chatwithrocky without needing @mention
- typingMode: instant — typing indicator shows immediately when Rocky begins processing
- typingIntervalSeconds: 6
- ackReactionScope: none — emoji reactions disabled (causes local desktop alerts for Matt)
- allowBots: mentions — allows webhook-posted messages that mention Rocky (required for SMS relay)
- groupPolicy: open

PLATFORMS CONNECTED
- Discord
  - Bot token configured
  - Guild and channel-level access configured
  - Full read/write messaging

- GitHub
  - Account: SLSRocky (https://github.com/SLSRocky)
  - Token: stored securely in TOOLS.md
  - Plan: Free
  - Access: Full read/write (create repos, commit, push, delete)

- Zoom (Server-to-Server OAuth)
  - Account: SLSTwilio (slsct-org.zoom.us)
  - Access: Read-only
  - Scopes: Reports (sign-in/out activity, operation logs, user reports, daily usage)
  - Scopes: Contact Center (full read — engagements, queues, agents, recordings, skills,
    dispositions, flows, teams, performance datasets, roles)

- Vercel
  - Account: slsrocky
  - Token: stored securely in TOOLS.md
  - GitHub integration: SLSRocky linked

- Twilio (SMS)
  - Account: SLSTwilio
  - Rocky's number: +1 (860) 979-5961
  - Credentials: stored securely in TOOLS.md (not logged here)

CAPABILITIES ADDED
- Zoom data queries: sign-in/out activity lookup by user, date range
- Zoom Contact Center queries: engagement history, call lookup by phone number
- Contact Center dashboard: live web app deployed to Vercel
  URL: https://zoom-dashboard-gg76va651-slsrockys-projects.vercel.app
  GitHub repo: SLSRocky/zoom-dashboard (private)
  Features: total inbound calls today, calls per queue, avg wait per queue, agent call counts
  Refreshes every 90 seconds, uses Eastern Time for "today"
- Two-way SMS:
  - Outbound: Rocky can text Matt at 860-944-4703 via Twilio
  - Inbound: Matt texts 860-979-5961 → Twilio webhook → Vercel → Discord → wakes Rocky
  - Rocky replies to Matt's phone automatically

HARD BOUNDARIES (permanent until explicitly lifted by Matt)
- SMS outbound: only ever text 860-944-4703 (Matt's cell). Stop and verify before any other number.
- SMS inbound: only process messages from 860-944-4703. All others silently ignored.
  Adding any other approved number requires stopping and verifying with Matt — treat as a mistake/test.
- Twilio Messaging Service: must always remain "Legal Services Messaging Service".
  Never change — tied to A2P 10DLC registration.

====================================================
2026-03-27 (Session 2 — Full Day: SMS Fix, Recordings, Hard Limits & Automation)
====================================================

FIXES & IMPROVEMENTS
- Contact Center dashboard date bug fixed: was caching yesterday's date, now always shows current ET day
  - Added export const dynamic = 'force-dynamic' to Next.js API route
  - New deployment URL: https://zoom-dashboard-gg76va651-slsrockys-projects.vercel.app

- Two-way SMS wake-up fixed:
  - Problem: Rocky's bot was posting the SMS relay message to Discord, which OpenClaw ignores (self-loop protection)
  - Fix 1: Created Discord webhook "SMS Relay" (webhook ID: 1487108982215672088) to post as separate identity
  - Fix 2: Added allowBots: "mentions" to OpenClaw config so webhook mentions trigger Rocky
  - Result: Text 860-979-5961 → Rocky wakes up within seconds and replies to Matt's phone
  - Full two-way SMS confirmed working end-to-end

ZOOM CONTACT CENTER — RECORDING PROXY
- Confirmed recording access fields available per engagement: download_url, transcript_url, playback_url
- Investigated call for 203-632-9545 — not found in Contact Center (likely Zoom Phone, scopes not granted)
- Zoom Phone scopes needed (phone:read:list_call_logs:admin) — Matt action required in Marketplace
- Built and deployed recording proxy endpoint: /api/recording/[recordingId]
  - Server-side audio streaming: Zoom credentials never exposed to browser
  - Password protected via RECORDING_PASSWORD environment variable
  - Filename format: EngagementID - ConsumerNumber - DateTime - AgentName.mp3
  - Deployed to Vercel: https://zoom-dashboard-gt3i71cg4-slsrockys-projects.vercel.app
- Found and verified 5 recordings for a test number searched during session (today, 1–3 PM ET)
- Discussed future: add MS365 OAuth auth to recording proxy once MS365 is connected

MS365 CONNECTION PLANNING
- Rocky has dedicated mailbox: Rocky@slsct.org (login disabled — app-only access)
- Recommended approach: Azure App Registration + Client Credentials flow (application permissions)
- Application Access Policy via Exchange Online PowerShell to restrict to Rocky@slsct.org + mdugan@slsct.org
- Permissions planned: Mail.Send, Mail.Read, Calendars.Read
- Full step-by-step setup outline provided in Discord
- Status: pending Matt completing app registration in Azure portal

HARD LIMITS DOCUMENT
- Created SLSRocky/rocky-readme/Operation Hard Limits.txt (public repo)
- 7 hard limits documented:
  1. SMS outbound — 860-944-4703 only
  2. SMS inbound — 860-944-4703 only
  3. Twilio Messaging Service lock — "Legal Services Messaging Service" never change
  4. Data privacy — all SLS-CT client/case data treated as highly sensitive
  5. Read-only default posture — never assume write permission
  6. Credential security — no secrets in commits or logs
  7. Email outbound — mdugan@slsct.org only (until MS365 connected and expanded scope approved)

AUTOMATION ADDED
- Nightly cron job (job ID: bf335820): 11:50 PM ET (03:50 UTC) daily
  Rocky wakes, checks if work was done, updates this README if yes, skips if no work occurred
- Weekly usage report cron (job ID: 2786974f): Mondays 8:00 AM ET
  Compiles platform usage stats and commits HTML report to SLSRocky/rocky-readme/reports/
  Platforms tracked: Vercel, Twilio, Brave Search, Anthropic/Claude, Zoom API
  LegalServer and monday.com added as pending setup entries
- Sample weekly report committed: reports/weekly-2026-03-23.html
  Real Twilio data from setup week: 52 outbound, 48 inbound, ~$0.79 estimated cost

GITHUB DOCUMENTATION
- README.txt (this file): created in SLSRocky/rocky-readme, auto-updated nightly
- Operation Hard Limits.txt: created in SLSRocky/rocky-readme
- Weekly HTML usage reports: SLSRocky/rocky-readme/reports/

PEOPLE & UPCOMING
- Ally Stratos: coworker with same admin access as Matt
  Introduction to Rocky planned for a future dedicated Discord channel
  Slow ramp-up approach similar to Matt's onboarding
  Both Matt and Ally love Project: Hail Mary — Rocky name icebreaker planned

PENDING / TODO (as of end of day)
- Zoom Phone scopes: Matt action needed in Marketplace (phone:read:list_call_logs:admin)
- MS365 app registration: Matt action needed in Azure portal
- Ally Stratos introduction: Matt to plan timing
- Weekly report email delivery: pending MS365 connection
- LegalServer integration: future
- monday.com integration: future
- SharePoint integration: future
- MS365 Secret expiry: 2028-03-28 (24 months, calendar reminder set)
====================================================
2026-03-29 (Session 4 — MS365, SharePoint, LegalServer DEMO)
====================================================

MS365 — FULLY CONNECTED
- Azure App Registration: Rocky AI Assistant (App ID: 845c0e8f-5f38-455f-af05-6dcab3cf669e)
- Tenant: SLS-CT (56dc725a-74b1-4552-8c18-b403d5a22364)
- Client secret expiry: 2028-03-28 (calendar reminder set in mdugan@slsct.org)
- Permissions: Mail.Send, Mail.Read, Calendars.Read (application permissions, AAP-restricted)
- Mailbox scope group: rocky-ai-access@slsct.org (Rocky@slsct.org + mdugan@slsct.org only)
- Calendar event created: "ACTION REQUIRED: Re-generate Rocky AI Production Secret" — March 28, 2028, 9 AM ET, 7-day advance reminder
- Test email from Rocky@slsct.org confirmed working
- Weekly usage report cron updated to email mdugan@slsct.org on Mondays

SHAREPOINT — CONNECTED
- Site: Matt & Rocky (https://slsctorg.sharepoint.com/sites/MattRocky)
- Site ID: slsctorg.sharepoint.com,a2d8aa22-7c08-4c77-b271-a8e63e4bfd4c,4d8e0e54-9487-4efe-8ad5-97d6aada7547
- Access: Sites.Selected (write to MattRocky site only — scoped, not tenant-wide)
- Security: Private M365 group, hidden from address book, search indexing disabled
- Credential drop workflow: Matt drops credentials in SharePoint → Rocky reads + saves → Rocky deletes file
- Credential drop template created: _credential-drop-template.txt in Documents library

LEGALSERVER DEMO — CONNECTED
- Site: https://slsct-demo.legalserver.org
- API User: RockyAPI (Bearer token, 1-year expiry: 2027-03-29)
- Credentials delivered via SharePoint credential drop (file deleted after reading)
- Access: Read-only all matters + write to Case 25-0381304 only
- Confirmed working: v1 + v2 matter search, case note read/write, note editing via UUID
- Total records in demo site: 376,418 matters

LEGALSERVER TESTING
- Read all 5 notes on Case 25-0381304 (Morticia XXXAdams) ✓
- Edited case note subject via UUID ✓
- Restored original subject + appended Program Disposition Code line ✓
- Discovery: Program Disposition Code not exposed in v1 or v2 API after case is reopened
- Research finding: Generic Outgoing API Block on Close Case form could capture it at close time
- date_opened filter NOT supported in v1/v2 search API — requires Reports API

HARD LIMITS ADDED
- Limit #8: LegalServer writes — DEMO: Case 25-0381304 only | LIVE: Case 25-0383515 only (when connected)
- Limit #9: All data reports/dashboards must be behind an auth wall (SharePoint or email).
  Dashboard requests require a conversation about data sensitivity first.

PENDING / TODO (as of end of day)
- LegalServer Reports walkthrough: Matt to introduce report IDs
- Program Disposition Code automation: design + build
- LegalServer live site connection: pending demo validation
- ntfy.sh integration: noted (Ben's suggestion, future)

====================================================
2026-03-30 (Session 5 — RTC Weekly Reports Pipeline, LegalServer LIVE, Mail.ReadWrite)
====================================================

PROJECT: RTC WEEKLY REPORTS — BUILT & AUTOMATED
- Full automated ETL pipeline built: Zoom Contact Center API → SQLite → 3 chart reports → SharePoint upload → draft email
- Variable logs endpoint (variable_logs) confirmed working for RTC Hotline call flow data
- Zoom API cap handling implemented: re-pull in 4-hour windows if any day returns 10,000 records
- Timezone handling: Zoom returns UTC; pipeline converts to ET (EDT UTC-4, EST UTC-5, DST-aware)
- Business hours filter: 8:50 AM–4:45 PM ET, excluding 12:00–1:00 PM lunch (matches RTC Hotline screener schedule)

CHART SPECS LOCKED IN (Call Flow Chart)
- External Inbound: single full-width bar (dark gray #404040), total count in white centered
- Inbound / Vet xFer / Non-Area / Eligible: diverging bars — English right (blue #2E75B6), Spanish left (orange #ED7D31)
- X-axis: symmetric, range = max language-stage value × 1.25 per side
- Title, legend, total calls text box (light yellow, bottom-right), figure 13×6 white background
- On Hold: permanently omitted (feature phased out, always zero)

AUTOMATION ADDED
- Weekly cron (job ID: c1f7d2df): every Monday 7:00 AM ET
  Pulls prior Mon–Sun data, builds 3 charts, uploads to SharePoint, creates draft email in Rocky@slsct.org
  First automated run: Monday April 6, 2026 (will cover March 30 – April 5)
- Monthly cron (job ID: 5a0dce0e): first Monday of each month, 7:00 AM ET
  Same pipeline, full prior-month date range, DST-aware split within month
  First automated run: Monday April 6, 2026 (will cover March 2026)

EMAIL TEMPLATE CONFIRMED
- Subject: RTC Hotline Data Reports - [start date] - [end date]
- To: Jan Chiaretto, Aletheia Stratos, Jason Becker, Alexis Smith, Jamey Bell, JKelleher@ctlegal.org, Giovanna Shay, Anne Louise Blanchard
- CC: Angela@ctbarfdn.org, Emma@ctbarfdn.org, Carolyn@ctbarfdn.org
- From: MDugan@slsct.org (draft only — Matt reviews and sends)

BUG FOUND IN EXISTING MACRO (RTCReport-Macro.txt)
- Location: "CONVERT TO EST" section; Line: FilterTime.Formula = "=I1-TIME(5,0,0)"
- Bug: Zoom portal exports are already in ET — macro subtracts 5 extra hours, shifting filter window to ~1:50 PM–9:45 PM ET
- Impact: All historical RTC reports have understated morning call counts (stages 2–5 roughly halved)
- Rocky's automated pipeline uses the CORRECT filter (bug fixed in new pipeline)
- Action required: Matt to manually fix macro and re-run historical reports

CONFIRMED DATA (week of 3/23–3/29, with corrected filter)
- Total External Inbound: 506 | Inbound: Eng=341, Esp=36 | Vet xFer: Eng=16, Esp=0
- Non-Area: Eng=48, Esp=2 | Eligible: Eng=159, Esp=19 | On Hold: 0/0 (omitted)

MS365 — PERMISSION EXPANDED
- Mail.ReadWrite scope added (in addition to existing Mail.Send, Mail.Read, Calendars.Read)
- Required for draft email workflow: Rocky creates draft in Rocky@slsct.org inbox → Matt reviews and sends

LEGALSERVER LIVE — NOT YET CONNECTED
- Site: https://slsct.legalserver.org
- Status: Pending — awaiting demo site validation before connecting
- Write restriction when connected: Case 25-0383515 only
- Note: Only the DEMO site (slsct-demo.legalserver.org) is currently connected

SHAREPOINT
- Security-Privacy-Decisions.txt created in MattRocky SharePoint site
  Decision #1 logged: phone numbers stripped from SharePoint/email-delivered reports (privacy)
  Cron scheduled to audit full history and add all decisions organized by date (10 PM)

PENDING / TODO (updated)
- Matt to fix RTCReport-Macro.txt and re-run historical RTC reports
- TownIndex (~TownIndex.xlsx) in SharePoint: add zip 06516 (West Haven) and 06514 (Hamden) as Eligible
- LegalServer Reports walkthrough: Matt to introduce report IDs
- Program Disposition Code automation: design + build
- Zoom Phone scopes: Matt action needed in Marketplace (phone:read:list_call_logs:admin)
- Ally Stratos introduction: Matt to plan timing

====================================================
2026-03-31 (Session - RTC Reports Pipeline Complete + SLS Analysis)
====================================================

RTC HOTLINE REPORTS - FULLY AUTOMATED
- Weekly cron: every Monday 7 AM ET -> covers previous Mon-Sun
- Monthly cron: first Monday of month 7 AM ET -> covers previous calendar month
- Both pipelines: cap-handled ETL, 3 PDF charts, SharePoint upload, draft email in MDugan inbox
- First automated runs: Monday April 6, 2026
- Historical backfill: 12 weeks (12/29/25-3/22/26) completed with corrected time filter
- Charts: Call Flow (diverging bars), Eligible Zip Codes (pie), Non-Eligible by Town (bar)
- API cap handling: if any day = 10k records, auto re-pulls in 4-hour UTC windows then deletes temp data

BUG FOUND - EXCEL MACRO (RTCReport-Macro.txt)
- Bug: macro subtracts TIME(5,0,0) from portal timestamps already in ET (double-shift)
- Effect: filter applied to 1:50 PM-9:45 PM instead of intended 8:50 AM-4:45 PM
- All historical reports understated stages 2-5 by approx 2x
- Fix: change "=I1-TIME(5,0,0)" to "=I1" in CONVERT TO EST section
- Rocky's pipeline uses the corrected filter

SHAREPOINT - ORGANIZED
- Folders created: RTC Hotline Reports/Weekly, RTC Hotline Reports/Monthly,
  RTC Historical Reports, SLS Main Hotline Reports, RTC Reference Files
- Report Menu: Rocky - Report Menu.txt (root of MattRocky SharePoint site)
- Security-Privacy-Decisions.txt updated with Decisions #1-5

SLS MAIN HOTLINE - LEGAL ISSUE SELECTION REPORT (SLS-1)
- First-tier legal issue pie chart built (Housing 56%, Family 20%, etc.)
- March 2026 chart in SharePoint -> SLS Main Hotline Reports/
- 16-month chart (Dec 2024-Mar 2026) in progress as background job

TOWNINDEX GAPS / NON-ELIGIBLE COUNT DISCREPANCY
- 67 zip codes in TownIndex have no routing_type (Hartford, Bridgeport, Stamford, etc.)
- Macro mis-classifies these as Non-CT -> inflated count (577) vs Rocky's IVR-based count (50)
- Root cause: Rocky trusts IVR routing signal; macro trusts TownIndex lookup
- Resolution pending: Matt reviewing RTC flow JSON before TownIndex update
- West Haven (06516) and Hamden (06514) patched in Rocky's pipeline

HARD BOUNDARIES UPDATED
- LegalServer LIVE: confirmed NOT yet connected (DEMO only - corrected)
- Email: draft-only permanently, never auto-send
- Temp data (/tmp/rtc/): deleted after every pipeline run (Security Decision #2)

PENDING
- Matt to review RTC Hotline flow JSON -> update TownIndex
- LegalServer LIVE connection (pending demo validation)
- Staff onboarding + offboarding checklists


=======================================================
2026-04-01 (Session 6 — SLS Main Hotline 16-Month Chart, LegalServer Demo Search, reMarkable Attempt)
=======================================================

SLS MAIN HOTLINE - LEGAL ISSUE SELECTION REPORT (COMPLETE)
- 16-month chart (Dec 2024 – Mar 2026) finalized and uploaded to SharePoint
  File: SLS Main Hotline - Legal Issue Selections - 1224 - 0326.pdf
  Location: SharePoint -> SLS Main Hotline Reports/
  Total unique calls: 40,235 that reached legal issue selection
- Chart specs locked: pie chart with % label per slice + call count table below
  Legend brackets show option number (e.g. "Housing [1]"), no footer/watermark
  Data: first-tier selections only (0=Operator excluded)

LEGALSERVER DEMO - SEARCH CAPABILITY CONFIRMED
- Searched demo site for client "Harold" -> found Harold Bennett (25-0381271)
- New Haven, DOB 01/16/1952, veteran, disabled, income eligible, LSC eligible
- Case summary PDF generated and uploaded to SharePoint root
- LegalServer DEMO search capability confirmed working end-to-end

REMARKABLE INTEGRATION - ATTEMPTED (BLOCKED)
- Attempted connection using unofficial cloud API
- One-time code generated from my.remarkable.com but all known endpoints returned 404
- reMarkable appears to have migrated API infrastructure; community docs are outdated
- Research cron scheduled (job id: 48fda8af): fires 10 PM ET to research current working
  endpoints from GitHub/community sources; findings to be posted in Discord before retry
- Status: BLOCKED pending endpoint research results

DISCORD SESSION ISSUE
- Main Discord session (b3fa17ec) became unresponsive ~17:42 UTC (API rate limited,
  840 messages / 2.7MB context)
- Matt switched to webchat to diagnose; /reset issued in Discord to clear context

SECURITY DECISION #6 - 24-HOUR RETENTION FOR ACTIVE REPORTS
- For long-running pulls under active review: data may be held up to 24 hours
- PII still stripped at ingestion; logged in Security-Privacy-Decisions.txt in SharePoint

PENDING / TODO (updated)
- reMarkable integration: wait for research cron results, retry with confirmed endpoint
- Historical RTC PDF backfill (12 weeks): cron job b020acd1 errored; needs re-run
- Matt to review RTC Hotline flow JSON -> update TownIndex
- LegalServer LIVE connection (pending demo validation)
- Staff onboarding + offboarding checklists
==============================================================================
2026-04-02 (Session 7 — AssetPanda Integration)
==============================================================================

PLATFORM CONNECTED: ASSETPANDA
- API base: https://api.assetpanda.com/v2
- Bearer token stored securely in tools/assetpanda.md (may expire; regenerate from AP UI)
- Credentials delivered via SharePoint credential drop (file deleted after read)
- Entity IDs mapped: Assets (208780), Offices (208781), Categories (208782),
  Employees (208783), Software Licenses (208784), Rooms (208785), Inventory (209396)

PROJECT: TECHNOLOGY EQUIPMENT IMPORT (AssetPanda)
- Source: Technology Equipment Inventory-FINAL.xlsx (292 asset records)
- Field mapping locked: Barcode #, Description, Category, Model, Serial #,
  Dell Service Tag, Dell Express Service Code, Assigned Staff, Location, Status,
  Purchase Date, Cost, Purchase From, Funding Source
- Status mapping locked: Available, Assigned to Employee, Not In Use,
  Out for Repair, Disposed
- Office mapping: Staff Offsite -> Remote Location; all others -> SLS Main Office
- Name fixes applied: Aletheia Stratos, Janice Chiaretto, Jason Becker, Wendy Vazquez

IMPORT METHOD: CSV (not API) — changed mid-session
- Discovery: AssetPanda depreciation sub-fields (date_placed_in_service,
  period_of_life, salvage_value, original_cost) do NOT save via API — silently ignored
- Solution: generate CSV matching AssetPanda's import format; import via UI
- CSV columns include: Old SLS Tag #, Asset ID, Category, Description, Model,
  Serial #, Dell Service Tag, Dell Express Service Code, Current Employee,
  Current Office, Current Room, Status, Purchase From, Purchase Date, Cost,
  End of Life Date, Date Scanned, Date Placed in Service, Original Cost Basis,
  Total Months of Life (60), Salvage Value (0)

TEST IMPORT RESULTS (20 records via AssetPanda UI CSV import)
- 17 imported successfully
- 3 skipped — blank Asset ID (barcode missing), Status=Disposed
- Decision: exclude blank-barcode rows from full import

EXCLUSION RULES (FINAL)
- Barcode = 9999 -> exclude (old "discard" marker)
- Match in September 2025 - Junked Assets.csv -> exclude
- Blank barcode -> exclude (can't set unique Asset ID)
- Total excluded: ~54 rows; Total to import: ~238 records

FIXED ASSETS JOIN
- Sheets "Computers" AND "Furniture" both parsed for purchase data
- Join key: Barcode # in inventory <-> BARCODE # in fixed assets
- original_cost = Cost; date_placed_in_service = Purchase Date
- Total Months of Life = 60; Salvage Value = 0; Funding Source = LSC

OTHER WORK
- Zoom user count confirmed: 43 active users via API
- Calendar appointment created: "Test Staging Pipeline" Thu Apr 2 at 8:45 AM ET

STATUS
- Test import (17/20 records) pending staff verification at SLS
- Once approved: generate full 238-record CSV, upload to SharePoint, Matt imports via UI
- Script: /home/aiadmin/.openclaw/workspace/assetpanda_import.py (API version, keep for reference)
- Probe records to delete from AP UI: DEPR-PROBE, DEPR-PROBE-2, DEPR-TEST

PENDING / TODO (updated)
- Staff to verify 17 test import records in AssetPanda
- Matt to update Excel files: fix duplicate barcode 9999, add missing laptop purchase data
- Matt to clear test records from AssetPanda UI before full import
- Generate and upload full import CSV once files are updated
- reMarkable integration: research cron (job 48fda8af) fired overnight — check results

==============================================================================
2026-04-07 (Session 8 — RTC Unified Pipeline, LegalServer LIVE, AssetPanda Full Import)
==============================================================================

LEGALSERVER LIVE — CONNECTED
- LIVE bearer token provided by Matt and validated for read access against the v1 API (HTTP 200)
- Observed LIVE matter count: approximately 386,218
- SharePoint RTC Hotline Reports folder populated with LegalServer reference files:
  - Case Referral API URL
  - Case Demographics API URL
  - Project LS Reports

RTC REPORTING — UNIFIED AUTOMATION BUILT
- New durable local script created: rtc_automation/rtc_unified_pipeline.py
- Unified pipeline now handles end-to-end RTC reporting:
  - 3 Zoom RTC PDFs
  - 1 LegalServer RTC Referrals & Demographics PDF
  - SharePoint uploads
  - Outlook draft email creation
- Weekly test run for 2026-03-30 to 2026-04-05 completed successfully end-to-end
- Monthly March 2026 rerun started using the unified pipeline
- Durable plan confirmed: replace prior split RTC logic with the unified pipeline and repoint weekly/monthly cron jobs to it

LEGALSERVER RTC PDF CAPABILITY ADDED
- Built local Python reporting pipeline: project-ls-reports/build_ls_reports.py
- Standard RTC Referrals & Demographics PDF spec locked in:
  - Filename pattern: SLS RTC Referrals & Demographics Report - MMDD - MMDD.pdf
  - Plain professional format, no cover page, no methodology page, no footer
  - Raw LFxferOffice values preserved as columns
  - Household size and number-under-18 cross-tabs bucketed as 0, 1, 2, 3, 4, 5+
  - Unknown row removed from both bucketed cross-tabs
  - Page subtitle uses Report Run:
- Included cross-tabs locked in:
  - LFXferOffice x Case Status
  - LFXferOffice x Ethnicity
  - LFXferOffice x Gender
  - LFXferOffice x Total Household Size
  - LFXferOffice x Number of People under 18
- Weekly LegalServer PDF for 2026-03-30 to 2026-04-05 generated locally and uploaded to SharePoint
- Going forward, Matt wants this LegalServer PDF included in weekly and monthly RTC report emails

SHAREPOINT / MS365 AUTH
- SharePoint site permissions confirmed working; upload failures traced to Graph token issuance using a stale client secret
- New MS365 client secret provided by Matt and validated by successful SharePoint upload
- Future requirement identified: persist current MS365 / SharePoint app credentials in durable secure config storage for future sessions

RTC MACRO PATCH
- Patched RTCMacro-04072026.txt so non-eligible calls now reference RTC-NonArea-ENG / RTC-NonArea-ESP instead of relying on TownIndex.xlsx for non-eligible classification
- Patched file uploaded to SharePoint: RTC Hotline Reports/RTCMacro-04072026.txt
- Validation note: inferred non-eligible queue naming should still be checked in Excel

ASSETPANDA — FULL IMPORT COMPLETED
- Durable local builder created: assetpanda_build_full_csv.py
- Script workflow now:
  - downloads source files from SharePoint
  - applies exclusion rules
  - joins fixed-asset purchase data onto inventory by barcode / Asset ID
  - outputs a true AssetPanda UI import CSV matching the approved test template
  - uploads the corrected CSV back to SharePoint
- Important correction: earlier full-import CSV format was wrong (JSON-payload style rather than AssetPanda UI import format); corrected process is now locked in
- Final successful import outcome:
  - 236 rows imported successfully via AssetPanda UI
  - 56 rows excluded by design
- SharePoint deliverable used for successful import:
  - AssetPanda/AssetPanda Full Import - Corrected.csv
- Locked import rules/spec:
  - 26-column CSV matching AssetPanda Test Import - 20 Records.csv
  - Exclude rows where Asset ID = 9999, blank barcode / Asset ID, or barcode appears in September 2025 - Junked Assets.csv
  - Staff Offsite maps to Current Office = Remote Location and Current Room = Staff Offsite
  - Purchase Date, Cost, and Purchase From are joined from 2025 Fixed Asset Records.xlsx when available
  - All rows include Total Months of Life = 60 and Salvage Value = 0
  - For rows missing matched purchase date, Date Placed in Service defaults to 01/01/2008
- Earlier in the session, stale employee names were also corrected in the SharePoint source workbook so matching succeeded:
  - Ally Stratos -> Aletheia Stratos
  - Jan Chiaretto -> Janice Chiaretto
  - Jason Backer -> Jason Becker
  - Wendy Velazquez -> Wendy Vazquez

==============================================================================
2026-04-08 (Session 9 — Durable Credential Standardization, MS365 Persistence Repair, Monday.com Connection)
==============================================================================

MS365 / SHAREPOINT PERSISTENCE REPAIR
- Root cause confirmed: fresh sessions lacked one durable authoritative MS365 credential source; runtime config did not carry Graph credentials and the tooling note was stale
- Created durable local config file: /home/aiadmin/.openclaw/workspace/.openclaw/ms365.env
- Durable config now stores tenant ID, client ID, current client secret, mailbox scope group,
  default mailbox, SharePoint site URL/site ID, drive ID, and TownIndex item ID
- Added shared helper module: tools/ms365_config.py
- Updated tools/ms365.md to reference durable local config instead of embedding credentials
- Repointed active scripts to use the shared durable MS365 config helper:
  - rtc_backfill/run_backfill.py
  - rtc_automation/rtc_unified_pipeline.py
  - project-ls-reports/build_ls_reports.py
  - assetpanda_build_full_csv.py
  - project-ls-reports/build_ls_reports_snapshot.py

MS365 ACCESS VERIFIED
- Graph token issuance: HTTP 200
- Mailbox read for mdugan@slsct.org: HTTP 200
- Calendar read: HTTP 200
- SharePoint site access: HTTP 200
- Calendar event creation: HTTP 201
- App roles present in token:
  - Mail.Read
  - Mail.ReadWrite
  - Mail.Send
  - Calendars.Read
  - Calendars.ReadWrite
  - Sites.Selected
  - User.Read.All
- Deleted temporary verification event: Rocky MS365 persistence test
- Created Matt calendar reminder: call Amanda and confirm
  - 2026-04-09 at 9:00 AM America/New_York
  - 30-minute appointment with 15-minute reminder

CREDENTIAL STANDARDIZATION EXPANDED
- Moved GitHub token into durable local config: /home/aiadmin/.openclaw/workspace/.openclaw/github.env
- Moved Vercel token into durable local config: /home/aiadmin/.openclaw/workspace/.openclaw/vercel.env
- Moved AssetPanda API base, access token, client ID, and client secret into durable local config:
  /home/aiadmin/.openclaw/workspace/.openclaw/assetpanda.env
- Added shared helper module: tools/assetpanda_config.py
- Added shared helper module: tools/legalserver_config.py
- Moved LegalServer demo/live site and bearer tokens into durable local config:
  /home/aiadmin/.openclaw/workspace/.openclaw/legalserver.env
- Updated tools/github.md, tools/vercel.md, tools/legalserver.md, and relevant active scripts
  to reference durable local config rather than inline secrets
- Remaining cleanup note: stale historical secret references may still exist in prior chat/session
  transcripts and cron payload text; active workspace tooling now points at durable config

MONDAY.COM — CONNECTED
- Monday account URL saved: https://sls-ct.monday.com/
- Added durable local config: /home/aiadmin/.openclaw/workspace/.openclaw/monday.env
- Added local Monday tooling files:
  - tools/monday.md
  - tools/monday_config.py
  - tools/monday_lookup.py
  - tools/monday_inventory.json
- Matt's Monday token was briefly stored for first verification, then removed from durable config
  at Matt's request because the token was tied to Matt's account
- Ally Stratos's token then stored in durable local config for ongoing Monday access
- Verified Monday API access under Ally's identity:
  - Aletheia Stratos
  - astratos@slsct.org
- Initial Monday access inventory captured:
  - 11 visible workspaces
  - 100 visible boards in first-pass inventory sample
  - visibility confirmed across Outreach & Education, Chat Navigation, SLS Tech, EITA,
    Pro Bono, Training, Grant Management, Grants management, and Outreach Documents
- Durable production rule approved by Matt: Ally is authorized for both read and write work in Monday.com

MONDAY DOCUMENTATION OUTPUTS
- Generated structured inventory JSON locally: tools/monday_inventory.json
- Generated Monday lookup helper for future queries and raw GraphQL use: tools/monday_lookup.py
- Generated PDF inventory report: Monday Access Inventory - Ally Stratos.pdf
- Uploaded PDF to SharePoint Documents/Monday folder:
  Monday Access Inventory - Ally Stratos.pdf

SECURITY NOTE
- Both Matt and Ally pasted Monday tokens into Discord during setup
- Tokens should be treated as potentially exposed and rotated when practical

SHAREPOINT — ALLYROCKY CONNECTED
- New dedicated SharePoint collaboration site connected for Rocky + Ally:
  - Site: AllyRocky
  - Access model: Rocky read/write, Ally read/write
  - Sensitivity posture: same as MattRocky; safe for sensitive internal / client-capable information
  - Delivery rule: organizational-data outputs remain SharePoint/email only; no public links
- Rocky app (`Rocky AI Assistant`) was granted site-scoped write access via Microsoft Graph under `Sites.Selected`
- Access verified end-to-end:
  - Site resolved successfully via Graph
  - Default document library confirmed: Documents
  - Site ID confirmed: slsctorg.sharepoint.com,782e0b3b-ddb6-43d9-9b01-8477e603a1c4,4d8e0e54-9487-4efe-8ad5-97d6aada7547
  - Drive ID confirmed: b!OwsueLbd2UObAYR35gOhxFQOjk2HlP5OitWX1qradUfjPgSW4Zz2TqkP86QNqBtC
- Minimal write test completed successfully, then cleanup performed:
  - Created `Rocky Access Test.txt`
  - Deleted the test file after verification

====================================================
2026-04-09 (Operational Hard Limits, Ally SMS approval, Discord health-monitor change)
====================================================

TWILIO / SMS BOUNDARY EXPANDED
- Matt approved Ally Stratos's cell phone number `774-994-0064` as an additional allowed SMS contact
- Updated `Operation Hard Limits.txt` so Rocky may use that number for:
  - outbound SMS
  - inbound SMS
- Hard-limits wording updated from Matt-only SMS access to an approved-number model
- First Ally intro text was successfully sent through the approved Twilio Messaging Service

MS365 ACCESS SCOPE PREPARED FOR ALLY
- Verified Exchange-side Application Access Policy includes Ally mailbox access for Rocky's app
- Confirmed `Test-ApplicationAccessPolicy` granted access for `astratos@slsct.org`
- Live Graph mailbox/calendar calls from Rocky were still blocked at session time, consistent with Microsoft propagation/cache delay
- Added an automated OpenClaw cron recheck to test Ally mailbox and calendar access again after propagation

OPENCLAW / DISCORD CONFIG CHANGE
- Updated OpenClaw config: `channels.discord.healthMonitor.enabled: false`
- Purpose: reduce suspected duplicate Discord reply behavior by disabling Discord-only health-monitor auto-restarts
- Gateway restart was initiated so the new Discord health-monitor setting could take effect

DOCUMENTATION / HANDOFF OUTPUTS
- Created a polished Ally intro handout summarizing Rocky's connected systems, capabilities, and hard guardrails
- Delivered review drafts to Matt's mailbox, including revised PDF versions for the 2026-04-10 Ally introduction

====================================================
2026-04-10 (Session 10 — Ally WordPress Wiki Integration and First Echo KB Workflow)
====================================================

ALLY CHANNEL / COLLABORATION MODEL
- In the dedicated Ally Discord channel, Matt instructed Rocky to treat messages there as coming from Ally unless something clearly indicates otherwise, while still verifying sensitive or write approvals when needed
- Ally introduced a WordPress-based resource wiki workflow spanning four Echo Knowledge Base post types:
  - `epkb_post_type_1` = wiki (staff)
  - `epkb_post_type_2` = SLSBoard
  - `epkb_post_type_3` = PB Attorney
  - `epkb_post_type_4` = Rocky Test

WORDPRESS / ECHO KNOWLEDGE BASE DISCOVERY
- Confirmed WordPress REST API availability at `https://wiki.slsct.org/wp-json/`
- Confirmed standard WordPress endpoints and custom Echo Knowledge Base post types are exposed via REST metadata
- Determined that public KB item endpoints returned empty arrays without authenticated/plugin-context access, so the live workflow would need to follow the actual Echo KB admin process rather than public REST alone
- Confirmed the wiki is managed through Echo Knowledge Base plus related Echo plugins, including custom link article behavior and category-specific workflows

SHAREPOINT / PDF HANDOFF
- Generated a PDF memo for Ally summarizing WordPress wiki integration recommendations
- Uploaded the memo to the AllyRocky SharePoint site for Ally’s use

TASK-SPECIFIC APPROVAL AND MAILBOX ACCESS
- Matt explicitly approved Rocky, in the Ally Discord channel, to access Ally’s mailbox for the `Document for WIKI` task and upload the attached document to the Rocky Test knowledge base
- Using Microsoft Graph application access, Rocky successfully searched Ally’s mailbox, found the email from Matt, and retrieved the attached `Wiki Directions.docx`

FIRST LIVE ECHO KB WORKFLOW TEST
- Logged into WordPress successfully as the `rocky` user and validated updated permissions for Rocky Test after Ally changed the role/capability settings
- Confirmed the needed Echo KB workflow for PDF-style resources is:
  1. upload the file to the WordPress Media Library
  2. copy the file URL
  3. create a `Custom Link Article` in the target knowledge base
  4. assign the appropriate category (for this test: `PDFs`)
- First created a test Rocky Test article titled `Wiki Directions` linked to the uploaded DOCX file
- Then corrected the workflow to match wiki requirements by converting the DOCX to PDF locally, uploading `Wiki-Directions.pdf` to the Media Library, and updating the Rocky Test custom link article to point to the PDF instead
- Final linked file path used by the Rocky Test article:
  - `http://wiki.slsct.org/wp-content/uploads/2026/04/Wiki-Directions.pdf`

NEW OPERATIONAL RULES FROM ALLY WIKI WORK
- If a source document is already a PDF, upload it directly
- If a source document is not a PDF, convert it to PDF first and upload the PDF version instead before creating the KB link article
- Never delete WordPress articles or pages in the Echo Knowledge Base workflow
- User/page access permissions inside Echo KB should not be changed as part of routine document posting work

IMPLEMENTATION NOTES
- This workflow currently runs as a hybrid:
  - Microsoft Graph tokens/app credentials for mailbox access
  - local Python scripting for document extraction and PDF conversion
  - local scripted WordPress web-session workflow for Media Library upload and Echo KB custom link article creation
- The successful first end-to-end Ally wiki task established a repeatable baseline for future document posting into Rocky Test and, by extension, the other Echo Knowledge Base sections once permissions and categories are confirmed

MONDAY.COM — DAILY CALL SUMMARY BUILD (ALLY)
- Matt approved Rocky to create a monday.com tracking structure in the `SLS Tech` workspace for Zoom Contact Center daily metrics
- Created folder: `Daily Call Summary`
- Created boards:
  - `Agent Stats`
  - `Queue Stats`
- Initial board design was tested and then iterated with Ally in real time

AGENT STATS BOARD
- Kept as a flat daily log structure
- Daily rows continue to represent per-agent daily totals from the Zoom dashboard source

QUEUE STATS BOARD — REDESIGNED WITH ALLY
- Ally revised the preferred layout after seeing the initial structure
- Final working direction:
  - one group per queue
  - parent item per week, labeled like `Week of Apr 6, 2026`
  - one subitem per day
  - subitems hold the actual daily values
  - parent items are intended to summarize the subitems via monday formulas
- Confirmed Queue Stats subitem board columns now use numeric storage for:
  - `Calls Per Queue`
  - `Average Wait Seconds`
- Daily queue data for 2026-04-10 was written into the subitems successfully

AUTOMATION / SYNC WORK
- Built local updater script: `/home/aiadmin/.openclaw/workspace/monday_daily_call_summary_sync.py`
- Built cron wrapper: `/home/aiadmin/.openclaw/workspace/cron_monday_daily_call_summary.sh`
- Configured weekday 6 PM ET cron schedule for the sync job
- Sync uses the existing Zoom dashboard API as the data source:
  - `https://zoom-dashboard-gg76va651-slsrockys-projects.vercel.app/api/zoom-data`
- Token-minimal design used:
  - one dashboard API fetch
  - minimal monday reads for board/item lookup
  - only necessary monday writes

KNOWN MONDAY LIMITATION / FORMULA ISSUE
- Ally created parent formula columns on Queue Stats for weekly summary values
- Inspection showed the monday formula definitions were pointing at each other instead of the subitem numeric columns
- Rocky confirmed the correct intended logic:
  - `Total Calls` = SUM of subitems `Calls Per Queue`
  - `Average Wait Seconds` = AVERAGE of subitems `Average Wait Seconds`
- Rocky also confirmed the monday API path available in-session could populate the subitems but could not reliably rewrite the parent formula definitions, which appear to be handled client-side / UI-side for this board setup
- Ally is handling the monday UI formula configuration; Rocky will continue populating the daily subitems at 6 PM on weekdays

LEGALSERVER REOPEN AUTOMATION TEST
- Matt approved additional DEMO-site write testing on case `25-0381369` for Program Disposition Code reopen automation
- Built and deployed Vercel webhook app: `legalserver-pdc-reopen`
- Live endpoint:
  - `https://legalserver-pdc-reopen.vercel.app/api/reopen-hook`
- Configured the LegalServer `ReOpen` process Generic Outgoing API Block to POST JSON containing:
  - `caseId`
  - `matterUuid`
  - `programDispositionCode`
  - `reopenedAt`
  - optional `reopenedBy`
- Implemented shared-secret verification via `x-rocky-secret` header stored in Vercel environment configuration

LEGALSERVER API FINDINGS AND CAPABILITY ADDED
- Confirmed that the ReOpen Generic Outgoing API Block does expose Program Disposition Code at reopen time, making reopen-time capture a viable automation path
- Correct LegalServer note API paths/fields established for this workflow:
  - read: `GET /api/v2/notes?matter_uuid=<uuid>`
  - update: `PATCH /api/v2/notes/<note_uuid>`
  - note identifier: `note_uuid`
- Updated note-selection logic to target only the newest `Reopened Case` note by actual timestamp
- Changed the automation to append the captured Program Disposition Code line to the note body, not the subject
- Final appended line format now uses Eastern Time formatting, for example:
  - `Program Disposition Code captured at reopen: 180 Caller Didn't Pursue/No Adv Con | reopenedAt=04/10/2026 11:54:47 AM EDT`

TEST CLEANUP / STATUS
- LegalServer notes for this workflow cannot be deleted through the available API, so prior test notes on case `25-0381369` were preserved and archived by renaming their subjects
- Final DEMO test succeeded: the newest `Reopened Case` note on case `25-0381369` now receives the Program Disposition Code line in the note body after reopen
- Matt requested that future coding work default to Claude when available; an attempted Claude ACP handoff failed because Claude local auth/CLI was not available yet

====================================================
2026-04-13 (Session 11 — RTC Cron Repair, Demographics Rule Fix, Claude ACP Restored)
====================================================

RTC AUTOMATION / CRON REPAIR
- Diagnosed why the Monday RTC weekly draft did not appear: both active RTC cron jobs had Discord announce delivery configured without a required recipient target
- Repaired weekly RTC cron `c1f7d2df-4dc3-4569-b794-6811600e4d51` and monthly RTC cron `5a0dce0e-756a-4e1b-8805-760dc8f6d1af`
- Set the required Discord delivery target to:
  - `channel:1486851314800398357`
- Manually reran the weekly RTC flow for `2026-04-06` through `2026-04-12`
- Verified a new Outlook draft was created in `MDugan@slsct.org` with subject:
  - `RTC Hotline Data Reports - April 6, 2026 - April 12, 2026`
- Confirmed the weekly SharePoint uploads completed successfully
- Resolved a runtime import blocker during rerun by supplying the workspace `PYTHONPATH`

RTC REPORTING LOGIC / OUTPUT CHANGES
- Moved the RTC Call Flow legend from lower-right to lower-left in all active generators to prevent overlap with chart content
- Updated all active report generators:
  - `rtc_automation/run_weekly_rtc_reports.py`
  - `rtc_automation/run_monthly_rtc_reports.py`
  - `rtc_automation/rtc_unified_pipeline.py`
- Investigated a March LegalServer demographics mismatch in `Number of People under 18`
- Confirmed the source total was 94 while the report showed 91 because 3 records had blank / N/A `family_under_18` values that were being bucketed as `Unknown`
- Per Matt's instruction, changed the reporting rule so blank / N/A under-18 values are treated as `0` going forward
- Verified the corrected March under-18 totals now match the source cross-tab:
  - `0=62, 1=17, 2=8, 3=6, 4=1, 5+=0` (total 94)
- Identified the 3 affected March case IDs:
  - `26-0402886`
  - `26-0412884`
  - `26-0409660`
- Regenerated the weekly RTC draft set successfully with the formatting change
- A March monthly rerun was started again after one interrupted attempt; next session should confirm final completion state before assuming the monthly draft finished cleanly

CLAUDE ACP / OPENCLAW CAPABILITY RESTORED
- Restored one-off Claude ACP execution inside OpenClaw
- Installed missing ACP runtime locally:
  - `acpx@0.5.2`
- Installed the Claude ACP adapter package locally:
  - `@zed-industries/claude-agent-acp@0.21.0`
- Confirmed the adapter requires host-side `ANTHROPIC_API_KEY` for non-interactive runs
- Pulled the updated Anthropic key from the MattRocky SharePoint site (`Documents/Claude Token.txt`)
- Stored the key in local sensitive env-file storage:
  - `/home/aiadmin/.openclaw/workspace/.openclaw/anthropic.env`
- Wired `ANTHROPIC_API_KEY` into the OpenClaw user systemd gateway service and restarted it
- Verified successful one-off Claude ACP execution with result:
  - `CLAUDE ACP TEST OK`

CLEANUP NOTE
- Current working state places `ANTHROPIC_API_KEY` directly in the OpenClaw user systemd service for reliability
- Recommended follow-up: move that secret reference to a cleaner env-file pattern and remove the raw key from the unit file

====================================================
2026-04-16 (Session 14 — Family report workflow locked in, LegalServer LIVE reporting validated)
====================================================

LEGALSERVER LIVE REPORTING
- Validated a working LegalServer LIVE reporting path using export `load=6823`
- Confirmed Rocky can pull and analyze a constrained LIVE export for Family reporting work
- Important field limitation documented for future report logic:
  - export exposes `last` and combined `name`
  - no clearly separate first-name field was present in the tested export

CAPABILITIES ADDED
- New durable report workflow added: `LS-1 — Family Case Data Request`
- Rocky can now generate the Family case report from the validated LegalServer LIVE export logic and produce both:
  - dated Excel workbook output
  - matching PDF summary output
- Local Family report builder updated to use the current run date dynamically instead of a hardcoded cutoff date
- SharePoint report catalog updated to include `LS-1 — Family Case Data Request` with the workflow, formatting, and storage location documented

DELIVERABLES / OPERATING STATE
- Generated refreshed outputs for `2026-04-16`:
  - `family-case-report-2026-04-16.xlsx`
  - `family-case-data-request-2026-04-16.pdf`
- Uploaded both final outputs to the MattRocky SharePoint site
- Saved the deduped 490-case comparison list used during validation to SharePoint for reference

====================================================
2026-04-20 (Session 15 — RTC weekly run, Funnel Stage 2 logic investigation)
====================================================

RTC REPORTING
- Weekly RTC reporting run for `2026-04-13` through `2026-04-19` completed successfully after re-running the unified pipeline with the workspace `PYTHONPATH` set correctly
- SharePoint uploads completed for all four weekly report PDFs and a matching Outlook draft was created for Matt
- No new external platform connection was added, but the current durable RTC reporting path was confirmed working for this cycle:
  - `rtc_automation/rtc_unified_pipeline.py`

FUNNEL REPORTING / STAGE 2
- Funnel Stage 2 local logic was refined for investigation work and durable reruns
- Created checkpointed helper scripts and a saved checkpoint file so long Zoom `variable_logs` pulls can resume reliably during slow runs and transient `502` failures
- Important reporting rule established for future Stage 2 reconciliation work:
  - day bucketing must use `America/New_York` local-day boundaries rather than UTC midnight windows
- Important source-of-truth finding established:
  - Zoom export/filter results do not fully match the `contact_center/variable_logs` API for SLS Stage 2, so export-based workflows may be required when exact workbook matching matters

====================================================
2026-04-15 (Session 13 — TenacitOS dashboard evaluation and full rollback)
====================================================

TENACITOS DASHBOARD EVALUATION
- Rocky evaluated TenacitOS as a possible OpenClaw dashboard for Matt
- Confirmed host compatibility for an install attempt:
  - OpenClaw reachable and healthy
  - Node.js `v22.22.0`
  - npm `10.9.4`
- Cloned TenacitOS into `/home/aiadmin/.openclaw/workspace/mission-control`
- Created local config, installed dependencies, built the app, and brought it up as a local-only service on `127.0.0.1:3000`
- Created and enabled a local systemd service: `mission-control.service`

SOURCE PATCHING / FINDINGS
- Patched the TenacitOS source to remove hardcoded Claude-specific wording in the About page
- Replaced incompatible session-listing logic with direct reads from `/home/aiadmin/.openclaw/agents/*/sessions/*.jsonl`
- Testing showed the dashboard remained too incomplete and mismatched for this OpenClaw environment

FINAL STATUS
- Matt decided not to keep the dashboard
- Rocky removed `/home/aiadmin/.openclaw/workspace/mission-control`
- Matt completed the privileged cleanup needed to remove the systemd service
- Cleanup verification confirmed:
  - `mission-control.service` absent
  - nothing listening on port `3000`
- Net result: no new persistent configuration, platform, service, or capability was retained from this evaluation

====================================================
2026-04-14 (Session 12 — Exchange archive audit, QMD memory backend, Ally routing investigation)
====================================================

MS365 / EXCHANGE ONLINE - APP-ONLY POWERSHELL AUDIT ENABLED
- Rocky now has a working app-only Exchange Online PowerShell audit path for tenant mailbox inspection
- Required Exchange app auth model documented and validated:
  - Entra application permission: `Exchange.ManageAsApp`
  - Exchange RBAC role assignment: `View-Only Recipients`
- New operational capability added: Rocky can query Exchange mailbox recipient/archive state without delegated interactive login
- Audit completed successfully across 53 Exchange mailboxes
- Generated CSV of user mailboxes missing archive enablement and uploaded it to the MattRocky SharePoint site

OPENCLAW MEMORY - QMD BACKEND CONNECTED
- OpenClaw memory backend switched to QMD and verified working end-to-end
- Durable working configuration established in `openclaw.json`:
  - `memory.qmd.includeDefaultMemory = false`
  - explicit collections for `MEMORY.md` and `memory/*.md`
- New capability added: semantic memory search is now backed by QMD with vector search available
- Important design rule locked in: workspace Markdown files remain the canonical memory source; QMD is the rebuildable index/search layer

ALLY / OPENCLAW ISOLATION WORK
- Created separate OAuth profile for Ally's Codex use while preserving Matt's profile
- Created isolated OpenClaw agent `ally` with its own workspace:
  - `/home/aiadmin/.openclaw/workspace/ally`
- Seeded Ally continuity file so the separate agent can maintain its own operating context

DISCORD ROUTING FINDING
- Confirmed a likely OpenClaw routing/binding issue for per-channel non-ACP Discord agent routing in this build
- Tested and corrected top-level route matching for Ally's Discord channel, restarted gateway, and cleared sticky main-session routing state
- Despite the corrected route, fresh channel traffic still instantiated a new `main` session instead of `ally`
- Current conclusion locked in: normal peer-based top-level routing appears insufficient or buggy for this use case; likely next step is source-level patching or a different Discord bot/runtime approach

====================================================
2026-04-21 (Session 13 — LegalServer LIVE CH7 webhook completed)
====================================================

LEGALSERVER LIVE - CH7 WEBHOOK FLOW COMPLETED
- Final deployed webhook endpoint confirmed working:
  - `https://legalserver-ch7-sync.vercel.app/api/ch7-note-hook`
- Matt confirmed the end-to-end CH7 flow now creates the note correctly in LegalServer LIVE
- Durable working Generic Outgoing API block configuration established:
  - Method: `POST`
  - URL: `https://legalserver-ch7-sync.vercel.app/api/ch7-note-hook`
  - Raw header syntax required in HTTP Headers:
    - `x-rocky-secret: rocky-ch7-test-2026-04-21`
  - Parameter to send:
    - `caseId` = `Matter/Case ID#`
  - `caseId` must not be marked as a path parameter
  - `Store response in a note?` must remain unchecked
  - `JSON params to pluck from response for note body` must remain blank
  - `dryRun` may be used for preview testing only and must be removed or false for real note creation

LEGALSERVER LIVE API SYNTAX LEARNED
- Successful `POST /api/v2/notes` create payload shape confirmed for LIVE:
  - `module` must be `matter`
  - `module_id` must be the numeric matter/case id, not the matter UUID
  - `note_type` is required and accepted as:
    - numeric id `100189`
    - object with `lookup_value_id`
    - object with `lookup_value_uuid`
- Rejected note type forms confirmed:
  - `note_type_id`
  - `note_type_uuid`
  - stringified numeric `"100189"`
- Read-only fields that must not be sent on create:
  - `date_posted`
  - `active`
  - `note_was_emailed`
  - `note_was_messaged`
  - `note_has_document_attached`
- Final working payload pattern established:
  - `subject`: `C4L Bankruptcy – Standard Intake Questions`
  - `note_type`: `100189` (`Case Notes`)
  - `is_html`: `true`
  - `allow_etransfer`: `true`

CH7 SOURCE / PARSING FINDINGS
- Correct LegalServer report source URL pattern confirmed:
  - `https://slsct.legalserver.org/modules/report/api_export.php?load=6922&api_key=395ea1f0-e290-449c-9a6c-a4ffd291fa71&filter[matter_identification_number]=<CASE_ID>`
- Important finding: the CH7 report response arrives as XML embedded inside a single `raw` field, not as already-parsed columns
- Rocky updated the app to parse the XML `<row>` content from `raw`, extract the fields, and format the note body correctly

FORMATTING / OUTPUT DECISIONS LOCKED IN
- Note title: `C4L Bankruptcy – Standard Intake Questions`
- Include `Case ID: <case number>` near the top of the note
- Create the note as HTML for reliable rendering in LegalServer
- Use simple HTML paragraph formatting with escaped values for stable output

SAFE OPERATING POSTURE
- The webhook project is functional and deployed
- Keep the allowlist restriction to case `25-0383515` until Matt explicitly approves broader scope
- Preserve webhook secret authentication if the flow is generalized later

====================================================
2026-04-22 (Session 14 — CH7 generalized, C4L webhook deployed, Vercel hosting clarified)
====================================================

LEGALSERVER LIVE - CH7 WEBHOOK GENERALIZED
- Removed the baked-in single-case fallback from the deployed CH7 note webhook
- New durable behavior:
  - `ALLOWED_LIVE_CASE_IDS` is enforced only when explicitly set and non-empty
  - otherwise the webhook allows any case through while preserving shared-secret authentication
- Production behavior verified after removing the lingering Vercel env var allowlist:
  - `https://legalserver-ch7-sync.vercel.app/api/ch7-note-hook`
- Result: the CH7 webhook is no longer restricted to the original test case `25-0383515`

LEGALSERVER LIVE - C4L QUESTIONS WEBHOOK ADDED
- Built and deployed a second LegalServer LIVE webhook app for C4L intake questions
- New Vercel project and production endpoint:
  - project: `legalserver-c4l-sync`
  - endpoint: `https://legalserver-c4l-sync.vercel.app/api/c4l-note-hook`
- Durable production configuration established:
  - shared-secret auth via `x-rocky-secret`
  - source report URL pattern based on LegalServer export `load=7021`
  - LegalServer note type id `100189` (`Case Notes`)
- Working Generic Outgoing API block pattern documented for Matt:
  - Method: `POST`
  - URL: `https://legalserver-c4l-sync.vercel.app/api/c4l-note-hook`
  - Parameter: `caseId = Matter/Case ID#`
  - `caseId` is not a path parameter
  - response-note storage remains disabled

FORMATTER CAPABILITY EXPANDED
- Updated and redeployed both LegalServer webhook apps so blank/self-closing XML answers are preserved and rendered explicitly as:
  - `Answer: (no response)`
- This behavior now applies to both deployed endpoints:
  - `https://legalserver-ch7-sync.vercel.app/api/ch7-note-hook`
  - `https://legalserver-c4l-sync.vercel.app/api/c4l-note-hook`
- Result: Rocky now preserves question visibility even when the upstream LegalServer report returns blank values

VERCEL HOSTING IDENTITY CLARIFIED
- Confirmed the Vercel account/scope currently hosting Rocky's deployed apps:
  - username: `slsrocky`
  - team/scope: `slsrockys-projects`
  - account email: `rocky@slsct.org`
- Confirmed active hosted projects in that scope include:
  - `legalserver-ch7-sync`
  - `legalserver-c4l-sync`
  - `legalserver-pdc-reopen`
  - `zoom-dashboard`

====================================================
2026-04-23 (Session 15 — OCR capability added, local PaddleOCR stack stabilized)
====================================================

OCR CAPABILITY ADDED
- Rocky evaluated OCR options for local toolbox use and selected PaddleOCR as the primary recommendation
- Recommendation rationale locked in:
  - strongest practical all-around default for local OCR
  - self-hostable
  - better layout/table handling than Tesseract
  - Apache 2.0 licensing avoids Surya GPL concerns
- Secondary/fallback tools noted:
  - `Tesseract`
  - `OCRmyPDF` for PDF-oriented workflows

LOCAL OCR RUNTIME CONFIGURATION
- Durable isolated OCR environment created at:
  - `/home/aiadmin/.openclaw/workspace/.venv-paddleocr`
- Initial latest-package install path was tested and rejected due to runtime prediction failure on this host:
  - `paddleocr 3.5.0`
  - `paddlepaddle 3.3.1`
- Stable working compatibility stack established instead:
  - `paddleocr 2.7.3`
  - `paddlepaddle 2.6.2`
  - `numpy 1.26.4`

REUSABLE OCR WRAPPER ADDED
- New wrapper script created:
  - `/home/aiadmin/.openclaw/workspace/scripts/paddleocr_run.py`
- Wrapper accepts an image path and returns structured JSON including:
  - combined extracted text
  - per-line text
  - confidence values
  - bounding boxes
- Durable usage pattern:
  - `/home/aiadmin/.openclaw/workspace/.venv-paddleocr/bin/python /home/aiadmin/.openclaw/workspace/scripts/paddleocr_run.py <image_path>`

VALIDATION
- Smoke test succeeded on a generated sample image
- Verified OCR output correctly returned: `Hello OCR 123`

====================================================
2026-04-24 (Session 16 — SharePoint OCR workflow connected end-to-end)
====================================================

SHAREPOINT OCR WORKFLOW ADDED
- Rocky completed a full OCR job directly from the private MattRocky SharePoint site and wrote the extracted text back to the same SharePoint folder
- Source file processed:
  - `Documents/OCR/pb case status.png`
- Output file created:
  - `Documents/OCR/pb case status.txt`
- Result: Rocky can now take an image dropped into the SharePoint OCR folder, extract text locally, and return a `.txt` file to SharePoint

SHAREPOINT CONNECTION CONFIRMED
- Rocky accessed the MattRocky SharePoint site via Microsoft Graph using the durable local MS365 configuration already established in this runtime
- Confirmed working against the SharePoint OCR folder without needing an interactive re-auth step during the task

OCR PIPELINE VALIDATED IN PRODUCTION WORKFLOW
- Rocky used the existing local PaddleOCR wrapper to process the SharePoint image and upload the extracted text output back to SharePoint
- This validates the practical end-to-end path:
  - SharePoint file retrieval
  - local OCR processing
  - SharePoint text-file upload
- Result: Rocky now has a working operational OCR workflow for files placed in the private SharePoint OCR folder

====================================================
2026-04-25 (Session 17 — OpenClaw 2026.4.24, GPT 5.5 default, Session Radar MVP)
====================================================

OPENCLAW UPDATE COMPLETED
- Updated OpenClaw from `2026.4.9` to `2026.4.24`
- Confirmed gateway health after the update and restart
- Verified the installed gateway and npm latest version both reported `2026.4.24`

GPT 5.5 ENABLED AS DEFAULT
- Confirmed GPT 5.5 availability in both model catalogs:
  - `openai-codex/gpt-5.5`
  - `openai/gpt-5.5`
- Set the default model to `openai-codex/gpt-5.5` to match Matt's existing working OpenAI Codex OAuth path
- Verified new sessions should use GPT 5.5 by default
- Operational note: existing sessions may continue showing/using the prior model until reset or fresh session start

DISCORD ELEVATED EXEC ACCESS ENABLED FOR MATT
- Enabled elevated host command access from Discord for Matt's Discord user only
- Verified elevated exec works from the Discord session by running OpenClaw status checks
- Security caveat documented: Discord group policy still reports warnings while groupPolicy remains open; future hardening should allowlist Discord group access while keeping elevated access tightly scoped

AUTH / MEMORY / SESSION PRACTICES CONFIRMED
- Confirmed the active Discord channel/session was bound to Matt's OpenAI Codex OAuth profile rather than Ally's
- Confirmed QMD remains the active memory backend and vector search layer for workspace memory files
- Reviewed and locked in lightweight operating practices to keep long-running sessions healthy:
  - sub-agents for larger tasks
  - TaskFlow/cron for durable background work
  - QMD search for targeted memory retrieval
  - file checkpoints before resets
  - fresh sessions after major work blocks
  - concise summaries instead of raw logs

ROCKY SESSION RADAR MVP BUILT
- Built a read-only local browser dashboard for monitoring OpenClaw session size and reset risk
- Project location:
  - `/home/aiadmin/.openclaw/workspace/session-radar/`
- Default run command:
  - `cd /home/aiadmin/.openclaw/workspace/session-radar && npm start`
- Default local URL:
  - `http://127.0.0.1:8787/`
- MVP features:
  - lists OpenClaw sessions from local session stores
  - shows agent, session type, model/auth, token usage, percent full, age, staleness, and reset recommendation
  - refreshes automatically every 20 seconds
  - includes filters for agent, risk, age/staleness, and text search
  - includes sorting by risk, age, size, and agent/name
  - shows checkpoint/reset buttons as disabled placeholders for future safer write-enabled phases
- Performance improvement made during build:
  - replaced slow `openclaw sessions --all-agents --json` API approach with direct local session-store reads
  - reduced session API response time from roughly 45 seconds to near-instant local reads
- UI layout fix completed after screenshot feedback:
  - widened the table
  - added horizontal scrolling
  - removed sticky header clipping
  - allowed session names/keys to wrap cleanly
- Matt confirmed the dashboard looked perfect after the layout fixes

NEXT LIKELY SESSION RADAR WORK
- Make the dashboard durable as a service so it survives command-session exits
- Add Discord threshold alerts with dedupe/cooldowns
- Later add protected checkpoint/reset actions after confirming a safe OpenClaw reset mechanism

====================================================
2026-04-26 (Session 18 — GPT 5.5 runtime confirmation, QMD checks, Session Radar stabilization)
====================================================

GPT 5.5 RUNTIME CONFIRMED AFTER RESET
- Confirmed the active Rocky runtime/session was using `openai-codex/gpt-5.5`
- Confirmed the Discord channel/session was bound to Matt's OpenAI Codex OAuth profile (`mdugan@slsct.org`) rather than Ally's profile
- Confirmed no additional reset was needed because the live session was already using Matt's profile and GPT 5.5

QMD MEMORY BACKEND VERIFIED
- Confirmed QMD remains the active memory/search backend for Rocky's workspace memory
- Verified the main agent QMD index was present, vector search was enabled, and the index was not dirty
- Confirmed the operational practice of using QMD targeted retrieval, file checkpoints, sub-agents, TaskFlow/cron, and fresh sessions to keep main sessions lighter

SESSION RADAR READ-ONLY MVP STABILIZED
- Continued and validated the Rocky Session Radar read-only local dashboard at:
  - `/home/aiadmin/.openclaw/workspace/session-radar/`
  - `http://127.0.0.1:8787/`
- The dashboard shows OpenClaw session rows with agent, type, model/auth, token usage, percent full, age, staleness, risk, and reset recommendation
- Confirmed auto-refresh, filtering, sorting, and disabled placeholder checkpoint/reset buttons for future safer write-enabled phases
- Reworked the session API to read local session stores directly instead of using the much slower CLI session listing path
- Observed the direct local read approach returning session data near-instantly instead of taking roughly 45 seconds
- Applied UI layout fixes after Matt's screenshot feedback:
  - wider table and horizontal scrolling
  - removed sticky header clipping
  - fixed column sizing
  - session names/keys wrap cleanly instead of being cut off
- Matt confirmed the dashboard looked perfect after these fixes

NEXT SESSION RADAR WORK
- Make Session Radar durable as a service so it survives command-session exits
- Add Discord threshold alerts with dedupe/cooldowns
- Later add protected checkpoint/reset actions after confirming a safe OpenClaw reset mechanism


====================================================
2026-04-27 (Session 19 — RTC automation repairs and Discord OAuth persistence)
====================================================

RTC MONTHLY REPORT CRON FIXED
- Investigated Matt's concern that the full-month RTC monthly report was running weekly instead of only monthly
- Found the monthly cron job was misconfigured as `0 7 1-7 * 1`, causing repeated runs in the first week when Mondays matched
- Corrected `rtc-monthly-reports` to run only on the first day of each month at 7:00 AM ET:
  - `0 7 1 * *`
- Updated the job description to document that it covers the previous full month
- Verified the job remained enabled and next scheduled for 2026-05-01 at 7:00 AM ET

RTC WEEKLY REPORT PIPELINE REPAIRED
- Matt reported the weekly RTC draft for 2026-04-20 through 2026-04-26 was missing the LegalServer referrals/demographics PDF
- Root cause: the maintained weekly script only generated and attached the three Zoom PDFs, while the older unified pipeline still had the LegalServer report logic
- Created a corrected Outlook draft for Matt with all four weekly report attachments:
  - `RTC Hotline - Call Flow Report - 0420 - 0426.pdf`
  - `RTC Hotline - Eligible Zip Codes - 0420 - 0426.pdf`
  - `RTC Hotline - Non-Eligible Zip Codes by Town - 0420 - 0426.pdf`
  - `SLS RTC Referrals & Demographics Report - 0420 - 0426.pdf`
- Uploaded all four PDFs to SharePoint under `RTC Hotline Reports/Weekly/`
- Patched `rtc_automation/run_weekly_rtc_reports.py` so future weekly drafts include the LegalServer referrals/demographics PDF automatically
- Updated the weekly RTC cron prompt/description to use the maintained weekly script and verify four attachments
- Verified the corrected latest Outlook draft had exactly four attachments and the Python compile check passed

RTC REPORT SCHEDULES STANDARDIZED TO 7 AM ET
- Matt asked for RTC report crons to run at 7 AM instead of 11 AM
- Updated `rtc-weekly-reports` from `0 11 * * 1` to `0 7 * * 1` in `America/New_York`
- Confirmed `rtc-monthly-reports` was already `0 7 1 * *` after the monthly cron repair
- Verified both RTC report jobs are enabled and scheduled for 7:00 AM ET

DISCORD CODEX OAUTH PERSISTENCE FIXED
- Investigated why the `#matt-chatwithrocky` Discord session kept reverting to Ally's OpenAI Codex OAuth profile after reset/new-session flows
- Found the persistent session registry entry for Matt's Discord channel had an automatic auth override pointing to Ally's profile
- Backed up the session registry and changed only Matt's Discord channel session entry to use Matt's OpenAI Codex OAuth profile as a manual/user override
- Verified the active session reported `openai-codex/gpt-5.5` with Matt's `mdugan@slsct.org` Codex OAuth profile
- Left Ally's separate session/channel configuration unchanged

====================================================
2026-04-28 (Session 20 — LegalServer PB Case Status Report OCR automation)
====================================================

LEGALSERVER PB CASE STATUS REPORT OCR WORKFLOW BUILT
- Built a production-style local poller for LegalServer PB Case Status Report processing:
  - `/home/aiadmin/.openclaw/workspace/ocr_project/pb_status_poller.py`
- Default mode is dry-run/no writes; live writes require explicit `--execute`
- Poller reads the LegalServer report API for same-day `slsct_pro_bono_case.pdf` documents, downloads each PDF, extracts text, validates the `PRO BONO CASE STATUS REPORT` header, verifies case-number match, parses key fields, and prepares/executes final actions

LEGALSERVER REPORT + DOCUMENT CONNECTIONS CONFIRMED
- Confirmed LegalServer report API access works with Rocky's live bearer token
- Confirmed queued report rows expose document ID, matter/case ID, case number, creation date, and document profile link
- Confirmed PDF download works through:
  - `/modules/document/download.php?id={document_id}`
- Uploaded an XSLT normalization helper to SharePoint OCR folder, but confirmed the LegalServer report API continued returning the generic XML shape; poller now robustly parses that generic XML directly

LIVE WRITE CAPABILITIES CONFIRMED ON APPROVED TEST CASES
- Confirmed document completion marker:
  - `PATCH /api/v2/documents/{document_uuid}` with `type.lookup_value_id = 3322657`
  - Sets document type to `PB Case Status Report` so successful rows drop from the queue
- Confirmed case closing date update after Matt added the needed permission:
  - `PATCH /api/v2/matters/{matter_uuid}` with `date_closed`
- Confirmed PB summary note creation:
  - `POST /api/v2/notes`
  - Subject/body begin with `PB Attorney Brief Summary`
- Confirmed pro bono timeslip creation after Matt added the needed permission:
  - `POST /api/v2/timeslips`
  - Uses `03 Pro Bono`, activity type `Case Activity`, PB activity codes, Ben Franklin caseworker lookup, and no Activity Details
- Confirmed case alert creation through the LegalServer UI form endpoint when Core API support was not found:
  - `/matter/alert/edit/{matter_id}`

PB TIME RULES LOCKED IN
- If total time is 7 hours or less, create one timeslip on the closing date
- If total time is 8 hours or more, split into chunks of 7 hours or less going backward consecutively from the closing date
- Do not create timeslips before the case open date
- If there are not enough eligible days, skip timeslips and create alert:
  - `PB TIME NOT ENTERED - NOT ENOUGH DAYS`
- If calculated service dates are older than LegalServer's 60-day limit, skip timeslips and create alert:
  - `PB TIMESLIPS NOT ADDED - TOO FAR BACK IN TIME`

ACTIVITY CODE MAPPING ADDED
- Counsel and Advice: `3319753`
- Limited Action: `3319754`
- Negotiated Settlement without litigation: `3319755`
- Negotiated Settlement with litigation: `3319756`
- Administrative Agency Decision: `3319757`
- Court Decision: `3319758`
- Other / Explain: `3319759`
- Extensive Service: `3319760`

END-TO-END VALIDATION COMPLETED
- Happy-path live test succeeded on Matt-created test case `25-0388775`:
  - close date updated
  - PB summary note created
  - three pro bono timeslips created
  - document type changed last
  - queue dropped to zero
- Too-far-back alert-path live test succeeded on test case `25-0384784`:
  - close date and PB note handled
  - old timeslips skipped
  - alert `PB TIMESLIPS NOT ADDED - TOO FAR BACK IN TIME` created
  - document type changed last
  - queue dropped to zero

SCHEDULING PLAN DOCUMENTED
- Added scheduling notes in:
  - `/home/aiadmin/.openclaw/workspace/ocr_project/SCHEDULING.md`
- Recommended free/cheap approach: run locally on the Rocky/OpenClaw host every 5 minutes
- Next decision: whether to enable recurring dry-run monitoring first or approved recurring `--execute` automation

REMAINING IMPROVEMENTS
- Add true OCR fallback for scanned PDFs
- Refine duplicate/idempotency matching if production data may already contain legitimate PB notes or timeslips
- Decide whether and when to schedule the poller automatically

====================================================
2026-04-29 (Session 21 — LegalServer note apps, PDC live hook, OCR/PB automation enabled)
====================================================

LEGALSERVER C4L NOTE APP HARDENED AND REPOINTED
- Troubleshot C4L notes that were creating title-only notes when the source report returned no usable fields
- Patched the C4L webhook to fail safely with HTTP 422 `source_report_empty` instead of creating empty/title-only notes
- Repointed the C4L production app to Matt's rebuilt LegalServer report:
  - report load `7120`
  - filter uses `matter_identification_number`
  - production endpoint remains `https://legalserver-c4l-sync.vercel.app/api/c4l-note-hook`
- Cleaned rebuilt-report output formatting:
  - omitted internal fields
  - stripped trailing numeric field IDs from labels
  - rendered boolean values as `Yes` / `No`
  - preserved blank answers as `(no response)`
- Verified dry-run output for the rebuilt report sample returned a clean generated note body with 26 question/answer lines

LEGALSERVER BANKRUPTCY / CH7 NOTE APP HARDENED AND REPOINTED
- Repointed the Bankruptcy/CH7 production app to Matt's rebuilt LegalServer report:
  - report load `7087`
  - filter uses `matter_identification_number`
  - production endpoint remains `https://legalserver-ch7-sync.vercel.app/api/ch7-note-hook`
- Patched the CH7 app to fail safely with HTTP 422 `source_report_empty` instead of creating title-only notes when the source report has no usable fields
- Cleaned rebuilt-report output formatting:
  - omitted internal database/matter ID fields
  - preserved blank/self-closing XML fields as `(no response)`
  - rendered boolean values as `Yes` / `No`
- Verified dry-run output for the rebuilt report sample generated a clean note body with the expected fields

PDC REOPEN WEBHOOK PREPARED FOR LEGALSERVER LIVE
- Updated project:
  - `/home/aiadmin/.openclaw/workspace/legalserver-pdc-reopen/`
- Removed the prior demo/test-case allowlist enforcement so the webhook can be used from LIVE LegalServer
- Updated environment resolution to prefer LIVE LegalServer configuration while retaining generic/legacy fallbacks
- Added LIVE LegalServer Vercel production environment configuration for the app
- Deployed production endpoint:
  - `https://legalserver-pdc-reopen.vercel.app/api/reopen-hook`
- Simplified the appended note line so it now writes exactly:
  - `Program Disposition Code: <code>`
- Verified the allowlist gate was removed without performing a LegalServer write during smoke testing

OCR / PB CASE STATUS REPORT WORKFLOW FINALIZED AND AUTOMATED
- Updated the OCR/PB poller write order so Case Status is now the final completion step:
  1. update closing date
  2. create or skip PB summary note
  3. set document type to `PB Case Status Report`
  4. create or skip timeslips / alerts
  5. set Case Status to `PB Case Status Returned`
- Confirmed LegalServer Case Status lookup:
  - `PB Case Status Returned` = `3322690`
- Strengthened safety and idempotency behavior:
  - allocation failures other than `not_enough_days` now stop before any writes
  - exact existing PB timeslips are skipped on retry
  - non-matching PB-looking timeslips still block to prevent duplicates
- Processed live queued case `24-0373550` successfully through the OCR/PB workflow:
  - close date set
  - PB summary note created
  - document type changed
  - four PB timeslips totaling 27.0 hours created
  - Case Status set to `PB Case Status Returned`
  - queue verified empty afterward
- Enabled free local automation with system cron on the Rocky/OpenClaw host:
  - cron runs wrapper every 2 minutes
  - wrapper enforces Eastern Time business hours, Monday-Friday 9:00 AM through 4:59 PM
  - inside business hours it runs `ocr_project/pb_status_poller.py --execute`
  - logs to `ocr_project/out/poller_runs/cron.log`
- Verified cron service is enabled and active
- Manual wrapper test processed case `24-0373581` successfully with status `executed`

====================================================
2026-05-01 (Session 22 — RTC monthly report run and monday daily summary hardening)
====================================================

RTC MONTHLY REPORTS — APRIL 2026 RUN COMPLETED
- The scheduled `rtc-monthly-reports` automation ran for the previous full calendar month: April 1, 2026 through April 30, 2026
- Generated the monthly RTC Hotline report set and uploaded the PDFs to SharePoint under the Monthly reports folder:
  - Call Flow Report — `0401 - 0430`
  - Eligible Zip Codes — `0401 - 0430`
  - Non-Eligible Zip Codes by Town — `0401 - 0430`
- Created a draft email in Matt's mailbox with subject:
  - `RTC Hotline Data Reports - April 1, 2026 - April 30, 2026`
- Confirmed the draft was created only, not sent, and that the expected attachments were present
- Verified the Zoom Contact Center fetch handled high-volume days correctly by splitting capped 10,000-record days into smaller UTC windows
- April run summary:
  - 156,377 Zoom Contact Center records fetched
  - 1,770 external inbound calls
  - Inbound: 1,605 ENG / 165 ESP
  - Eligible: 927 ENG / 92 ESP
  - Non-Area: 196 ENG / 11 ESP

MONDAY DAILY CALL SUMMARY AUTOMATION HARDENED
- Continued hardening the monday.com daily call summary workflow used for call-center reporting boards
- Confirmed canonical board structure for both Queue Stats 2026 and Agent Stats 2026:
  - one group per queue/operator
  - one parent item per month
  - one day subitem per day
- Updated the daily sync/repair workflow so repair runs can automatically prune known legacy monday.com structures:
  - old `Week of ...` queue parent items
  - old flat dated agent items such as `YYYY-MM-DD - Staff Name`
- Cleaned leftover legacy items from Queue Stats 2026 and Agent Stats 2026 after approval from Ally in the dedicated Ally channel
- Documented the canonical monday daily summary rules and repair workflow in:
  - `/home/aiadmin/.openclaw/workspace/ally/MONDAY_DAILY_CALL_SUMMARY_SPEC.md`


====================================================
2026-05-04 (Session 23 — Weekly RTC reports and platform usage report)
====================================================

RTC WEEKLY REPORT AUTOMATION RUN COMPLETED
- The scheduled `rtc-weekly-reports` automation ran for the previous Monday-Sunday period: April 27, 2026 through May 3, 2026
- Generated the weekly RTC Hotline report set and uploaded all four PDFs to SharePoint under `RTC Hotline Reports/Weekly/`:
  - `RTC Hotline - Call Flow Report - 0427 - 0503.pdf`
  - `RTC Hotline - Eligible Zip Codes - 0427 - 0503.pdf`
  - `RTC Hotline - Non-Eligible Zip Codes by Town - 0427 - 0503.pdf`
  - `SLS RTC Referrals & Demographics Report - 0427 - 0503.pdf`
- Created a draft email in Matt's mailbox with subject:
  - `RTC Hotline Data Reports - April 27, 2026 - May 3, 2026`
- Confirmed the draft was created only, not sent, and that exactly four attachments were present
- Verified Zoom Contact Center cap handling during the run; 2026-04-27 hit the 10,000-record cap and was split into 4-hour windows
- Weekly run summary:
  - 41,457 Zoom Contact Center records fetched
  - 614 external inbound calls
  - 313 eligible calls
  - 51 non-eligible calls

WEEKLY PLATFORM USAGE REPORT RUN COMPLETED
- The scheduled weekly usage report automation generated and committed:
  - `reports/weekly-2026-04-27.html`
- Pulled live usage data where available and emailed the report from `Rocky@slsct.org` to `mdugan@slsct.org`
- Committed report to `SLSRocky/rocky-readme`:
  - commit `c4de334`
- Reported platform status for the week:
  - Twilio: 158 SMS messages, $1.42 SMS cost, $4.37 total weekly spend
  - Vercel: account/project API access live; detailed usage endpoint blocked by plan/API limit (`plan_upgrade_required`)
  - Brave Search: usage totals unavailable from current tooling/API access
  - Anthropic/Claude: reporting endpoints unavailable with current credentials; admin key needed



====================================================
2026-05-05 (Session 24 — RTC report fixes, April funnel repair, and usage cron cleanup)
====================================================

RTC REPORT AUTOMATION HARDENED
- Fixed weekly and monthly RTC ZIP/town mapping so report town distributions use real caller ZIP fields only:
  - `zipcode.Digits`
  - `ESP zipcode.Digits`
  - `Zip Code`
- Excluded routing ZIP variables such as `CLS-ZipCode`, `GHLA-ZipCode`, and `NHLAA-ZipCode` from town mapping after they caused an Eligible ZIP report to show `Non-CT 100%`
- Regenerated and re-uploaded corrected Apr 27-May 3 weekly RTC PDFs to SharePoint and created a new corrected Outlook draft for Matt
- Added the missing `SLS RTC Referrals & Demographics Report` attachment to monthly RTC report generation
- Updated the monthly RTC cron/job flow so future monthly drafts expect and attach all four report PDFs
- Fixed RTC demographics crosstabs so preferred rows are kept but additional observed categories are appended instead of dropped; this preserved a `Trans woman` Gender row and corrected April demographic totals
- Regenerated/re-uploaded April monthly RTC PDFs and created fresh four-attachment Outlook drafts after each correction
- Relevant code commits in the workspace/reporting repo:
  - `916fea8 Fix RTC eligible ZIP town mapping`
  - `8cba227 Add monthly RTC referrals report attachment`
  - `5d8aff9 Include observed demographic categories in RTC reports`

APRIL FUNNEL REPORT AUTOMATION REPAIRED
- Ran the April 2026 Monthly Funnel Report workflow and created the `Updated Monthly Funnel Report` Outlook draft for Matt
- Fixed the monthly funnel job so chart PDF rendering is month-aware instead of hard-coded for prior months
- Fixed April funnel chart line breaks by backfilling blank current-year history columns from existing monthly output workbooks before plotting
- Regenerated, visually verified, uploaded, and replaced corrected April SLS and RTC funnel chart PDFs on the existing Outlook draft
- Relevant code commits in the workspace/reporting repo:
  - `9eb337b Fix monthly funnel report drafting`
  - `b784dfd Fix funnel chart history line breaks`

ZOOM CONTACT CENTER AD HOC REPORTING CAPABILITY USED
- Produced aggregate-only Zoom Contact Center pie chart reports for SLS Main Hotline Main Menu choices from Jan. 1, 2025 through May 5, 2026
- Created an Outlook draft for Matt with two PDF attachments:
  - CT Benefits vs Gov Benefits choices
  - Full first-level Main Menu choices
- Refined the all-choices pie chart to use a non-overlapping legend layout and replaced the attachment on the existing draft

CRON CONFIGURATION CLEANUP
- Removed the `Weekly Usage Report` Gateway cron job after Matt said the Rocky usage weekly reports were no longer useful
- Deleted cron job id `2786974f-3e94-4273-9a28-f61a582b0c10`



====================================================
2026-05-06 (Session 25 — AssetPanda Dell serial cleanup)
====================================================

ASSETPANDA DELL ASSET DATA CLEANUP COMPLETED
- Built and used a targeted AssetPanda audit/update helper for Dell hardware records, including assets identified by product/manufacturer text such as `Dell`, `Latitude`, and `Optiplex`
- Found 143 matching Dell-related assets for review
- Updated 132 assets so Dell serial values were copied into the dedicated Dell fields:
  - Dell Service Tag
  - Dell Express Service Code
- Preserved AssetPanda uniqueness constraints and skipped blocked duplicate Service Tag values rather than forcing unsafe writes
- Known skipped/blocked monitor records where AssetPanda rejected non-unique Service Tags:
  - asset IDs 212, 233, 236, 238, and 252
- Matt approved ignoring the remaining no-serial/manual-fix edge cases after the bulk cleanup
- Local audit/helper artifacts were kept under:
  - `/home/aiadmin/.openclaw/workspace/tmp/assetpanda_dell_tags/`
  - `/home/aiadmin/.openclaw/workspace/tmp/assetpanda_dell_service_tags.py`

CAPABILITY ADDED / CONFIRMED
- Rocky can now audit AssetPanda asset records for Dell-identifying product data and safely populate Dell-specific serial fields in bulk, with uniqueness/error handling and audit output for follow-up review

====================================================
2026-05-08 (Session 26 — Conflict Check Email design and MS365 shared mailbox scope planning)
====================================================

CONFLICT CHECK EMAIL WORKFLOW REVIEWED
- Reviewed the SharePoint `Conflict Check Email` folder in the MattRocky site, including:
  - `Project Conflict Check Email.docx`
  - `Email Body.docx`
- Confirmed the requested workflow design:
  - LegalServer staff action/API block calls a Rocky-hosted webhook
  - webhook fetches current case details from LegalServer
  - generated email includes client full name, DOB, and adverse party names
  - test mode forces recipient to `mdtech01@gmail.com` before any external-agency rollout
  - CC should include the primary assignment email and case email address
  - subject should be `Emergency conflict check, please`
- Recommended implementation pattern: small Vercel webhook, shared-secret validation, LegalServer read, MS365 Graph send, minimal logging with no client/adverse-party details in logs

MS365 / GRAPH MAILBOX SCOPE CHECK
- Performed a harmless Microsoft Graph send test using the proposed sender `slstransfers@slsct.org`; no message was sent
- Graph returned `404 ErrorInvalidUser`, showing Rocky's app could not currently resolve/send as that mailbox through its existing access scope
- Documented the next Exchange Online PowerShell steps for Matt:
  - add `slstransfers@slsct.org` to `rocky-ai-access@slsct.org`
  - verify group membership
  - test the existing Rocky app access policy against app id `845c0e8f-5f38-455f-af05-6dcab3cf669e`
- Status: planning/validation only; no production webhook or external-email sending capability was deployed yet


====================================================
2026-05-11 (Session 27 — RTC weekly report run)
====================================================

RTC WEEKLY REPORT AUTOMATION RUN COMPLETED
- The scheduled `rtc-weekly-reports` automation ran for the previous Monday-Sunday period: May 4, 2026 through May 10, 2026
- Generated the weekly RTC Hotline report set and uploaded all four PDFs to SharePoint under `RTC Hotline Reports/Weekly/`:
  - `RTC Hotline - Call Flow Report - 0504 - 0510.pdf`
  - `RTC Hotline - Eligible Zip Codes - 0504 - 0510.pdf`
  - `RTC Hotline - Non-Eligible Zip Codes by Town - 0504 - 0510.pdf`
  - `SLS RTC Referrals & Demographics Report - 0504 - 0510.pdf`
- Created a draft email in Matt's mailbox with subject:
  - `RTC Hotline Data Reports - May 4, 2026 - May 10, 2026`
- Confirmed the draft was created only, not sent, and that exactly four attachments were present
- Verified Zoom Contact Center cap handling during the run; no days required cap-splitting
- Weekly run summary:
  - 37,725 Zoom Contact Center records fetched
  - 522 external inbound calls
  - 239 eligible calls
  - 54 non-eligible calls
- Confirmed the temporary `/tmp/rtc` workspace was removed by the pipeline cleanup step

CAPABILITY STATUS
- No new platform connection or configuration was added today; this was a successful routine run of the existing RTC weekly reporting capability

====================================================
2026-05-12 (Session 28 — slstransfers shared mailbox email capability verified)
====================================================

MS365 / GRAPH SHARED MAILBOX SEND CAPABILITY VERIFIED
- Checked Rocky's Microsoft Graph access for `slstransfers@slsct.org` after the shared mailbox scope work from the conflict-check email planning
- Confirmed Graph can access the `slstransfers@slsct.org` mailbox folders/messages even though direct user-object lookup returned `404`, consistent with shared/hidden mailbox behavior
- Verified Rocky can send email from `slstransfers@slsct.org` via Microsoft Graph with approved test sends:
  - internal test to `mdugan@slsct.org`: Graph returned `202 Accepted`
  - one-time approved external test to `mdtech01@gmail.com`: Graph returned `202 Accepted`
- This confirms the `slstransfers@slsct.org` sender is available for the planned conflict-check email workflow once the production workflow is built and separately approved

BOUNDARY / SAFETY NOTE
- The external Gmail send was a one-time approved test only
- Standing email boundary remains: Rocky sends only to `mdugan@slsct.org` by default unless Matt explicitly approves a specific different recipient/action

====================================================
2026-05-13 (Session 29 — LegalServer Conflict Check Email webhook built and configured)
====================================================

CONFLICT CHECK EMAIL WEBHOOK BUILT AND DEPLOYED
- Created the Vercel project `legalserver-conflict-check-email` for the LegalServer emergency conflict-check email workflow
- Production endpoint configured at:
  - `https://legalserver-conflict-check-email.vercel.app/api/conflict-check-email`
- Added shared-secret validation with the required `x-rocky-secret` request header
- Implemented request validation for LegalServer-provided fields including client name, DOB, adverse party data, primary assignment email, case email, and selected conflict-check destination
- Added safe adverse-party parsing for LegalServer formatted text:
  - strips `AP:` labels
  - ignores metadata lines such as `State: CT`
  - joins multiple adverse parties with `; `

MS365 EMAIL GENERATION / FORMATTING ADDED
- Connected the webhook to Microsoft Graph sendMail using the approved `slstransfers@slsct.org` sender configuration
- Implemented HTML email output with:
  - subject `Emergency conflict check, please`
  - bold `Client:`, `DOB:`, and `Adverse Party:` labels
  - a blank line between DOB and Adverse Party
- Test-send mode was used first with `mdtech01@gmail.com`, then removed before live-routing configuration

LIVE ROUTING CONFIGURED, THEN SAFELY PAUSED
- Added live recipient routing support:
  - always TO `slstransfers@slsct.org`
  - CLS routes to `clsalltransfersfromsls@ctlegal.org`
  - NHLAA routes to `NHLAAReferrals@nhlegal.org`
  - CC includes primary assignment email and case email
- Added fail-safe handling for unknown/unmapped `conflict_check_email` values so the webhook reports a missing mapped recipient rather than guessing or falling back to a test address
- Enabled live routing after Matt approved it, then later paused actual sending while Matt moves the LegalServer API call to a second form so the selected conflict-check destination is saved before the API block runs
- Current production state at end of day:
  - `CONFLICT_CHECK_SEND_ENABLED=0` — sending paused
  - `USE_LIVE_CONFLICT_CHECK_ROUTING=1` — live routing remains active for dry-run previews
  - `TEST_CONFLICT_CHECK_TO` removed

VERIFICATION / AUDITABILITY
- Verified unauthenticated requests return `401`
- Verified authenticated dry-run requests return `mode: dry_run_no_email_sent` while sending is paused
- Added route logging for non-client-body routing metadata only, including routing mode, send-enabled status, selected destination, resolved recipients, CC count, and missing-field status
- Local project folder:
  - `/home/aiadmin/.openclaw/workspace/legalserver-conflict-check-email/`

CAPABILITY ADDED
- Rocky can now host a LegalServer-triggered conflict-check email webhook on Vercel, generate formatted MS365 email content, route conflict-check requests to the correct transfer mailbox/external agency recipients, and safely pause or dry-run sends while preserving live routing previews


====================================================
2026-05-14 (Session 30 — Conflict Check Email live enablement and parser hardening)
====================================================

CONFLICT CHECK EMAIL LIVE SENDING ENABLED
- Matt moved the LegalServer API call to a second form/action so the saved `conflict_check_email` value is available before the webhook runs
- Re-enabled production sending for the `legalserver-conflict-check-email` Vercel project:
  - `CONFLICT_CHECK_SEND_ENABLED=1`
  - `USE_LIVE_CONFLICT_CHECK_ROUTING=1`
- Production endpoint remains:
  - `https://legalserver-conflict-check-email.vercel.app/api/conflict-check-email`
- Confirmed live recipient routing remains:
  - always TO `slstransfers@slsct.org`
  - CLS also TO `clsalltransfersfromsls@ctlegal.org`
  - NHLAA also TO `NHLAAReferrals@nhlegal.org`
  - CC includes primary assignment email and case email

LEGALSERVER CLIENT-NAME HTML CLEANUP ADDED
- LegalServer sent `client_full_name` as an HTML anchor in at least one real test payload
- Patched the email builder to strip HTML tags/entities from client full name while preserving the visible name only
- Confirmed the email preview no longer includes anchor tags or `href` content in the client-name field

VERIFICATION / FINAL STATE
- Authenticated verification probes confirmed live routing previews with `sendEnabled:true`
- Smoke tests passed locally after the client-name HTML cleanup
- Redeployed the Vercel production alias after the parser fix
- Matt completed a real LegalServer second-form test and confirmed the workflow was working: "we are golden"

CURRENT CAPABILITY STATUS
- The LegalServer Conflict Check Email workflow is now production-ready and live:
  - LegalServer posts JSON to Rocky's Vercel webhook with `x-rocky-secret`
  - webhook validates required fields and destination routing
  - email is sent from `slstransfers@slsct.org` through Microsoft Graph
  - external routing supports CLS and NHLAA destinations with safe failure for unknown values
  - LegalServer adverse-party formatted text and client-name HTML are normalized before email generation

SECURITY / FOLLOW-UP NOTE
- Rotate the webhook shared secret when convenient because the `x-rocky-secret` appeared in a Discord screenshot during setup/testing

====================================================
2026-05-18 (Session 31 — RTC weekly report run)
====================================================

RTC WEEKLY REPORT AUTOMATION RUN COMPLETED
- The scheduled RTC weekly reporting automation ran for the previous Monday-Sunday period: May 11, 2026 through May 17, 2026
- Generated the weekly RTC Hotline report set and confirmed all four report PDFs were attached to the draft email:
  - `RTC Hotline - Call Flow Report - 0511 - 0517.pdf`
  - `RTC Hotline - Eligible Zip Codes - 0511 - 0517.pdf`
  - `RTC Hotline - Non-Eligible Zip Codes by Town - 0511 - 0517.pdf`
  - `SLS RTC Referrals & Demographics Report - 0511 - 0517.pdf`
- Created a draft email in Matt's mailbox with subject:
  - `RTC Hotline Data Reports - May 11, 2026 - May 17, 2026`
- Confirmed the draft was created only, not sent, and that exactly four attachments were present
- Verified Zoom Contact Center cap handling during the run; no days required cap-splitting
- Weekly run summary:
  - 38,123 Zoom Contact Center records fetched
  - 460 external inbound calls
  - 225 eligible calls
  - 34 non-eligible calls
- Confirmed the temporary `/tmp/rtc` workspace was removed by the pipeline cleanup step

CAPABILITY STATUS
- No new platform connection or configuration was added today; this was a successful routine run of the existing RTC weekly reporting capability

====================================================
2026-05-19 (Session 32 — AssetPanda inventory form OCR and attachment workflow)
====================================================

ASSETPANDA ATTACHMENT API DISCOVERY
- Confirmed AssetPanda v3 document attachment endpoints work with Rocky's existing AssetPanda bearer token for Assets entity `208780`:
  - `GET /v3/attachments?entity_id=208780&entity_object_id=<object_id>&type=Document`
  - `POST /v3/group/objects/<object_id>/attachments` with multipart `file=<pdf>` and `type=Document`
- Verified successful pilot upload of `gisou.pdf` to AssetPanda asset `377` / object `69d679692742932aca2e2ada` with returned document id `9910130`.

SHAREPOINT INVENTORY FORMS PROCESSING
- Used Microsoft Graph SharePoint access against Matt's `AssetPanda/Inventory Forms` folder and the `new forms` subfolder containing signed staff laptop inventory PDFs.
- Built local OCR/download/render/match processing support under:
  - `/home/aiadmin/.openclaw/workspace/tmp/inventory_forms_new/`
  - `/home/aiadmin/.openclaw/workspace/tmp/assetpanda_process_new_forms.py`
- Added audit outputs for verification and follow-up:
  - `process_new_forms_result_verified.json`
  - `unmatched_new_forms.csv`
  - `laptops_missing_pdf_forms.csv`

CAPABILITY ADDED
- Rocky can now process signed laptop inventory PDFs from SharePoint, OCR/render forms as needed, match forms to AssetPanda laptop asset records, upload the signed PDFs as AssetPanda Document attachments, and verify the resulting document links through the AssetPanda API.

WORK COMPLETED
- Original `Inventory Forms` folder: OCR/matched, uploaded, and verified 5 PDFs.
- `new forms` subfolder: found 69 PDFs; exactly matched, uploaded, and verified 52; skipped 17 unmatched forms with no ambiguous uploads.
- Produced follow-up lists for unmatched forms and laptop records still missing any PDF document attachment.


====================================================
2026-05-20 (Session 33 — Zoom meeting-history retention investigation)
====================================================

ZOOM MEETING HISTORY CHECK
- Investigated whether `rpatnode@nolsw.org` appeared as a participant in meetings hosted by `mprovost@slsct.org`.
- Confirmed `mprovost@slsct.org` is visible through the existing Zoom API connection.
- Zoom returned 17 hosted meetings for that user in December 2025; participant checks on those returned meetings found 0 matches for `rpatnode@nolsw.org`.
- For January-November 2025, Zoom's live report API returned the retention-window error that reports can only be queried for a month within the last six months.

CAPABILITY STATUS
- No new platform connection or configuration was added today.
- The existing Zoom meeting-report access was verified, and its practical retention limit was documented for future searches: older meeting participant history may require calendar records, a saved Zoom export/archive, or another retained source.
====================================================
2026-05-26 (Session 34 — MS365 mailbox/archive search investigation)
====================================================

MS365 MAILBOX SEARCH INVESTIGATION
- Matt asked Rocky to search his mailbox/online archive for evidence of when SLS-CT staff went work-from-home during COVID.
- Used the existing Microsoft 365 / Microsoft Graph application access for `mdugan@slsct.org` as Sensitive read access.
- Built temporary local mailbox-search helpers under the workspace `tmp/` area to query mail folders and search terms without committing mailbox contents.
- Confirmed the existing app registration also has an Exchange Online app token role available: `Exchange.ManageAsApp`.

CAPABILITY / LIMITATION DOCUMENTED
- Rocky can perform targeted Microsoft Graph mailbox searches against Matt's accessible mailbox and summarize results without exposing full private email bodies.
- Microsoft Graph folder/message access did not expose useful Online Archive contents for this investigation; visible archive-related folders returned no listed items for the tested paths.
- Microsoft Graph Search API for messages was not usable with the current application-permission setup for mail entities, so deeper Online Archive searching may require an Exchange Online / Purview eDiscovery path or delegated/admin-approved tooling.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing MS365 mailbox-search capability was exercised, and the practical limitation around Online Archive access was documented for future searches.


====================================================
2026-05-27 (Session 35 — Conflict-check sender update and Zoom annual answered-call counts)
====================================================

LEGALSERVER CONFLICT CHECK EMAIL SENDER UPDATED
- Updated the production Vercel configuration for `legalserver-conflict-check-email` so generated emergency conflict-check emails send from the shared mailbox `slstransfers@slsct.org` instead of Matt's mailbox.
- Confirmed Microsoft Graph app access to `slstransfers@slsct.org` with a non-sending mailbox probe before making the change.
- Replaced the production `MS365_SEND_MAILBOX` environment variable and redeployed the production alias:
  - `https://legalserver-conflict-check-email.vercel.app`
- Verification completed with the project's check script and Vercel production deployment status.
- No test email was sent during this configuration change.

ZOOM CONTACT CENTER ANNUAL ANSWERED-CALL COUNTS
- Used the existing Zoom Contact Center API access to calculate answered inbound-call counts for Screener-English, Screener-Spanish, and Operator queues for calendar years 2024 and 2025.
- Final 2024 answered queue-occurrence counts:
  - Screener-English: 12,546
  - Screener-Spanish: 3,470
  - Screener combined: 16,016
  - Operator: 13,377
- Final 2025 answered queue-occurrence counts:
  - Screener-English: 16,762
  - Screener-Spanish: 2,874
  - Screener combined: 19,636
  - Operator: 8,683
- Added reusable local helper/checkpoint scripts for annual Zoom answered-call count scans under the workspace `tmp/` area.

CAPABILITY STATUS
- New production configuration added: the LegalServer conflict-check email app now uses the shared transfer mailbox as its sender through the `MS365_SEND_MAILBOX` setting.
- Existing Zoom Contact Center reporting capability was extended with reusable annual answered-call count tooling.


====================================================
2026-05-28 (Session 36 — SharePoint PST search staging)
====================================================

PST SEARCH WORKFLOW STAGED
- Matt asked whether Rocky can search Outlook mailboxes where Matt has delegate access; clarified that Rocky can only search mailboxes exposed through the configured Microsoft 365 / Microsoft Graph access, not automatically every mailbox Matt can personally open.
- Matt asked whether uploading a `.pst` file to SharePoint would allow Rocky to search it. Confirmed that an approved SharePoint location can be used as a read-only staging path for targeted PST extraction/search work.
- Matt created the SharePoint folder `MattRocky / Documents / PST Search` for the PST upload.
- Rocky checked the folder through Microsoft Graph and confirmed the `PST Search` folder exists; at check time the folder was still empty because the PST upload/sync had not completed.
- Target search was defined for a single email with subject approximately/exactly `2/9/21 schedule`, dated 2021-02-09 around 9:37 AM, with export desired as `.eml` or `.msg` if found.

CAPABILITY STATUS
- No new external platform connection or production configuration was added today.
- Existing SharePoint / Microsoft Graph access was confirmed usable for a controlled PST staging workflow.
- PST extraction/search tooling was not installed yet; next step is to add or use suitable local PST tooling once the file is available, then extract only the requested target email.


====================================================
2026-05-30 (Session 37 — SharePoint image OCR to highlighted Word document)
====================================================

SHAREPOINT OCR DOCUMENT CREATION
- Matt created a new SharePoint folder named `Kayla` in the Matt & Rocky SharePoint site and asked Rocky to OCR the images into a Word document.
- Used existing Microsoft Graph / SharePoint access to list and download 21 image files from the `Kayla` folder.
- Used the local PaddleOCR/Python environment to OCR the images, including rotation handling for sideways screenshots.
- Built a local image-processing workflow to detect visible colored circle/marker regions in the source images and apply matching text shading in the generated Word document.
- Generated `Kayla OCR Text.docx` with:
  - 21 processed images
  - 346 OCR text lines
  - 237 color-shaded lines
  - low-confidence OCR line tracking for review
- Uploaded the finished Word document back to the same SharePoint folder through Microsoft Graph.
- Verified the uploaded file exists in SharePoint with the expected name and size.

CAPABILITY ADDED
- Rocky can now process a SharePoint folder of image files, perform OCR locally, infer simple colored annotation groupings, generate a formatted `.docx` with highlighted/shaded text blocks, and upload the finished document back to SharePoint.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing SharePoint / Microsoft Graph access was extended into a repeatable OCR-to-Word document workflow for image batches.


====================================================
2026-06-01 (Session 38 — Staff ISP Reports automation and survey document conversion)
====================================================

STAFF ISP REPORTS / ZOOM SIGN-IN-OUT REPORTING
- Matt created a SharePoint folder named `Staff ISP Reports` in the MattRocky site and uploaded an example workbook, `December 2025 - processed_ip_data.xlsx`, as the target format.
- Verified existing Microsoft Graph / SharePoint access can read and write the new folder.
- Built local reporting script:
  - `/home/aiadmin/.openclaw/workspace/staff_isp_report.py`
- The script pulls Zoom account sign-in/sign-out activity from `/v2/report/activities`, enriches unique IP addresses locally with a persistent cache, writes Excel workbooks matching Matt's example format, and can upload the generated workbook to SharePoint.
- Required Zoom Server-to-Server OAuth scope added by Matt and verified:
  - `report:read:user_activities:admin`
- Output columns now match the example workbook:
  - User Email, Time, Type, IP Address, Client Type, Version, Provider, City, State, Company
- Generated and uploaded May 2026 report to MattRocky SharePoint `Staff ISP Reports`:
  - `May 2026 - processed_ip_data.xlsx`
  - 1,987 rows, 170 unique IPs, 0 blank providers
  - Sign in: 1,663; Sign out: 324
- Backfilled and uploaded January-April 2026 reports to the same SharePoint folder:
  - January: 1,552 rows / 401 unique IPs
  - February: 1,606 rows / 409 unique IPs
  - March: 2,148 rows / 464 unique IPs
  - April: 2,208 rows / 220 unique IPs
- Verified no recurring OpenClaw or local cron job exists yet for Staff ISP Reports.
- Recommended future schedule: run monthly on the 1st, generating/uploading the previous calendar month.

CAPABILITY ADDED
- Rocky can now generate monthly Staff ISP sign-in/sign-out reports from Zoom activity logs, enrich IP metadata locally with caching, produce Excel workbooks in SLS-CT's requested format, and upload the reports to SharePoint.

YULAA SURVEY DOCUMENT CONVERSION
- Matt uploaded an Excel workbook containing a YULAA survey layout and asked Rocky to convert it to Word.
- Created `YULAA Survey.docx` from the workbook while preserving question order and listing available choice options.
- Verified the DOCX package and confirmed LibreOffice could convert/open it successfully.
- Uploaded `YULAA Survey.docx` to the root of the MattRocky SharePoint Documents library at Matt's request and verified it through Microsoft Graph.

CAPABILITY STATUS
- New Zoom reporting scope verified for account activity reports.
- Existing SharePoint / Microsoft Graph access was used for controlled report/document upload workflows.
- No recurring Staff ISP automation has been scheduled yet.

====================================================
2026-06-02 (Session 39 — Milford residential property-purchase exports)
====================================================

PUBLIC PROPERTY PURCHASE EXPORTS
- Matt asked whether Rocky could gather recent residential property-purchase data for Milford, CT.
- Avoided private MLS scraping and access-control bypasses; used public/official-ish property records instead.
- Investigated Milford land records/IQS, Milford GIS/ArcGIS, CT open data, and Vision Government Solutions.
- Found Milford GIS/ArcGIS sale data was stale through 2021, while Vision Government Solutions provided usable residential and condominium sale results.
- Built local extraction scripts under the workspace `tmp/` area for 2025 and 2026 Milford residential purchase exports.
- Generated Excel exports containing buyer/owner and purchased-property details:
  - `Milford CT 2025 Residential Property Purchases.xlsx` — 497 rows; 375 Residential and 122 Res Condo; sale dates 2025-01-03 through 2025-12-30.
  - `Milford CT 2026 Residential Property Purchases.xlsx` — 93 rows; 61 Residential and 32 Res Condo; sale dates available at run time 2026-01-02 through 2026-04-06.
- Uploaded both workbooks to the MattRocky SharePoint site. Matt moved them to the `MLS Scrape` folder; use that SharePoint folder for future property-purchase exports.

CAPABILITY ADDED
- Rocky can now produce controlled residential property-purchase Excel exports from public municipal/property-record sources, avoiding private MLS systems and documenting source limitations.
- Data handling note: buyer names and property addresses are public-record information but still personal information; future exports should stay purpose-limited and avoid unnecessary columns.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing SharePoint / Microsoft Graph access was used to deliver the generated workbooks.

====================================================
2026-06-03 (Session 40 — YULAA Judicial extraction workflow, policy updates, and LegalServer IFAR note batch)
====================================================

YULAA JUDICIAL EXTRACTION PROTOTYPE
- Started the YULAA Project workflow using a SharePoint project folder and a LegalServer API report as the source of eligible matters.
- Confirmed authenticated LegalServer LIVE API reads can retrieve source report rows, matter UUIDs, notes, docket URLs, legal problem codes, and relevant custom fields needed for YULAA processing.
- Built local prototype artifacts under the workspace `tmp/` area, including a temporary SQLite processing database and Python scripts for case review documents and exception-log generation.
- Confirmed CT Judicial docket pages and attached PDF documents can be inspected for disposition and stipulation data.
- Confirmed many Judicial complaint/stipulation PDFs are scanned/image-only, and reused the local PaddleOCR environment for reliable OCR extraction.
- Added logic to distinguish normal Judicial pages from pages that return HTTP 200 but state the case is not found or not electronically available.

YULAA EXTRACTION RULES ESTABLISHED
- Defendant first advised by SLS: use the earliest IFAR note date from LegalServer notes API; do not use the report `date_posted` field or earliest general note date.
- Housing subsidy: mark Yes if any IFAR note contains `#housingsubsidy#` or if the Legal Problem Code starts with `61` or `64`.
- Stay of Execution through date: select the latest valid Judicial stipulation document, OCR the PDF, and extract the stay-through date from the stipulation text.
- LegalServer custom-field write rule: only set YULAA processed fields after Judicial data is successfully pulled. This was dry-run tested only; no YULAA LegalServer custom-field write-back was performed.

SHAREPOINT YULAA OUTPUTS
- Created and iterated SharePoint YULAA Project output documents, including a merged exception log and a one-case question-data review document.
- Replaced the initial separate exception logs with a single `LOG - YULAA Exceptions.docx` document containing sections for missing docket URL, Judicial case not found, Judicial without disposition, and missing IFAR notes.
- Cleared sample case-specific rows from the merged exception log after extraction was verified, preserving formatting and section structure.
- Verified generated YULAA documents avoid `Created by Rocky` attribution text.

YULAA AUTOMATION CONFIGURATION
- Created OpenClaw cron job `YULAA weekly Judicial extraction` to run Mondays at 8:00 AM America/New_York.
- Guardrails for the weekly job: LegalServer reads only, CT Judicial reads/OCR, local temp artifacts, and SharePoint YULAA Project output/log updates are allowed; no LegalServer write-back without explicit approval.
- Configured the weekly workflow notes so, after updating the SharePoint exception log, the updated copy should be emailed to Matt and Ally Stratos only for this specific YULAA delivery workflow.
- Documented the user-facing project aliases Matt/Ally can use: `YULAA Project` and `YULAA weekly Judicial extraction app`.

SECURITY / PRIVACY DECISIONS UPDATED
- Reviewed the SharePoint `Security-Privacy-Decisions.txt` file and found it was behind current operating decisions.
- With Matt's approval, updated the SharePoint document to `Last Updated: 2026-06-03` and expanded it through Decisions #1-#16.
- Added durable policy notes covering Ally access boundaries, SharePoint handling, mailbox/wiki guardrails, credential-storage standards, SMS/Twilio boundaries, LegalServer write/dry-run posture, public-record export minimization, Rocky's inability to change its own permissions, and the YULAA Judicial-success-before-write rule.

LEGALSERVER IFAR HOUSING-SUBSIDY NOTE BATCH
- Matt provided a spreadsheet of 42 unique LegalServer matter/case IDs and explicitly approved adding IFAR notes with the `#housingsubsidy#` tag.
- Preflight resolved all 42 cases and confirmed none already had an IFAR note containing the tag.
- First attempted note creation was rejected by LegalServer because the required subject field was missing; no notes were created in that attempt.
- Retried with both subject and body set to `#housingsubsidy#`; 42 of 42 IFAR notes were created and verified.
- Local audit output was saved in the workspace `tmp/` area for traceability.

CAPABILITY ADDED
- Rocky can now prototype and run a controlled YULAA Judicial extraction pipeline combining LegalServer report/API reads, CT Judicial docket/document reads, OCR of scanned Judicial PDFs, SharePoint Word output generation, exception-log maintenance, and scheduled weekly orchestration with explicit LegalServer write guardrails.
- Rocky can perform approved, preflighted LegalServer IFAR note batch writes with verification and local audit output.


====================================================
2026-06-05 (Session 41 — Twilio outgoing SMS report and YULAA continuity checkpoint)
====================================================

TWILIO OUTGOING SMS REPORTING
- Matt asked whether Rocky can run Twilio reports and then requested all outgoing SMS messages grouped by sending phone number.
- Confirmed existing Twilio API access is usable for read-only reporting while preserving the permanent SMS guardrails: no Twilio settings changes, no outbound texts except to Matt's approved number, and no message-body/recipient-number collection unless explicitly justified.
- Built a local metadata-only reporting script under the workspace `tmp/` area:
  - `/home/aiadmin/.openclaw/workspace/tmp/twilio_outgoing_by_from_fast.py`
- Initial all-message pagination attempt hit a five-minute safety timeout; switched to a safer report method that lists current Twilio IncomingPhoneNumbers and queries Messages filtered by each `From` number.
- Generated final CSV:
  - `/home/aiadmin/.openclaw/workspace/tmp/twilio_reports/outgoing_sms_by_sending_number_20260605_132526.csv`
- Report scope/results:
  - 17 current Twilio sending numbers checked
  - 323,607 outgoing SMS messages
  - 392,925 message segments
  - Estimated Twilio message charges: about $1,788.23, based on Twilio price metadata
- Main operational red flag identified: sending number `+14752553552` accounted for 317,954 outgoing messages and had very high failed/undelivered counts, worth deeper follow-up if Matt asks.

YULAA CONTINUITY CHECKPOINT
- Verified the current YULAA housing-subsidy question logic against the actual local script, not just memory.
- Current implementation marks housing subsidy `Yes` if any IFAR note contains literal `#housingsubsidy#`, or if the Legal Problem Code starts with `61` or `64`; otherwise it returns `No`.
- Important caveat documented: the tag check is currently exact lowercase, so mixed-case variants like `#HousingSubsidy#` would not match unless patched to case-insensitive matching.
- Confirmed sample case `25-0374051` returns housing subsidy `Yes` because Legal Problem Code starts with `64`, even without the IFAR tag.
- Documented handoff guidance for Ally's isolated Rocky session: use the project anchors `YULAA Project` or `YULAA weekly Judicial extraction app`, plus the SharePoint YULAA Project documents and local `tmp/yulaa_*` artifacts.

CAPABILITY ADDED
- Rocky can now produce aggregate Twilio outgoing SMS reports by sending number using existing Twilio API access, with privacy-preserving defaults that avoid message bodies and recipient-level data.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing Twilio reporting access was extended into a reusable outgoing-SMS-by-sender reporting workflow.
- Existing YULAA logic and project handoff anchors were verified and documented for continuity across isolated sessions.

====================================================
2026-06-08 (Session 42 — YULAA production batch run and LegalServer note-type cleanup)
====================================================

YULAA PRODUCTION BATCH RUN
- Matt approved running the expanded YULAA workflow as a background/batched production pipeline against the LegalServer YULAA report.
- Established production guardrails: skip and log cases missing docket URLs, invalid/unusable CT Judicial pages, Judicial pages without disposition, and retryable processing errors; only successfully processed cases are imported/updated in monday.com and marked processed in LegalServer.
- Processed an unexpectedly large LegalServer report result set of 5,758 rows using an 8-worker local batch pattern instead of one large OCR/process run.
- Final production outcome:
  - 6 cases imported/updated in monday.com and verified.
  - 6 corresponding LegalServer YULAA write-backs verified with `yulaa_yes_no_471=true` and `yulaa_processed_date_472=2026-06-08`.
  - 3,279 cases logged as missing docket URL.
  - 2,471 cases logged as invalid/not-found Judicial page or bad URL value.
  - 2 cases remained as processing errors after retry/final processing.
- Corrected a final import issue where several monday.com disposition/date/stay fields were initially blank after a re-fetch parsing miss; patched the six active monday.com rows from batch-confirmed evidence and verified disposition data plus ZIP code mapping.
- Regenerated the corrected `LOG - YULAA Exceptions.docx`, uploaded it to the SharePoint YULAA Project folder, and emailed the corrected log to Matt and Ally Stratos.
- Removed the temporary YULAA batch monitor cron after completion so it would stop rechecking.

LEGALSERVER CUSTOM FIELD CLEARING LESSON
- Confirmed that LegalServer v2 top-level `null` updates can return success while not clearing UI-backed custom field storage.
- Confirmed the reliable clearing pattern for these LegalServer custom fields: v1 `PATCH /api/v1/matters/{case_uuid}` with `custom_fields` keyed by database field name and value `%empty%`.
- Applied the fix narrowly to live case `26-0426847`, clearing `yulaa_yes_no_471` and `yulaa_processed_date_472`, then verified both fields were null through the reliable custom-field query path.

LEGALSERVER AIDA ARUS NOTE-TYPE CLEANUP
- Matt approved a live LegalServer cleanup for report load 7813: change Aida Arus-created notes from `Case Notes` to `IFAR`.
- Built and ran a guarded update that changed only actual note records where the creator was Aida Arus / user ID 98 and current note type was `Case Notes`.
- Updated and verified 937 of 937 targeted notes to IFAR with 0 errors.
- Independent post-update rescan showed no remaining Aida-created `Case Notes` in the same matter set; the refreshed original report returned only 7 non-Case-Notes rows.

CAPABILITY ADDED
- Rocky can now run the YULAA workflow as a controlled batched production pipeline across thousands of LegalServer report rows, combining LegalServer reads/writes, CT Judicial docket/PDF extraction, OCR, monday.com updates, SharePoint exception-log delivery, and limited email distribution with verification gates.
- Rocky now has a verified LegalServer pattern for clearing UI-backed custom fields using the v1 `%empty%` sentinel when JSON `null` is ineffective.
- Rocky can perform approved, creator-scoped LegalServer note-type batch cleanups with preflight narrowing, live update verification, and post-update rescans.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing LegalServer, CT Judicial, monday.com, SharePoint, and MS365 email capabilities were combined into larger verified production workflows.

====================================================
2026-06-09 (Session 43 — YULAA docket recovery, LOG improvements, and monday.com map ZIP configuration)
====================================================

YULAA MISSING-DOCKET RECOVERY ENHANCEMENTS
- Expanded the YULAA workflow for cases missing `docket_url_174` in LegalServer.
- Added strict CT Judicial party-name/address discovery:
  - Searches public CT Judicial PartySearch only for exact client first/last name candidates.
  - Opens candidate Judicial case-detail pages and accepts a docket URL only when exactly one non-plaintiff party row matches the client's normalized name and mailing address.
  - Leaves ambiguous or incomplete matches skipped/logged instead of guessing.
- Added LegalServer note-derived docket discovery:
  - Scans LegalServer notes for CT civil docket-number patterns when `docket_url_174` is missing.
  - Validates each candidate against CT Judicial and accepts only a single exact client first/last non-plaintiff match.
  - Audit output stores note metadata and docket candidates only, not note bodies.
- Updated the durable batch worker so future YULAA runs try note-derived docket recovery first, then CT Judicial name/address recovery.
- Updated finalization so verified discovered docket URLs can be written back to LegalServer `docket_url_174`, including discovered cases that are later skipped because they have no usable disposition.

YULAA PRODUCTION RUNS AND LIVE CLEANUP
- Ran multiple approved YULAA production/rerun cycles against fresh LegalServer report manifests using the 8-worker batch pattern.
- Imported/created additional verified monday.com rows and marked corresponding LegalServer matters processed only after successful Judicial extraction.
- Performed approved, targeted LegalServer `docket_url_174` backfills for verified docket discoveries from name/address matching and note-derived docket matching.
- Added retry/backoff behavior for LegalServer 429 rate-limit responses during docket URL write-back.
- Added handling for literal `docket_url_174 = NONE`:
  - Treats `NONE` as terminal/no docket will ever exist.
  - Marks the matter YULAA processed in LegalServer.
  - Does not include those terminal NONE cases in the exception LOG.
- Patched finalization to fall back to batch-confirmed disposition data when a final CT Judicial re-fetch misses a disposition block, preventing blank disposition/date fields in monday.com.

YULAA EXCEPTION LOG IMPROVEMENTS
- Updated the SharePoint `YULAA Project/LOG - YULAA Exceptions.docx` workflow so Matter IDs in generated LOG tables are hyperlinks to LegalServer profile URLs.
- Added durable DOCX hyperlink generation to the finalizer for future LOG files.
- Added a first-page Summary table to the LOG with section counts, followed by a page break before detailed case lists.
- Updated the current SharePoint LOG in place with hyperlinks and the summary page, preserving the detailed case listings.
- Patched the finalizer so LOG section-count formatting is generated automatically, avoiding manual correction-email follow-up.

MONDAY.COM MAP ZIP CONFIGURATION
- Confirmed the YULAA monday.com board columns for client ZIP, City, and `Map: Zip Code` location.
- Patched the production Monday create/update workflow so future YULAA rows populate `Map: Zip Code` using ZIP centroid latitude/longitude plus address text from `api.zippopotam.us`.
- Built and ran a backfill for existing board rows with client ZIP values but empty map ZIP values.
- Verified the board ended with all current items that have client ZIP values also populated in the `Map: Zip Code` location column.

CAPABILITY ADDED
- Rocky can now recover missing YULAA docket URLs through two strict, auditable methods: LegalServer note-derived docket validation and CT Judicial name/address exact matching.
- Rocky can write verified recovered docket URLs back to LegalServer with readback verification and rate-limit handling.
- Rocky can treat explicit LegalServer `NONE` docket markers as terminal processed cases without re-logging them indefinitely.
- Rocky can generate YULAA exception LOG documents with summary counts and LegalServer hyperlinks automatically.
- Rocky can populate and backfill monday.com location/map columns using ZIP centroid coordinates for YULAA board mapping.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing LegalServer, CT Judicial, monday.com, SharePoint, and MS365 email capabilities were expanded into a more complete and resilient YULAA production workflow.

====================================================
2026-06-10 (Session 44 — YULAA resilience updates, RTC report source fix, and LegalServer note cleanup)
====================================================

RTC WEEKLY REPORT SOURCE FIX
- Investigated an RTC weekly referrals/demographics report that was unexpectedly returning only 2 cases.
- Confirmed the prior LegalServer saved report source was too narrow for recent weekly ranges and switched the weekly RTC referrals/demographics pipeline to the broader verified LegalServer saved report source.
- Reran the weekly RTC report automation, regenerated the corrected PDF set, uploaded the weekly PDFs, and created a fresh Outlook draft for Matt with the corrected attachments.

YULAA LOG AND HYPERLINK CORRECTIONS
- Clarified the YULAA LOG wording so the Imported / Updated section is explicitly labeled as Most Recent Run rather than cumulative history.
- Corrected LegalServer case-profile hyperlinks in the SharePoint `YULAA Project/LOG - YULAA Exceptions.docx` so generated links use the six-digit LegalServer matter-profile ID format required by the live site.
- Patched the durable YULAA LOG generation scripts so future generated LOG documents preserve the corrected Imported / Updated wording and correct LegalServer hyperlink target format.
- Verified the live SharePoint LOG retained all expected LegalServer hyperlink relationships after correction.

YULAA PRODUCTION RERUNS AND RETRY HANDLING
- Ran an approved full live YULAA rerun and delivered the updated LOG to SharePoint and by email to Matt and Ally after resolving a temporary SharePoint file lock.
- Reprocessed cases previously classified as Invalid / Not Found after Matt identified examples where CT Judicial pages were actually usable.
- Added a targeted invalid/not-found reprocess workflow that extracts affected cases from canonical batch output, reruns them in batches, merges corrected outcomes, and then finalizes normally.
- Separated CT Judicial transient ASP.NET error pages from true Invalid / Not Found results:
  - Detects HTTP-200 Judicial `Error Page` responses as retryable transient failures.
  - Retries detail-page reads with backoff.
  - Keeps persistent transient Judicial failures out of the Invalid / Not Found LOG category.
- Lowered future YULAA rerun/reprocess concurrency to reduce CT Judicial transient error responses.

YULAA LOCAL HOURLY RETRY CRON
- Added a local OS cron retry wrapper for YULAA invalid-case rechecks every hour on the hour without using model tokens.
- The wrapper uses a file lock, writes local logs, probes a known-good CT Judicial docket before running, and only starts the retry process when Judicial appears healthy.
- Confirmed the wrapper safely skips processing when CT Judicial is returning transient Error Page responses.

LEGALSERVER NOTE-TYPE CLEANUP
- Completed an approved LegalServer note-type cleanup for refreshed report 7813.
- Matched current report rows to live note UUIDs by matter and creator, then updated verified James Winkel-created `Case Notes` entries to `IFAR`.
- Verified all targeted note updates after PATCH and kept local audit files without storing or printing note bodies.

YULAA ARCHITECTURE CHECKPOINT
- Documented the current high-level YULAA architecture for continuity:
  - LegalServer report/API source.
  - Missing docket recovery.
  - CT Judicial validation, extraction, and OCR.
  - monday.com row create/update.
  - LegalServer write-back only after successful/approved criteria.
  - SharePoint LOG generation and limited email delivery.
- Confirmed the active durable scripts and weekly OpenClaw cron anchor for future YULAA maintenance.

CAPABILITY ADDED
- Rocky can now distinguish CT Judicial transient Error Page responses from true invalid/not-found docket pages and route them to retry-later handling instead of permanent exception categories.
- Rocky can run a local, token-free hourly YULAA retry wrapper with health probes and locking so Judicial outages do not trigger bad writes or unnecessary finalization.
- Rocky can regenerate YULAA LOG hyperlinks using the correct LegalServer matter-profile ID format and preserve corrected LOG section labels automatically.
- Rocky can repair and rerun targeted YULAA invalid/not-found batches from canonical batch artifacts instead of requiring a full workflow rerun every time.
- Rocky can perform approved LegalServer note-type cleanup for refreshed report exports with exact matching, serialized live writes, verification, and privacy-preserving audit output.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing LegalServer, CT Judicial, monday.com, SharePoint, MS365 email, Outlook draft, and local cron capabilities were hardened and combined into more resilient production workflows.

====================================================
2026-06-11 (Session 45 — YULAA retry guardrails, LegalServer IFAR cleanup, and WHPS registration checker)
====================================================

YULAA HOURLY RETRY AND FINALIZER HARDENING
- Fixed the YULAA finalizer's monday.com verification step after the monday.com `items(ids: [...])` GraphQL query failed on large ID batches.
- Patched verification to use smaller 25-item chunks after testing showed larger chunks either crashed or returned incomplete results.
- Temporarily disabled the local hourly YULAA retry cron during the repair/rerun window, then restored and verified the cron entry afterward:
  - `0 * * * * /home/aiadmin/.openclaw/workspace/tmp/yulaa_hourly_invalid_retry.sh`
- Reran the YULAA finalizer successfully and verified the clean result:
  - 161 imported/updated monday.com items.
  - 161 of 161 monday.com rows verified.
  - 161 LegalServer results.
  - 0 processing errors.
- Uploaded the corrected SharePoint `YULAA Project/LOG - YULAA Exceptions.docx` and sent the status email to Matt and Ally.

YULAA DELIVERY SAFETY GUARD
- Added a safety guard so hourly invalid/not-found retry runs cannot overwrite the canonical SharePoint LOG or email a misleading result when final processing errors remain.
- Patched the YULAA finalizer to honor `YULAA_SKIP_DELIVERY_ON_PROCESSING_ERRORS=1`:
  - If final processing has remaining errors, the run writes a local summary.
  - SharePoint upload and email delivery are skipped for that errored retry result.
- Patched the local hourly retry wrapper to set this guard variable automatically.
- Verified syntax and restored a clean canonical LOG/email result after the guarded change.

LEGALSERVER REPORT 7813 IFAR NOTE-TYPE CLEANUP
- Completed an approved live LegalServer note-type cleanup for refreshed report 7813.
- Pulled the authenticated report export and narrowed the update to verified Emma Lopez-created notes currently marked `Case Notes`.
- Dry-run matched target notes by matter and creator while excluding unrelated live Case Notes in the same matters.
- After Matt confirmed live execution, updated 233 notes from `Case Notes` to `IFAR` via the LegalServer notes API.
- Verified all 233 targeted notes as IFAR with 0 errors and preserved privacy by not printing or storing note bodies.

WHPS 2026-2027 REGISTRATION CHECKER
- Created a new OpenClaw cron job to watch for West Haven Public Schools general/non-kindergarten 2026-2027 new student registration opening.
- Job name: `WHPS 2026-2027 new student registration checker`.
- Schedule: daily at 8:00 AM America/New_York.
- Guardrail: do not treat the separate 26-27 Kindergarten Registration page as success.
- Success behavior: notify Matt through allowed safe channels with the correct registration link, then disable/remove the checker after notification.

CAPABILITY ADDED
- Rocky can now run YULAA hourly retry finalization with a delivery guard that prevents errored retry runs from replacing the canonical SharePoint LOG or sending misleading emails.
- Rocky can verify larger monday.com result sets more safely by chunking item lookups into smaller batches.
- Rocky can create targeted website-monitoring cron jobs for time-sensitive personal/administrative needs, with explicit success criteria and safe notification/removal behavior.
- Rocky can continue creator-scoped LegalServer note-type cleanups using exact matching, dry-run review, explicit approval, live update verification, and privacy-preserving audit output.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing LegalServer, monday.com, SharePoint, MS365 email, CT Judicial, local cron, and OpenClaw cron capabilities were hardened and extended into safer recurring operations.
====================================================
2026-06-12 (Session 46 — YULAA hourly retry optimization and duplicate-processing guard)
====================================================

YULAA HOURLY RETRY OPTIMIZATION
- Hardened the local YULAA hourly invalid/not-found retry flow so already-processed eligible cases are not rechecked or redelivered every hour.
- Patched the YULAA finalizer to live-check LegalServer custom fields before final eligible-case processing:
  - `yulaa_yes_no_471`
  - `yulaa_processed_date_472`
- Added logic to skip eligible cases that are already marked processed in LegalServer.
- Added logic to skip terminal no-docket writebacks that are already marked processed.
- Made monday.com verification handling safer when there are no Monday items to verify.
- Added `already_processed_skipped_count` to YULAA run summaries for clearer auditability.

DELIVERY GUARDRAIL
- Patched the hourly retry wrapper to set `YULAA_SKIP_DELIVERY_ON_NO_NEW=1`.
- With that guard enabled, hourly retry runs skip SharePoint LOG upload and email delivery when there are no newly processed cases.
- This prevents repeated hourly emails/LOG refreshes when the retry job only rediscovers cases already marked complete.

VERIFICATION
- Verified Python syntax with `py_compile`.
- Verified shell wrapper syntax with `bash -n`.
- Spot-checked the first 10 current eligible LegalServer cases and confirmed all were already marked processed with processed date `2026-06-12`.

CAPABILITY ADDED
- Rocky can now run YULAA hourly retry maintenance with duplicate-processing detection based on LegalServer processed flags.
- Rocky can suppress no-new-work YULAA hourly deliveries while still keeping local retry/audit behavior available.
- YULAA run summaries now expose skipped already-processed counts, making recurring retry runs easier to interpret.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing LegalServer, monday.com, SharePoint/email delivery, and local cron capabilities were hardened to reduce duplicate checks and noisy retry output.
====================================================
2026-06-15 (Session 47 — YULAA weekly delivery and report filter hardening)
====================================================

YULAA WEEKLY JUDICIAL EXTRACTION DELIVERY
- Verified the weekly YULAA run artifact for the June 15 12:00 UTC scheduled batch.
- Confirmed there were no new LegalServer imports or updates in that run:
  - report rows reviewed: 5,774
  - already-processed cases skipped: 161
  - final imported/updated count: 0
  - processing errors after retry: 0
- Regenerated the SharePoint LOG document locally with Last Run Date `2026-06-15 12:00 UTC`.
- Uploaded the refreshed `YULAA Project/LOG - YULAA Exceptions.docx` to SharePoint.
- Emailed the updated LOG attachment to the approved recipients only: Matt Dugan and Ally Stratos.
- Confirmed the delivery step performed no LegalServer writes.

YULAA REPORT FILTER HARDENING
- Found that the standalone read-only weekly runner could fail when the SharePoint `Project YULAA.txt` report URL included a blank LegalServer report filter parameter.
- Patched the local weekly runner to sanitize/drop blank report filters before requesting the LegalServer report export.
- Avoided hours of duplicate read-only crawling by stopping the restarted standalone runner once the already-complete guarded batch result was verified and delivered.

CAPABILITY ADDED
- Rocky can now tolerate blank LegalServer report-filter parameters in the standalone YULAA weekly runner by sanitizing the report URL before export requests.
- Rocky can safely deliver a no-new-cases weekly YULAA LOG update while preserving the no-write delivery guarantee.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing LegalServer, CT Judicial, SharePoint, MS365 email, and YULAA cron/reporting capabilities were maintained and hardened.

====================================================
2026-06-25 (Session 48 — YULAA housing subsidy tag support and retry cron restoration)
====================================================

YULAA HOUSING SUBSIDY DETECTION HARDENING
- Added `#HS` as an alternate IFAR note tag for YULAA housing subsidy detection.
- Updated the local YULAA production, finalization, weekly-run, documentation, and single-case read-only scripts so IFAR notes containing either `#housingsubsidy#` or `#HS` count as housing subsidy Yes.
- Preserved the existing Legal Problem Code 61/64 housing-subsidy logic alongside the new shorthand tag support.
- Verified the patched Python files with `py_compile` and a tag-regex smoke test.

YULAA RUN/CRON STATUS
- Started a full YULAA production rerun, but it was interrupted before batch output/finalizer completion; no completion summary or delivery should be assumed from that interrupted run.
- Re-enabled the hourly invalid retry cron after the interrupted run so normal retry maintenance could resume.

CAPABILITY ADDED
- Rocky can now recognize both the long-form `#housingsubsidy#` marker and the shorthand `#HS` marker when determining YULAA housing subsidy status from IFAR notes.
- YULAA hourly invalid retry maintenance was restored after the interrupted production rerun.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing LegalServer, CT Judicial, YULAA local automation, and local cron capabilities were hardened and maintained.

====================================================
2026-06-26 (Session 49 — YULAA NONE docket watchlist workflow)
====================================================

YULAA NONE DOCKET WORKFLOW HARDENING
- Changed the local YULAA workflow so literal `docket_url_174 = NONE` cases are no longer treated as immediately processed terminal cases.
- Added a local watchlist-backed review flow for NONE docket cases using `tmp/yulaa_none_docket_watchlist.json`.
- The batch worker now checks watched NONE cases against CT Judicial exact name/address matching at 30, 60, and 90 days from first seen.
- If a Judicial match is found during a watchlist check, the workflow writes the discovered docket URL back through the existing exact-match docket URL path.
- Only after the 90-day check finds no match does the workflow emit the terminal `terminal_no_docket_url_none` outcome.
- Updated the finalizer so it maintains the local watchlist and marks terminal NONE cases processed only after the 90-day no-match result.

VERIFICATION
- Verified updated Python files with `py_compile`.
- Ran a synthetic smoke test confirming newly seen NONE docket cases are not due immediately and that a 90-day watched case is due for review.

CAPABILITY ADDED
- Rocky can now defer and recheck YULAA cases whose LegalServer docket URL field is explicitly `NONE`, reducing premature terminal processing when a docket may appear later.
- YULAA NONE docket handling now has an auditable local watchlist and staged 30/60/90-day CT Judicial review logic.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing LegalServer, CT Judicial, and YULAA local automation capabilities were hardened with safer delayed-review behavior.

====================================================
2026-06-27 (Session 50 — YULAA full rerun monitoring and continuity checkpoint)
====================================================

YULAA FULL RERUN STATUS CHECKPOINT
- Checked the active local YULAA full rerun after Matt asked for status in Discord.
- Confirmed the rerun had started around 2026-06-27 00:22 UTC and was still in the batch-worker phase.
- Snapshot during the session:
  - 5,758 total report rows in the batch manifest.
  - About 3,550 rows processed (~61.7%).
  - 188 eligible cases found so far.
  - 3,361 skipped cases so far.
  - 1 worker error caused by a malformed docket URL value with no URL scheme.
- Clarified that the mid-run eligible count had not yet been processed into monday.com.
- Verified that monday.com writes occur later in `tmp/yulaa_finalize_batches.py` after workers complete, not during worker discovery.

CONTINUITY AND FOLLOW-UP
- Wrote a reset-safe session checkpoint to local memory for continuity before Matt reset the active Discord session.
- Scheduled a one-shot read-only follow-up check for 2026-06-27 06:15 UTC to inspect whether the run completed, finalized, or hit a blocker.
- The follow-up was configured to notify Matt only if there was a meaningful change.

CAPABILITY STATUS
- No new external platform connection was added today.
- No new production write capability was added today.
- Existing YULAA monitoring, memory checkpointing, and OpenClaw cron follow-up capabilities were used to preserve run continuity during a long-running production rerun.

====================================================
2026-06-28 (Session 51 — YULAA resumable finalizer hardening and MCP planning)
====================================================

YULAA RESUMABLE FINALIZER HARDENING
- Hardened the YULAA full-rerun finalization path after the June 27 507-case rerun exposed fragility in the old finalizer timeout model.
- Added durable per-case checkpoint directories for final-prepped cases, monday.com import/update results, and LegalServer write-back results.
- Added progress logging to `tmp/yulaa_batch/finalizer_state/progress.jsonl` so long finalizer runs can be inspected and resumed safely after interruption.
- Added `tmp/yulaa_run_finalizer_resumable.sh`, a guarded runner with a lockfile, timestamped stdout/stderr logs, metadata capture, and exit-code recording.
- Patched the full-rerun orchestrator so future reruns call the resumable runner instead of the old 30-minute timeout finalizer subprocess.
- Verified the patched Python and shell files with syntax/smoke checks.

YULAA 507-CASE RERUN COMPLETION
- Ran the hardened finalizer against the interrupted 507-case rerun.
- First pass successfully imported/updated 493 cases in monday.com, wrote back 493 cases to LegalServer, uploaded the SharePoint LOG, and emailed Matt and Ally.
- Retried the 14 remaining transient Judicial/final-prep connection failures through the same resumable finalizer path.
- Final durable state reached 507/507 final-prepped, 507/507 monday.com imported/updated, and 507/507 LegalServer write-backed.
- Confirmed no active finalizer process remained after completion.

MCP INTERNAL TOOLING PLANNING
- Researched whether existing open-source Zoom MCP servers cover Zoom Contact Center.
- Found generic/meeting-focused Zoom MCP projects, but no ready-made open-source Zoom Contact Center MCP suitable for SLS-CT needs.
- Inspected Zoom's official plugin/API references and confirmed broad Zoom Contact Center API coverage for queues, users, recordings, engagements, reports, dispositions, flows, roles, routing profiles, skills, teams, variables, and related objects.
- Recommended building a narrow internal read-only Zoom Contact Center MCP instead of trusting a broad third-party Zoom MCP.
- Drafted and emailed Matt recommended steps for a Zoom Contact Center MCP.
- Planned a privacy-first internal LegalServer MCP starting read-only against demo, with allowlisted tools, shaped/minimum-necessary responses, hard limits, no generic endpoint caller, and no writes in v1.
- Drafted and emailed Matt recommended steps for a LegalServer MCP.

CAPABILITY ADDED
- Rocky can now resume long YULAA finalizer runs using durable per-case checkpoints rather than restarting or relying on a single long process.
- YULAA full-rerun finalization now has lock/log/meta/exit capture and an auditable progress trail.
- Rocky can recover transient YULAA final-prep failures through targeted retry passes while preserving already-completed monday.com and LegalServer work.
- Rocky has a concrete implementation plan for internal read-only MCP servers for Zoom Contact Center and LegalServer, with privacy and scope guardrails appropriate for SLS-CT data.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing LegalServer, monday.com, SharePoint, MS365 email, CT Judicial, and local YULAA automation capabilities were hardened and extended.
- MCP work today was research and implementation planning only; no production MCP server was deployed yet.

====================================================
2026-06-29 (Session 52 — MCP shareable-core standard)
====================================================

MCP REPOSITORY AND CONFIGURATION STANDARD
- Established a durable build standard for future MCP work so internal MCP servers can live in GitHub and be shared later if appropriate.
- Defined the preferred pattern as a shareable MCP core plus an SLS private configuration pack:
  - Core repo: generic MCP server framework, tool definitions, documentation, install/run instructions, `.env.example`, and mock/sample data only.
  - Private config: tenant IDs, API URLs, credentials, SLS-specific field mappings, workflow rules, logs, and real organizational/client data.
- Applied the standard to planned LegalServer/Zoom-style MCPs so SLS-CT needs can be met without exposing private data, secrets, or organization-specific workflows.
- Set the expectation that any MCP repo should start private, keep secrets and real data out of GitHub, and defer public licensing/sharing decisions until reviewed.

CAPABILITY ADDED
- Rocky now has a reusable GitHub-safe MCP project pattern for building internal tools without mixing shareable framework code with SLS-CT-specific sensitive configuration.
- Future LegalServer, Zoom Contact Center, and similar MCP projects can be structured for safer collaboration, cleaner documentation, and easier private/public separation.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing GitHub planning, LegalServer MCP planning, and Zoom Contact Center MCP planning were hardened with a privacy-first repository/configuration standard.

====================================================
2026-06-30 (Session 53 — GHLA alert hardening and LSWork activity report)
====================================================

GHLA REJECTED-TRANSFER ALERT HARDENING
- Investigated why a GHLA rejected-transfer email around 4:29 AM ET did not generate a Zoom Team Chat alert.
- Confirmed the local alert wrapper only runs Monday-Friday during business hours, and the first morning poll saw no rows because the LegalServer report row had already disappeared.
- Updated the GHLA alert design so the LegalServer report can show recent rejection events from the past 7 days while Rocky performs durable script-side de-duplication.
- Patched `ghla_rejected_transfer_alerts/poll_ghla_rejected_transfers.py` to keep sent-alert state in `ghla_rejected_transfer_alerts/out/sent_alerts.json` by default.
- Added default-on `GHLA_ALERT_DEDUPE` behavior plus `GHLA_ALERT_STATE_PATH` override support.
- Built alert keys from matter/case URL, rejection timestamp when present, and reject-reason fields, then records successful Zoom posts immediately to prevent duplicate alerts.
- Updated `ghla_rejected_transfer_alerts/README.md` with the 7-day report requirement and the need for a stable rejection timestamp/date field when possible.
- Verified the updated script with syntax check and dry-run; no Zoom post was sent during the dry-run.

LSWORK ACTIVITY REPORT
- Built `scripts/lswork_activity_report.py`, a request-run LegalServer reporting script for LSWork activity review.
- The script accepts a LegalServer login, runs the Case List For Last Activity report, keeps open cases with blank close dates, checks app-log activity per matter Database ID, filters rows to the selected login, and keeps the latest 5 entries per case.
- Sends a privacy-minimized HTML summary email to `mdugan@slsct.org` only when run with `--send`; dry-runs do not email.
- Moved LSWork report API keys into local `.openclaw/legalserver.env` values instead of hardcoding them in the script.
- Documented the important XML parsing detail that the case-list report has two `<id>` fields: the first is staff/user id and the second is the matter Database ID.
- Dry-run and sent run for login `jcaez` completed successfully; Microsoft Graph sendMail returned 202.

CAPABILITY ADDED
- GHLA rejected-transfer Zoom Team Chat alerts can now catch overnight or recently rejected cases once, even when the LegalServer report shows a rolling multi-day window.
- GHLA alerting now has durable de-duplication state and configurable state-file behavior.
- Rocky can now generate and email a focused LSWork activity summary for a specific LegalServer login, using LegalServer report APIs and Microsoft Graph email delivery.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing LegalServer report API, Zoom Team Chat alerting, local automation, and Microsoft Graph email capabilities were hardened and extended.
- No LegalServer write actions were performed for the LSWork report work.

====================================================
2026-07-01 (Session 54 — June Funnel report and Staff ISP monthly automation)
====================================================

JUNE FUNNEL REPORT DELIVERY
- Processed the June 2026 Monthly Funnel Report after confirming June outputs had not been generated yet.
- Ran the local funnel report automation for year 2026 / month 6.
- Generated June raw data under `funnel_reports/raw_data/2026-06/` and June report outputs under `funnel_reports/output/`.
- Created an Outlook draft in `mdugan@slsct.org` with subject `Updated Monthly Funnel Report` and two chart PDF attachments:
  - `SLS Hotline - Monthly Funnel Report - June 2026.pdf`
  - `RTC - Monthly Funnel Report - June 2026.pdf`
- Final June funnel stage counts:
  - SLS: Stage 1 9,227; Stage 2 8,578; Stage 3 2,541; Stage 4 1,857.
  - RTC: Stage 1 2,207; Stage 2 2,021; Stage 3 731; Stage 4 589.

STAFF ISP / ZOOM SIGN-IN-OUT REPORTING
- Recalled and documented the existing Staff ISP Reports workflow for Zoom sign-in/sign-out activity enrichment.
- Generated and uploaded the June 2026 Staff ISP report to MattRocky SharePoint folder `Staff ISP Reports`:
  - File: `June 2026 - processed_ip_data.xlsx`
  - Rows: 1,850
  - Unique IPs: 180
  - Blank providers: 0
  - Sign-ins: 1,575
  - Sign-outs: 275
- Added monthly wrapper script `cron_monthly_staff_isp_report.sh`, which defaults to the previous calendar month and logs to `logs/staff_isp_report.log`.
- Created OpenClaw cron job `staff-isp-monthly-report` (`97e4e9ea-f7fb-433c-b6ba-71ee6f50bf4c`) scheduled for `0 7 1 * *` in `America/New_York`, matching the monthly RTC report cadence.
- The Staff ISP monthly cron will process and upload the previous full calendar month, with Discord announce delivery to Matt's channel.

CAPABILITY ADDED
- Rocky can now run the Staff ISP / Zoom Sign-In-Out report automatically every month without a manual request.
- Staff ISP reporting is now aligned with the existing monthly RTC report schedule and uses a reusable wrapper plus persistent logging.
- Rocky can generate the Staff ISP workbook for a completed month and upload it directly to the approved MattRocky SharePoint folder.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing Zoom activity reporting, SharePoint upload, Microsoft Graph draft-email, and OpenClaw cron capabilities were used and extended.

====================================================
2026-07-02 (Session 55 — Funnel report January/February correction pass)
====================================================

FUNNEL REPORT CORRECTIONS
- Reran January 2026 Monthly Funnel Report source data and corrected the January history values used in the June 2026 report workbooks.
- Corrected January counts:
  - SLS: Stage 1 8,406; Stage 2 7,854; Stage 3 2,442; Stage 4 1,727.
  - RTC: Stage 1 2,331; Stage 2 2,168; Stage 3 761; Stage 4 617.
- Created an Outlook draft to Matt with January chart PDFs, subject `Updated Monthly Funnel Report`.
- Patched the June 2026 SLS and RTC workbook January columns, regenerated full-report PDFs and chart-only PDFs, uploaded refreshed outputs to SharePoint, and created a follow-up Outlook draft with 4 corrected June report attachments.
- Reran February 2026 Monthly Funnel Report source data and compared it against the existing June workbook history.
- Corrected February counts:
  - SLS: Stage 1 8,088; Stage 2 7,591; Stage 3 2,295; Stage 4 1,615.
  - RTC: Stage 1 2,171; Stage 2 1,993; Stage 3 752; Stage 4 593.
- Because the February values differed from the June workbook, patched the February columns, regenerated June 2026 full-report and chart-only PDFs again, and uploaded the refreshed June outputs plus February raw data to SharePoint.
- No additional email draft was created for the February correction pass.

CAPABILITY STATUS
- No new external platform connection was added today.
- No new automation or durable capability was added today.
- Existing Funnel Report generation, SharePoint upload, and Microsoft Graph draft-email capabilities were used to correct historical report values and refresh June deliverables.

====================================================
2026-07-06 (Session 56 — OpenClaw memory backup and continuity check)
====================================================

OPENCLAW UPDATE PREP
- Confirmed Rocky's saved workspace memory files were present before Matt updated OpenClaw.
- Verified that `MEMORY.md`, `memory/`, and core persona/config files live under `/home/aiadmin/.openclaw/workspace` and should survive a normal package update.
- Provided and validated a safe pre-update backup command using `tar` against the workspace memory/persona files.
- Confirmed Matt successfully created an on-server backup archive:
  - `/home/aiadmin/openclaw-memory-backup-20260707-000254.tgz`
- Noted the remaining caveat that a destructive update command, disk issue, or removal of `~/.openclaw` would still require restoring from backup.

SESSION CONTINUITY
- After the OpenClaw reset/new-session flow, Rocky came back online and responded normally in Matt's Discord channel.
- Confirmed runtime identity for the current session when asked: Codex on GPT-5.

CAPABILITY STATUS
- No new external platform connection was added today.
- No new production automation was added today.
- Rocky's operational continuity process was hardened with a verified memory-backup workflow before OpenClaw updates.

====================================================
2026-07-07 (Session 57 — AssetPanda laptop documentation audit)
====================================================

ASSETPANDA DOCUMENTATION AUDIT
- Ran a read-only AssetPanda audit for Matt to identify laptop assets with no documentation attached to the record.
- Queried the AssetPanda Assets entity and checked v3 Document attachments for each strict laptop asset.
- Found 70 laptop assets and 23 laptop assets with no Document attachments.
- Saved the final strict result set locally:
  - CSV: `/home/aiadmin/.openclaw/workspace/tmp/assetpanda_laptop_missing_docs/laptops_missing_documents_strict.csv`
  - JSON: `/home/aiadmin/.openclaw/workspace/tmp/assetpanda_laptop_missing_docs/laptops_missing_documents_strict.json`
- Excluded one broad-pass false positive, asset `114` (`KYY Portable Laptop 15.6" Laptop Monitor`), because it was an accessory rather than a laptop.
- No AssetPanda writes were performed.

CAPABILITY STATUS
- No new external platform connection was added today.
- No new production automation was added today.
- Existing AssetPanda read-only inventory and attachment-query capabilities were used to produce a targeted missing-documentation report.

====================================================
2026-07-08 (Session 58 — Ally runtime fix and LSWork report enhancements)
====================================================

ALLY DISCORD / CODEX RUNTIME FIX
- Repaired Ally's Discord channel connection after finding `openclaw-ally.service` was running from the effective profile rooted at `/home/aiadmin/.openclaw-ally/.openclaw-ally`.
- Installed the missing `@openclaw/discord` plugin into Ally's effective profile and restarted the aiadmin-owned service process so systemd brought it back cleanly.
- Verified Ally's Discord integration loaded and resolved the configured guild/channel:
  - Guild: SLS Adrian
  - Channel: ally-chatwithadrian
- Fixed Ally's model/runtime configuration after responses failed with `Unknown model: openai-codex/gpt-5.4`.
- Updated Ally's effective OpenClaw config to use the `openai` provider model shape with Codex runtime:
  - Default model: `openai/gpt-5.4`
  - Secondary model: `openai/gpt-5.5`
  - Runtime: `codex`
  - OAuth profile: `openai:astratos@slsct.org`
- Restarted Ally and verified logs showed the corrected model, Discord channel resolution, and successful bot probe.

LSWORK ACTIVITY REPORT ENHANCEMENTS
- Reran the LSWork activity summary for Jonathan Caez (`jcaez`) through 2026-07-02 end-of-day Eastern Time.
- Updated `scripts/lswork_activity_report.py` so the report can be reused for other employees with an explicit `--through YYYY-MM-DD` cutoff.
- Enhanced the generated report by:
  - Removing the privacy-note paragraph.
  - Renaming the visible case column to `Case ID`.
  - Making each Case ID a clickable LegalServer matter-profile link using the matter database ID.
  - Calculating report ages relative to the selected cutoff date.
- Generated a revised linked PDF and created a new Outlook draft in `mdugan@slsct.org` with the revised PDF attached.
- Created pending Skill Workshop proposal `lswork-activity-summary-20260708-33e4e4a749` to preserve the reusable procedure for future employee requests.
- No LegalServer writes were performed for this report work.

POWER BI FILE TOOLING RESEARCH
- Researched server-side options for Rocky to inspect or work with Power BI files on the Linux server.
- Identified `pbixray` as the best first read-only candidate for PBIX inspection and documentation.
- Identified DuckDB's `pbix` extension, `pbi-tools.core`, Microsoft's Power BI modeling MCP, and Tabular Editor CLI as possible later additions depending on sandboxing and workflow needs.
- Confirmed current server fit: Node and Python are installed; .NET and DuckDB are not installed.

CAPABILITY ADDED
- Ally's OpenClaw/Discord/Codex runtime can now receive and respond in Adrian's Discord channel again.
- Rocky can now rerun LSWork activity summaries for arbitrary LegalServer logins through an explicit historical cutoff date.
- LSWork activity PDFs now support clickable LegalServer case links and cleaner employee-facing formatting.
- Rocky has a documented path for adding read-only Power BI PBIX inspection capability, starting with local `pbixray` testing.

CAPABILITY STATUS
- No new external SLS-CT data platform connection was added today.
- Existing OpenClaw, Discord, Codex runtime, LegalServer report API, Microsoft Graph draft-email, and local reporting capabilities were repaired or extended.

====================================================
2026-07-10 (Session 59 — Zoom Contact Center MCP scaffold and live read-only test)
====================================================

ZOOM CONTACT CENTER MCP SCAFFOLD
- Created `zoom-contact-center-mcp/` as a separate Node/TypeScript stdio MCP project for Zoom Contact Center access.
- Kept local credentials outside the project in `tools/zoom-contact-center-mcp.env`; `.env.example` contains only variable names.
- Implemented the first read-only MCP tools:
  - `list_contact_center_queues`
  - `search_contact_center_engagements`
  - `get_contact_center_engagement`
- Enforced a read-only safety posture with `ZOOM_MCP_ACCESS_MODE`; no generic arbitrary Zoom API caller was added.
- Responses are compact summaries rather than full raw Zoom API dumps.

LIVE READ-ONLY TESTING
- Matt added the missing Zoom Contact Center scopes and asked Rocky to run the live test.
- Adjusted access-mode parsing so `readonly`, `read_only`, and `read-only` spellings are accepted, including quoted env-file values.
- Built and typechecked the project successfully.
- Verified the MCP over stdio with live Zoom credentials:
  - Listed all 3 MCP tools.
  - Queue listing returned 5 queues with another page available.
  - Engagement search returned 1 engagement summary with another page available.
  - Engagement detail lookup returned successfully.
- No queue names, phone numbers, engagement IDs, or client/caller details were posted to Discord.

CAPABILITY ADDED
- Rocky now has a working internal Zoom Contact Center MCP scaffold that can expose read-only ZCC queue and engagement lookup tools to MCP-capable clients.
- The MCP is built to grow from Matt's real operational workflows while preserving privacy-first defaults.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing Zoom Contact Center OAuth access was packaged into a safer, reusable read-only MCP interface.

====================================================
2026-07-13 (Session 60 — YULAA analysis and Zoom Contact Center MCP expansion)
====================================================

YULAA MONDAY.COM DATA ANALYSIS
- Matt provided four YULAA Monday.com Excel exports in SharePoint folder `Documents/YULAA Project/For Analysis`.
- Downloaded and analyzed the 2023, 2024, 2025, and 2026 exports read-only.
- Built a local aggregate workbook:
  - `/home/aiadmin/.openclaw/workspace/tmp/yulaa_monday_analysis/aggregate_tables.xlsx`
- Summarized key relationships between first-disposition outcomes and factors such as pre-disposition SLS advice, housing subsidy, nuisance/lease/crime-count issues, attorney appearance, and legal-services referral status.
- Identified 7 data-quality cases with negative `Length of Stay of Execution`.
- Created and uploaded `YULAA Negative Stay Length Data Quality Cases.xlsx` to the same SharePoint analysis folder with the affected rows and a summary sheet.

ZOOM CONTACT CENTER MCP EXPANSION
- Expanded the internal read-only Zoom Contact Center MCP in:
  - `/home/aiadmin/.openclaw/workspace/zoom-contact-center-mcp`
- Registered it with OpenClaw as managed MCP server `zoom-contact-center`.
- Added wrapper `run-openclaw.sh` so the MCP sources credentials from `tools/zoom-contact-center-mcp.env` without committing secrets.
- Verified OpenClaw MCP probing reports 11 Zoom Contact Center tools.
- Validated representative live read-only queries, including phone-number search, missed-call lookup, and hold-time lookup.
- Confirmed design boundaries:
  - OpenClaw-hosted only for future bot instances.
  - Read-only.
  - No recordings or transcripts.
  - Queue aliases come from Zoom queue names.
  - Missed, abandoned, declined, and system disconnect categories stay separate.
  - Relative-date handling uses `America/New_York`.
- Remaining Zoom scopes needed for future expansion:
  - `contact_center:read:dataset_queue_performance:admin` for queue wait/performance data.
  - `report:read:user_activities:admin` for login activity.

ALLY ZOOM MCP ACCESS
- Added the `zoom-contact-center` managed MCP server to Ally's effective OpenClaw profile:
  - `/home/aiadmin/.openclaw-ally/.openclaw-ally/openclaw.json`
- Updated Ally's durable `TOOLS.md` and `MEMORY.md` instructions so Zoom Contact Center questions should try the OpenClaw-managed MCP first.
- Preserved safety guidance for Ally: minimum-necessary summaries, no recordings/transcripts, and separated missed/abandoned/declined/system-disconnect categories.
- Verified Ally's profile probe reports `zoom-contact-center: 11 tools`.
- Restarted Ally's aiadmin-owned service process after interactive auth blocked direct `systemctl restart`; systemd restarted `openclaw-ally.service` successfully.
- Verified Discord resolution for Ally's channel `ally-chatwithadrian`.

CAPABILITY ADDED
- Rocky now has an expanded internal read-only Zoom Contact Center MCP registered as an OpenClaw-managed server.
- Ally can now use the same Zoom Contact Center MCP from her Discord/OpenClaw runtime.
- Rocky and Ally have durable instructions to prefer the MCP for Zoom Contact Center data questions while minimizing sensitive data exposure.
- Rocky can now produce aggregate YULAA Monday.com analysis from exported Excel workbooks and return targeted data-quality workbooks through the approved SharePoint folder.

CAPABILITY STATUS
- Existing SharePoint, Monday.com export analysis, Zoom Contact Center OAuth, OpenClaw managed MCP, Ally OpenClaw, and Discord runtime capabilities were used or extended.
- No LegalServer writes were performed for the YULAA analysis work.
- The new Zoom MCP surface remains read-only and does not expose recordings or transcripts.

====================================================
2026-07-14 (Session 61 — Zoom MCP question logging and gap tracking)
====================================================

ZOOM CONTACT CENTER MCP QUESTION LOGGING
- Added MCP-owned append-only question/outcome logging to `zoom-contact-center-mcp/src/index.ts`.
- Every Zoom Contact Center MCP tool call now writes a privacy-minimized JSONL entry to:
  - `logs/zoom-mcp-question-log.jsonl`
- Added an optional `question` argument to all Zoom MCP tools so agents can preserve the original natural-language Zoom question for later gap analysis.
- Log entries include tool name, sanitized arguments, outcome (`answered` or `gap`), result counts/status, missing-scope markers, errors, and duration.
- Phone numbers and engagement IDs are redacted or hashed in local log output.
- Added human-facing documentation at:
  - `logs/ZOOM_MCP_QUESTION_LOG.md`
  - `zoom-contact-center-mcp/README.md`
- Updated workspace guidance in `AGENTS.md` so Zoom Contact Center questions should try the shared MCP first and rely on the MCP log for unanswered-question improvement tracking.

VERIFICATION
- Rebuilt the Zoom Contact Center MCP with `npm run build`.
- Reloaded OpenClaw MCP runtimes with `openclaw mcp reload`.
- Verified direct MCP logging through `run-openclaw.sh`.
- Confirmed a verification entry was appended at `2026-07-14T14:02:39Z`.

CAPABILITY ADDED
- Rocky now has a durable, shared source of truth for Zoom Contact Center MCP question outcomes and capability gaps across agents that use the shared MCP.
- Future Zoom MCP improvement work can be based on accumulated local gap logs instead of relying only on chat history.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing OpenClaw managed-MCP, Zoom Contact Center, workspace instruction, and local logging capabilities were extended.

====================================================
2026-07-15 (Session 62 — Grace OpenClaw setup and governed platform access)
====================================================

GRACE OPENCLAW INSTANCE
- Brought Grace's OpenClaw/Discord runtime into working order and verified Discord connectivity in the Grace/Moses channel.
- Established and verified Rocky-to-Grace SSH administration for approved maintenance tasks.
- Added a hard rule to Grace's instructions that Grace configuration/settings must not be changed without Matt's express approval for the specific change.
- Added a Grace-to-Rocky approval handoff workflow:
  - Grace queues Matt-approval requests locally.
  - Rocky checks for new requests every 5 minutes.
  - New requests are forwarded to Matt's Rocky Discord channel for approval.
- Added plugin-approval forwarding from Grace to Rocky/Matt's channel for applicable OpenClaw approval prompts.
- Updated the Security and Data Risk Log with Grace's approval process, Zoom MCP-first posture, and change-control expectations.

GRACE ZOOM CONTACT CENTER MCP
- Added the shared read-only Zoom Contact Center MCP to Grace's OpenClaw configuration.
- Gave Grace a private MCP wrapper/env path and copied the MCP project into Grace's tool area so it does not depend on traversing Rocky's home directory.
- Updated Grace's instructions to use the Zoom MCP first for Zoom Contact Center questions, summarize minimum-necessary results, and rely on the shared MCP question log for gaps.
- Verified Grace's MCP probe reports 11 Zoom Contact Center tools.
- Added Grace guidance for ambiguous Zoom metrics:
  - Ask a concise clarifying question when scope could mean inbound vs all directions, handled calls vs all engagements, queue-specific vs engagement-wide values, or different timezone/date boundaries.
  - Ask Moses about relevant queue/program scope when requests may span Main Hotline, RTC Hotline, Housing-English, RTC-Advocate, or related housing grant/program paths.

GRACE MS365, SHAREPOINT, AND GRAPH
- Matt created the `grace@slsct.org` mailbox and delegated access to Moses' mailbox/calendar.
- Matt created a dedicated Microsoft Entra app for Grace with scoped mailbox access.
- Rocky configured Grace's local MS365 env/helper with locked-down permissions.
- Verified Grace's Graph access:
  - Grace mailbox/calendar probes returned HTTP 200.
  - Moses mailbox/calendar probes returned HTTP 200.
  - Negative scope check against Matt's mailbox returned HTTP 403, confirming mailbox access is constrained.
- Added SharePoint `Sites.Selected` access for Grace to the Moses/Grace shared SharePoint site only.
- Verified Grace can resolve the site/document library, create/read/delete a temporary test file, and receives HTTP 403 against an unrelated Rocky/Matt SharePoint site.

GRACE MONDAY.COM
- Added Grace's Monday.com token to Grace's local locked-down env file and verified the token resolves as the Grace user.
- Verified Grace can read board-level metadata for the YULAA Survey board.
- Found Grace's Monday account/token could not yet read YULAA board columns, groups, or item IDs through the API, returning `403 UserUnauthorizedException`.
- Documented that Monday board/API permissions remain the active loose end and that any token exposed in chat should be rotated after setup.

GRACE LEGALSERVER AND CT JUDICIAL ACCESS
- Installed Grace's read-only LegalServer env/helper with locked-down permissions.
- Documented known report access for Grace, including LSWork case activity, LSWork app-log, and GHLA rejected-transfer report access.
- Verified read-only LegalServer smoke checks and CT Judicial case-detail lookup.
- Added Grace instructions for minimum-necessary LegalServer/Judicial summaries and no LegalServer writes.
- Added guidance for temporary local SQLite request databases when a recurring or complex analysis warrants it.

CAPABILITY ADDED
- Grace now has governed, approved-change-only OpenClaw administration with Rocky/Matt approval handoff.
- Grace can use the shared read-only Zoom Contact Center MCP as the first option for Zoom data requests.
- Grace has scoped Microsoft Graph access for her mailbox, Moses' mailbox/calendar, and one shared SharePoint site.
- Grace has initial read-only Monday.com and LegalServer/Judicial helper capability, with Monday board-detail permissions still pending.
- Grace's Zoom-answering behavior now includes clarification rules for ambiguous metrics and housing/RTC queue scope.

CAPABILITY STATUS
- New scoped external platform access was added for Grace: Zoom Contact Center MCP, MS365 Graph, SharePoint, Monday.com, LegalServer, and CT Judicial lookup.
- Grace's configuration now has explicit Matt approval/change-control governance.
- No Grace secrets are documented here; local credentials remain in locked-down env files.

====================================================
2026-07-16 (Session 63 — Runtime model confirmation and post-restore health check)
====================================================

OPENCLAW / DISCORD RUNTIME CONFIRMATION
- Matt asked whether the active Matt Discord session was using GPT 5.4 or GPT 5.5.
- Confirmed from live OpenClaw status that the main Matt Discord channel session was running:
  - Model: `gpt-5.5`
  - Runtime: OpenAI Codex
  - Session key: `agent:main:discord:channel:1486851314800398357`
- Noted one configuration nuance: the short alias `gpt` still points to `openai/gpt-5.4`, while the active Matt Discord session and default path were on GPT 5.5.

POST-RESTORE SYSTEMS CHECK
- Matt reported the Rocky host had been restored from backup around 2026-07-15 9 PM ET and asked for a verification pass.
- Performed a read-only health check after the restore.
- Verified the host was up with no failed system/user units, healthy memory, and about 15 GB free disk space.
- Verified Rocky's OpenClaw gateway was running on loopback port 18789, Discord was connected, and the Zoom Contact Center MCP probe reported 11 tools.
- Verified Grace's OpenClaw gateway was running on loopback port 18791, Discord was connected, Zoom MCP probe reported 11 tools, MS365 mailbox/calendar checks returned HTTP 200, and LegalServer smoke checks returned HTTP 200.
- Verified OS cron and OpenClaw cron jobs were present and idle/OK as expected.
- Confirmed late Grace setup artifacts from after the backup time appeared to have survived the restore.
- Noted watch items: Ally OpenAI auth appeared expired, Rocky was back on GPT 5.5 after local GPT 5.6 model rejection, Grace remained on the newer OpenClaw/GPT 5.6 path, and the OCR/PB poller had several data-specific skipped/erroring queued items with no writes occurring.
- No write actions or outbound message tests were performed during the health check.

CAPABILITY STATUS
- No new external platform connection was added today.
- No new write-capable tool or data integration was added today.
- Existing OpenClaw, Discord, Codex runtime, Zoom MCP, Grace runtime, MS365, LegalServer, cron, and local host health were checked and documented.

====================================================
2026-07-17 (Session 64 — Grace Zoom queue counts and LegalServer MCP source review)
====================================================

GRACE REAL-TIME ZOOM QUEUE COUNTS
- Matt approved Moses' request for Grace to retrieve real-time Zoom Contact Center queue counts across the SLS hotline.
- Added `get_realtime_queue_counts` to Rocky's `zoom-contact-center-mcp` source as a read-only, aggregate-only MCP tool.
- Deployed the updated MCP source, README, and built dist files into Grace's private tool copy:
  - `/home/graceai/.openclaw/tools/zoom-contact-center-mcp`
- Created a Grace backup before deployment:
  - `/home/graceai/.openclaw/tools/zoom-contact-center-mcp/backups/20260717T151856Z`
- Updated Grace's MCP runner to write Zoom MCP question logs to Grace's local workspace log path:
  - `/home/graceai/.openclaw/workspace/logs/zoom-mcp-question-log.jsonl`
- Restarted Grace's `openclaw-gateway.service`; it returned active on loopback port `18791`.
- Smoke-tested Grace's runner and confirmed 12 Zoom MCP tools, including `get_realtime_queue_counts`.
- The real-time queue-count tool returned `status: unavailable` because Zoom's real-time queue analytics endpoint returned no live queue rows; the tool explicitly does not infer live waiting-call counts from historical engagement data.
- Grace notified Moses that Matt approved the change and asked him to re-submit the request.

LEGALSERVER MCP SOURCE PACK REVIEW
- Matt asked Rocky to review the SharePoint folder `Legal Server MCP` on the MattRocky site.
- Downloaded 31 files read-only to a local temp analysis area:
  - 29 LegalServer report definition workbooks
  - `MCP Report List & URLs.docx`
  - `Logic for Training.txt`
- Matched all 29 report-list entries to the 29 definition workbooks and inventoried 339 total defined columns.
- Ran status-only LegalServer report probes with Rocky's live read-only bearer token.
- Found 3 report URLs returned HTTP 200:
  - Calendar Info
  - Case Documents
  - Staff Timeslips
- Found 12 report URLs blocked by 401/report API key mismatch or `api_key=null`, including Case Info, Client Info, Case Timeslips, and several question/household/outreach reports.
- Found 14 report URLs returned 400 invalid-filter errors, mostly stale or blank `matter_close_date` filters that are likely fixable in MCP URL/filter sanitization.
- Confirmed Staff Timeslips should support Moses' daily time-total/gap-to-seven-hours request; Case Timeslips remains a separate blocked report.
- Identified sensitive LegalServer fields in the source pack, including possible full SSN, DOB, phone, email, immigration/citizenship, DV/disability, income, assets, and expenses.

GRACE LEGALSERVER TIMEKEEPING REQUEST
- Moses asked Grace for LegalServer timekeeping access so Grace could total his daily recorded time and identify the gap to seven hours.
- Grace queued the request to Matt and made no LegalServer settings, permission, or data changes.
- Matt said to hold the request because Rocky was close to building the LegalServer MCP that should cover the need.

CAPABILITY ADDED
- Grace now has an approved read-only Zoom MCP tool for aggregate real-time queue-count requests, with local question logging and no caller-level details.
- Rocky completed the first source-pack review for a future LegalServer MCP and identified usable reports, blocked reports, likely filter-sanitization fixes, and high-sensitivity fields requiring minimum-necessary summaries.

CAPABILITY STATUS
- Existing Grace OpenClaw, Zoom Contact Center MCP, SharePoint, and LegalServer report API capabilities were extended or analyzed.
- No LegalServer writes were performed.
- No Grace LegalServer access change was made for Moses' timekeeping request.

====================================================
2026-07-18 (Session 65 — LegalServer MCP source pack completed and clarified)
====================================================

LEGALSERVER MCP REPORT URL READINESS
- Re-tested the refreshed SharePoint Word document `Legal Server MCP/MCP Report List & URLs.docx` from the MattRocky SharePoint site.
- Confirmed all 29 intended LegalServer report URLs are reachable/readable with Rocky's live read-only LegalServer bearer token.
- Confirmed the previously missing `Case Household Info` URL after Matt fixed the Word document; it returned HTTP 200 / XML for report load `8176`.
- Confirmed `Staff Timeslips` works as-is; blank duplicate filter groups can be safely ignored or sanitized by the future MCP.
- Preserved redacted local test output for build reference under the workspace temp area.

LEGALSERVER MCP DEFINITION WORKBOOKS
- Reviewed all 29 LegalServer MCP definition workbooks for build readiness, clarity, join keys, and sensitive-field handling.
- Added scope definitions to the Case Timeslips and Staff Timeslips definition files:
  - Case Timeslips: case/matter service time entries.
  - Staff Timeslips: staff time across cases, outreach, and other service entries; best source for daily staff totals and gap-to-target calculations.
- Added partner-program and Legal Files transfer context to Case Info, including CLS, NHLAA, GHLA, LFXferOffice meaning, and the expected future change as CLS/NHLAA move to LegalServer.
- Added field-level sensitivity and minimum-necessary notes across all 29 Excel definition files for direct identifiers, SSN/DOB/contact information, immigration/citizenship, DV, disability/health, demographics, household, financial, document metadata, and free-text legal/case narrative fields.
- Verified all 29 edited workbooks loaded successfully with `openpyxl` and key readbacks matched the intended changes.

SHAREPOINT SOURCE PACK UPDATES
- Matt approved replacing the SharePoint originals.
- Uploaded all 29 edited `.xlsx` definition files back to the MattRocky SharePoint folder `Documents/Legal Server MCP/` by original Graph item ID.
- First upload attempt hit one transient Microsoft Graph 503 after three files; a full retry completed successfully for all 29.
- Downloaded SharePoint copies back and verified workbook contents cell-by-cell against the edited local copies.
- SharePoint repackaged the `.xlsx` byte hashes, but sheet names, dimensions, and every populated cell value matched for all 29 workbooks.

LEGALSERVER CATALOG REVIEW AND UPDATES
- Reviewed Matt's new `Legal Server Catalog.docx` from the MattRocky SharePoint folder.
- Confirmed `Matter/Case ID#` is the case-level join key across client, adverse party, notes, case questions, status history, documents, case timeslips, household, and financial reports.
- Confirmed `Database ID`, when present, is the LegalServer object ID used for profile links.
- Fixed the catalog's `Case Questions - Home & Community Base Care (54)` typo to match the workbook name `Case questions - Home & Community Based Care (54)`.
- Added catalog notes for Case Documents (`Case ID`, no `Database ID`), Case Timeslips (`Database ID` direct link), Calendar (standalone/no case join key), Outreach Topics & Demographics (shared outreach `Database ID`), and Staff Timeslips (`Database ID` plus `Outreach Matter Name` case-link caution).
- After Matt clarified Case Timeslips, updated both `(LSMCP) Case Timeslips.xlsx` and `Legal Server Catalog.docx` to state that the Case Timeslips `Database ID` is the timeslip database ID and should generate a link to that specific timeslip profile page.
- Uploaded the catalog changes back to SharePoint and verified the readback text from SharePoint.

CAPABILITY ADDED
- The LegalServer MCP source pack is now substantially ready for implementation: all 29 report URLs are confirmed reachable, workbook definitions include minimum-necessary/sensitive-field guidance, and the catalog has clearer join-key and profile-link rules.
- Rocky now has confirmed source documentation for using Staff Timeslips to answer daily staff time-total/gap-to-target requests without broadening Moses' or Grace's direct LegalServer access.

CAPABILITY STATUS
- Existing SharePoint, Microsoft Graph, LegalServer report API, and local workbook-processing capabilities were used and extended.
- LegalServer report testing remained read-only.
- SharePoint writes were performed only after Matt approved replacing the source documents.

====================================================
2026-07-19 (Session 66 — LegalServer report-backed MCP v1)
====================================================

LEGALSERVER REPORT-BACKED MCP
- Built `legalserver-report-mcp/` as a read-only Node/TypeScript stdio MCP project modeled on the existing Zoom MCP safety pattern.
- Generated a local report catalog from the approved Legal Server MCP source pack with all 29 LSMCP reports, load IDs, workbook-derived field descriptions, join-key notes, and sensitivity tags.
- Added MCP tools:
  - `list_legalserver_reports`
  - `describe_legalserver_report`
  - `query_legalserver_report`
  - `search_legalserver_report`
  - `find_legalserver_case_records`
  - `get_legalserver_mcp_safety_notes`
- Stored private LegalServer report export URLs/API keys in a locked-down local env file outside source control.
- The OpenClaw runner sources the live LegalServer bearer token and the private report-MCP env file at runtime.

SAFETY AND LOGGING
- Confirmed the MCP is read-only and does not expose a generic LegalServer API caller or any write tools.
- Added capped report results, default redaction for sensitive fields, local filtering/search, and minimum-necessary response behavior.
- Added append-only minimized JSONL question/outcome logging at:
  - `logs/legalserver-report-mcp-question-log.jsonl`
- Added a human-facing LegalServer MCP gap log note at:
  - `logs/LEGALSERVER_REPORT_MCP_QUESTION_LOG.md`
- Updated workspace and tool guidance so LegalServer data questions covered by the approved LSMCP report pack should try the `legalserver-report` MCP first and report gaps briefly to Matt.

OPENCLAW REGISTRATION AND VERIFICATION
- Registered the MCP as an OpenClaw managed server named `legalserver-report`.
- Verified `npm install` found no vulnerabilities and `npm run build` passed.
- Direct stdio smoke testing confirmed initialization, 6 tools, 29 listed reports, and a capped redacted `CASE_INFO` query.
- `openclaw mcp reload` completed and `openclaw mcp probe legalserver-report` reported 6 tools.
- Initial report-export testing found bearer-token headers were required for report export URLs; patched the MCP wrapper path so report queries authenticate correctly.

LEGALSERVER CASE INFO TEST GAP
- Matt tested Case Info aggregate questions, including new housing cases opened last week.
- Confirmed Matt's LegalServer UI count for open date `7/6/26-7/12/26` and LSC Problem Code `61-69` was 133.
- Documented that LSC Problem Code categories are numeric ranges, including Housing `61-69`, and should not be inferred only from text labels.
- Found the current unfiltered Case Info export is not reliable for date/code aggregate filtering because many repeated rows have blank `Date Opened` and `LSC Problem Code` fields.
- Documented the follow-up gap: Case Info aggregate questions need either a dedicated filtered API report or an export configuration that emits the needed fields on every row.

CAPABILITY ADDED
- Rocky now has a registered, read-only LegalServer report-backed MCP for approved report-pack data access with field descriptions, sensitivity-aware defaults, question logging, and gap tracking.
- LegalServer MCP behavior now matches the Zoom MCP-first default: use the MCP first for covered questions, summarize minimum-necessary results, and rely on local logs for unanswered-request improvement work.

CAPABILITY STATUS
- Existing LegalServer report API, OpenClaw managed MCP, Node/TypeScript MCP, local logging, and workspace documentation capabilities were extended.
- No LegalServer writes were performed.
- No LegalServer client/case raw records are documented here.

====================================================
2026-07-20 (Session 67 — YULAA weekly read-only batch delivery)
====================================================

YULAA WEEKLY JUDICIAL EXTRACTION DELIVERY
- Ran the weekly YULAA read-only batch against the LegalServer source report and CT Judicial lookup workflow.
- Reviewed 5,490 report rows and identified 23 eligible-with-disposition cases in read-only mode.
- Generated the refreshed `YULAA Project/LOG - YULAA Exceptions.docx` local artifact for the weekly run.
- Uploaded the refreshed YULAA exception LOG to the MattRocky SharePoint site.
- Sent the weekly YULAA summary email with the LOG attachment to the approved YULAA recipients.
- Confirmed the run performed no LegalServer writes and no monday.com writes.

CAPABILITY STATUS
- No new external platform connection was added today.
- Existing LegalServer report API, CT Judicial lookup, SharePoint upload, MS365 email, and YULAA weekly reporting capabilities were used for the scheduled weekly delivery.
- The run remained read-only for LegalServer and monday.com.

====================================================
2026-07-21 (Session 68 — RTC corrected draft and LegalServer MCP API docs)
====================================================

RTC REFERRALS & DEMOGRAPHICS CORRECTED DRAFT
- Investigated Matt's discrepancy report for the July 13-19 RTC Referrals & Demographics draft, where the draft showed 22 cases and Matt's LegalServer run showed 23.
- Verified the original attached draft totaled 22 across all five crosstab tables.
- Re-ran the maintained RTC LegalServer report pipeline for 2026-07-13 through 2026-07-19 and found 24 rows, 23 unique matter IDs after one exact duplicate, and crosstab totals of 23.
- Identified the difference as one additional current NHLAA case compared with the original draft.
- Regenerated only the referrals/demographics PDF, verified all five total rows showed 23, and created a separate Outlook draft in Matt's mailbox.
- Draft subject: Corrected SLS RTC Referrals & Demographics Report - July 13-19, 2026.
- No email was sent.

LEGALSERVER MCP API DOCUMENTATION AND FILTER SUPPORT
- Matt provided the official LegalServer API docs site and asked Rocky to incorporate it into the LegalServer MCP work.
- Reviewed the Stoplight API docs shell and routes while preserving the MCP's narrow, read-only, report-backed design.
- Updated `legalserver-report-mcp` so `query_legalserver_report` now accepts validated `server_filters` limited to LegalServer `filter[...]` query parameters on allowlisted report URLs.
- Explicitly rejected arbitrary URL, API-key, and load passthrough behavior to keep the MCP from becoming a generic LegalServer API caller.
- Added the MCP tool `get_legalserver_api_documentation_notes`, documenting the official docs URL, report export/filter notes, and SLS-specific findings.
- Updated `legalserver-report-mcp/README.md` and workspace LegalServer tool notes with API docs and filter guidance.
- Built the updated MCP and verified it with direct stdio smoke testing, `openclaw mcp reload`, and `openclaw mcp probe legalserver-report`; the probe reported 7 tools.

CAPABILITY ADDED
- Rocky's LegalServer report-backed MCP now includes official API documentation notes and guarded server-side report-filter parameter support for allowlisted report URLs.
- The LegalServer MCP tool count increased from 6 to 7 with the new documentation-notes tool.
- Rocky can now preserve and explain the known LegalServer report API filter limitation: the Case Info export for load 8341 works with the current key, but the attempted `matter_date_open` API filter returned `Invalid report filter`.

CAPABILITY STATUS
- Existing RTC report automation, LegalServer report API, Outlook draft creation, Node/TypeScript MCP, OpenClaw MCP registration, and workspace documentation capabilities were extended or used.
- No LegalServer writes were performed.
- The LegalServer report API key Matt pasted in Discord was not persisted as durable configuration; it should be rotated or exchanged securely before making the load 8341 configuration permanent.

====================================================
2026-07-22 (Session 69 — Grace LegalServer MCP completion and Zoom MCP fix)
====================================================

GRACE LEGALSERVER MCP ACCESS COMPLETED
- Completed Grace's access to the approved read-only LegalServer report-backed MCP.
- Provisioned and verified all 29 approved report URL credentials, the live bearer-token alias, MCP support settings, and both LSWork fallback API keys in Grace's locked-down environment.
- Preserved `graceai:graceai` ownership and mode `600`; backups were created before credential changes.
- Confirmed the MCP catalog and runtime expose all 29 approved reports.
- Documented the vendor-side report-filter issue: use full approved report pulls and filter locally until LegalServer resolves it.

GRACE ZOOM MCP FIX DEPLOYED
- Patched the Zoom Contact Center MCP to add an explicit timestamp note where engagement-list responses can show Eastern wall-clock times with a misleading `Z` suffix.
- Matt approved deployment; copied the patched source/dist files to Grace's private MCP installation and restarted her gateway.
- Verified Grace's gateway is active on port 18791 and the Zoom MCP probe reports 12 tools.

GRACE TOOLING AND OPERATING GUIDANCE
- Updated Grace's instructions to use the LegalServer MCP first for approved report-pack questions, summarize tool failures instead of exposing raw shell errors, and inspect helper output through its `.rows` field.
- Updated the LegalServer helper to accept the standard live/report bearer-token aliases.
- Matt confirmed standing permission for Rocky to manage Grace settings using the existing limited sudo access, with backups, scoped changes, and secret-safe handling.

CAPABILITY STATUS
- Grace now has the complete approved read-only LegalServer MCP credential/configuration set and the deployed Zoom timestamp clarification.
- No LegalServer writes were performed.

====================================================
2026-07-23 (Session 70 — LegalServer staff-name lookup report)
====================================================

LEGALSERVER STAFF-NAME RESOLUTION REPORT
- Added the approved `(LSMCP) SLS Staff List` report (LegalServer load 8704) to the read-only LegalServer MCP catalog and private configuration.
- Added the report's five fields, including full staff name, first name, last name, staff type, and active login status.
- Updated the SharePoint `MCP Report List & URLs` document with the report entry and verified the uploaded document.
- Rebuilt and reloaded the MCP; `openclaw mcp probe legalserver-report` confirmed all 7 tools are available.

CAPABILITY ADDED
- LegalServer staff-related questions can now resolve partial names such as Carmen through the staff-list report first, then use the exact `Last, First` name in other staff reports.
- The report catalog, tool usage notes, MCP README, and SharePoint report list now identify report 8704 as the primary staff-name resolution report.

CAPABILITY STATUS
- Existing LegalServer report API, read-only MCP, SharePoint documentation, and OpenClaw MCP registration capabilities were extended.
- No LegalServer writes were performed.

====================================================
2026-07-24 (Session 71 — Grace LegalServer MCP synchronization and verification)
====================================================

GRACE LEGALSERVER MCP CONFIGURATION SYNCHRONIZED
- Corrected Grace's approved LegalServer report catalog to include all 30 credentialed reports, including the SLS Staff List report (load 8704).
- Synchronized the verified report credentials and Case Info API configuration across Grace's protected runtime environment and overriding MCP environment.
- Restored Grace's previously working Case Info bearer-token configuration after testing showed the replacement key was unauthorized.
- Created backups before configuration changes; secret-safe hashes matched between Rocky's and Grace's verified configurations.

GRACE RUNTIME VERIFICATION
- Restarted Grace's gateway after the MCP environment synchronization; gateway remained active on loopback port 18791.
- Verified 30 runtime report URLs, a matching Case Info configuration hash, and a successful seven-tool LegalServer MCP probe.
- Completed a redacted Case Info test query successfully, returning 729 rows.

CAPABILITY ADDED
- Grace now has a synchronized, verified 30-report read-only LegalServer MCP configuration, including staff-name resolution and the corrected Case Info connection.
- Rocky has documented the separate Grace runtime, protected MCP environment, independent bearer-token boundary, and approval requirement for future Grace changes.

CAPABILITY STATUS
- Existing Grace runtime, LegalServer report API, read-only MCP, protected configuration, and verification capabilities were extended.
- No LegalServer writes were performed.

====================================================
2026-07-25 (Session 72 — LegalServer report query investigation)
====================================================

LEGALSERVER REPORT QUERY INVESTIGATION
- Used the approved read-only LegalServer report MCP to investigate Case Info date-range and date-field behavior for the July 13-19 reporting period.
- Confirmed the report-backed query and search paths remained available; documented the vendor/API filtering behavior encountered during the investigation.

CAPABILITY STATUS
- No new configurations, connections, platforms, or capabilities were added.
- No LegalServer writes were performed.

====================================================
2026-07-27 (Session 73 — RTC report rerun, parenting calendars, Zoom dashboard live-data design)
====================================================

RTC WEEKLY REPORT RERUN
- Regenerated the July 20–26, 2026 RTC reports after a referrals-count discrepancy was identified.
- Refreshed referrals/demographics data contained 26 unique matters; all five cross-tab totals were verified at 26.
- Uploaded all four PDFs to the SharePoint weekly-report location and created a new Outlook draft with the attachments; no email was sent.

PARENTING SCHEDULE CALENDAR CAPABILITY EXTENDED
- Created and uploaded conceptual calendars covering August–December 2026 and all of 2027.
- Added faded following-month dates, matching faded MOM TIME/DAD TIME labels, Monday transition days, and the requested weekend-extended schedule.
- Current schedule assumptions: August is clear; September 7, 2026 is the first TRANSITION DAY; September 12–13 are MOM TIME and September 19–20 are DAD TIME.
- A reusable calendar-workflow skill proposal was created and remains pending approval.

ZOOM DASHBOARD LIVE-DATA INTEGRATION DESIGN
- Reviewed the dashboard source from SharePoint and confirmed live counts are maintained from Zoom webhook-driven agent and engagement state, rather than the REST real-time queue endpoint.
- Documented a protected, read-only `GET /api/live/queue-status` endpoint design for aggregate active/waiting queue counts, with a bearer token stored only in live-server configuration.
- Created and uploaded the Zoom Dashboard Live Data MCP Setup Guide to SharePoint.
- No production dashboard code or MCP code was changed; deployment and endpoint testing remain pending.

CAPABILITY STATUS
- SharePoint document generation/upload and Outlook draft creation workflows were exercised successfully.
- Zoom dashboard live-data integration requirements and implementation path were documented.

====================================================
2026-07-28 (Session 74 — Live-data setup clarification and quieter command-error handling)
====================================================

LIVE DATA SETUP DOCUMENTATION
- Clarified that the IIS/ASP.NET setting `LiveData__Token` and the local test variable `LIVE_DATA_TOKEN` must contain the same generated token.
- Documented that `LiveData__Token` configures the live application, while `LIVE_DATA_TOKEN` is used only by the shell test command.

REUSABLE WORKFLOW CAPABILITY
- Created the pending `quiet-command-failures` reusable skill proposal.
- The proposed workflow suppresses raw Bash/tool failure text in user-facing replies while still reporting errors that materially affect the result.

CAPABILITY STATUS
- No new external platform connection or production deployment was added.
- The live-data integration remains documented but not yet deployed or tested in production.

====================================================
2026-07-29 (Session 75 — Zoom LIVE dashboard MCP and LegalServer filter investigation)
====================================================

ZOOM LIVE DASHBOARD MCP — COMPLETED
- Added the read-only `get_live_dashboard_queue_status` tool to the Zoom Contact Center MCP.
- The tool calls the protected dashboard live-data endpoint using URL/token settings stored in each agent's mode-600 environment file; no credentials were added to source or documentation.
- Returns aggregate active/waiting queue counts, update timestamp, and `source: dashboard_live`.
- Built and smoke-tested Rocky's MCP, deployed the matching build to Grace with a backup, and reloaded/restarted both runtimes.
- Verified both MCP instances expose 13 tools and both live calls succeeded.
- First verified result: 8 active calls and 1 waiting call; no raw client/call records were documented.

ZOOM LIVE DATA — NEXT SCOPE
- Recorded the requested follow-up to expose all active engagements, live agent information, and queue widget open/closed status.

LEGALSERVER REPORT API INVESTIGATION
- Tested Case Info report 8341 with RockyAPI and Grace credentials; authentication and the base export work, but `matter_date_open` is rejected as an invalid report filter.
- Confirmed Case Household report 8176 accepts the tested `matter_close_date` date-range filter and returns successfully.
- Documented that LegalServer API filters are report-specific; no case-level data or credentials were stored in this log.

CAPABILITY STATUS
- Rocky and Grace now share the protected, read-only Zoom dashboard live-data MCP capability.
- Existing LegalServer report access was investigated; no LegalServer writes were performed.

====================================================
2026-07-30 (Session 76 — Zoom LIVE scope planning and SharePoint finance review)
====================================================

ZOOM LIVE DASHBOARD — FOLLOW-UP DESIGN
- Reviewed the next expansion for the existing read-only LIVE dashboard capability.
- Documented the implementation path for exposing operational agent status, active engagements, queue open/closed state, update timestamps, and stale-data indication through the protected dashboard endpoint and MCP.
- Confirmed the privacy boundary: no caller names, phone numbers, recordings, transcripts, or raw database rows.
- No production dashboard code, MCP code, or LIVE deployment was changed today.

SHAREPOINT — FINANCE REVIEW ACCESS
- Verified the existing scoped SharePoint access to the Matt & Rocky site and reviewed the `MSD Finances` folder contents.
- Confirmed the folder contained seven bank-statement PDFs and seven Venmo CSV exports; the CSVs were not credit-card transaction statements.
- Used the existing SharePoint read capability for a preliminary income, spending, and housing-budget assessment.

CAPABILITY STATUS
- No new external platform connection, configuration, or production deployment was added today.
- Existing Zoom LIVE dashboard, SharePoint, and financial-analysis capabilities were used and documented.
- No messages or reports were sent externally.

====================================================
2026-07-31 (Session 77 — SharePoint calendar workflow and LegalServer Case Info refresh)
====================================================

SHAREPOINT DOCUMENT WORKFLOW EXTENDED
- Edited, visually verified, and uploaded successive versions of the Monday Transitions 2026–2027 calendar in the authorized Matt & Rocky SharePoint site.
- Extended the existing PDF workflow to remove a page, apply requested holiday/time-label changes, match existing typography and shading, and preserve prior versions.
- Current working version: `Monday/Monday Transitions - Parenting Schedule Concept Calendar 2026-2027 - MOM TIME shading matched.pdf`.

LEGALSERVER CASE INFO MCP CONFIGURATION REFRESHED
- Refreshed the approved Case Info report configuration to LegalServer load 8803 from the updated report-list document.
- Verified the refreshed catalog exposes 30 approved reports and the Case Info definition loads correctly.
- A case-count test reached LegalServer but was blocked by the unsupported `matter_identification_number` filter; no case data was returned.

CAPABILITY STATUS
- Existing SharePoint document generation/upload and read-only LegalServer MCP capabilities were extended.
- No new external platform connection was added, and no LegalServer writes were performed.

====================================================
2026-08-01 (Session 78 — RTC monthly reporting and Staff ISP report check)
====================================================

RTC MONTHLY REPORTING WORKFLOW COMPLETED
- Ran the existing Zoom Contact Center → PDF report → SharePoint → Outlook draft workflow for July 2026.
- Processed 160,062 records and identified 1,903 external inbound calls.
- Generated and uploaded exactly four PDFs and created the Outlook draft for the July 1–31 reporting period; no message was sent.

STAFF ISP MONTHLY REPORT CHECK
- The July 2026 Staff ISP report run was attempted but stopped before workbook generation or SharePoint upload.
- Blocker: the report process could not find the required Zoom `account_id`, `client_id`, and `client_secret` configuration values.

CAPABILITY STATUS
- Existing monthly reporting, SharePoint upload, and Outlook draft capabilities were exercised successfully for RTC.
- No new external platform connection or configuration was added.

====================================================
2026-09-04 (Session 102 — Critter runtime, memory search, and host storage)
====================================================

CRITTER DISCORD RUNTIME FIXED
- Corrected Critter's Discord guild/channel allowlist mapping and verified the bot connection in its POC server.
- Set the configured channel to respond without requiring an @Critter mention; gateway restart and routing verification passed.

CRITTER MEMORY CAPABILITIES ADDED
- Installed QMD 2.8.3 under Critter's account, created its workspace collection, and indexed seven Markdown files.
- Installed and enabled Lossless-Claw 0.15.3, selected it as Critter's context engine, enabled memory/session search, and repaired a stale plugin-registry entry after restart.
- Downloaded the required local QMD models (~2.2 GB); final verification passed with approximately 2.7 GB free before the later host expansion.

HOST STORAGE EXPANDED
- Extended the root LVM filesystem to approximately 983 GB total, with about 887 GB free and 6% usage.
- This provides sufficient capacity for QMD models, Lossless-Claw databases, and future indexing.

CAPABILITY STATUS
- Critter now has verified Discord routing plus local semantic search and conversation-context management.
- No credentials, tokens, client data, or message contents were added to this README.


====================================================
2026-09-05 (Session 103 — Critter memory, responsiveness, Dropbox, and storage operations)
====================================================

CRITTER MEMORY AND DISCORD EXPERIENCE IMPROVED
- Enabled and verified Critter's bundled `session-memory` hook for `/new` and `/reset` session saves.
- Confirmed the conversational `checkpoint` workflow and set `agents.defaults.typingMode` to `instant`; gateway restart and port verification passed.

CRITTER DROPBOX ACCESS ADDED
- Connected Critter to the Dropbox App folder with a permissions-restricted local credential file.
- Added a read-only integration for listing, searching, metadata, and downloads; access was verified and the gateway restarted successfully.
- The Dropbox App folder was empty at verification time; no Dropbox content was uploaded, modified, moved, or deleted.

CRITTER HOST OPERATIONS COMPLETED
- Installed and verified QMD 2.8.3 and Lossless-Claw 0.15.3 for Critter, indexed the workspace memory, and confirmed the context engine and memory search configuration.
- Confirmed the host storage expansion provides approximately 983 GB total with about 887 GB free.
- Temporary delegated access for Critter setup remains pending Matt's SSH cleanup command.

CAPABILITY STATUS
- Critter now has persistent session-memory behavior, immediate typing feedback, local semantic memory, and verified read-only Dropbox access.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-07 (Session 104 — RTC reporting and YULAA operational checkpoint)
====================================================

RTC WEEKLY REPORTING COMPLETED
- Ran the existing Zoom Contact Center reporting pipeline for August 31–September 6: 34,647 records fetched and 576 external inbound calls identified.
- Generated and uploaded four PDFs to SharePoint and created the Outlook draft for the reporting period; no email was sent.

YULAA WEEKLY EXTRACTION CHECKPOINTED
- The scheduled read-only run pulled 649 LegalServer rows, including 107 without docket URLs.
- Four read-only CT Judicial workers encountered slow responses and transient errors/retries; no final result, SharePoint LOG update, or email delivery was produced.
- No LegalServer or Monday.com writes occurred. The latest completed Monday.com batch remains 507/507 imported or updated and verified.

CAPABILITY STATUS
- Existing RTC reporting and YULAA operational-monitoring capabilities were exercised and documented.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-11 (Session 108 — Answered-call export and SharePoint file workflow)
====================================================

SHAREPOINT CALL-LOG FILE WORKFLOW COMPLETED
- Created a comma-separated text export for the 30 answered calls from the authorized call-log source.
- Uploaded the export to the call-log folder root and verified the uploaded file.
- Reformatted the entries in place to `###-###-####` and re-verified the 30-entry result.

CAPABILITY STATUS
- Existing read-only call-log retrieval and SharePoint upload capabilities were exercised and extended with a reusable consumer-number export workflow.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-12 (Session 109 — Local memory cost guardrails, rollout baseline, and Ubuntu kit)
====================================================

LOCAL MEMORY AND COST GUARDRAILS ENFORCED
- Updated the packaged-deployment baseline to require local QMD embeddings, reranking, and query expansion plus local OpenClaw memory embeddings.
- Configured Rocky's native memory search with the local provider and no remote fallback; the local rebuild was started and remained in progress pending final semantic-retrieval verification.
- Added verification requirements for separate QMD/native indexes, local model/runtime details, and rejection of paid remote embedding configuration.

LEGALSERVER FABRIC INGESTION DESIGN DOCUMENTED
- Defined a case-centered MS Fabric ingestion model using the LegalServer matter/case identifier as the conformed key while preserving each report's native grain.
- Identified the initial Bronze/Silver/Gold layers and recommended matter, person/household bridge, referral, note, document, timeslip, status, and alert entities without changing LegalServer data.

UBUNTU SERVER KIT PUBLISHED
- Created and verified the canonical Ubuntu Server Kit in the MattRocky SharePoint, including the test media chunks, checksums, seed media, reassembly instructions, and README materials.
- Preserved existing source copies because the available connector supports upload but not move/delete operations.

CAPABILITY STATUS
- Rocky and the packaged rollout baseline now follow a local-first, no-paid-memory-egress policy for memory operations; normal conversation model routing remains unchanged.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-22 (Session 117 — Citizenship Data View charts)
====================================================

CITIZENSHIP DATA VIEW ANALYSIS
- Built two aggregate charts from the 2022–2025 Citizenship Data View workbooks: citizenship status year-over-year and non-citizen legal-problem counts by year.
- Revised both charts to remove the source footer and vertical grid lines, then overwrote and verified the PNGs in the MattRocky SharePoint folder.
- Kept the analysis aggregate-only; no client-level data or credentials were added to this README.

CAPABILITY STATUS
- Existing SharePoint/Graph binary-safe workbook analysis and chart-upload capability was exercised and refined.

====================================================
2026-09-23 (Session 118 — Hotline YTD analysis and intake assessment checkpoint)
====================================================

HOTLINE YTD ANALYSIS
- Completed an aggregate-only 2026 year-to-date comparison of RTC Hotline and SLS Main Hotline housing-selected call volumes, validating Eastern-time boundaries and including the partial September period.
- Resolved queue/data-shape issues during the read-only lookup; no caller-level details were included.

INTAKE AND LEGALSERVER CHECKPOINT
- Completed and uploaded the TIP Intake System Assessment RFP draft to the approved SharePoint library, with remaining solicitation-specific fields intentionally left for completion.
- A requested aggregate 2025 housing-case household-demographics query could not be completed because the available LegalServer report filters rejected the date-range configuration; follow-up is pending.

CAPABILITY STATUS
- Aggregate hotline analysis, SharePoint document delivery, and read-only LegalServer report validation were exercised without adding credentials, client data, or message contents to this README.

====================================================
2026-09-25 (Session 120 — Contact Center operations and LegalServer safeguards)
====================================================

CONTACT CENTER DAILY OPERATIONS
- Completed the September 25 ET daily snapshot with 373 total calls and queue/agent aggregates.
- Repaired the Monday.com daily-summary boards by removing legacy daily items and creating the current queue and agent subitems; the source and board counts were reconciled.

LEGALSERVER AUTOMATION SAFETY CHECKS
- The scheduled document-status poller repeatedly reviewed an eleven-item queue in execute mode; validation, user-matching, document-name, and time-allocation checks prevented all writes.
- The rejected-transfer alert monitor completed its checks with zero rows and zero new alerts.

CAPABILITY STATUS
- Existing Contact Center monitoring, Monday.com synchronization, and LegalServer automation safeguards were exercised with no-write protections preserved.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-24 (Session 119 — Hotline averages and checkpoint)
====================================================

HOTLINE AVERAGES COMPLETED
- Answered Matt's aggregate-only request for 2026 year-to-date average calls per day and per month for the RTC Hotline and SLS Main Hotline calls where Housing was selected.
- Used America/New_York calendar boundaries through September 23, including the partial month; no caller-level details were included.
- Preserved the read-only approach after the dedicated legal-issue endpoint rejected the date parameters, using the authorized underlying data pulls for the affected aggregates.

CAPABILITY STATUS
- Existing Zoom Contact Center aggregate reporting and Eastern-time date-range validation were exercised and documented.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-21 (Session 116 — RTC reporting completion and YULAA read-only checkpoint)
====================================================

RTC WEEKLY REPORTING COMPLETED
- Completed the RTC Hotline report for September 14–20 with 618 external inbound calls, 245 eligible calls, and 68 non-eligible calls.
- Generated the four report attachments and created the Outlook draft; no email was sent.

YULAA WEEKLY EXTRACTION CHECKPOINTED
- The read-only run fetched 780 LegalServer rows, including 116 without docket URLs, then was stopped after CT Judicial retries made completion exceed the execution window.
- No SharePoint LOG upload or email delivery was attempted from partial results, and no LegalServer or Monday.com writes occurred.

CAPABILITY STATUS
- Existing RTC reporting and YULAA operational-monitoring capabilities were exercised with delivery and write safeguards preserved.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-18 (Session 115 — Contact Center daily operations and LegalServer safeguards)
====================================================

CONTACT CENTER DAILY OPERATIONS
- The existing Contact Center daily summary workflow completed its September 18 ET snapshot with 469 total calls and queue-level wait-time aggregates.

LEGALSERVER AUTOMATION SAFETY CHECKS
- The scheduled document-status poller reviewed a ten-item queue in execute mode; validation, user-matching, document-name, and time-allocation checks prevented all writes.
- The rejected-transfer alert monitor completed repeated checks with zero rows and zero new alerts.

CAPABILITY STATUS
- Existing Contact Center monitoring and LegalServer automation capabilities were exercised with explicit no-write safeguards.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-17 (Session 114 — Contact Center investigation and LegalServer poller operations)
====================================================

ZOOM CONTACT CENTER LOOKUP AND CLASSIFICATION REVIEW
- Investigated SLS hotline legal-issue classification variables and verified the prior-day RTC Hotline inbound aggregate at 575 calls using the ET-aware Contact Center workflow.
- Documented a date-parameter formatting gap exposed by one attempted configurable legal-issue count query; no unsupported breakdown was reported.

LEGALSERVER AUTOMATION SAFETY CHECKS
- The scheduled LegalServer document-status poller reviewed a ten-item queue in execute mode but performed no successful writes because validation, user matching, document-name, and time-allocation checks blocked the affected items.
- The rejected-transfer alert monitor completed its run with zero rows and zero new alerts.

CAPABILITY STATUS
- Existing Zoom Contact Center investigation and LegalServer automation capabilities were exercised with explicit validation and no-write safeguards.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-16 (Session 113 — Ubuntu rollout handoff, LegalServer Fabric planning, and SharePoint report validation)
====================================================

UBUNTU CLIENT ROLLOUT PACKAGE HANDOFF
- Confirmed the tested unattended Ubuntu/OpenClaw rollout package is ready for client deployment preparation, including the pinned post-install configuration workflow and validation checks.
- Verified the test VM's private-network limitation from the Gateway host and documented VPN/routed-network or outbound-tunnel options for future direct administration.

LEGALSERVER FABRIC MCP BLUEPRINT ADVANCED
- Re-established the MS Fabric Bronze/Silver/Gold design for a governed, read-only LegalServer data layer, preserving each report's native grain and using the LegalServer matter/case identifier as the conformed key.
- Retrieved and safely extracted the authoritative SharePoint report document through the tenant-backed Graph path; validated all 33 report entries, including current Case Info, referral, and staff-list report mappings.
- Identified test-specific saved filter values that must not become Fabric ingestion defaults; controlled date windows and separate runtime filter parameters are required.

OPERATIONAL DATA LOOKUP
- Performed a read-only same-day SLS hotline aggregate lookup in Zoom Contact Center and confirmed the available data does not provide a reliable legal-issue/disposition breakdown.

CAPABILITY STATUS
- Ubuntu rollout, SharePoint document extraction, LegalServer report validation, Fabric relationship planning, and Zoom Contact Center aggregate lookup capabilities were exercised or extended.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-15 (Session 112 — Ubuntu unattended ISO repair and instance configuration)
====================================================

UBUNTU ROLLOUT MEDIA REPAIRED
- Diagnosed and rebuilt the Ubuntu unattended-install ISO after repeated boot, seed-discovery, and cloud-init failures.
- Corrected stale/malformed NoCloud seed content, removed the interactive installer section, preserved BIOS/UEFI boot metadata, and validated the finished media's embedded seed, YAML/schema, and boot paths.
- Removed test-media artifacts from the designated output folder while preserving the final images; recoverable deletion was used.

OPENCLAW INSTANCE CONFIGURATION BUNDLE
- Created and published a sanitized post-install configuration bundle for deploying an OpenClaw instance on Ubuntu, including validation checks and secure handling guidance.
- Documented SSH public-key addition and clarified that existing authorized keys should be retained.

CAPABILITY STATUS
- Existing Ubuntu rollout, ISO validation, SSH, and GitHub workflows were fixed, extended, and verified.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-14 (Session 111 — Dropbox verification, Ubuntu ISO handoff, and checkpoint rule)
====================================================

DROPBOX AND UBUNTU ROLLOUT VERIFICATION
- Re-verified Rocky's read-only Dropbox access through the protected gateway path and confirmed the combined Ubuntu rollout ISO remained locally validated and ready for the designated-folder handoff; the separate Critter configuration was left unchanged.
- Preserved the secure credential-handling and egress-proxy safeguards; no credentials or tokens were recorded.

SESSION CHECKPOINT WORKFLOW HARDENED
- Added and recorded an explicit standalone `checkpoint` rule: save a resumable session handoff to durable memory, report the saved path, and never silently discard the request.

CAPABILITY STATUS
- Existing Dropbox, Ubuntu rollout-media, and session-continuity workflows were verified or hardened.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-13 (Session 110 — Dropbox verification and combined Ubuntu ISO)
====================================================

COMBINED UBUNTU ISO UPLOADED
- Verified the combined Ubuntu server and seed ISO, then uploaded it to the designated Dropbox folder.
- Confirmed the remote file metadata, including the expected path and size; source media and the existing test system were left unchanged.

DROPBOX CONNECTION VERIFIED
- Confirmed read access to Dropbox before the upload and retained the existing secure credential handling.

CAPABILITY STATUS
- Existing Ubuntu rollout-media and Dropbox workflows were completed and verified.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-10 (Session 107 — OLI callback app refresh and dialing fixes)
====================================================

OLI CALLBACK APP IMPROVED AND REPUBLISHED
- Added a no-cache Refresh List control with loading/error handling so the callback list can be refreshed on demand.
- Fixed multi-number dialing: cases with distinct Cell and Home numbers now show a visible centered selection modal with labeled choices, case identification, Cancel, and dialog accessibility attributes; single-number dialing remains direct.
- Production builds passed, the changes were pushed to GitHub, and the linked Vercel production deployment was verified READY with live page/API checks.

CAPABILITY STATUS
- Existing OLI callback, Zoom Smart Embed, and LegalServer note-preparation capabilities were extended and verified.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-09 (Session 106 — OpenClaw recovery, app updates, and account routing)
====================================================

OPENCLAW UPGRADE RECOVERY
- Recovered Rocky's configured identity and presentation settings after the OpenClaw upgrade, validated the corrected schema, and confirmed the gateway and Discord connection remained healthy.
- Rebuilt the QMD memory index from the preserved source corpus, including semantic embeddings, and connected QMD through the configured MCP path; lossless-claw remained enabled.
- Updated the Brave plugin to the matching OpenClaw release and verified Rocky and Adrian connectivity.

ACCOUNT AND APPLICATION UPDATES
- Changed Adrian's Ally-agent OpenAI auth priority to Ally's authorized profile, retaining the existing profile as fallback.
- Updated and republished the LegalServer lookup app with compact case-opening controls and removed its diagnostics panel; committed the current source to GitHub.
- Removed obsolete wording from the OLI callback app and verified the production deployment.
- Updated the callback app's Smart Embed dial origin handling and added the caller field to prepared notes; verified deployment and pushed the source update.

DATA-SAFETY STATUS
- Declined to retrieve sensitive 2025 household demographics because the available LegalServer date filters were not verified; no raw client data was retrieved or disclosed.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-08 (Session 105 — Rocky Discord routing fix)
====================================================

ROCKY DISCORD ROUTING FIXED
- Investigated Matt's report that Rocky was not replying in the configured Discord channel.
- Verified both Discord bots were connected and Rocky had channel access; the failure was caused by the default Discord account lacking an explicit route to Rocky's `main` agent.
- Added the explicit `discord:default → main` route, validated the configuration, and confirmed Rocky's channel probe passed. A gateway restart was initiated to load the live binding.

CAPABILITY STATUS
- Rocky's Discord account now has explicit routing to the main agent for reliable message handling.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-08-24 (Session 93 — LegalServer V2 MCP and Zoom Contact Center app)
====================================================

LEGALSERVER V2 MCP BUILT AND ISOLATED
- Built and validated LSMCP-V2 as a separate read-only Core API v2 MCP with independent configuration, logs, and process files; the LIVE MCP was not modified or restarted.
- Confirmed authentication and matter-search operation, tightened default responses to minimal case fields, and documented that tested open/close date filters are unsupported by the current Core API operation.
- Confirmed complete daily case-change tracking will require a filtered System Log or Case Status History report through the Reports API; no LegalServer writes were performed.

ZOOM CONTACT CENTER / LEGALSERVER APP SCAFFOLD DEPLOYED
- Deployed the initial Vercel OAuth callback and Contact Center home page, added required security headers, and verified production health and callback handling.
- Installed and tested the development Zoom app with Contact Center engagement context diagnostics; Zoom Phone was explicitly excluded from the workflow.
- Identified an SDK initialization/configuration issue for follow-up; no client or case data was logged or added to this README.

ROUTINE REPORTING OPERATIONS
- Completed the RTC weekly report for August 17–23 with four generated PDFs and an Outlook draft; no email was sent.
- Started the hardened YULAA weekly extraction in read-only mode with eight workers; LegalServer and monday.com write-back remained disabled.

CAPABILITY STATUS
- Added isolated LegalServer Core API v2 search capability and a deployed Zoom Contact Center app foundation.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-08-26 (Session 95 — LegalServer callback app completion and reporting handoff)
====================================================

ZOOM CONTACT CENTER / LEGALSERVER CALLBACK APP COMPLETED
- Confirmed the deployed app remains authenticated to the Live LegalServer report and loads callback cases read-only, with the corrected XML parser returning the expected case fields and available phone fields.
- Fixed LegalServer note creation so editable text preserves line breaks and blank lines, including a separate Outcome / notes section.
- Diagnosed microphone denial inside the LegalServer iframe as a parent Permissions Policy restriction; documented the required iframe delegation and a feasible reverse-proxy/self-hosting architecture. No self-host migration was started.

REPORTING PROJECT HANDOFF
- Created the `Average Call handling Report` project handoff for a rolling three-month Family English/Spanish queue average handling-time analysis, including methodology, staff results, source queue IDs, and the limitation that the available records do not expose the complete named assignment roster.

CAPABILITY STATUS
- Live LegalServer callback lookup, Zoom Contact Center integration, and LegalServer note formatting were materially extended and verified.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-08-27 (Session 96 — Zoom app allow-list correction and Hotline Phone Tree deliverables)
====================================================

ZOOM APP CONFIGURATION AND DEPLOYMENT VERIFIED
- Diagnosed the Zoom app's unavailable state and corrected the destination-domain guidance: the Live LegalServer host belongs in the Domain Allow List, not the OAuth redirect allow list.
- Reverted the app's externally opening buttons to Copy URL behavior while Zoom domain review remains pending.
- Redeployed the current Vercel build and verified READY status, HTTP 200 health checks, and both Copy URL buttons in production.

SLS HOTLINE PHONE TREE DELIVERABLES COMPLETED
- Retrieved and transcribed the SLS Hotline flow audio, documenting routing, prompts, menu destinations, wait/transfer/voicemail conditions, and unclear items.
- Saved the completed Markdown and Word documents in the authorized MattRocky SharePoint folder `SLS Hotline Phone Tree`.
- Created a local `Zoom Phone Tree` checkpoint; a separate ChatGPT project/workspace entry could not be created from the Discord session.

CAPABILITY STATUS
- Existing Zoom Contact Center, Vercel deployment, SharePoint document-generation, and Word-export capabilities were exercised and extended.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-08-28 (Session 97 — Average Call Handling Report refinement)
====================================================

AVERAGE CALL HANDLING REPORT REFINED
- Restated the Family English/Spanish queue average handling-time results at Matt's request with one staff entry removed from the displayed list; aggregate results were unchanged.
- Preserved the report's methodology and queue-roster limitation in the existing project handoff.

CAPABILITY STATUS
- Existing read-only Zoom Contact Center reporting and project-handoff capability was exercised and refined.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-08-30 (Session 98 — Family Queue report refinement)
====================================================

AVERAGE CALL HANDLING REPORT REFINED
- Restated the Family-English/Family-Spanish queue average handling-time results at Matt's request with one staff entry removed from the displayed list; aggregate results were unchanged.
- Preserved the report's methodology and queue-roster limitation in the existing project handoff.

CAPABILITY STATUS
- Existing read-only Zoom Contact Center reporting and project-handoff capability was exercised and refined.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-08-25 (Session 94 — Zoom Contact Center app fixes and GitHub/Vercel synchronization)
====================================================

ZOOM CONTACT CENTER / LEGALSERVER APP EXTENDED AND FIXED
- Added compact case-history widgets with labeled fields for Case ID, Date Opened, Date Closed, Legal Problem Code, and Case Status; dates display as MM/DD/YYYY.
- Improved client matching details, including full mailing address on selection and safe SSN handling that preserves a value such as `0000` while masking full SSNs.
- Added refresh-on-reopen behavior and removed the Matter ID column; Case IDs use Copy URL buttons because Zoom Contact Center did not permit reliable external navigation.
- Broadened flow/legal-issue variable parsing and added temporary diagnostics/probe support. Diagnostics confirmed Zoom returned no exposed app variables for the test engagement; the temporary `Housing-ENG` probe was removed and normal discovery restored.
- Deployed the updates to production and verified READY status, HTTP/health checks, and the case-widget/date-formatting behavior.

GITHUB AND VERCEL SOURCE SYNCHRONIZATION
- Synchronized `SLSRocky/zoom-dashboard` with the current production Vercel source, including the current dashboard UI and API routes; verified source parity and pushed commit `acd912f`.
- Created private repositories and synced the latest source for `legalserver-pdc-reopen`, `legalserver-c4l-sync`, and `legalserver-ch7-sync`; excluded environment files and Vercel metadata.
- Created and synchronized private repository `SLSRocky/legalserver-conflict-check-email`; verified the source and connected Vercel to its `main` branch. The canonical project URL still returned 404 while the promoted CLI deployment was SSO-protected, so public live status remains unconfirmed.

CAPABILITY STATUS
- Existing Zoom Contact Center, LegalServer lookup, Vercel deployment, and GitHub synchronization capabilities were materially extended and corrected.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-01 (Session 100 — Funnel report PDF rendering and validation)
====================================================

FUNNEL REPORT PDF WORKFLOW FIXED AND STANDARDIZED
- Regenerated the August 2026 SLS and RTC chart-only PDFs after correcting blank, cropped, and incomplete renderings; the final PDFs are single-page, full-size January–August 2026 charts.
- Permanently updated the monthly report builder and scheduled job to use the shared chart renderer, preserve the workbook's top reference line, and keep future PDFs chart-only.
- Replaced the corrected PDFs in SharePoint; Excel workbooks were left unchanged.

FUNNEL REPORT NUMBERS VERIFIED
- Verified August totals against the live Zoom data: SLS 9,501 total / 1,896 handled and RTC 2,403 total / 673 handled.
- Confirmed the difference was limited to four records outside the two configured hotline flows; conversion and handling rates remained stable, with no evidence of a reporting-definition change.

CAPABILITY STATUS
- Existing funnel-report generation, chart rendering, SharePoint delivery, and scheduled monthly processing capabilities were fixed and verified.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-02 (Session 101 — YULAA report refresh and hotline-flow verification)
====================================================

YULAA REPORT REFRESH FIXED
- Refreshed the LIVE YULAA report in read-only mode after removing a blank saved filter parameter that caused an HTTP 400 response.
- Confirmed 621 cases remain with both YULAA fields blank; the prior 3,870-case update was already complete and verified with no errors.

SLS HOTLINE FLOW VERIFIED
- Checked the current published hotline flow and confirmed that 9 repeats the menu or informational recording in every English and Spanish menu.

CAPABILITY STATUS
- Existing LegalServer/YULAA read-only reporting and Zoom hotline-flow inspection capabilities were exercised and corrected.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-08-31 (Session 99 — Security review, YULAA operations, and reporting deliverables)
====================================================

OPENCLAW SECURITY REVIEW COMPLETED
- Performed a read-only comparison of current OpenClaw security guidance with the host configuration and documented critical and warning findings, including ingress/tool over-permission, missing sandbox restrictions, credential-handling risk, plugin drift, and host hardening gaps.
- Created an unsent security-review email draft for Matt; no configuration changes or email transmission occurred.

YULAA OPERATIONS AND RATE-LIMIT FOLLOW-UP
- Refreshed the LIVE YULAA report to 4,473 cases and identified 3,870 cases with at least three recorded attempts.
- Diagnosed the prior field-update run's failures as LegalServer API throttling/availability responses; 83 updates were verified, 64 cases were already correct, and 5,184 attempts failed.
- Staged 20 checkpointed, single-worker chunks with 429/503 backoff and scheduled overnight processing plus a read-only morning status check. The weekly Judicial extraction also started in read-only mode; LegalServer and monday.com write-back remained disabled.

REPORTING AND DOCUMENT DELIVERABLES
- Completed the RTC weekly reporting run for August 24–30, generating four PDFs, uploading them to SharePoint, and creating an Outlook draft; no email was sent.
- Retrieved the complete active Zoom Contact Center disposition list (145 entries) and updated the existing MattRocky SharePoint Word document to contain only the requested number and disposition-code/name columns.
- Verified that exact Vercel Hobby edge-request usage is not available through the account's usage API; no account changes were made.

OTHER OPERATIONAL WORK
- Completed read-only availability checks for a proposed business account handle across Instagram, Facebook, YouTube, and Gmail and identified alternative handle candidates.

CAPABILITY STATUS
- Existing OpenClaw security-audit, YULAA, Zoom Contact Center, RTC reporting, SharePoint, Outlook-draft, and Vercel diagnostic capabilities were exercised and materially documented.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-08-21 (Session 91 — Lossless-Claw rollout and history migration)
====================================================

LOSSLESS-CLAW ENABLED ACROSS ROCKY, ADRIAN, AND GRACE
- Installed and activated Lossless-Claw 0.15.3 for all three runtimes; gateways restarted successfully and plugin loading was verified.
- Initialized and integrity-checked each database; QMD remained enabled and unchanged.

HISTORICAL CHAT IMPORTS COMPLETED
- Imported Rocky's historical messages plus the available Adrian/Ally and Grace/Moses chat histories into their respective Lossless-Claw databases.
- Adrian/Ally import: 340 messages across four session files; Grace/Moses import: 46 messages from one importable session file; migration backups were retained.
- Non-importable trajectory files were left unchanged; private account isolation and permissions were preserved.

CAPABILITY STATUS
- Added durable lossless conversation recall for Rocky, Adrian, and Grace, with verified database integrity and preserved recovery backups.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-08-22 (Session 92 — Lossless-Claw rollout checkpoint)
====================================================

LOSSLESS-CLAW ROLLOUT VERIFIED
- Confirmed Lossless-Claw is active for Rocky, Adrian, and Grace after the prior-day rollout.
- Verified the imported historical-chat counts, database integrity checks, preserved migration backups, and unchanged QMD configuration.
- Confirmed Grace's account isolation and permissions remained intact; non-importable trajectory files were not altered.

CAPABILITY STATUS
- Durable cross-runtime conversation recall is operational with recovery safeguards preserved.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-08-20 (Session 90 — LegalServer program lookup and daily call summary)
====================================================

LEGALSERVER PROGRAM LOOKUP COMPLETED
- Processed Matt's attached case list through the approved read-only Case Info export and mapped 2,274 of 2,455 cases to Assigned Program.
- Results were summarized as LSC/CBF Eligible (1,622), RTC (584), Pro Bono (62), SLS - NOFA (3), and three error results; 181 cases were not found in the current export.
- Removed a stale saved filter from the read-only MCP request path to complete the lookup; no LegalServer writes were performed.
- Produced a case-to-program mapping workbook for Matt without recording client details in this log.

ROUTINE OPERATIONS
- August 20 daily call-summary automation completed and recorded the aggregate call snapshot for the day.

CAPABILITY STATUS
- Existing read-only LegalServer reporting and workbook-generation capabilities were used and validated.
- No new external platform connection or configuration was added; no credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-08-13 (Session 84 — Document workflow and routine monitoring)
====================================================

WORK COMPLETED
- Generated a client-intake facts printout for Ally's workspace using the existing document-generation workflow.
- Routine GHLA rejected-transfer monitoring and Monday daily call-summary automation ran successfully.

CAPABILITY STATUS
- Existing document-generation, monitoring, and reporting capabilities were used.
- No new external platform connection, configuration, or production deployment was added.
- No sensitive client details or credentials were added to this README.

====================================================
2026-08-16 (Session 86 — README Maintenance Workflow and Skill Workshop)
====================================================

README MAINTENANCE HARDENED
- Hardened the nightly README workflow to inspect all date-prefixed memory/note files, including timestamped filenames, available conversation transcripts, and README/git history before deciding to skip.
- Substantive fixes, configuration changes, capability work, and operational notes are now included even when no external platform was added.
- A reusable workflow proposal was created in Skill Workshop; it remains pending approval.

SKILL WORKSHOP ACCESS
- Documented the OpenClaw Control UI path for reviewing the pending workflow proposal: Skills → Workshop.
- No credentials, tokens, client data, or message contents were recorded.

====================================================
2026-08-17 (Session 87 — LegalServer MCP, RTC reporting, and YULAA operations)
====================================================

LEGALSERVER LIVE MCP UPDATED
- Added the Case Alerts and Case Referral Info reports, refreshed the related Case Info configuration, and removed unsupported saved Matter ID URL filters.
- Verified both new reports with an adjustable date range through the live MCP; Matter ID matching remains local where the upstream filter is unsupported.
- Registered and activated the `UPDATE_ALL` workflow: refresh the canonical LIVE catalog, validate definitions and URLs, run smoke tests, and verify Rocky, Adrian, and Grace access.
- Added routing guidance so Grace uses the LegalServer MCP for LegalServer data requests and avoids it for unrelated questions.

RTC WEEKLY REPORTING COMPLETED
- Ran the maintained read-only data pipeline for August 10–16, generated and uploaded four PDFs, and created the Outlook draft with all four attachments; no email was sent.
- Confirmed no API cap-splitting was needed and temporary processing files were cleaned up.

YULAA WEEKLY EXTRACTION STARTED
- Started the hardened read-only judicial extraction with four workers; the source report contained 5,781 rows, including 3,320 without docket URLs.
- LegalServer and monday.com write-back remained disabled; completion and LOG/email delivery were pending due to slow judicial responses.

CAPABILITY STATUS
- Existing LegalServer, RTC reporting, and YULAA capabilities were refreshed or exercised; no new external platform connection was added.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-08-18 (Session 88 — LegalServer funding analysis and SharePoint deliverables)
====================================================

LEGALSERVER FUNDING ANALYSIS COMPLETED
- Analyzed LegalServer Case Info records by Date Opened for 2022 through August 18, 2026, using stable-case-ID deduplication after identifying a duplicate-field response-formatting issue.
- Produced yearly funding-code totals and an RTC vs. Non-RTC comparison; RTC-funded classification covers RTC, SLS - RTC - ARPA, and SLS - RTC - HUD, with blank/missing codes shown separately.

REPORTING DELIVERABLES CREATED
- Created an Outlook draft summarizing the yearly funding analysis; it was saved as a draft and not sent.
- Created and uploaded the funding-code summary workbook and the RTC vs. Non-RTC comparison workbook to MattRocky SharePoint's Case Data folder.

CAPABILITY STATUS
- Existing read-only LegalServer analysis, workbook generation, SharePoint upload, and Outlook draft capabilities were exercised and extended.
- No LegalServer writes or outbound email were performed; no credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-08-19 (Session 89 — LegalServer referral count and Grace MCP synchronization)
====================================================

LEGALSERVER REFERRAL COUNT VERIFIED
- Re-ran the March 2026 referral report after correcting the report-filter issue: 142 report rows represent 119 unique Matter IDs.
- Confirmed the transferred-case count should be reported as 119 unique matters, not the raw row count.

GRACE LEGALSERVER MCP UPDATED
- Removed Grace's stale report MCP configuration and preserved a timestamped recovery backup.
- Deployed the current LIVE 32-report catalog, preserved Grace's separate credentials, corrected report URLs and logging, and restarted her gateway.
- Smoke testing passed with 8 tools, all 32 reports, and referral report load 9067 available.

CAPABILITY STATUS
- Existing LegalServer reporting and multi-runtime synchronization capabilities were refreshed and verified.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-08-15 (Session 85 — Adrian SharePoint and Ally mailbox fixes)
====================================================

ADRIAN SHAREPOINT CONTENT READ FIXED
- Corrected Adrian's SharePoint file-content read path so redirected download responses are followed.
- Added verification that the returned body byte count matches SharePoint's reported file size, preventing false empty-content results.
- Fresh verification of `MattTest.txt` returned its expected 5-byte content.

ADRIAN / ALLY MAILBOX ACCESS FIXED
- Added explicit routing for Ally mailbox inbox reads and draft creation through the active MS365 tools.
- Configured Ally's mailbox as `astratos@slsct.org` and refreshed the main gateway.
- Verified a fresh inbox read returned HTTP 200; no email or draft was created during testing.

CAPABILITY STATUS
- Adrian can now reliably read SharePoint file contents and access Ally's mailbox for approved inbox/draft workflows.
- No credentials or message contents were added to this README.

====================================================
2026-08-11 (Session 82 — LegalServer MCP refresh, case-count semantics, and Grace synchronization)
====================================================

LEGALSERVER MCP CONFIGURATION REFRESHED
- Refreshed Rocky's LegalServer report configuration from the SharePoint `MCP Report List & URLs.docx` source.
- Updated the Case Info report from stale load `8803` to the approved load `8869` and removed the unsupported empty `matter_identification_number` filter.
- Rebuilt and verified the refreshed endpoint with HTTP 200 and 3,821 rows through 2026-07-15.

UNIQUE CASE-COUNT CAPABILITY ADDED
- Added `count_unique_legalserver_cases` to both Rocky's and Grace's LegalServer MCPs.
- “Number/count of cases” now deduplicates report rows by stable case/database ID; raw report row counts remain distinct.
- Verification: 258 report rows for August 3–9 represented 196 unique cases.

GRACE LEGALSERVER MCP SYNCHRONIZED
- Corrected Grace's Case Info configuration by synchronizing the current report URL and matching API key for load `8869`.
- Preserved Grace's separate bearer token, backed up configuration files, restarted her gateway, and verified HTTP 200 and healthy runtime.
- Added a standing refresh rule requiring Grace's report URLs and matching API keys to be updated together.

CODEX LOG DATABASE MAINTENANCE
- Safely removed oldest rows from `logs_2.sqlite`, vacuumed the database, and reduced it from 231,870,464 bytes to 46,862,336 bytes.
- SQLite integrity check passed; the owning Codex process was restarted, and a backup was retained.

CAPABILITY STATUS
- New capability: deduplicated LegalServer case counts across Rocky and Grace.
- Existing LegalServer reporting was refreshed from the current SharePoint source and verified for both runtimes.
- No LegalServer writes were performed.

====================================================
2026-08-12 (Session 83 — Adrian/Ally Discord and GPT configuration)
====================================================

ADRIAN / ALLY CONFIGURATION UPDATED
- Adrian's Discord bot is configured as the named `adrian` account and routed to Ally's server/channel; Rocky's default Discord binding was preserved.
- Ally's agent model was updated to `openai/gpt-5.6-luna`.
- Ally's active valid OpenAI OAuth profile is `mdugan@slsct.org`; the former `astratos@slsct.org` profile is expired.
- The OpenAI subscription tier is not exposed by OpenClaw and remains unverified.

CAPABILITY STATUS
- Adrian/Ally now has the updated GPT-5.6 Luna model configuration and verified OpenAI OAuth authentication.
- Legacy `openclaw-ally.service` remains in an auto-restart failure state because it uses an outdated Node.js runtime; the main gateway remains active.
- No credentials or bot tokens were written to the README.

====================================================
2026-08-03 (Session 80 — Funnel baseline, Staff ISP fix, NHPD local database)
====================================================

FUNNEL REPORT BASELINE UPDATED
- Corrected the July 2026 SLS and RTC Funnel Report charts using Matt's June-adjusted historical values.
- Updated both source templates with the corrected October 2025–July 2026 baseline for future reports.
- Re-generated and uploaded corrected chart PDFs and created an Outlook draft; no email was sent.
- Fixed the Funnel Report Zoom credential loader to support the active `tools/zoom-contact-center-mcp.env` format.

STAFF ISP REPORT CONFIGURATION FIXED
- Updated `staff_isp_report.py` to use the active Zoom Contact Center env-file format as a credential fallback.
- Processed and uploaded the July 2026 Staff ISP Report to SharePoint: 2,058 rows, 201 unique IPs, 1,735 sign-ins, and 323 sign-outs.

NHPD LOCAL DATABASE CAPABILITY ADDED
- Downloaded Matt's complete NHPD subscription workbook from SharePoint and built a local SQLite database containing 120,868 nationwide properties and all 271 source fields.
- Added integrity validation, dataset metadata, CT validation (1,716 properties / 96,425 units), and usage documentation.
- Stored references to the database in both Rocky's and Grace's memory so Rocky, Grace, Moses, and Matt can ask property and density-map questions.
- Refresh workflow is currently manual after a replacement workbook is uploaded to SharePoint.

CAPABILITY STATUS
- New capabilities: corrected Funnel Report baseline automation, Staff ISP processing with current Zoom credentials, and local NHPD property search/analysis with Connecticut density-map support.
- The YULAA weekly batch stalled early in read-only mode; no LegalServer or monday.com writes occurred.

====================================================
2026-08-04 (Session 81 — Staff ISP, NHPD, and LegalServer MCP refresh)
====================================================

STAFF ISP REPORT CONFIGURATION FIXED
- Updated `staff_isp_report.py` to fall back to the active Zoom Contact Center MCP environment-file format.
- Processed and uploaded the July 2026 Staff ISP Report to SharePoint: 2,058 rows, 201 unique IPs, 1,735 sign-ins, and 323 sign-outs.

NHPD LOCAL DATABASE CAPABILITY ADDED
- Built a local SQLite database from Matt's complete NHPD workbook: 120,868 nationwide properties, 271 source columns, and an integrity check of `ok`.
- Added dataset metadata, Connecticut validation (1,716 properties / 96,425 units), and usage documentation; refresh remains manual after a replacement SharePoint workbook is uploaded.

LEGALSERVER MCP REFRESH AND GRACE SYNCHRONIZATION
- Refreshed the main LegalServer report configuration from the current report-list document; Case Info now uses verified report 8803 and omits the unsupported empty `matter_identification_number` filter.
- Updated the Case Info catalog to the current 25 approved V3 columns and verified the live Case Info URL returned HTTP 200.
- Installed secured SSH access from Rocky to Grace and synchronized Grace's MCP configuration, catalog, source documentation, V3 workbook, and verified runtime; catalog validation passed and runtime hashes match.

CAPABILITY STATUS
- Existing Staff ISP, NHPD property analysis, and LegalServer report capabilities were fixed, extended, or synchronized.
- No LegalServer writes were performed.

====================================================
2026-08-02 (Session 79 — RTC monthly reporting and Staff ISP report check)
====================================================

RTC MONTHLY REPORTING WORKFLOW COMPLETED
- Ran the existing Zoom Contact Center → PDF report → SharePoint → Outlook draft workflow for July 2026.
- Processed 160,062 records and identified 1,903 external inbound calls.
- Generated and uploaded exactly four PDFs and created the Outlook draft for the July 1–31 reporting period; no message was sent.

STAFF ISP MONTHLY REPORT CHECK
- The July 2026 Staff ISP report run was attempted but stopped before workbook generation or SharePoint upload.
- Blocker: the report process could not find the required Zoom `account_id`, `client_id`, and `client_secret` configuration values.

CAPABILITY STATUS
- Existing monthly reporting, SharePoint upload, and Outlook draft capabilities were exercised successfully for RTC.
- No new external platform connection or configuration was added.
2026-09-03 (Session 40 — Zoom Legal Server Lookup review and Contact Center investigation)
====================================================

ZOOM LEGAL SERVER LOOKUP APP
- Prepared the non-secret metadata needed for Zoom review of the Legal Server Lookup app, including the approved LegalServer domain and SLS-CT policy/support/documentation URLs.
- Verified the production Vercel app and its public policy/support URLs are reachable; the Development Client ID remains a value Matt must copy from Zoom Marketplace app credentials.
- Investigated external navigation failures through multiple UI implementations, including direct underlined anchors and the Zoom SDK URL-launch capability. Direct links and right-click new-window behavior also fail in the embedded Zoom webview, indicating a container/domain-policy issue rather than a button implementation issue.
- Recorded the operational next steps: save the exact app configuration, fully restart Zoom, remove/re-add the development app, and use the copy-URL fallback or pursue Zoom webview/domain-policy support if navigation remains blocked.

ZOOM CONTACT CENTER INVESTIGATION
- Confirmed from Zoom help documentation that a voice engagement supports up to 10 participants in a conference; no account setting was found to raise that participant limit.
- Performed read-only same-day inbound call investigations by phone number, flow, queue, agent, transfer presence, and engagement identifier. Contact Center data does not expose the destination extension for transfers, and Zoom Phone call logs are outside the configured Contact Center access.

CAPABILITY STATUS
- Existing Zoom Contact Center and Vercel capabilities were extended with documented app-navigation troubleshooting and more precise call-flow/transfer-limitations reporting.
- No new external platform connection or production configuration was added today.

====================================================
2026-10-03 (Session — F2K token print layouts)
====================================================

F2K TOKEN LAYOUTS COMPLETED
- Created and visually verified 300-DPI, portrait letter-size, three-up duplex PDFs for the 5, 10, 20, and 50 token designs, with crop marks and matching front/back pages for duplex printing.
- Uploaded the four verified PDFs to the MattRocky SharePoint F2K folder and created/uploaded front/back PSD layout derivatives for the 5-token design; original source files were preserved.

CAPABILITY STATUS
- Existing Photoshop/PDF layout and SharePoint upload capabilities were exercised successfully; no new external platform connection or configuration was added.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-10-04 (Session — F2K landscape duplex alignment)
====================================================

F2K LANDSCAPE DUPLEX LAYOUTS COMPLETED
- Created and visually verified 300-DPI, landscape 4-up duplex PDFs for the token designs, enlarging the layout to approximately 5.1 × 2.78 inches per token.
- Diagnosed duplex registration feedback, produced test revisions, restored the requested unmirrored back page, and finalized PAGE 1/PAGE 2 labels with a 0.20-inch leftward PAGE 2 offset.
- Applied the finalized layout to the 10, 20, and 50 token PDFs and uploaded the completed files to the existing SharePoint F2K folder.

CAPABILITY STATUS
- Existing Photoshop/PDF layout, print-registration adjustment, and SharePoint upload capabilities were exercised successfully; no new external platform connection or configuration was added.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-10-02 (Session — travel planning assistance)
====================================================

TRAVEL PLANNING ASSISTANCE
- Researched practical BDL–MSY routing options for February 2027 and compared a Boston nonstop alternative with one-stop routings through major connecting airports.
- Recommended prioritizing total travel time and comfortable connection windows; schedules were noted as subject to change.

CAPABILITY STATUS
- Existing web-research and travel-planning capability was exercised; no external platform connection or configuration was added.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-10-01 (Session — September monthly reporting)
====================================================

MONTHLY REPORTING COMPLETED
- Completed the September 2026 Funnel Report workflow for SLS and RTC, including the verified report artifacts, SharePoint uploads, and Outlook draft; no email was sent.
- Verified the September Staff ISP report had already completed successfully and was uploaded to SharePoint, avoiding a duplicate run.
- Confirmed the Funnel Report's Zoom credential parser is compatible with the active environment-file naming convention; no credentials or tokens were recorded.

CAPABILITY STATUS
- Existing Funnel, RTC, and Staff ISP reporting capabilities were exercised and verified; no new external platform connection was added.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-29 (Session — LegalServer Lookup UI refinement)
====================================================

LEGALSERVER LOOKUP UI UPDATED
- Refined the client-match card layout so Intake Date, DOB, and SSN appear on separate non-wrapping lines, followed directly by email and location.
- Verified the change, pushed the application update to GitHub, and redeployed the production Vercel app successfully.

CAPABILITY STATUS
- Existing LegalServer Lookup capability was refined and redeployed; no new external platform connection was added.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-09-28 (Session — RTC reporting and YULAA operations)
====================================================

RTC WEEKLY REPORTS COMPLETED
- Ran the automated RTC pipeline for September 21–27, 2026.
- Created the Outlook draft with exactly four report attachments; no email was sent.
- Reported counts: Inbound 431, Vet xFer 19, Non-Area 81, Eligible 197.
- No cap-splitting was required, and temporary `/tmp/rtc` data was removed successfully.

YULAA WEEKLY EXTRACTION ATTEMPTED
- Started the hardened read-only judicial extraction with four workers.
- The runner fetched 854 LegalServer rows, including 118 without docket URLs, but processing did not complete.
- No SharePoint log upload or email was sent, and no LegalServer writes were performed.

CAPABILITY STATUS
- Existing RTC reporting and read-only YULAA capabilities were exercised; no new external platform connection was added.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-10-05 (Session — F2K layouts, Funnel repair, and NHPD refresh)
====================================================

F2K PRINT LAYOUTS COMPLETED
- Completed and uploaded the final landscape 4-up duplex PDFs for the 5, 10, 20, and 50 token designs, with PAGE 1/PAGE 2 labels and the requested PAGE 2 registration offset; also uploaded an unshifted 5-token reference PDF.

MONTHLY FUNNEL REPORT REPAIR COMPLETED
- Repaired the September SLS and RTC Funnel reports after August historical values plotted as zero, restored the verified prior-month values, and uploaded corrected workbooks/PDFs.
- Updated the report builder to carry forward prior current-year values automatically; verified the September SLS increase against the underlying monthly summaries and created an Outlook draft with the corrected PDFs without sending it.

NHPD DATABASE REFRESH COMPLETED
- Rebuilt and validated the local NHPD SQLite database from the replacement workbook: 122,174 rows, 271 columns, 1,593 Connecticut properties, and 89,899 Connecticut units; SQLite integrity check passed.
- Preserved a rollback database and moved the superseded workbook to Trash at Matt's request.

CAPABILITY STATUS
- Existing PDF/SharePoint layout, Funnel reporting, and NHPD database capabilities were fixed, extended, or exercised successfully; no new external platform connection was added.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-10-06 (Session — Dexter Zoom MCP access)
====================================================

DEXTER ZOOM MCP ACCESS COMPLETED
- Deployed the pinned canonical Zoom Contact Center MCP revision to Dexter with isolated credentials and wired its active registration to the instance-specific environment file.
- Restarted Dexter and verified the service remained active, gateway port 18793 was listening, the MCP handshake succeeded, and a harmless live Zoom queue probe completed successfully.
- Confirmed Rocky and Adrian continue using Rocky’s main registration; Grace’s reload/probe verification remains pending, and Ally remains outside this rollout due to its pre-existing profile/state migration issue.

CAPABILITY STATUS
- Existing Zoom Contact Center MCP and isolated-instance administration capabilities were configured and verified; no credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-10-07 (Session — Dexter governance, Zoom training, and model configuration)
====================================================

DEXTER GOVERNANCE AND CAPABILITIES
- Hardened Dexter’s Microsoft Graph connector so email sending is blocked while unsent draft creation is allowed; requests from Sandy to send mail require Matt’s approval, and the rule was added to Dexter’s governance instructions.
- Added and verified Dexter-specific Zoom call-counting guidance: count unique inbound engagements with exact queue, direction, channel, outcome, and Eastern-time filters, and distinguish inbound attempts from answered calls and other outcomes.
- Investigated Dexter’s Discord responsiveness and restored its saved primary model to `openai/gpt-6-luna`; service restart remains pending because remote sudo requires the Dexter host password.

OTHER OPERATIONAL NOTES
- Staged the U.S. Census Bureau Data API MCP source and verified its build, but did not connect it: the full feature set requires unavailable Docker/Postgres, and the protected API-key entry was canceled when the work was paused.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-10-08 (Session — Dexter SharePoint access and routing diagnosis)
====================================================

DEXTER SHAREPOINT ACCESS FIXED AND VERIFIED
- Fixed Dexter’s SharePoint file reader to fall back to Microsoft Graph’s standard content endpoint when app-only metadata omits its temporary download URL; reloaded the MCP and verified the protected test file can be downloaded successfully.
- Confirmed the SharePoint TEST folder still exists under the Sandy & Dexter Documents library without exposing file contents.
- Diagnosed Dexter’s failure to find the folder as a local-workspace/tool-routing or stale-session issue rather than a SharePoint permission failure; the SharePoint MCP exposes all 10 expected tools.

CAPABILITY STATUS
- Existing Dexter SharePoint read capability was repaired and verified; no credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-10-09 (Session — AI policy, Zoom flow extraction, and Census MCP)
====================================================

SLS AI USAGE POLICY DRAFT UPDATED
- Prepared an SLS AI Usage Policy draft from approved example policies and funder guidance, covering confidentiality, tool approval, human review, incident reporting, training, governance, and annual review.
- Added a general SLS-managed AI assistant definition for on-premises/SLS-controlled assistants, retained the required inventory and authorization controls, and uploaded verified Markdown and searchable PDF draft versions to the SharePoint AI Policy folder.

ZOOM RTC FLOW EXTRACTION COMPLETED
- Extracted and verified all 38 exits from the published RTC Hotline `ENG-GHLAZipCodes` condition widget, including the recorded configuration discrepancy for one ZIP-match exit.
- Saved the redacted exit list locally and created an unsent Microsoft 365 review draft with the file attached.

CENSUS MCP CONNECTION COMPLETED
- Registered and live-tested the Census Bureau Data API MCP using protected credential handling; the probe exposed five tools and prompts and the API reachability check succeeded.
- Added a local built-server fallback because Docker/Postgres is unavailable; database-backed Census features remain pending that runtime.

CAPABILITY STATUS
- Existing SharePoint, Zoom Contact Center, Microsoft 365, and MCP connection capabilities were extended and verified; no credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-10-12 (Session — RTC reporting and YULAA extraction operations)
====================================================

RTC WEEKLY REPORTS COMPLETED
- Completed the October 5–11 RTC weekly reporting run, creating and uploading four PDFs and an unsent Microsoft 365 draft; the run verified 35,308 records, 573 external inbound calls, no cap-splitting days, and temporary-file cleanup.

YULAA EXTRACTION BLOCKED SAFELY
- Refreshed the read-only LegalServer source and found 1,015 rows, including 133 without docket URLs; the extraction was stopped after the initial dependency/performance blockers and no LegalServer, SharePoint, Monday.com, or email writes occurred.

CAPABILITY STATUS
- Existing RTC reporting, SharePoint upload, Microsoft 365 draft, and read-only YULAA workflow capabilities were exercised; no credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-10-13 (Session — Zoom operations, secure access guidance, and photo cleanup)
====================================================

OPERATIONS AND GUIDANCE
- Investigated a token-refresh reminder without exposing protected credentials; no confirmed JWT implementation or recorded expiration metadata was found.
- Queried Zoom Contact Center calls for Housing and RTC Advocate queues and verified an agent-specific call count using Eastern-time scoping and unique engagements.
- Provided secure guidance for persistent email access: remember the approved connector and re-authentication procedure, never passwords or tokens.
- Explained the existing enclosure YAML schema and the compatibility-safe approach for Family subsections pending parser support.

SHAREPOINT PHOTO CLEANUP COMPLETED
- Completed verified duplicate/near-duplicate photo cleanup using `DUP_` for exact duplicates and `CLOSE_` for near-identical files, preserving chronological originals and existing labels.
- Renamed 160 exact duplicates and 137 near-identical images in the first pass; 25 originally listed files were no longer resolvable and were left unchanged.
- Repeated the cleanup on the current unmarked set: 15 additional near-identical photos renamed, with no new exact duplicates; MP4 clips were excluded.

CAPABILITY STATUS
- Existing Zoom, SharePoint, secure-credential, YAML, and photo-processing capabilities were exercised or extended; no credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-10-14 (Session — slideshow recreation and F2K calibration)
====================================================

MISSION TRIP SLIDESHOW RECREATED
- Recreated the cleaned-photo slideshow with 168 varied collage frames and 2 seconds per collage, producing a verified 5:36 H.264/AAC MP4 with a gentle music fade.
- Uploaded the new comparison video to the existing SharePoint Mission Trip folder; existing videos and MP4 source clips were preserved.

F2K DUPLEX CALIBRATION COMPLETED
- Applied the final page-2 registration adjustment from the 10-token test to the 20- and 50-token landscape 4-up duplex PDFs, preserving originals and uploading distinct calibrated copies to the SharePoint F2K folder.

CAPABILITY STATUS
- Existing photo/video processing, PDF calibration, and SharePoint upload capabilities were exercised successfully; no credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-10-15 (Session — Mission Trip slideshow reflow)
====================================================

MISSION TRIP SLIDESHOW REFLOWED
- Built and visually reviewed a separate charcoal-matte review version that reflowed the photos into mostly three-photo slides, making smaller images more prominent while preserving uncropped/face-safe framing, requested full-screen exceptions, and dry-erase removal.
- Verified 227 JPEG frames and a 7:34, 1920x1080 H.264/AAC MP4 at 2 seconds per frame; packaged and uploaded the ZIP and matching video to the existing SharePoint Mission Trip folder.
- Preserved the earlier versions unchanged and recorded the next step as Matt's review; no credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-10-16 (Session — AI policy review, document repair, and SharePoint delivery)
====================================================

AI POLICY AND INVENTORY DOCUMENTS UPDATED
- Repaired and normalized the AI policy and approved-tool inventory Word packages after compatibility issues, preserving the requested numbered Core rules and embedded inventory table; verified the repaired Word/PDF pairs.
- Reviewed AI Usage Policy v8 from IT Director and HR Manager perspectives, identified governance, employment, monitoring, enforcement, incident-response, and continuity gaps, and delivered the summarized feedback PDF to the SharePoint AI Policy folder.
- Recorded the mission-trip slideshow reduction calculation: the 7:34 version would require removing approximately 137, 122, or 107 collage frames to reach 3:00, 3:30, or 4:00.

CAPABILITY STATUS
- Existing document-generation, Word/PDF repair, policy-review, SharePoint upload, and slideshow-analysis capabilities were exercised and verified; no new external platform connection was added.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-10-19 (Session — RTC reports and YULAA extraction)
====================================================

OPERATIONS
- RTC weekly reports completed for October 12–18: four verified PDFs were attached to an unsent mailbox draft; no cap-splitting days were needed, and temporary files were cleaned up.
- YULAA weekly judicial extraction launched with the scoped LegalServer report using a hardened read-only runner and four workers. The run covered 1,082 rows, including 139 without docket URLs; repeated CT Judicial transient errors left it in progress, with no LegalServer write-back, SharePoint log update, or email sent.

====================================================
2026-10-18 (Session — Mission Trip slideshow correction)
====================================================

MISSION TRIP SLIDESHOW CORRECTED AND VERIFIED
- Corrected the slideshow source selection after confirming that the intended set was the 305 photos at the root of the SharePoint `PictureV3` folder; the nested `Pictures` subfolder was excluded.
- Rendered and reviewed 153 two-photo slides with contain-framed 16:9 charcoal layouts, then verified and uploaded separate hard-cut H.264/AAC versions at 2 seconds per slide and 1.5 seconds per slide.
- The latest 1.5-second version is 229.5 seconds (about 3:49.5); both versions passed local decoding, media metadata, and remote-size verification.

CAPABILITY STATUS
- Existing photo/video processing and SharePoint upload capabilities were corrected and exercised successfully; no new external platform connection was added.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-10-26 (Session — RTC report recreation and durable reporting runner)
====================================================

RTC REPORT DRAFT RECREATED
- Re-ran the October 12–18 RTC reporting pipeline, regenerated and verified four PDFs, and created a new unsent mailbox draft; temporary report data was cleaned up.
- The initial launch issue was corrected by using the installed Python 3 executable; no duplicate draft was created by the failed launch.

HOUSING ABANDONMENT REPORT RUNNER HARDENED
- Diagnosed the month-by-month Zoom Contact Center report stopping after four days: the temporary interactive process ended without an API failure.
- Relaunched the aggregate-only, checkpointed runner as a persistent user-level service, resuming safely from its checkpoint; hourly status schedules were retained without duplication.

CAPABILITY STATUS
- Existing RTC reporting, Microsoft 365 draft verification, Zoom Contact Center extraction, checkpoint/resume, and durable-service capabilities were exercised or improved; no credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-10-27 (Session — durable reporting, alerting, calendar, and Fabric architecture)
====================================================

OPERATIONS AND ALERTING
- Reworked the Housing abandonment runner to checkpoint local half-day windows, preserve completed results, and use a longer service restart delay to reduce pagination/rate-limit restart loops; scheduled a one-time aggregate status check.
- Diagnosed the GHLA rejected-transfer alert feed returning an empty LegalServer report and changed the poller to fail closed with an error rather than silently reporting zero alerts; no incomplete or duplicate Zoom messages were posted.

MICROSOFT 365 AND FABRIC ARCHITECTURE
- Created three categorized calendar appointments from an approved time-off request, preserving full-day and partial-day timing.
- Updated and verified the LegalServer/Microsoft Fabric concept plan as a versioned PDF, documenting near-live polling, Bronze/Silver/Gold layers, snapshot/delta detection, event watermarks, and the distinction from true CDC; the original document was preserved.

CAPABILITY STATUS
- Existing Zoom Contact Center, LegalServer, Microsoft 365, SharePoint, and document-generation capabilities were exercised or improved; no credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-10-29 (Session — Housing Cleanup, Abandoned-Call Analysis, Fabric Planning)
====================================================

HOUSING ABANDONMENT PROJECT CLEANUP
- Stopped and disabled the failing local Housing-abandonment service, removed its unit, and confirmed no related process, cron job, or timer remained.
- Moved only the identified project scripts, checkpoint, reports, and logs to system trash; unrelated Housing data was left untouched.

ABANDONED-CALL ANALYSIS
- Read-only analysis of the shared Abandoned Calls monthly files produced overall and separate SLS Hotline/RTC Hotline abandonment percentages for January–October 2026; October was correctly treated as month-to-date through October 29.
- Confirmed the monthly Funnel Stage 3 report is aggregated by hotline rather than queue and does not separately report abandonment.

LEGALSERVER MCP / MICROSOFT FABRIC
- Created and uploaded a versioned Microsoft Fabric implementation runbook based on the LegalServer MCP concept architecture, covering setup, ingestion, normalization, change detection, quality, reporting, security, testing, monitoring, rollout, and rollback.
- Added near-live polling, Bronze/Silver/Gold layers, hashing, watermarks, overlap windows, deletion safeguards, and CDC limitations to the versioned architecture document; the original remained unchanged.
- Confirmed a DEV Fabric workspace can later be promoted or recreated for production, with separate data, connections, permissions, and secrets; a future Zoom workspace can be connected through Fabric cross-workspace patterns. No production pipelines or LegalServer settings were changed.

====================================================
2026-10-30 (Session — LegalServer docket URL corrections)
====================================================

LEGALSERVER CASE DATA CORRECTIONS COMPLETED
- Processed the approved workbook of 64 proposed docket URL replacements through the live LegalServer API, reading each record before writing and verifying each result afterward.
- Updated and verified 47 docket URL values; 17 were already correct, with 0 errors.
- Left the three manual-review rows and the separate review case untouched because they had no proposed replacement value.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-10-31 (Session — background operations status)
====================================================

BACKGROUND OPERATION STATUS
- A monitored background reporting command ended unsuccessfully during two attempts after SIGTERM; the failure was relayed for follow-up, and no successful completion or new report data was recorded.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-01 (Session — RTC monthly reporting and Staff ISP report)
====================================================

REPORTING OPERATIONS COMPLETED
- Completed the October 1–31 RTC monthly reporting pipeline and created the unsent Microsoft 365 draft for review.
- Completed and uploaded the October Staff ISP report to the approved SharePoint folder.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-02 (Session — RTC distribution update, report forwarding, and YULAA run status)
====================================================

RTC REPORT DISTRIBUTION UPDATED
- Added the approved Moses recipient to the maintained weekly and monthly RTC report recipient lists.
- Forwarded 59 March–October RTC reports and 14 January–March RTC reports from Sent Items to Moses; all 73 forwards were accepted successfully and mailbox verification found no missing requested subjects.

YULAA EXTRACTION STATUS
- A fresh read-only YULAA extraction was started from 1,243 LegalServer rows, including 164 without docket URLs, but stopped before completion; no LegalServer, Monday.com, SharePoint log, or email write was completed.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-03 (Session — LegalServer Fabric MCP transition and cleanup)
====================================================

LEGALSERVER MCP / MICROSOFT FABRIC
- Switched the active LegalServer integration to the Fabric-backed MCP and verified its DEV smoke-test permissions without displaying rows.
- Retired the old report-backed and V2 MCP projects/configuration from active use, moving the identified obsolete files to recoverable host trash while preserving shared material.
- Verified that no separate LegalServer MCP installation or configuration was present for Grace or Dexter.
- Added mandatory dataset-freshness timestamp metadata to every Fabric MCP response; the code build passed and the active MCP reload/protocol verification was initiated.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-05 (Session — LegalServer Fabric governance, retention, and connector updates)
====================================================

LEGALSERVER FABRIC MCP
- Implemented the reviewed client-tool specification sections 0–6 and then applied only the approved 0.2.1 changes 1–6; TypeScript builds and ten-tool local smoke tests passed, with no reload performed.
- Added governed fixed-column queries, allowlisted filters, sensitive-field protections, freshness metadata, bounded results, coded error logging, and sanitized audit behavior; preserved rollback copies for review.

PRIVACY AND RETENTION OPERATIONS
- Disabled automatic session-memory note writes and documented the prohibition on client-identifying data in durable memory and notes.
- Verified the active 30-day lossless-claw/session retention job, daily cleanup schedule, initial purge, and database integrity check; documented that cleanup is age-based only after a later review identified the long-running-session limitation.
- Recorded the privacy/retention decision in the approved SharePoint decision log; no existing notes were scrubbed automatically.

OTHER OPERATIONAL NOTES
- Confirmed the available Microsoft 365 mail connector could create a draft but not send mail; no outbound message was sent.
- Discussed requirements for a future new-Outlook ribbon add-in; no implementation or deployment was started.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-06 (Session — LegalServer homepage-alert assignment research)
====================================================

LEGALSERVER API RESEARCH
- Reviewed the available LegalServer API and MCP definitions to determine whether users assigned to receive homepage alerts can be changed programmatically.
- Found no documented API endpoint for changing Case/Client Alert homepage recipients; the documented User Update, Matter Assignment, and Reports APIs do not provide that operation.
- Determined that recipient assignment likely requires the LegalServer UI or a configured dynamic process; no undocumented write endpoint was attempted.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-09 (Session — RTC reporting and YULAA extraction status)
====================================================

REPORTING OPERATIONS
- Completed the November 2–8 RTC weekly reporting pipeline, producing four verified PDFs and an unsent Microsoft 365 draft; no cap-splitting days were needed and temporary files were cleaned up.
- A read-only YULAA weekly extraction fetched 1,317 report rows, then stalled on CT Judicial transient errors after 68 cases and was stopped; no LegalServer, SharePoint, or email write occurred.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-10 (Session — RTC reporting completion and connector verification)
====================================================

REPORTING OPERATIONS
- Recreated and verified the November 2–8 RTC weekly report set, uploaded four PDFs to the approved SharePoint folder, and created an unsent Microsoft 365 draft; the run recorded 675 external inbound calls, 267 eligible calls, 55 non-eligible calls, and no cap-splitting days.
- Reran the LegalServer Referrals & Demographics PDF and replaced the matching SharePoint and draft copies after verifying 23 unique referrals; the earlier 21-count discrepancy was traced to an older draft attachment.

CONNECTOR AND PRIVACY STATUS
- Confirmed the LegalServer Fabric connector 0.2.1 reload and all ten post-reload smoke tests passed.
- Preserved the 30-day lossless-claw/session retention configuration and daily cleanup; session-memory note writes remain disabled and durable-memory rules prohibit client-identifying data.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-11 (Session — Zoom routing visuals and LegalServer governance updates)
====================================================

ZOOM ROUTING MATERIALS
- Created, refined, and verified current Advocate queue-routing and single-Advocate-queue visuals in HTML and presentation-ready 3200×1800 JPG formats, then uploaded the four approved files to the Matt&Rocky SharePoint training folder.

LEGALSERVER FABRIC AND GOVERNANCE
- Added the approved LegalServer client-data and channel-governance rules to AGENTS.md, preserving minimum-necessary disclosure and durable-memory restrictions.
- Implemented and reloaded the governed Fabric transfer tools and referral-status support; the post-reload 17-tool smoke tests passed, with transfer/referral freshness and status-group guidance recorded in the standing rules.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-12 (Session — LegalServer Fabric v0.6.0 and RTC queue analysis)
====================================================

LEGALSERVER FABRIC
- Implemented and reloaded the approved v0.6.0 Fabric changes for transfer/referral status support; the required post-reload smoke test passed all 17 tools.
- Added and verified the standing reload governance rule and updated Case transfers guidance covering freshness, referral status groups, and unmapped agencies.
- Confirmed the exposed LegalServer connector remains read-only; no write-capable API operation was configured or used.
- Drafted a portability plan for packaging the MCP and its usage rules for a future AI instance, with privacy controls and reload gates preserved.

RTC OPERATIONS
- Completed a Jan. 1–Nov. 12 queue-level RTC review using supported monthly periods after Zoom’s one-month report limit was encountered.
- Found a material abandonment-rate disparity concentrated in the Operator queue; the review completed without missing periods and distinguished pre-answer abandonment from post-answer handling.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-13 (Session — LegalServer Fabric v0.7.1, time reporting, and callback app fix)
====================================================

LEGALSERVER FABRIC AND GOVERNANCE
- Applied and reloaded the approved LegalServer Fabric v0.7.1 source changes, including the clarified time-activity category and transfer-date filtering; the full post-reload smoke test passed all 19 tools.
- Updated AGENTS.md staff-time and LegalServer data-gap guidance, while preserving the read-only connector and privacy controls.
- Completed read-only staff-time aggregates and a workbook reconciliation; future-dated entries remained excluded and no client-identifying data was retained.

OLI CALLBACK APP
- Restored clickable callback case-number links in the production app, verified the production deployment, and resolved the report-authentication configuration issue through the approved protected/manual configuration path.
- The separate live-lookup credential path still requires verification before case IDs can render as links; no client or case data was added to durable notes.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-16 (Session — protected report credential recovery and reporting retries)
====================================================

REPORTING OPERATIONS
- Recovered the protected live report credentials after the RTC and YULAA workflows encountered authorization failures; credential values were not exposed.
- Retried the RTC weekly run for November 9–15. Zoom retrieval completed with 39,271 calls, but the LegalServer demographics endpoint continued returning HTTP 502; no PDFs or Microsoft 365 draft were created, and temporary files were cleaned up.
- Retried the read-only YULAA extraction and the demographics endpoint separately; the same upstream 502 persisted before processing, so no Judicial, SharePoint, email, LegalServer, or Monday.com write occurred.

CAPABILITY STATUS
- Confirmed the protected credential path is distinct from the LegalServer Fabric MCP credentials and kept all sensitive values out of logs and this README.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-17 (Session — RTC reliability, report verification, and Fabric updates)
====================================================

REPORTING OPERATIONS
- Verified the protected LegalServer report test with the updated date window after an initial authorization failure; the retest returned valid XML and parsed successfully without exposing report contents or credentials.
- Completed the November 9–15 RTC weekly workflow after adding bounded transport/proxy retries with backoff and keeping execution in the live Gateway context; the verified run produced the four approved PDFs, uploaded them to SharePoint, created an unsent Microsoft 365 draft, and cleaned up temporary files.
- The YULAA retry remained unsuccessful because Judicial requests produced widespread upstream errors; no final output or downstream write was produced.

LEGALSERVER FABRIC AND GOVERNANCE
- Applied and verified the approved Fabric v0.8.0 and v1.10 changes, including rejected-applicant handling and household/finance filter corrections; builds, bounded validation, and the full 24-tool post-reload smoke test passed.
- Completed governed aggregate checks with freshness metadata and preserved the private-channel guard for client-level details.
- Committed the RTC retry hardening as `b53f294`; no credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-18 (Session — LegalServer Fabric v1.11 review and reload)
====================================================

LEGALSERVER FABRIC AND GOVERNANCE
- Applied and reviewed the approved v1.11 Fabric changes, adding the required aggregate and private single-case capabilities; the build passed and the bounded nine-call validation completed successfully.
- Corrected grouped living-situation results, measured RTC/housing audit durations, and replaced both TypeScript suppression directives with explicit typing.
- Reloaded the governed connector as version 0.9.0; the managed probe advertised 28 tools and the full post-reload smoke test passed all 28 tools.
- Added the approved RTC and housing guidance to AGENTS.md while preserving privacy controls and read-only operation; no credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-19 (Session — LegalServer Fabric v1.11 verification and reporting retries)
====================================================

LEGALSERVER FABRIC AND REPORTING OPERATIONS
- Completed the approved LegalServer Fabric v1.11 review/reload work: corrected grouped living-situation output, added measured audit durations, removed TypeScript suppression directives, and verified the managed 28-tool smoke test.
- Added the approved RTC and housing guidance to AGENTS.md while preserving privacy and read-only controls.
- Retried RTC and YULAA reporting workflows; RTC data retrieval completed, but the LegalServer demographics endpoint continued returning HTTP 502 and YULAA remained unsuccessful because of widespread Judicial upstream errors. No downstream client-data or outbound-message writes were produced.
- Preserved protected credentials and excluded credentials, tokens, client data, and message contents from this README.

====================================================
2026-11-20 (Session — LegalServer Fabric governance and time-off capability)
====================================================

LEGALSERVER FABRIC AND GOVERNANCE
- Applied and verified the approved Fabric v1.12 rule updates, including RTC funding-code handling; the build, reload, and full 28-tool smoke test passed.
- Applied the approved v1.14 documentation refresh-time changes to AGENTS.md, preserving a pre-change backup and verifying the requested wording.
- Added and verified governed staff time-off tools and guidance; the live connector reload advertised 32 tools, included CALENDAR_INFO freshness, and passed the full 32-tool smoke test.

CAPABILITY STATUS
- Existing LegalServer Fabric, staff-calendar, and privacy-governance capabilities were improved and verified; no credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-21 (Session — LegalServer Fabric v1.15 verification and v1.16 draft)
====================================================

LEGALSERVER FABRIC AND GOVERNANCE
- Implemented, built, locally tested, reloaded, and smoke-tested the approved Fabric v1.15 work; the full post-reload smoke test passed all 32 tools, with freshness output including CALENDAR_INFO.
- Prepared the requested v1.16 AGENTS.md documentation change as a separate, unapproved draft and unified diff; the live AGENTS.md and Fabric code were left unchanged.
- Preserved privacy controls and excluded credentials, tokens, client data, and message contents from this README.

====================================================
2026-11-23 (Session — LegalServer Fabric v1.18 and reporting recovery)
====================================================

LEGALSERVER FABRIC AND GOVERNANCE
- Implemented the approved Fabric v1.18 capability set: inactive-case and case-note activity tools, bringing the governed connector to 35 tools.
- Applied the approved case-note fallback fix, rebuilt and typechecked the source, reloaded the managed connector, and passed the full 35/35 smoke test with 19 freshness rows including CASE_NOTES.
- Added the approved Case notes and activity guidance to AGENTS.md while preserving read-only, minimum-necessary, and durable-memory privacy controls.

REPORTING OPERATIONS
- Recovered and completed the RTC weekly report rerun for Nov. 16–22: 46,837 records fetched, four PDFs generated and uploaded, an unsent Microsoft 365 draft created, and temporary files cleaned up.
- The YULAA weekly extraction again stopped at the LegalServer report fetch with HTTP 401; no downstream writes were made.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-24 (Session — LegalServer Fabric v1.19–v1.21 and Teams setup)
====================================================

LEGALSERVER FABRIC AND GOVERNANCE
- Implemented, reloaded, and fully smoke-tested the approved Fabric v1.19, v1.20, and v1.21 changes; the governed connector reached 42 tools with freshness coverage including adverse-party and case-alert data.
- Added the approved adverse-party, freshness-label, and case-alert guidance to AGENTS.md while preserving read-only, minimum-necessary, and durable-memory privacy controls.
- Completed governed alert lookups and verified the available alert categories and metadata; Fabric does not expose alert text.

MICROSOFT TEAMS
- Configured and verified the Teams channel setup, installed the channel plugin, refreshed the Gateway, and prepared the organization app package for Matt’s restricted personal installation; response testing remains dependent on the final Teams-side setup.
- Confirmed the Gateway remained healthy after the Node.js security upgrade.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-25 (Session — OpenClaw maintenance and Teams delivery troubleshooting)
====================================================

OPENCLAW MAINTENANCE
- Reviewed the safe update path after Matt asked about preserving configuration; the Gateway remained healthy, no destructive update was run, and recovery backups/configuration protections were retained.
- Upgraded Node.js to 24.22.3, resolving the prior security-level warning.

MICROSOFT TEAMS
- Corrected and verified separate Teams app packages with the configured Bot ID and incremented versions, preserving the originals.
- Diagnosed and corrected the OpenClaw Teams App ID/client-credential alignment, securely refreshed the protected credential, restarted the Gateway, and verified the Teams plugin/channel as connected and working.
- Verified the public tunnel and authenticated /api/messages route; pairing was approved and inbound Teams activities reached Rocky. Outbound replies remained blocked by a Teams service/conversation URL issue, with Azure Bot/Direct Line delivery still requiring follow-up.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-26 (Session — Teams integration verification and Gateway diagnostics)
====================================================

MICROSOFT TEAMS
- Verified the Teams channel/plugin is installed, enabled, connected, and working; preserved the existing pairing and group allowlist policies.
- Created and verified the current organization app package and confirmed the Cloudflare tunnel routes the public messaging endpoint to the local Gateway.
- Confirmed inbound Teams messages reach Rocky, but outbound replies remain blocked by the Teams/OpenClaw consumer lifecycle and conversation service-URL failure; no automatic replay was used to avoid duplicate delivery.

GATEWAY DIAGNOSTICS
- Confirmed the Gateway listener remained healthy; attributed elevated CPU and latency to transient schema-inspection workers, large Git diff reads, and slow session-context database snapshots.
- No configuration writes, service restarts, process termination, or data deletion were performed during the diagnosis.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-27 (Session — Teams delivery diagnosis and media finishing)
====================================================

MICROSOFT TEAMS
- Verified the Azure Bot, tenant, endpoint, tunnel, Gateway, and Teams channel boundaries; public requests reached OpenClaw and invalid authentication was rejected as expected.
- Identified the remaining delivery issue as the Teams DM pairing policy rather than the tunnel or Gateway; Matt approved the pairing request, the sender was allowlisted, and normal inbound Teams replies were verified.
- Documented a safe, temporary boundary-by-boundary logging and single-message correlation procedure for any remaining Teams delivery investigation.

MEDIA WORKFLOW
- Corrected and verified the birthday montage ending by extending the final source segment while retaining prior corrections and the outro; the resulting MP4 decoded successfully.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-28 (Session — Teams repair/rollback and media finishing)
====================================================

MICROSOFT TEAMS AND OPENCLAW
- Investigated the Teams outbound-delivery failure and added a narrowly scoped service-URL fallback plus automatic visible-reply handling; the configuration and plugin changes were validated during the repair.
- After the mention-gating change caused an ingress regression, compared the known-good state, rolled back the Teams-specific overrides and fallback code, restarted the Gateway, and verified the restored runtime state and registered messaging endpoint.
- Preserved credentials, tokens, client data, and message contents outside this README.

MEDIA WORKFLOW
- Rebuilt and verified the birthday montage from the corrected local media set, excluding deleted HEIC files and an exact duplicate video, retaining the animated closing slide, and rebuilding the audio/video paths independently.
- Corrected a source-video audio bleed by isolating the affected clip and matching its audio duration to the video; the final MP4 passed a full decode verification.

====================================================
2026-11-29 (Session — Teams app package refresh)
====================================================

MICROSOFT TEAMS
- Re-versioned the Rocky Teams organization app package to 2.3 with the supplied custom color icon, retained the required outline icon, and preserved personal scope and file support.
- Verified the manifest schema, package contents, icon dimensions, and ZIP integrity; the Azure messaging endpoint remains configured outside the manifest and unchanged.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-11-30 (Session — Teams streaming fix and LegalServer access cleanup)
====================================================

MICROSOFT TEAMS AND OPENCLAW
- Patched the Teams-only streaming reply path to reuse one activity, preserve Markdown formatting, and prevent duplicate fallback messages; syntax validation, Gateway restart, and live Teams verification passed with one complete correctly formatted reply bubble.
- Discord behavior was intentionally unchanged.

LEGALSERVER ACCESS GOVERNANCE
- Removed retired LegalServer API/MCP references and artifacts from Grace and Dexter, verified Lucy has no MCP servers or LegalServer references, and preserved Rocky’s governed legalserver-fabric connection.
- Installed and verified the approved Lucy maintenance SSH key for future read-only maintenance.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-01 (Session — Adrian LIVE migration and shared LegalServer Fabric work)
====================================================

ADRIAN ISOLATED RUNTIME
- Completed the approved selective workspace and environment migration into Adrian’s LIVE isolated service, retained rollback material, restarted the service successfully, and verified Teams delivery; credentials and runtime-sensitive state were excluded from the migration notes.
- Reverted Adrian’s /checkpoint behavior to the memory-handoff-only workflow requested by Matt; Rocky’s separate checkpoint behavior was left unchanged.

LEGALSERVER FABRIC
- Built Rocky’s current governed Fabric release and completed its bounded 42-tool smoke test; added versioned shared-deployment materials for Rocky and Adrian without copying credentials or changing unrelated runtimes.
- Verified Adrian’s live runtime exposes the governed 42-tool Fabric surface and freshness check; protected service-side configuration remained unchanged where the runtime permissions/control path was unavailable.

REPORTING
- Completed and verified the November SLS and RTC funnel reports, including local artifacts, SharePoint uploads, and an unsent Outlook draft.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-02 (Session — Adrian LIVE migration and Teams allowlist diagnosis)
====================================================

ADRIAN ISOLATED RUNTIME
- Staged the approved SharePoint MCP migration into Adrian’s LIVE isolated runtime, including the wrapper, registration, and protected service-owned credential path; no secret values were read or logged.
- Migrated the Monday daily call-summary scripts to Adrian-owned paths and environment files, retained rollback copies, and passed Python syntax validation.
- Installed protected credential files for GitHub, Vercel, and AssetPanda without exposing them as MCPs; the legacy workspace was not bulk-copied because of sensitive data and Rocky-specific paths.

MICROSOFT TEAMS
- Diagnosed Adrian’s Teams delivery allowlist issue: inbound delivery and the webhook were working, while the active service configuration—not the inactive home configuration—still had pairing policy with no matching sender.
- Prepared the explicit active-config change and verification steps; no model-provider change was made. SharePoint handshake proof and final allowlist verification remain follow-up items.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-03 (Session — Teams diagnostics and LegalServer Fabric v1.23)
====================================================

MICROSOFT TEAMS AND OPENCLAW
- Investigated Teams responsiveness and the Ally SQLite worker queue; a Gateway restart cleared the observed queue-capacity errors, and Teams plus Adrian were verified running afterward.
- Recorded the remaining Discord configured-channel access warnings and prior non-remediated Gateway/plugin warnings; no unrelated remediation was applied.

LEGALSERVER FABRIC AND GOVERNANCE
- Deployed the approved LegalServer Fabric v1.23 as shared release v0.16.0, saved the approved AGENTS.md copy with rollback material, and verified the full 42-tool smoke test.
- Updated the main Gateway policy with the verified WebChat requester identity for approved maintenance and confirmed the Fabric/Benefits reporting behavior.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-04 (Session — LS2LF/LFNET compatibility and security review)
====================================================

LS2LF / LFNET PILOT
- Completed a host and application inventory for the existing LS2LF importer, confirming its Windows/.NET Framework runtime, scheduled-task operation, and current LFNET version.
- Identified excessive local-user FullControl permissions on the importer and import directories as an application-integrity risk; recommended restricting access before further rollout.
- Designed a side-by-side LFNET 1.6 pilot that leaves the existing LFNET 1.3 installation and importer unchanged, with a separate worker process, service account, restricted permissions, read-only validation first, and no mixed-version process loading.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-05 (Session — LS2LF read-only probe preparation)
====================================================

LS2LF / LFNET PILOT
- Created an isolated, C010-restricted, read-only LS2LF probe scaffold with `-LS` case mapping, Windows build/package scripts, and safety documentation; the production installation remains out of scope.
- Retrieved and validated the approved LFNET 1.6.0.0 assembly, documentation, and relevant examples into the isolated repository; vendor reference binaries were retained as non-executable reference material.
- Confirmed the project API calls against vendor examples and prepared a source package; final .NET Framework compilation and test ZIP remain pending on Windows because this host lacks MSBuild.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-06 (Session — LS2LF/LFNET proof-of-concept and document retrieval)
====================================================

LS2LF / LFNET PILOT
- Built and packaged the isolated LFNET 1.6 read-only probe, verified its expected package contents, and completed the controlled C010 test without modifying the production LS2LF installation.
- Completed the controlled LFNET write-path proof of concept using the isolated copy-test workflow; the destination document was verified and the test scope remained separated from production.
- Added the LegalServer document-retrieval worker using API v2 search/detail endpoints and documented download URLs, with relative-URL handling and an explicit alternate-host allowlist.
- Staged 7 of 10 retrieved documents safely; three duplicate `files.zip` names were refused rather than overwritten. Collision-safe suffixing remains the next implementation step before rerunning into an existing staging directory.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-07 (Session — routing, reporting, and webhook diagnostics)
====================================================

OPENCLAW AND MICROSOFT TEAMS
- Corrected and hot-reloaded Teams routing so Matt/Rocky traffic reaches main while Adrian traffic reaches Ally; verified the change without a Gateway restart.
- Confirmed the Dexter Azure application identity and documented the supported protected-credential authentication path; no secret value was exposed.

REPORTING AND LEGALSERVER
- Stored the LegalServer bearer credential in the protected Secret Store and successfully tested it against the RTC saved report.
- Completed and verified the RTC weekly package for Nov 30–Dec 6 and monthly package for Nov 1–30, including four uploaded PDFs and an unsent Outlook draft for each package.

PDC REOPEN HOOK
- Verified the deployed webhook endpoint and shared secret path; a controlled reopen reached the app and LegalServer Matter API, but Notes API requests returned HTTP 401. The remaining action is to grant or replace the production credential with Notes API permissions before retesting.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-08 (Session — Dexter Teams and LegalServer Fabric activation)
====================================================

DEXTER ISOLATED RUNTIME
- Corrected Dexter’s active service configuration by removing the stale retired LegalServer connector and registering the Dexter-owned governed LegalServer Fabric MCP; hot reload succeeded and the service remained active.
- Verified Dexter’s protected Microsoft/Key Vault authentication path, Fabric initialization, discovery of the governed tool surface, Teams delivery, and Matt’s confirmation that the runtime is working well.
- Aligned Dexter’s Teams delivery settings with Rocky and Adrian for consistent typing, visible replies, reactions, and typing indicators; existing allowlists and credentials were preserved.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-09 (Session — Grace Teams and LegalServer Fabric activation)
====================================================

GRACE ISOLATED RUNTIME
- Enabled and validated Grace’s official Microsoft Teams integration, corrected the Teams app package identity, and verified Teams delivery.
- Synchronized Grace’s workspace policy with the main workspace, including concise Teams response-formatting guidance.

LEGALSERVER FABRIC
- Activated Grace’s governed read-only LegalServer Fabric connection using the shared release and Grace-owned protected runtime configuration; legacy connector references were removed from active surfaces.
- Completed the bounded 42-tool Fabric smoke test, including the freshness check, before and after the Teams-formatting restart; both passed 42/42.
- Documented the shared publish and Grace sync workflow, preserving rollback material and excluding secrets and client data.

REPORTING
- Answered a calendar-year 2025 aggregate outreach-events question from governed LegalServer data with the required Eastern freshness time; no client-level data was used.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-12 (Session — Teams governance draft and Adrian diagnostics)
====================================================

TEAMS CLIENT-DATA GOVERNANCE
- Reviewed the v1.24 request against the live Teams and LegalServer Fabric configuration; confirmed the current policy text was Matt-only and that no executable sender-authorization allowlist was enforcing client-data release.
- Created and revised the separate `AGENTS.v1.24-draft.md` policy copy, including authorized-person scope and Teams-only private-channel wording; the live `AGENTS.md`, gateway, MCP, and code remained unchanged pending approval.
- Confirmed the gateway supports peer/account bindings in principle, but the active Teams configuration still needs an explicit personal-chat and sender allowlist to enforce the requested scope.

ADRIAN TEAMS DIAGNOSTICS
- Corrected the initial shared-runtime assumption: Adrian has a separate healthy gateway and reachable tunnel, with the Teams plugin loading successfully.
- Isolated the remaining response failure to Adrian’s unavailable OpenAI OAuth provider/plugin profile; no configuration changes were made. Discord permission warnings were unrelated.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-13 (Session — Teams policy draft completion)
====================================================

TEAMS CLIENT-DATA GOVERNANCE
- Corrected the separate `AGENTS.v1.24-draft.md` copy per Matt’s requested Teams client-data scope and group/private-channel wording; generated and attached the complete unified diff.
- Verified the live `AGENTS.md` remained unchanged and no gateway, MCP, or code configuration was modified.
- Reported the exact Teams DM allowlist settings needed to restrict direct messages to Matt; no settings were changed.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-14 (Session — policy, reporting, hotline documentation, and runtime diagnostics)
====================================================

TEAMS CLIENT-DATA GOVERNANCE
- Revised the separate `AGENTS.v1.24-draft.md` policy copy to define client-data scope, authorized-person access, and verified private Teams one-to-one requirements; the live policy and gateway configuration remained unchanged pending approval.
- Reported the required Teams DM allowlist settings without exposing identifiers or changing the gateway.

RTC WEEKLY REPORTS
- Repaired and re-enabled the Monday RTC weekly-report automation after isolating stale local credential use from the refreshed protected Gateway credential path.
- Verified the Dec 7–13 report package: seven daily windows, 35,887 Zoom records, 633 external inbound calls, 224 eligible and 63 non-eligible calls, four SharePoint PDFs, and an unsent Outlook draft; temporary cleanup completed and no email was sent.

HOTLINE DOCUMENTATION
- Generated and verified the flow-ordered SLS Main Hotline PDF, pairing audio transcripts with the language, ZIP, Main Menu, Housing, Family, and Employment prompt sections and documenting confirmed versus unverified keypad mappings.

ADRIAN AND GITHUB DIAGNOSTICS
- Confirmed Adrian’s separate gateway, Teams plugin, and public tunnel were healthy; isolated the remaining response issue to an unavailable OpenAI OAuth provider/plugin profile without changing configuration.
- Verified protected GitHub deploy-key access for the SLS Zoom Dashboard repository and stored only non-secret environment pointers; private key material remained protected.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-15 (Session — reporting, dashboard deployment, governance, and runtime operations)
====================================================

LEGALSERVER REPORTING
- Answered Matt's read-only time-off comparison using governed LegalServer Fabric calendar data and reported the Eastern freshness time; no client-identifying data was used.
- Completed and verified additional authorized LegalServer case-field update batches through the governed workflow, recording aggregate results only and leaving no pending batch.

SLS ZOOM DASHBOARD
- Updated EmergencyCode authorization to use the supplied organizational email allowlist with case-insensitive matching, and confirmed staging and production deployments.
- Fixed hotline closure authorization for alternate Entra email claims; pushed the verified change and confirmed staging success. The remaining production active-engagements issue was documented as a webhook/backfill diagnostic, with no production deployment initiated.

OPENCLAW OPERATIONS
- Selectively disabled Rocky and Adrian Discord communication while preserving Grace's separate Discord service and leaving Teams enabled; verified the resulting account and service state.
- Preserved protected credentials and excluded client data, tokens, and message contents from this README.

====================================================
2026-12-16 (Session — Adrian Teams troubleshooting and Lucy upgrade)
====================================================

ADRIAN TEAMS DIAGNOSTICS
- Confirmed Adrian's separate OpenClaw instance, model path, Cloudflare webhook reachability, and Teams app package structure; the remaining personal-DM issue was isolated to the live Teams sender allowlist rather than the model or webhook.
- Identified the required allowlist correction for Matt's Teams sender while preserving the existing entry; Matt reported the change working, with live post-change verification still pending.

LUCY OPENCLAW OPERATIONS
- Verified Lucy's sudoers protection and systemd service, then upgraded the isolated Lucy OpenClaw installation from 2026.9.8 to 2026.12.12 after the built-in updater's ownership preflight failed.
- Documented the controlled direct npm fallback and verification steps for future Lucy upgrades; the host npm installation was left unchanged.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-17 (Session — Lucy Teams/Microsoft 365 operations and report authentication)
====================================================

LUCY TEAMS AND MICROSOFT 365 OPERATIONS
- Corrected Lucy's Teams webhook, app package, and default-model configuration in the service's actual state root; verified the public route rejects unsigned probes as expected.
- Verified Lucy's scoped Microsoft 365 permissions and mailbox access policy. SharePoint app-only access to the target site remains blocked pending a site-specific `Sites.Selected` grant through an authorized administrator connection; no scope broadening was performed.
- Documented the dedicated Lucy gateway/tunnel configuration and safe resume steps without changing unrelated tunnel routes.

RTC AND YULAA REPORTING
- Completed and verified the Nov. 30–Dec. 6 RTC report package, SharePoint uploads, and unsent Outlook draft.
- A subsequent LegalServer Reports API authentication failure returned HTTP 401 in both the RTC and YULAA runners. No extraction, SharePoint update, email delivery, or LegalServer write was treated as completed; credentials/configuration must be verified before retrying.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-19 (Session — Ally provider operations)
====================================================

ALLY OPENAI PROVIDER OPERATIONS
- The Ally runtime repeatedly reported that its configured OpenAI OAuth provider was unavailable during token refresh, so no live provider catalog was returned; re-authentication or provider/plugin diagnostics remain required before relying on that model path.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-20 (Session — Ally provider operations)
====================================================

ALLY OPENAI PROVIDER OPERATIONS
- The Ally runtime continued to report that its configured OpenAI OAuth provider was unavailable during token refresh, preventing a live provider catalog from being returned; provider/plugin diagnostics or re-authentication remain required before relying on that model path.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-21 (Session — Teams authentication and Lucy memory operations)
====================================================

ROCKY TEAMS AUTHENTICATION
- Repaired Rocky's Microsoft Teams Azure authentication using the corrected app configuration and replacement secret-store value; `channels status --probe` verified the default Teams channel enabled, configured, running, and connected.

LUCY MEMORY AND ISOLATION
- Set up Lucy's isolated memory workspace with Lossless Claw and QMD keyword collections, while preserving separate runtime, credentials, and Microsoft 365/Zoom/LegalServer configuration.
- Documented that QMD vector support remains unverified because native install scripts were restricted, and that retention/deletion policy remains a separate pending decision.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-22 (Session — Monday alerts, LegalServer Fabric, and operational verification)
====================================================

MONDAY ALERTS
- Deployed and verified the dexter-monday-alerts production app and Zoom chatbot installation webhook.
- Fixed Upstash Redis compatibility in the webhook and checker, including correct handling of the Upstash result field; installation storage was confirmed.
- Configured the weekday 2:00 PM Eastern checker against the Monday board and Done status. A manual production check remains blocked by protected cron-secret access; no live alert was sent during the attempted check.

LEGALSERVER FABRIC
- Published and verified Fabric v0.18.0 across Rocky, Adrian, Dexter, Grace, and Lucy: 43 governed tools, including list_case_numbers, from the shared release.
- Corrected Adrian wrapper ownership and connected Lucy to the shared release while preserving Lucy-owned credentials and rollback material.
- Added fixed runtime-path documentation and repaired the AGENTS verifier; synchronized the approved policy file across all five runtimes with preserved ownership/modes and verified sudoers checks.

DOCUMENTS AND REPORTING
- Created and verified an editable Word reconstruction of the supplied evaluation PDF and updated only Lucy Teams app icon assets in a separate package.
- Corrected the YULAA review URL's blank filter and verified its sanitization, but subsequent authenticated and unauthenticated requests remained HTTP 401; no extraction or downstream update occurred.
- Completed read-only Good Story reporting with category/date semantics and freshness guidance. A public CT Judicial lookup remained unavailable due to HTTP 504 and a local browser dependency issue.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-23 (Session — Discord shutdown, Monday alerts, and LegalServer guide)
====================================================

OPENCLAW OPERATIONS
- Disabled Discord across the Rocky, Adrian, Lucy, Dexter, and Grace profiles; validated the configurations and confirmed Teams remained enabled and connected.

MONDAY ALERTS
- Completed and verified the Dexter Monday.com alerts integration: webhook subscriptions, challenge verification, QStash scheduling, item revalidation, and safe completion/reschedule skips.
- A controlled production test produced both the 24-hour and due-date Zoom Team Chat alerts; local tests passed 3/3, production health returned HTTP 200, and unauthorized webhook requests returned HTTP 401.

LEGALSERVER QUESTION GUIDE
- Updated and verified the permanent `slsdataquestions` Vercel site with the Good Stories documentation panel; the site remained READY and served HTTP 200.
- Deleted the unused `legalserver-question-guide` Vercel project at Matt's request; the permanent project was preserved.

REPORTING AND AUTOMATION
- The Monday-alert live manual path and the maintained YULAA runner still require protected authentication; no unauthorized bypass, LegalServer extraction, downstream delivery, or live alert was treated as completed.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-24 (Session — CT Judicial OCR verification and filing/calendar reporting)
====================================================

CT JUDICIAL / AMIR REPORTING
- Completed local PaddleOCR verification for the remaining review PDFs in the combined 320-case filing project, adding 173 OCR-confirmed matching documents across 128 dockets and producing a revised workbook with 1,066 total matched filings.
- Documented 11 large scans requiring lower-confidence fallback review; no additional matches were added from that fallback pass.
- Cross-referenced all 244 distinct filing dates against the governed LegalServer calendar using exact-date lookups, then created and verified separate broad and staff-filtered Excel workbooks. The broad workbook contains 10,001 filing/calendar rows; the staff-filtered workbook contains 525 filing/calendar matches.
- Began a separate summons/defendant extraction workbook for the combined case set, expanding the document-type scope to include Connecticut small-claims writs and adding review handling for missing or unreadable source documents.
- Uploaded the verified workbooks to the approved SharePoint CT Judicial/Amir folder; no email or public posting was made.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-25 (Session — CT Judicial summons and LegalServer cross-reference work)
====================================================

CT JUDICIAL / SHAREPOINT WORKBOOKS
- Rechecked the summons/defendant address workbook against source documents, corrected only document-supported discrepancies, and verified the updated original workbook in the approved SharePoint folder.
- Created and uploaded a separate LegalServer name-match cross-reference workbook for review. The results are potential name matches only because the governed connector does not expose client addresses or support address filtering; no address-confirmed matches were claimed.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-28 (Session — transcript delivery and reporting blockers)
====================================================

DOCUMENT DELIVERY
- Created and verified a searchable five-page PDF transcript of a public-record research project, then uploaded it to the approved SharePoint project folder and verified the resulting item. No email was sent and no source workbook or remote existing file was modified.

REPORTING AND AUTOMATION
- The read-only YULAA Judicial workflow was blocked by HTTP 401 from the scoped LegalServer report; no extraction or downstream update occurred.
- The weekly RTC pipeline completed its daily collection and PDF generation but stopped at SharePoint upload on an existing-file conflict; the email draft was not created.
- Nightly README automation had repeated failures before this successful run; no credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-29 (Session — automation recovery and blocker follow-up)
====================================================

REPORTING AND AUTOMATION
- Recovered the prior Nightly README Update and confirmed its December 28 README commit was pushed successfully.
- RTC weekly reporting remained blocked at SharePoint by an existing-file conflict, and the read-only YULAA Judicial workflow remained blocked by LegalServer authorization; no retries or external writes were performed.
- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-30 (Session — operational follow-up)
====================================================

REPORTING AND AUTOMATION
- Confirmed the prior Nightly README Update recovery and push, while the RTC SharePoint existing-file conflict and read-only YULAA LegalServer authorization blocker remained outstanding; no retries or external writes were performed.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2026-12-31 (Session — operational monitoring blockers)
====================================================

REPORTING AND ALERTING
- The GHLA rejected-transfer monitoring runner executed its scheduled checks but the upstream request repeatedly returned HTTP 401; no alert was treated as sent or completed.
- The Monday daily call-summary sync also remained blocked when its dashboard endpoint returned HTTP 404; no summary update was treated as completed.

- No credentials, tokens, client data, or message contents were added to this README.

====================================================
2027-01-01 (Session — reporting completion and authentication blocker)
====================================================

REPORTING AND OPERATIONS
- Completed and uploaded the December 2026 Staff ISP report to the approved SharePoint folder; the verified output contained 1,835 rows and 192 unique IPs.
- The December 2026 RTC monthly data pull completed with no cap-splitting days observed, but report generation was blocked by an HTTP 401 from the LegalServer demographics helper; no draft email or report attachments were created.

- No credentials, tokens, client data, or message contents were added to this README.
