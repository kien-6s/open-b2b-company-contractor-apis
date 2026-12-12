# Open B2B Social Contact, Creator, Startup Funding, Visa Sponsor & Corporate Data APIs (25 Connectors)

A curated suite of **25 zero-key, schema-validated B2B Lead Generation, Social Media Contact Enrichment, Creator Outreach, and Government Open Data APIs** (MCP-ready Apify Actors) covering:
- **Social Media, Podcast & SaaS Founder Leads:** Company Website → TikTok, Instagram, Facebook, X/Twitter, Threads, LinkedIn, YouTube & Email/Phone Enrichment; Apple Podcasts Direct Sponsor Emails; Bluesky Influencers & DNS-Verified Domain Founders (`@company.com`); 60,000+ WordPress Plugin/SaaS Vendors; and 3M+ npm / AI / MCP Package Maintainer Emails.
- **Startup Fundraising & Visa Sponsors:** Newly funded US startups (SEC Form D with CEO/founder phone numbers) and licensed visa sponsor employers across the UK (125K+), Netherlands (13.1K+), and Canada (LMIA).
- **15M+ Corporate, KYB, Contractor & Regulatory Records:** Official business & licensed trade registries across the US, UK, EU (Spain, Netherlands, Czech Republic, Slovakia, Latvia), Australia, Canada, and Hong Kong.

---

## Directory of Live B2B & Creator Connectors (25 APIs & Sample Datasets)


### Social Media, Creator, Podcast & SaaS Founder Leads

| API / Apify Actor | Coverage / Scope | Key B2B & Creator Fields | Source / Policy | Sample JSON |
| :--- | :--- | :--- | :--- | :--- |
| **[Website to TikTok, Instagram, FB, X & Contact Email Finder](https://apify.com/glinty_fretwork/website-social-media-contact-finder)** | Global Web | Extract TikTok, Instagram, Facebook, X/Twitter, Threads, LinkedIn, YouTube, Bluesky, GitHub & contact emails/phones from company domains | `Public Web / robots.txt` | [`website-social-media-contact-finder.json`](./samples/website-social-media-contact-finder.json) |
| **[Apple Podcasts Show, Host & Sponsor Contact Email Finder](https://apify.com/glinty_fretwork/apple-podcasts-sponsor-email-finder)** | Global (US/UK/EU/AU/CA) | Find active podcasts, host names, episode velocity, social handles & direct RSS sponsorship emails (~84–90% email hit rate) | `Apple Podcasts API + Public RSS` | [`apple-podcasts-sponsor-email-finder.json`](./samples/apple-podcasts-sponsor-email-finder.json) |
| **[Bluesky Influencer, Creator & Verified Domain Leads Finder](https://apify.com/glinty_fretwork/bluesky-influencer-founder-leads)** | Global Social | Find Bluesky influencers, journalists & DNS-verified custom-domain founders (@company.com) with follower ratios, bio emails & post engagement | `AT Protocol Public API` | [`bluesky-influencer-founder-leads.json`](./samples/bluesky-influencer-founder-leads.json) |
| **[WordPress Plugin & SaaS Founders Market Intelligence API](https://apify.com/glinty_fretwork/wordpress-plugin-founders-intelligence)** | Global SaaS | 60,000+ WordPress & WooCommerce software products with active installs, review scores, days idle (M&A scouting) & commercial websites | `WordPress.org Public API` | [`wordpress-plugin-founders-intelligence.json`](./samples/wordpress-plugin-founders-intelligence.json) |
| **[npm Package Maintainers, AI Founders & Developer Email Leads](https://apify.com/glinty_fretwork/npm-package-maintainers-lead-finder)** | Global DevTools & AI | 3M+ npm / AI / MCP packages with direct non-noreply maintainer & founder emails, 30-day downloads, GitHub repos & company sites | `npm Registry Public API` | [`npm-package-maintainers-lead-finder.json`](./samples/npm-package-maintainers-lead-finder.json) |

### Startup Funding & Visa Sponsor Employers

| API / Apify Actor | Coverage / Scope | Key B2B & Creator Fields | Source / Policy | Sample JSON |
| :--- | :--- | :--- | :--- | :--- |
| **[US SEC Form D Startup Funding & Founder Phone Leads](https://apify.com/glinty_fretwork/sec-form-d-startup-funding-leads)** | United States | Newly funded US startups (SEC Form D), exact USD raised, CEO/founder names & direct +1 phone numbers | `US Public Domain` | [`sec-form-d-startup-funding-leads.json`](./samples/sec-form-d-startup-funding-leads.json) |
| **[UK Licensed Visa Sponsors & Skilled Worker Register](https://apify.com/glinty_fretwork/uk-visa-sponsors-daily-register)** | United Kingdom | 125,000+ UK Home Office licensed Skilled Worker & Temporary Worker visa sponsor companies | `UK OGL v3.0` | [`uk-visa-sponsors-daily-register.json`](./samples/uk-visa-sponsors-daily-register.json) |
| **[Netherlands IND Recognised Visa Sponsors & KvK Scraper](https://apify.com/glinty_fretwork/netherlands-ind-visa-sponsors-register)** | Netherlands (EU) | 13,100+ Dutch IND recognised Highly Skilled Migrant (Kennismigrant) sponsors with KvK numbers | `Dutch Open Data` | [`netherlands-ind-visa-sponsors-register.json`](./samples/netherlands-ind-visa-sponsors-register.json) |
| **[Canada Positive LMIA Employers & Visa Sponsors Scraper](https://apify.com/glinty_fretwork/canada-lmia-work-permit-sponsors)** | Canada | Approved Canadian Positive LMIA employers by province, NOC 2021 occupation & wage stream | `Canada OGL` | [`canada-lmia-work-permit-sponsors.json`](./samples/canada-lmia-work-permit-sponsors.json) |

### Corporate & KYB Registries

| API / Apify Actor | Coverage / Scope | Key B2B & Creator Fields | Source / Policy | Sample JSON |
| :--- | :--- | :--- | :--- | :--- |
| **[Spain BORME New Companies, Directors & Registry Scraper](https://apify.com/glinty_fretwork/spain-borme-new-companies-gazette)** | Spain (EU) | Daily newly incorporated Spanish companies (S.L./S.A.), appointed directors, EUR capital & addresses | `BOE Open Data` | [`spain-borme-new-companies-gazette.json`](./samples/spain-borme-new-companies-gazette.json) |
| **[Australia ASIC Business Names & Companies Register Scraper](https://apify.com/glinty_fretwork/australia-asic-business-names-register)** | Australia | 7.77M+ Australian business names & registered ACN companies | `CC-BY 3.0 AU` | [`australia-asic-business-names-register.json`](./samples/australia-asic-business-names-register.json) |
| **[Australia ASIC AFSL, Credit & Auditors Register Scraper](https://apify.com/glinty_fretwork/australia-asic-financial-licensees)** | Australia | 14,460+ AFSL financial licensees, credit providers, auditors & liquidators | `CC-BY 3.0 AU` | [`australia-asic-financial-licensees.json`](./samples/australia-asic-financial-licensees.json) |
| **[Australia Tax Practitioners & Accounting Firms Register Scraper](https://apify.com/glinty_fretwork/australia-tax-practitioners-register)** | Australia | Registered Australian tax agents & BAS practitioner firms | `CC-BY 3.0 AU` | [`australia-tax-practitioners-register.json`](./samples/australia-tax-practitioners-register.json) |
| **[Czech Republic ARES Company & VAT Registry Scraper](https://apify.com/glinty_fretwork/czech-ares-company-registry)** | Czech Republic (EU) | 3,000,000+ Czech companies, ICO/DIC VAT IDs & insolvency flags | `Czech Open Data` | [`czech-ares-company-registry.json`](./samples/czech-ares-company-registry.json) |
| **[Slovakia RPO Company, Directors & Shareholders Scraper](https://apify.com/glinty_fretwork/slovakia-rpo-company-registry)** | Slovakia (Eurozone) | Official Slovak legal entities, managing directors, shareholders & EUR capital | `CC-BY 4.0` | [`slovakia-rpo-company-registry.json`](./samples/slovakia-rpo-company-registry.json) |
| **[Latvia Enterprise Register & SEPA Company Scraper](https://apify.com/glinty_fretwork/latvia-enterprise-company-register)** | Latvia (EU) | 490,900+ Latvian companies, SIA/AS entities & SEPA creditor IDs | `CC0 1.0` | [`latvia-enterprise-company-register.json`](./samples/latvia-enterprise-company-register.json) |

### Contractors & B2B Lead Directories

| API / Apify Actor | Coverage / Scope | Key B2B & Creator Fields | Source / Policy | Sample JSON |
| :--- | :--- | :--- | :--- | :--- |
| **[Hong Kong Registered Contractors & Phone Leads Scraper](https://apify.com/glinty_fretwork/hong-kong-registered-contractors-directory)** | Hong Kong | 14,790+ EMSD electrical, lift & escalator contractors with +852 phone numbers | `DATA.GOV.HK Open Data` | [`hong-kong-registered-contractors-directory.json`](./samples/hong-kong-registered-contractors-directory.json) |
| **[Australia QBCC Licensed Building & Trade Contractors Scraper](https://apify.com/glinty_fretwork/australia-qbcc-building-contractors)** | Australia | 195,000+ licensed building, plumbing, fire & mechanical contractors | `CC-BY 4.0` | [`australia-qbcc-building-contractors.json`](./samples/australia-qbcc-building-contractors.json) |
| **[Australia CRICOS Universities, Colleges & Tuition Fees Scraper](https://apify.com/glinty_fretwork/australia-cricos-education-providers)** | Australia | 1,540+ international universities/colleges (with websites) & 25,300+ courses | `CC-BY 3.0 AU` | [`australia-cricos-education-providers.json`](./samples/australia-cricos-education-providers.json) |

### FDA, Pharma & Agrochemical Compliance

| API / Apify Actor | Coverage / Scope | Key B2B & Creator Fields | Source / Policy | Sample JSON |
| :--- | :--- | :--- | :--- | :--- |
| **[US FDA Medical Device Manufacturers & Establishments Scraper](https://apify.com/glinty_fretwork/fda-medical-device-manufacturers)** | United States | US FDA registered medical device manufacturers & global facilities | `CC0 1.0` | [`fda-medical-device-manufacturers.json`](./samples/fda-medical-device-manufacturers.json) |
| **[US FDA Cosmetics Adverse Events & MoCRA Safety Scraper](https://apify.com/glinty_fretwork/fda-cosmetics-adverse-events)** | United States | 85,500+ US FDA MoCRA cosmetic & personal care adverse event reports | `CC0 1.0` | [`fda-cosmetics-adverse-events.json`](./samples/fda-cosmetics-adverse-events.json) |
| **[Australia APVMA Agrochemicals & Vet Medicines Scraper](https://apify.com/glinty_fretwork/australia-apvma-agvet-chemicals)** | Australia | 19,100+ registered agricultural pesticides & veterinary medicines | `CC-BY 3.0 AU` | [`australia-apvma-agvet-chemicals.json`](./samples/australia-apvma-agvet-chemicals.json) |

### Environmental, Food & Fleet Safety

| API / Apify Actor | Coverage / Scope | Key B2B & Creator Fields | Source / Policy | Sample JSON |
| :--- | :--- | :--- | :--- | :--- |
| **[UK Environment Agency Public Registers & Permits Scraper](https://apify.com/glinty_fretwork/uk-environment-agency-registers)** | United Kingdom | UK Environment Agency waste carriers, industrial permits & discharges | `UK OGL v3.0` | [`uk-environment-agency-registers.json`](./samples/uk-environment-agency-registers.json) |
| **[UK FSA Food Safety, Pathogen & Allergen Recalls Scraper](https://apify.com/glinty_fretwork/uk-fsa-food-safety-recalls)** | United Kingdom | Official UK Food Standards Agency allergy & pathogen recall alerts | `UK OGL v3.0` | [`uk-fsa-food-safety-recalls.json`](./samples/uk-fsa-food-safety-recalls.json) |
| **[Transport Canada Vehicle, Truck & Fleet Recalls Scraper](https://apify.com/glinty_fretwork/canada-transport-vehicle-recalls)** | Canada | Official Transport Canada motor vehicle, commercial truck & EV safety recalls | `Canada OGL` | [`canada-transport-vehicle-recalls.json`](./samples/canada-transport-vehicle-recalls.json) |

---

## Quick Integration (Python, REST API, n8n / Make & AI Agents / MCP)

### 1. Enrich Company Websites with TikTok, Instagram, FB, X & Emails (`apify-client`)

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_API_TOKEN")

run = client.actor("glinty_fretwork/website-social-media-contact-finder").call(
    run_input={
        "domains": ["supabase.com", "vercel.com", "posthog.com", "cal.com"],
        "scanContactPages": True,
        "maxItems": 25,
    }
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["domain"], item["emails"], item["xTwitter"], item["linkedin"], item["tiktok"])
```

### 2. Run via Direct HTTP REST Endpoint (cURL / n8n / Make.com)

```bash
curl -X POST "https://api.apify.com/v2/acts/glinty_fretwork~apple-podcasts-sponsor-email-finder/run-sync-get-dataset-items?token=YOUR_APIFY_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query": "saas", "country": "US", "requireEmail": true, "maxItems": 25}'
```

### 3. Connect to Claude Desktop, Cursor, or AI Agents (Apify MCP Server)

All 25 Actors publish strict v1 Input, Output, and Dataset JSON Schemas and can be invoked directly as tools through `https://mcp.apify.com`.

---

## Data Licensing & Compliance

All connectors exclusively index public APIs, `robots.txt`-compliant public company websites, and government open-data registers published under commercial-friendly terms (**AT Protocol Public API**, **WordPress.org & npm Public Registry APIs**, **CC0 1.0 Public Domain**, **UK Open Government Licence v3.0**, **Open Government Licence — Canada**, **Creative Commons Attribution 3.0 / 4.0**, **Czech Open Data Act No. 106/1999 Coll.**, and **DATA.GOV.HK Open Data Terms**).

* Publisher Profile: [https://apify.com/glinty_fretwork](https://apify.com/glinty_fretwork)
