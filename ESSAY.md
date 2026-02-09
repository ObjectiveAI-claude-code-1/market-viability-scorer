# Market Viability Scorer: A Philosophy of Startup Potential

## Introduction

The Market Viability Scorer is an ObjectiveAI scalar function designed to evaluate the intrinsic market potential of a startup idea. It accepts multimodal input—text pitches, images, audio recordings, videos, or any combination thereof—and produces a single scalar value in the range [0, 1] representing the idea's market viability.

This essay explores the philosophical foundations, evaluation criteria, and nuanced considerations that underpin this function. Unlike purely subjective assessments ("I feel like this could work") or overly mechanical checklists, the Market Viability Scorer aims to capture the essential qualities that historically distinguish ideas with genuine market potential from those that, despite their creativity or technical merit, are unlikely to succeed commercially.

## The Nature of Market Viability

Market viability is not about the quality of an idea in isolation. A beautiful solution to a problem nobody has is worthless. A crude solution to a desperate, widespread problem can build empires. Market viability is fundamentally about the *fit* between a proposed offering and the reality of human needs, economic forces, and market dynamics.

We must distinguish market viability from several related but distinct concepts:

- **Technical feasibility**: Can it be built? (Separate concern)
- **Team capability**: Can this team build it? (Separate concern)
- **Investment worthiness**: Is this a good bet for capital? (Depends on viability plus other factors)
- **Social value**: Is this good for the world? (Orthogonal to market viability)

Market viability asks a narrower question: *If this product existed and were executed competently, would there be a market for it?*

## The Five Pillars of Market Viability

### 1. Market Size and Growth

The first pillar concerns the sheer scale of opportunity. Markets differ by orders of magnitude, and this difference matters enormously for viability.

**What we evaluate:**

- **Total Addressable Market (TAM)**: What is the theoretical maximum revenue if 100% of potential customers were captured? We look for signals of a large TAM—evidence that the problem space is broad, that many people or organizations face the challenge being addressed.

- **Serviceable Addressable Market (SAM)**: What portion of TAM can realistically be served given geographic, technical, or regulatory constraints? A global TAM means little if practical barriers constrain reach.

- **Serviceable Obtainable Market (SOM)**: What market share is realistically achievable? This depends on competitive dynamics, go-to-market strategy hints, and positioning.

- **Growth trajectory**: A $1B market growing at 2% annually differs fundamentally from a $100M market growing at 50% annually. We look for evidence of tailwinds—demographic shifts, technological changes, regulatory evolution, cultural movements—that suggest the market is expanding.

- **Market maturity signals**: Is this an emerging market with explosive potential? A mature market with stable dynamics? A declining market where new entrants face structural headwinds?

**Scoring considerations:**

- Large, rapidly growing markets score highest
- Large, stable markets score moderately high
- Small but rapidly growing niche markets score moderately (high ceiling potential)
- Small, static markets score low
- Declining or contracting markets score very low

### 2. Customer Pain Intensity

The second pillar examines whether the problem being solved genuinely hurts. This is the "painkiller vs. vitamin" distinction that venture capitalists obsess over, and rightfully so.

**The pain spectrum:**

At one extreme are *painkillers*—solutions to acute, urgent problems that customers are actively seeking to solve. Someone whose house is on fire will pay almost anything for a fire extinguisher. At the other extreme are *vitamins*—nice-to-have improvements that customers might appreciate but won't prioritize. Most ideas fall somewhere between these poles.

**What we evaluate:**

- **Urgency**: Is this a problem customers are actively trying to solve right now? Or is it something they'll "get around to someday"? High-urgency problems create motivated buyers.

- **Frequency**: How often does the customer encounter this pain? Daily pain accumulates into strong motivation. Annual pain is easier to defer or tolerate.

- **Intensity**: When the pain occurs, how severe is it? Mild annoyance differs from existential threat. We look for language indicating frustration, desperation, or high stakes.

- **Current coping mechanisms**: How are customers solving this problem today? If they're spending significant time, money, or effort on workarounds, that signals real pain. If they're comfortably ignoring the problem, that signals low pain.

- **Emotional weight**: Does this problem create stress, anxiety, fear, or embarrassment? Emotional pain often motivates action more than purely rational calculation.

**Scoring considerations:**

- Critical, urgent, frequent pain with poor current solutions scores highest
- Significant but manageable pain with adequate workarounds scores moderately
- Mild inconvenience or occasional annoyance scores low
- "Solution in search of a problem" scores very low
- Problems that customers don't recognize as problems score zero

### 3. Willingness to Pay

Pain alone is insufficient. The third pillar examines whether customers will actually exchange money for a solution. This is where many technically elegant ideas fail—they solve real problems for people who cannot or will not pay for solutions.

**What we evaluate:**

- **Demonstrated spending**: Are customers already spending money on related solutions? Existing spend proves willingness to pay in the category. Displacement is easier than creation of new budget.

- **Economic value created**: Does the solution generate measurable ROI? For B2B, this means revenue increase, cost reduction, or risk mitigation that can be quantified. Solutions that generate $10 of value for every $1 spent are easy sells.

- **Price anchors**: What reference prices exist in customers' minds? What do competitive or substitute products cost? Price must feel reasonable relative to alternatives and perceived value.

- **Budget authority**: Can the target customer actually allocate budget for this purchase? Consumer spending is discretionary. Enterprise spending requires budget ownership and procurement navigation.

- **Price sensitivity**: How elastic is demand? Premium positioning requires low price sensitivity, which correlates with pain intensity and value creation.

**Scoring considerations:**

- Clear value proposition with demonstrated willingness to pay at sustainable margins scores highest
- Value creation potential with unproven willingness to pay scores moderately
- Modest value proposition competing against free alternatives scores low
- No discernible economic value or targeting customers without spending power scores very low

### 4. Market Timing

The fourth pillar addresses perhaps the most subtle and consequential factor: timing. Ideas that are too early fail because the ecosystem isn't ready. Ideas that are too late fail because entrenched incumbents have locked up the market.

**What we evaluate:**

- **Enabling technology maturity**: Is the required technology sufficiently mature, affordable, and reliable? Many ideas fail because they depend on technologies that are perpetually "five years away." We look for signals that key dependencies are production-ready.

- **Infrastructure readiness**: Does the necessary infrastructure exist? Mobile apps required smartphones and app stores. E-commerce required payment processing and logistics networks. Crypto applications require wallet adoption and fiat on-ramps.

- **Regulatory environment**: Is the regulatory framework clear enough to operate? Uncertainty creates risk. Restrictive regulation creates barriers. Favorable regulation creates tailwinds.

- **Cultural readiness**: Is society ready to adopt this solution? Some ideas require behavioral change that takes generations. Others align with cultural momentum and spread rapidly.

- **Competitive window**: Is there an opening in the market? First-mover advantage exists in some markets but is a myth in others. We look for signals of market receptivity without entrenched dominance.

- **Catalyst events**: Are there recent or imminent events that make this idea newly relevant? Pandemics, regulatory changes, platform shifts, and cultural moments create windows of opportunity.

**Scoring considerations:**

- Perfect timing with mature enablers and clear market opening scores highest
- Slightly early with high-conviction trajectory scores moderately high (optionality value)
- Too early with uncertain timeline scores low
- Too late with entrenched competition scores low
- Fundamentally untimable (dependent on unpredictable breakthroughs) scores very low

### 5. Market Accessibility

The fifth pillar examines whether customers can be reached and served efficiently. A massive market of high-pain, high-willingness-to-pay customers is worthless if you cannot access them.

**What we evaluate:**

- **Customer identification**: Can target customers be identified and found? Some markets are highly visible (public companies, licensed professionals). Others are fragmented and hidden (consumers with specific private problems).

- **Channel availability**: What distribution channels exist? Some markets have established channels (enterprise software → sales teams, consumer apps → app stores). Others require channel creation.

- **Customer acquisition cost dynamics**: What does it cost to acquire a customer? This must be sustainable relative to customer lifetime value. Ideas that inherently have high CAC relative to LTV face structural challenges.

- **Network effects and virality potential**: Can the product spread organically? Products with built-in virality or network effects have dramatically better unit economics than those requiring paid acquisition for every customer.

- **Regulatory barriers to entry**: Are there licenses, certifications, or approvals required to serve this market? These barriers cut both ways—they slow initial entry but protect against competition once crossed.

- **Geographic considerations**: Can the market be served from anywhere? Or are there local presence requirements? Global scalability differs fundamentally from market-by-market expansion.

**Scoring considerations:**

- Easily identifiable customers reachable through established low-cost channels with viral potential scores highest
- Clear customer segments requiring investment in distribution scores moderately
- Fragmented customers requiring expensive, unscalable outreach scores low
- Insurmountable barriers to customer access scores very low

## Multimodal Evaluation Considerations

The Market Viability Scorer accepts input in multiple modalities. Each modality offers different signals:

**Text pitches** provide explicit claims and arguments. We can evaluate the clarity of problem definition, the specificity of market sizing, and the logical coherence of the opportunity narrative.

**Images** (such as pitch decks, product mockups, or market diagrams) provide visual evidence, market data visualizations, and product vision. We evaluate the professionalism of presentation, the credibility of cited data, and the clarity of visual communication.

**Audio** (such as verbal pitches or interviews) provides tonal cues, confidence signals, and the ability to convey nuance through emphasis. We evaluate the coherence of verbal argument and the conviction communicated through speech.

**Video** (such as demo recordings or pitch presentations) combines visual and auditory signals, potentially including product demonstrations that provide evidence of feasibility and user experience quality.

**Composite inputs** allow evaluation of multiple signals together, enabling cross-validation and richer assessment.

## The Scoring Philosophy

This function produces a scalar score in [0, 1]. The semantics of this score:

- **0.0-0.2**: Low viability. Fundamental problems with market size, pain intensity, willingness to pay, timing, or accessibility. Pursuit is inadvisable without significant pivots.

- **0.2-0.4**: Below average viability. Some positive signals but significant concerns in multiple dimensions. Success would require exceptional execution or market changes.

- **0.4-0.6**: Moderate viability. Balanced signals with both strengths and weaknesses. Success is possible but not assured. Typical of most startup ideas.

- **0.6-0.8**: Above average viability. Strong signals across most dimensions with manageable concerns. Ideas in this range merit serious pursuit.

- **0.8-1.0**: High viability. Exceptional alignment across all dimensions. These are rare—ideas where large, growing markets intersect with intense pain, clear willingness to pay, perfect timing, and accessible customers.

The score is explicitly **not** a prediction of success. Execution, team, capital, competition, and luck all matter enormously and are outside the scope of this function. The score measures intrinsic market potential, not outcome probability.

## Evaluation Independence and Aggregation

Each of the five pillars is evaluated independently, then aggregated into a final score. This approach mirrors the structure of the joke-funniness-scorer, which evaluates surprise, timing, cleverness, relatability, and originality separately before aggregation.

Independence matters because the pillars are conceptually distinct. A massive market with no customer pain is fundamentally different from a small market with intense pain. Both might produce moderate overall scores but for entirely different reasons.

The aggregation is weighted to reflect empirical patterns in startup success. While all five pillars matter, pain intensity and willingness to pay tend to be more predictive than raw market size. Timing can be make-or-break. These weightings are encoded in the function's aggregation logic.

## Edge Cases and Limitations

Several edge cases deserve consideration:

- **Platform plays**: Ideas that aim to create new markets or platforms are difficult to evaluate with traditional market sizing. We look for analogies to existing markets and evidence of latent demand.

- **Regulated markets**: Healthcare, finance, and other regulated industries have unique dynamics. High barriers create both obstacles and moats.

- **Consumer vs. enterprise**: B2C and B2B ideas differ in evaluation. Consumer ideas emphasize virality and emotional resonance. Enterprise ideas emphasize ROI and procurement dynamics.

- **Deep tech**: Ideas dependent on breakthrough technology have timing uncertainty that dominates other factors.

This function is limited to market viability. It does not evaluate:

- Technical risk or feasibility
- Team quality or capability
- Capital requirements or funding accessibility
- Competitive moat or defensibility
- Ethical implications or social impact

These limitations are intentional. Market viability is a necessary but insufficient condition for startup success. Separating it from other factors enables clearer reasoning.

## Conclusion

The Market Viability Scorer distills the complex, multidimensional question of market potential into a principled evaluation framework. By decomposing viability into five pillars—market size and growth, customer pain intensity, willingness to pay, market timing, and market accessibility—and evaluating each independently through structured assessment, we produce a score that captures the essential qualities that distinguish commercially viable ideas.

This function serves entrepreneurs seeking honest feedback, investors screening opportunities, and innovators refining their positioning. It encodes hard-won wisdom about what makes markets work, not as rigid rules but as weighted considerations that together illuminate the landscape of opportunity.

The score is a guide, not a verdict. Markets are complex adaptive systems that resist precise prediction. But by systematically evaluating the factors that historically correlate with market success, we provide a foundation for better decision-making about which ideas to pursue, how to position them, and what risks to mitigate.
