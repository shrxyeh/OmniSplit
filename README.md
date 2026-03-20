# OmniSplit — Cross-Chain Expense Sharing

OmniSplit is a decentralized expense-splitting application built for the multi-chain world. Track shared expenses instantly using off-chain state channels (gasless, real-time), and settle debts across 20+ blockchains in a single click.

---

## Overview

| Layer | Integration |
|-------|-------------|
| Off-Chain State | Yellow Network (state channels for gasless tracking) |
| Cross-Chain Settlement | LI.FI (optimal bridge routing) |
| Identity | ENS (human-readable names and avatars) |

---

## The Problem

People hold assets across different blockchains. Alice is on Arbitrum, Bob prefers Polygon, Charlie holds ETH on mainnet. Splitting a dinner bill or vacation costs becomes a manual nightmare of bridging, swapping, and waiting. OmniSplit eliminates this friction.

---

## Features

### Instant Expense Tracking
- Add expenses with zero gas fees and no block confirmations
- State channels enable real-time sync across all group participants
- Off-chain cryptographic signatures keep everything fast and free

### Cross-Chain Settlements
- Settle debts across 20+ blockchains in one transaction
- LI.FI automatically finds the optimal bridging and swap route
- Pay from any chain; recipient receives on their preferred chain

### Smart Balance Calculation
- Automatic debt simplification minimizes required transactions
- Real-time balance updates as expenses are added
- Clear "You owe" and "You are owed" display

### Preferred Chain Selection
- Each user selects which chains they want to receive funds on
- Settlement options filter automatically to match recipient preferences

### Group Management
- Create expense groups for trips, shared living, or events
- Add members by Ethereum address or ENS name
- ENS avatars and names displayed automatically
- Real-time sync across all devices and tabs

### Multi-Auth Support
- Connect any wallet (MetaMask, WalletConnect, etc.)
- Email sign-up with embedded wallets for newcomers
- Powered by Privy for seamless onboarding

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | Next.js 16 (App Router) |
| Frontend | React 19, TypeScript 5, Tailwind CSS 4 |
| State Channels | Yellow Network (`@erc7824/nitrolite`) |
| Cross-Chain | LI.FI SDK |
| Authentication | Privy |
| Database | Firebase Realtime Database |
| Ethereum | Wagmi 3, Viem 2, Ethers 6 |
| State Management | Zustand |

---

## Supported Chains

**Primary:**
- Ethereum Mainnet
- Polygon
- Arbitrum
- Optimism
- BNB Chain (BSC)

**Via LI.FI (20+ chains):**
- Base, Avalanche, Fantom, zkSync, and more

---

## How It Works

### 1. Create or Join a Group
A group creator opens a Yellow Network state channel session. Participants join using the session ID. Group metadata persists via Firebase for cross-device access.

### 2. Add Expenses (Off-Chain, Gasless)
When an expense is added:
1. It is immediately reflected in local state
2. Signed and broadcast to the Yellow Network state channel
3. Synced to Firebase for persistence
4. All participants see the update in real-time — no gas, no waiting

### 3. View Balances
The app calculates net balances automatically:
- **Positive balance** — you are owed money
- **Negative balance** — you owe money

Debts are simplified to minimize the total number of settlement transactions.

### 4. Settle Up (Cross-Chain)
1. Click "Settle" on any outstanding debt
2. Select your source chain (where your funds currently are)
3. The app checks the recipient's preferred chains
4. LI.FI finds the best route (bridge and swap if needed)
5. One transaction — funds arrive on the destination chain
6. Transaction hash recorded for full transparency

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         Frontend                            │
│           Next.js 16 + React 19 + Tailwind CSS              │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│ Yellow Network│    │    Firebase   │    │     LI.FI     │
│ State Channel │    │   Realtime DB │    │   Bridging    │
│  (Off-chain)  │    │  (Persistence)│    │ (Settlement)  │
└───────────────┘    └───────────────┘    └───────────────┘
        │                     │                     │
        └─────────────────────┴─────────────────────┘
                              │
                    ┌─────────▼─────────┐
                    │   Privy Auth +    │
                    │   Wagmi / Viem    │
                    └───────────────────┘
```

---

## Project Structure

```
omnisplit/
├── app/                    # Next.js App Router pages
│   ├── page.tsx            # Homepage
│   ├── create/             # Create group flow
│   ├── join/               # Join group flow
│   ├── dashboard/          # User dashboard
│   └── group/[id]/         # Group detail page
├── components/             # React components
│   ├── ChainSelector.tsx   # Multi-chain preference picker
│   ├── SettlementModal.tsx # Cross-chain settlement UI
│   └── ...
├── lib/
│   ├── yellow/             # Yellow Network integration
│   ├── lifi/               # LI.FI cross-chain service
│   ├── firebase/           # Database operations
│   ├── ens/                # ENS resolution
│   ├── config/             # Chains, providers, Privy setup
│   └── store.ts            # Zustand state management
└── public/                 # Static assets
```

---

## Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/omnisplit.git
   cd omnisplit
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables in `.env.local`:
   ```bash
   # Authentication
   NEXT_PUBLIC_PRIVY_APP_ID=your_privy_app_id
   NEXT_PUBLIC_ALCHEMY_API_KEY=your_alchemy_key

   # Firebase
   NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
   NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
   NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
   NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
   NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
   NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
   NEXT_PUBLIC_FIREBASE_DATABASE_URL=https://your_project.firebaseio.com

   # Optional
   NEXT_PUBLIC_LIFI_API_KEY=your_lifi_key
   NEXT_PUBLIC_YELLOW_NETWORK_RPC=wss://clearnet.yellow.com/ws
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000)

---

## Data Models

### User
```typescript
interface User {
  address: string;            // Wallet address
  ensName?: string;           // Resolved ENS name
  ensAvatar?: string;         // ENS profile avatar
  preferredChains?: number[]; // Chain IDs for receiving funds
}
```

### Expense
```typescript
interface Expense {
  id: string;
  amount: number;
  description: string;
  paidBy: string;             // Payer's wallet address
  splitAmong: string[];       // Addresses sharing the expense
  timestamp: number;
  currency: string;           // e.g. "USDC"
}
```

### Settlement
```typescript
interface Settlement {
  id: string;
  from: string;               // Payer address
  to: string;                 // Recipient address
  amount: number;
  currency: string;
  fromChain?: number;         // Source chain ID
  toChain?: number;           // Destination chain ID
  status: 'pending' | 'processing' | 'completed' | 'failed';
  txHash?: string;            // On-chain transaction hash
  timestamp: number;
}
```

---

## Key Integrations

### Yellow Network
State channels for instant, gasless expense tracking. Messages are signed off-chain and synced via WebSocket to all participants. No blockchain transactions are required until settlement.

### LI.FI
Aggregates 20+ bridges and DEXs to find optimal cross-chain routes. Handles the full complexity of bridging and swapping in a single user transaction.

### Firebase
Real-time database for group metadata persistence. Enables instant synchronization across devices and browser tabs.

### Privy
Unified authentication supporting both crypto-native users (wallet connect) and newcomers (email with embedded wallets).

### ENS
Automatic resolution of Ethereum Name Service names and avatars, making addresses human-readable throughout the app.

---

## Use Cases

- **Travel Groups** — Split hotels, meals, and activities across a trip
- **Shared Living** — Monthly rent, utilities, and groceries
- **Event Planning** — Parties, group gifts, and community events
- **Team Expenses** — Work lunches, supplies, and subscriptions
- **DAO Operations** — Multi-chain treasury expense tracking

---

## License

MIT
