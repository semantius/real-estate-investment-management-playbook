---
name: real-estate-investment-management-playbook
description: >-
  Build a free Real Estate Investment Management module on Semantius. Use for
  requests to build a Real Estate Investment Management, real estate fund
  management, real estate private equity or property investment system, in any
  wording. Typical entities: Investment, Property, Investor, Contact, Capital
  Contribution, Commitment, Distribution, Distribution Payment, Loan, Company,
  Legal Entity, Fund, Deal, Operating Statement Line, Income and Expense
  Category, Operating Statement, Property Valuation, Property Budget, Property
  Budget Line, Investment Approval. Agent-first system of record: entities,
  relationships, roles, permissions, rules and business logic, from a data
  model driven by metadata.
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

- Properties and investments. Entities: Investment, Property. Enums:
  Investment Strategy, Property Type.
- Investor records. Entities: Investor, Contact. Enums: Investor Type.
- Commitments and contributions. Entities: Capital Contribution, Commitment.
- Distributions. Entities: Distribution, Distribution Payment, Commitment.
  Enums: Distribution Type.

**Common:**

- Loans. Entities: Loan, Company. Enums: Loan Type.
- Property-holding companies. Entities: Legal Entity.
- Funds. Entities: Fund. Enums: Vehicle Type.
- Deal pipeline. Entities: Deal, Company. Enums: Deal Rejection Reason, Deal
  Source, Deal Stage, Investment Strategy, Property Type.
- Property operating results. Entities: Operating Statement Line, Income and
  Expense Category, Operating Statement.
- Property valuations. Entities: Property Valuation. Enums: Valuation
  Method.
- Property budgets. Entities: Property Budget, Property Budget Line, Income
  and Expense Category, Operating Statement, Operating Statement Line.
- Investment approvals. Entities: Deal, Investment Approval.

**Also available:**

- Investing accounts. Entities: Investor Account.
- Investor tax documents. Entities: Investor Tax Document.
- Capital calls. Entities: Capital Call, Capital Call Item, Capital
  Contribution, Commitment.
- Fundraising. Entities: Indication of Interest, Offering. Enums:
  Fundraising Stage.
- Due diligence. Entities: Deal, Due Diligence Item. Enums: Due Diligence
  Category.
- Joint venture partners. Entities: Company, Joint Venture Interest.
- Rent roll. Entities: Lease, Tenant, Unit.
- Loan covenants. Entities: Covenant Test, Loan, Loan Covenant.

**On request:**

These features are not part of the setup or the questionnaire. Do not offer
them or ask about them. When the user asks for one, in the initial request
or later, build it with these entities as the starting point. Reuse the ones
the module already has.

- Broker and lender contacts. Entities: Company, Contact.
- Investor payment details. Entities: Investor Bank Account.
- Investor advisers and related parties. Entities: Investor Contact,
  Contact.
- Markets. Entities: Market.
- Subscriptions. Entities: Subscription, Commitment.
- Investor interaction history. Entities: Contact, Contact Activity.
- Investor mailings. Entities: Campaign Recipient, Email Campaign.
- Deal milestones. Entities: Deal, Deal Milestone.
- Distribution waterfalls. Entities: Capital Contribution, Commitment,
  Distribution, Distribution Payment, Waterfall Tier.
- Property sales. Entities: Company, Property Sale.
- Data rooms. Entities: Data Room, Data Room Access.
- Deal and property teams. Entities: Deal, Team Assignment.
- Accredited investor checks. Entities: Investor Verification.
- Capital projects. Entities: Capital Project, Capital Project Cost.
- Investor groups. Entities: Investor Group, Investor Group Member.
- Management fees. Entities: Fee Agreement, Fee Charge.
- Investor W-9 and W-8 forms. Entities: Investor Tax Form.
- Ownership structure. Entities: Legal Entity, Ownership Stake.
- Due diligence templates. Entities: Deal, Due Diligence Item, Due
  Diligence Template, Due Diligence Template Item.
- Ownership transfers. Entities: Commitment, Interest Transfer.
- Fund valuations. Entities: Fund, Fund Valuation.
- Market comparables. Entities: Comparable.
- Property insurance. Entities: Company, Insurance Policy.
- Share classes. Entities: Commitment, Share Class.
- Investor identity and sanctions checks. Entities: Investor Verification.
- Underwriting scenarios. Entities: Deal, Underwriting Scenario.
- Purchase offers. Entities: Deal, Purchase Offer.
- Fund closings. Entities: Commitment, Fund, Fund Closing.
- Loan draws. Entities: Loan, Loan Draw.
- Property business plans. Entities: Plan Initiative, Property Business
  Plan.
- Property tax assessments. Entities: Property Tax Assessment.
- Side letters. Entities: Side Letter.
- Securities filings. Entities: Offering, Regulatory Filing, Regulatory
  Filing Type.
- Buyer offers. Entities: Buyer Offer, Company, Property Sale.
- Co-sponsors. Entities: Co-Sponsor, Offering.
- Loan quotes. Entities: Company, Loan Quote.
- Redemptions. Entities: Commitment, Fund, Redemption Request.
- Adviser filings. Entities: Regulatory Filing, Regulatory Filing Type.
- Committee votes. Entities: Committee Vote, Deal, Investment Approval.
- Investment committee members. Entities: Committee Member.
- Promissory notes. Entities: Promissory Note.
- Sustainability tracking. Entities: Utility Reading.
- Bad actor checks. Entities: Bad Actor Check, Offering.
- Investor questionnaires. Entities: Investor Questionnaire, Questionnaire
  Answer.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Property Management (Company, Contact, Lease, Property, Tenant, Unit)
- Fund and Property Accounting (Company, Contact, Lease, Legal Entity,
  Property, Tenant, Unit)
- Tax Preparation (Legal Entity)
- Construction Management (Company, Property)
- Banking and Payments

Similar products: Agora, AppFolio Investment Manager, Dealpath, InvestNext,
Juniper Square, Yardi Investment Suite, Covercy, SponsorCloud.

**Notes (modeling facts the build applies):**

- Investor records how and when accredited status was confirmed (securities
  law).
- Investor records the date and result of the last sanctions check
  (sanctions law).
- Investor records the date the signed W-9 or W-8 form was received (tax
  law).
- Offering records the dates Form D was filed and the bad actor check was
  done (securities law).
- Deal records whether the seller is a foreign person (tax law).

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
   left to the companion skill. Do not present entities,
   relationships, states, cardinalities or roles before this step.
   The companion skill shows the decided entity list once, before
   anything is created.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now."

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Loans, Property-holding companies,
   Funds, Deal pipeline, Property operating results, Property valuations,
   Property budgets, Investment approvals), and apply any feature choices
   already named in the request. Also available features (Investing
   accounts, Investor tax documents, Capital calls, Fundraising, Due
   diligence, Joint venture partners, Rent roll, Loan covenants) are
   included only when the request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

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
