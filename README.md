# ConvertShare

**Could this New York City office building become housing?** Enter an address to see the building's profile and a preliminary eligibility check for office-to-residential conversion.

First place, 2026 ConTech Alliance Hackathon. Built by a team of four as a [four-hour prototype](https://www.civil.columbia.edu/news/columbia-ceem-student-rachel-huang-wins-first-place-contech-alliance-hackathon).

**[Try the live app](https://convertshare.lovable.app)** (for example, `120 Broadway`)

![Eligibility result for 120 Broadway: all five checks pass](docs/images/eligibility-120-broadway.png)

## Why it exists

Zoning, permit, valuation and rent data for a New York building sit in separate places. That makes even a first look at a conversion slow. ConvertShare starts from one address and helps answer one early question: is this building worth a closer look?

## What it checks

The eligibility check is based on the [467-m tax program and City of Yes zoning rules](https://comptroller.nyc.gov/reports/office-to-residential-conversions-in-nyc-economics-and-fiscal-estimates/).

| Check | Passes when | Why it matters |
| --- | --- | --- |
| Current use | The land use is commercial or office, or the building class is office, loft or store | 467-m applies to non-residential buildings |
| Not a hotel | The building class does not start with `H` | Hotels are excluded from 467-m |
| Zoning | The primary district is on the app's list of districts that allow housing | Housing has to be allowed on the site |
| Age | Built before 1991 | City of Yes extended conversion rules to buildings of this age |
| Floor area ratio (FAR) | FAR is 12 or less, or the building predates 1968 | State law caps residential FAR at 12, with an exception for older buildings that include income-restricted homes |

The app also notes whether a building is in Manhattan south of 96th Street, where the 467-m tax exemption is deeper (90% instead of 65%).

## Worked example: 120 Broadway

120 Broadway is a 41-story building from 1915 with an FAR of 30.1. It passes all five checks; the FAR check passes because the building predates 1968.

The team's cost calculator, a separate prototype, then compared three levels of investment:

| | Lean | Medium | Luxury |
| --- | --- | --- | --- |
| Conversion cost per sq ft | $250 | $400 | $600 |
| Annual rent per sq ft | $45 | $85 | $120 |
| Total development cost | $706M | $990M | $1,403M |
| Net operating income | $30.4M | $67.8M | $100.8M |
| **Yield on cost** | **4.30%** | **6.85%** | **7.19%** |

Yield on cost is net operating income divided by total development cost (acquisition, hard costs and soft costs). The rents and costs are the calculator's default assumptions, not market findings. Under them, the lean conversion yields least because its lower rent outweighs its lower cost.

## What is in this repository

This repository holds the main app: address search, property profile and eligibility check.

The hackathon project also included three companion prototypes, which the app links to under "Next Steps". Their code is not in this repository, and the links currently require a Lovable login.

- **Permit Insight Pro:** permit history, open violations and a permit risk score
- **NYC Conversion Insights:** the cost and yield calculator used above
- **Rental Value Finder:** rental listings for comparison

## Data sources

| Source | Used for |
| --- | --- |
| [NYC GeoSearch](https://geosearch.planninglabs.nyc) | Turning an address into a tax lot and building ID |
| [PLUTO](https://data.cityofnewyork.us/d/64uk-42ks) | Zoning, building class, age, floors and floor area |
| [DOB BIS job filings](https://data.cityofnewyork.us/d/ic3t-wcy2), [DOB NOW permits](https://data.cityofnewyork.us/d/rbx6-tga4), [DOB violations](https://data.cityofnewyork.us/d/3h2n-5cm9) | Permit and violation records. The app requests these but does not display them yet. |

## Run it locally

Built with React, TypeScript, Vite and Tailwind CSS, using [Lovable](https://lovable.dev). No API keys are needed.

```bash
npm install
npm run dev
```

## Limits

- This is a hackathon prototype and a first screen only. It is not legal, financial or engineering advice.
- The check does not cover every 467-m requirement, such as income-restricted homes or how much of the original building must be kept.
- Zoning is matched by district prefix. All `M1` manufacturing districts currently pass, which is probably too broad.
- The companion prototypes used AI-generated summaries, which can be wrong. Verify any result with a qualified professional.
