# Market Viability Scorer: A Philosophy of Evaluating Startup Potential

## Introduction

The Market Viability Scorer is an ObjectiveAI scalar function designed to evaluate the intrinsic market potential of a single startup idea. It produces a score between 0 and 1, where 1.0 represents an exceptional market opportunity and 0.0 indicates no viable market exists. This essay explores the philosophical foundations, evaluation dimensions, and nuanced considerations that must guide this function's development.

The challenge of evaluating market viability is fundamentally different from evaluating humor or creative expression. Where joke evaluation deals in subjective human responses, market viability assessment attempts to predict future economic reality. Yet both share a common truth: they require decomposing a complex, seemingly holistic judgment into constituent dimensions that can be systematically evaluated.

## Purpose and Philosophy

### Why Market Viability Matters

Every year, thousands of startups fail not because of bad execution, poor teams, or insufficient funding—but because they targeted markets that could never support their ambitions. The graveyard of startups is filled with brilliantly executed solutions to problems nobody had, or problems too small to sustain a business.

Market viability is the foundation upon which all other startup success is built. A mediocre team attacking an exceptional market will often outperform an exceptional team attacking a mediocre market. As the investor adage goes: "Markets that don't exist don't care how smart you are."

This function serves as an early filter—a first-pass sanity check that can help founders, investors, and accelerators quickly assess whether an idea warrants deeper investigation. It is not meant to replace human judgment but to augment it, providing a consistent, rigorous framework for market assessment.

### The Limits of Prediction

We must acknowledge a fundamental epistemological humility: predicting market success is inherently uncertain. Many of today's most valuable companies were initially dismissed as having no viable market. Airbnb ("strangers won't stay in strangers' homes"), Uber ("why would anyone need this when taxis exist"), and countless others defied expert predictions.

This function therefore does not predict success—it evaluates the *apparent* market opportunity based on the information presented. It assesses viability as currently visible, not the revolutionary potential that may lie beneath a contrarian surface. A low score does not mean an idea is bad; it means the case for market viability is not clearly made.

## Input Specification

### The Nature of Startup Ideas

A startup idea can be expressed in many forms. It might be:

- **A text pitch**: A paragraph or page describing the problem and solution
- **A pitch deck slide**: A visual representation of the value proposition
- **An audio pitch**: A verbal explanation, perhaps from a pitch competition
- **A video demo**: A walkthrough of a product or prototype
- **A composite**: Multiple elements combined to tell a complete story

The function must handle all these modalities, extracting the essential information needed for evaluation: What problem is being solved? For whom? How? Why now? How will customers be reached?

### Information Asymmetry and Inference

Often, startup pitches leave critical information implicit. A function evaluating market viability must be prepared to:

1. **Infer the missing**: If a pitch doesn't explicitly state market size, the function must estimate based on the described customer and problem
2. **Acknowledge uncertainty**: When critical information is absent, the evaluation should reflect this uncertainty
3. **Evaluate what's presented**: The function assesses the idea *as presented*, not the idea the founder might have in their head

This creates an interesting secondary dimension: a pitch that clearly articulates market opportunity will score higher not just because the market is good, but because the founder understands and can communicate market dynamics.

## The Five Dimensions of Market Viability

### 1. Market Size and Growth

#### The Core Question
Is the addressable market large enough to build a venture-scale business, and is it expanding?

#### What This Dimension Measures

**Total Addressable Market (TAM)**: The maximum possible revenue if the company captured 100% of the market. While no company achieves this, TAM indicates the theoretical ceiling.

**Serviceable Addressable Market (SAM)**: The portion of TAM that the company could realistically serve given its business model, geography, and go-to-market approach.

**Serviceable Obtainable Market (SOM)**: The realistic near-term market share the company could capture.

**Growth Trajectory**: Is the market expanding, stable, or contracting? A $1B market growing 40% annually is often more attractive than a $10B market declining 5% annually.

#### Nuanced Considerations

- **Creating new markets**: Some of the best ideas create markets that don't yet exist. This makes them appear to have "no market" when in fact they have unlimited potential. Evaluate whether the idea could *create* demand, not just capture existing demand.

- **Market aggregation**: Some ideas aggregate fragmented spending into a new category. The "market" may not exist as currently measured, but the spending does.

- **Winner-take-all dynamics**: In some markets, being #1 is everything (social networks, marketplaces). In others, many profitable players can coexist (restaurants, consulting). The required market share for success varies.

- **Venture scale vs. viable business**: A $50M market could support an excellent small business but not a venture-backed startup expecting $1B+ outcomes. The function should score for venture viability, not just business viability.

#### Scoring Principles

**High scores (0.8-1.0)**: Large, clearly defined market with strong growth. Multiple billions in TAM with double-digit growth rates. Clear path from niche to expansion.

**Medium scores (0.4-0.7)**: Moderate market size or unclear size with reasonable growth. Potentially sufficient for venture scale if well-executed. Some questions about ceiling.

**Low scores (0.0-0.3)**: Small, niche, or shrinking markets. Difficult to see path to venture-scale outcomes. Market may support a business but not a high-growth startup.

### 2. Customer Pain Intensity

#### The Core Question
Is this solving a problem so acute that customers will urgently seek and pay for a solution?

#### The Painkiller vs. Vitamin Framework

The classic distinction in startup evaluation:

**Painkillers** solve urgent, acute problems. The customer is actively seeking solutions, has budget allocated, and will pay premium prices. Examples: Cybersecurity for companies after a breach, payroll software (you *must* pay employees), emergency repairs.

**Vitamins** are nice-to-have improvements. The customer might benefit but won't die without it. Examples: Productivity tools, most entertainment, optimization software.

The best startups often start as painkillers and become vitamins (or vice versa). Slack started as a painkiller for distributed team communication and became a vitamin/habit.

#### Dimensions of Pain

**Severity**: How bad is the problem? Does it cause financial loss, legal liability, physical harm, emotional distress, or existential risk?

**Frequency**: How often does the customer experience this pain? Daily problems trump annual ones. Chronic beats acute for recurring revenue.

**Awareness**: Does the customer *know* they have this problem? Latent pain is still pain, but the sales cycle will be longer.

**Urgency**: How soon does the problem need solving? "Must solve this quarter" beats "should fix eventually."

**Alternatives**: How are customers solving this today? Bad alternatives suggest opportunity; good alternatives suggest the pain isn't that severe.

#### The "Hair on Fire" Test

Imagine your target customer's hair is on fire. They're running down the street with their head ablaze. Will they stop to buy what you're selling?

- If you're selling fire extinguishers, absolutely.
- If you're selling a slightly better smartphone, probably not.

The function must assess where on this spectrum the idea falls.

#### Scoring Principles

**High scores (0.8-1.0)**: Clear, urgent pain. Customers actively seeking solutions. Problem causes significant loss or risk. Existing solutions are clearly inadequate.

**Medium scores (0.4-0.7)**: Real pain but moderate urgency. Customers acknowledge the problem but aren't desperately seeking solutions. Some reasonable alternatives exist.

**Low scores (0.0-0.3)**: Nice-to-have. Customers not actively seeking solutions. Problem is mild or infrequent. Many good alternatives already exist.

### 3. Willingness to Pay

#### The Core Question
Can this solution command a price that supports a sustainable, scalable business?

#### The Economics of Value Capture

A solution might solve a real problem in a large market, but if customers won't pay—or can't pay enough—the business fails. Willingness to pay is where value creation meets value capture.

**Value Created vs. Value Captured**: A solution might save customers $100, but if competitors offer similar solutions for $5, you can only charge $10. The function must assess not just the value created but the *capturable* value.

**Ability to Pay**: Some customer segments have real problems but no budget. Consumers are price-sensitive in ways enterprises are not. Government has budget but bureaucratic procurement. Ability constrains willingness.

**Price Elasticity**: How does demand change with price? Some products can command premium pricing; others are commoditized. The function should assess pricing power.

#### Revenue Model Considerations

Different business models capture value differently:

- **SaaS**: Recurring revenue, but requires ongoing value delivery
- **Transactional**: Pay per use, but revenue less predictable
- **Advertising**: Free to users, but requires massive scale
- **Marketplace**: Takes percentage, but must balance both sides
- **Hardware**: Upfront revenue, but harder to iterate

The function should assess whether the implied business model can capture sufficient value.

#### Anchoring and Comparison

Willingness to pay is relative:
- What do customers pay for alternatives?
- What do they pay in adjacent categories?
- What is the value of their time saved?
- What is the cost of the problem unsolved?

#### Scoring Principles

**High scores (0.8-1.0)**: Clear willingness to pay. Comparable solutions command high prices. Value created vastly exceeds likely price. Strong pricing power.

**Medium scores (0.4-0.7)**: Customers would pay, but price sensitivity exists. Competitive pressure on pricing. Value captured is modest relative to value created.

**Low scores (0.0-0.3)**: Customers expect free or very low prices. Heavy competition commoditizes the offering. Target customers have limited ability to pay.

### 4. Market Timing

#### The Core Question
Is the market ready for this solution now, and is the window of opportunity open?

#### Why Timing Matters

Being too early is indistinguishable from being wrong. Many failed startups were simply ahead of their time:
- Webvan in 1999 (online grocery delivery, 20 years early)
- General Magic in 1990s (smartphone concepts, 15 years early)
- Electric cars in the 1990s (technology not ready)

Conversely, being too late means fighting established competitors with network effects, brand recognition, and economies of scale.

#### Dimensions of Timing

**Enabling Technologies**: Are the necessary technologies mature and affordable? Cloud computing enabled SaaS. Smartphones enabled mobile apps. AI/ML enables new categories today.

**Infrastructure Readiness**: Is supporting infrastructure in place? Mobile payments require smartphones and banking APIs. Autonomous vehicles require sensor costs to fall and regulations to adapt.

**Consumer/Enterprise Readiness**: Are customers ready to adopt? Some technologies require behavior change. Early requires education; later benefits from established expectations.

**Regulatory Environment**: Are regulations permissive or prohibitive? Fintech requires regulatory clarity. Healthcare has compliance requirements. Some markets are opening; others are closing.

**Competitive Window**: Is there space for a new entrant? Too early means market not ready; too late means incumbents dominate.

#### Riding Waves

The best timing catches a wave of change:
- Demographic shifts (aging population, Gen Z coming of age)
- Technology transitions (cloud, mobile, AI)
- Regulatory changes (new data privacy laws, deregulation)
- Economic shifts (remote work, sustainability focus)
- Cultural shifts (gig economy acceptance, health consciousness)

#### Scoring Principles

**High scores (0.8-1.0)**: Perfect timing. Enabling technologies just reached maturity. Market clearly ready. Regulatory environment favorable. Clear wave to ride.

**Medium scores (0.4-0.7)**: Reasonable timing with some questions. Technologies mostly ready but some gaps. Market emerging but not fully established. Some regulatory uncertainty.

**Low scores (0.0-0.3)**: Poor timing. Technologies not mature or too mature (commoditized). Market not ready or already captured. Regulatory barriers significant.

### 5. Market Accessibility

#### The Core Question
Can a startup realistically reach, acquire, and serve these customers?

#### The Go-to-Market Challenge

A large market filled with paying customers who urgently need your solution is worthless if you can't reach them. Market accessibility assesses the practical challenges of customer acquisition and service delivery.

**Distribution Channels**: How will customers find and buy this product?
- Organic/SEO: Long timeline, requires content investment
- Paid acquisition: Requires capital, CAC must justify LTV
- Sales teams: Expensive, but necessary for enterprise
- Partnerships: Depends on partner alignment
- Viral/word-of-mouth: Best but hardest to engineer

**Customer Acquisition Cost (CAC) Dynamics**: Can the startup acquire customers profitably?
- High CAC markets favor well-funded incumbents
- Low CAC markets may be more competitive but accessible
- CAC must be recoverable within reasonable timeframe

#### Gatekeepers and Barriers

**Platform Dependencies**: Does reaching customers require approval from gatekeepers?
- App stores (Apple, Google) can reject or change rules
- Social platforms can change algorithms
- AWS/cloud providers could become competitors

**Regulatory Barriers**: Do regulations limit market access?
- Healthcare requires FDA approval, HIPAA compliance
- Financial services requires licenses
- Some markets require local presence or partnerships

**Incumbent Lock-in**: Are customers locked into existing solutions?
- Switching costs (data migration, retraining)
- Contracts (multi-year enterprise agreements)
- Integration (embedded in workflows)

**Network Effects and Chicken-and-Egg**: Does the product require critical mass to be useful?
- Marketplaces need buyers and sellers
- Social networks need existing users
- Communication tools need counterparties

#### Scoring Principles

**High scores (0.8-1.0)**: Clear path to customers. Multiple viable acquisition channels. Low switching costs. Minimal regulatory barriers. No problematic gatekeepers.

**Medium scores (0.4-0.7)**: Reachable but challenging. Some barriers exist but seem surmountable. Reasonable CAC dynamics. Some switching costs or regulatory requirements.

**Low scores (0.0-0.3)**: Customers hard to reach. Heavy gatekeeper control. Significant regulatory barriers. High switching costs. Chicken-and-egg problems without clear solution.

## Synthesizing the Dimensions

### The Composite Score

Each dimension contributes to overall market viability, but not equally:

**Market Size and Growth**: Foundation. Without sufficient market, nothing else matters.

**Customer Pain Intensity**: Drives demand. Intense pain creates urgency and willingness to act.

**Willingness to Pay**: Enables sustainability. Without adequate revenue potential, the business fails.

**Market Timing**: Multiplier. Good timing amplifies everything; bad timing negates everything.

**Market Accessibility**: Enables capture. An inaccessible market is theoretically large but practically zero.

### Dimension Interactions

The dimensions are not independent:

- **High pain + high willingness to pay**: Obvious fit. Customers in pain are usually willing to pay.
- **Large market + low accessibility**: Misleading. A large inaccessible market is effectively small.
- **Perfect timing + small market**: May indicate a market about to explode... or a niche that will stay niche.
- **Low pain + high timing**: May indicate a vitamin riding a wave—could work if the wave is strong enough.

The function must evaluate each dimension independently while recognizing that the whole is more than the sum of parts.

### Calibration Considerations

What should a score of 0.5 mean? We propose:

- **0.9-1.0**: Exceptional opportunity. Clear, large, growing market with urgent customer need, strong pricing power, perfect timing, and accessible customers. Rare.
- **0.7-0.9**: Strong opportunity. Most dimensions favorable with perhaps one area of concern. Worth pursuing with clear conviction.
- **0.5-0.7**: Moderate opportunity. Real potential but significant questions in one or more dimensions. Worth exploring but requires validation.
- **0.3-0.5**: Weak opportunity. Multiple dimensions concerning. May work but odds are against. Requires either strong conviction or pivot.
- **0.0-0.3**: Poor opportunity. Fundamental market challenges. Would not recommend pursuing in current form.

## Use Cases and Applications

### Investor Screening

Investors reviewing hundreds of pitches need quick initial filters. This function provides consistent first-pass evaluation, flagging ideas that warrant deeper diligence and those that should be declined quickly.

### Founder Self-Assessment

Before investing months or years of life into an idea, founders can stress-test their market thesis. A low score should prompt either deeper market research or a pivot before resources are committed.

### Accelerator Applications

Accelerators evaluating cohort applicants can use this function as one input among many—complementing team assessment, product evaluation, and interview performance.

### Idea Generation Feedback

Teams brainstorming new ideas can quickly evaluate candidates, focusing creative energy on ideas with stronger market foundations.

### Pitch Improvement

By understanding which dimensions are weak, founders can strengthen their pitch—either by doing more market research or by better articulating existing understanding.

## Conclusion

The Market Viability Scorer attempts to systematize what experienced investors and entrepreneurs do intuitively: quickly assess whether an idea has the market fundamentals to succeed. By decomposing market viability into five distinct dimensions—Market Size and Growth, Customer Pain Intensity, Willingness to Pay, Market Timing, and Market Accessibility—the function provides a rigorous, consistent framework for evaluation.

This is not a prediction of success. Execution, team, product quality, competition, luck, and countless other factors determine outcomes. But market viability is a necessary (if not sufficient) condition for startup success. By evaluating this foundation systematically, we hope to help founders, investors, and innovators make better decisions about where to focus their energy and resources.

The function embodies a philosophy: that market assessment, while inherently uncertain, can be made more rigorous; that decomposition into dimensions enables clearer thinking; and that explicit evaluation criteria beat implicit intuition for consistency and fairness. In a world where most startups fail, and many fail for preventable reasons, even marginal improvements in early-stage evaluation can have profound impact.
