# Market Viability Scorer

A scalar function that evaluates the intrinsic market potential of a single startup idea.

## Input Schema

The input is an object with an `idea` field. The `idea` field uses anyOf to accept:
- A string (text pitch or description)
- An image (type: image)
- An audio (type: audio)
- A video (type: video)
- An array of strings and/or multimodal elements (composite pitch)

Example input schema structure:
```json
{
  "type": "object",
  "properties": {
    "idea": {
      "anyOf": [
        {"type": "string"},
        {"type": "image"},
        {"type": "audio"},
        {"type": "video"},
        {"type": "array", "items": {"anyOf": [{"type": "string"}, {"type": "image"}, {"type": "audio"}, {"type": "video"}]}}
      ]
    }
  },
  "required": ["idea"]
}
```

## Output

A scalar score in [0, 1] representing market viability.

## Evaluation Criteria

1. **Market Size and Growth**: Is the addressable market large enough? Is it growing?
2. **Customer Pain Intensity**: Is this a painkiller or vitamin?
3. **Willingness to Pay**: Can the solution command a real price?
4. **Market Timing**: Is the market ready now?
5. **Market Accessibility**: Can a startup reach these customers?