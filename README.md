# AlphaPal

AI Agent Smart Pay on Injective.

AlphaPal is a Web3 smart payment and asset management prototype for AI agents. It enables AI agents to make autonomous payments, split revenue, manage budgets, and allocate idle assets under policy controls.

## Live Demo

After enabling GitHub Pages, the demo will be available at:

```text
https://YOUR_USERNAME.github.io/alphapal/
```

The GitHub Pages entry file is:

```text
index.html
```

## What It Shows

The demo presents an AI agent payment console:

- Agent scenario selection
- Agent treasury budget setup
- Autonomous payment simulation
- Revenue split visualization
- Reserve, Yield Buffer, INJ Momentum, and Safety Lock allocation
- Policy Guard rejection flow
- Injective sandbox execution log

## Why AlphaPal

AI agents are becoming task-executing economic actors. They will need to buy data, pay for compute, reward contributors, receive revenue, and split income among multiple stakeholders.

AlphaPal provides a controlled treasury layer for that future.

## Core Modules

| Module | Description |
|---|---|
| Agent Budget | Configure total treasury, single-payment limit, daily limit, and risk level |
| Autonomous Payment | Let AI agents pay approved services during task execution |
| Revenue Split | Split income between developers, model providers, data providers, treasury, and protocol |
| Asset Manager | Allocate idle funds into Reserve, Yield Buffer, INJ Momentum, and Safety Lock |
| Policy Guard | Block overspending, unauthorized recipients, and high-risk actions |

## Documentation

- [Product Brief](docs/product-brief.md)
- [Architecture](docs/architecture.md)
- [Demo Guide](docs/demo-guide.md)

## Suggested Repository Structure

```text
alphapal/
├── index.html
├── README.md
└── docs/
    ├── product-brief.md
    ├── architecture.md
    └── demo-guide.md
```

## Deploy With GitHub Pages

1. Create a new GitHub repository named `alphapal`.
2. Upload all files from this folder.
3. Go to `Settings`.
4. Open `Pages`.
5. Set source to `Deploy from a branch`.
6. Select branch `main`.
7. Select folder `/root`.
8. Save.

Your demo URL will be:

```text
https://YOUR_USERNAME.github.io/alphapal/
```

## Disclaimer

This is a prototype demo. It does not connect to a real wallet, send real transactions, manage real assets, or provide financial advice. All payment, split, and asset management flows are simulated.

