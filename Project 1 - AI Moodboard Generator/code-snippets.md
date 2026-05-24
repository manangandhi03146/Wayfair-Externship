# Extracted JavaScript Code Nodes

These snippets are pulled from the n8n workflow JSON to make the custom logic easier to review.

## Clean Prompt

```javascript
let inputPrompt = $input.first().json.output;

// 1. Remove line breaks
let cleanPrompt = inputPrompt.split(/\r?\n/).join(" ");

// 2. Remove Markdown (** and * bullets)
cleanPrompt = cleanPrompt.replace(/\*\*/g, "").replace(/\*/g, "");

// 3. Replace double quotes with single quotes
cleanPrompt = cleanPrompt.replace(/"/g, "'");

// 4. Build n8n-compatible return
return [
  {
    json: {
      prompt: cleanPrompt
    }
  }
];
```

## Rename Output File

```javascript
const items = $input.all();

for (const item of items) {
  if (item.binary && item.binary.data) {
    const buffer = await this.helpers.getBinaryDataBuffer(0, 'data');
    item.binary.data = await this.helpers.prepareBinaryData(buffer, 'moodboard.png', 'image/png');
  }
}

return items;
```
