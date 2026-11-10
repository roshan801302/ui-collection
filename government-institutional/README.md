# Government & Institutional Registration

Broad-category index for **Government & Institutional Registration** samples.

## Summary
| Field | Value |
|---|---|
| Folder | `government-institutional` |
| Sub-categories | 10 |
| Variants per sub-category | 10 |
| Pages per variant | 2 (`customer.html`, `admin.html`) |
| UI pairs | 100 |
| Total pages | 200 |

## Sub-categories
| Folder | Index | Guide | Pairs | Pages |
|---|---|---|---:|---:|
| `industry-business-registration` | [Industry Business Registration](./industry-business-registration/index.html) | [README](./industry-business-registration/README.md) | 10 | 20 |
| `government-service-registration` | [Government Service Registration](./government-service-registration/index.html) | [README](./government-service-registration/README.md) | 10 | 20 |
| `educational-institute-registration` | [Educational Institute Registration](./educational-institute-registration/index.html) | [README](./educational-institute-registration/README.md) | 10 | 20 |
| `healthcare-facility-registration` | [Healthcare Facility Registration](./healthcare-facility-registration/index.html) | [README](./healthcare-facility-registration/README.md) | 10 | 20 |
| `ngo-nonprofit-registration` | [Ngo Nonprofit Registration](./ngo-nonprofit-registration/index.html) | [README](./ngo-nonprofit-registration/README.md) | 10 | 20 |
| `vendor-supplier-registration` | [Vendor Supplier Registration](./vendor-supplier-registration/index.html) | [README](./vendor-supplier-registration/README.md) | 10 | 20 |
| `professional-license-registration` | [Professional License Registration](./professional-license-registration/index.html) | [README](./professional-license-registration/README.md) | 10 | 20 |
| `cooperative-society-registration` | [Cooperative Society Registration](./cooperative-society-registration/index.html) | [README](./cooperative-society-registration/README.md) | 10 | 20 |
| `trust-foundation-registration` | [Trust Foundation Registration](./trust-foundation-registration/index.html) | [README](./trust-foundation-registration/README.md) | 10 | 20 |
| `startup-msme-registration` | [Startup Msme Registration](./startup-msme-registration/index.html) | [README](./startup-msme-registration/README.md) | 10 | 20 |

## Variant Guidance
- `main/classic`: UCD baselines for clarity and familiarity.
- `modern/premium`: visual storytelling and polished presentation.
- `minimal/compact`: goal-directed, low-friction task UIs.
- `mobile-first/express`: Lean UX, fast conversion/mobile flows.
- `service-plus/booking`: contextual workflows (service ops, scheduling, transactions).

## Run
```bash
cd ui-collection
python3 -m http.server 8000
```
Open `http://localhost:8000/government-institutional/<sub-category>/index.html`.
