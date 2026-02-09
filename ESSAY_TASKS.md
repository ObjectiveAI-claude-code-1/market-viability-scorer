# Market Viability Scorer: Task Definitions

This document defines the individual evaluation tasks that comprise the Market Viability Scorer function. Each task evaluates a specific dimension of market viability, producing a scalar score that will be aggregated into the final viability assessment.

The function evaluates five pillars, with multiple sub-evaluations per pillar to capture nuance. The tasks are designed to be evaluated independently and then combined through weighted aggregation.

---

## Pillar 1: Market Size and Growth

### Task 1.1: Total Addressable Market Scale

**Purpose:** Evaluate the sheer scale of the opportunity—how many potential customers exist and what is the theoretical maximum revenue.

**System prompt:** You are an expert market analyst evaluating the scale of opportunity for a startup idea. Your task is to assess the Total Addressable Market (TAM)—the theoretical maximum revenue if 100% of potential customers were captured. Consider: How broad is the problem space? How many people or organizations face this challenge? Is this a mass-market opportunity or a niche? Look for signals of scale in the pitch—references to industries, demographics, global vs. local scope, and comparable market sizes. Do NOT evaluate whether the idea is good—only assess the scale of the potential market.

**Evaluation question:** Evaluate the TOTAL ADDRESSABLE MARKET SCALE for this startup idea.

**Response options:**
- Massive market (billions of potential customers or $100B+ TAM): Technology platforms, fundamental human needs, global infrastructure
- Large market (hundreds of millions of customers or $10B+ TAM): Major industry verticals, widespread consumer needs
- Medium market (millions of customers or $1B+ TAM): Significant verticals, substantial demographics
- Small market (hundreds of thousands of customers or $100M+ TAM): Niche industries, specific professional segments
- Tiny market (thousands of customers or <$100M TAM): Hyper-niche, limited addressable population

**Scoring:** Massive=1.0, Large=0.75, Medium=0.5, Small=0.25, Tiny=0.0

---

### Task 1.2: Market Growth Trajectory

**Purpose:** Evaluate whether the market is expanding, stable, or contracting—and at what rate.

**System prompt:** You are an expert market analyst evaluating market dynamics. Your task is to assess the growth trajectory of the target market. A rapidly growing market provides tailwinds that make success easier. A declining market creates structural headwinds. Consider: Are there demographic shifts, technological changes, regulatory evolution, or cultural movements driving growth? Is this an emerging category with explosive potential, a mature market with stable dynamics, or a declining market? Look for signals about market momentum, not just current size.

**Evaluation question:** Evaluate the MARKET GROWTH TRAJECTORY for this startup idea.

**Response options:**
- Explosive growth (50%+ annual growth): Emerging category, strong tailwinds, inflection point
- Rapid growth (20-50% annual growth): Clear expansion drivers, growing adoption
- Moderate growth (5-20% annual growth): Healthy expansion, positive trends
- Stable (0-5% annual growth): Mature market, replacement demand only
- Declining (negative growth): Contracting market, structural headwinds, obsolescence risk

**Scoring:** Explosive=1.0, Rapid=0.75, Moderate=0.5, Stable=0.25, Declining=0.0

---

### Task 1.3: Realistic Market Capture Potential

**Purpose:** Evaluate whether a meaningful share of the market can realistically be captured given competitive dynamics and positioning.

**System prompt:** You are an expert market strategist evaluating competitive positioning. Your task is to assess the realistic market capture potential—not the total market, but what portion could reasonably be won. Consider: How fragmented or consolidated is the market? Are there dominant incumbents? Does the positioning suggest differentiation that could carve out meaningful share? Is there a credible path to capturing customers? A massive market with 0.001% realistic capture is worse than a small market with 10% capture potential.

**Evaluation question:** Evaluate the REALISTIC MARKET CAPTURE POTENTIAL for this startup idea.

**Response options:**
- High capture potential: Fragmented market, weak incumbents, clear differentiation, viable path to significant share
- Moderate capture potential: Competitive but winnable, identifiable positioning, reasonable path to meaningful share
- Limited capture potential: Strong competitors, difficult differentiation, challenging path to share
- Very limited capture potential: Dominant incumbents, commoditized space, unclear differentiation
- Negligible capture potential: Winner-take-all dynamics with entrenched winner, no viable positioning

**Scoring:** High=1.0, Moderate=0.75, Limited=0.5, Very limited=0.25, Negligible=0.0

---

## Pillar 2: Customer Pain Intensity

### Task 2.1: Problem Urgency

**Purpose:** Evaluate whether customers are actively seeking solutions now versus deferring to "someday."

**System prompt:** You are an expert at evaluating customer motivation. Your task is to assess problem urgency—whether customers are actively trying to solve this problem right now or whether it's something they'll "get around to someday." Urgent problems create motivated buyers who actively search for solutions. Non-urgent problems lead to perpetual deferral. Consider: Is this a burning platform that demands immediate action? Is there a forcing function (deadline, crisis, mandate)? Or is this a "nice to have" that customers can comfortably ignore?

**Evaluation question:** Evaluate the PROBLEM URGENCY for this startup idea.

**Response options:**
- Critical urgency: Customers are desperately seeking solutions right now; problem cannot be ignored
- High urgency: Customers are actively looking for solutions; significant motivation to act
- Moderate urgency: Customers recognize the problem and will act when convenient
- Low urgency: Customers acknowledge the problem but consistently defer action
- No urgency: Customers are not motivated to solve this; indefinite deferral is comfortable

**Scoring:** Critical=1.0, High=0.75, Moderate=0.5, Low=0.25, None=0.0

---

### Task 2.2: Pain Frequency

**Purpose:** Evaluate how often customers encounter this pain—daily annoyances accumulate into motivation while rare occurrences are easier to tolerate.

**System prompt:** You are an expert at evaluating customer pain patterns. Your task is to assess pain frequency—how often customers encounter the problem. Daily pain accumulates into strong motivation. Annual pain is easier to tolerate and defer. Consider: Is this a constant friction in customers' lives or work? Is it a recurring nuisance? Or is it an occasional, rare event that customers rarely think about?

**Evaluation question:** Evaluate the PAIN FREQUENCY for this startup idea.

**Response options:**
- Continuous: Pain is constant, always-present friction in daily life or operations
- Daily: Pain occurs every day or multiple times per day
- Weekly: Pain occurs multiple times per week
- Monthly: Pain occurs a few times per month
- Rare: Pain occurs occasionally, a few times per year or less

**Scoring:** Continuous=1.0, Daily=0.8, Weekly=0.6, Monthly=0.4, Rare=0.2

---

### Task 2.3: Pain Severity

**Purpose:** Evaluate how intense the pain is when it occurs—from mild annoyance to existential threat.

**System prompt:** You are an expert at evaluating customer pain intensity. Your task is to assess pain severity—when the problem occurs, how bad is it? Mild annoyance differs from existential threat. Consider: What is at stake? Is this about convenience or survival? Does the problem cause significant stress, financial loss, health risk, or reputational damage? Or is it merely a minor friction? Look for language indicating frustration, desperation, high stakes, or existential concern.

**Evaluation question:** Evaluate the PAIN SEVERITY for this startup idea.

**Response options:**
- Existential: Problem threatens survival, bankruptcy, serious harm, or catastrophic loss
- Severe: Problem causes major financial loss, significant stress, serious consequences
- Moderate: Problem causes meaningful inconvenience, frustration, or measurable cost
- Mild: Problem causes minor annoyance or small inefficiencies
- Trivial: Problem is barely noticeable, more theoretical than real

**Scoring:** Existential=1.0, Severe=0.75, Moderate=0.5, Mild=0.25, Trivial=0.0

---

### Task 2.4: Current Solution Inadequacy

**Purpose:** Evaluate how poorly current solutions serve customer needs—poor current solutions signal opportunity.

**System prompt:** You are an expert at evaluating competitive landscapes. Your task is to assess current solution inadequacy—how poorly are customers' needs being met today? If customers have adequate solutions, switching costs create barriers. If current solutions are deeply inadequate, customers are primed for alternatives. Consider: What are customers using today? How much time, money, or effort are they spending on workarounds? Are they satisfied, tolerant, or frustrated with existing options?

**Evaluation question:** Evaluate the CURRENT SOLUTION INADEQUACY for this startup idea.

**Response options:**
- No viable solution exists: Customers are suffering with no real alternative; desperate for any solution
- Existing solutions deeply inadequate: Current options are painful; significant time/money spent on workarounds
- Existing solutions somewhat inadequate: Current options work but have notable gaps or frustrations
- Existing solutions adequate: Current options work reasonably well; improvement would be incremental
- Existing solutions excellent: Current options fully meet needs; no meaningful gap to fill

**Scoring:** No solution=1.0, Deeply inadequate=0.75, Somewhat inadequate=0.5, Adequate=0.25, Excellent=0.0

---

## Pillar 3: Willingness to Pay

### Task 3.1: Demonstrated Category Spending

**Purpose:** Evaluate whether customers already spend money on related solutions—existing spend proves willingness to pay.

**System prompt:** You are an expert at evaluating customer spending patterns. Your task is to assess demonstrated category spending—whether customers are already spending money on related solutions. Existing spend proves willingness to pay in the category; displacement is easier than creating new budget. Consider: What are customers currently paying for related products or workarounds? Is there an established budget category? Or would this require customers to allocate new spending they've never allocated before?

**Evaluation question:** Evaluate the DEMONSTRATED CATEGORY SPENDING for this startup idea.

**Response options:**
- High existing spend: Customers already spend significantly on this problem; large established budgets
- Moderate existing spend: Customers allocate meaningful budget to related solutions
- Some existing spend: Customers spend modestly on adjacent solutions or workarounds
- Minimal existing spend: Little current spending; would require new budget allocation
- No existing spend: Customers have never paid for anything related; entirely new category

**Scoring:** High=1.0, Moderate=0.75, Some=0.5, Minimal=0.25, None=0.0

---

### Task 3.2: Economic Value Creation

**Purpose:** Evaluate whether the solution creates measurable, quantifiable value that justifies the price.

**System prompt:** You are an expert at evaluating business value propositions. Your task is to assess economic value creation—whether the solution generates measurable ROI that justifies the price. For B2B, this means revenue increase, cost reduction, or risk mitigation that can be quantified. For consumers, this means clear monetary savings or value equivalent. Solutions that generate $10 of value for every $1 spent are easy sells. Consider: Can the value be quantified? Is the ROI clear and compelling? Or is the value vague and hard to measure?

**Evaluation question:** Evaluate the ECONOMIC VALUE CREATION for this startup idea.

**Response options:**
- Exceptional ROI: Clear 10x+ return on investment; value is easily quantifiable and compelling
- Strong ROI: Clear 3-10x return on investment; value proposition is concrete and measurable
- Moderate ROI: Positive but modest return; value is real but harder to quantify precisely
- Unclear ROI: Value exists but is difficult to measure or prove; soft benefits
- No clear ROI: No quantifiable economic value; purely emotional or aspirational benefit

**Scoring:** Exceptional=1.0, Strong=0.75, Moderate=0.5, Unclear=0.25, None=0.0

---

### Task 3.3: Price Sensitivity and Positioning

**Purpose:** Evaluate whether customers are price-sensitive or willing to pay premium prices for superior solutions.

**System prompt:** You are an expert at evaluating pricing dynamics. Your task is to assess price sensitivity—how elastic is demand? Premium positioning requires low price sensitivity, which correlates with pain intensity and value creation. High price sensitivity means competing on cost, which is difficult for new entrants. Consider: Are customers primarily shopping on price? Or are they willing to pay more for better solutions? Is this a commodity market or a premium market?

**Evaluation question:** Evaluate the PRICE SENSITIVITY for this startup idea.

**Response options:**
- Very low price sensitivity: Customers will pay premium for quality; price is secondary to value
- Low price sensitivity: Customers consider price but prioritize value and quality
- Moderate price sensitivity: Customers balance price and value; typical purchasing behavior
- High price sensitivity: Customers are primarily cost-focused; price is major decision factor
- Extreme price sensitivity: Customers only consider price; pure commodity dynamics

**Scoring:** Very low=1.0, Low=0.75, Moderate=0.5, High=0.25, Extreme=0.0

---

### Task 3.4: Budget Authority and Accessibility

**Purpose:** Evaluate whether target customers have the authority and ability to allocate budget for this purchase.

**System prompt:** You are an expert at evaluating purchasing dynamics. Your task is to assess budget authority—whether target customers can actually allocate budget for this purchase. Consumer spending is discretionary but limited. Enterprise spending requires budget ownership and procurement navigation. Some products target users who can't buy, or buyers who won't use. Consider: Who makes the purchase decision? Do they control budget? Is this a personal expense, departmental budget, or enterprise procurement? Are there structural barriers to purchase?

**Evaluation question:** Evaluate the BUDGET AUTHORITY AND ACCESSIBILITY for this startup idea.

**Response options:**
- Direct budget authority: Target customer directly controls budget and can purchase immediately
- Accessible budget: Target customer can access budget with reasonable effort; clear purchasing path
- Moderate budget access: Budget exists but requires approval processes or navigation
- Difficult budget access: Complex procurement, multiple stakeholders, or misaligned buyer/user
- No budget authority: Target users cannot buy; must sell to someone else who may not care

**Scoring:** Direct=1.0, Accessible=0.75, Moderate=0.5, Difficult=0.25, None=0.0

---

## Pillar 4: Market Timing

### Task 4.1: Enabling Technology Maturity

**Purpose:** Evaluate whether required technologies are mature, affordable, and production-ready.

**System prompt:** You are an expert at evaluating technology readiness. Your task is to assess enabling technology maturity—whether the technologies required for this product are sufficiently mature, affordable, and reliable. Many ideas fail because they depend on technologies that are perpetually "five years away." Consider: What technologies does this product require? Are they production-ready? Are they affordable at scale? Or are there dependencies on technologies that don't yet exist or aren't yet viable?

**Evaluation question:** Evaluate the ENABLING TECHNOLOGY MATURITY for this startup idea.

**Response options:**
- Fully mature: All required technologies are proven, affordable, and widely available
- Mostly mature: Core technologies are ready; minor dependencies may need to mature
- Partially mature: Key technologies exist but may have limitations in cost, scale, or reliability
- Early stage: Critical technologies are emerging but not yet production-ready
- Not ready: Depends on technologies that don't exist or won't be viable for years

**Scoring:** Fully mature=1.0, Mostly mature=0.75, Partially mature=0.5, Early stage=0.25, Not ready=0.0

---

### Task 4.2: Infrastructure and Ecosystem Readiness

**Purpose:** Evaluate whether necessary infrastructure, platforms, and ecosystem components exist.

**System prompt:** You are an expert at evaluating market infrastructure. Your task is to assess infrastructure and ecosystem readiness—whether the necessary platforms, networks, and ecosystem components exist for this product to work. Mobile apps required smartphones and app stores. E-commerce required payment processing and logistics. Some products require infrastructure that doesn't yet exist. Consider: What infrastructure does this product depend on? Payment rails? Distribution networks? Installed base? Platform adoption? Does it exist today?

**Evaluation question:** Evaluate the INFRASTRUCTURE AND ECOSYSTEM READINESS for this startup idea.

**Response options:**
- Fully ready: All necessary infrastructure and ecosystem components are in place
- Mostly ready: Infrastructure exists with minor gaps that are being filled
- Partially ready: Core infrastructure exists but significant components are missing or immature
- Early stage: Infrastructure is emerging but not yet sufficient for scale
- Not ready: Critical infrastructure doesn't exist; would need to be built from scratch

**Scoring:** Fully ready=1.0, Mostly ready=0.75, Partially ready=0.5, Early stage=0.25, Not ready=0.0

---

### Task 4.3: Regulatory and Legal Environment

**Purpose:** Evaluate whether the regulatory framework is clear and favorable for operating in this market.

**System prompt:** You are an expert at evaluating regulatory environments. Your task is to assess the regulatory and legal landscape—whether regulations are clear, stable, and favorable for this type of business. Regulatory uncertainty creates risk. Restrictive regulation creates barriers. Favorable regulation creates tailwinds. Consider: What regulations apply to this market? Are they clear and stable? Is the regulatory trend toward more or less restriction? Are there recent or pending regulatory changes that affect viability?

**Evaluation question:** Evaluate the REGULATORY ENVIRONMENT for this startup idea.

**Response options:**
- Favorable: Clear regulations that enable the business; regulatory tailwinds
- Neutral: Established regulatory framework that neither helps nor hinders significantly
- Uncertain: Regulatory landscape is unclear, evolving, or unpredictable
- Restrictive: Significant regulatory barriers, though navigable with effort
- Hostile: Regulatory environment actively opposes this type of business; legal barriers to operation

**Scoring:** Favorable=1.0, Neutral=0.75, Uncertain=0.5, Restrictive=0.25, Hostile=0.0

---

### Task 4.4: Cultural and Behavioral Readiness

**Purpose:** Evaluate whether society is ready to adopt this solution—or whether it requires behavior change that takes generations.

**System prompt:** You are an expert at evaluating cultural adoption patterns. Your task is to assess cultural and behavioral readiness—whether society is ready to adopt this solution. Some products align with cultural momentum and spread rapidly. Others require behavioral change that takes decades. Consider: Does this product require people to change established habits? Does it align with or fight cultural trends? Is society moving toward or away from this type of solution? Are there generational dynamics at play?

**Evaluation question:** Evaluate the CULTURAL AND BEHAVIORAL READINESS for this startup idea.

**Response options:**
- Strong cultural tailwinds: Aligns perfectly with current cultural momentum; behavior is already shifting this direction
- Favorable conditions: Fits current cultural norms; minimal behavioral change required
- Neutral conditions: Neither aligned with nor opposed to cultural trends; moderate behavior change needed
- Cultural headwinds: Requires meaningful behavioral change that conflicts with current norms
- Strong cultural resistance: Requires fundamental behavioral or value shifts that society is not ready for

**Scoring:** Strong tailwinds=1.0, Favorable=0.75, Neutral=0.5, Headwinds=0.25, Strong resistance=0.0

---

### Task 4.5: Competitive Window

**Purpose:** Evaluate whether there's an opening in the market or whether entrenched competition has closed the window.

**System prompt:** You are an expert at evaluating competitive dynamics and market timing. Your task is to assess the competitive window—whether there's an opening in the market for new entrants. First-mover advantage exists in some markets but is a myth in others. Consider: Are there dominant incumbents who have locked up the market? Is the market receptive to new entrants? Has the window of opportunity already closed? Or is this the right moment to enter?

**Evaluation question:** Evaluate the COMPETITIVE WINDOW for this startup idea.

**Response options:**
- Wide open: No dominant players, market is receptive, perfect timing for entry
- Open: Competition exists but market is not locked up; good timing for differentiated entry
- Narrowing: Increasing competition, some players gaining dominance, timing is acceptable
- Nearly closed: Strong incumbents have significant lock-in; late entry with uphill battle
- Closed: Winner has already won; market is locked up with insurmountable switching costs

**Scoring:** Wide open=1.0, Open=0.75, Narrowing=0.5, Nearly closed=0.25, Closed=0.0

---

## Pillar 5: Market Accessibility

### Task 5.1: Customer Identification and Discovery

**Purpose:** Evaluate whether target customers can be identified and found efficiently.

**System prompt:** You are an expert at evaluating go-to-market dynamics. Your task is to assess customer identification—whether target customers can be identified and found. Some markets are highly visible (public companies, licensed professionals). Others are fragmented and hidden (consumers with specific private problems). Consider: Can you identify who the customers are? Can you find them? Are there databases, communities, or channels where they congregate? Or are they scattered and invisible?

**Evaluation question:** Evaluate the CUSTOMER IDENTIFICATION AND DISCOVERY for this startup idea.

**Response options:**
- Highly visible: Customers are easily identifiable through public data, directories, or clear markers
- Reasonably visible: Customers can be identified with modest research or targeting
- Moderately visible: Customers exist in identifiable segments but require effort to find
- Difficult to identify: Customers are fragmented, hidden, or lack clear identifying characteristics
- Nearly invisible: No practical way to identify or find target customers at scale

**Scoring:** Highly visible=1.0, Reasonably visible=0.75, Moderately visible=0.5, Difficult=0.25, Invisible=0.0

---

### Task 5.2: Distribution Channel Availability

**Purpose:** Evaluate whether established distribution channels exist or whether new channels must be created.

**System prompt:** You are an expert at evaluating distribution and go-to-market strategy. Your task is to assess distribution channel availability—whether established channels exist for reaching customers. Some markets have well-worn paths (enterprise software → sales teams, consumer apps → app stores). Others require channel creation from scratch. Consider: How do products reach customers in this market? Are there established channels? Are they accessible to new entrants? Or would distribution require inventing new channels?

**Evaluation question:** Evaluate the DISTRIBUTION CHANNEL AVAILABILITY for this startup idea.

**Response options:**
- Established channels: Well-developed distribution channels exist and are accessible to new entrants
- Available channels: Distribution channels exist; may require investment to access effectively
- Limited channels: Some channels exist but are underdeveloped or have gatekeepers
- Scarce channels: Few viable channels; significant channel development required
- No channels: No established distribution; would need to create channels from scratch

**Scoring:** Established=1.0, Available=0.75, Limited=0.5, Scarce=0.25, None=0.0

---

### Task 5.3: Customer Acquisition Economics

**Purpose:** Evaluate whether customers can be acquired at costs that support a sustainable business.

**System prompt:** You are an expert at evaluating unit economics and customer acquisition. Your task is to assess customer acquisition cost dynamics—whether customers can be acquired at costs sustainable relative to their lifetime value. Ideas with inherently high CAC relative to LTV face structural challenges. Consider: What does it cost to acquire a customer in this market? Are there efficient acquisition channels? Does the product support CAC through word-of-mouth or virality? Or is every customer expensive to acquire?

**Evaluation question:** Evaluate the CUSTOMER ACQUISITION ECONOMICS for this startup idea.

**Response options:**
- Excellent economics: Low CAC with high LTV; efficient acquisition with strong retention potential
- Good economics: Reasonable CAC with solid LTV; sustainable unit economics likely
- Moderate economics: CAC and LTV roughly balanced; tight margins on acquisition
- Challenging economics: High CAC relative to expected LTV; unit economics are difficult
- Unsustainable economics: CAC likely exceeds LTV; structurally unprofitable customer acquisition

**Scoring:** Excellent=1.0, Good=0.75, Moderate=0.5, Challenging=0.25, Unsustainable=0.0

---

### Task 5.4: Virality and Network Effect Potential

**Purpose:** Evaluate whether the product has built-in mechanisms for organic growth.

**System prompt:** You are an expert at evaluating growth dynamics. Your task is to assess virality and network effect potential—whether the product can spread organically or create self-reinforcing growth. Products with built-in virality or network effects have dramatically better unit economics than those requiring paid acquisition for every customer. Consider: Does using the product naturally involve sharing with others? Does the product get better as more people use it? Are there inherent word-of-mouth triggers? Or does every customer require direct acquisition?

**Evaluation question:** Evaluate the VIRALITY AND NETWORK EFFECT POTENTIAL for this startup idea.

**Response options:**
- Strong viral/network dynamics: Product inherently spreads through use; powerful network effects create moats
- Moderate viral potential: Product has natural sharing triggers or modest network effects
- Some organic growth: Product may generate word-of-mouth but lacks viral mechanics
- Limited organic growth: Minimal inherent sharing; mostly relies on direct acquisition
- No organic growth: Every customer must be directly acquired; no viral or network dynamics

**Scoring:** Strong=1.0, Moderate=0.75, Some=0.5, Limited=0.25, None=0.0

---

### Task 5.5: Geographic and Regulatory Barriers to Scale

**Purpose:** Evaluate whether the market can be served globally or faces market-by-market barriers.

**System prompt:** You are an expert at evaluating scalability and market access barriers. Your task is to assess geographic and regulatory barriers to scale—whether the business can scale globally or faces market-by-market barriers. Some products can serve the world from day one. Others require local presence, licenses, or relationships in each market. Consider: Can this product be delivered globally from a single location? Are there local regulatory requirements, licensing needs, or operational constraints? Does scaling require replicating the business in each geography?

**Evaluation question:** Evaluate the GEOGRAPHIC AND REGULATORY BARRIERS TO SCALE for this startup idea.

**Response options:**
- No barriers: Product can scale globally without geographic constraints; fully digital delivery
- Minor barriers: Mostly global scalability with minor localization or compliance needs
- Moderate barriers: Some markets accessible remotely, others require local adaptation or presence
- Significant barriers: Each major market requires substantial local investment, licensing, or operations
- Severe barriers: Inherently local business; scaling requires replicating entire operation per market

**Scoring:** No barriers=1.0, Minor=0.75, Moderate=0.5, Significant=0.25, Severe=0.0

---

## Aggregation Logic

The final market viability score is computed by aggregating the pillar scores with weighting that reflects empirical patterns in startup success:

### Pillar Aggregation

**Pillar 1 (Market Size and Growth):** Average of Tasks 1.1, 1.2, 1.3 — Weight: 15%
**Pillar 2 (Customer Pain Intensity):** Average of Tasks 2.1, 2.2, 2.3, 2.4 — Weight: 25%
**Pillar 3 (Willingness to Pay):** Average of Tasks 3.1, 3.2, 3.3, 3.4 — Weight: 25%
**Pillar 4 (Market Timing):** Average of Tasks 4.1, 4.2, 4.3, 4.4, 4.5 — Weight: 20%
**Pillar 5 (Market Accessibility):** Average of Tasks 5.1, 5.2, 5.3, 5.4, 5.5 — Weight: 15%

### Weighting Rationale

- **Pain Intensity and Willingness to Pay (50% combined):** These are the most predictive factors. A large, accessible market with no pain or no willingness to pay is worthless.
- **Market Timing (20%):** Timing can be make-or-break but is harder to evaluate definitively.
- **Market Size and Accessibility (30% combined):** Important but less predictive than pain/pay; a painful problem customers will pay for can succeed even in smaller or harder-to-reach markets.

### Final Score

The weighted average produces a score in [0, 1] representing intrinsic market viability, where higher scores indicate stronger market potential.
