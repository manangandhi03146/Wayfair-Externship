# Extracted JavaScript Code Nodes

These snippets are pulled from the n8n workflow JSON to make the custom logic easier to review.

## Extract Files

```javascript
const items = $input.all();
const form = items[0].json;

const category = form['Product Category'] || form.category || 'Area Rug';
const focus = form['Focus Area'] || form.focus || '';

let p2Content = '';
if (form['P2 Market Analysis Report']) {
  const p2Data = form['P2 Market Analysis Report'];
  if (typeof p2Data === 'string') {
    p2Content = p2Data;
  } else if (p2Data.data) {
    p2Content = Buffer.from(p2Data.data, 'base64').toString('utf8');
  }
}

let p3Content = '';
if (form['P3 Competitor Analysis Report']) {
  const p3Data = form['P3 Competitor Analysis Report'];
  if (typeof p3Data === 'string') {
    p3Content = p3Data;
  } else if (p3Data.data) {
    p3Content = Buffer.from(p3Data.data, 'base64').toString('utf8');
  }
}

const stripHtml = (html) => {
  return html
    .replace(/<script[^>]*>[\s\S]*?<\/script>/gi, '')
    .replace(/<style[^>]*>[\s\S]*?<\/style>/gi, '')
    .replace(/<[^>]+>/g, ' ')
    .replace(/\s+/g, ' ')
    .trim();
};

const p2Text = stripHtml(p2Content).slice(0, 15000);
const p3Text = stripHtml(p3Content).slice(0, 15000);

return [{
  json: {
    category,
    focus,
    p2_content: p2Text,
    p3_content: p3Text
  }
}];
```

## Parse Content

```javascript
const input = $input.first().json;
let raw = (input.output || input.text || JSON.stringify(input)).replace(/```json|```/gi, '').trim();

const match = raw.match(/\{[\s\S]*\}/);
if (match) raw = match[0];

const cleanJsonString = (value) => {
  return String(value || '')
    .replace(/[\u0000-\u0019]+/g, ' ')
    .replace(/,\s*([}\]])/g, '$1')
    .trim();
};

let parseStatus = 'ok';
let parseMessage = 'Parsed successfully';
let content = null;
let parseError = null;

try {
  content = JSON.parse(cleanJsonString(raw));
} catch (e) {
  parseStatus = 'warning';
  parseMessage = 'Model output could not be parsed as valid JSON. No placeholder strategy was injected.';
  parseError = e.message;
  content = {
    brand_voice: {
      tone_words: [],
      editorial_guardrails: []
    },
    target_persona: {
      name: 'Needs regeneration',
      profile: 'The AI response did not parse correctly. Re-run the workflow to generate a clean strategy report.',
      needs: [],
      motivations: [],
      barriers: []
    },
    key_metrics: [],
    data_foundation: {
      p2_insights: [],
      p3_insights: []
    },
    executive_summary: 'The AI response could not be parsed into the expected JSON format. This report intentionally avoids filling in sample numbers or fabricated strategy content.',
    strategic_positioning: {
      audience_problem: 'Unavailable due to parse issue',
      wayfair_role: 'Unavailable due to parse issue',
      value_proposition: 'Unavailable due to parse issue',
      proof_points: []
    },
    content_pillars: [],
    content_ideas: [],
    social_captions: {
      instagram: [],
      pinterest: [],
      facebook: [],
      tiktok: []
    },
    campaigns: [],
    email_subjects: [],
    competitive_angles: [],
    rollout_plan: [],
    content_priorities: [],
    quality_checks: {
      data_integrity: 'Warning: the model output did not parse, so no unsupported fallback data was inserted.',
      brand_fit: 'Needs regeneration after parse issue.',
      execution_readiness: 'Not ready until the JSON output is regenerated successfully.'
    }
  };
}

const normalizeInsight = (item) => {
  if (typeof item === 'string') return { insight: item, source_ref: 'Not labeled' };
  return {
    insight: item?.insight || '',
    source_ref: item?.source_ref || 'Not labeled'
  };
};

content.brand_voice = content.brand_voice || { tone_words: [], editorial_guardrails: [] };
content.target_persona = content.target_persona || { name: '', profile: '', needs: [], motivations: [], barriers: [] };
content.key_metrics = Array.isArray(content.key_metrics) ? content.key_metrics.map(m => ({
  value: m?.value || 'Not provided in P2/P3',
  label: m?.label || 'Unlabeled metric',
  source: m?.source || 'Unknown',
  source_ref: m?.source_ref || 'Not labeled'
})) : [];
content.data_foundation = content.data_foundation || { p2_insights: [], p3_insights: [] };
content.data_foundation.p2_insights = Array.isArray(content.data_foundation.p2_insights) ? content.data_foundation.p2_insights.map(normalizeInsight) : [];
content.data_foundation.p3_insights = Array.isArray(content.data_foundation.p3_insights) ? content.data_foundation.p3_insights.map(normalizeInsight) : [];
content.strategic_positioning = content.strategic_positioning || { audience_problem: '', wayfair_role: '', value_proposition: '', proof_points: [] };
content.content_pillars = Array.isArray(content.content_pillars) ? content.content_pillars : [];
content.content_ideas = Array.isArray(content.content_ideas) ? content.content_ideas : [];
content.social_captions = content.social_captions || { instagram: [], pinterest: [], facebook: [], tiktok: [] };
content.campaigns = Array.isArray(content.campaigns) ? content.campaigns : [];
content.email_subjects = Array.isArray(content.email_subjects) ? content.email_subjects : [];
content.competitive_angles = Array.isArray(content.competitive_angles) ? content.competitive_angles : [];
content.rollout_plan = Array.isArray(content.rollout_plan) ? content.rollout_plan : [];
content.content_priorities = Array.isArray(content.content_priorities) ? content.content_priorities : [];
content.quality_checks = content.quality_checks || {
  data_integrity: 'Not provided',
  brand_fit: 'Not provided',
  execution_readiness: 'Not provided'
};

const category = input.category || 'Area Rug';
const focus = input.focus || '';

return [{
  json: {
    content,
    category,
    focus,
    parse_meta: {
      status: parseStatus,
      message: parseMessage,
      error: parseError
    }
  }
}];

```

## Build HTML

```javascript
const data = $input.first().json;
const c = data.content || {};
const category = data.category || 'Area Rug';
const focus = data.focus || '';
const parseMeta = data.parse_meta || { status: 'ok', message: '' };
const today = new Date().toLocaleDateString('en-US', {year: 'numeric', month: 'long', day: 'numeric'});
const esc = (s) => String(s || '').replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
const toTitle = (s) => String(s || '').replace(/_/g, ' ').replace(/\b\w/g, ch => ch.toUpperCase());

const metrics = Array.isArray(c.key_metrics) ? c.key_metrics : [];
const p2Insights = Array.isArray(c?.data_foundation?.p2_insights) ? c.data_foundation.p2_insights : [];
const p3Insights = Array.isArray(c?.data_foundation?.p3_insights) ? c.data_foundation.p3_insights : [];
const ideas = Array.isArray(c.content_ideas) ? c.content_ideas : [];
const pillars = Array.isArray(c.content_pillars) ? c.content_pillars : [];
const campaigns = Array.isArray(c.campaigns) ? c.campaigns : [];
const emails = Array.isArray(c.email_subjects) ? c.email_subjects : [];
const angles = Array.isArray(c.competitive_angles) ? c.competitive_angles : [];
const priorities = Array.isArray(c.content_priorities) ? c.content_priorities : [];
const rollout = Array.isArray(c.rollout_plan) ? c.rollout_plan : [];

const badge = (label, cls='') => `<span class="pill ${cls}">${esc(label)}</span>`;
const sourceNote = (s) => s ? `<div class="source-note">Source: ${esc(s)}</div>` : '';

const metricsHtml = metrics.length ? metrics.map(m => `
  <div class="metric-card">
    <div class="metric-value">${esc(m.value)}</div>
    <div class="metric-label">${esc(m.label)}</div>
    <div class="metric-meta">
      ${badge(m.source || 'Unknown', 'source')}
    </div>
    ${sourceNote(m.source_ref)}
  </div>
`).join('') : `<div class="empty-state">No metrics were parsed from the model output.</div>`;

const insightList = (items, label) => items.length ? `
  <div class="two-col-card">
    <h3>${esc(label)}</h3>
    <ul class="insight-list">
      ${items.map(item => `<li><span>${esc(item.insight)}</span>${sourceNote(item.source_ref)}</li>`).join('')}
    </ul>
  </div>` : `
  <div class="two-col-card">
    <h3>${esc(label)}</h3>
    <div class="empty-state">No insights available.</div>
  </div>`;

const voice = c.brand_voice || {};
const toneWords = Array.isArray(voice.tone_words) ? voice.tone_words : [];
const guardrails = Array.isArray(voice.editorial_guardrails) ? voice.editorial_guardrails : [];

const brandVoiceHtml = `
  <div class="brand-grid">
    <div class="info-card">
      <h3>Brand Voice</h3>
      <div class="tag-row">${toneWords.length ? toneWords.map(word => badge(word)).join('') : '<span class="muted">No tone words provided.</span>'}</div>
    </div>
    <div class="info-card">
      <h3>Editorial Guardrails</h3>
      ${guardrails.length ? `<ul class="simple-list">${guardrails.map(g => `<li>${esc(g)}</li>`).join('')}</ul>` : '<div class="empty-state">No guardrails provided.</div>'}
    </div>
  </div>
`;

const persona = c.target_persona || {};
const listOrEmpty = (arr) => (Array.isArray(arr) && arr.length) ? `<ul class="simple-list">${arr.map(i => `<li>${esc(i)}</li>`).join('')}</ul>` : '<div class="empty-state">No details provided.</div>';

const personaHtml = `
  <div class="persona-card">
    <div class="persona-header">
      <div>
        <div class="eyebrow">Primary Audience Persona</div>
        <h3>${esc(persona.name || 'Not provided')}</h3>
      </div>
    </div>
    <p>${esc(persona.profile || 'No persona profile provided.')}</p>
    <div class="brand-grid">
      <div class="info-card"><h4>Needs</h4>${listOrEmpty(persona.needs)}</div>
      <div class="info-card"><h4>Motivations</h4>${listOrEmpty(persona.motivations)}</div>
      <div class="info-card"><h4>Barriers</h4>${listOrEmpty(persona.barriers)}</div>
    </div>
  </div>
`;

const positioning = c.strategic_positioning || {};
const proofPoints = Array.isArray(positioning.proof_points) ? positioning.proof_points : [];
const positioningHtml = `
  <div class="positioning-grid">
    <div class="info-card"><h4>Audience Problem</h4><p>${esc(positioning.audience_problem || 'Not provided')}</p></div>
    <div class="info-card"><h4>Wayfair Role</h4><p>${esc(positioning.wayfair_role || 'Not provided')}</p></div>
    <div class="info-card"><h4>Value Proposition</h4><p>${esc(positioning.value_proposition || 'Not provided')}</p></div>
    <div class="info-card"><h4>Proof Points</h4>${proofPoints.length ? `<ul class="simple-list">${proofPoints.map(p => `<li>${esc(p)}</li>`).join('')}</ul>` : '<div class="empty-state">No proof points provided.</div>'}</div>
  </div>
`;

const pillarsHtml = pillars.length ? pillars.map(p => `
  <div class="pillar-card">
    <div class="eyebrow">Content Pillar</div>
    <h3>${esc(p.title)}</h3>
    <p>${esc(p.why_it_matters)}</p>
    <div class="data-tag">Why now: ${esc(p.supporting_data || 'Not provided')}</div>
    <div class="tag-row">${Array.isArray(p.recommended_formats) && p.recommended_formats.length ? p.recommended_formats.map(f => badge(f, 'light')).join('') : '<span class="muted">No formats listed.</span>'}</div>
  </div>
`).join('') : `<div class="empty-state">No content pillars were provided.</div>`;

const ideasHtml = ideas.length ? ideas.map(i => `
  <div class="idea-card">
    <div class="idea-top">
      ${badge(i.type || 'Content Idea', 'accent')}
      ${badge(i.persona_stage || 'Unstaged', 'light')}
    </div>
    <h3>${esc(i.title)}</h3>
    <p>${esc(i.description)}</p>
    <div class="meta-row">
      ${badge(`Primary Channel: ${i.primary_channel || 'Not provided'}`, 'light')}
    </div>
    <div class="data-tag">Data connection: ${esc(i.data_connection || 'Not provided')}</div>
    ${sourceNote(i.source_ref)}
    <div class="tag-row">${Array.isArray(i.seo_keywords) && i.seo_keywords.length ? i.seo_keywords.map(k => badge(k, 'keyword')).join('') : '<span class="muted">No SEO keywords listed.</span>'}</div>
  </div>
`).join('') : `<div class="empty-state">No content ideas available.</div>`;

const social = c.social_captions || {};
const socialBlock = (platform, items, renderer, cls='') => items.length ? items.map(renderer).join('') : `<div class="social-post"><div class="platform ${cls}">${esc(platform)}</div><div class="empty-state">No ${esc(platform)} content provided.</div></div>`;
const igHtml = socialBlock('Instagram', Array.isArray(social.instagram) ? social.instagram : [], p => `
  <div class="social-post">
    <div class="platform ig">Instagram</div>
    <p>${esc(p.caption)}</p>
    <div class="hashtags">${Array.isArray(p.hashtags) ? p.hashtags.map(esc).join(' ') : ''}</div>
  </div>
`);
const pinHtml = socialBlock('Pinterest', Array.isArray(social.pinterest) ? social.pinterest : [], p => `
  <div class="social-post">
    <div class="platform pin">Pinterest</div>
    <p><strong>${esc(p.title)}</strong></p>
    <p>${esc(p.description)}</p>
  </div>
`);
const fbHtml = socialBlock('Facebook', Array.isArray(social.facebook) ? social.facebook : [], p => `
  <div class="social-post">
    <div class="platform fb">Facebook</div>
    <p>${esc(p.post)}</p>
  </div>
`);
const ttHtml = socialBlock('TikTok', Array.isArray(social.tiktok) ? social.tiktok : [], p => `
  <div class="social-post">
    <div class="platform tt">TikTok</div>
    <p><strong>Hook:</strong> ${esc(p.hook)}</p>
    <p>${esc(p.script)}</p>
  </div>
`);

const campaignsHtml = campaigns.length ? campaigns.map(camp => `
  <div class="campaign-card">
    <div class="eyebrow">Campaign Concept</div>
    <h3>${esc(camp.name)}</h3>
    <div class="tagline">${esc(camp.tagline)}</div>
    <p>${esc(camp.description)}</p>
    <div class="detail-grid">
      ${Object.entries(camp.details || {}).map(([k,v]) => `<div class="info-card compact"><h4>${esc(toTitle(k))}</h4><p>${esc(v)}</p></div>`).join('')}
    </div>
  </div>
`).join('') : `<div class="empty-state">No campaign concepts available.</div>`;

const emailsHtml = emails.length ? emails.map(e => `
  <div class="email-row">
    <div class="email-icon">${esc(e.icon || '📧')}</div>
    <div class="email-main">
      <div class="email-subject">${esc(e.subject)}</div>
      <div class="email-reason">${esc(e.why_it_works || '')}</div>
    </div>
    <div class="rate ${e.open_rate === 'high' ? 'high' : 'medium'}">${esc((e.open_rate || 'medium').toUpperCase())}</div>
  </div>
`).join('') : `<div class="empty-state">No email subjects available.</div>`;

const anglesHtml = angles.length ? angles.map(a => `
  <div class="angle-card">
    <h3>${esc(a.title)}</h3>
    <p><strong>Competitor gap:</strong> ${esc(a.competitor_gap)}</p>
    <p><strong>Wayfair opportunity:</strong> ${esc(a.wayfair_opportunity)}</p>
    ${sourceNote(a.source_ref)}
  </div>
`).join('') : `<div class="empty-state">No competitive angles available.</div>`;

const rolloutHtml = rollout.length ? rollout.map(step => `
  <div class="rollout-card">
    <div class="eyebrow">${esc(step.phase)}</div>
    <h3>${esc(step.focus)}</h3>
    ${Array.isArray(step.deliverables) && step.deliverables.length ? `<ul class="simple-list">${step.deliverables.map(d => `<li>${esc(d)}</li>`).join('')}</ul>` : '<div class="empty-state">No deliverables listed.</div>'}
    <div class="goal-box"><strong>Goal:</strong> ${esc(step.goal || 'Not provided')}</div>
  </div>
`).join('') : `<div class="empty-state">No rollout plan available.</div>`;

const prioritiesHtml = priorities.length ? priorities.map(p => `
  <div class="priority-row">
    <div class="priority-num">${esc(p.priority)}</div>
    <div class="priority-body">
      <h3>${esc(p.title)}</h3>
      <p>${esc(p.rationale)}</p>
      <div class="owner">Owner: ${esc(p.owner || 'Not provided')}</div>
    </div>
  </div>
`).join('') : `<div class="empty-state">No prioritized actions available.</div>`;

const quality = c.quality_checks || {};
const qualityHtml = `
  <div class="quality-grid">
    <div class="info-card"><h4>Data Integrity</h4><p>${esc(quality.data_integrity || 'Not provided')}</p></div>
    <div class="info-card"><h4>Brand Fit</h4><p>${esc(quality.brand_fit || 'Not provided')}</p></div>
    <div class="info-card"><h4>Execution Readiness</h4><p>${esc(quality.execution_readiness || 'Not provided')}</p></div>
  </div>
`;

const warningHtml = parseMeta.status !== 'ok' ? `
  <section class="warning">
    <strong>Parse warning:</strong> ${esc(parseMeta.message || 'The model output could not be parsed cleanly.')}
    ${parseMeta.error ? `<div class="warning-detail">${esc(parseMeta.error)}</div>` : ''}
  </section>` : '';

const html = `<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Wayfair Content Strategy Report | ${esc(category)}</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: Inter, "Segoe UI", Arial, sans-serif; background: #f6f7fb; color: #2a2a2a; line-height: 1.55; }
    .container { max-width: 1180px; margin: 0 auto; padding: 24px; }
    .header { background: linear-gradient(135deg, #7B2D8E 0%, #5A0F6B 100%); color: white; padding: 36px; border-radius: 18px; box-shadow: 0 10px 30px rgba(56, 16, 66, 0.18); margin-bottom: 22px; }
    .header h1 { font-size: 2.3rem; margin-bottom: 10px; }
    .subhead { font-size: 1.06rem; opacity: 0.92; margin-bottom: 18px; }
    .meta { display: flex; flex-wrap: wrap; gap: 10px; }
    .meta span { background: rgba(255,255,255,0.16); padding: 8px 14px; border-radius: 999px; font-size: 0.92rem; }

    .warning { background: #fff6e5; color: #7c5600; border: 1px solid #f1cd7a; border-left: 5px solid #e3a100; padding: 18px 20px; border-radius: 14px; margin-bottom: 22px; }
    .warning-detail { margin-top: 8px; font-size: 0.92rem; opacity: 0.95; }

    .section { background: white; border-radius: 18px; padding: 28px; margin-bottom: 22px; box-shadow: 0 6px 24px rgba(30, 32, 37, 0.06); }
    .section h2 { color: #5A0F6B; font-size: 1.5rem; margin-bottom: 16px; }
    .section-intro { color: #646b79; margin-bottom: 18px; }
    .eyebrow { text-transform: uppercase; letter-spacing: 0.08em; color: #7B2D8E; font-size: 0.76rem; font-weight: 700; margin-bottom: 8px; }

    .summary-box { background: linear-gradient(135deg, #fbf7fd 0%, #ffffff 100%); border-left: 5px solid #7B2D8E; padding: 20px; border-radius: 14px; white-space: pre-line; margin-bottom: 22px; }

    .metrics-grid, .pillar-grid, .idea-grid, .brand-grid, .positioning-grid, .detail-grid, .quality-grid { display: grid; gap: 16px; }
    .metrics-grid { grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); }
    .pillar-grid, .idea-grid { grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); }
    .brand-grid, .positioning-grid, .detail-grid, .quality-grid { grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); }

    .metric-card, .info-card, .pillar-card, .idea-card, .campaign-card, .rollout-card, .angle-card, .persona-card, .two-col-card { background: #fff; border: 1px solid #ebe7f0; border-radius: 16px; padding: 18px; }
    .metric-card { background: linear-gradient(135deg, #fbf7fd 0%, #ffffff 100%); }
    .metric-value { font-size: 2rem; font-weight: 800; color: #7B2D8E; }
    .metric-label { font-size: 0.97rem; margin-top: 6px; font-weight: 600; }
    .metric-meta { margin-top: 12px; }

    .compact { padding: 14px; }
    .info-card h3, .info-card h4, .pillar-card h3, .idea-card h3, .campaign-card h3, .rollout-card h3, .angle-card h3, .two-col-card h3 { color: #4f145d; margin-bottom: 10px; }
    .persona-header { display: flex; align-items: center; justify-content: space-between; gap: 12px; margin-bottom: 10px; }

    .pill { display: inline-flex; align-items: center; gap: 6px; background: #f0e7f3; color: #6a197b; padding: 6px 11px; border-radius: 999px; font-size: 0.82rem; font-weight: 600; margin: 0 8px 8px 0; }
    .pill.light { background: #f4f5f8; color: #525d6f; }
    .pill.keyword { background: #edf2ff; color: #3558c5; }
    .pill.accent { background: #7B2D8E; color: white; }
    .pill.source { background: #efe4f7; color: #5A0F6B; }
    .tag-row { margin-top: 10px; }

    .source-note { margin-top: 10px; font-size: 0.82rem; color: #6c7383; }
    .data-tag { background: #f5ebfa; color: #6d2482; border-radius: 12px; padding: 10px 12px; margin: 14px 0; font-size: 0.9rem; }
    .goal-box { background: #f8f9fc; border-radius: 12px; padding: 12px; margin-top: 14px; }

    .simple-list, .insight-list { padding-left: 18px; color: #404754; }
    .simple-list li, .insight-list li { margin-bottom: 8px; }
    .insight-list li { padding-bottom: 8px; border-bottom: 1px solid #f0edf4; }
    .insight-list li:last-child { border-bottom: none; padding-bottom: 0; }

    .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }

    .idea-top, .meta-row { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 10px; }
    .social-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 14px; }
    .social-post { background: #f9fafc; border: 1px solid #eceef3; border-radius: 16px; padding: 16px; }
    .platform { display: inline-block; color: white; font-size: 0.8rem; font-weight: 700; padding: 6px 10px; border-radius: 999px; margin-bottom: 12px; }
    .ig { background: linear-gradient(45deg, #f58529, #dd2a7b); }
    .pin { background: #e60023; }
    .fb { background: #1877f2; }
    .tt { background: #111; }
    .hashtags { margin-top: 10px; color: #7B2D8E; font-size: 0.88rem; }

    .tagline { color: #7B2D8E; font-style: italic; font-weight: 600; margin-bottom: 12px; }
    .email-stack { display: grid; gap: 12px; }
    .email-row { display: grid; grid-template-columns: 48px 1fr auto; gap: 14px; align-items: center; background: #fafbff; border: 1px solid #eceef6; border-radius: 14px; padding: 14px 16px; }
    .email-icon { font-size: 1.4rem; text-align: center; }
    .email-subject { font-weight: 700; margin-bottom: 6px; }
    .email-reason { font-size: 0.9rem; color: #616877; }
    .rate { font-size: 0.78rem; font-weight: 800; padding: 7px 10px; border-radius: 999px; }
    .rate.high { background: #e8f7ed; color: #087443; }
    .rate.medium { background: #fff1d6; color: #a96200; }

    .priority-row { display: flex; gap: 16px; margin-bottom: 14px; }
    .priority-num { width: 42px; height: 42px; border-radius: 50%; background: #7B2D8E; color: white; display: flex; align-items: center; justify-content: center; font-weight: 800; flex-shrink: 0; }
    .priority-body { background: #f9fafc; border: 1px solid #eceef3; border-radius: 14px; padding: 16px; flex: 1; }
    .owner { margin-top: 10px; color: #6b7382; font-size: 0.9rem; }

    .footer { background: #2f1438; color: white; padding: 24px; border-radius: 18px; text-align: center; }
    .footer p { opacity: 0.85; margin-top: 8px; }

    .muted { color: #7a8190; font-size: 0.92rem; }
    .empty-state { padding: 16px; border: 1px dashed #d8dce6; border-radius: 12px; color: #727a8a; background: #fbfcfe; }

    @media (max-width: 800px) {
      .two-col { grid-template-columns: 1fr; }
      .email-row { grid-template-columns: 1fr; }
      .priority-row { flex-direction: column; }
      .priority-num { margin: 0 auto; }
      .header { padding: 28px; }
      .header h1 { font-size: 1.9rem; }
    }
  </style>
</head>
<body>
  <div class="container">
    <header class="header">
      <div class="eyebrow" style="color: rgba(255,255,255,0.82);">Wayfair Content Strategy Generator</div>
      <h1>Enhanced Content Strategy Report</h1>
      <div class="subhead">${esc(category)}${focus ? ' • ' + esc(focus) : ''}</div>
      <div class="meta">
        <span>📅 ${today}</span>
        <span>📊 ${metrics.length} Key Metrics</span>
        <span>💡 ${ideas.length} Content Ideas</span>
        <span>🧭 ${pillars.length} Content Pillars</span>
        <span>🚀 ${rollout.length} Rollout Phases</span>
      </div>
    </header>

    ${warningHtml}

    <section class="section">
      <h2>Executive Summary</h2>
      <div class="summary-box">${esc(c.executive_summary || 'No executive summary provided.')}</div>
      <div class="metrics-grid">${metricsHtml}</div>
    </section>

    <section class="section">
      <h2>Brand Direction</h2>
      <p class="section-intro">This section keeps the output aligned with a more recognizable Wayfair tone and gives the team a concrete audience to build for.</p>
      ${brandVoiceHtml}
      <div style="height:16px;"></div>
      ${personaHtml}
    </section>

    <section class="section">
      <h2>Data Foundation</h2>
      <p class="section-intro">Each insight below is grounded in one of the uploaded reports rather than placeholder examples.</p>
      <div class="two-col">
        ${insightList(p2Insights, 'Project 2: Market Analysis')}
        ${insightList(p3Insights, 'Project 3: Competitor Analysis')}
      </div>
    </section>

    <section class="section">
      <h2>Strategic Positioning</h2>
      <p class="section-intro">How the content strategy should translate research into a shopper-facing Wayfair advantage.</p>
      ${positioningHtml}
    </section>

    <section class="section">
      <h2>Content Pillars</h2>
      <p class="section-intro">These pillars turn the research into repeatable themes the brand can publish against.</p>
      <div class="pillar-grid">${pillarsHtml}</div>
    </section>

    <section class="section">
      <h2>Content Ideas</h2>
      <p class="section-intro">Each idea includes a clearer audience stage, channel focus, and source reference.</p>
      <div class="idea-grid">${ideasHtml}</div>
    </section>

    <section class="section">
      <h2>Social Captions</h2>
      <p class="section-intro">Platform-ready examples that stay closer to the recommended brand voice.</p>
      <div class="social-grid">${igHtml}${pinHtml}${fbHtml}${ttHtml}</div>
    </section>

    <section class="section">
      <h2>Campaign Concepts</h2>
      <p class="section-intro">Larger cross-channel ideas that package the strongest opportunities into strategic initiatives.</p>
      ${campaignsHtml}
    </section>

    <section class="section">
      <h2>Email Subject Lines</h2>
      <p class="section-intro">Suggested subject lines with a short rationale for why each angle works.</p>
      <div class="email-stack">${emailsHtml}</div>
    </section>

    <section class="section">
      <h2>Competitive Content Angles</h2>
      <p class="section-intro">How Wayfair can publish against gaps surfaced in the competitor analysis.</p>
      ${anglesHtml}
    </section>

    <section class="section">
      <h2>30-60 Day Rollout Plan</h2>
      <p class="section-intro">A simple execution path so the output feels buildable, not just inspirational.</p>
      <div class="pillar-grid">${rolloutHtml}</div>
    </section>

    <section class="section">
      <h2>Recommended Priorities</h2>
      <p class="section-intro">Suggested order of operations for the team.</p>
      ${prioritiesHtml}
    </section>

    <section class="section">
      <h2>Quality Checks</h2>
      <p class="section-intro">A final self-check for trustworthiness, brand fit, and usefulness.</p>
      ${qualityHtml}
    </section>

    <footer class="footer">
      <div class="eyebrow" style="color: rgba(255,255,255,0.72);">Generated from uploaded Project 2 and Project 3 reports</div>
      <h3>Wayfair AI Insights & Content Agent</h3>
      <p>Category: ${esc(category)}${focus ? ' | Focus: ' + esc(focus) : ''}</p>
      <p>Parse status: ${esc(parseMeta.status || 'ok')} ${parseMeta.status !== 'ok' ? '— review before submission' : '— ready for review'}</p>
    </footer>
  </div>
</body>
</html>`;

return [{
  json: {
    html,
    category,
    focus,
    parse_meta: parseMeta
  }
}];

```

## Download

```javascript
const html = $input.first().json.html;
const cat = $input.first().json.category || 'Area Rug';
const ts = new Date().toISOString().split('T')[0];
const fileName = `Wayfair_${cat.replace(/\s+/g, '_')}_Content_Strategy_${ts}.html`;

return [{
  json: { html, fileName },
  binary: {
    data: {
      data: Buffer.from(html).toString('base64'),
      mimeType: 'text/html',
      fileName: fileName
    }
  }
}];
```
