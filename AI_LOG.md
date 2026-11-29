# AI_LOG.md

## PerkLoop â€” Customer Loyalty Rewards System

### AI Tool Used: ChatGPT

The following log documents ten key AI-assisted development interactions, design decisions, identified mistakes and corrective actions. Prompts are paraphrased from the actual development conversation.

## Interaction 1 â€” Technology Stack Selection

**Prompt:** Develop the customer loyalty rewards application according to the college assignment requirements.

**AI response:** Initially proposed a full-stack JavaScript architecture.

**Mistake identified:** The proposed stack did not match the required PHP development environment.

**How it was noticed:** The student clarified the technology and laboratory constraints.

**Correction:** The architecture was changed to Core PHP, MySQL, PDO, HTML, CSS and JavaScript.

**Learning:** AI-generated technology recommendations must be evaluated against actual project constraints.

## Interaction 2 â€” Portable Development Environment

**Prompt:** Make the application compatible with Windows XAMPP and the college's Ubuntu Apache environment.

**AI response:** Proposed portable PHP configuration, database schema and installation instructions.

**Decision:** Separate local credentials from the application source code and provide configuration templates.

**Result:** The application was successfully opened in the local XAMPP environment. The exact college server configuration remains unverified.

## Interaction 3 â€” Purchase Verification and Security

**Prompt:** Design a secure loyalty system for physical products sold in boxes.

**AI response:** Proposed concealed, randomly generated, single-use product codes, customer accounts and transaction-based points allocation.

**Decision:** Store code digests instead of original secrets and prevent repeated claims through database locking.

**Limitation identified:** Possession of a product code does not independently prove payment.

**Result:** This limitation was documented in ASSUMPTIONS.md.

## Interaction 4 â€” Database Error Handling

**Prompt:** Review the backend implementation for database consistency and error handling.

**Mistake identified:** The AI-generated exception handler called db() again while handling database errors. A failed database connection could therefore mask the original exception.

**How it was noticed:** AI-assisted source code inspection identified the unsafe error-handling path.

**Correction:** Rollback handling was guarded using try/catch.

**Verification:** PHP syntax validation was performed. Database failure simulation remains pending.

**Learning:** Error-handling code must also be reviewed for possible failures.

## Interaction 5 â€” Fraud Prevention and Reward Fulfilment

**Prompt:** Improve the application to address fraud prevention and factory owner management.

**AI response:** Reviewed the initial implementation and identified missing claim throttling and reward fulfilment tracking.

**Correction:** Added persistent per-account claim attempt tracking, product code revocation and reward fulfilment status.

**Decision:** Limit customers to ten claim attempts within a rolling ten-minute period.

**Learning:** Functional code redemption alone is insufficient for a complete loyalty system.

## Interaction 6 â€” Incorrect Fraud Monitoring Description

**Mistake identified:** The AI initially described the dashboard as capable of separately identifying invalid and suspicious claims.

**How it was noticed:** Source and schema review revealed that the initial attempt table recorded attempts without classifying their outcomes.

**Correction:** The documentation was initially corrected to describe total attempts. The subsequent web application upgrade introduced classified claim outcomes.

**Learning:** Dashboard descriptions must match the actual information stored in the database.

## Interaction 7 â€” Complete web application Product Upgrade

**Prompt:** Make PerkLoop feel like a complete web application platform with an interesting and understandable customer experience.

**AI response:** Proposed a digital points wallet, product catalogue, reward marketplace, membership tiers and professional factory dashboard.

**Issue identified:** The baseline implementation used a fixed 100-point reward and lacked a complete product catalogue.

**Correction:** Introduced product-specific points, stock-aware reward redemption, membership progression and configurable rewards.

**Decision:** Keep the application single-factory rather than introduce unnecessary multi-tenant complexity.

## Interaction 8 â€” Ledger Description Validation

**Prompt:** Review the expanded web application implementation for database field constraints.

**Mistake identified:** Long reward names could exceed the ledger description field when combined with the reward description prefix.

**How it was noticed:** AI-assisted source review compared the generated description against the database field length.

**Correction:** Reward names were limited to 85 bytes to accommodate the prefix within the existing field.

**Verification:** Runtime boundary testing remains pending.

**Learning:** Application input validation must respect database constraints.

## Interaction 9 â€” User Interface Redesign

**Prompt:** Improve the actual interface so it looks like a professional web application product rather than a basic college project.

**Issue identified:** The student opened the application locally and supplied a screenshot. The initial interface did not meet the requested visual quality and contained oversized typography, excessive empty space and limited visual hierarchy.

**Correction:** The customer portal and Factory Studio were redesigned using structured navigation, improved spacing, illustrated reward cards, membership indicators and a forest-green and electric-lime visual identity.

**Verification:** The student applied the updated PHP and CSS files and supplied a screenshot of the working Factory Studio.

**Learning:** Successful execution does not automatically guarantee a satisfactory user experience. Actual browser feedback is essential.

## Interaction 10 â€” Local Verification and Submission Preparation

**Prompt:** Guide the local installation, product code generation, owner authentication, documentation and GitHub submission.

**AI response:** Provided XAMPP setup instructions, database import guidance, configuration instructions and a manual testing workflow.

**Student observations:**
- The application opened locally.
- The Factory Studio initially displayed an incorrect password message.
- Owner login subsequently succeeded.
- The factory product catalogue displayed the Premium Chocolate Box with a value of 100 points.
- The upgraded Factory Studio interface was visible in the browser.

**Verification limitation:** Individual duplicate-code, invalid-code, concurrent-claim, rate-limit and reward fulfilment tests have not all been explicitly confirmed.

**Decision:** Record confirmed observations separately from pending tests rather than claim complete end-to-end verification.

## Summary of AI Mistakes and Corrections

| AI mistake or issue | Detection method | Correction |
|---|---|---|
| Unsuitable initial technology stack | Student clarification | Changed to PHP/MySQL |
| Unsafe database error handling | Source inspection | Guarded rollback |
| Incorrect fraud monitoring description | Schema review | Corrected documentation and added outcome classification |
| Fixed reward cost and limited catalogue | Feature review | Configurable products and rewards |
| Ledger description length risk | Source inspection | Added reward name validation |
| Unsatisfactory initial UI | Student browser screenshot | Redesigned customer and owner interfaces |

## Responsible AI Usage

AI was used to assist with architecture, source code generation, security review, interface design, documentation and testing guidance.

The student directed the project requirements, clarified constraints, installed the application, provided browser feedback and reviewed the resulting functionality.

AI-assisted source review is distinguished from student-performed runtime testing. Unverified behaviour is documented as pending rather than reported as successful.

The student is responsible for understanding the implementation and explaining its architecture, security mechanisms and design decisions during the live demonstration.
