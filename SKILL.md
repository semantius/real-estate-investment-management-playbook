---
name: real-estate-investment-management-playbook
description: >-
  Build a free Real Estate Investment Management module on Semantius. Use for
  requests to build a Real Estate Investment Management, real estate fund
  management, real estate private equity or property investment system, in any
  wording. Typical entities: Property, Market, Investment Vehicle, Investor,
  Contact, Investor Commitment, Investor Document, Distribution, Distribution
  Payment, Investor Bank Account, Deal, Company, Investing Account, Loan,
  Property Operating Result, Income and Expense Category, Investor Contact,
  Investor Update. Agent-first system of record: entities, relationships,
  roles, permissions, rules and business logic, from a data model driven by
  metadata.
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
- Funds and investment vehicles. Entities: Investment Vehicle. Enums:
  Vehicle Type.
- Investor records. Entities: Investor, Contact. Enums: Investor Type.
- Investor commitments. Entities: Investor Commitment, Investment Vehicle,
  Investor.
- Investor documents. Entities: Investor Document, Investment Vehicle,
  Investor. Enums: Investor Document Type.

**Common:**

- Distributions. Entities: Distribution, Distribution Payment, Investment
  Vehicle, Investor, Investor Bank Account, Investor Commitment. Enums:
  Distribution Type.
- Investor portal. Entities: Investor Portal Access, Contact, Investor,
  Investor Document.
- Deal pipeline. Entities: Deal, Company, Contact, Market. Enums: Deal
  Source, Deal Stage, Investment Strategy, Pass Reason, Property Type.
- Investing accounts. Entities: Investing Account, Investor, Investor
  Commitment.
- Property loans. Entities: Loan, Company. Enums: Loan Type.
- Property performance. Entities: Property Operating Result, Income and
  Expense Category.
- Investor contacts and advisors. Entities: Investor Contact, Contact,
  Investor. Enums: Contact Role.
- Investor updates. Entities: Investor Update, Investment Vehicle, Investor,
  Investor Commitment.

**Also available:**

- Fundraising. Entities: Investor Interest, Offering, Investment Vehicle,
  Investor. Enums: Fundraising Stage.
- Capital calls. Entities: Capital Call, Capital Contribution, Investment
  Vehicle, Investor, Investor Commitment.
- Distribution waterfalls. Entities: Waterfall, Waterfall Tier,
  Distribution, Distribution Payment, Investment Vehicle, Investor, Investor
  Commitment.
- Investor interactions. Entities: Investor Interaction, Contact, Investor.
  Enums: Interaction Type.
- Investor mailings. Entities: Investor Mailing, Contact, Mailing Recipient.
- Investor subscriptions. Entities: Subscription, Investor, Investor
  Commitment, Offering.
- Property valuations. Entities: Property Valuation, Company. Enums:
  Valuation Method.
- Key deal dates. Entities: Deal Key Date, Deal.

**Automations and requirements (not part of the build):**

What has to happen besides people entering records. An integration brings
data from another system or sends it there. An automation repeats, or
follows from a change in another record. A feature with either works without
it, with records entered by hand. A requirement is a tool that Semantius
does not have, and without it the feature does nothing. Set none of them up
during the build. Step 5 writes them down for the user.

- Investor documents: requirement, an investor portal where outside
  investors sign in and open only their own documents.
- Distributions: integration, send the payments to the bank and bring back
  their status.
- Investor portal: requirement, a sign-in website for people outside the
  firm, where investors see only their own investments.
- Deal pipeline: automation, when a deal closes, create the investment
  from it.
- Property loans: integration, bring in current loan balances from the
  lender or accounting system.
- Property performance: integration, bring in monthly income, expenses and
  occupancy from the property management or accounting system.
- Investor updates: integration, send the update to the investors through
  the email system.
- Capital calls: automation, when a capital call is created, work out each
  investor's share.
- Distribution waterfalls: automation, when a distribution is prepared,
  work out each investor's amount from the waterfall tiers.
- Investor interactions: integration, bring in emails and meetings from
  the mail and calendar system.
- Investor mailings: integration, send through the email service and bring
  back who opened it.
- Investor subscriptions: integration, send agreements to the electronic
  signature service and bring back who signed and when.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Documents for several investors. Entities: Document Recipient, Investor,
  Investor Document.
- Ownership structure. Entities: Legal Entity, Ownership Stake.
- Property budgets. Entities: Income and Expense Category, Property
  Budget, Property Budget Line, Property Operating Result.
- Rent roll. Entities: Lease, Tenant, Unit.
- Broker outreach. Entities: Broker Interaction, Company, Contact.
- Capital projects. Entities: Capital Project, Capital Project Cost,
  Company.
- Data rooms. Entities: Contact, Data Room, Data Room Access, Offering.
- Due diligence tracking. Entities: Deal, Due Diligence Item.
- Investments with several properties. Entities: Investment, Market,
  Property.
- Investor groups. Entities: Investor, Investor Group.
- Investor verification. Entities: Investor, Investor Verification.
- Share classes. Entities: Investment Vehicle, Investor, Investor
  Commitment, Share Class.
- Sponsor fees. Entities: Fee Charge, Fee Term, Investment Vehicle.
- Deal and property teams. Entities: Deal, Property, Team Assignment.
- Investor tax certifications. Entities: Investor, Investor Tax
  Certification.
- Property sales. Entities: Company, Property Sale.
- Transfers of investor interests. Entities: Interest Transfer, Investor,
  Investor Commitment.
- Underwriting scenarios. Entities: Deal, Underwriting Scenario.
- Asset business plans. Entities: Business Plan, Business Plan Initiative.
- Cash flow projections. Entities: Deal, Projected Cash Flow, Underwriting
  Scenario.
- Due diligence templates. Entities: Deal, Due Diligence Item, Due
  Diligence Template, Due Diligence Template Item.
- Fund net asset value. Entities: Investment Vehicle, Net Asset Value.
- Investment committee approvals. Entities: Deal, Investment Approval.
- Joint ventures. Entities: Company, Investment Vehicle, Joint Venture
  Agreement.
- Loan covenants. Entities: Covenant Test, Income and Expense Category,
  Loan, Loan Covenant, Property Operating Result.
- Market comparables. Entities: Market, Rent Comparable, Sales Comparable.
- Property insurance. Entities: Company, Insurance Policy.
- Purchase agreements. Entities: Company, Deal, Purchase Agreement.
- Purchase offers. Entities: Company, Deal, Purchase Offer.
- Property forecasts. Entities: Forecast Period, Property Forecast.
- Fund closings. Entities: Fund Closing, Investment Vehicle, Investor,
  Investor Commitment.
- Buyer offers. Entities: Buyer Offer, Company, Property Sale.
- Fund forecasts. Entities: Fund Forecast, Investment Vehicle.
- Interest rate caps and swaps. Entities: Company, Interest Rate Hedge,
  Loan.
- Loan draws. Entities: Loan, Loan Draw.
- Loans secured by several properties. Entities: Loan, Loan Collateral,
  Property.
- Multi-building properties. Entities: Building, Property.
- Project milestones. Entities: Capital Project, Project Milestone.
- Property manager agreements. Entities: Company, Property Management
  Agreement.
- Property performance reviews. Entities: Property Performance Review.
- Property taxes. Entities: Property Tax Assessment.
- Side letters. Entities: Investor, Side Letter.
- Loan quotes. Entities: Company, Deal, Loan Quote.
- Loans made to borrowers. Entities: Company, Loan Investment.
- Property site visits. Entities: Property Site Visit.
- 1031 exchanges. Entities: 1031 Exchange, Property Sale, Replacement
  Property.
- Bad actor checks. Entities: Bad Actor Check, Contact, Offering.
- Co-sponsors. Entities: Co-Sponsor, Investment Vehicle.
- Energy and water tracking. Entities: Utility Usage.
- Fund investment guidelines. Entities: Investment Guideline, Investment
  Vehicle, Market.
- Investment committee votes. Entities: Committee Vote, Deal, Investment
  Approval.
- Investor due diligence questionnaires. Entities: Investor, Investor
  Questionnaire, Questionnaire Answer.
- Investor promissory notes. Entities: Investor, Investor Note.
- Investor redemptions. Entities: Investment Vehicle, Investor, Investor
  Commitment, Redemption Request.
- Investor tax withholding. Entities: Distribution, Distribution Payment,
  Investment Vehicle, Investor, Tax Withholding.
- Securities filings. Entities: Offering, Securities Filing.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Property Management (Company, Contact, Lease, Legal Entity, Property,
  Tenant, Unit)
- Accounting (Company, Contact, Lease, Legal Entity, Property, Tenant,
  Unit)
- Tax Preparation (Legal Entity)
- Construction Management (Company, Contact, Property)

Similar products: Agora, AppFolio Investment Manager, Dealpath, Juniper
Square, InvestNext, Yardi Investment Suite, Covercy, MRI Investment
Management, SponsorCloud.

**Notes (modeling facts the build applies):**

- Property names the Investment Vehicle that owns it.
- Investor Document holds a Schedule K-1 or other tax form with its type,
  tax year, Investment Vehicle, received date, delivered date and status.
- Investor records how and when accredited status was verified, and the date
  and result of the sanctions check (securities and sanctions law).
- Offering records the first sale date, the Form D filing date and the date
  of the bad actor check (securities law).
- Deal records the seller's statement on foreign status, any tax withheld
  and the date of the environmental inquiries (tax and environmental law).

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
   Documents for several investors, Ownership structure, Property budgets,
   Rent roll, Broker outreach and 51 more. Just ask if you want to see the
   full list." This is information, not a question. Say there too what is
   always included and needs a tool Semantius does not have: "Investor
   documents, requires an investor portal where outside investors sign in
   and open only their own documents".

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Distributions, Deal pipeline,
   Investing accounts, Property loans, Property performance, Investor
   contacts and advisors, Investor updates), and apply any feature choices
   already named in the request. Leave out Investor portal unless the user
   asks for it: it does nothing without an additional tool. Also available
   features (Fundraising, Capital calls, Distribution waterfalls, Investor
   interactions, Investor mailings, Investor subscriptions, Property
   valuations, Key deal dates) are included only when the request or
   questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   Investor portal is asked about with the also available features, not with
   the common ones. List the common features with the entities each holds,
   say "We recommend including all of these" and ask whether the user wants
   them all. The reply is "all", "none" or the features the user wants.
   After the answer, list the also available features the same way, without
   a recommendation, and ask "Do you want any of these too?" The reply is
   "none", "all" or the features the user wants. Offer a feature that needs
   an additional tool together with it: "Investor portal, requires a sign-in
   website for people outside the firm, where investors see only their own
   investments". With one feature in a list, ask in the singular. An
   included feature brings all its entities and enums. A feature that is not
   included brings none of them. An entity that an included feature also has
   is still built.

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
