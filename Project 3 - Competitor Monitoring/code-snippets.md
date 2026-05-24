# Extracted JavaScript Code Nodes

These snippets are pulled from the n8n workflow JSON to make the custom logic easier to review.

## Input Parser

```javascript
// INPUT PARSER - Project 3 Competitor Monitoring
// Extracts category, maps to Wayfair URL, and extracts Amazon + Walmart URLs

const input = $input.first().json.chatInput || '';

// Category definitions with Wayfair URL mapping
const categories = [
  { 
    key: 'area_rug', 
    patterns: ['area rug', 'area rugs'],
    wayfairUrl: 'https://www.wayfair.com/rugs/sb0/area-rugs-c215386.html',
    displayName: 'Area Rugs'
  },
  { 
    key: 'outdoor_rug', 
    patterns: ['outdoor rug', 'outdoor rugs', 'patio rug', 'patio rugs'],
    wayfairUrl: 'https://www.wayfair.com/rugs/sb0/outdoor-rugs-c478542.html',
    displayName: 'Outdoor Rugs'
  },
  { 
    key: 'hallway_runner', 
    patterns: ['hallway runner', 'runner rug', 'hall runner', 'runners', 'hallway runners'],
    wayfairUrl: 'https://www.wayfair.com/rugs/sb0/hallway-runners-c416168.html',
    displayName: 'Hallway Runners'
  },
  { 
    key: 'shag_rug', 
    patterns: ['shag rug', 'shag rugs', 'shaggy rug', 'shaggy rugs'],
    wayfairUrl: 'https://www.wayfair.com/rugs/sb1/shag-area-rugs-c215386-a2959~477552.html',
    displayName: 'Shag Rugs'
  }
];

// Detect category from input
const inputLower = input.toLowerCase();
let detectedCategory = null;

for (const cat of categories) {
  for (const pattern of cat.patterns) {
    if (inputLower.includes(pattern)) {
      detectedCategory = cat;
      break;
    }
  }
  if (detectedCategory) break;
}

// Default to area_rug if no category detected
if (!detectedCategory) {
  detectedCategory = categories[0];
  console.log('No category detected, defaulting to area_rug');
}

// Extract Amazon URLs from input
const amazonRegex = /(https?:\/\/(?:www\.)?amazon\.[a-z.]+\/[^\s]+)/gi;
const amazonUrls = input.match(amazonRegex) || [];

// Classify Amazon URLs into products and collections
const amazonProducts = [];
const amazonCollections = [];

amazonUrls.forEach(url => {
  const cleanUrl = url.trim().replace(/,+$/, '');
  if (/\/dp\/|\/gp\/product\//.test(cleanUrl)) {
    amazonProducts.push(cleanUrl);
  } else if (/\/gp\/bestsellers\/|\/s\?|\/b\//.test(cleanUrl)) {
    amazonCollections.push(cleanUrl);
  }
});

// Extract Walmart URLs from input
const walmartRegex = /(https?:\/\/(?:www\.)?walmart\.com\/[^\s]+)/gi;
const walmartUrls = input.match(walmartRegex) || [];

// Classify Walmart URLs into products and collections
const walmartProducts = [];
const walmartCollections = [];

walmartUrls.forEach(url => {
  const cleanUrl = url.trim().replace(/,+$/, '');
  if (/\/ip\//.test(cleanUrl)) {
    walmartProducts.push(cleanUrl);
  } else if (/\/search\?q=|\/browse\//.test(cleanUrl)) {
    walmartCollections.push(cleanUrl);
  }
});

// Validate input - now includes Walmart
const hasValidInput = amazonProducts.length > 0 || amazonCollections.length > 0 || walmartProducts.length > 0 || walmartCollections.length > 0;

console.log(`Category: ${detectedCategory.displayName}`);
console.log(`Wayfair URL: ${detectedCategory.wayfairUrl}`);
console.log(`Amazon Products: ${amazonProducts.length}, Collections: ${amazonCollections.length}`);
console.log(`Walmart Products: ${walmartProducts.length}, Collections: ${walmartCollections.length}`);

return [{
  json: {
    category: detectedCategory.key,
    categoryDisplayName: detectedCategory.displayName,
    wayfairUrl: detectedCategory.wayfairUrl,
    productUrls: amazonProducts,
    collectionUrls: amazonCollections,
    walmartProductUrls: walmartProducts,
    walmartCollectionUrls: walmartCollections,
    hasValidInput: hasValidInput,
    originalInput: input,
    parsedAt: new Date().toISOString()
  }
}];
```

## Extract Rug Products

```javascript
// Extract products from Wayfair's JSON response structure
const inputData = $input.first().json;

console.log('Input data type:', typeof inputData);
console.log('Input data keys:', Object.keys(inputData));

// Parse JSON if it's a string
let jsonData = inputData.data || inputData.body || inputData;
if (typeof jsonData === 'string') {
  try {
    jsonData = JSON.parse(jsonData);
  } catch (e) {
    return [{ json: { error: 'Failed to parse JSON', message: e.message } }];
  }
}

// Handle array format (like your example)
if (Array.isArray(jsonData)) {
  jsonData = jsonData[0];
}

console.log('Working with data structure:', Object.keys(jsonData));

// Extract products from browse.browse_grid_objects
const products = [];

try {
  const browseData = jsonData.browse;
  if (!browseData || !browseData.browse_grid_objects) {
    return [{ json: { error: 'No browse data found', availableKeys: Object.keys(jsonData) } }];
  }

  const gridObjects = browseData.browse_grid_objects;
  console.log(`Found ${gridObjects.length} products in browse_grid_objects`);

  gridObjects.forEach((item, index) => {
    try {
      // Extract basic product info
      const title = item.product_name || '';
      const manufacturer = item.manufacturer || '';
      const sku = item.sku || '';
      const url = item.url || '';

      // Extract pricing information
      let price = '';
      let listPrice = '';
      let salePrice = '';
      let discountPercent = '';

      if (item.raw_pricing_data && item.raw_pricing_data.pricing) {
        const pricing = item.raw_pricing_data.pricing;
        
        // Get display price
        if (pricing.customerPrice && pricing.customerPrice.display) {
          price = `$${pricing.customerPrice.display.value}`;
          salePrice = price;
        }
        
        // Get list price  
        if (pricing.listPrice && pricing.listPrice.display) {
          listPrice = `$${pricing.listPrice.display.value}`;
        }
        
        // Get discount percentage
        if (item.percent_off_amount) {
          discountPercent = `${item.percent_off_amount}%`;
        }
      }

      // Extract image info - Wayfair CDN URL format:
      // https://assets.wfcdn.com/im/{prefix}/resize-h{H}-w{W}%5Ecompr-r85/{folder}/{ireid}/{product_name}.jpg
      // Note: prefix can be any number (CDN ignores it), folder = first 4 digits of ireid
      let imageUrl = '';
      if (item.image_data && item.image_data.ireid) {
        const ireid = item.image_data.ireid.toString();
        const folder = ireid.substring(0, 4);
        // URL-encode product name: remove special chars, spaces to +
        const productName = (title || 'product').replace(/[^a-zA-Z0-9 ]/g, '').replace(/\s+/g, '+');
        // Extract piid from URL if available
        const piidMatch = url.match(/piid=(\d+)/);
        const piid = piidMatch ? piidMatch[1] : '';
        const filename = piid ? `${productName}-${piid}.jpg` : `${productName}.jpg`;
        imageUrl = `https://assets.wfcdn.com/im/00000001/resize-h600-w600%5Ecompr-r85/${folder}/${ireid}/${filename}`;
      }

      // Extract reviews
      let rating = '';
      let reviewCount = '';
      if (item.average_overall_rating) {
        rating = item.average_overall_rating.toString();
      }
      if (item.review_count) {
        reviewCount = item.review_count.toString();
      }

      // Extract features/materials
      const features = item.features_array || [];
      
      // Extract shipping info
      const freeShipping = item.has_free_shipping || false;
      const shippingText = item.free_ship_text || '';
      
      // Extract size options
      const sizeOptions = item.configured_option_names || [];
      
      // Only add products with meaningful data
      if (title && title.length > 2) {
        products.push({
          title: title,
          manufacturer: manufacturer,
          sku: sku,
          url: url,
          price: price,
          list_price: listPrice,
          sale_price: salePrice,
          discount_percent: discountPercent,
          image_url: imageUrl,
          rating: rating,
          review_count: reviewCount,
          features: features,
          size_options: sizeOptions,
          free_shipping: freeShipping,
          shipping_text: shippingText,
          scraped_at: new Date().toISOString()
        });
      }
    } catch (e) {
      console.log(`Error processing product ${index}:`, e.message);
    }
  });

  console.log(`Successfully extracted ${products.length} products`);
  
} catch (e) {
  console.log('Error processing browse data:', e.message);
  return [{ json: { error: 'Failed to process browse data', message: e.message } }];
}

// Return products or error message
return products.length > 0 
  ? products.map(product => ({ json: product }))
  : [{ json: { message: 'No products found', dataStructure: Object.keys(jsonData) } }];
```

## Create Final JSON

```javascript
// Collect all products and create final JSON structure
const allProducts = $input.all().map(item => item.json);

const finalOutput = {
  scrape_info: {
    source: 'wayfair.com',
    category: 'rugs',
    scraped_at: new Date().toISOString(),
    total_products: allProducts.length,
    source_url: 'https://www.wayfair.com/rugs-pillows-and-throws/sb0/rugs-c215386.html'
  },
  wayfair_products: allProducts
};

console.log(`Final JSON contains ${allProducts.length} products`);

return [{ json: finalOutput }];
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

## Process Walmart Products

```javascript
// Process Walmart Product URLs - split into individual items
const walmartProductUrls = $input.first().json.walmartProductUrls || [];

if (walmartProductUrls.length === 0) {
  return [{ json: { url: null, type: 'no_walmart_products' } }];
}

return walmartProductUrls.map(url => ({ json: { url, type: 'walmart_product' } }));
```

## Parse Walmart Product1

```javascript
// Parse Walmart Product Data
const inputItems = $input.all();
const allProducts = [];

function extractProductData(html) {
  const product = {
    name: null,
    price: null,
    originalPrice: null,
    sizes: [],
    colors: [],
    description: null,
    productId: null,
    source: 'walmart'
  };

  // Extract Product Name
  const nameMatch = html.match(/<h1[^>]*id="main-title"[^>]*>([^<]+)/i);
  if (nameMatch) product.name = nameMatch[1].trim();

  // Extract Current Price
  const priceMatch = html.match(/<span[^>]*itemprop="price"[^>]*>([^<]+)/i);
  if (priceMatch) product.price = priceMatch[1].trim();

  // Extract Original Price (if on sale)
  const originalPriceMatch = html.match(/Was\s*\$([0-9,.]+)/i);
  if (originalPriceMatch) product.originalPrice = `$${originalPriceMatch[1]}`;

  // Extract Sizes with individual prices
  const sizeMatches = [...html.matchAll(/variant-tile-price-text-([^"]+)"[^>]*>\$([0-9,.]+)/g)];
  sizeMatches.forEach(([, size, price]) => {
    product.sizes.push({ size: size.trim(), price: `$${price}` });
  });

  // Extract Colors
  const colorMatches = [...html.matchAll(/aria-label="([^"]+)"[^>]*role="img"/g)];
  colorMatches.forEach(([, color]) => {
    product.colors.push({ color: color.trim() });
  });

  // Extract Description
  const descStart = html.indexOf('<ul>', html.indexOf('About this item'));
  if (descStart !== -1) {
    const descEnd = html.indexOf('</ul>', descStart);
    if (descEnd !== -1) {
      product.description = html.substring(descStart, descEnd)
        .replace(/<[^>]*>/g, ' ')
        .replace(/\s+/g, ' ')
        .trim();
    }
  }

  // Extract Product ID
  const idMatch = html.match(/\/ip\/[^\/]+\/(\d+)/);
  if (idMatch) product.productId = idMatch[1];

  return product;
}

for (let i = 0; i < inputItems.length; i++) {
  const htmlContent = inputItems[i].json.data;
  if (htmlContent && typeof htmlContent === 'string') {
    const productData = extractProductData(htmlContent);
    productData.scraped_at = new Date().toISOString();
    if (productData.name) {
      allProducts.push({ json: productData });
    }
  }
}

return allProducts.length > 0 ? allProducts : [{ json: { error: 'No products parsed' } }];
```

## Process Walmart Collections

```javascript
// Process Walmart Collection URLs - split into individual items
const walmartCollectionUrls = $input.first().json.walmartCollectionUrls || [];

if (walmartCollectionUrls.length === 0) {
  return [{ json: { url: null, type: 'no_walmart_collections' } }];
}

return walmartCollectionUrls.map(url => ({ json: { url, type: 'walmart_collection' } }));
```

## Extract Walmart Links

```javascript
const cheerio = require('cheerio');

const results = [];
const seen = new Set();

const html = $input.first().json.data || '';
if (!html) return [{ json: { url: null, type: 'no_html' } }];

const $ = cheerio.load(html);

// Walmart product cards selector
$('div[data-testid="item-stack"] a[href*="/ip/"]').each((i, el) => {
  const url = $(el).attr('href');
  if (url) {
    const fullUrl = url.startsWith('http') ? url : `https://www.walmart.com${url}`;
    if (!seen.has(fullUrl)) {
      seen.add(fullUrl);
      results.push({ url: fullUrl });
    }
  }
});

// Limit to 10 products
const limited = results.slice(0, 10);

if (limited.length === 0) {
  return [{ json: { url: null, type: 'no_products_found' } }];
}

return limited.map(r => ({ json: r }));
```

## Parse Walmart Product2

```javascript
// Parse Walmart Product Data
const inputItems = $input.all();
const allProducts = [];

function extractProductData(html) {
  const product = {
    name: null,
    price: null,
    originalPrice: null,
    sizes: [],
    colors: [],
    description: null,
    productId: null,
    source: 'walmart'
  };

  // Extract Product Name
  const nameMatch = html.match(/<h1[^>]*id="main-title"[^>]*>([^<]+)/i);
  if (nameMatch) product.name = nameMatch[1].trim();

  // Extract Current Price
  const priceMatch = html.match(/<span[^>]*itemprop="price"[^>]*>([^<]+)/i);
  if (priceMatch) product.price = priceMatch[1].trim();

  // Extract Original Price (if on sale)
  const originalPriceMatch = html.match(/Was\s*\$([0-9,.]+)/i);
  if (originalPriceMatch) product.originalPrice = `$${originalPriceMatch[1]}`;

  // Extract Sizes with individual prices
  const sizeMatches = [...html.matchAll(/variant-tile-price-text-([^"]+)"[^>]*>\$([0-9,.]+)/g)];
  sizeMatches.forEach(([, size, price]) => {
    product.sizes.push({ size: size.trim(), price: `$${price}` });
  });

  // Extract Colors
  const colorMatches = [...html.matchAll(/aria-label="([^"]+)"[^>]*role="img"/g)];
  colorMatches.forEach(([, color]) => {
    product.colors.push({ color: color.trim() });
  });

  // Extract Description
  const descStart = html.indexOf('<ul>', html.indexOf('About this item'));
  if (descStart !== -1) {
    const descEnd = html.indexOf('</ul>', descStart);
    if (descEnd !== -1) {
      product.description = html.substring(descStart, descEnd)
        .replace(/<[^>]*>/g, ' ')
        .replace(/\s+/g, ' ')
        .trim();
    }
  }

  // Extract Product ID
  const idMatch = html.match(/\/ip\/[^\/]+\/(\d+)/);
  if (idMatch) product.productId = idMatch[1];

  return product;
}

for (let i = 0; i < inputItems.length; i++) {
  const htmlContent = inputItems[i].json.data;
  if (htmlContent && typeof htmlContent === 'string') {
    const productData = extractProductData(htmlContent);
    productData.scraped_at = new Date().toISOString();
    if (productData.name) {
      allProducts.push({ json: productData });
    }
  }
}

return allProducts.length > 0 ? allProducts : [{ json: { error: 'No products parsed' } }];
```

## Combine Walmart Products

```javascript
// Combine all Walmart product data
const allItems = $input.all();
let allProducts = [];

for (const item of allItems) {
  if (item.json.name) {
    allProducts.push(item.json);
  }
}

// Deduplicate by productId
const seen = new Set();
const uniqueProducts = allProducts.filter(p => {
  if (!p.productId || seen.has(p.productId)) return false;
  seen.add(p.productId);
  return true;
});

return [{
  json: {
    walmartProducts: uniqueProducts,
    totalProducts: uniqueProducts.length,
    scrapedAt: new Date().toISOString()
  }
}];
```

## Scope Generator

```javascript
// SCOPE GENERATOR - No AI, just JavaScript
// Generates Section 2: Scope of Research

const wayfairData = $('Code').first().json;
const amazonData = $('Combine Amazon Products1').first().json;
let walmartData = {};
try { walmartData = $('Combine Walmart Products').first().json || {}; } catch(e) {}
const inputData = $('Input Parser').first().json;

const category = inputData.categoryDisplayName || 'Rugs';
const amazonProductCount = amazonData.amazonProducts?.length || amazonData.totalProducts || 0;
const wayfairProductCount = wayfairData.wayfair_products?.length || 0;
const walmartProductCount = walmartData.walmartProducts?.length || walmartData.totalProducts || 0;

const scopeHtml = `
<section class="scope-section">
  <h2>Scope of Research</h2>
  <div class="scope-grid">
    <div class="scope-card">
      <h4>Category Analyzed</h4>
      <p class="scope-value">${category}</p>
    </div>
    <div class="scope-card">
      <h4>Competitors Reviewed</h4>
      <ul>
        <li><strong>Amazon</strong> - ${amazonProductCount} products analyzed</li>
        <li><strong>Walmart</strong> - ${walmartProductCount} products analyzed</li>
        <li><strong>Wayfair</strong> - ${wayfairProductCount} products (baseline)</li>
      </ul>
    </div>
    <div class="scope-card">
      <h4>Data Sources</h4>
      <ul>
        <li>Product listings & pricing</li>
        <li>Customer reviews & ratings</li>
        <li>Product features & specifications</li>
      </ul>
    </div>
    <div class="scope-card">
      <h4>Report Generated</h4>
      <p class="scope-value">${new Date().toLocaleDateString('en-US', { year: 'numeric', month: 'long', day: 'numeric' })}</p>
    </div>
  </div>
</section>
`;

return [{
  json: {
    section: 'scope',
    html: scopeHtml,
    metadata: {
      category,
      amazonProductCount,
      walmartProductCount,
      wayfairProductCount,
      generatedAt: new Date().toISOString()
    }
  }
}];
```

## Combine Amazon Products1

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

## Code

```javascript
const data = $input.first().json;
console.log(JSON.stringify(data, null, 2));
return [{ json: data }];
```

## HTML Assembler

```javascript
// HTML ASSEMBLER - Combines all sections into final report

const category = $('Input Parser').first().json.categoryDisplayName || 'Rugs';
const scopeHtml = $('Scope Generator').first().json.html || '';
const execSummary = $('Executive Summary Generator').first().json.output || '';
const amazonAnalysis = $('Amazon Analysis Generator').first().json.output || '';
const comparison = $('Comparison Generator').first().json.output || '';
const pricingWhitespace = $('Pricing & Whitespace Generator').first().json.output || '';
const recommendations = $('Recommendations Generator').first().json.output || '';
const supplierIdentification = $('Supplier Identification Generator').first().json.output || '';

const fullHtml = `<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Competitor Analysis Report - ${category}</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
      :root {
        --primary: #7C3AED;
        --primary-light: #A78BFA;
        --success: #059669;
        --warning: #D97706;
        --danger: #DC2626;
        --gray-50: #F9FAFB;
        --gray-100: #F3F4F6;
        --gray-200: #E5E7EB;
        --gray-500: #6B7280;
        --gray-700: #374151;
        --gray-900: #111827;
      }
      * { box-sizing: border-box; margin: 0; padding: 0; }
      body {
        font-family: 'Inter', -apple-system, sans-serif;
        line-height: 1.6;
        color: var(--gray-700);
        background: var(--gray-50);
        padding: 2rem;
      }
      .report-container {
        max-width: 1200px;
        margin: 0 auto;
        background: white;
        border-radius: 12px;
        box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1);
        overflow: hidden;
      }
      .report-header {
        background: linear-gradient(135deg, var(--primary) 0%, #5B21B6 100%);
        color: white;
        padding: 3rem;
        text-align: center;
      }
      .report-header h1 { font-size: 2.5rem; font-weight: 700; margin-bottom: 0.5rem; }
      .report-header .subtitle { opacity: 0.9; font-size: 1.1rem; }
      .report-content { padding: 2rem 3rem; }
      section { margin-bottom: 3rem; padding-bottom: 2rem; border-bottom: 1px solid var(--gray-200); }
      section:last-child { border-bottom: none; }
      h2 { color: var(--gray-900); font-size: 1.75rem; font-weight: 600; margin-bottom: 1.5rem; padding-bottom: 0.5rem; border-bottom: 3px solid var(--primary); display: inline-block; }
      h3 { color: var(--gray-700); font-size: 1.25rem; font-weight: 600; margin: 1.5rem 0 1rem; }
      h4 { color: var(--gray-700); font-size: 1rem; font-weight: 600; margin-bottom: 0.5rem; }

      /* Scope & Stats Grid */
      .scope-grid, .stats-grid, .profile-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 1.5rem; margin: 1rem 0; }
      .scope-card, .stat-card, .profile-card {
        background: var(--gray-50);
        padding: 1.5rem;
        border-radius: 8px;
        border: 1px solid var(--gray-200);
      }
      .scope-value, .stat-value { font-size: 1.5rem; font-weight: 700; color: var(--primary); }
      .stat-label { display: block; font-size: 0.875rem; color: var(--gray-500); margin-top: 0.25rem; }

      /* Executive Summary */
      .summary-hero { background: linear-gradient(135deg, #F3E8FF 0%, #E0E7FF 100%); padding: 2rem; border-radius: 12px; margin-bottom: 1.5rem; }
      .key-insight .label { background: var(--primary); color: white; padding: 0.25rem 0.75rem; border-radius: 4px; font-size: 0.75rem; font-weight: 600; text-transform: uppercase; }
      .key-insight p { font-size: 1.25rem; font-weight: 500; color: var(--gray-900); margin-top: 1rem; }
      .summary-points ul, .feature-analysis ul { list-style: none; }
      .summary-points li, .feature-analysis li { padding: 0.75rem 0; border-bottom: 1px solid var(--gray-100); }

      /* Data Tables */
      .data-table, .comparison-table { width: 100%; border-collapse: collapse; margin: 1rem 0; }
      .data-table th, .comparison-table th { background: var(--gray-100); padding: 1rem; text-align: left; font-weight: 600; }
      .data-table td, .comparison-table td { padding: 1rem; border-bottom: 1px solid var(--gray-200); }
      .data-table a { color: var(--primary); text-decoration: none; font-weight: 500; }
      .data-table a:hover { text-decoration: underline; }

      /* Winner Styling */
      .winner { font-weight: 600; }
      .winner-wayfair, td.winner:contains('Wayfair') { color: var(--success); }
      .winner-amazon, td.winner:contains('Amazon') { color: var(--warning); }
      .winner-walmart { color: #2563EB; }

      /* Pricing Bands - Colored Bars */
      .band-chart { display: flex; gap: 10px; margin: 20px 0; flex-wrap: wrap; }
      .band {
        flex: 1;
        min-width: 150px;
        padding: 20px 15px;
        border-radius: 8px;
        color: white;
        text-align: center;
        font-weight: bold;
        box-shadow: 0 2px 4px rgba(0,0,0,0.1);
      }
      .band span { display: block; }
      .band span:first-child { font-size: 0.9rem; margin-bottom: 8px; opacity: 0.9; }
      .band span:last-child { font-size: 1.1rem; }
      .band.budget { background: linear-gradient(135deg, #e74c3c 0%, #c0392b 100%); }
      .band.mid { background: linear-gradient(135deg, #f39c12 0%, #d68910 100%); }
      .band.premium { background: linear-gradient(135deg, #27ae60 0%, #1e8449 100%); }

      /* Discount Tiers */
      .discount-chart { display: flex; gap: 10px; margin: 20px 0; flex-wrap: wrap; }
      .discount-tier {
        flex: 1;
        min-width: 120px;
        padding: 15px;
        background: var(--gray-100);
        border-radius: 8px;
        text-align: center;
        border: 1px solid var(--gray-200);
      }
      .discount-tier span { display: block; }
      .discount-tier span:first-child { font-size: 0.85rem; color: var(--gray-500); margin-bottom: 5px; }
      .discount-tier span:last-child { font-size: 1.25rem; font-weight: 700; color: var(--primary); }

      /* Opportunity Cards with Priority Colors */
      .opportunity-cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 20px; margin-top: 20px; }
      .opportunity-card, .rec-card {
        background: white;
        border: 1px solid var(--gray-200);
        border-radius: 8px;
        padding: 1.5rem;
        margin-bottom: 1rem;
        box-shadow: 0 2px 4px rgba(0,0,0,0.05);
      }
      .opportunity-card.high-priority { border-left: 4px solid #e74c3c; background-color: #fdf2f2; }
      .opportunity-card.medium-priority { border-left: 4px solid #f39c12; background-color: #fffbf0; }
      .opportunity-card.low-priority { border-left: 4px solid #3498db; background-color: #f0f7ff; }
      .rec-card.priority-high { border-left: 4px solid #e74c3c; background-color: #fdf2f2; }
      .rec-card.priority-medium { border-left: 4px solid #f39c12; background-color: #fffbf0; }
      .rec-card.priority-low { border-left: 4px solid #3498db; background-color: #f0f7ff; }

      /* Priority Badges */
      .priority {
        display: inline-block;
        margin-top: 10px;
        padding: 4px 12px;
        border-radius: 20px;
        font-size: 0.75rem;
        font-weight: 600;
        text-transform: uppercase;
      }
      .high-priority .priority, .priority-high .priority { background-color: #e74c3c; color: white; }
      .medium-priority .priority, .priority-medium .priority { background-color: #f39c12; color: white; }
      .low-priority .priority, .priority-low .priority { background-color: #3498db; color: white; }

      /* Price Gap Heatmap */
      .heatmap { margin-top: 20px; }
      .gap {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 12px 16px;
        margin: 8px 0;
        border-radius: 6px;
        font-weight: 500;
      }
      .gap span:last-child { font-weight: 600; }
      .gap.hot { background-color: #fde8e8; color: #991b1b; }
      .gap.warm { background-color: #fef3c7; color: #92400e; }
      .gap.moderate { background-color: #fef9c3; color: #854d0e; }
      .gap.cool { background-color: #d1fae5; color: #065f46; }
      .gap.open { background-color: #d1fae5; color: #065f46; }

      /* Recommendation Cards */
      .rec-cards { display: grid; gap: 1rem; margin-top: 1rem; }
      .rec-meta { display: flex; gap: 1rem; align-items: center; margin-top: 1rem; padding-top: 1rem; border-top: 1px solid var(--gray-100); }
      .impact { color: var(--gray-500); font-size: 0.875rem; }

      /* Insights Box */
      .insights, .rationale {
        background-color: var(--gray-50);
        padding: 12px 16px;
        border-radius: 6px;
        margin-top: 12px;
        font-size: 0.9rem;
        border-left: 3px solid var(--primary-light);
      }

      /* Footer */
      .report-footer { background: var(--gray-100); padding: 1.5rem 3rem; text-align: center; font-size: 0.875rem; color: var(--gray-500); }
    </style>
</head>
<body>
  <div class="report-container">
    <header class="report-header">
      <h1>Competitor Analysis Report</h1>
      <p class="subtitle">${category} - Wayfair vs Amazon vs Walmart</p>
    </header>
    <main class="report-content">
      ${execSummary}
      ${scopeHtml}
      ${amazonAnalysis}
      ${comparison}
      ${pricingWhitespace}
      ${recommendations}
      ${supplierIdentification}
    </main>
    <footer class="report-footer">
      <p>Generated on ${new Date().toLocaleDateString('en-US', { year: 'numeric', month: 'long', day: 'numeric' })} | Wayfair Competitive Intelligence</p>
    </footer>
  </div>
</body>
</html>`;

return [{
  json: {
    output: fullHtml,
    sections: {
      scope: !!scopeHtml,
      executive: !!execSummary,
      amazon: !!amazonAnalysis,
      comparison: !!comparison,
      pricing: !!pricingWhitespace,
      recommendations: !!recommendations
    },
    generatedAt: new Date().toISOString()
  }
}];
```

## Clean AI Output

```javascript
// === INPUT: Raw LLM output (string) from previous node ===
let html = $input.first().json.output || "";

// 1. Remove Markdown code fences
html = html.replace(/```html|```/g, "").trim();

// 2. Un-escape newlines / tabs / carriage returns and collapse excess whitespace
html = html
  .replace(/\\n/g, "\n")
  .replace(/\\t/g, "\t")
  .replace(/\\r/g, "")
  .replace(/\s{2,}/g, " ")          // multiple spaces → one space
  .replace(/\n\s*\n/g, "\n")        // blank lines → single newline
  .trim();

// 3. Remove any duplicate/malformed wrappers that the LLM might have added
html = html
  .replace(/<\/?(html|body)>/gi, "")   // strip stray <html>/<body>
  .replace(/<!DOCTYPE\s+html?>/gi, "") // strip stray doctype
  .trim();

// 4. Ensure a **single** valid HTML5 skeleton
if (!/<!DOCTYPE\s+html/i.test(html)) {
  html = "<!DOCTYPE html>\n" + html;
}
if (!/<html[\s>]/i.test(html)) {
  html = html.replace(/^/, "<html lang=\"en\">\n");
}
if (!/<body[\s>]/i.test(html)) {
  html = html.replace(/^(.*?)<html[^>]*>/i, "$1<html lang=\"en\"><body>\n");
  html += "\n</body>";
}
if (!/<\/html>/i.test(html)) {
  html += "\n</html>";
}

// 5. Light minify – keep all styles, just remove empty lines between tags
html = html.replace(/>\n\s*</g, "><");

// === OUTPUT: Clean, untouched-style HTML ===
return [{
  json: {
    cleaned_html: html,                     // full readable HTML (preserves all CSS)
    minified_html: html.replace(/\s+/g, " "),// optional one-liner version
    agent_id: 3,
    debug: {
      original_length: ($input.first().json.output || "").length,
      cleaned_length: html.length,
      fences_removed: true,
      wrappers_fixed: true
    }
  }
}];
```

## Download HTML file from Here

```javascript
const text = $input.first().json.minified_html;
const buffer = Buffer.from(text, 'utf8');
const binaryData = {
  data: buffer.toString('base64'),
  mimeType: 'application/octet-stream',
  fileName: 'file.html',
};
items[0].binary = { data: binaryData };
return items;
```

## Store Root ID

```javascript
// Store root folder ID and pass along upload info
const rootFolderId = $input.first().json.id;
const downloadFile = $('Download HTML file from Here').first();
const category = $('Input Parser').first().json.category || 'Unknown';
const binary = downloadFile.binary;

const today = new Date().toISOString().split('T')[0];
const safeCategory = category.replace(/\\s+/g, '_');
const fileName = `P3_Competitor_Report_${safeCategory}.html`;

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
  categoryName = $('Input Parser').first().json.category || 'Unknown';
}
if (!dateFolderName) {
  dateFolderName = new Date().toISOString().split('T')[0];
}

// Build filename
const safeCategory = categoryName.replace(/\s+/g, '_');
const fileName = `P3_Competitor_Report_${safeCategory}.html`;

// Get binary data from Download HTML file from Here
const binary = $('Download HTML file from Here').first().binary;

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
