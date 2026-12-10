# GannetX — Multi-Chain GM and Token Factory Frontend

**Live demo:** https://multichain-gm.vercel.app/


GannetX is a web frontend for daily onchain engagement: users connect a wallet, send a "GM" check-in on the chain of their choice, build streaks, and see where they rank, and creators can deploy a token through a no-code factory interface. The product was iterated as a single codebase from 2025 into 2026, growing from a multi-chain GM page into a small onchain terminal with leaderboards, quests, referrals and token management.

**Scope of this repository.** This repo contains the frontend and its integration layer only: the Next.js application, contract ABIs (`src/abis/`), chain and contract-address configuration (`src/utils/constants.ts`), subgraph clients and API routes. It does not contain Solidity source code; the contracts it talks to are external deployments referenced by ABI and address. Contract behavior should be verified against the deployed contracts on a block explorer, not inferred from this repository.

## Features

- **Multi-chain daily GM** — a check-in grid covering mainnet configurations for Base, Optimism, Linea, Lisk, Ink and Soneium, plus testnets including Base Sepolia, Tea Sepolia, Arbitrum Sepolia, OP Sepolia, Lisk Sepolia, Ink and Soneium testnets, Monad, MegaETH, Unichain and Abstract testnets, and Incentiv. Each chain entry carries its RPC URL, explorer, contract address and ABI in `src/utils/constants.ts`.
- **Token factory UI** — a deploy flow (`/deploy`, `TokenFactory.tsx`) using the `GannetXTokenFactory` ABI, a simpler per-chain deploy path (`SimpleDeploy.tsx`, `src/utils/constantsDeploy.ts`), and an AI-assisted contract builder interface (`AIContractBuilder.tsx`).
- **Token management** — a management dashboard (`ManagementDashboard.tsx`) listing a user's deployed tokens through the `/api/management/user-tokens` route, with whitelist management and factory statistics (`/api/factory-stats`).
- **Engagement layer** — leaderboards, per-chain user statistics and an activity heatmap driven by subgraph data (`src/hooks/useSubgraph.ts`, `src/graphql/queries.ts`), plus a quest dashboard (`QuestDashboard.tsx`, `src/services/questService.ts`).
- **Referrals** — referral registration and sharing modals backed by a dedicated referral subgraph and contract ABI (`src/services/referralService.ts`, `src/graphql/referralQueries.ts`).
- **Onchain chat** — a chat sidebar (`GannetXChatSidebar.tsx`) using the `GannetXInteractiveChat` ABI.
- **Base attribution** — transactions include the ERC-8021 builder-code data suffix defined in `src/utils/constants.ts` for Base onchain attribution.
- **Wallet connection** — a custom connect modal and button built on thirdweb, wagmi/viem and Coinbase OnchainKit, with React Query for data fetching.

## Tech stack

- Next.js 15 (Pages Router) with React 19 and TypeScript
- Tailwind CSS 3, Framer Motion, Lucide and React Icons
- wagmi 2 and viem 2, thirdweb 5, Coinbase OnchainKit, MetaMask SDK; ethers 5 is also present as a legacy dependency
- Apollo Client 4 with GraphQL for subgraph queries (The Graph), TanStack Query

## Architecture

```
src/pages/        Routes: index (GM terminal), deploy, mint, plus API routes
                  under pages/api (factory stats, token management)
src/components/   UI: chain grid, token factory, leaderboards, quest and
                  referral modals, chat sidebar, wallet connection
src/abis/         Contract ABIs: GM (mainnet/testnet), token factory,
                  token, simple deploy, referral, interactive chat
src/utils/        Chain/contract configuration (constants.ts,
                  constantsDeploy.ts), subgraph and Apollo clients, web3
                  helpers, token storage
src/hooks/        Wallet state, subgraph, quest, referral and per-chain
                  user-statistics hooks
src/services/     Quest, referral and subgraph service layers
src/graphql/      Subgraph queries for stats and referrals
src/client.ts     thirdweb client setup
```

The browser talks directly to chain RPC endpoints and subgraphs; the two API routes proxy factory and token-management queries that need server-side aggregation. Chain RPC URLs and contract addresses have public fallback defaults in the constants files and can be overridden per deployment through environment variables.

## Running locally

Requirements: Node.js 20 or newer.

```bash
npm install
npm run dev
```

Then open http://localhost:3000. There is no `.env.example` in this repository yet; the application reads the following variable names from the environment (all optional where a public fallback exists in `src/utils/constants.ts`):

| Variable | Purpose |
| --- | --- |
| `NEXT_PUBLIC_THIRDWEB_CLIENT_ID` | thirdweb client ID for wallet connection |
| `NEXT_PUBLIC_CONTRACT_ADDRESS` | GM contract address (Tea Sepolia default) |
| `NEXT_PUBLIC_GANNETX_TOKEN_FACTORY_ADDRESS` | Token factory contract address |
| `NEXT_PUBLIC_GANNETX_CHAT_CONTRACT_ADDRESS` | Interactive chat contract address |
| `NEXT_PUBLIC_REFERRAL_SUBGRAPH_URL` | Referral subgraph endpoint |
| `NEXT_PUBLIC_CHECKIN_FEE` | GM check-in fee configuration |
| `NEXT_PUBLIC_TEA_SEPOLIA_RPC_URL`, `NEXT_PUBLIC_TEA_SEPOLIA_CHAIN_ID`, `NEXT_PUBLIC_TEA_BLOCK_EXPLORER` | Tea Sepolia network overrides |
| `<CHAIN>_RPC_URL`, `<CHAIN>_CONTRACT_ADDRESS` | Per-chain overrides, e.g. `BASE_MAINNET_RPC_URL`, `OP_SEPOLIA_CONTRACT_ADDRESS` |
| `NEXT_PUBLIC_<CHAIN>_SIMPLE_DEPLOY_ADDRESS` | Per-chain simple-deploy addresses (Base, Soneium, Ink, OP, Lisk, Linea) |

Other scripts: `npm run build`, `npm run start`, and `npm run lint`. The repository has no automated test suite.

## Status

Product frontend iterated through 2025–2026; the current package version is 0.1.0. **Live demo:** https://multichain-gm.vercel.app/ — the project's original domain expired and was not renewed, but the Vercel deployment remains live; you can also run the app locally (see above) to evaluate it. Known maintenance items before further production use: `axios` is pinned at 1.4.0 and `ethers` at 5.7.2, both older major lines that should be upgraded, and an `.env.example` should be added so the configuration above is discoverable from the repo itself.
