## Directory Structure

Some files and directories are omitted.

```text
├── dockerfiles
│   └── api
│       └── Dockerfile                  # Used to build a docker image for deployment
├── jest.config.js                      # Jest testing config
├── netlify.toml                        # Netlify web build config
├── package.json                        # Root Yarn commands, dev dependencies, workspaces, etc
├── packages                            # YOUtinerary packages
│   ├── api                             # YOUtinerary API for Google Maps data
│   │   ├── jest.config.js              # Jest testing config
│   │   ├── package.json                # YOUtinerary API dependencies and scripts
│   │   ├── src                         # source code
│   │   │   ├── cache.ts                # API response caching
│   │   │   ├── config.ts               # API configuration for keys and settings
│   │   │   ├── index.ts                # API server logic
│   │   │   ├── search.test.ts          # Google Maps API search tests
│   │   │   └── search.ts               # Google Maps API search functions
│   │   ├── tsconfig.json               # TypeScript config
│   ├── typescript                      # Common TypeScript configs
│   │   ├── package.json                # Dependencies (TypeScript)
│   │   └── tsconfig.json               # TypeScript config used in other packages
│   └── web                             # YOUtinerary frontend web package
│       ├── gatsby-browser.js           # Gatsby browser API
│       ├── gatsby-config.js            # Gatsby configuration
│       ├── gatsby-node.js              # Gatsby node API
│       ├── gatsby-ssr.js               # Gatsby serverside rendering API
│       ├── jest.config.js              # Jest testing config
│       ├── package.json                # Web dependencies and scripts
│       ├── src                         # Source code
│       │   ├── components              # React components
│       │   ├── images                  # Images duh
│       │   ├── itinerary               # YOUtinerary logic and functions
│       │   │   ├── api.ts              # API fetcher
│       │   │   ├── EventData.test.ts
│       │   │   ├── EventData.ts        # Class for storing event data
│       │   │   ├── PlanHelpers.test.ts
│       │   │   ├── PlanHelpers.ts      # Helper functions for manipulating itineraries
│       │   │   ├── store.test.ts
│       │   │   └── store.ts            # Persistence functions
│       │   ├── pages                   # Pages on the website
│       │   └── styles
│       │       ├── fonts.css           # Custom external fonts
│       │       └── style.less          # Custom styles
│       ├── tsconfig.json
├── README.md
└── yarn.lock
```

component overview

## API

[More detailed about inner workings of API](https://github.com/drklee3/YOUtinerary/wiki/Packages#api)

## Web