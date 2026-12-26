---
name: real-estate-investment-management-playbook
description: >-
  Build a free Real Estate Investment Management module on Semantius. Use for
  requests to build a Real Estate Investment Management, real estate fund
  management, real estate private equity or property investment system, in any
  wording. Typical entities: Property, Market, Investor Commitment, Investment
  Vehicle, Investor, Distribution Payment, Investor Distribution, Investor
  Bank Account, Contact, Loan, Company, Acquisition Deal, Due Diligence Item,
  Property Budget, Property Budget Line, Income and Expense Category, Property
  Operating Result, Property Valuation, Investment Offering, Investor
  Interest, Investment Approval, Capital Call, Capital Contribution, Property
  Sale. Agent-first system of record: entities, relationships, roles,
  permissions, rules and business logic, from a data model driven by metadata.
---

# Real Estate Investment Management Playbook

Build a Real Estate Investment Management module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Property portfolio. Entities: Property, Market. Enums: Investment
  Strategy, Property Type.
- Investor commitments. Entities: Investor Commitment, Investment Vehicle,
  Investor. Enums: Vehicle Type.
- Investor distributions. Entities: Distribution Payment, Investor
  Distribution, Investor Bank Account, Investor Commitment. Enums:
  Distribution Type.
- Investor records. Entities: Investor, Contact. Enums: Investor Type.
- Property loans. Entities: Loan, Company. Enums: Loan Type.
- Acquisition pipeline. Entities: Acquisition Deal, Company, Contact,
  Market. Enums: Acquisition Deal Source, Acquisition Deal Stage, Investment
  Strategy, Pass Reason, Property Type.

**Common:**

- Due diligence tracking. Entities: Due Diligence Item, Acquisition Deal.
  Enums: Due Diligence Category.
- Property budgets. Entities: Property Budget, Property Budget Line, Income
  and Expense Category, Property Operating Result.
- Property operating results. Entities: Property Operating Result, Income
  and Expense Category.
- Property valuations. Entities: Property Valuation, Company. Enums:
  Valuation Method.
- Capital raising. Entities: Investment Offering, Investor Interest,
  Investor. Enums: Fundraising Stage.
- Investment committee approvals. Entities: Investment Approval, Acquisition
  Deal.
- Capital calls. Entities: Capital Call, Capital Contribution, Investor
  Commitment.
- Property sales. Entities: Property Sale, Company.

**Also available:**

- Investor document delivery. Entities: Investor Document, Investment
  Vehicle, Investor. Enums: Investor Document Type.
- Distribution waterfalls. Entities: Distribution Waterfall, Waterfall Tier,
  Distribution Payment, Investor Commitment, Investor Distribution.
- Investor subscriptions. Entities: Subscription Agreement, Investment
  Offering, Investor, Investor Commitment.
- Capital projects. Entities: Capital Project, Capital Project Cost,
  Company. Enums: Capital Project Type.
- Investor interactions. Entities: Investor Interaction, Contact, Investor.
  Enums: Interaction Type.
- Investor verification. Entities: Investor Verification, Investor. Enums:
  Verification Type.
- Underwriting scenarios. Entities: Underwriting Scenario, Acquisition Deal.

**Automations and requirements (not part of the build):**

What has to happen besides people entering records. An integration brings
data from another system or sends it there. An automation repeats, or
follows from a change in another record. A feature with either works without
it, with records entered by hand. A requirement is a tool that Semantius
does not have, and without it the feature does nothing. Set none of them up
during the build. Step 5 writes them down for the user.

- Investor distributions: integration, send the payments to the bank and
  bring back their status.
- Property loans: integration, bring in current loan balances from the
  lender or accounting system.
- Acquisition pipeline: automation, when a deal closes, create the
  investment from it.
- Property budgets: integration, bring in the approved budget from the
  accounting or property management system.
- Property operating results: integration, bring in monthly income,
  expenses and occupancy from the property management or accounting system.
- Capital calls: automation, when a capital call is created, work out each
  investor's share.
- Investor document delivery: requirement, an investor portal where
  outside investors sign in and open only their own documents.
- Distribution waterfalls: automation, when a distribution is prepared,
  work out each investor's amount from the waterfall tiers.
- Investor subscriptions: integration, send agreements to the electronic
  signature service and bring back who signed and when.
- Capital projects: integration, bring in actual project costs from the
  accounting system.
- Investor interactions: integration, bring in emails and meetings from
  the mail and calendar system.
- Investor verification: integration, bring back results from the identity
  and accreditation checking service.
- Underwriting scenarios: integration, bring in the key assumptions and
  returns from the spreadsheet or modeling tool.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Loan covenants. Entities: Covenant Test, Loan, Loan Covenant, Property
  Operating Result.
- Ownership structure. Entities: Legal Entity, Ownership Stake.
- Rent roll. Entities: Lease, Property Unit, Tenant.
- Sponsor fees. Entities: Fee Charge, Fee Term.
- Asset business plans. Entities: Asset Business Plan, Business Plan
  Initiative.
- Due diligence templates. Entities: Acquisition Deal, Due Diligence Item,
  Due Diligence Template, Due Diligence Template Item.
- Purchase offers. Entities: Acquisition Deal, Company, Purchase Offer.
- Investor representatives. Entities: Contact, Investor, Investor Contact.
- Deal and property teams. Entities: Acquisition Deal, Team Assignment.
- Property insurance. Entities: Company, Insurance Policy.
- Market comparables. Entities: Market, Rent Comparable, Sales Comparable.
- Property performance reviews. Entities: Property Performance Review.
- Securities filings. Entities: Investment Offering, Securities Filing.
- Share classes. Entities: Investor Commitment, Share Class.
- Key deal dates. Entities: Acquisition Deal, Deal Milestone.
- Transfers of investor interests. Entities: Interest Transfer, Investor,
  Investor Commitment.
- Investor portal. Entities: Contact, Investor, Investor Document,
  Investor Portal Access.
- Investor updates. Entities: Investor Update.
- Property purchase agreements. Entities: Acquisition Deal, Company,
  Property Purchase Agreement.
- Data rooms. Entities: Contact, Data Room, Data Room Access.
- Investor tax forms. Entities: Investor Tax Form.
- Property forecasts. Entities: Property Forecast.
- Property taxes. Entities: Property Tax Assessment.
- Investor mailings. Entities: Contact, Investor Mailing, Mailing
  Recipient.
- Joint ventures. Entities: Company, Joint Venture Agreement.
- Buyer offers. Entities: Buyer Offer, Company, Property Sale.
- Loan draws. Entities: Loan, Loan Draw.
- Side letters. Entities: Side Letter.
- Financing quotes. Entities: Company, Financing Quote.
- Property site visits. Entities: Property Site Visit.
- Broker outreach. Entities: Broker Interaction, Contact.
- Cash flow projections. Entities: Acquisition Deal, Projected Cash Flow,
  Underwriting Scenario.
- Interest rate hedges. Entities: Company, Interest Rate Hedge, Loan.
- Investor groups. Entities: Investor, Investor Group.
- Property manager agreements. Entities: Company, Property Management
  Agreement.
- Co-sponsors. Entities: Co-Sponsor.
- Fund net asset value. Entities: Investment Vehicle, Net Asset Value.
- Investment committee votes. Entities: Investment Approval, Investment
  Committee Vote.
- 1031 exchanges. Entities: 1031 Exchange, Property Sale, Replacement
  Property.
- Capital project milestones. Entities: Capital Project, Capital Project
  Milestone.
- Investor due diligence questionnaires. Entities: Investor Questionnaire,
  Questionnaire Answer.
- Loans secured by several properties. Entities: Loan, Loan Collateral,
  Property.
- Multi-building properties. Entities: Building, Property.
- Bad actor checks. Entities: Bad Actor Questionnaire, Investment
  Offering.
- Foreign investor tax withholding. Entities: Distribution Payment,
  Investor Distribution, Investor Tax Withholding.
- Fund investment guidelines. Entities: Fund Investment Guideline,
  Investment Vehicle.
- Utility usage. Entities: Utility Usage.
- Real estate debt investments. Entities: Company, Loan Investment.
- Fund closings. Entities: Fund Closing, Investment Vehicle, Investor
  Commitment.
- Fund forecasts. Entities: Fund Forecast, Investment Vehicle.
- Investor redemptions. Entities: Investment Vehicle, Investor, Investor
  Commitment, Redemption Request.
- Return benchmarks. Entities: Benchmark Return, Investment Benchmark.
- Investor promissory notes. Entities: Investor Promissory Note.
- Blanket insurance policies. Entities: Insurance Policy, Insured
  Property, Property.
- Borrower payments. Entities: Borrower Payment, Loan Investment.
- Investing accounts. Entities: Investing Account, Investor.
- Investment committee members. Entities: Investment Committee Member.
- Joint venture partner consents. Entities: Joint Venture Agreement,
  Partner Consent.
- Multi-property investments. Entities: Investment, Property.
- Property tax appeal tracking. Entities: Property Tax Appeal, Property
  Tax Assessment.
- Side letter terms. Entities: Side Letter, Side Letter Term.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Property Management (Company, Contact, Lease, Legal Entity, Property,
  Property Unit, Tenant)
- Accounting (Company, Contact, Lease, Legal Entity, Property, Property
  Unit, Tenant)
- Tax Preparation (Legal Entity)
- Construction Management (Company, Contact, Property)

Similar products: Agora, AppFolio Investment Manager, Dealpath, Juniper
Square, InvestNext, Yardi Investment Suite, Covercy, MRI Investment
Management, SponsorCloud.

**Notes (modeling facts the build applies):**

- Investment Vehicle holds each fund, joint venture and single-property
  company, with its type, terms, target size and dates.
- Property names the investment vehicle that owns it.
- Investor Document also holds Schedule K-1s and other tax forms, with the
  investment vehicle, the tax year and a status until delivered.
- Investment Offering records the first sale date, the Form D filing date
  and the date of the bad actor check (securities law).
- Property Sale records the 45-day and 180-day deadlines of a 1031 exchange
  (tax law).
- Acquisition Deal records the date of the seller's non-foreign statement
  and any tax withheld at closing (tax law).

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `real-estate-investment-management` ("Real Estate Investment Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Loan covenants, Ownership structure, Rent roll, Sponsor fees, Asset
   business plans and 56 more. Just ask if you want to see the full list."
   This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Due diligence tracking, Property
   budgets, Property operating results, Property valuations, Capital
   raising, Investment committee approvals, Capital calls, Property sales),
   and apply any feature choices already named in the request. Also
   available features (Investor document delivery, Distribution waterfalls,
   Investor subscriptions, Capital projects, Investor interactions, Investor
   verification, Underwriting scenarios) are included only when the request
   or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. Offer a feature that needs an additional tool
   together with it: "Investor document delivery, requires an investor
   portal where outside investors sign in and open only their own
   documents". With one feature in a list, ask in the singular. An included
   feature brings all its entities and enums. A feature that is not included
   brings none of them. An entity that an included feature also has is still
   built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Real Estate Investment Management" with slug `real-estate-investment-management`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.

   Before that response, write
   `real-estate-investment-management-automations-requirements.md` for the
   included features listed under "Automations and requirements", in the
   folder you work in, or hand it to the user as a file when there is none.
   For each one: the kind, what has to happen, which entities it writes to,
   how the work is done by hand until then, and what is to be decided (the
   tool, the connection, how often). Set nothing up and ask nothing. When no
   included feature is listed there, write no file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without the integrations and automations. Name the
   included features that need an additional tool.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
