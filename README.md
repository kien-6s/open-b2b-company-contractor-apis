# Open B2B Corporate, Startup Funding, Visa Sponsor & Contractor Data APIs (US · UK · EU · Australia · Canada · Hong Kong)

A curated suite of **20 zero-key, schema-validated B2B Open Data APIs and MCP-ready Apify Actors** covering **15+ million registered companies, newly funded US startups (SEC Form D with founder phone numbers), licensed visa sponsor employers (UK, Netherlands, Canada), trade & engineering contractors (with business phone numbers), financial & tax licensees, and regulatory alerts** across the **United States, United Kingdom, European Union (Spain, Netherlands, Czech Republic, Slovakia, Latvia), Australia, Canada, and Hong Kong**.

Every connector runs directly on official government open-data endpoints with **clean JSON/CSV schemas, primary-key deduplication, and zero external API key setup**.

---

## Directory of Live B2B Connectors & Sample Datasets


### Startup Funding & Visa Sponsor Employers

| API / Apify Actor | Jurisdiction | Coverage & B2B Fields | Open License | Sample JSON |
| :--- | :--- | :--- | :--- | :--- |
| **[US SEC Form D Startup Funding & Founder Phone Leads](https://apify.com/glinty_fretwork/sec-form-d-startup-funding-leads)** | United States | Newly funded US startups (SEC Form D), exact USD raised, CEO/founder names & direct +1 phone numbers | `US Public Domain` | [`sec-form-d-startup-funding-leads.json`](./samples/sec-form-d-startup-funding-leads.json) |
| **[UK Licensed Visa Sponsors & Skilled Worker Register](https://apify.com/glinty_fretwork/uk-visa-sponsors-daily-register)** | United Kingdom | 125,000+ UK Home Office licensed Skilled Worker & Temporary Worker visa sponsor companies | `UK OGL v3.0` | [`uk-visa-sponsors-daily-register.json`](./samples/uk-visa-sponsors-daily-register.json) |
| **[Netherlands IND Recognised Visa Sponsors & KvK Scraper](https://apify.com/glinty_fretwork/netherlands-ind-visa-sponsors-register)** | Netherlands (EU) | 13,100+ Dutch IND recognised Highly Skilled Migrant (Kennismigrant) sponsors with KvK numbers | `Dutch Open Data` | [`netherlands-ind-visa-sponsors-register.json`](./samples/netherlands-ind-visa-sponsors-register.json) |
| **[Canada Positive LMIA Employers & Visa Sponsors Scraper](https://apify.com/glinty_fretwork/canada-lmia-work-permit-sponsors)** | Canada | Approved Canadian Positive LMIA employers by province, NOC 2021 occupation & wage stream | `Canada OGL` | [`canada-lmia-work-permit-sponsors.json`](./samples/canada-lmia-work-permit-sponsors.json) |

### Corporate & KYB Registries

| API / Apify Actor | Jurisdiction | Coverage & B2B Fields | Open License | Sample JSON |
| :--- | :--- | :--- | :--- | :--- |
| **[Spain BORME New Companies, Directors & Registry Scraper](https://apify.com/glinty_fretwork/spain-borme-new-companies-gazette)** | Spain (EU) | Daily newly incorporated Spanish companies (S.L./S.A.), appointed directors, EUR capital & addresses | `BOE Open Data` | [`spain-borme-new-companies-gazette.json`](./samples/spain-borme-new-companies-gazette.json) |
| **[Australia ASIC Business Names & Companies Register Scraper](https://apify.com/glinty_fretwork/australia-asic-business-names-register)** | Australia | 7.77M+ Australian business names & registered ACN companies | `CC-BY 3.0 AU` | [`australia-asic-business-names-register.json`](./samples/australia-asic-business-names-register.json) |
| **[Australia ASIC AFSL, Credit & Auditors Register Scraper](https://apify.com/glinty_fretwork/australia-asic-financial-licensees)** | Australia | 14,460+ AFSL financial licensees, credit providers, auditors & liquidators | `CC-BY 3.0 AU` | [`australia-asic-financial-licensees.json`](./samples/australia-asic-financial-licensees.json) |
| **[Australia Tax Practitioners & Accounting Firms Register Scraper](https://apify.com/glinty_fretwork/australia-tax-practitioners-register)** | Australia | Registered Australian tax agents & BAS practitioner firms | `CC-BY 3.0 AU` | [`australia-tax-practitioners-register.json`](./samples/australia-tax-practitioners-register.json) |
| **[Czech Republic ARES Company & VAT Registry Scraper](https://apify.com/glinty_fretwork/czech-ares-company-registry)** | Czech Republic (EU) | 3,000,000+ Czech companies, ICO/DIC VAT IDs & insolvency flags | `Czech Open Data` | [`czech-ares-company-registry.json`](./samples/czech-ares-company-registry.json) |
| **[Slovakia RPO Company, Directors & Shareholders Scraper](https://apify.com/glinty_fretwork/slovakia-rpo-company-registry)** | Slovakia (Eurozone) | Official Slovak legal entities, managing directors, shareholders & EUR capital | `CC-BY 4.0` | [`slovakia-rpo-company-registry.json`](./samples/slovakia-rpo-company-registry.json) |
| **[Latvia Enterprise Register & SEPA Company Scraper](https://apify.com/glinty_fretwork/latvia-enterprise-company-register)** | Latvia (EU) | 490,900+ Latvian companies, SIA/AS entities & SEPA creditor IDs | `CC0 1.0` | [`latvia-enterprise-company-register.json`](./samples/latvia-enterprise-company-register.json) |

### Contractors & B2B Lead Directories

| API / Apify Actor | Jurisdiction | Coverage & B2B Fields | Open License | Sample JSON |
| :--- | :--- | :--- | :--- | :--- |
| **[Hong Kong Registered Contractors & Phone Leads Scraper](https://apify.com/glinty_fretwork/hong-kong-registered-contractors-directory)** | Hong Kong | 14,790+ EMSD electrical, lift & escalator contractors with +852 phone numbers | `DATA.GOV.HK Open Data` | [`hong-kong-registered-contractors-directory.json`](./samples/hong-kong-registered-contractors-directory.json) |
| **[Australia QBCC Licensed Building & Trade Contractors Scraper](https://apify.com/glinty_fretwork/australia-qbcc-building-contractors)** | Australia | 195,000+ licensed building, plumbing, fire & mechanical contractors | `CC-BY 4.0` | [`australia-qbcc-building-contractors.json`](./samples/australia-qbcc-building-contractors.json) |
| **[Australia CRICOS Universities, Colleges & Tuition Fees Scraper](https://apify.com/glinty_fretwork/australia-cricos-education-providers)** | Australia | 1,540+ international universities/colleges (with websites) & 25,300+ courses | `CC-BY 3.0 AU` | [`australia-cricos-education-providers.json`](./samples/australia-cricos-education-providers.json) |

### FDA, Pharma & Agrochemical Compliance

| API / Apify Actor | Jurisdiction | Coverage & B2B Fields | Open License | Sample JSON |
| :--- | :--- | :--- | :--- | :--- |
| **[US FDA Medical Device Manufacturers & Establishments Scraper](https://apify.com/glinty_fretwork/fda-medical-device-manufacturers)** | United States | US FDA registered medical device manufacturers & global facilities | `CC0 1.0` | [`fda-medical-device-manufacturers.json`](./samples/fda-medical-device-manufacturers.json) |
| **[US FDA Cosmetics Adverse Events & MoCRA Safety Scraper](https://apify.com/glinty_fretwork/fda-cosmetics-adverse-events)** | United States | 85,500+ US FDA MoCRA cosmetic & personal care adverse event reports | `CC0 1.0` | [`fda-cosmetics-adverse-events.json`](./samples/fda-cosmetics-adverse-events.json) |
| **[Australia APVMA Agrochemicals & Vet Medicines Scraper](https://apify.com/glinty_fretwork/australia-apvma-agvet-chemicals)** | Australia | 19,100+ registered agricultural pesticides & veterinary medicines | `CC-BY 3.0 AU` | [`australia-apvma-agvet-chemicals.json`](./samples/australia-apvma-agvet-chemicals.json) |

### Environmental, Food & Fleet Safety

| API / Apify Actor | Jurisdiction | Coverage & B2B Fields | Open License | Sample JSON |
| :--- | :--- | :--- | :--- | :--- |
| **[UK Environment Agency Public Registers & Permits Scraper](https://apify.com/glinty_fretwork/uk-environment-agency-registers)** | United Kingdom | UK Environment Agency waste carriers, industrial permits & discharges | `UK OGL v3.0` | [`uk-environment-agency-registers.json`](./samples/uk-environment-agency-registers.json) |
| **[UK FSA Food Safety, Pathogen & Allergen Recalls Scraper](https://apify.com/glinty_fretwork/uk-fsa-food-safety-recalls)** | United Kingdom | Official UK Food Standards Agency allergy & pathogen recall alerts | `UK OGL v3.0` | [`uk-fsa-food-safety-recalls.json`](./samples/uk-fsa-food-safety-recalls.json) |
| **[Transport Canada Vehicle, Truck & Fleet Recalls Scraper](https://apify.com/glinty_fretwork/canada-transport-vehicle-recalls)** | Canada | Official Transport Canada motor vehicle, commercial truck & EV safety recalls | `Canada OGL` | [`canada-transport-vehicle-recalls.json`](./samples/canada-transport-vehicle-recalls.json) |

---

## Quick Integration (Python, REST API, n8n / Make & AI Agents / MCP)

### 1. Run via Python (`apify-client`)

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_API_TOKEN")

# Example: Pull Hong Kong Registered Electrical Contractors with +852 phone numbers
run = client.actor("glinty_fretwork/hong-kong-registered-contractors-directory").call(
    run_input={
        "contractorType": "electrical",
        "district": "Kwun Tong",
        "requirePhone": True,
        "maxItems": 100,
    }
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["englishName"], item["telephoneE164"], item["addressEnglish"])
```

### 2. Run via Direct HTTP REST Endpoint (cURL / n8n / Make.com)

```bash
curl -X POST "https://api.apify.com/v2/acts/glinty_fretwork~czech-ares-company-registry/run-sync-get-dataset-items?token=YOUR_APIFY_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query": "Praha", "legalForm": "112", "vatPayersOnly": true, "maxItems": 50}'
```

### 3. Connect to Claude Desktop, Cursor, or AI Agents (Apify MCP Server)

All 15 Actors publish strict v1 Input, Output, and Dataset JSON Schemas and can be invoked directly as tools through `https://mcp.apify.com`.

---

## Data Licensing & Compliance

All connectors exclusively index public government open-data registers published under commercial-friendly open licenses (**CC0 1.0 Public Domain**, **UK Open Government Licence v3.0**, **Open Government Licence — Canada**, **Creative Commons Attribution 3.0 / 4.0**, **Czech Open Data Act No. 106/1999 Coll.**, and **DATA.GOV.HK Open Data Terms**). Please retain attribution to the respective public agencies as documented on each Actor's page.

* Publisher Profile: [https://apify.com/glinty_fretwork](https://apify.com/glinty_fretwork)
