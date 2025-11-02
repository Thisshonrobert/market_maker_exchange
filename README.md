# Market Maker Bot

An automated market-making bot that provides liquidity to the exchange by continuously maintaining buy and sell orders in the orderbook. This bot helps create a more active and liquid market by ensuring there are always orders available for traders.

## Table of Contents

- [Overview](#overview)
- [Purpose](#purpose)
- [How It Works](#how-it-works)
- [Algorithm](#algorithm)
- [Configuration](#configuration)
- [API Integration](#api-integration)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [Behavior Details](#behavior-details)
- [Troubleshooting](#troubleshooting)
- [Limitations & Improvements](#limitations--improvements)

---

## Overview

The Market Maker Bot is a simple but effective automated trading agent that:

- **Maintains constant liquidity** by keeping a fixed number of bids and asks in the orderbook
- **Adapts to market price** by cancelling orders that become too far from the reference price
- **Places orders around a price anchor** with random variations for natural spread
- **Runs continuously** with periodic order management cycles

### Key Features

✅ Automated order placement  
✅ Order cleanup (removes stale orders)  
✅ Price-aware order management  
✅ Maintains target order count  
✅ Configurable parameters  

---

## Purpose

### What is Market Making?

Market makers provide liquidity by placing both buy (bid) and sell (ask) orders simultaneously. They profit from the spread (difference between bid and ask prices) while helping ensure traders can always buy or sell.

### Why This Bot Exists

1. **Exchange Development**: Provides liquidity during development/testing
2. **Market Simulation**: Creates realistic trading activity
3. **Stress Testing**: Helps test the engine under continuous load
4. **Orderbook Depth**: Maintains visible depth for frontend display

---

## How It Works

### High-Level Flow

```
┌─────────────────┐
│   Main Loop     │
│  (Every 1 sec)  │
└────────┬────────┘
         │
         ├─→ Get reference price (1000 ± random)
         │
         ├─→ Fetch current open orders
         │
         ├─→ Count existing bids/asks
         │
         ├─→ Cancel orders too far from price
         │   ├─→ Cancel bids above price
         │   └─→ Cancel asks below price
         │
         ├─→ Calculate orders needed
         │   ├─→ bidsToAdd = 15 - currentBids - cancelledBids
         │   └─→ asksToAdd = 15 - currentAsks - cancelledAsks
         │
         └─→ Place new orders to reach target
             ├─→ Buy orders: price - random(0-1)
             └─→ Sell orders: price + random(0-1)
```

### Execution Cycle

1. **Reference Price Calculation**
   - Base price: `1000`
   - Variation: `+0 to +10` (random)
   - Example: `1000 + Math.random() * 10` → `1003.45`

2. **Current State Assessment**
   - Fetches all open orders for the user/market
   - Counts bids and asks separately
   - Identifies orders to cancel

3. **Order Cleanup**
   - Cancels bids priced above reference price
   - Cancels asks priced below reference price
   - Random cancellation chance (10% bids, 50% asks)

4. **Order Placement**
   - Calculates deficit: `target - current - cancelled`
   - Places buy orders slightly below reference price
   - Places sell orders slightly above reference price
   - Maintains quantity of `1` unit per order

5. **Wait & Repeat**
   - Sleeps for 1 second
   - Recursively calls `main()` again

---

## Algorithm

### Price Management

#### Reference Price
```typescript
const price = 1000 + Math.random() * 10;  // 1000.00 - 1010.00
```

**Why Random?**
- Simulates natural price movement
- Prevents static orderbook
- Tests engine with varying prices

#### Order Pricing Strategy

**Buy Orders (Bids)**:
```typescript
price: (price - Math.random() * 1).toFixed(1)
// Example: If price = 1003.45
// Result: 1003.45 - 0.5 = 1002.95 (always below reference)
```

**Sell Orders (Asks)**:
```typescript
price: (price + Math.random() * 1).toFixed(1)
// Example: If price = 1003.45
// Result: 1003.45 + 0.8 = 1004.25 (always above reference)
```

This creates a natural spread of approximately `0-2` units around the reference price.

### Order Cleanup Logic

#### Cancel Bids More Than Price
```typescript
if (order.side === "buy" && (
    order.price > price ||           // Above reference price
    Math.random() < 0.1              // 10% random cancellation
)) {
    cancel(order);
}
```

**Rationale**:
- Bids above reference price may not match (sellers prefer cheaper)
- Random cancellation adds churn for testing

#### Cancel Asks Less Than Price
```typescript
if (order.side === "sell" && (
    order.price < price ||           // Below reference price
    Math.random() < 0.5              // 50% random cancellation
)) {
    cancel(order);
}
```

**Rationale**:
- Asks below reference price are too cheap (may match immediately)
- Higher cancellation rate (50%) creates more dynamic orderbook

### Target Order Count

The bot maintains exactly:
- **15 buy orders** (bids)
- **15 sell orders** (asks)

**Calculation**:
```typescript
bidsToAdd = TOTAL_BIDS - currentBids - cancelledBids;
asksToAdd = TOTAL_ASK - currentAsks - cancelledAsks;
```

**Example**:
```
Current: 12 bids, 18 asks
Cancelled: 3 bids, 5 asks
Target: 15 bids, 15 asks

bidsToAdd = 15 - 12 - 3 = 0 (none needed)
asksToAdd = 15 - 18 - 5 = -8 (actually -2, since cancelled were included)

Wait, let's recalculate:
After cancellation: 12 - 3 = 9 bids, 18 - 5 = 13 asks
bidsToAdd = 15 - 9 = 6
asksToAdd = 15 - 13 = 2
```


## Configuration

### Constants

Located at the top of `index.ts`:

```typescript
const BASE_URL = "http://localhost:3000";    // API base URL
const TOTAL_BIDS = 15;                       // Target buy orders
const TOTAL_ASK = 15;                        // Target sell orders
const MARKET = "TATA_INR";                   // Trading pair
const USER_ID = "5";                         // Bot user ID
```

### Customization Options

#### Change Target Count
```typescript
const TOTAL_BIDS = 20;  // More buy orders
const TOTAL_ASK = 20;   // More sell orders
```

#### Change Market
```typescript
const MARKET = "SOL_USDC";  // Different trading pair
```

#### Change User
```typescript
const USER_ID = "1";  // Use different test user
```

#### Change API Endpoint
```typescript
const BASE_URL = "http://production-api:3000";  // Production API
```

#### Adjust Reference Price
Modify the price calculation:
```typescript
// Current
const price = 1000 + Math.random() * 10;

// Wider range
const price = 1000 + Math.random() * 50;

// Fixed price
const price = 1000;
```

#### Adjust Spread
Modify order placement:
```typescript
// Current spread: ±1 unit
price: (price - Math.random() * 1)  // bids
price: (price + Math.random() * 1)  // asks

// Wider spread: ±5 units
price: (price - Math.random() * 5)  // bids
price: (price + Math.random() * 5)   // asks
```

#### Change Cycle Delay
```typescript
// Current: 1 second
await new Promise(resolve => setTimeout(resolve, 1000));

// Faster: 500ms
await new Promise(resolve => setTimeout(resolve, 500));

// Slower: 5 seconds
await new Promise(resolve => setTimeout(resolve, 5000));
```

---

## API Integration

### Endpoints Used

#### `GET /api/v1/order/open`
Fetches all open orders for a user in a market.

**Query Parameters**:
- `userId`: User ID (bot's user ID)
- `market`: Trading pair (e.g., "TATA_INR")

**Response**:
```typescript
[
  {
    orderId: "abc123",
    price: 1000,
    quantity: 1,
    side: "buy",
    filled: 0,
    userId: "5"
  },
  // ... more orders
]
```

#### `POST /api/v1/order`
Creates a new order.

**Request Body**:
```typescript
{
  market: "TATA_INR",
  price: "1002.5",     // String
  quantity: "1",       // String
  side: "buy" | "sell",
  userId: "5"
}
```

**Response**:
```typescript
{
  orderId: "xyz789",
  executedQty: 0,
  fills: []
}
```

#### `DELETE /api/v1/order`
Cancels an existing order.

**Request Body**:
```typescript
{
  orderId: "abc123",
  market: "TATA_INR"
}
```

**Response**: Success status

### Error Handling

The current implementation does **not** handle errors. If an API call fails:
- The bot will crash
- No retry logic
- No error logging

**Recommendation**: Add try-catch blocks and error handling:
```typescript
try {
    await axios.post(...);
} catch (error) {
    console.error("Failed to place order:", error);
    // Retry or skip
}
```

---

## Installation & Setup

### Prerequisites

- Node.js 18+ or Bun
- Access to the exchange API (default: `http://localhost:3000`)
- User account with sufficient balance (for test user ID)

### Installation

```bash
# Install dependencies
bun install
# or
npm install
```

### Configuration

1. **Update constants** in `index.ts`:
   ```typescript
   const BASE_URL = "http://your-api-url:3000";
   const MARKET = "TATA_INR";  // Or your market
   const USER_ID = "5";         // Or your test user
   ```

2. **Ensure user has balance**:
   - The bot needs sufficient base and quote asset balance
   - For `TATA_INR`: needs both TATA and INR
   - Each order locks funds, so ensure adequate balance for 15+ orders

3. **Verify API is running**:
   ```bash
   curl http://localhost:3000/api/v1/order/open?userId=5&market=TATA_INR
   ```

### Running

```bash
# Using Bun
bun run index.ts

# Using Node.js (if transpiled)
node index.js

# Using ts-node
npx ts-node index.ts
```

### Stopping

Press `Ctrl+C` to stop the bot. Note: All orders will remain in the orderbook unless cancelled manually.

---

## Usage

### Starting the Bot

```bash
cd market_maker_exchange
bun run index.ts
```

**Expected Output**:
- No console output (currently silent)
- Orders being placed/cancelled continuously
- Orderbook depth maintained at 15 bids/asks

### Monitoring

Check orderbook via API:
```bash
# Get orderbook depth
curl http://localhost:3000/api/v1/depth?symbol=TATA_INR

# Get bot's open orders
curl http://localhost:3000/api/v1/order/open?userId=5&market=TATA_INR
```

### Stopping Safely

1. Press `Ctrl+C`
2. (Optional) Cancel all remaining orders:
   ```bash
   # Cancel all orders manually via API or frontend
   ```

---

## Behavior Details

### Order Placement Pattern

The bot creates a ladder of orders around the reference price:

```
Reference Price: 1003.45
                ↓
Asks (Sell):    1004.2  [Sell order]
                1004.0  [Sell order]
                1003.9  [Sell order]
                ...
───────────────────────────────────
                ...
                1002.8  [Buy order]
                1002.6  [Buy order]
                1002.3  [Buy order]
Bids (Buy):     ...
```

### Random Variations

**Price Variation**:
- Reference price varies by ±10 units each cycle
- Creates dynamic price discovery

**Spread Variation**:
- Each order is offset by 0-1 unit from reference
- Creates natural order distribution

**Cancellation Randomness**:
- 10% chance to cancel any bid
- 50% chance to cancel any ask
- Prevents static orderbook

### Market Impact

The bot provides:
- **Liquidity**: Always 15 bids + 15 asks available
- **Tight Spread**: Orders within 1-2 units of reference
- **Continuous Activity**: Orders placed/cancelled every second
- **Price Discovery**: Reference price moves randomly

### Interactions with Real Traders

**When a trader buys**:
- Bot's sell orders may execute
- Bot receives quote asset (INR), loses base asset (TATA)
- Bot will replace executed orders on next cycle

**When a trader sells**:
- Bot's buy orders may execute
- Bot receives base asset (TATA), loses quote asset (INR)
- Bot will replace executed orders on next cycle

---

## Troubleshooting

### Bot Not Placing Orders

**Issue**: Orders aren't being created

**Possible Causes**:
1. **API not reachable**: Check `BASE_URL` is correct
2. **Insufficient balance**: Verify user has enough funds
3. **API errors**: Check API logs for error messages
4. **Market not found**: Ensure market exists

**Debug**:
```typescript
// Add logging in main()
console.log("Current price:", price);
console.log("Open orders:", openOrders.data.length);
console.log("Bids to add:", bidsToAdd);
console.log("Asks to add:", asksToAdd);
```

### Orders Getting Cancelled Immediately

**Issue**: Orders are cancelled right after placement

**Possible Causes**:
1. **Price movement**: Reference price changed, making orders invalid
2. **Random cancellation**: Hit the random cancellation chance
3. **Order matching**: Orders executed immediately (market orders)

**Solution**: Adjust cancellation thresholds or reduce random cancellation rate

### Too Many Orders

**Issue**: More than 15 bids/asks in orderbook

**Possible Causes**:
1. **Orders not cancelling**: Cancellation logic not working
2. **Rapid cycles**: Orders placed faster than cancelled
3. **Race conditions**: Multiple bot instances running

**Solution**: Check cancellation logic, ensure single bot instance

### Insufficient Balance

**Issue**: `Insufficient funds` errors

**Calculation**:
- **Buy orders**: Need `quantity × price × 15` of quote asset
- **Sell orders**: Need `quantity × 15` of base asset

**Example for TATA_INR**:
- Need: `1 × 1000 × 15 = 15,000 INR` for bids
- Need: `1 × 15 = 15 TATA` for asks

**Solution**: Deposit more funds via `ON_RAMP` or frontend

### API Connection Errors

**Issue**: Network errors or timeouts

**Solutions**:
1. Verify API is running: `curl http://localhost:3000/health`
2. Check network connectivity
3. Increase timeout in axios:
   ```typescript
   axios.defaults.timeout = 10000;  // 10 seconds
   ```

---

## Limitations & Improvements

### Current Limitations

#### 1. No Error Handling
- Bot crashes on API errors
- No retry logic
- No graceful degradation

#### 2. Simple Price Model
- Random price generation (not market-aware)
- No adaptation to actual market conditions
- Fixed spread

#### 3. Static Configuration
- Hard-coded constants
- No environment variables
- No config file

#### 4. Single Market
- Only works for one market at a time
- Would need multiple instances for multiple markets

#### 5. No Profitability Logic
- Doesn't track P&L
- Doesn't adjust spread based on volatility
- May lose money if spread too tight

#### 6. No Order State Tracking
- Doesn't track which orders were placed
- Relies on API for current state
- May duplicate orders

### Suggested Improvements

#### 1. Error Handling
```typescript
async function placeOrderWithRetry(order, maxRetries = 3) {
    for (let i = 0; i < maxRetries; i++) {
        try {
            return await axios.post(...);
        } catch (error) {
            if (i === maxRetries - 1) throw error;
            await sleep(1000 * (i + 1));  // Exponential backoff
        }
    }
}
```

#### 2. Market-Aware Pricing
```typescript
// Fetch current market price
const ticker = await axios.get(`${BASE_URL}/api/v1/ticker?symbol=${MARKET}`);
const price = parseFloat(ticker.data.lastPrice);

// Or use orderbook mid-price
const depth = await axios.get(`${BASE_URL}/api/v1/depth?symbol=${MARKET}`);
const bestBid = parseFloat(depth.data.bids[0][0]);
const bestAsk = parseFloat(depth.data.asks[0][0]);
const midPrice = (bestBid + bestAsk) / 2;
```

#### 3. Environment Configuration
```typescript
// .env file
BASE_URL=http://localhost:3000
MARKET=TATA_INR
USER_ID=5
TOTAL_BIDS=15
TOTAL_ASK=15

// index.ts
const BASE_URL = process.env.BASE_URL || "http://localhost:3000";
```

#### 4. Logging
```typescript
import winston from 'winston';

const logger = winston.createLogger({
    level: 'info',
    format: winston.format.json(),
    transports: [
        new winston.transports.File({ filename: 'bot.log' }),
        new winston.transports.Console()
    ]
});

logger.info('Placing order', { market, price, side });
```

#### 5. Profitability Tracking
```typescript
class ProfitTracker {
    private pnl = 0;
    
    recordTrade(fill: Fill, side: 'buy' | 'sell') {
        if (side === 'buy') {
            this.pnl -= fill.qty * fill.price;
        } else {
            this.pnl += fill.qty * fill.price;
        }
    }
    
    getPnL() { return this.pnl; }
}
```

#### 6. Dynamic Spread Adjustment
```typescript
// Adjust spread based on volatility
const volatility = calculateVolatility(recentPrices);
const spread = baseSpread * (1 + volatility);

// Or based on orderbook depth
if (orderbookDepth < threshold) {
    spread *= 0.8;  // Tighten spread for more liquidity
}
```

#### 7. Order Tracking
```typescript
class OrderManager {
    private placedOrders = new Set<string>();
    
    placeOrder(order: Order) {
        const orderId = await api.createOrder(order);
        this.placedOrders.add(orderId);
        return orderId;
    }
    
    getPlacedOrders() {
        return Array.from(this.placedOrders);
    }
}
```

#### 8. Multiple Markets
```typescript
const MARKETS = ["TATA_INR", "SOL_USDC", "BTC_INR"];

async function main() {
    await Promise.all(MARKETS.map(market => manageMarket(market)));
}
```

---

## Advanced Usage

### Running Multiple Instances

You can run multiple bots with different configurations:

```bash
# Terminal 1: Market TATA_INR, User 5
MARKET=TATA_INR USER_ID=5 bun run index.ts

# Terminal 2: Market SOL_USDC, User 6
MARKET=SOL_USDC USER_ID=6 bun run index.ts
```

### Custom Strategies

Modify the price calculation or order placement for different strategies:

**Mean Reversion**:
```typescript
// Place orders closer to historical mean
const meanPrice = calculateMeanPrice(priceHistory);
const price = meanPrice + (currentPrice - meanPrice) * 0.5;
```

**Momentum**:
```typescript
// Follow price trend
const trend = calculateTrend(priceHistory);
const price = currentPrice + trend * momentum;
```

---

## Conclusion

This Market Maker Bot provides a simple yet functional market-making service for development and testing. While basic, it demonstrates key concepts:

- ✅ Automated order management
- ✅ Dynamic orderbook maintenance
- ✅ Price-aware order placement

For production use, consider the improvements listed above, especially:
- Error handling
- Market-aware pricing
- Profitability tracking
- Multi-market support

---

**Built for providing liquidity and testing exchange infrastructure**

