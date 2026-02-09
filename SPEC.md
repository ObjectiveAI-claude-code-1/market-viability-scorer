# Market Viability Scorer

A scalar function that evaluates the intrinsic market potential of a single startup idea.

## Input Schema

The input is an object with an `idea` field that contains a single startup idea. The idea can be:
- A string (text pitch or description)
- An image (pitch deck slide, mockup)
- An audio (audio pitch)
- A video (video pitch or demo)
- An array of the above (composite pitch with multiple parts)

```json
{
  "idea": "An AI-powered personal stylist that uses your existing wardrobe photos to suggest daily outfits and shopping recommendations."
}
```

Or with multimodal:
```json
{
  "idea": { "type": "image", "url": "https://example.com/pitch-deck.jpg" }
}
```

Or composite:
```json
{
  "idea": [
    "A decentralized marketplace for freelance science tutors:",
    { "type": "video", "url": "https://example.com/demo.mp4" },
    "Target market: parents of K-12 students."
  ]
}
```

## Output

A scalar score in [0, 1] representing the idea's market viability, where 1.0 indicates exceptional market opportunity and 0.0 indicates no viable market.

## Evaluation Criteria

Evaluate based on five dimensions:

1. **Market Size and Growth**: Is the addressable market large enough for a venture-scale business? Is it growing?

2. **Customer Pain Intensity**: Is this a "painkiller" (must-have) or "vitamin" (nice-to-have)? How severe and frequent is the pain?

3. **Willingness to Pay**: Can the solution command a price that supports a real business? Can customers afford it?

4. **Market Timing**: Is the market ready now? Are enabling technologies in place? Is it riding a wave or fighting the tide?

5. **Market Accessibility**: Can a startup realistically reach these customers? Are there gatekeepers or regulations blocking access?