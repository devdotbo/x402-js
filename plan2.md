# x402 Deno Neutral Facilitator - Implementation Plan

## Executive Summary

This document outlines the design and implementation plan for a production-ready, neutral x402 facilitator service built on Deno 2+. The facilitator will serve as a reference implementation demonstrating best practices for payment verification and settlement while providing a complete developer experience through tRPC APIs, WebSocket event streaming, and a comprehensive client SDK.

## Background & Context

### The x402 Protocol

x402 is an HTTP-based payment protocol that enables AI agents and web services to autonomously pay for API access, data, and digital services. By leveraging the HTTP 402 "Payment Required" status code, x402 eliminates the need for API keys, subscriptions, and manual payment processing.

**Core Payment Flow:**
1. Client requests a protected resource
2. Server responds with 402 Payment Required + payment requirements
3. Client creates and signs payment authorization
4. Client retries request with X-PAYMENT header
5. Server verifies payment with facilitator
6. Server fulfills request and settles payment
7. Server responds with resource + X-PAYMENT-RESPONSE header

### Role of the Facilitator

A facilitator is a neutral third-party service that handles:
- **Verification**: Validating payment signatures and requirements
- **Settlement**: Submitting transactions to blockchain networks
- **Abstraction**: Hiding blockchain complexity from resource servers

This allows resource servers to accept payments without running blockchain nodes, managing wallets, or handling gas fees.

## Architecture Overview

### System Components

```
┌─────────────────────────────────────────────────────────┐
│                   Deno Facilitator                      │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │   HTTP/REST  │  │    tRPC      │  │  WebSocket   │ │
│  │   Endpoints  │  │   Procedures │  │  Event Stream│ │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘ │
│         │                 │                 │          │
│         └─────────────────┴─────────────────┘          │
│                           │                            │
│              ┌────────────┴────────────┐               │
│              │   Facilitator Core      │               │
│              │  - verify()             │               │
│              │  - settle()             │               │
│              │  - supported()          │               │
│              └────────────┬────────────┘               │
│                           │                            │
│         ┌─────────────────┴─────────────────┐          │
│         │                                   │          │
│    ┌────▼─────┐                      ┌─────▼────┐     │
│    │  Schemes │                      │  Chains  │     │
│    │  - exact │                      │  - EVM   │     │
│    │  - upto  │                      │  - SVM   │     │
│    └──────────┘                      └──────────┘     │
│                                                        │
└────────────────────────────────────────────────────────┘
         │                                      │
         ▼                                      ▼
┌──────────────────┐                  ┌──────────────────┐
│   Client SDK     │                  │   Blockchains    │
│  - HTTP Client   │                  │  - Base          │
│  - tRPC Client   │                  │  - Ethereum      │
│  - WS Subscriber │                  │  - Solana        │
│  - Wallet Utils  │                  │  - Sui (future)  │
└──────────────────┘                  └──────────────────┘
```

### Technology Stack

**Runtime & Core:**
- **Deno 2+** - TypeScript-native runtime with built-in security
- **Deno Standard Library** - HTTP server, WebSocket, logging, testing

**Blockchain Integration:**
- **viem** - Ethereum interactions (via npm compatibility)
- **@solana/web3.js** - Solana interactions (via npm compatibility)
- **@solana/kit** - Solana wallet utilities

**API Layer:**
- **@trpc/server** - Type-safe RPC framework
- **Zod** - Runtime validation and TypeScript inference

**Testing:**
- **Deno.test** - Built-in test runner
- **@std/testing** - Assertion library
- **Mock RPCs** - In-memory blockchain simulators

## Project Structure

```
x402-deno-facilitator/
├── deno.json                         # Deno configuration
├── deno.lock                         # Dependency lockfile
├── import_map.json                   # Import path aliases
├── .env.example                      # Environment template
├── README.md                         # Getting started guide
├── ARCHITECTURE.md                   # System design docs
│
├── src/
│   ├── main.ts                       # Application entry point
│   │
│   ├── server/
│   │   ├── http.ts                   # HTTP server setup
│   │   ├── websocket.ts              # WebSocket handler
│   │   ├── config.ts                 # Configuration management
│   │   └── middleware/
│   │       ├── logger.ts             # Request logging
│   │       ├── cors.ts               # CORS handling
│   │       └── errors.ts             # Error handling
│   │
│   ├── facilitator/
│   │   ├── core.ts                   # Main verify/settle logic
│   │   ├── verify.ts                 # Verification coordinator
│   │   ├── settle.ts                 # Settlement coordinator
│   │   └── supported.ts              # Capability discovery
│   │
│   ├── schemes/
│   │   ├── registry.ts               # Scheme registration
│   │   ├── types.ts                  # Scheme interfaces
│   │   │
│   │   └── exact/
│   │       ├── evm/
│   │       │   ├── verify.ts         # EIP-712 signature validation
│   │       │   ├── settle.ts         # USDC transferWithAuthorization
│   │       │   └── types.ts          # EVM-specific types
│   │       │
│   │       └── svm/
│   │           ├── verify.ts         # Solana signature validation
│   │           ├── settle.ts         # SPL token transfer
│   │           └── types.ts          # SVM-specific types
│   │
│   ├── chains/
│   │   ├── registry.ts               # Network registration
│   │   ├── types.ts                  # Chain interfaces
│   │   │
│   │   ├── evm/
│   │   │   ├── client.ts             # Viem public/wallet clients
│   │   │   ├── networks.ts           # Base, Ethereum, etc.
│   │   │   └── contracts/
│   │   │       └── usdc.ts           # USDC contract ABIs
│   │   │
│   │   └── svm/
│   │       ├── client.ts             # Solana connection
│   │       ├── networks.ts           # Mainnet, devnet
│   │       └── tokens/
│   │           └── usdc.ts           # USDC token config
│   │
│   ├── trpc/
│   │   ├── context.ts                # Request context
│   │   ├── router.ts                 # Root router
│   │   ├── client.ts                 # Client generator
│   │   │
│   │   ├── routers/
│   │   │   ├── facilitator.ts        # Payment procedures
│   │   │   ├── health.ts             # Health checks
│   │   │   └── admin.ts              # Admin operations
│   │   │
│   │   └── middleware/
│   │       ├── auth.ts               # Authentication
│   │       ├── ratelimit.ts          # Rate limiting
│   │       └── telemetry.ts          # Metrics collection
│   │
│   ├── websocket/
│   │   ├── server.ts                 # WebSocket upgrade handler
│   │   ├── pubsub.ts                 # Event broker
│   │   ├── events.ts                 # Event type definitions
│   │   ├── connections.ts            # Connection management
│   │   └── protocol.ts               # Message protocol
│   │
│   ├── types/
│   │   ├── protocol.ts               # x402 specification types
│   │   ├── facilitator.ts            # Facilitator API types
│   │   ├── events.ts                 # WebSocket event types
│   │   └── config.ts                 # Configuration types
│   │
│   └── utils/
│       ├── logger.ts                 # Structured logging
│       ├── validation.ts             # Input validation
│       ├── crypto.ts                 # Cryptographic utilities
│       └── metrics.ts                # Performance metrics
│
├── sdk/
│   ├── mod.ts                        # Main SDK export
│   ├── README.md                     # SDK documentation
│   │
│   ├── client/
│   │   ├── facilitator.ts            # HTTP facilitator client
│   │   ├── trpc.ts                   # tRPC client wrapper
│   │   └── config.ts                 # Client configuration
│   │
│   ├── websocket/
│   │   ├── subscriber.ts             # Event subscriber
│   │   ├── reconnect.ts              # Reconnection logic
│   │   └── types.ts                  # WS client types
│   │
│   ├── payment/
│   │   ├── builders/
│   │   │   ├── evm.ts                # EVM payment builder
│   │   │   └── svm.ts                # SVM payment builder
│   │   │
│   │   └── wallets/
│   │       ├── viem.ts               # Viem wallet adapter
│   │       └── solana.ts             # Solana wallet adapter
│   │
│   └── examples/
│       ├── basic-usage.ts            # Simple verification
│       ├── websocket-events.ts       # Event streaming
│       ├── multi-chain.ts            # Cross-chain payments
│       └── trpc-integration.ts       # tRPC client usage
│
└── tests/
    ├── fixtures/
    │   ├── payments.ts               # Payment test data
    │   ├── signatures.ts             # Valid/invalid signatures
    │   └── requirements.ts           # Payment requirements
    │
    ├── mocks/
    │   ├── blockchain.ts             # Mock RPC responses
    │   └── wallets.ts                # Mock wallet instances
    │
    ├── unit/
    │   ├── schemes/
    │   │   ├── exact_evm_test.ts
    │   │   └── exact_svm_test.ts
    │   │
    │   ├── chains/
    │   │   ├── evm_test.ts
    │   │   └── svm_test.ts
    │   │
    │   └── utils/
    │       ├── validation_test.ts
    │       └── crypto_test.ts
    │
    ├── integration/
    │   ├── facilitator_test.ts       # End-to-end flows
    │   ├── trpc_test.ts              # tRPC procedures
    │   ├── websocket_test.ts         # WS event delivery
    │   └── multi_scheme_test.ts      # Cross-scheme scenarios
    │
    └── e2e/
        ├── devnet_test.ts            # Local blockchain tests
        ├── stress_test.ts            # Load testing
        └── security_test.ts          # Security scenarios
```

## Detailed Component Design

### 1. Core Facilitator

**src/facilitator/core.ts**

Main facilitator interface implementing the x402 specification:

```typescript
export interface Facilitator {
  verify(
    payload: PaymentPayload,
    requirements: PaymentRequirements,
  ): Promise<VerifyResponse>;

  settle(
    payload: PaymentPayload,
    requirements: PaymentRequirements,
  ): Promise<SettleResponse>;

  supported(): Promise<SupportedResponse>;
}
```

**Verification Flow:**
1. Validate payload structure (x402Version, scheme, network)
2. Route to appropriate scheme verifier (exact-evm, exact-svm)
3. Verify cryptographic signature
4. Validate payment amount and recipient
5. Check nonce and expiration
6. Return verification result

**Settlement Flow:**
1. Re-verify payment (idempotency check)
2. Route to appropriate scheme settler
3. Construct blockchain transaction
4. Sign and broadcast transaction
5. Wait for confirmation
6. Return transaction hash and status

### 2. Scheme Implementations

**Exact Scheme (EVM)**

Implements EIP-3009 transferWithAuthorization for USDC:

```typescript
export interface ExactEvmPayload {
  signature: Hex;
  authorization: {
    from: Address;
    to: Address;
    value: string;
    validAfter: string;
    validBefore: string;
    nonce: Hex;
  };
}

export async function verifyExactEvm(
  client: PublicClient,
  payload: PaymentPayload,
  requirements: PaymentRequirements,
): Promise<VerifyResponse> {
  // 1. Validate EIP-712 signature
  // 2. Check amount matches requirements
  // 3. Verify recipient address
  // 4. Check validity window
  // 5. Ensure nonce hasn't been used
}

export async function settleExactEvm(
  client: WalletClient,
  payload: PaymentPayload,
  requirements: PaymentRequirements,
): Promise<SettleResponse> {
  // 1. Call USDC.transferWithAuthorization
  // 2. Wait for transaction confirmation
  // 3. Return transaction hash
}
```

**Exact Scheme (SVM)**

Implements Solana token transfer with signature verification:

```typescript
export async function verifyExactSvm(
  connection: Connection,
  payload: PaymentPayload,
  requirements: PaymentRequirements,
): Promise<VerifyResponse> {
  // 1. Validate Solana signature
  // 2. Check SPL token amount
  // 3. Verify recipient token account
  // 4. Validate transaction structure
}

export async function settleExactSvm(
  keypair: Keypair,
  payload: PaymentPayload,
  requirements: PaymentRequirements,
): Promise<SettleResponse> {
  // 1. Construct SPL token transfer instruction
  // 2. Sign and send transaction
  // 3. Confirm transaction
  // 4. Return signature
}
```

### 3. tRPC Integration

**API Surface:**

```typescript
export const facilitatorRouter = router({
  verify: publicProcedure
    .input(z.object({
      paymentHeader: z.string(),
      paymentRequirements: paymentRequirementsSchema,
    }))
    .output(verifyResponseSchema)
    .mutation(async ({ input }) => {
      // Decode payment header
      // Call facilitator.verify()
      // Return result
    }),

  settle: publicProcedure
    .input(z.object({
      paymentHeader: z.string(),
      paymentRequirements: paymentRequirementsSchema,
    }))
    .output(settleResponseSchema)
    .mutation(async ({ input }) => {
      // Decode payment header
      // Call facilitator.settle()
      // Emit WebSocket event
      // Return result
    }),

  supported: publicProcedure
    .query(() => {
      return facilitator.supported();
    }),

  health: publicProcedure
    .query(() => {
      return {
        status: "ok",
        timestamp: Date.now(),
        version: "1.0.0",
      };
    }),
});
```

**Benefits:**
- End-to-end type safety
- Auto-generated client types
- Built-in input validation
- Middleware for cross-cutting concerns

### 4. WebSocket Event System

**Event Types:**

```typescript
export type FacilitatorEvent =
  | { type: "verification_started"; paymentId: string; timestamp: number }
  | { type: "verification_complete"; paymentId: string; isValid: boolean; timestamp: number }
  | { type: "settlement_submitted"; paymentId: string; txHash: string; timestamp: number }
  | { type: "settlement_confirmed"; paymentId: string; txHash: string; blockNumber: number; timestamp: number }
  | { type: "settlement_failed"; paymentId: string; error: string; timestamp: number };
```

**Server Implementation:**

```typescript
export class WebSocketEventServer {
  private connections = new Map<string, WebSocket>();
  private subscriptions = new Map<string, Set<string>>();

  handleUpgrade(request: Request): Response {
    const { socket, response } = Deno.upgradeWebSocket(request);

    socket.onopen = () => {
      const id = crypto.randomUUID();
      this.connections.set(id, socket);
    };

    socket.onmessage = (event) => {
      const msg = JSON.parse(event.data);
      if (msg.type === "subscribe") {
        this.subscribe(msg.connectionId, msg.paymentId);
      }
    };

    return response;
  }

  emit(event: FacilitatorEvent) {
    const subscribers = this.subscriptions.get(event.paymentId);
    if (!subscribers) return;

    for (const connectionId of subscribers) {
      const socket = this.connections.get(connectionId);
      socket?.send(JSON.stringify(event));
    }
  }
}
```

**Client SDK:**

```typescript
export class FacilitatorEventSubscriber {
  private ws: WebSocket;
  private handlers = new Map<string, Set<(event: FacilitatorEvent) => void>>();

  subscribe(paymentId: string, handler: (event: FacilitatorEvent) => void) {
    if (!this.handlers.has(paymentId)) {
      this.handlers.set(paymentId, new Set());
      this.ws.send(JSON.stringify({ type: "subscribe", paymentId }));
    }
    this.handlers.get(paymentId)!.add(handler);
  }

  private handleMessage(event: MessageEvent) {
    const facilitatorEvent = JSON.parse(event.data) as FacilitatorEvent;
    const handlers = this.handlers.get(facilitatorEvent.paymentId);
    handlers?.forEach((handler) => handler(facilitatorEvent));
  }
}
```

### 5. Client SDK

**High-Level API:**

```typescript
// Create facilitator client
const facilitator = createFacilitatorClient({
  baseUrl: "https://facilitator.example.com",
  apiKey: "optional-auth-key",
});

// Verify a payment
const verifyResult = await facilitator.verify({
  paymentHeader: encodedPaymentPayload,
  paymentRequirements: requirements,
});

// Settle a payment
const settleResult = await facilitator.settle({
  paymentHeader: encodedPaymentPayload,
  paymentRequirements: requirements,
});

// Subscribe to payment events
const subscriber = facilitator.events();
subscriber.subscribe(paymentId, (event) => {
  console.log("Payment event:", event);
});

// tRPC client (type-safe)
const trpc = facilitator.trpc();
const health = await trpc.health.query();
```

**Payment Builder Utilities:**

```typescript
// EVM payment builder
const evmPayment = await buildEvmPayment({
  wallet: viemWallet,
  requirements: paymentRequirements,
  signer: privateKey,
});

// SVM payment builder
const svmPayment = await buildSvmPayment({
  wallet: solanaWallet,
  requirements: paymentRequirements,
  signer: keypair,
});
```

## Implementation Phases

### Phase 1: Foundation (Week 1)

**Goals:**
- Set up Deno workspace
- Define protocol types
- Create basic HTTP server
- Implement configuration management

**Tasks:**
1. Create `deno.json` with tasks and permissions
2. Define import maps for clean imports
3. Port x402 protocol types from specification
4. Implement Zod schemas for validation
5. Set up structured logging
6. Create environment configuration system
7. Build basic HTTP server with health endpoint

**Deliverables:**
- Working Deno project structure
- Type-safe configuration
- HTTP server responding to health checks
- Logging infrastructure

### Phase 2: EVM Support (Week 2)

**Goals:**
- Implement exact-evm scheme
- Integrate viem for Ethereum
- Support Base and Ethereum networks

**Tasks:**
1. Set up viem clients (public + wallet)
2. Implement EIP-712 signature verification
3. Implement USDC transferWithAuthorization settlement
4. Add network configurations (Base, Ethereum mainnet/testnet)
5. Create /verify endpoint for exact-evm
6. Create /settle endpoint for exact-evm
7. Add /supported endpoint

**Deliverables:**
- Working EVM verification
- Working EVM settlement
- REST API endpoints
- Unit tests for EVM logic

### Phase 3: SVM Support (Week 2.5)

**Goals:**
- Implement exact-svm scheme
- Integrate Solana web3.js
- Support Solana mainnet/devnet

**Tasks:**
1. Set up Solana connection
2. Implement Solana signature verification
3. Implement SPL token transfer settlement
4. Add network configurations (mainnet, devnet)
5. Extend /verify for exact-svm
6. Extend /settle for exact-svm
7. Update /supported endpoint

**Deliverables:**
- Working SVM verification
- Working SVM settlement
- Multi-chain support
- Unit tests for SVM logic

### Phase 4: tRPC Layer (Week 3)

**Goals:**
- Add type-safe API layer
- Implement authentication
- Add rate limiting

**Tasks:**
1. Install and configure @trpc/server
2. Create tRPC router with procedures
3. Implement input validation with Zod
4. Add authentication middleware
5. Add rate limiting middleware
6. Generate TypeScript client types
7. Create tRPC HTTP handler

**Deliverables:**
- tRPC API alongside REST
- Type-safe clients
- Authentication system
- Rate limiting

### Phase 5: WebSocket Events (Week 4)

**Goals:**
- Real-time payment event streaming
- Pub/sub architecture
- Reconnection handling

**Tasks:**
1. Implement WebSocket upgrade handler
2. Create in-memory event broker
3. Define event type system
4. Emit events from verify/settle flows
5. Add subscription management
6. Implement reconnection logic
7. Add event replay capability

**Deliverables:**
- WebSocket server
- Event emission
- Client reconnection
- Event history

### Phase 6: Client SDK (Week 5)

**Goals:**
- Developer-friendly SDK
- Payment builders
- Wallet integrations

**Tasks:**
1. Create HTTP facilitator client
2. Create tRPC client wrapper
3. Build EVM payment payload builder
4. Build SVM payment payload builder
5. Create wallet adapters (viem, Solana)
6. Build WebSocket event subscriber
7. Write usage examples

**Deliverables:**
- Published SDK package
- Payment builders
- Wallet adapters
- Example code

### Phase 7: Testing & Polish (Week 6)

**Goals:**
- Comprehensive test coverage
- Performance optimization
- Documentation

**Tasks:**
1. Write unit tests for all schemes
2. Write integration tests
3. Write E2E tests with local devnets
4. Run load tests on WebSocket
5. Profile and optimize hot paths
6. Write API documentation
7. Create deployment guides

**Deliverables:**
- 95%+ test coverage
- Performance benchmarks
- Complete documentation
- Deployment templates

## Testing Strategy

### Unit Tests

**Coverage:**
- Signature verification logic
- Payment amount validation
- Nonce and expiration checks
- Error handling paths
- Utility functions

**Example:**
```typescript
Deno.test("exact-evm: verifies valid EIP-712 signature", async () => {
  const mockClient = createMockEvmClient();
  const payload = createValidEvmPayload();
  const requirements = createPaymentRequirements();

  const result = await verifyExactEvm(mockClient, payload, requirements);

  assertEquals(result.isValid, true);
  assertEquals(result.invalidReason, null);
});
```

### Integration Tests

**Coverage:**
- Full verify → settle flows
- Multi-chain scenarios
- tRPC procedure calls
- WebSocket event delivery
- Error recovery

**Example:**
```typescript
Deno.test("integration: full payment flow", async () => {
  const facilitator = createTestFacilitator();
  const payment = createValidPayment();

  // Verify
  const verifyResult = await facilitator.verify(payment.payload, payment.requirements);
  assert(verifyResult.isValid);

  // Settle
  const settleResult = await facilitator.settle(payment.payload, payment.requirements);
  assert(settleResult.success);
  assert(settleResult.txHash);
});
```

### E2E Tests

**Coverage:**
- Real blockchain interactions (local devnet)
- SDK → Facilitator → Chain
- Concurrent payment handling
- Failure scenarios

**Example:**
```typescript
Deno.test("e2e: payment on local Base devnet", async () => {
  const sdk = createFacilitatorSDK({ baseUrl: "http://localhost:8000" });
  const wallet = createLocalWallet();

  // Create payment
  const payment = await sdk.payment.buildEvm({
    wallet,
    requirements: {
      scheme: "exact",
      network: "base-sepolia",
      maxAmountRequired: "10000",
      asset: USDC_BASE_SEPOLIA,
      payTo: RECIPIENT_ADDRESS,
    },
  });

  // Verify & settle
  const result = await sdk.settle(payment);
  assert(result.success);

  // Check blockchain
  const receipt = await waitForTransaction(result.txHash);
  assertEquals(receipt.status, "success");
});
```

### Load Tests

**Metrics:**
- WebSocket connection limits
- Concurrent verify/settle throughput
- Event broadcast latency
- Memory usage under load

**Tools:**
- Custom Deno load test scripts
- WebSocket stress testing
- RPC mock with backpressure simulation

## Configuration

### Environment Variables

```bash
# Server
PORT=8000
HOST=0.0.0.0
LOG_LEVEL=info

# EVM Networks
BASE_RPC_URL=https://base-mainnet.g.alchemy.com/v2/YOUR_KEY
BASE_SEPOLIA_RPC_URL=https://base-sepolia.g.alchemy.com/v2/YOUR_KEY
ETHEREUM_RPC_URL=https://eth-mainnet.g.alchemy.com/v2/YOUR_KEY

# EVM Wallets (for settlement)
BASE_PRIVATE_KEY=0x...
ETHEREUM_PRIVATE_KEY=0x...

# SVM Networks
SOLANA_RPC_URL=https://api.mainnet-beta.solana.com
SOLANA_DEVNET_RPC_URL=https://api.devnet.solana.com

# SVM Wallets (for settlement)
SOLANA_KEYPAIR_PATH=./keys/solana-keypair.json

# API
API_KEY_REQUIRED=false
API_KEYS=key1,key2,key3

# Rate Limiting
RATE_LIMIT_WINDOW_MS=60000
RATE_LIMIT_MAX_REQUESTS=100

# WebSocket
WS_MAX_CONNECTIONS=10000
WS_PING_INTERVAL_MS=30000
```

### deno.json

```json
{
  "tasks": {
    "dev": "deno run --allow-net --allow-env --allow-read --watch src/main.ts",
    "start": "deno run --allow-net --allow-env --allow-read src/main.ts",
    "test": "deno test --allow-net --allow-env --allow-read",
    "test:watch": "deno test --allow-net --allow-env --allow-read --watch",
    "test:coverage": "deno test --allow-net --allow-env --allow-read --coverage=coverage",
    "fmt": "deno fmt",
    "lint": "deno lint",
    "check": "deno check src/**/*.ts"
  },
  "imports": {
    "@/": "./src/",
    "@sdk/": "./sdk/",
    "@tests/": "./tests/",
    "@std/": "https://deno.land/std@0.224.0/",
    "zod": "npm:zod@^3.22.4",
    "viem": "npm:viem@^2.7.0",
    "@solana/web3.js": "npm:@solana/web3.js@^1.87.0",
    "@trpc/server": "npm:@trpc/server@^11.0.0"
  },
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true
  }
}
```

## Deployment

### Deno Deploy

**Steps:**
1. Link GitHub repository
2. Set environment variables
3. Configure build settings
4. Deploy

**Limitations:**
- Stateless (WebSocket events need external pub/sub)
- No persistent filesystem (use external storage)

### Docker

**Dockerfile:**
```dockerfile
FROM denoland/deno:alpine-1.42.0

WORKDIR /app

COPY deno.json deno.lock import_map.json ./
RUN deno cache src/main.ts

COPY . .

EXPOSE 8000

CMD ["deno", "run", "--allow-net", "--allow-env", "--allow-read", "src/main.ts"]
```

### Self-Hosted

**Requirements:**
- Deno 2+ installed
- Environment variables configured
- Reverse proxy (nginx/caddy) for HTTPS
- Process manager (systemd/pm2)

## Security Considerations

### Signature Verification
- Always verify EIP-712/Solana signatures
- Check nonce uniqueness (prevent replay)
- Validate expiration timestamps
- Ensure amount matches requirements

### Private Key Management
- Never log private keys
- Use environment variables or secret managers
- Rotate keys periodically
- Use hardware wallets for production

### API Security
- Implement rate limiting
- Require API keys for production
- Use HTTPS only
- Validate all inputs with Zod

### WebSocket Security
- Limit concurrent connections
- Implement reconnection backoff
- Validate all messages
- Prevent event flooding

## Monitoring & Observability

### Metrics
- Request count by endpoint
- Request duration (p50, p95, p99)
- Error rate
- WebSocket connections
- Blockchain RPC latency
- Settlement success rate

### Logging
- Structured JSON logs
- Request IDs for tracing
- Log levels (debug, info, warn, error)
- Sensitive data redaction

### Alerting
- High error rates
- Settlement failures
- RPC timeouts
- WebSocket connection drops

## Success Criteria

- [ ] Supports exact-evm scheme (Base, Ethereum)
- [ ] Supports exact-svm scheme (Solana)
- [ ] < 200ms p99 latency for /verify
- [ ] < 2s p99 latency for /settle
- [ ] Handles 1000+ concurrent WebSocket connections
- [ ] 95%+ test coverage
- [ ] Type-safe SDK with zero runtime dependencies
- [ ] Comprehensive error handling
- [ ] Production-ready documentation
- [ ] Docker deployment working
- [ ] Deno Deploy deployment working

## Future Enhancements

### Additional Schemes
- **upto** - Usage-based payments (roadmap Q4)
- **deferred** - Pay after resource consumption
- **batched** - Multiple payments in one transaction

### Additional Chains
- **Sui** - Move-based blockchain
- **Aptos** - Move-based blockchain
- **Arbitrum** - Ethereum L2
- **Optimism** - Ethereum L2

### Advanced Features
- **Payment channels** - Off-chain micropayments
- **Multi-signature** - Require multiple approvals
- **Escrow** - Hold funds until conditions met
- **Refunds** - Reverse payments
- **Subscriptions** - Recurring payments

### Infrastructure
- **Redis pub/sub** - Scalable WebSocket events
- **PostgreSQL** - Persistent payment logs
- **Prometheus** - Metrics export
- **Grafana** - Monitoring dashboards

## References

- [x402 Protocol Specification](https://github.com/coinbase/x402/blob/main/specs/x402-specification.md)
- [x402 Whitepaper](./x402-whitepaper.md)
- [Exact EVM Scheme](https://github.com/coinbase/x402/blob/main/specs/schemes/exact/scheme_exact_evm.md)
- [Exact SVM Scheme](https://github.com/coinbase/x402/blob/main/specs/schemes/exact/scheme_exact_svm.md)
- [Deno Manual](https://deno.land/manual)
- [tRPC Documentation](https://trpc.io)
- [viem Documentation](https://viem.sh)
- [Solana Web3.js](https://solana-labs.github.io/solana-web3.js/)

## Appendix: Code Examples

### Example 1: Basic Verification

```typescript
import { createFacilitatorClient } from "@sdk/client/facilitator";

const client = createFacilitatorClient({
  baseUrl: "https://facilitator.x402.org",
});

const result = await client.verify({
  paymentHeader: "base64-encoded-payment-payload",
  paymentRequirements: {
    scheme: "exact",
    network: "base-mainnet",
    maxAmountRequired: "10000",
    asset: "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
    payTo: "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb0",
    resource: "https://api.example.com/data",
    description: "Premium data access",
    mimeType: "application/json",
    maxTimeoutSeconds: 60,
  },
});

if (result.isValid) {
  console.log("Payment verified!");
} else {
  console.error("Invalid payment:", result.invalidReason);
}
```

### Example 2: WebSocket Event Streaming

```typescript
import { FacilitatorEventSubscriber } from "@sdk/websocket/subscriber";

const subscriber = new FacilitatorEventSubscriber({
  url: "wss://facilitator.x402.org/events",
});

await subscriber.connect();

subscriber.subscribe("payment-123", (event) => {
  switch (event.type) {
    case "verification_complete":
      console.log("Payment verified:", event.isValid);
      break;
    case "settlement_submitted":
      console.log("Transaction submitted:", event.txHash);
      break;
    case "settlement_confirmed":
      console.log("Payment confirmed at block:", event.blockNumber);
      break;
  }
});
```

### Example 3: tRPC Client

```typescript
import { createTRPCClient, httpBatchLink } from "@trpc/client";
import type { FacilitatorRouter } from "@/trpc/router";

const trpc = createTRPCClient<FacilitatorRouter>({
  links: [
    httpBatchLink({
      url: "https://facilitator.x402.org/trpc",
    }),
  ],
});

// Type-safe API calls
const health = await trpc.health.query();
const supported = await trpc.supported.query();

const verifyResult = await trpc.verify.mutate({
  paymentHeader: encodedPayload,
  paymentRequirements: requirements,
});
```

### Example 4: Payment Builder

```typescript
import { buildEvmPayment } from "@sdk/payment/builders/evm";
import { createWalletClient, http } from "viem";
import { privateKeyToAccount } from "viem/accounts";
import { base } from "viem/chains";

const account = privateKeyToAccount("0x...");
const wallet = createWalletClient({
  account,
  chain: base,
  transport: http(),
});

const payment = await buildEvmPayment({
  wallet,
  requirements: {
    scheme: "exact",
    network: "base-mainnet",
    maxAmountRequired: "10000",
    asset: "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
    payTo: "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb0",
    resource: "https://api.example.com/data",
    description: "Premium data access",
    mimeType: "application/json",
    maxTimeoutSeconds: 60,
  },
});

console.log("Payment payload:", payment.payload);
console.log("Payment header:", payment.header); // base64 encoded for X-PAYMENT
```

---

**Document Version:** 1.0
**Last Updated:** 2025-01-03
**Maintainer:** x402-js Team
