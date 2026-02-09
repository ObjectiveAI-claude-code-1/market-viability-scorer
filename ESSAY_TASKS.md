# Market Viability Scorer: Task Definitions

This document defines the individual evaluation tasks that comprise the Market Viability Scorer function. Each task is a `vector.completion` task that evaluates one specific dimension of market viability. Together, these tasks systematically assess the five pillars defined in ESSAY.md.

---

## Pillar 1: Market Size and Growth

### Task 1.1: Total Addressable Market Scale

**Purpose**: Evaluate the theoretical maximum size of the market opportunity.

**Description**: Assess the scale of the total addressable market (TAM) for this startup idea. Consider how many potential customers could theoretically benefit from this solution if adoption were universal. Evaluate whether the market is measured in billions, hundreds of millions, millions, or thousands of potential customers or dollars. Consider the global scope of the opportunity and whether it addresses a widespread or narrow need.

**Response Options**:
- Massive market (billion-dollar+ TAM, addresses universal or near-universal need)
- Large market (hundred-million-dollar TAM, addresses widespread need across many segments)
- Moderate market (tens of millions TAM, meaningful opportunity within specific sectors)
- Small market (single-digit millions TAM, niche but potentially viable)
- Tiny market (sub-million TAM, hobby-scale opportunity)

---

### Task 1.2: Market Growth Trajectory

**Purpose**: Evaluate whether the market is expanding, stable, or contracting.

**Description**: Assess the growth trajectory of the market this startup idea targets. Consider whether there are secular trends—technological, demographic, regulatory, behavioral—that are accelerating market expansion. Evaluate whether the problem is becoming more prevalent, whether more customers are entering the market, and whether spending in this category is increasing. Distinguish between markets with tailwinds and those facing headwinds.

**Response Options**:
- Rapidly growing (strong secular trends driving 20%+ annual expansion)
- Growing (clear tailwinds with 10-20% annual growth)
- Stable (mature market with low single-digit or flat growth)
- Declining (market is contracting due to obsolescence or shifting needs)

---

## Pillar 2: Customer Pain Intensity

### Task 2.1: Painkiller vs. Vitamin Classification

**Purpose**: Determine whether the solution addresses acute, urgent pain or provides nice-to-have benefits.

**Description**: Classify this startup idea on the painkiller-to-vitamin spectrum. Painkillers address active, acute problems that customers desperately want to solve—they sell themselves because the pain is undeniable. Vitamins provide diffuse, preventive, or incremental benefits that are nice to have but not urgent. Consider whether customers would actively seek this solution or need to be convinced they need it.

**Response Options**:
- Strong painkiller (addresses acute, urgent pain that customers actively try to solve)
- Moderate painkiller (addresses real pain that customers recognize and want to fix)
- Vitamin with benefits (nice-to-have improvement, not addressing urgent pain)
- Pure vitamin (vague, diffuse benefits with no urgency)

---

### Task 2.2: Problem Frequency

**Purpose**: Evaluate how often customers encounter the problem this idea solves.

**Description**: Assess the frequency with which target customers experience the problem this startup addresses. Daily pain creates habitual engagement and recurring need. Weekly or monthly pain creates regular touchpoints. Annual or rare pain creates sporadic demand. Consider whether this is a problem customers face constantly, periodically, or only occasionally.

**Response Options**:
- Constant (daily or continuous problem affecting ongoing operations)
- Frequent (weekly or multiple times per month)
- Periodic (monthly or quarterly occurrence)
- Rare (annual or less frequent)

---

### Task 2.3: Consequence of Inaction

**Purpose**: Evaluate the stakes—what happens if the problem remains unsolved.

**Description**: Assess the magnitude of consequences if target customers do not solve this problem. Consider financial costs (lost revenue, wasted spending, penalties), operational costs (inefficiency, delays, failures), reputational costs (damage to standing, lost trust), and personal costs (stress, time loss, quality of life). Evaluate whether inaction is merely inconvenient or genuinely costly.

**Response Options**:
- Severe consequences (significant financial loss, business failure risk, major personal harm)
- Substantial consequences (meaningful costs, inefficiency, or competitive disadvantage)
- Moderate consequences (noticeable but manageable negative outcomes)
- Minimal consequences (mild inconvenience, easily tolerated)

---

### Task 2.4: Current Alternative Satisfaction

**Purpose**: Evaluate how well existing solutions address the problem.

**Description**: Assess the quality of solutions customers currently use to address this problem. Consider whether customers suffer in silence (suggesting pain may not be severe enough to create a market), use inadequate workarounds (opportunity for improvement), rely on expensive or clunky solutions (opportunity for disruption), or have access to good solutions already (challenging competitive landscape). The worse the current alternatives, the more viable the market opportunity.

**Response Options**:
- No viable alternatives (customers suffer in silence or use terrible workarounds)
- Poor alternatives (existing solutions are expensive, clunky, or deeply unsatisfying)
- Adequate alternatives (functional solutions exist but have clear weaknesses)
- Strong alternatives (good solutions exist; incremental improvement needed at best)

---

## Pillar 3: Willingness to Pay

### Task 3.1: Value Quantifiability

**Purpose**: Evaluate whether the solution's value can be clearly measured and communicated.

**Description**: Assess how quantifiable and demonstrable the value proposition is. Can the benefit be expressed in concrete terms—hours saved, costs reduced, revenue increased, risks avoided? Quantifiable value creates clear ROI calculations and reduces sales friction. Vague, qualitative benefits are harder to sell and command lower prices.

**Response Options**:
- Highly quantifiable (clear metrics: saves X hours, reduces costs by Y%, increases Z)
- Moderately quantifiable (some measurable benefits, some qualitative)
- Qualitative (benefits are real but hard to measure precisely)
- Intangible (value is abstract, emotional, or impossible to quantify)

---

### Task 3.2: Price Precedent and Budget Existence

**Purpose**: Evaluate whether customers already spend money on this category.

**Description**: Assess whether target customers have existing budgets for solutions in this category. Products that fit established spending categories ("we already pay for marketing software") face easier sales than those requiring new budget creation ("we've never paid for this before"). Consider whether comparable solutions command meaningful prices and whether this is a recognized purchasing category.

**Response Options**:
- Strong precedent (customers actively budget for this category, high existing spend)
- Moderate precedent (some spending exists, emerging category)
- Weak precedent (customers occasionally pay, but not a standard budget line)
- No precedent (customers have never paid for this type of solution)

---

### Task 3.3: Price Sensitivity Assessment

**Purpose**: Evaluate how sensitive target customers are to pricing.

**Description**: Assess the price sensitivity of the target customer segment. Enterprise B2B customers, especially for mission-critical or compliance-related solutions, often exhibit low price sensitivity. Consumer markets and commoditized B2B categories typically exhibit high price sensitivity. Consider the customer segment, the criticality of the solution, and the competitive dynamics.

**Response Options**:
- Low sensitivity (customers prioritize value over cost, accept premium pricing)
- Moderate sensitivity (customers compare prices but will pay for clear value)
- High sensitivity (price is a primary decision factor, commoditized market)
- Extreme sensitivity (customers unwilling to pay meaningful amounts, expects free)

---

## Pillar 4: Market Timing

### Task 4.1: Enabling Technology Maturity

**Purpose**: Evaluate whether necessary technologies are mature and affordable.

**Description**: Assess whether the technological infrastructure required for this startup idea has sufficiently matured. Consider whether enabling technologies (platforms, APIs, hardware, connectivity) are readily available, affordable, and reliable. Ideas that depend on immature or nonexistent technology are premature regardless of their merit.

**Response Options**:
- Fully mature (all enabling technologies are commodity, reliable, affordable)
- Mostly mature (key technologies are available with minor gaps)
- Emerging (critical technologies exist but are expensive or unreliable)
- Immature (depends on technologies that don't yet exist or work well)

---

### Task 4.2: Customer Behavioral Readiness

**Purpose**: Evaluate whether customers are psychologically and behaviorally ready for this solution.

**Description**: Assess whether target customers have evolved to be ready for this type of solution. Consider whether necessary behavioral shifts have occurred—do customers have relevant devices, habits, and expectations? Have they been educated about the problem space? Are they psychologically primed to adopt this kind of solution, or would significant behavioral change be required?

**Response Options**:
- Fully ready (customers are primed, educated, and actively seeking solutions)
- Mostly ready (customers are aware and open, minimal education needed)
- Partially ready (some awareness exists but significant education required)
- Not ready (would require major behavioral change or attitude shifts)

---

### Task 4.3: Competitive Landscape Positioning

**Purpose**: Evaluate the market's competitive maturity and saturation.

**Description**: Assess the competitive landscape for this startup idea. Consider whether the market is greenfield (no competitors, but also unvalidated), emerging (some competitors proving demand), contested (multiple players, clear demand), or saturated (dominated by incumbents). Evaluate whether there is room for a new entrant to establish position.

**Response Options**:
- Greenfield (no competitors, first-mover opportunity but unvalidated)
- Emerging (few competitors, growing validation, room to establish position)
- Contested (multiple players, proven demand, differentiation required)
- Saturated (dominated by incumbents, very difficult entry)

---

### Task 4.4: Why Now Assessment

**Purpose**: Evaluate whether there is a compelling reason for this idea to succeed now vs. earlier or later.

**Description**: Assess whether there is a clear "why now" for this startup idea. Consider what has changed recently—technologically, behaviorally, regulatorily, culturally—that makes this the right moment. Ideas with a clear inflection point (new platform, new regulation, cultural shift) have timing advantages. Ideas without a clear "why now" may be too early or facing an unchanged market.

**Response Options**:
- Strong inflection point (clear recent changes make this possible/necessary now)
- Moderate timing advantage (some favorable trends but not decisive)
- Neutral timing (no particular advantage or disadvantage to present moment)
- Poor timing (market is not ready or window has passed)

---

## Pillar 5: Market Accessibility

### Task 5.1: Customer Acquisition Channel Clarity

**Purpose**: Evaluate whether clear, scalable channels exist to reach target customers.

**Description**: Assess the clarity and viability of customer acquisition channels. Consider whether there are identifiable communities, platforms, publications, or events where target customers congregate. Evaluate whether digital channels (SEO, paid ads, social), direct sales, partnerships, or word-of-mouth provide viable paths to scale. Markets where customers are findable and reachable are more accessible.

**Response Options**:
- Highly accessible (clear channels, customers easily findable and reachable)
- Moderately accessible (viable channels exist but require effort to leverage)
- Difficult to access (customers are fragmented, channels unclear or expensive)
- Very difficult (customers are hidden, no clear acquisition path)

---

### Task 5.2: Sales Cycle and Complexity

**Purpose**: Evaluate the length and complexity of the customer acquisition process.

**Description**: Assess the typical sales cycle for this type of solution. Consider whether purchases are self-serve (instant), quick sales (days to weeks), considered purchases (months), or enterprise deals (quarters to years). Evaluate the number of stakeholders involved, approval processes required, and overall complexity. Shorter, simpler sales enable faster iteration and growth.

**Response Options**:
- Self-serve (customer can purchase instantly without human interaction)
- Quick sales (days to weeks, minimal stakeholders)
- Considered purchases (weeks to months, multiple stakeholders)
- Complex enterprise (months to years, many stakeholders and approvals)

---

### Task 5.3: Network Effects and Virality Potential

**Purpose**: Evaluate whether the product has natural mechanisms for organic growth.

**Description**: Assess whether this startup idea has inherent viral or network effect properties. Consider whether the product naturally improves as more people use it (network effects), whether users have incentives to invite others, whether the product is visible to non-users, and whether word-of-mouth is likely. Products with organic growth mechanisms have significant acquisition advantages.

**Response Options**:
- Strong network effects/virality (product inherently spreads, improves with users)
- Moderate organic growth (some sharing incentives, visible to others)
- Weak organic growth (primarily paid/direct acquisition required)
- No organic growth (each customer must be individually acquired)

---

### Task 5.4: Incumbent Entrenchment Level

**Purpose**: Evaluate how deeply rooted existing solutions are in customer workflows.

**Description**: Assess how entrenched incumbent solutions are in the target market. Consider switching costs (technical, financial, organizational), integration depth, data lock-in, training investments, and organizational inertia. Highly entrenched incumbents create significant barriers even when the new solution is superior.

**Response Options**:
- Low entrenchment (easy to switch, minimal lock-in or switching costs)
- Moderate entrenchment (some switching costs but manageable)
- High entrenchment (significant switching costs, deep integrations)
- Very high entrenchment (extreme lock-in, switching is prohibitively difficult)

---

## Holistic Assessment

### Task 6.1: Overall Market Viability

**Purpose**: Provide a holistic assessment of market viability considering all pillars.

**Description**: Provide an overall assessment of the market viability of this startup idea, considering all five pillars together: market size and growth, customer pain intensity, willingness to pay, market timing, and market accessibility. Consider how the pillars interact—a weakness in one may undermine strengths in others. Evaluate whether this represents a viable market opportunity for a startup to pursue.

**Response Options**:
- Exceptional viability (rare alignment across all pillars, outstanding opportunity)
- Strong viability (solid fundamentals across pillars, clear path to market)
- Moderate viability (promising signals but notable gaps to address)
- Weak viability (significant concerns across multiple pillars)
- Poor viability (fundamental issues that would require major pivot)

---

## Task Summary

| Pillar | Task | Dimension Evaluated |
|--------|------|---------------------|
| 1. Market Size | 1.1 | Total Addressable Market Scale |
| 1. Market Size | 1.2 | Market Growth Trajectory |
| 2. Pain Intensity | 2.1 | Painkiller vs. Vitamin Classification |
| 2. Pain Intensity | 2.2 | Problem Frequency |
| 2. Pain Intensity | 2.3 | Consequence of Inaction |
| 2. Pain Intensity | 2.4 | Current Alternative Satisfaction |
| 3. Willingness to Pay | 3.1 | Value Quantifiability |
| 3. Willingness to Pay | 3.2 | Price Precedent and Budget Existence |
| 3. Willingness to Pay | 3.3 | Price Sensitivity Assessment |
| 4. Market Timing | 4.1 | Enabling Technology Maturity |
| 4. Market Timing | 4.2 | Customer Behavioral Readiness |
| 4. Market Timing | 4.3 | Competitive Landscape Positioning |
| 4. Market Timing | 4.4 | Why Now Assessment |
| 5. Accessibility | 5.1 | Customer Acquisition Channel Clarity |
| 5. Accessibility | 5.2 | Sales Cycle and Complexity |
| 5. Accessibility | 5.3 | Network Effects and Virality Potential |
| 5. Accessibility | 5.4 | Incumbent Entrenchment Level |
| 6. Holistic | 6.1 | Overall Market Viability |

**Total Tasks**: 18

Each task contributes to the final scalar score, with tasks weighted according to their importance in determining market viability. The combination of granular pillar-specific evaluations and the holistic assessment ensures both analytical rigor and coherent overall judgment.
