# ConvertShare

ConvertShare checks whether a New York City office building could be converted to housing. You type in an address and get the building's profile, plus a first read on whether it's eligible.

Four of us built it as a four-hour prototype at the 2026 ConTech Alliance Hackathon, where it won first place.

[Try the live app](https://convertshare.lovable.app) with an address like `120 Broadway`.

![ConvertShare home screen with an address search box](docs/images/home.jpg)

## Demo

[![Screen recording of ConvertShare and its companion prototypes](docs/images/demo.gif)](docs/demo.mp4)

The recording walks through the main app and the three companion prototypes. [Watch it as a video](docs/demo.mp4) (27 seconds, no sound). It uses two different addresses along the way, so the building in the eligibility step isn't the one in the permit and cost steps. The 120 Broadway example below follows a single building.

## Why we built it

If you want to know whether an office building is worth converting, you have to look up its zoning, permits, valuation and local rents in separate places. That's slow, especially when all you need is a yes or no on whether to keep looking. We wanted one address to be enough to start.

## The eligibility check

The rules come from the 467-m tax program and the City of Yes zoning changes. We used the [NYC Comptroller's report](https://comptroller.nyc.gov/reports/office-to-residential-conversions-in-nyc-economics-and-fiscal-estimates/) as our reference.

| Check | Passes when | Why it matters |
| --- | --- | --- |
| Current use | The land use is commercial or office, or the building class is office, loft or store | 467-m is for non-residential buildings |
| Not a hotel | The building class doesn't start with `H` | 467-m excludes hotels |
| Zoning | The primary district is on the app's list of districts that allow housing | Housing has to be allowed on the site |
| Age | Built before 1991 | City of Yes opened conversion rules to buildings of this age |
| Floor area ratio (FAR) | FAR is 12 or less, or the building predates 1968 | State law caps residential FAR at 12, with an exception for older buildings that include income-restricted homes |

Location matters too. In Manhattan south of 96th Street, the 467-m tax exemption is 90% instead of 65%, so the app points that out.

## Example: 120 Broadway

120 Broadway has 41 floors, dates from 1915 and has an FAR of 30.1. That's far above the cap of 12, but it still passes all five checks because it was built before 1968.

![Map and property profile for 120 Broadway](docs/images/property-profile-120-broadway.jpg)

![Eligibility result for 120 Broadway: all five checks pass](docs/images/eligibility-120-broadway.png)

Permits tell a less tidy story. Permit Insight Pro, one of our companion prototypes, gave the building a risk score of 50 out of 100 because of 10 open violations.

![Permit risk score, timeline and compliance flags for 120 Broadway](docs/images/permit-risk-120-broadway.png)

We then ran it through our cost calculator, another companion prototype, at three levels of investment:

| | Lean | Medium | Luxury |
| --- | --- | --- | --- |
| Conversion cost per sq ft | $250 | $400 | $600 |
| Annual rent per sq ft | $45 | $85 | $120 |
| Total development cost | $706M | $990M | $1,403M |
| Net operating income | $30.4M | $67.8M | $100.8M |
| Yield on cost | 4.30% | 6.85% | 7.19% |

![Charts comparing total development cost and yield on cost for the three scenarios](docs/images/cost-and-yield-120-broadway.png)

Yield on cost is net operating income divided by total development cost, which covers acquisition plus hard and soft costs. The cheapest conversion has the lowest yield here: it saves on construction but gives up more in rent. Keep in mind that the rents and costs are the calculator's defaults. They aren't market data.

Every input can be changed, including added floor area and new floors. This screen shows a different, smaller building with 2,000 sq ft and three floors added:

![Cost calculator with editable inputs and results for lean, medium and luxury scenarios](docs/images/cost-calculator.png)

## What's in this repo

This is the main app. It handles the address search and property profile, then runs the eligibility check.

The three companion prototypes are separate. The app links to them under "Next Steps", but their code isn't here and the links currently ask for a Lovable login.

- Permit Insight Pro shows a building's permit history and open violations, with a risk score.
- NYC Conversion Insights is the cost calculator from the example above.
- Rental Value Finder looks up rental listings to compare.

## Data sources

| Source | What we use it for |
| --- | --- |
| [NYC GeoSearch](https://geosearch.planninglabs.nyc) | Turning an address into a tax lot and building ID |
| [PLUTO](https://data.cityofnewyork.us/d/64uk-42ks) | Zoning, building class, age, floors and floor area |
| [DOB BIS job filings](https://data.cityofnewyork.us/d/ic3t-wcy2), [DOB NOW permits](https://data.cityofnewyork.us/d/rbx6-tga4), [DOB violations](https://data.cityofnewyork.us/d/3h2n-5cm9) | Permit and violation records. The app requests these but doesn't show them yet. |

## Run it locally

The app uses React, TypeScript, Vite and Tailwind CSS, and we built it with [Lovable](https://lovable.dev). You don't need any API keys.

```bash
npm install
npm run dev
```

## Limits

This is a hackathon prototype. Use it as a first screen, not as legal, financial or engineering advice, and check any result with a qualified professional.

- 467-m has requirements we don't check, such as income-restricted homes and how much of the original building has to stay.
- Zoning is matched by district prefix. Every `M1` manufacturing district passes right now, which is probably too broad.
- The companion prototypes used AI-generated summaries, and those can be wrong.
