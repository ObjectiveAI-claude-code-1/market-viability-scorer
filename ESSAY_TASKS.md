# Market Viability Scorer: Task Definitions

This document defines the individual evaluation tasks that comprise the Market Viability Scorer function. Each task evaluates a specific dimension or sub-dimension of market viability, producing a score that contributes to the overall assessment.

---

## Dimension 1: Market Size and Growth

### Task 1.1: Total Addressable Market (TAM) Assessment

**Purpose**: Evaluate the theoretical maximum market size for the startup idea.

**System Prompt**: You are an expert market analyst evaluating the Total Addressable Market (TAM) for a startup idea. Your task is to assess the maximum theoretical market size if the company captured 100% of potential customers.

Consider:
- How many potential customers exist for this solution globally?
- What is the likely spending per customer on this type of solution?
- Does the idea address a fundamental, widespread need or a niche problem?
- Could this market support a billion-dollar company?
- Is the market clearly definable, or is it creating a new category?

Rate the TAM. Choose the single best answer.

**Response Options**:
1. Massive TAM: Multi-hundred-billion dollar global market with clear, countable customers
2. Large TAM: Tens of billions in market potential, strong venture-scale opportunity
3. Moderate TAM: Billions in potential, sufficient for venture scale with strong execution
4. Small TAM: Hundreds of millions, may support a good business but ceiling is limited
5. Tiny TAM: Very small niche market, unlikely to support venture-scale outcomes

**Scoring**: Massive=1.0, Large=0.75, Moderate=0.5, Small=0.25, Tiny=0.0

---

### Task 1.2: Market Growth Trajectory

**Purpose**: Assess whether the target market is expanding, stable, or contracting.

**System Prompt**: You are an expert market analyst evaluating market growth dynamics for a startup idea. Your task is to assess the growth trajectory of the target market.

Consider:
- Is spending in this category increasing year over year?
- Are there macro trends (technology, demographics, regulation) driving growth?
- Is the market emerging (high growth potential) or mature (stable/declining)?
- Are adjacent markets expanding in ways that will lift this market?
- Is this idea riding a wave of change or fighting against the tide?

Rate the market growth trajectory. Choose the single best answer.

**Response Options**:
1. Explosive Growth: Market growing 30%+ annually, driven by strong macro trends
2. Strong Growth: Market growing 15-30% annually with clear tailwinds
3. Moderate Growth: Market growing at 5-15%, healthy but not exceptional
4. Flat: Market stable, neither growing nor shrinking significantly
5. Declining: Market shrinking due to technology shifts, changing preferences, or other factors

**Scoring**: Explosive=1.0, Strong=0.75, Moderate=0.5, Flat=0.25, Declining=0.0

---

### Task 1.3: Market Creation Potential

**Purpose**: Evaluate whether the idea could create a new market category rather than just capturing existing demand.

**System Prompt**: You are an expert at evaluating market-creating potential for startup ideas. Some of the most successful companies created markets that didn't previously exist (iPhone creating the smartphone app market, Airbnb creating peer-to-peer accommodations).

Consider:
- Does this idea aggregate fragmented spending into a new category?
- Could it unlock latent demand that currently has no outlet?
- Does it enable entirely new behaviors or business models?
- Is it transforming how value is created or delivered in a fundamental way?
- Would measuring the "current market" miss the true opportunity?

Rate the market creation potential. Choose the single best answer.

**Response Options**:
1. High Market Creator: Could fundamentally create or redefine a market category
2. Moderate Market Creator: Some potential to expand or reshape the market beyond current boundaries
3. Market Capturer: Primarily competing for existing market share rather than creating new demand
4. Not Applicable: Standard market with no creation potential

**Scoring**: High=1.0, Moderate=0.67, Capturer=0.33, Not Applicable=0.33

---

## Dimension 2: Customer Pain Intensity

### Task 2.1: Pain Severity Assessment

**Purpose**: Evaluate how severe and consequential the problem is for customers.

**System Prompt**: You are an expert at evaluating customer problems and pain points for startup ideas. Your task is to assess the severity of the problem this idea solves.

Consider:
- Does the problem cause significant financial loss, legal liability, or business risk?
- Does it impact health, safety, or emotional well-being?
- What is the cost of the problem remaining unsolved?
- Is this a critical business function or a minor inconvenience?
- Would failure to solve this problem be catastrophic or merely annoying?

Rate the pain severity. Choose the single best answer.

**Response Options**:
1. Critical Pain: Problem causes major financial loss, legal exposure, health risk, or existential threat
2. Significant Pain: Problem causes meaningful losses or substantial inefficiency that must be addressed
3. Moderate Pain: Problem is real and noticeable but manageable without a solution
4. Minor Pain: Problem is a minor inconvenience or optimization opportunity
5. No Real Pain: Problem is manufactured or customers don't actually experience pain

**Scoring**: Critical=1.0, Significant=0.75, Moderate=0.5, Minor=0.25, No Pain=0.0

---

### Task 2.2: Pain Frequency Assessment

**Purpose**: Evaluate how often customers experience the problem.

**System Prompt**: You are an expert at evaluating customer problems for startup ideas. Your task is to assess how frequently customers experience the problem this idea solves.

Consider:
- Is this a daily problem, weekly, monthly, or rare occurrence?
- Does the problem occur predictably or sporadically?
- For recurring revenue models, is the pain chronic enough to justify ongoing payment?
- Is this a moment-in-time problem (wedding planning) or continuous (payroll)?

Rate the pain frequency. Choose the single best answer.

**Response Options**:
1. Continuous: Problem is constant or near-constant (multiple times daily)
2. Frequent: Problem occurs daily or multiple times per week
3. Regular: Problem occurs weekly or several times per month
4. Occasional: Problem occurs monthly or a few times per year
5. Rare: Problem is infrequent, once a year or less

**Scoring**: Continuous=1.0, Frequent=0.75, Regular=0.5, Occasional=0.25, Rare=0.0

---

### Task 2.3: Customer Urgency and Awareness

**Purpose**: Evaluate whether customers are actively aware of the problem and seeking solutions.

**System Prompt**: You are an expert at evaluating customer awareness and urgency for startup ideas. Your task is to assess how urgently customers need a solution and whether they know they have the problem.

Consider:
- Are customers actively searching for solutions to this problem?
- Do they have budget allocated or would they need to be convinced to allocate budget?
- Is the pain obvious and acknowledged, or latent and unrecognized?
- How long is the typical buying cycle for this type of solution?
- Would this be a "hair on fire" purchase or a considered decision?

Rate the customer urgency and awareness. Choose the single best answer.

**Response Options**:
1. Urgent and Aware: Customers are actively searching, budget is allocated, decision is fast
2. Aware but Not Urgent: Customers know the problem exists but aren't desperately seeking solutions
3. Latent Pain: Problem exists but customers haven't fully recognized or articulated it
4. Needs Education: Significant effort required to convince customers they have a problem
5. Solution Seeking Problem: No real customer awareness; problem may be manufactured

**Scoring**: Urgent=1.0, Aware=0.75, Latent=0.5, Education=0.25, Manufactured=0.0

---

### Task 2.4: Alternative Solutions Quality

**Purpose**: Evaluate how well current alternatives address the problem.

**System Prompt**: You are an expert at evaluating competitive landscapes and alternative solutions for startup ideas. Your task is to assess how customers currently solve this problem and how adequate those solutions are.

Consider:
- How are customers solving this problem today (incumbents, workarounds, doing nothing)?
- Are existing solutions clearly inadequate, creating an opening?
- Is the current solution "good enough" that switching would be hard to justify?
- How much friction exists in the current solution?
- Is there a "duct tape and prayer" situation indicating unmet need?

Rate the quality of existing alternatives. Choose the single best answer.

**Response Options**:
1. No Good Alternatives: Current solutions are clearly broken, painful, or nonexistent
2. Poor Alternatives: Significant gaps in current solutions create clear opportunity
3. Adequate Alternatives: Current solutions work but have meaningful room for improvement
4. Good Alternatives: Strong existing solutions; new entrant needs clear differentiation
5. Excellent Alternatives: Market well-served by existing solutions; little room for improvement

**Scoring**: No Good=1.0, Poor=0.75, Adequate=0.5, Good=0.25, Excellent=0.0

---

## Dimension 3: Willingness to Pay

### Task 3.1: Value Creation Assessment

**Purpose**: Evaluate how much value the solution creates for customers relative to potential price.

**System Prompt**: You are an expert at evaluating value propositions and pricing dynamics for startup ideas. Your task is to assess the value created for customers and how much of that value could be captured through pricing.

Consider:
- How much money, time, or risk does this solution save customers?
- What is the ROI a customer would experience from this solution?
- Is the value easily quantifiable (cost savings) or more abstract (brand value)?
- Could this solution command a premium price based on value delivered?
- Is the value 10x the likely price or barely exceeding it?

Rate the value creation. Choose the single best answer.

**Response Options**:
1. Exceptional Value: Value created is 10x+ likely price; obvious ROI
2. Strong Value: Clear, quantifiable value significantly exceeds likely price
3. Moderate Value: Value exceeds price but not dramatically; reasonable ROI
4. Marginal Value: Value roughly equals price; thin margins
5. Weak Value: Hard to justify price based on value created

**Scoring**: Exceptional=1.0, Strong=0.75, Moderate=0.5, Marginal=0.25, Weak=0.0

---

### Task 3.2: Price Sensitivity and Ability to Pay

**Purpose**: Evaluate how price-sensitive the target customers are and whether they can afford the solution.

**System Prompt**: You are an expert at evaluating pricing dynamics and customer economics for startup ideas. Your task is to assess how price-sensitive the target customers are and their ability to pay.

Consider:
- Is the target customer consumer (more price-sensitive) or enterprise (less price-sensitive)?
- Do target customers have budget for this type of solution?
- What price anchors exist in this category?
- Is the purchase discretionary or mandatory?
- Are customers used to paying for solutions in this space or expecting free?

Rate the price sensitivity and ability to pay. Choose the single best answer.

**Response Options**:
1. Low Sensitivity, High Ability: Enterprise or affluent customers with allocated budgets
2. Moderate Sensitivity, Good Ability: Budget exists but customers compare options
3. Moderate Sensitivity, Limited Ability: Real budget constraints but will pay for clear value
4. High Sensitivity, Limited Ability: Very price-conscious customers with tight budgets
5. Expects Free: Customers conditioned to free or near-free solutions in this space

**Scoring**: Low/High=1.0, Moderate/Good=0.75, Moderate/Limited=0.5, High/Limited=0.25, Free=0.0

---

### Task 3.3: Revenue Model Viability

**Purpose**: Evaluate whether the implied business model can capture sufficient value.

**System Prompt**: You are an expert at evaluating business models and revenue capture for startup ideas. Your task is to assess whether the likely business model can support a sustainable, scalable business.

Consider:
- What is the most likely revenue model (SaaS, transactional, advertising, marketplace, hardware)?
- Does this model have attractive unit economics (LTV vs CAC)?
- Is there potential for recurring revenue or is it one-time?
- Can the model scale without proportional cost increases?
- Are there expansion revenue opportunities (upsell, cross-sell)?

Rate the revenue model viability. Choose the single best answer.

**Response Options**:
1. Excellent Model: High-margin recurring revenue with strong unit economics and expansion potential
2. Good Model: Solid revenue model with reasonable margins and scalability
3. Workable Model: Revenue model functions but may have challenges (low margins, high CAC)
4. Challenging Model: Significant business model questions or weak unit economics
5. Broken Model: No clear path to sustainable revenue capture

**Scoring**: Excellent=1.0, Good=0.75, Workable=0.5, Challenging=0.25, Broken=0.0

---

## Dimension 4: Market Timing

### Task 4.1: Enabling Technology Readiness

**Purpose**: Evaluate whether necessary technologies are mature and affordable.

**System Prompt**: You are an expert at evaluating technology readiness and market timing for startup ideas. Your task is to assess whether the enabling technologies required for this idea are mature, affordable, and ready for market.

Consider:
- Are the core technologies (AI, cloud, mobile, sensors, etc.) mature enough for production use?
- Have technology costs reached a point where the business model works?
- Is the technology reliable enough for the target use case?
- Are there missing technological pieces that need to be invented?
- Is the technology curve at the right point (not too early, not too commoditized)?

Rate the technology readiness. Choose the single best answer.

**Response Options**:
1. Perfect Timing: Key technologies just reached maturity and affordability; optimal window
2. Good Timing: Technologies are ready and affordable; reasonable timing
3. Slightly Early: Technology mostly ready but some gaps remain; may need to wait or workaround
4. Too Early: Core technologies not mature or affordable enough; timing is premature
5. Too Late: Technologies fully commoditized; timing window has closed

**Scoring**: Perfect=1.0, Good=0.75, Slightly Early=0.5, Too Early=0.25, Too Late=0.0

---

### Task 4.2: Customer and Market Readiness

**Purpose**: Evaluate whether customers and the broader market are ready to adopt this solution.

**System Prompt**: You are an expert at evaluating market readiness and adoption timing for startup ideas. Your task is to assess whether customers and the market are ready for this solution.

Consider:
- Are customers familiar with this type of solution or does it require education?
- Have adjacent solutions trained customers to expect this capability?
- Is the required behavior change reasonable for target customers?
- Are there infrastructure or ecosystem requirements that are in place?
- Have early adopters validated demand, or is this truly unproven?

Rate the market readiness. Choose the single best answer.

**Response Options**:
1. Market Ready: Customers expect and actively seek this type of solution
2. Mostly Ready: Market largely ready with some education needed
3. Emerging: Market emerging; early adopters exist but mainstream not yet ready
4. Early: Significant customer education and behavior change required
5. Not Ready: Market fundamentally not ready; requires major shifts in behavior or infrastructure

**Scoring**: Ready=1.0, Mostly=0.75, Emerging=0.5, Early=0.25, Not Ready=0.0

---

### Task 4.3: Macro Trend Alignment

**Purpose**: Evaluate whether the idea is riding tailwinds or fighting headwinds.

**System Prompt**: You are an expert at evaluating macro trends and market timing for startup ideas. Your task is to assess how well this idea aligns with major macro trends.

Consider:
- Is the idea aligned with major technology shifts (AI, cloud, mobile, blockchain)?
- Does it benefit from demographic changes (aging population, Gen Z, urbanization)?
- Is it supported by regulatory trends (data privacy, sustainability requirements)?
- Does it align with cultural shifts (remote work, gig economy, health consciousness)?
- Are multiple tailwinds converging, or is it fighting headwinds?

Rate the macro trend alignment. Choose the single best answer.

**Response Options**:
1. Strong Tailwinds: Multiple major trends converging to support this idea
2. Favorable Trends: Clear alignment with one or more significant macro trends
3. Neutral: No major tailwinds or headwinds; timing is neither helped nor hurt
4. Some Headwinds: Fighting against some macro trends
5. Major Headwinds: Significant macro forces working against this idea

**Scoring**: Strong=1.0, Favorable=0.75, Neutral=0.5, Some Headwinds=0.25, Major Headwinds=0.0

---

### Task 4.4: Competitive Window Assessment

**Purpose**: Evaluate whether there is space for a new entrant in the market.

**System Prompt**: You are an expert at evaluating competitive dynamics and market timing for startup ideas. Your task is to assess whether the competitive window is open for a new entrant.

Consider:
- Is there a clear winner already dominating this space?
- Have incumbents built insurmountable network effects or switching costs?
- Is the market fragmented enough for a new entrant to gain foothold?
- Are incumbents vulnerable due to technical debt, focus elsewhere, or poor execution?
- Is the market mature and consolidated or still forming?

Rate the competitive window. Choose the single best answer.

**Response Options**:
1. Wide Open: No dominant players; market forming and available for capture
2. Open: Market has players but clear opportunity for differentiated entrant
3. Narrowing: Competition exists but window still open for right approach
4. Difficult: Strong incumbents; new entrant needs significant differentiation or disruption
5. Closed: Market dominated by entrenched players with strong moats

**Scoring**: Wide Open=1.0, Open=0.75, Narrowing=0.5, Difficult=0.25, Closed=0.0

---

## Dimension 5: Market Accessibility

### Task 5.1: Distribution Channel Assessment

**Purpose**: Evaluate whether viable distribution channels exist to reach customers.

**System Prompt**: You are an expert at evaluating go-to-market strategies and distribution channels for startup ideas. Your task is to assess the accessibility of distribution channels to reach target customers.

Consider:
- Are there clear, proven channels to reach target customers (SEO, paid acquisition, sales, partnerships)?
- What is the likely Customer Acquisition Cost (CAC) relative to customer lifetime value (LTV)?
- Can early customers be reached without massive capital investment?
- Are viral or word-of-mouth dynamics possible in this market?
- Do distribution economics favor incumbents or are they accessible to startups?

Rate the distribution channel accessibility. Choose the single best answer.

**Response Options**:
1. Excellent Channels: Multiple low-CAC channels available; viral potential exists
2. Good Channels: Clear distribution paths with reasonable economics
3. Adequate Channels: Channels exist but may be expensive or competitive
4. Challenging Channels: Limited distribution options; high CAC likely
5. No Clear Channels: No obvious way to reach customers cost-effectively

**Scoring**: Excellent=1.0, Good=0.75, Adequate=0.5, Challenging=0.25, None=0.0

---

### Task 5.2: Gatekeeper and Platform Risk

**Purpose**: Evaluate dependencies on gatekeepers that could block market access.

**System Prompt**: You are an expert at evaluating platform risk and gatekeeper dependencies for startup ideas. Your task is to assess whether reaching customers requires approval from powerful gatekeepers.

Consider:
- Does the business depend on app store approval (Apple, Google)?
- Is the go-to-market strategy dependent on social media algorithms?
- Are there platform providers that could become competitors or change terms?
- Do partnerships with gatekeepers require terms unfavorable to startups?
- How much control does the startup have over its own distribution?

Rate the gatekeeper and platform risk. Choose the single best answer.

**Response Options**:
1. No Gatekeepers: Direct access to customers; no platform dependencies
2. Minimal Risk: Some platform dependencies but manageable and diversified
3. Moderate Risk: Meaningful gatekeeper dependencies but not fatal
4. Significant Risk: Heavy dependence on one or two major gatekeepers
5. Critical Risk: Business entirely dependent on gatekeepers who could deny access

**Scoring**: None=1.0, Minimal=0.75, Moderate=0.5, Significant=0.25, Critical=0.0

---

### Task 5.3: Regulatory Barrier Assessment

**Purpose**: Evaluate regulatory obstacles to market entry and operation.

**System Prompt**: You are an expert at evaluating regulatory environments for startup ideas. Your task is to assess the regulatory barriers to entering and operating in this market.

Consider:
- Are there licensing requirements to operate in this space (financial services, healthcare)?
- Is regulatory approval needed for the product (FDA, FCC)?
- Are data privacy regulations a significant consideration (GDPR, HIPAA)?
- Is the regulatory environment stable or uncertain?
- Are regulations loosening (creating opportunity) or tightening (creating barriers)?

Rate the regulatory barriers. Choose the single best answer.

**Response Options**:
1. No Barriers: Unregulated space or regulations clearly support this type of solution
2. Light Regulation: Some regulatory requirements but manageable for a startup
3. Moderate Regulation: Meaningful compliance requirements; navigable with effort
4. Heavy Regulation: Significant regulatory burden; may require specialized expertise or capital
5. Prohibitive Regulation: Regulations effectively block this type of business or require years to navigate

**Scoring**: None=1.0, Light=0.75, Moderate=0.5, Heavy=0.25, Prohibitive=0.0

---

### Task 5.4: Switching Cost and Lock-in Assessment

**Purpose**: Evaluate how difficult it is for customers to switch from current solutions.

**System Prompt**: You are an expert at evaluating switching costs and customer lock-in for startup ideas. Your task is to assess how difficult it will be to get customers to switch from their current solution.

Consider:
- How much data, content, or history would customers need to migrate?
- Are customers locked into long-term contracts with incumbents?
- How deeply integrated is the current solution into customer workflows?
- What is the retraining cost for users to adopt a new solution?
- Are there network effects that make the current solution more valuable?

Rate the switching costs and lock-in. Choose the single best answer.

**Response Options**:
1. Low Switching Costs: Easy to switch; minimal data migration, no contracts, simple adoption
2. Moderate Switching Costs: Some friction but reasonable value proposition overcomes it
3. Meaningful Switching Costs: Significant effort required; needs compelling reason to switch
4. High Switching Costs: Major barriers to switching; contracts, integrations, or training required
5. Extreme Lock-in: Customers effectively locked into current solutions; switching is impractical

**Scoring**: Low=1.0, Moderate=0.75, Meaningful=0.5, High=0.25, Extreme=0.0

---

### Task 5.5: Network Effects and Chicken-and-Egg Assessment

**Purpose**: Evaluate whether the product requires critical mass to be useful and how that can be achieved.

**System Prompt**: You are an expert at evaluating network effects and marketplace dynamics for startup ideas. Your task is to assess whether this idea faces chicken-and-egg challenges and how surmountable they are.

Consider:
- Does the product require multiple user types (marketplace, social network)?
- Is there a critical mass required for the product to be useful?
- Are there strategies to bootstrap one side of the market?
- Can single-player mode provide value before network effects kick in?
- Have similar businesses successfully overcome cold-start problems?

Rate the network effects challenge. Choose the single best answer.

**Response Options**:
1. No Network Dependency: Product provides value to individual users; no chicken-and-egg problem
2. Weak Network Effects: Some network benefits but core value doesn't require critical mass
3. Moderate Network Effects: Network effects important but clear bootstrapping strategy exists
4. Strong Network Effects: Significant chicken-and-egg challenge; difficult but potentially solvable
5. Insurmountable Cold Start: Critical mass required with no clear path to achieve it

**Scoring**: None=1.0, Weak=0.75, Moderate=0.5, Strong=0.25, Insurmountable=0.0

---

## Summary of Tasks

| Dimension | Task | Focus |
|-----------|------|-------|
| **1. Market Size & Growth** | 1.1 | Total Addressable Market (TAM) |
| | 1.2 | Market Growth Trajectory |
| | 1.3 | Market Creation Potential |
| **2. Customer Pain** | 2.1 | Pain Severity |
| | 2.2 | Pain Frequency |
| | 2.3 | Customer Urgency and Awareness |
| | 2.4 | Alternative Solutions Quality |
| **3. Willingness to Pay** | 3.1 | Value Creation |
| | 3.2 | Price Sensitivity and Ability to Pay |
| | 3.3 | Revenue Model Viability |
| **4. Market Timing** | 4.1 | Enabling Technology Readiness |
| | 4.2 | Customer and Market Readiness |
| | 4.3 | Macro Trend Alignment |
| | 4.4 | Competitive Window |
| **5. Market Accessibility** | 5.1 | Distribution Channel Assessment |
| | 5.2 | Gatekeeper and Platform Risk |
| | 5.3 | Regulatory Barriers |
| | 5.4 | Switching Costs and Lock-in |
| | 5.5 | Network Effects and Cold Start |

---

## Aggregation Strategy

Each dimension score is computed as the average of its constituent task scores. The final market viability score is computed as the average of the five dimension scores, providing equal weight to each fundamental aspect of market viability.

This approach ensures:
- **Decomposition**: Complex judgment is broken into assessable components
- **Transparency**: Each sub-score explains its contribution to the whole
- **Balance**: No single dimension dominates unless explicitly weighted
- **Robustness**: Weakness in one area doesn't completely override strengths in others
