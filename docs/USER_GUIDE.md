# EduConnect Pro — Client User Manual

**Document:** Client User Manual  
**Product:** EduConnect Pro  
**Audience:** Company owners, super administrators, office administrators, counsellors and staff  
**Version:** 1.0 — 30 November 2026

> **Important:** This guide is based on the EduConnect Pro repository's current application structure and verified backend/frontend logic. Your company's enabled modules, role, permissions and deployed version determine what you can see. Labels and screen layouts may change between releases. Where a screen has not been verified visually, this guide describes the task and expected information rather than inventing button names.

## Contents

1. Welcome and getting started
2. Roles, access and navigation
3. First-time company setup
4. Team and permissions
5. CRM and lead management
6. Student records and applications
7. Student fees, schedules and payments
8. Colleges, clients and referral partners
9. Accounts, transactions and invoices
10. Offices and multi-office working
11. Attendance, leave and payroll-related workflows
12. Expense requests and approvals
13. Messages, notifications and activity
14. Reports and academic-year review
15. Daily operating checklists
16. Data quality, privacy and security
17. Troubleshooting and support
18. Glossary and release notes

---

## 1. Welcome and getting started

EduConnect Pro is an education consultancy operations platform. Depending on your subscription and configuration, it can bring together enquiries, student records, admission workflows, fee collection, office finance, team access and operational reporting.

### What you need before signing in

- Your company's EduConnect Pro web address.
- Your registered email address or username, as provided by your administrator.
- Your temporary or assigned password.
- The office and role assigned to your account, if applicable.
- A supported, up-to-date web browser and a stable internet connection.

### Sign in

1. Open the EduConnect Pro address supplied by your company.
2. Enter your registered login details.
3. Select **Sign in**.
4. If prompted, complete any configured security step.
5. Confirm that the company name and your account profile are correct.
6. If you cannot sign in, use the troubleshooting section or contact your company administrator. Do not share your password with support staff.

### Understand the application layout

- **Sidebar/navigation:** opens the modules available to your account.
- **Main workspace:** displays the selected page, lists, forms and records.
- **Notifications:** highlights messages or actions requiring attention, where enabled.
- **Profile/account menu:** contains account-related actions and preferences.
- **Search menu:** helps locate a navigation item where the sidebar search is available.

The sidebar is role- and module-aware. A missing menu item does not necessarily mean the feature is broken; it may be disabled for the company or hidden by your permissions.

## 2. Roles, access and navigation

The application defines four main company roles:

| Role | Typical responsibility | Data scope / access |
|---|---|---|
| Super Admin | Owns and oversees the company workspace | Broad company-wide administration and access |
| Office Admin | Runs an assigned office | Office-scoped records and permissions granted by the company |
| Staff | Handles assigned operational work | Assigned leads and permitted student/attendance tasks |
| User | Limited or linked account | Restricted to assigned pages and records |

Actual access is controlled by role checks, page permissions and enabled company modules. The Super Admin should confirm the exact access of each account after setup.

### Permission levels

- **Edit:** can create, update and, where supported, delete records.
- **View only:** can view records but cannot perform write actions.
- **No access:** the page is hidden or unavailable.

### Navigation tips

1. Use the sidebar to open a module.
2. If the sidebar includes **Search menu**, type part of the module name.
3. Use list filters and search controls available on that page.
4. Open a record to see its detail view and available actions.
5. Return to the list when you need to work on another record.

## 3. First-time company setup

The Super Admin should complete the initial setup before inviting the team.

### 3.1 Company identity and branding

1. Open **Settings** or the available company customization area.
2. Review the company/application name.
3. Add the company logo if the setting is available.
4. Review the brand colour and other branding fields.
5. Confirm the currency used by the company.
6. Save changes and verify the updated appearance.

The white-label configuration supports company-specific branding defaults, including app name, short name, company line, logo, brand colour, hero text, tagline, currency and background options. The exact editable fields depend on the deployed admin interface.

### 3.2 Academic year

1. Open the academic-year selector or configuration available in the application.
2. Select the year relevant to the admissions cycle.
3. Confirm that the selected year is correct before entering or reviewing records.
4. Use the year filter consistently when comparing admissions and financial activity.

Do not assume changing the filter edits a student's actual admission date; it is a reporting/list filter.

### 3.3 Offices

Companies may operate with one or more offices. The application supports office-aware access and office-scoped records.

1. Review the active offices available to the company.
2. Confirm office names and assignments with the team.
3. Assign each office administrator and staff member to the correct office.
4. If a new branch is needed and the company interface offers **Request Branch**, submit the branch name and a short note.
5. The company Super Admin can review branch requests. Platform-level approval may be required before a new branch becomes active.

Do not delete or rename historical office references without administrator guidance. Office identifiers are used to associate records with an office.

### 3.4 Enabled modules

The company configuration can enable or disable optional modules. Core areas such as Overview, Settings and Team/Permissions are treated as required modules in the current module catalogue.

Ask the Super Admin if you need a feature that is not visible.

## 4. Team and permissions

The Super Admin manages company users. Office Admins and Staff should not create duplicate accounts unless the company process specifically permits it.

### Add a team member

1. Open **Team / Users**.
2. Choose the available add-user action.
3. Enter the employee's name and email address.
4. Set or issue login credentials using the approved company process.
5. Select the correct role.
6. Assign the correct office when applicable.
7. Review page permissions.
8. Save the account.
9. Ask the employee to sign in and confirm that the correct menus are visible.

### Recommended access practice

- Give counsellors only the CRM, student and other operational access they need.
- Give finance staff only the financial pages required for their job.
- Use **View only** for staff who need to inspect records but should not edit them.
- Review access when an employee changes role or leaves the company.
- Never share a single login between multiple employees.

The permission page currently exposes page-level access for areas including Overview, Quick Entry, Transactions, Accounts, Clients/Staff, Students, Leads (CRM), Leave, Attendance & Payroll, Office Expenses and Settings. Additional module visibility is controlled separately.

## 5. CRM and lead management

The CRM is used to track prospective students from first enquiry through follow-up and admission milestones.

### 5.1 Add a lead manually

1. Open **CRM / Leads**.
2. Choose the add-lead action.
3. Enter the prospective student's name.
4. Add phone number and email, if available.
5. Enter the interested course and place.
6. Select the enquiry source.
7. Assign the lead to a staff member or office administrator, if appropriate.
8. Set the next follow-up date/time when known.
9. Add a short, factual note.
10. Save the lead and confirm it appears in the list.

Available lead sources in the current backend include Walk-in, Referral, Social, Website, CSV and Other.

### 5.2 Import leads in bulk

The CRM backend supports CSV bulk upload.

1. Prepare a CSV file using the fields/template accepted by the current import screen.
2. Check that names and contact numbers are in separate columns.
3. Remove duplicate or blank rows.
4. Open the CRM import/upload action.
5. Select the file and review the import result.
6. Correct rejected rows and retry only those records.

The precise CSV headers should be taken from the live import screen or supplied template; do not assume that any arbitrary spreadsheet layout will import correctly.

### 5.3 Update lead progress

The current lead status set includes:

- New
- Not connected
- Interested
- Follow-up
- Converted
- Application submitted
- Admission confirmed
- Fee paid
- Completed
- Not turned
- Lost

1. Open the lead.
2. Review the latest contact information and history.
3. Update the status to reflect what actually happened.
4. Add a status note or conversation note where available.
5. Set the next follow-up date/time if another contact is required.
6. Save the update.

Use **Lost** only when the enquiry is genuinely closed. Record a lost reason if the screen requests it.

### 5.4 Schedule and manage follow-ups

1. Open the relevant lead.
2. Add a follow-up date/time.
3. Add a brief note describing the next action.
4. Save the follow-up.
5. Review due and missed follow-ups during the day.
6. After contacting the student, update the outcome and schedule the next step if required.

The CRM supports scheduled follow-ups, reminders and a missed-leads view. Treat a missed follow-up as a task requiring review, not as proof that the student is no longer interested.

### 5.5 Convert a lead

When an enquiry is ready to become a student inquiry:

1. Open the lead.
2. Confirm the student's name and phone number.
3. Confirm the intended course and college, where known.
4. Use the lead conversion action.
5. Review the student details created by the conversion.
6. Continue the admission process in **Students**.

The conversion workflow can optionally collect city, course, college and campus-visit information. Depending on the selected option, it may send an application link.

### 5.6 Campus visits

Where the campus-visit workflow is enabled, record the institution, visit timing, travel mode and other requested logistics. Keep visit status current. Available visit statuses in the backend include Scheduled, Assigned, Picked up, Ongoing, Confused, Admission taken, Fees paid, Admission letter taken and Lost.

## 6. Student records and applications

The Students module is the central record for student enquiries and enrolled students.

### 6.1 Create or review a student

1. Open **Students**.
2. Choose the add-student action or open an existing record.
3. Enter the student's name.
4. Add course, college and reference information where known.
5. Confirm the student's status.
6. Add notes that will help the next staff member.
7. Assign the correct office where the field is available.
8. Save and verify the record.

The student status values defined in the current backend are **Inquiry**, **Enrolled**, **Cancelled** and **Completed**.

### 6.2 Public application form

EduConnect Pro includes a public student application endpoint that does not require the applicant to have an application login. The company shares the public application link with the prospective student.

The current application form collects these sections:

1. **Basic information:** full name, mobile number, email, date of birth, gender and other optional identity details.
2. **Course details:** interested course, preferred college, academic year and admission type.
3. **Communication:** parent/guardian contact details and address.
4. **Academic details:** 10th and 12th qualification information.
5. **Payment:** registration amount and payment date; additional payment details may be supported.
6. **Reference:** referral name and contact details.
7. **Declaration:** applicant must accept the declaration before submission.

The 12th Standard register number is required for public submission in the current backend.

### 6.3 Review a submitted application

1. Open **Students** and locate the new inquiry.
2. Open the student record.
3. Review the application details carefully.
4. Verify the applicant's phone, email and academic information.
5. Confirm the selected course and preferred college.
6. Check the registration payment information. A submitted amount may be marked as pending verification.
7. Correct errors using the available edit-application action.
8. Download the application PDF if required.
9. Decide whether the record is ready to be converted to Enrolled.

Public submissions are stored as student inquiries. The application data is retained with the student record. A registration amount supplied by the applicant is not, by itself, proof that funds have been received and verified.

### 6.4 Add an application from pasted text

The current frontend includes a paste-and-review workflow for student application details.

1. Open the student paste/import workflow, if visible.
2. Paste the available application text.
3. Review the fields that were auto-detected.
4. Correct every field that was mapped incorrectly.
5. Check the unmatched lines.
6. Select **Save as Inquiry** when the information is accurate.
7. Open the new student record and complete any missing details.

Auto-detection is a convenience, not a substitute for checking the original application.

### 6.5 Convert an inquiry to enrolled

1. Open the student's detail page.
2. Confirm the admission decision and supporting information.
3. Use the **Convert to Enrolled** action when authorized.
4. Review the course, college, status and enrollment information.
5. Confirm the conversion.

Do not mark a student as enrolled until the company has verified the admission outcome.

## 7. Student fees, schedules and payments

The student detail page brings together the fee plan, planned installments and actual payment receipts.

### 7.1 Configure a fee plan

1. Open the student's detail page.
2. Edit the student header or fee-plan area.
3. Select the installment mode: Semester or Yearly.
4. Enter the applicable year-wise amounts.
5. Enter scholarship details when applicable.
6. Select the package type: Admission/Tuition or Including Food & Accommodation.
7. Review all values and save.

Only enter a scholarship when it has been approved and documented by the company.

### 7.2 Create an installment schedule

1. Open the student's fee schedule area.
2. Add a schedule item.
3. Enter a clear label, such as **1st Payment**.
4. Enter the amount.
5. Add a due date, if known.
6. Add a short remark.
7. Save the schedule.

A schedule represents an expected payment. It is not a receipt.

### 7.3 Record a payment

1. Open the student record.
2. Choose the add-payment action.
3. Enter the payment date and amount.
4. Select the fee type.
5. Select where the money was received: College, KM, Sub-agent, Associate, Cash or Bank, as applicable.
6. Select the related person or internal account when required.
7. Link the payment to a schedule if appropriate.
8. Add remarks.
9. Review the details and save.

Available fee types include Application Fees, Registration Fees, Admission Fees, Tuition Fees, Uniform Fees, Other Fees and SC Adjusted. Legacy fee labels may also appear on older records.

Available payment modes include Cash, Bank Transfer, UPI, Cheque, Card and Other.

### 7.4 Adjustments and service-charge settlement

Some payments may include adjustments, such as service-charge adjustments or internal credits. These entries affect financial reconciliation.

- Use **SC Adjusted** only when the amount and responsible sub-agent/associate are verified.
- Use **Internal Credit** only when the correct company account is selected.
- Record the date, amount, mode and remarks accurately.
- Do not use an adjustment to hide a missing receipt or unexplained difference.

Ask the finance administrator if you are unsure which adjustment type applies.

### 7.5 Reconcile student fees

For each student, periodically compare:

- Agreed fee plan.
- Installments scheduled.
- Actual receipts recorded.
- Adjustments and credits.
- Outstanding balance shown by the application.

Investigate differences before confirming a student account as settled.

## 8. Colleges, clients and referral partners

### Colleges

The Colleges module is available to Super Admin users when enabled. Use it to maintain college records for admission operations. Confirm that the correct college is selected on the student record.

### Clients and staff directory

The Clients / Staff area maintains business contacts and staff-related records, subject to role access. Keep contact names, phone numbers, office and relationship details accurate.

### Referral partners and sub-agents

Where the relevant client types and ledger features are enabled:

1. Select the correct partner record.
2. Confirm whether the partner is a sub-agent, associate or another referral type.
3. Attribute the student or payment to the correct partner.
4. Verify any commission/service-charge details before settlement.
5. Use the ledger/reporting area to review outstanding amounts.

Do not create a new partner record if the same person or agency already exists.

## 9. Accounts, transactions and invoices

### 9.1 Accounts

The company can maintain cash or bank accounts for recording financial activity.

1. Open **Accounts**.
2. Review the existing account list.
3. Add an account only when authorized.
4. Use a clear account name and correct account type.
5. Confirm the opening balance with the finance administrator.
6. Save and verify the account.

### 9.2 Transactions

1. Open **Transactions** or **Quick Entry**, depending on your role and the task.
2. Choose income or expense.
3. Enter the amount and transaction date.
4. Select the account.
5. Select the appropriate category.
6. Enter a clear description.
7. Link a client where the screen provides that option.
8. Review and save.

The current setup seeds common income categories such as Sales, Services, Application Fees, Registration Fees, Admission Fees, Booking Amount and Tuition Fees. Common expense categories include Rent, Fuel, Food, Utilities, Salaries, Office Supplies, Marketing, Travel, Software and Other. Your company may customize categories.

### 9.3 Invoices

The Invoices module is available to Super Admin users when enabled.

1. Open **Invoices**.
2. Start a new invoice.
3. Select the appropriate client.
4. Enter the invoice details and amounts.
5. Check dates, descriptions and totals.
6. Save the invoice.
7. Follow your company's process for sharing and payment tracking.

Tax treatment, invoice numbering and statutory fields should be checked with the company's finance/tax administrator before issuing invoices.

## 10. Offices and multi-office working

EduConnect Pro supports company workspaces with office-aware access.

- Super Admins can monitor company-wide operations.
- Office Admins work within their assigned office scope.
- Staff lead visibility is restricted to leads assigned to them.
- Office assignment should be correct when a user is created or updated.
- Student and finance visibility can depend on the record's office and the permissions configured.

### Office operating procedure

1. Confirm the correct office is selected or assigned.
2. Enter new records using the company's office allocation rules.
3. Assign leads to counsellors in the correct office.
4. Review office-level follow-ups and expenses.
5. Escalate cross-office corrections to the Super Admin.

## 11. Attendance, leave and payroll-related workflows

### 11.1 Attendance

The Attendance module supports staff check-in and check-out.

1. Open **Attendance**.
2. Review today's attendance record.
3. Select **Check in** when starting work.
4. Select **Check out** when finishing work.
5. Confirm that the recorded time is correct.

The system prevents a second check-in when a check-in is already recorded for that day. Attendance status and payroll-related views may depend on the user's permission.

### 11.2 Leave

1. Open **Leave Management** or the available leave page.
2. Create a leave request.
3. Enter the start and end dates.
4. Add the reason and any required information.
5. Submit the request.
6. Review the request status.
7. The authorized approver reviews the request.

Do not assume that submitting a request means the leave has been approved.

### 11.3 Payroll-related information

Attendance & Payroll access is permission-controlled. Use only the payroll information and actions made available to your role. Confirm salary calculations and statutory treatment with the company's payroll administrator.

## 12. Expense requests and approvals

The current workflow allows Office Admins and permitted Users to submit expense or salary requests. Super Admins review and decide on requests.

### Submit a request

1. Open **Office Expenses / Expense Requests**.
2. Start a new request.
3. Select the request type where available.
4. Enter the amount.
5. Add a clear description.
6. Select the category and urgency where available.
7. Submit the request.
8. Review its status.

### Review and approve (Super Admin)

1. Open **Expense Requests**.
2. Filter or locate pending requests.
3. Check the requester and office.
4. Verify the amount, description and supporting information.
5. Select the correct account for the transaction.
6. Approve or reject the request.
7. Add a decision note where appropriate.

**Important:** Approving an expense request creates an expense transaction on the requester's books and debits the selected account. Verify the account and amount before approval. Only pending requests can be actioned.

## 13. Messages, notifications and activity

### Messages

Use **Messages** when enabled to communicate within the application. Check for unread messages and respond according to company procedures. Do not send passwords or unnecessary sensitive student information in messages.

### Notifications

The application can notify users about relevant events, including new public student applications, expense requests and attendance activity. Notification availability depends on the event, role and configuration.

### Activity Log

Use **Activity Log** where available to review recorded actions. It can help administrators understand changes and follow up on operational questions. An activity log is not a replacement for a formal financial audit.

## 14. Reports and academic-year review

Depending on enabled modules and role permissions, reporting areas include:

- Dashboard / Overview
- Office Overview
- Admission Revenue
- Sub-agent Ledger
- Service Charge Report
- Transactions and Accounts
- Activity Log
- Academic Year Filter

### Monthly review routine

1. Select the correct academic year.
2. Review new leads and conversion progress.
3. Review student inquiries, enrolled, cancelled and completed records.
4. Check application and admission milestones.
5. Reconcile student receipts and outstanding schedules.
6. Review office income and expenses.
7. Review partner/service-charge balances.
8. Investigate unusual or incomplete records.
9. Share approved reports with management.

A report is only as accurate as the underlying records. Resolve duplicates and missing data before using totals for business decisions.

## 15. Daily operating checklists

### Counsellor / Staff

- [ ] Sign in and confirm the correct account.
- [ ] Review new and assigned leads.
- [ ] Contact leads due for follow-up.
- [ ] Record the outcome of each conversation.
- [ ] Schedule the next follow-up when needed.
- [ ] Complete student application details.
- [ ] Update admission progress accurately.
- [ ] Check messages and notifications.
- [ ] Check in/out for attendance as required.

### Office Admin

- [ ] Review office leads and missed follow-ups.
- [ ] Check staff attendance.
- [ ] Review student applications and admission progress.
- [ ] Verify office-level payment entries.
- [ ] Submit expense requests with clear descriptions.
- [ ] Check messages and pending tasks.
- [ ] Escalate exceptions to the Super Admin.

### Super Admin

- [ ] Review company dashboard and office performance.
- [ ] Check new applications and important notifications.
- [ ] Review pending expense approvals.
- [ ] Monitor users, roles and permissions.
- [ ] Check student fee and transaction reconciliation.
- [ ] Review admission revenue and partner ledgers.
- [ ] Review activity and unresolved issues.
- [ ] Confirm that company data is backed up under the hosting provider's backup policy.

## 16. Data quality, privacy and security

Student records can contain personal, family, contact and academic information. Handle them carefully.

- Use individual accounts; never share passwords.
- Use strong, unique passwords and any configured passkey security.
- Give each user the minimum access required.
- Verify student identity and contact details before editing a record.
- Do not upload unrelated or unnecessary personal documents.
- Do not record a payment until it has been verified.
- Do not delete a student or financial record without authorization. Deleting a student can remove its schedules and payments.
- Use only approved company devices and networks.
- Report suspected account compromise or incorrect access immediately.
- Follow your organization's retention, consent and privacy policies.

## 17. Troubleshooting and support

| Issue | What to check |
|---|---|
| Cannot sign in | Confirm the correct URL, email and password; ask the administrator to verify the account |
| A menu is missing | Check role, page permission and enabled modules |
| Cannot edit a page | You may have View-only access; contact the administrator |
| Cannot see a lead | Check lead assignment and office scope |
| Lead follow-up was missed | Open the missed-leads view and update the next action |
| Public application not visible | Check the Students inquiry list and confirm the correct company/application link |
| Application details look incorrect | Review the original submission and correct the student record |
| Payment total looks wrong | Compare the fee plan, schedules, receipts and adjustments |
| Expense approval fails | Confirm it is pending and that the selected account belongs to the requester |
| Attendance already checked in | Review today's attendance record; do not create duplicate entries |
| Page does not load | Refresh once, check connectivity and contact support if the issue continues |

### When contacting support

Provide:
- Company name and office.
- Your account role (do not send your password).
- Module and page where the issue occurred.
- Student/lead reference only through an approved secure channel.
- Approximate date and time.
- A screenshot with personal information hidden where possible.
- The exact error message.

## 18. Glossary

| Term | Meaning |
|---|---|
| Lead | A prospective student enquiry |
| Follow-up | A scheduled next contact or action |
| Converted lead | A lead moved into a student inquiry workflow |
| Inquiry | A student record that has not yet been marked enrolled |
| Enrolled | A student whose admission has been confirmed by the company |
| Fee plan | The agreed student fee structure |
| Schedule | An expected installment or payment |
| Payment / receipt | A recorded amount received |
| Adjustment | A documented correction or allocation against a payment |
| Office Admin | A user responsible for an assigned office |
| Super Admin | The company-wide administrator |
| Module | A functional area that can be enabled or disabled |

---

## Appendix A — Verified application behaviour

This manual reflects the repository's current code structure, including:

- Company branding and module catalogue.
- Four company roles: Super Admin, Office Admin, User and Staff.
- Page permissions with Edit, View only and No access levels.
- Lead sources, lead stages, assignment, CSV import, scheduled follow-ups and missed-lead handling.
- Lead conversion and optional campus-visit details.
- Public application form with basic, course, communication, academic, payment, reference and declaration sections.
- Student statuses: Inquiry, Enrolled, Cancelled and Completed.
- Student fee plans, semester/yearly schedules, receipts, received-in routes and adjustments.
- Office-aware lead visibility and office requests.
- Attendance check-in/check-out.
- Expense request submission and Super Admin approval.
- Company modules including Overview, Quick Entry, Transactions, Accounts, Invoices, Clients, Students, CRM/Leads, Leave, Attendance & Payroll, Expense Approvals, Colleges, Admission Revenue, Sub-agent Ledger, Messages, Activity Log, Office Overview, Staff Directory, Academic Year Filter, Google Sheets Sync, Passkey Login, Mobile PIN Unlock, Service Charge Report, Product Tour and Onboarding Checklist.

**Feature availability note:** The presence of a module in the codebase does not guarantee that it is enabled in every customer workspace or exposed to every role. Some screens, integrations and exact button labels vary by deployment configuration.

## Appendix B — Document maintenance

Review this manual whenever a release changes navigation, roles, permissions, financial workflows, application fields or integrations. Replace illustrative screenshots with screenshots from the deployed customer version. Record the product release and manual revision together.

**End of manual — EduConnect Pro**
