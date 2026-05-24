# Extracted JavaScript Code Nodes

These snippets are pulled from the n8n workflow JSON to make the custom logic easier to review.

## Error Response 1

```javascript
// Error Response for invalid input
const input = $input.first().json;

let errorParts = [];

if (!input.hasCategory) {
  errorParts.push('**Category not detected.** Please specify one of:\n- Area Rug\n- Outdoor Rug\n- Hallway Runner\n- Shag Rug');
}

if (!input.hasUrls) {
  errorParts.push('**No Amazon.com URLs found.** Please provide at least one Amazon product or collection URL.');
}

if (input.invalidUrls && input.invalidUrls.length > 0) {
  errorParts.push(`**Note:** ${input.invalidUrls.length} non-US Amazon URL(s) were ignored. Please use amazon.com links only.`);
}

let errorMsg = 'I could not process your request:\n\n' + errorParts.join('\n\n');
errorMsg += '\n\n---\n\n**Example input:**\n';
errorMsg += 'Category: Outdoor Rug\n';
errorMsg += 'https://www.amazon.com/s?k=outdoor+rugs\n';
errorMsg += 'https://www.amazon.com/dp/B08XYZ1234';

return [{ json: { error: true, message: errorMsg } }];
```

## Prepare Collection List

```javascript
// Process Collection URLs - split into individual items
const collectionUrls = $input.first().json.collectionUrls || [];

if (collectionUrls.length === 0) {
  return [{ json: { url: null, type: 'no_collections' } }];
}

return collectionUrls.map(url => ({ json: { url, type: 'collection' } }));
```

## Remove Duplicate Links

```javascript
// Clean and deduplicate product URLs from collection (matching v1 approach)
const links = $input.first().json.product_links || [];

// Remove duplicates from product_links array
const uniqueLinks = [...new Set(links)];

// Add base URL to make complete URLs
const fullUrls = uniqueLinks.map(link => {
  if (link.startsWith('/')) {
    return `https://www.amazon.com${link}`;
  }
  return link;
});

// Limit to 10 products like v1
const limitedUrls = fullUrls.slice(0, 10);

if (limitedUrls.length === 0) {
  return [{ json: { url: null, type: 'no_products_found', source: 'collection' } }];
}

// Split URLs into individual items for processing one by one
return limitedUrls.map(url => ({ json: { url, type: 'product', source: 'collection' } }));
```

## Read Item Details

```javascript
// Parse Amazon Product Data using Cheerio
const cheerio = require('cheerio');
const results = [];

for (const item of $input.all()) {
  try {
    // Handle both full response format and regular format
    let html = item.json.body || item.json.data || '';
    let url = '';
    
    if (!html) {
      continue;
    }
    
    const $ = cheerio.load(html);
    
    // Extract URL from canonical link in HTML
    const canonicalUrl = $('link[rel="canonical"]').attr('href');
    url = canonicalUrl || 'Amazon Product';
    
    const name = $('#productTitle').text().trim();
    if (!name) continue;
    
    const price = $('span.a-price span.a-price-whole').first().text().trim();
    
    const details = [];
    $('#feature-bullets ul.a-unordered-list li span.a-list-item').each((i, el) => {
      const text = $(el).text().trim();
      if (text && text.length > 0) {
        details.push(text);
      }
    });
    
    const pattern = $('#inline-twister-expanded-dimension-text-pattern_name').text().trim();
    
    results.push({
      url,
      name,
      price,
      details,
      pattern,
      scraped_at: new Date().toISOString()
    });
  } catch (error) {
    console.error('Error processing item:', error);
  }
}

return [{
  json: {
    products: results,
    total_scraped: results.length,
    successful_scrapes: results.length,
    failed_scrapes: 0,
    batch_scraped_at: new Date().toISOString()
  }
}];
```

## Prepare Direct Links

```javascript
// Process Direct Product URLs - split into individual items
const productUrls = $input.first().json.productUrls || [];

if (productUrls.length === 0) {
  return [{ json: { url: null, type: 'no_products' } }];
}

return productUrls.map(url => ({ json: { url, type: 'direct_product' } }));
```

## Read Direct Item Details

```javascript
// Parse Amazon Product Data using Cheerio
const cheerio = require('cheerio');
const results = [];

for (const item of $input.all()) {
  try {
    // Handle both full response format and regular format
    let html = item.json.body || item.json.data || '';
    let url = '';
    
    if (!html) {
      continue;
    }
    
    const $ = cheerio.load(html);
    
    // Extract URL from canonical link in HTML
    const canonicalUrl = $('link[rel="canonical"]').attr('href');
    url = canonicalUrl || 'Amazon Product';
    
    const name = $('#productTitle').text().trim();
    if (!name) continue;
    
    const price = $('span.a-price span.a-price-whole').first().text().trim();
    
    const details = [];
    $('#feature-bullets ul.a-unordered-list li span.a-list-item').each((i, el) => {
      const text = $(el).text().trim();
      if (text && text.length > 0) {
        details.push(text);
      }
    });
    
    const pattern = $('#inline-twister-expanded-dimension-text-pattern_name').text().trim();
    
    results.push({
      url,
      name,
      price,
      details,
      pattern,
      scraped_at: new Date().toISOString()
    });
  } catch (error) {
    console.error('Error processing item:', error);
  }
}

return [{
  json: {
    products: results,
    total_scraped: results.length,
    successful_scrapes: results.length,
    failed_scrapes: 0,
    batch_scraped_at: new Date().toISOString()
  }
}];
```

## Deduplicate + Combine Final Amazon Product List

```javascript
// Combine all Amazon product data
const allItems = $input.all();
let allProducts = [];

for (const item of allItems) {
  if (item.json.products && Array.isArray(item.json.products)) {
    allProducts = allProducts.concat(item.json.products);
  }
}

// Deduplicate by URL
const seen = new Set();
const uniqueProducts = allProducts.filter(p => {
  if (seen.has(p.url)) return false;
  seen.add(p.url);
  return true;
});

return [{
  json: {
    amazonProducts: uniqueProducts,
    totalProducts: uniqueProducts.length,
    scrapedAt: new Date().toISOString()
  }
}];
```

## Merge Image Analysis

```javascript
// Extract captions and hashtags from social data as visual trend signals
  const socialData = $('Merge Social Data').first().json.socialData;

  const instagram = socialData?.instagram || [];
  const pinterest = socialData?.pinterest || [];

  // Combine all captions and hashtags
  const instagramInsights = instagram.map(post => ({
    source: 'instagram',
    caption: post.caption || '',
    hashtags: post.hashtags || [],
    engagement: post.engagement || 0
  }));

  const pinterestInsights = pinterest.map(pin => ({
    source: 'pinterest',
    caption: pin.caption || '',
    hashtags: pin.hashtags || [],
    engagement: pin.engagement || 0
  }));

  const allInsights = [...instagramInsights, ...pinterestInsights];

  // Extract all hashtags for trend analysis
  const allHashtags = allInsights.flatMap(item => item.hashtags);
  const hashtagCounts = {};
  allHashtags.forEach(tag => {
    hashtagCounts[tag] = (hashtagCounts[tag] || 0) + 1;
  });

  // Sort hashtags by frequency
  const topHashtags = Object.entries(hashtagCounts)
    .sort((a, b) => b[1] - a[1])
    .slice(0, 20)
    .map(([tag, count]) => ({ tag, count }));

  // Combine all captions for trend keywords
  const allCaptions = allInsights.map(item => item.caption).join(' ');

  return [{
    json: {
      imageAnalysis: {
        trend_summary: {
          top_hashtags: topHashtags,
          total_posts_analyzed: allInsights.length,
          instagram_count: instagram.length,
          pinterest_count: pinterest.length,
          caption_insights: allCaptions.substring(0, 2000) // Limit length
        },
        source: 'social_captions_and_hashtags'
      },
      socialImages: allInsights,
      analysisSuccess: true,
      reason: 'Using social captions and hashtags for trend analysis'
    }
  }];
```

## Input Parser1

```javascript
// STAGE 1: Input Parser
// Extracts category, Amazon.com URLs, and validates input

const input = $input.first().json.chatInput || '';

// Define valid categories
const categories = [
  { key: 'area_rug', patterns: ['area rug', 'area rugs'] },
  { key: 'outdoor_rug', patterns: ['outdoor rug', 'outdoor rugs', 'patio rug'] },
  { key: 'hallway_runner', patterns: ['hallway runner', 'runner rug', 'hall runner', 'runners'] },
  { key: 'shag_rug', patterns: ['shag rug', 'shag rugs', 'shaggy rug'] }
];

// Find selected category
let selectedCategory = null;
let categoryKey = null;
const lowerInput = input.toLowerCase();

for (const cat of categories) {
  for (const pattern of cat.patterns) {
    if (lowerInput.includes(pattern)) {
      selectedCategory = cat.patterns[0].split(' ').map(w => w.charAt(0).toUpperCase() + w.slice(1)).join(' ');
      categoryKey = cat.key;
      break;
    }
  }
  if (selectedCategory) break;
}

// Extract Amazon.com URLs ONLY (reject other Amazon domains)
const amazonComRegex = /(https?:\/\/(?:www\.)?amazon\.com\/[^\s,]+)/gi;
const allAmazonUrls = input.match(amazonComRegex) || [];

// Check for invalid Amazon domains (for warning)
const invalidAmazonRegex = /(https?:\/\/(?:www\.)?amazon\.(?!com)[a-z.]+\/[^\s,]+)/gi;
const invalidUrls = input.match(invalidAmazonRegex) || [];

// Classify URLs into products vs collections
const productUrls = [];
const collectionUrls = [];

allAmazonUrls.forEach(url => {
  const cleanUrl = url.trim().replace(/,+$/, '');
  
  if (/\/dp\/|\/gp\/product\//.test(cleanUrl)) {
    productUrls.push(cleanUrl);
  } else if (/\/s\?|\/s\/|\/b\/|\/b\?|\/zgbs\//.test(cleanUrl)) {
    collectionUrls.push(cleanUrl);
  }
});

// Extract optional trend focus
const trendFocusMatch = input.match(/focus[:\s]+["']?([^"'\n,]+)["']?/i);
const trendFocus = trendFocusMatch ? trendFocusMatch[1].trim() : null;

// Determine if input is valid
const hasCategory = selectedCategory !== null;
const hasUrls = productUrls.length > 0 || collectionUrls.length > 0;
const isValid = hasCategory && hasUrls;

return [{
  json: {
    rawInput: input,
    selectedCategory: selectedCategory,
    categoryKey: categoryKey,
    productUrls: productUrls,
    collectionUrls: collectionUrls,
    invalidUrls: invalidUrls,
    trendFocus: trendFocus,
    hasCategory: hasCategory,
    hasUrls: hasUrls,
    isValid: isValid,
    timestamp: new Date().toISOString()
  }
}];
```

## Get Category Key1

```javascript
// Get category key for Extern API calls
const categoryKey = $('Input Parser1').first().json.categoryKey;
const selectedCategory = $('Input Parser1').first().json.selectedCategory;

return [{ 
  json: { 
    categoryKey: categoryKey || 'area_rug',
    selectedCategory: selectedCategory || 'Area Rug'
  } 
}];
```

## Remove Invalid Products

```javascript
// Filter products to only those matching the selected category
let output = $input.first().json.output;

// Parse AI output (handle markdown code blocks if present)
if (typeof output === 'string') {
  output = output.replace(/```json\s*/g, '').replace(/```\s*/g, '').trim();
  try {
    output = JSON.parse(output);
  } catch (e) {
    return [{ json: { error: 'Failed to parse classifier output', filteredProducts: [] } }];
  }
}

const classifications = output.classifications || [];
const amazonProducts = $('Deduplicate + Combine Final Amazon Product List').first().json.amazonProducts || [];

// Filter to only matching products
const matchingUrls = new Set(
  classifications
    .filter(c => c.match_status === 'match' && c.confidence !== 'low')
    .map(c => c.url)
);

const filteredProducts = amazonProducts
  .filter(p => matchingUrls.has(p.url))
  .map(p => {
    const classification = classifications.find(c => c.url === p.url);
    return {
      ...p,
      classification_reasoning: classification?.reasoning || ''
    };
  });

return [{
  json: {
    filteredProducts: filteredProducts,
    totalFiltered: filteredProducts.length,
    classificationSummary: output.summary || {}
  }
}];
```

## Save Standardized Data

```javascript
// Parse attribute extraction output
let output = $input.first().json.output;

if (typeof output === 'string') {
  output = output.replace(/```json\s*/g, '').replace(/```\s*/g, '').trim();
  try {
    output = JSON.parse(output);
  } catch (e) {
    return [{ json: { error: 'Failed to parse attributes', attributeData: null } }];
  }
}

return [{
  json: {
    attributeData: output,
    products: output.products || [],
    summary: output.summary || {}
  }
}];
```

## Save Trend List

```javascript
// Parse micro-segment output
let output = $input.first().json.output;

if (typeof output === 'string') {
  output = output.replace(/```json\s*/g, '').replace(/```\s*/g, '').trim();
  try {
    output = JSON.parse(output);
  } catch (e) {
    // Create default segments if parsing fails
    output = {
      micro_segments: [
        {
          name: 'Classic Neutral',
          description: 'Timeless neutral tones with subtle patterns',
          visual_characteristics: ['neutral colors', 'subtle patterns', 'versatile design'],
          color_palette: ['Cream', 'Gray', 'Beige'],
          typical_materials: ['Polyester', 'Polypropylene'],
          target_rooms: ['living room', 'bedroom'],
          price_positioning: 'mid-range',
          trend_signals: ['Based on product data analysis'],
          image_prompt_keywords: ['neutral rug', 'modern interior', 'cozy living room']
        }
      ]
    };
  }
}

const segments = output.micro_segments || [];

return [{
  json: {
    microSegments: segments,
    segmentCount: segments.length
  }
}];
```

## Split Segments for Images

```javascript
// Split micro-segments for individual image generation
const segments = $input.first().json.microSegments || [];

if (segments.length === 0) {
  return [{ json: { segment: null, skip: true } }];
}

return segments.map(segment => ({ json: { segment } }));
```

## Clean Prompt

```javascript
// Clean prompt for Hugging Face API
let inputPrompt = $input.first().json.output || '';
const segmentName = $input.first().json.segment?.name || 'Style';

// Remove line breaks
let cleanPrompt = inputPrompt.split(/\r?\n/).join(' ');

// Remove Markdown formatting
cleanPrompt = cleanPrompt.replace(/\*\*/g, '').replace(/\*/g, '');

// Replace double quotes with single quotes
cleanPrompt = cleanPrompt.replace(/"/g, "'");

// Remove extra whitespace
cleanPrompt = cleanPrompt.replace(/\s+/g, ' ').trim();

// Add quality boosters if not present
if (!cleanPrompt.toLowerCase().includes('professional')) {
  cleanPrompt = 'Professional interior design photography, ' + cleanPrompt;
}
if (!cleanPrompt.toLowerCase().includes('high quality')) {
  cleanPrompt += ', high quality, detailed textures, natural lighting';
}

return [{
  json: {
    prompt: cleanPrompt,
    segmentName: segmentName
  }
}];
```

## Encode to Base

```javascript
// Encode image to base64 for HTML embedding
const item = $input.first();
const segmentName = item.json.segmentName || 'Style';

// Check if we have binary data
if (item.binary && item.binary.data) {
  return [{
    json: {
      segmentName: segmentName,
      base64Image: item.binary.data.data,
      mimeType: item.binary.data.mimeType || 'image/png',
      hasImage: true
    }
  }];
}

// No image generated
return [{
  json: {
    segmentName: segmentName,
    base64Image: null,
    mimeType: null,
    hasImage: false,
    error: 'Image generation did not return binary data'
  }
}];
```

## Merge Social Data

```javascript
// Merge all social data from Extern API (with image support)
let instagram = { items: [] };
let pinterest = { items: [] };
let blogs = { items: [] };

try {
  instagram = $('Fetch Instagram').first().json || { items: [] };
} catch (e) { instagram = { items: [] }; }

try {
  pinterest = $('Fetch Pinterest').first().json || { items: [] };
} catch (e) { pinterest = { items: [] }; }

try {
  blogs = $('Fetch Blogs').first().json || { items: [] };
} catch (e) { blogs = { items: [] }; }

// Extract images for analysis (limit to 2-3 per source)
const extractImages = (items, source, limit = 3) => {
  return (items || [])
    .filter(item => item.image_base64)
    .slice(0, limit)
    .map(item => ({
      source: source,
      id: item.id,
      caption: item.caption || '',
      image_base64: item.image_base64,
      mime_type: item.image_mime_type || 'image/jpeg'
    }));
};

const socialImages = [
  ...extractImages(instagram.items, 'instagram', 3),
  ...extractImages(pinterest.items, 'pinterest', 3)
];

return [{
  json: {
    socialData: {
      instagram: instagram.items || [],
      pinterest: pinterest.items || [],
      blogs: blogs.items || []
    },
    socialImages: socialImages,
    totalSocialItems: (instagram.items?.length || 0) + (pinterest.items?.length || 0) + (blogs.items?.length || 0),
    totalSocialImages: socialImages.length,
    externApiStatus: {
      instagram: instagram.items?.length > 0 ? 'success' : 'empty_or_failed',
      pinterest: pinterest.items?.length > 0 ? 'success' : 'empty_or_failed',
      blogs: blogs.items?.length > 0 ? 'success' : 'empty_or_failed'
    }
  }
}];
```

## Collect All Images

```javascript
// Collect all generated images
const allImages = $input.all().map(item => ({
  segmentName: item.json.segmentName,
  base64Image: item.json.base64Image,
  mimeType: item.json.mimeType || 'image/png',
  hasImage: item.json.hasImage || false
}));

const validImages = allImages.filter(img => img.hasImage && img.base64Image);

return [{
  json: {
    generatedImages: validImages,
    totalImages: validImages.length,
    failedImages: allImages.length - validImages.length
  }
}];
```

## Parse Blog Knowledge

```javascript
// Parse Blog Knowledge output
var output = $input.first().json.output;

if (typeof output === 'string') {
  // Remove markdown code fences
  output = output.replace(/```json\s*/g, '').replace(/```\s*/g, '').trim();
  try {
    output = JSON.parse(output);
  } catch (e) {
    // Fallback structure if parsing fails
    output = {
      materials: { recommendations: [], durability: {}, care_needs: {} },
      sizing: { rules: [] },
      style_insights: { trending: [] },
      buyer_guidance: { quality_indicators: [], considerations: [] },
      care: { maintenance: [] }
    };
  }
}

return [{
  json: {
    blogKnowledge: output,
    extractedAt: new Date().toISOString()
  }
}];
```

## Scope Generator

```javascript
const input = $('Input Parser1').first().json;
const social = $('Merge Social Data1').first().json;
const products = $('Remove Invalid Products').first().json;

const date = new Date().toLocaleDateString();
const category = input.selectedCategory || 'Unknown';
const categoryKey = input.categoryKey || '';
const productCount = products.totalFiltered || 0;
const igCount = (social.socialData && social.socialData.instagram) ? social.socialData.instagram.length : 0;
const pinCount = (social.socialData && social.socialData.pinterest) ? social.socialData.pinterest.length : 0;
const blogCount = (social.socialData && social.socialData.blogs) ? social.socialData.blogs.length : 0;

const html = '<section class="scope-section">' +
  '<h2>Scope of Research</h2>' +
  '<div class="scope-grid">' +
    '<div class="scope-card">' +
      '<div class="scope-icon">📅</div>' +
      '<h4>Timeframe</h4>' +
      '<p>Current market snapshot<br><small>Generated: ' + date + '</small></p>' +
    '</div>' +
    '<div class="scope-card">' +
      '<div class="scope-icon">🌍</div>' +
      '<h4>Market</h4>' +
      '<p>US Residential<br><small>E-commerce focus</small></p>' +
    '</div>' +
    '<div class="scope-card">' +
      '<div class="scope-icon">📊</div>' +
      '<h4>Data Sources</h4>' +
      '<ul>' +
        '<li>Amazon product listings (' + productCount + ' products)</li>' +
        '<li>Instagram trends (' + igCount + ' posts)</li>' +
        '<li>Pinterest boards (' + pinCount + ' pins)</li>' +
        '<li>Industry blogs (' + blogCount + ' articles)</li>' +
      '</ul>' +
    '</div>' +
    '<div class="scope-card">' +
      '<div class="scope-icon">🎯</div>' +
      '<h4>Category Focus</h4>' +
      '<p>' + category + '<br><small>' + categoryKey + '</small></p>' +
    '</div>' +
  '</div>' +
'</section>';

return [{ json: { sectionHtml: html, sectionName: 'scope' } }];
```

## Collect All Sections

```javascript
// Collect all section outputs
const sections = {};

try { sections.executive = $('Executive Summary Generator').first().json.output || ''; } catch(e) { sections.executive = ''; }
try { sections.scope = $('Scope Generator').first().json.sectionHtml || ''; } catch(e) { sections.scope = ''; }
try { sections.market = $('Market Research Generator').first().json.output || ''; } catch(e) { sections.market = ''; }
try { sections.category = $('Category Generator').first().json.output || ''; } catch(e) { sections.category = ''; }
try { sections.attributes = $('Attribute Generator').first().json.output || ''; } catch(e) { sections.attributes = ''; }
try { sections.visual = $('Visual Trends Generator').first().json.output || ''; } catch(e) { sections.visual = ''; }
try { sections.risks = $('Risks Generator').first().json.output || ''; } catch(e) { sections.risks = ''; }
try { sections.recommendations = $('Recommendations Generator').first().json.output || ''; } catch(e) { sections.recommendations = ''; }

// Get metadata
const category = $('Input Parser1').first().json.selectedCategory;
const date = new Date().toLocaleDateString('en-US', { year: 'numeric', month: 'long', day: 'numeric' });

// Get image store
let imageStore = { generatedImages: [], socialRefImages: [] };
try {
  const collectData = $('Collect All Images').first().json;
  imageStore.generatedImages = collectData.generatedImages || [];
  imageStore.socialRefImages = $('Merge Social Data1').first().json.socialImages || [];
} catch(e) {}

return [{
  json: {
    sections,
    metadata: { category, date },
    imageStore
  }
}];
```

## Assemble HTML Report

```javascript
var data = $input.first().json;
var sections = data.sections;
var metadata = data.metadata;
var imageStore = data.imageStore;

// Clean markdown artifacts from AI outputs
function cleanSection(html) {
  if (!html) return '';
  return html
    .replace(/```html\s*/gi, '')
    .replace(/```\s*/gi, '')
    .replace(/\\n/g, '\n')
    .replace(/\\"/g, '"')
    .trim();
}

// Professional CSS - using array join to avoid escaping issues
var cssLines = [
  ':root {',
  '  --primary: #7C3AED;',
  '  --primary-light: #A78BFA;',
  '  --secondary: #1F2937;',
  '  --accent: #F59E0B;',
  '  --success: #10B981;',
  '  --warning: #F59E0B;',
  '  --danger: #EF4444;',
  '  --bg-light: #F9FAFB;',
  '  --bg-card: #FFFFFF;',
  '  --border: #E5E7EB;',
  '  --text: #1F2937;',
  '  --text-light: #6B7280;',
  '}',
  '* { margin: 0; padding: 0; box-sizing: border-box; }',
  'body { font-family: Inter, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif; font-size: 14px; line-height: 1.6; color: var(--text); background: var(--bg-light); }',
  '.report-container { max-width: 1000px; margin: 0 auto; padding: 40px 24px; }',
  '.report-header { background: linear-gradient(135deg, var(--primary) 0%, #5B21B6 100%); color: white; padding: 48px 40px; border-radius: 16px; margin-bottom: 32px; box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1); }',
  '.report-header h1 { font-size: 32px; font-weight: 700; margin-bottom: 8px; }',
  '.report-header .subtitle { font-size: 16px; opacity: 0.9; }',
  '.report-header .meta { margin-top: 16px; font-size: 13px; opacity: 0.8; }',
  'section { background: var(--bg-card); border-radius: 12px; padding: 32px; margin-bottom: 24px; box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1); }',
  'section h2 { font-size: 22px; font-weight: 600; color: var(--secondary); margin-bottom: 24px; padding-bottom: 12px; border-bottom: 2px solid var(--primary-light); }',
  'section h3 { font-size: 16px; font-weight: 600; color: var(--primary); margin: 24px 0 12px 0; }',
  'section h4 { font-size: 14px; font-weight: 600; color: var(--secondary); margin-bottom: 8px; }',
  'p { margin-bottom: 12px; }',
  'ul, ol { margin-left: 20px; margin-bottom: 16px; }',
  'li { margin-bottom: 6px; }',
  '.scope-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 16px; }',
  '.scope-card { background: var(--bg-light); border-radius: 8px; padding: 20px; text-align: center; }',
  '.scope-icon { font-size: 28px; margin-bottom: 12px; }',
  '.scope-card h4 { color: var(--primary); margin-bottom: 8px; }',
  '.scope-card ul { text-align: left; font-size: 13px; margin-left: 16px; }',
  '.summary-hero { background: linear-gradient(135deg, var(--bg-light) 0%, #EDE9FE 100%); border-radius: 12px; padding: 24px; margin-bottom: 24px; }',
  '.key-insight { border-left: 4px solid var(--primary); padding-left: 16px; }',
  '.key-insight .label { font-size: 11px; font-weight: 600; color: var(--primary); text-transform: uppercase; }',
  '.key-insight p { font-size: 18px; font-weight: 500; margin: 8px 0 0 0; }',
  '.profile-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin-top: 16px; }',
  '.profile-card { background: var(--bg-light); padding: 16px; border-radius: 8px; }',
  '.expert-tip { display: flex; gap: 16px; background: linear-gradient(135deg, #FEF3C7 0%, #FDE68A 100%); border-left: 4px solid var(--accent); border-radius: 0 8px 8px 0; padding: 16px; margin: 16px 0; }',
  '.tip-icon { font-size: 24px; }',
  '.tip-content h4 { color: var(--secondary); margin-bottom: 4px; }',
  '.tip-content p { margin: 0; font-size: 13px; }',
  '.segment-cards { display: grid; gap: 20px; }',
  '.segment-card { background: var(--bg-light); border-radius: 12px; padding: 24px; border: 1px solid var(--border); }',
  '.segment-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; }',
  '.segment-badge { font-size: 11px; background: var(--primary-light); color: white; padding: 4px 10px; border-radius: 12px; }',
  '.segment-description { line-height: 1.7; margin-bottom: 16px; }',
  '.segment-meta { display: flex; gap: 16px; font-size: 13px; color: var(--text-light); }',
  '.attribute-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 20px; }',
  '.attribute-card { background: var(--bg-light); padding: 20px; border-radius: 8px; }',
  '.data-bars { margin: 16px 0; }',
  '.data-row { display: flex; align-items: center; margin-bottom: 12px; }',
  '.data-row .label { width: 100px; font-size: 13px; font-weight: 500; }',
  '.data-row .bar-container { flex: 1; height: 8px; background: white; border-radius: 4px; margin: 0 12px; overflow: hidden; }',
  '.data-row .bar { height: 100%; background: linear-gradient(90deg, var(--primary), var(--accent)); border-radius: 4px; }',
  '.data-row .value { width: 40px; text-align: right; font-size: 13px; font-weight: 600; }',
  '.expert-note { font-size: 13px; color: var(--text-light); padding-top: 12px; border-top: 1px solid var(--border); margin-top: 12px; }',
  '.gallery-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 20px; margin: 20px 0; }',
  '.gallery-item { background: var(--bg-light); border-radius: 12px; overflow: hidden; border: 1px solid var(--border); }',
  '.gallery-item img { width: 100%; height: 200px; object-fit: cover; }',
  '.gallery-caption { padding: 12px 16px; font-size: 13px; color: var(--text-light); }',
  '.gallery-item.social { background: #FFF7ED; border-color: #FDBA74; }',
  '.source { display: inline-block; background: #FB923C; color: white; padding: 2px 8px; border-radius: 4px; font-size: 11px; margin-right: 8px; }',
  '.risk-summary { display: flex; gap: 12px; margin-bottom: 20px; }',
  '.risk-summary span { padding: 8px 16px; border-radius: 8px; font-weight: 600; font-size: 13px; }',
  '.risk-high { background: #FEE2E2; color: #DC2626; }',
  '.risk-medium { background: #FEF3C7; color: #D97706; }',
  '.risk-low { background: #D1FAE5; color: #059669; }',
  '.risk-cards { display: grid; gap: 16px; }',
  '.risk-card { border-radius: 8px; padding: 20px; }',
  '.risk-card.risk-high { background: #FEF2F2; border-left: 4px solid var(--danger); }',
  '.risk-card.risk-medium { background: #FFFBEB; border-left: 4px solid var(--warning); }',
  '.risk-card.risk-low { background: #ECFDF5; border-left: 4px solid var(--success); }',
  '.risk-header { display: flex; align-items: center; gap: 12px; margin-bottom: 12px; }',
  '.risk-badge { font-size: 11px; font-weight: 600; padding: 4px 8px; border-radius: 4px; text-transform: uppercase; margin-left: auto; }',
  '.risk-badge.high { background: var(--danger); color: white; }',
  '.risk-badge.medium { background: var(--warning); color: white; }',
  '.risk-badge.low { background: var(--success); color: white; }',
  '.risk-mitigation { font-size: 13px; color: var(--text-light); margin-top: 12px; padding-top: 12px; border-top: 1px solid var(--border); }',
  '.signal-cards { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin: 16px 0; }',
  '.signal-card { background: var(--bg-light); padding: 16px; border-radius: 8px; text-align: center; }',
  '.signal-icon { font-size: 24px; margin-bottom: 8px; }',
  '.rec-list { display: grid; gap: 16px; }',
  '.rec-item { display: flex; gap: 16px; padding: 20px; background: var(--bg-light); border-radius: 8px; }',
  '.rec-number { width: 32px; height: 32px; background: var(--primary); color: white; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: 700; flex-shrink: 0; }',
  '.rec-impact { display: inline-block; margin-top: 8px; font-size: 12px; font-weight: 600; color: var(--success); }',
  '.wins-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }',
  '.win-card { background: linear-gradient(135deg, #ECFDF5 0%, #D1FAE5 100%); border-radius: 8px; padding: 20px; text-align: center; }',
  '.win-icon { font-size: 28px; margin-bottom: 8px; }',
  '.report-footer { text-align: center; padding: 32px; color: var(--text-light); font-size: 12px; }',
  '@media (max-width: 768px) { .profile-grid, .attribute-grid, .signal-cards, .wins-grid { grid-template-columns: 1fr; } .report-header { padding: 32px 24px; } .report-header h1 { font-size: 24px; } }'
];

var CSS = cssLines.join('\n');

// Build final HTML using string concatenation
var html = '<!DOCTYPE html>' +
  '<html lang="en">' +
  '<head>' +
    '<meta charset="UTF-8">' +
    '<meta name="viewport" content="width=device-width, initial-scale=1.0">' +
    '<title>' + metadata.category + ' Trend Report</title>' +
    '<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">' +
    '<style>' + CSS + '</style>' +
  '</head>' +
  '<body>' +
    '<div class="report-container">' +
      '<header class="report-header">' +
        '<h1>' + metadata.category + ' Trend Report</h1>' +
        '<p class="subtitle">Market Intelligence & Trend Analysis</p>' +
        '<p class="meta">Generated: ' + metadata.date + ' | Wayfair Market Trend Discovery Agent v3</p>' +
      '</header>' +
      '<main>' +
        cleanSection(sections.executive) +
        cleanSection(sections.scope) +
        cleanSection(sections.market) +
        cleanSection(sections.category) +
        cleanSection(sections.attributes) +
        cleanSection(sections.visual) +
        cleanSection(sections.risks) +
        cleanSection(sections.recommendations) +
      '</main>' +
      '<footer class="report-footer">' +
        '<p>Wayfair Market Trend Discovery Agent v3.0</p>' +
        '<p>Generated with AI-powered analysis | ' + metadata.date + '</p>' +
      '</footer>' +
    '</div>' +
  '</body>' +
'</html>';

// Inject generated images
var genImages = imageStore.generatedImages || [];
for (var i = 0; i < genImages.length; i++) {
  var img = genImages[i];
  var placeholder = '{{GENERATED_IMAGE_' + i + '}}';
  var base64 = img.base64 || img.base64Image || '';
  if (base64) {
    var dataUrl = 'data:image/png;base64,' + base64;
    html = html.split(placeholder).join(dataUrl);
  }
}

// Inject social images
var socialImages = imageStore.socialRefImages || [];
for (var j = 0; j < socialImages.length; j++) {
  var simg = socialImages[j];
  var splaceholder = '{{SOCIAL_IMAGE_' + j + '}}';
  var smimeType = simg.mime_type || simg.mimeType || 'image/jpeg';
  var sbase64 = simg.image_base64 || simg.base64 || '';
  if (sbase64) {
    var sdataUrl = 'data:' + smimeType + ';base64,' + sbase64;
    html = html.split(splaceholder).join(sdataUrl);
  }
}

// Clean up unmatched placeholders
html = html.replace(/\{\{GENERATED_IMAGE_\d+\}\}/g, '');
html = html.replace(/\{\{SOCIAL_IMAGE_\d+\}\}/g, '');

return [{ json: { cleanedHtml: html } }];
```

## Section Validator1

```javascript
// Validate report sections and check images were injected
const html = $input.first().json.cleanedHtml || '';

const requiredSections = [
  { name: 'Executive Summary', pattern: /executive\s*summary/i },
  { name: 'Scope', pattern: /scope|research/i },
  { name: 'Category', pattern: /category/i },
  { name: 'Attribute', pattern: /attribute|material|size/i },
  { name: 'Risk', pattern: /risk/i },
  { name: 'Demand', pattern: /demand|signal|seo/i }
];

const validation = {
  isValid: true,
  sectionsFound: [],
  sectionsMissing: [],
  warnings: []
};

requiredSections.forEach(section => {
  if (section.pattern.test(html)) {
    validation.sectionsFound.push(section.name);
  } else {
    validation.sectionsMissing.push(section.name);
  }
});

// Check for injected images (both PNG and JPEG)
const pngImages = (html.match(/data:image\/png;base64,/g) || []).length;
const jpegImages = (html.match(/data:image\/jpeg;base64,/g) || []).length;
validation.imageCount = pngImages + jpegImages;

if (validation.imageCount === 0) {
  validation.warnings.push('No images embedded');
}

// Check HTML structure
if (!html.includes('</html>')) {
  validation.warnings.push('HTML may be truncated');
  validation.isValid = false;
}

return [{ json: { cleanedHtml: html, validation } }];
```

## Create Download File1

```javascript
// Create downloadable HTML file
const html = $input.first().json.cleanedHtml || '';
const validation = $input.first().json.validation || {};
const category = $('Input Parser1').first().json.selectedCategory || 'Rug';

// Generate filename
const dateStr = new Date().toISOString().split('T')[0];
const categorySlug = category.toLowerCase().replace(/\s+/g, '_');
const fileName = `${categorySlug}_trend_report_${dateStr}.html`;

// Create binary data for download
const buffer = Buffer.from(html, 'utf8');

return [{
  json: {
    fileName: fileName,
    validation: validation,
    category: category,
    generatedAt: new Date().toISOString()
  },
  binary: {
    data: {
      data: buffer.toString('base64'),
      mimeType: 'text/html',
      fileName: fileName
    }
  }
}];
```

## Store Root ID

```javascript
// Store root folder ID and pass along upload info
const rootFolderId = $input.first().json.id;
const downloadFile = $('Create Download File1').first();
const category = $('Input Parser1').first().json.selectedCategory || 'Unknown';
const binary = downloadFile.binary;

const today = new Date().toISOString().split('T')[0];
const safeCategory = category.replace(/\\s+/g, '_');
const fileName = `P2_Market_Report_${safeCategory}.html`;

return [{
  json: {
    rootFolderId: rootFolderId,
    category: category,
    dateFolderName: today,
    fileName: fileName
  },
  binary: binary
}];
```

## Check Category

```javascript
// Check if category folder exists
const searchResult = $input.first().json;
const prevData = $('Store Root ID').first().json;
const binary = $('Store Root ID').first().binary;

const categoryExists = searchResult.id ? true : false;

return [{
  json: {
    categoryExists: categoryExists,
    categoryFolderId: searchResult.id || null,
    rootFolderId: prevData.rootFolderId,
    category: prevData.category,
    dateFolderName: prevData.dateFolderName,
    fileName: prevData.fileName
  },
  binary: binary
}];
```

## Merge Category

```javascript
// Merge category folder results
const items = $input.all();
let categoryFolderId = null;
let category = '';
let dateFolderName = '';
let fileName = '';
let binary = null;

for (const item of items) {
  const json = item.json;
  
  // From existing category (true branch)
  if (json.categoryFolderId) {
    categoryFolderId = json.categoryFolderId;
  }
  // From created category (false branch) 
  if (json.id && json.name) {
    categoryFolderId = json.id;
  }
  
  if (json.category) category = json.category;
  if (json.dateFolderName) dateFolderName = json.dateFolderName;
  if (json.fileName) fileName = json.fileName;
  if (item.binary) binary = item.binary;
}

// Get from Check Category if needed
if (!category || !dateFolderName || !fileName) {
  const checkData = $('Check Category').first().json;
  category = category || checkData.category;
  dateFolderName = dateFolderName || checkData.dateFolderName;
  fileName = fileName || checkData.fileName;
}
if (!binary) {
  binary = $('Check Category').first().binary;
}

return [{
  json: {
    categoryFolderId,
    category,
    dateFolderName,
    fileName
  },
  binary: binary
}];
```

## Check Date

```javascript
// Check if date folder exists
const searchResult = $input.first().json;
const prevData = $('Merge Category').first().json;
const binary = $('Merge Category').first().binary;

const dateExists = searchResult.id ? true : false;

return [{
  json: {
    dateExists: dateExists,
    dateFolderId: searchResult.id || null,
    categoryFolderId: prevData.categoryFolderId,
    dateFolderName: prevData.dateFolderName,
    fileName: prevData.fileName
  },
  binary: binary
}];

```

## Merge Date

```javascript
// Get date folder ID from either branch
const items = $input.all();

let dateFolderId = null;
let categoryName = '';
let dateFolderName = '';

for (const item of items) {
  // From 'true' branch (date existed)
  if (item.json.dateFolderId) {
    dateFolderId = item.json.dateFolderId;
    categoryName = item.json.categoryName;
    dateFolderName = item.json.dateFolderName;
  }
  // From 'false' branch (date was created)
  if (item.json.id && !item.json.dateExists) {
    dateFolderId = item.json.id;
    dateFolderName = item.json.name;
  }
}

// Fallback
if (!dateFolderId) {
  const firstItem = items[0]?.json;
  dateFolderId = firstItem?.id || firstItem?.dateFolderId;
}

// Get category name from Input Parser if needed
if (!categoryName) {
  categoryName = $('Input Parser1').first().json.selectedCategory || 'Unknown';
}
if (!dateFolderName) {
  dateFolderName = new Date().toISOString().split('T')[0];
}

// Build filename
const safeCategory = categoryName.replace(/\s+/g, '_');
const fileName = `P2_Market_Report_${safeCategory}.html`;

// Get binary data from Create Download File1
const binary = $('Create Download File1').first().binary;

return [{
  json: {
    dateFolderId,
    fileName,
    categoryName,
    dateFolderName
  },
  binary: binary
}];
```
