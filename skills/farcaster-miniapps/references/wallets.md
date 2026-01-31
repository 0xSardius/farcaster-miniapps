# Wallet Integration Reference

Complete guide to integrating Ethereum and Solana wallets in Farcaster Mini Apps.

## Overview

Mini Apps can interact with user wallets seamlessly - no wallet selection dialogs or connection flows required. The Farcaster client handles wallet connectivity.

## Ethereum (EVM) Integration

### Setup with Wagmi (Recommended)

```bash
npm install wagmi viem @farcaster/miniapp-wagmi-connector @tanstack/react-query
```

#### 1. Create Config

```typescript
// config.ts
import { http, createConfig } from 'wagmi'
import { base, mainnet, optimism, arbitrum } from 'wagmi/chains'
import { farcasterMiniApp } from '@farcaster/miniapp-wagmi-connector'

export const config = createConfig({
  chains: [base, mainnet, optimism, arbitrum],
  connectors: [farcasterMiniApp()],
  transports: {
    [base.id]: http(),
    [mainnet.id]: http(),
    [optimism.id]: http(),
    [arbitrum.id]: http(),
  },
})
```

#### 2. Setup Providers

```tsx
// providers.tsx
'use client'

import { WagmiProvider } from 'wagmi'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { config } from './config'

const queryClient = new QueryClient()

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <WagmiProvider config={config}>
      <QueryClientProvider client={queryClient}>
        {children}
      </QueryClientProvider>
    </WagmiProvider>
  )
}
```

#### 3. Connect and Use

```tsx
import { useAccount, useConnect, useDisconnect } from 'wagmi'

function WalletConnect() {
  const { isConnected, address, chain } = useAccount()
  const { connect, connectors, isPending } = useConnect()
  const { disconnect } = useDisconnect()

  if (isConnected) {
    return (
      <div>
        <p>Connected: {address}</p>
        <p>Chain: {chain?.name}</p>
        <button onClick={() => disconnect()}>Disconnect</button>
      </div>
    )
  }

  return (
    <button
      onClick={() => connect({ connector: connectors[0] })}
      disabled={isPending}
    >
      {isPending ? 'Connecting...' : 'Connect Wallet'}
    </button>
  )
}
```

### Reading Contract Data

```tsx
import { useReadContract } from 'wagmi'

const abi = [
  {
    name: 'balanceOf',
    type: 'function',
    stateMutability: 'view',
    inputs: [{ name: 'account', type: 'address' }],
    outputs: [{ name: '', type: 'uint256' }],
  },
] as const  // CRITICAL: as const for type inference

function TokenBalance({ tokenAddress, userAddress }) {
  const { data, isLoading, error } = useReadContract({
    address: tokenAddress,
    abi,
    functionName: 'balanceOf',
    args: [userAddress],
  })

  if (isLoading) return <div>Loading...</div>
  if (error) return <div>Error: {error.message}</div>

  return <div>Balance: {data?.toString()}</div>
}
```

### Writing to Contracts

```tsx
import { useWriteContract, useWaitForTransactionReceipt } from 'wagmi'
import { parseEther } from 'viem'

function Transfer() {
  const { data: hash, writeContract, isPending, error } = useWriteContract()

  const { isLoading: isConfirming, isSuccess } = useWaitForTransactionReceipt({
    hash,
  })

  const handleTransfer = () => {
    writeContract({
      address: '0x...',
      abi,
      functionName: 'transfer',
      args: ['0xRecipient...', parseEther('1.0')],
    })
  }

  return (
    <div>
      <button onClick={handleTransfer} disabled={isPending}>
        {isPending ? 'Confirming...' : 'Transfer'}
      </button>
      {isConfirming && <p>Waiting for confirmation...</p>}
      {isSuccess && <p>Transaction confirmed!</p>}
      {error && <p>Error: {error.message}</p>}
    </div>
  )
}
```

### Batch Transactions (EIP-5792)

Execute multiple transactions in one user confirmation:

```tsx
import { useSendCalls } from 'wagmi'
import { parseEther, encodeFunctionData } from 'viem'

function ApproveAndSwap() {
  const { sendCalls, isPending } = useSendCalls()

  const handleApproveAndSwap = () => {
    sendCalls({
      calls: [
        // First: Approve token
        {
          to: '0xTokenAddress...',
          data: encodeFunctionData({
            abi: erc20Abi,
            functionName: 'approve',
            args: ['0xSpender...', parseEther('100')],
          }),
        },
        // Second: Execute swap
        {
          to: '0xDexAddress...',
          data: encodeFunctionData({
            abi: dexAbi,
            functionName: 'swap',
            args: [/* swap params */],
          }),
        },
      ],
    })
  }

  return (
    <button onClick={handleApproveAndSwap} disabled={isPending}>
      Approve & Swap
    </button>
  )
}
```

**Batch Transaction Notes:**
- Transactions execute sequentially, not atomically
- Each transaction is individually validated and scanned
- No paymaster support yet
- Available on all supported EVM chains

### Direct Provider Access

For non-React usage or custom integrations:

```typescript
import { sdk } from '@farcaster/miniapp-sdk'

const provider = sdk.wallet.getEthereumProvider()

// Use with viem
import { createWalletClient, custom } from 'viem'

const walletClient = createWalletClient({
  chain: base,
  transport: custom(provider),
})

const [address] = await walletClient.getAddresses()
```

## Solana Integration

### Setup with Wallet Adapter

```bash
npm install @farcaster/mini-app-solana @solana/wallet-adapter-react
```

#### 1. Provider Setup

```tsx
// App.tsx
import { FarcasterSolanaProvider } from '@farcaster/mini-app-solana'

const SOLANA_ENDPOINT = 'https://mainnet.helius-rpc.com/?api-key=YOUR_KEY'

function App() {
  return (
    <FarcasterSolanaProvider endpoint={SOLANA_ENDPOINT}>
      <Content />
    </FarcasterSolanaProvider>
  )
}
```

**Note:** `FarcasterSolanaProvider` wraps both `ConnectionProvider` and `WalletProvider` from `@solana/wallet-adapter-react`.

#### 2. Using Wallet Hooks

```tsx
import { useWallet, useConnection } from '@solana/wallet-adapter-react'
import { LAMPORTS_PER_SOL, SystemProgram, Transaction } from '@solana/web3.js'

function SolanaWallet() {
  const { publicKey, sendTransaction } = useWallet()
  const { connection } = useConnection()

  const handleSend = async () => {
    if (!publicKey) return

    const transaction = new Transaction().add(
      SystemProgram.transfer({
        fromPubkey: publicKey,
        toPubkey: recipientPubkey,
        lamports: 0.1 * LAMPORTS_PER_SOL,
      })
    )

    const signature = await sendTransaction(transaction, connection)
    await connection.confirmTransaction(signature, 'confirmed')
  }

  return (
    <div>
      <p>Address: {publicKey?.toBase58()}</p>
      <button onClick={handleSend}>Send 0.1 SOL</button>
    </div>
  )
}
```

### Wallet Standard (Non-React)

For non-React apps or custom integrations:

```typescript
// Import triggers wallet registration
import '@farcaster/mini-app-solana'

// Access via Wallet Standard
import { getWallets } from '@wallet-standard/app'

const { get } = getWallets()
const wallets = get()
const farcasterWallet = wallets.find(w => w.name === 'Farcaster')
```

### Low-Level Provider

```typescript
import { sdk } from '@farcaster/miniapp-sdk'

const provider = sdk.wallet.getSolanaProvider()

// Sign and send transaction
const signature = await provider.signAndSendTransaction(transaction)

// Sign message
const signedMessage = await provider.signMessage(message)
```

## Chain Detection

Check which chains are supported:

```typescript
const chains = await sdk.getChains()
// Returns CAIP-2 identifiers: ['eip155:1', 'eip155:8453', 'solana:mainnet']

// Check for specific chain
const supportsBase = chains.includes('eip155:8453')
const supportsSolana = chains.includes('solana:mainnet')
```

## Capability Detection

Check wallet capabilities:

```typescript
const capabilities = await sdk.getCapabilities()

const supportsEthereum = capabilities.includes('wallet.getEthereumProvider')
const supportsSolana = capabilities.includes('wallet.getSolanaProvider')
```

## Declaring Requirements

Specify required chains/capabilities in your manifest:

```json
{
  "miniapp": {
    "requiredChains": ["eip155:8453", "solana:mainnet"],
    "requiredCapabilities": [
      "wallet.getEthereumProvider",
      "wallet.getSolanaProvider"
    ]
  }
}
```

Clients that don't support these features won't try to render your app.

## Transaction Scanning

Modern Farcaster wallets scan transactions for security. New contracts may trigger false positives.

**Solution:** Register with [Blockaid](https://report.blockaid.io/verifiedProject) to verify your contracts.

## Common Patterns

### Check Connection Before Action

```tsx
function TransferButton() {
  const { isConnected } = useAccount()
  const { connect, connectors } = useConnect()
  const { writeContract } = useWriteContract()

  const handleClick = async () => {
    if (!isConnected) {
      await connect({ connector: connectors[0] })
    }
    writeContract({ /* ... */ })
  }

  return <button onClick={handleClick}>Transfer</button>
}
```

### Multi-Chain Support

```tsx
function ChainSelector() {
  const { chain } = useAccount()
  const { chains, switchChain, isPending } = useSwitchChain()

  return (
    <select
      value={chain?.id}
      onChange={(e) => switchChain({ chainId: Number(e.target.value) })}
      disabled={isPending}
    >
      {chains.map((c) => (
        <option key={c.id} value={c.id}>
          {c.name}
        </option>
      ))}
    </select>
  )
}
```

### Error Handling

```tsx
import { BaseError, ContractFunctionRevertedError } from 'viem'

try {
  await writeContract({ /* ... */ })
} catch (err) {
  if (err instanceof BaseError) {
    const revertError = err.walk(e => e instanceof ContractFunctionRevertedError)
    if (revertError instanceof ContractFunctionRevertedError) {
      console.log('Contract reverted:', revertError.data?.errorName)
    }
  }
}
```

## Token Actions (Alternative)

For simple token operations, use SDK actions instead of direct wallet calls:

```typescript
// Swap
await sdk.actions.swapToken({
  sellToken: 'eip155:8453/erc20:0x...',
  buyToken: 'eip155:10/native',
  sellAmount: '1000000',
})

// Send
await sdk.actions.sendToken({
  token: 'eip155:8453/erc20:0x...',
  amount: '1000000',
  recipientFid: 3,
})
```

These open native UIs and handle the complexity for you.
