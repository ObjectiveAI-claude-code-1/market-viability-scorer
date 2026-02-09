# Market Viability Scorer

A scalar function that evaluates the intrinsic market potential of a single startup idea.

## Input Schema

The input is an object with a single required field called `idea`.

The `idea` field can be:
- A string (plain text pitch)
- An image (schema type: image, values are image_url objects)
- An audio clip (schema type: audio, values are input_audio objects)
- A video (schema type: video, values are video_url objects)
- A composite array containing any mix of the above

Use this exact input schema:
```json
{
  "type": "object",
  "properties": {
    "idea": {
      "anyOf": [
        {"type": "string", "description": "A text pitch."},
        {"type": "image", "description": "An image pitch."},
        {"type": "audio", "description": "An audio pitch."},
        {"type": "video", "description": "A video pitch."},
        {
          "type": "array",
          "description": "A composite pitch with multiple parts.",
          "items": {
            "anyOf": [
              {"type": "string"},
              {"type": "image"},
              {"type": "audio"},
              {"type": "video"}
            ]
          }
        }
      ]
    }
  },
  "required": ["idea"]
}
```

## Output

A scalar score in [0, 1] representing market viability.

## Evaluation Criteria

1. **Market Size and Growth**: Large addressable market? Growing?
2. **Customer Pain Intensity**: Painkiller or vitamin?
3. **Willingness to Pay**: Real price potential?
4. **Market Timing**: Market ready now?
5. **Market Accessibility**: Can reach customers?