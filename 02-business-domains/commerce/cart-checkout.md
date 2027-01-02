# Checkout Process Flow

**Last Updated**: 2027-01-02
**Status**: Updated for Wave 1 COD SLA, Timeout & Cart Merge Contracts
**Domain**: Commerce
**Services**: Checkout Service (Primary), Order Service (Integration), Payment Service
**Navigation**: [← Commerce Domain](../README.md) | [← Business Domains](../../README.md) | [Checkout Service →](../../03-services/core-services/checkout-service.md)

## Overview

This document describes the checkout confirmation flow, which converts a `Cart` into a final `Order`. After the service domain split, checkout processing is now handled by the dedicated `checkout` service, which orchestrates with the `order` service for order creation. The implementation follows a "Quote Pattern", where the cart acts as a quote that is finalized upon confirmation.

**Key Files:**
- **Checkout Service**: `checkout/internal/biz/checkout/confirm.go`
- **Order Integration**: `checkout/internal/client/order_client.go`
- **Order Creation**: `order/internal/biz/order/create.go`

---

## Key Flow Steps

The `ConfirmCheckout` function in the checkout service orchestrates a critical, multi-step process that involves several other services, including the order service for final order creation.

1.  **Session & Cart Validation**: The checkout service retrieves the `CheckoutSession` and the associated `CartSession`. It validates that the cart is in the correct `checkout` status.

2.  **Prerequisite Validation**: It ensures all necessary checkout steps have been completed (e.g., shipping address selected).

3.  **Inventory Reservation Extension**: It extends the TTL (Time-To-Live) of any existing inventory reservations to ensure stock is held while payment is processed.

4.  **Final Totals Calculation**: It calls the `calculateTotals` function to get the final, authoritative amount, which includes pre-tax subtotal, discounts, shipping, and taxes. Checkout passes **pre-tax `TotalPriceExclTax`** to `promotion.ValidatePromotions` (not tax-inclusive `FinalPrice`). `pricing` Discount CRUD is retired (`410 Gone`); `promotion` owns discounts with non-stackable best-discount selection and a hard `80%` max total discount cap.

5.  **Order Creation via Order Service**: `CreateOrderStep` calls the order service to create the `Order` record. Online `pending_payment` orders are subject to a **`35-minute`** saga payment timeout (`defaultSagaPaymentTimeout = 35 * time.Minute` in `order/internal/worker/cron/saga_timeout_worker.go`), not `5 minutes`.

6.  **Payment Processing (`PaymentAuthStep`)**:
    - **Online Payment**: Authorizes/captures payment via the `payment` service.
    - **Cash on Delivery (COD)**: Calls `ProcessPayment` (`payment_provider="cod"`, `payment_method="cod"`) to create a **`pending`** row in `payment_db`. COD orders stay `pending` through confirm/process/ship, are **exempt from the 35-minute timeout**, **auto-confirm after 24 hours**, and flip to `captured` only on delivery settlement (`ConfirmCODCollection`).

7.  **Payment Capture & Compensation**: After online payment authorization and order creation succeed, the checkout service captures the authorized funds. If capture fails, it rolls back the authorization and cancels the order (compensation).

9.  **Cart & Session Cleanup**: After a successful checkout, the `CartSession` is marked as inactive and the `CheckoutSession` is deleted. This cleanup is designed to be resilient, with retries and alerts if it fails, ensuring it doesn't block the confirmation response to the user.

10. **Event Publishing**: An `OrderCreated` event is published via the order service's Transactional Outbox pattern, ensuring the event is sent reliably after the order is committed to the database.

---

## Additional Checkout Flows

### 11. Start Checkout Flow

- **File**: `start.go`
- **Logic**:
  1. Creates a `CheckoutSession` from active cart
  2. Transitions cart status from `active` → `checkout` 
  3. Locks cart items to prevent modifications
  4. Validates shipping address and payment method
  5. Creates inventory reservations with TTL
  6. Returns checkout session for frontend

### 12. Update Checkout Flow

- **File**: `update.go`
- **Logic**:
  1. Updates shipping address, payment method, or other checkout details
  2. Re-validates inventory availability
  3. Recalculates totals with updated information
  4. Extends reservation TTL if needed

### 13. Preview Order Flow

- **File**: `preview.go` 
- **Logic**:
  1. Provides final order preview before confirmation
  2. Shows exact amounts, taxes, shipping
  3. Validates all prerequisites are met
  4. Does NOT create order or process payment

### 14. Payment Processing Flow

- **File**: `confirm_step_payment.go`
- **Logic**:
  1. **Cash on Delivery (COD)**:
     - Calls `ProcessPayment` (`payment_provider="cod"`, `payment_method="cod"`) to persist a `pending` row in `payment_db`
     - Remains `pending` through `confirmed`, `processing`, and `shipped`
     - Auto-confirms after **`24 hours`** (exempt from the `35-minute` online `pending_payment` saga timeout)
     - Transitions to `captured` only on delivery settlement (`ConfirmCODCollection`)
  2. **Online Payment**:
     - Authorizes and captures payment (with `35-minute` `pending_payment` saga timeout)
     - Handles capture failures with compensation

### 15. Guest-to-Login Cart Merge & TTL

- **File**: `checkout/internal/biz/cart/merge.go`
- **Logic**:
  1. Guest carts retain a **`30-day` TTL** (`CartExpirationGuest = 30 * 24 * time.Hour`)
  2. On login merge (`MergeStrategyMerge`), overlapping items use **`MAX(guest_qty, user_qty)`** per `(ProductID, WarehouseID)`
  3. Applied promo/coupon codes are deduplicated and preserved across merge

### 15. Checkout Validation Flow

- **File**: `validation.go`
- **Logic**:
  1. **Inventory Validation**: Checks stock availability
  2. **Address Validation**: Validates shipping address format
  3. **Payment Method Validation**: Ensures payment method is active
  4. **Prerequisite Check**: All required steps completed

---

## Sequence Diagrams

### Complete Checkout Confirmation Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant CS as Checkout Service
    participant OS as Order Service
    participant P as Payment Service
    participant W as Warehouse Service
    participant PR as Pricing Service
    participant PM as Promotion Service
    participant DB as Database
    participant E as Event Bus

    C->>G: POST /checkout/confirm
    G->>CS: ConfirmCheckout(sessionID)
    
    Note over CS: 1. Session & Cart Validation
    CS->>DB: GetCheckoutSession(sessionID)
    CS->>DB: GetCartSession(cartSessionID)
    
    Note over CS: 2. Prerequisite Validation
    CS->>CS: ValidateShippingAddress()
    CS->>CS: ValidatePaymentMethod()
    
    Note over CS: 3. Extend Inventory Reservations
    CS->>W: ExtendReservation(items, newTTL)
    W-->>CS: ReservationExtended
    
    Note over CS: 4. Final Totals Calculation
    CS->>PR: CalculateFinalPrice(cart)
    CS->>PM: ValidatePromotions(cart)
    CS->>PR: CalculateTax(cart, location)
    
    par Parallel Calculations
        PR-->>CS: FinalPricing
    and
        PM-->>CS: FinalDiscounts
    and
        PR-->>CS: TaxAmount
    end
    
    Note over CS: 5. Payment Authorization
    alt COD Payment
        CS->>CS: SkipPaymentAuth()
    else Online Payment
        CS->>P: AuthorizePayment(amount, method)
        P-->>CS: AuthorizationResult
        
        alt Authorization Failed
            CS-->>C: PaymentAuthFailed
        end
    end
    
    Note over CS: 6. Order Creation via Order Service
    CS->>OS: CreateOrder(orderData)
    OS->>DB: CreateOrder(orderData)
    OS-->>CS: OrderCreated(orderID)
    
    Note over CS: 7. Payment Capture
    alt COD Payment
        CS->>CS: SetPaymentPending()
    else Online Payment
        CS->>P: CapturePayment(authID, amount)
        P-->>CS: CaptureResult
        
        alt Capture Failed
            Note over CS: 8. Compensation
            CS->>P: VoidAuthorization(authID)
            CS->>OS: UpdateOrderStatus(orderID, cancelled)
            CS-->>C: CheckoutFailed
        end
    end
    
    Note over CS: 9. Success - Cleanup & Events
    CS->>DB: DeactivateCartSession()
    CS->>DB: DeleteCheckoutSession()
    OS->>E: PublishEvent(OrderCreated)
    
    CS-->>G: CheckoutSuccess(order)
    G-->>C: OrderConfirmation
```

### Start Checkout Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant CS as Checkout Service
    participant OS as Order Service
    participant W as Warehouse Service
    participant DB as Database
    participant Cache as Redis

    C->>CS: StartCheckout(cartSessionID)
    
    CS->>DB: GetCartSession(cartSessionID)
    CS->>CS: ValidateCartActive()
    
    Note over CS: Lock Cart Items
    CS->>DB: UpdateCartStatus(checkout)
    
    Note over CS: Create Reservations
    loop For each cart item
        CS->>W: ReserveStock(productID, quantity, TTL)
        W-->>CS: ReservationCreated
    end
    
    Note over CS: Create Checkout Session
    CS->>DB: CreateCheckoutSession()
    CS->>Cache: InvalidateCart(sessionID)
    
    CS-->>C: CheckoutSession
```

### Payment Authorization & Capture Flow

```mermaid
sequenceDiagram
    participant CS as Checkout Service
    participant OS as Order Service
    participant P as Payment Service
    participant DB as Database
    participant PG as Payment Gateway

    CS->>P: AuthorizePayment(amount, method)
    P->>PG: CreateAuthorization()
    PG-->>P: AuthResult(authID, status)
    
    alt Authorization Success
        P-->>CS: AuthorizeSuccess(authID)
        
        Note over CS: Create Order via Order Service
        CS->>OS: CreateOrder(orderData)
        OS->>DB: CreateOrder()
        OS-->>CS: OrderCreated(orderID)
        
        Note over CS: Capture Payment
        CS->>P: CapturePayment(authID, amount)
        P->>PG: CaptureAuthorization(authID)
        
        alt Capture Success
            PG-->>P: CaptureSuccess
            P-->>CS: CaptureSuccess
        else Capture Failed
            PG-->>P: CaptureFailed
            P-->>CS: CaptureFailed
            
            Note over CS: Compensation
            CS->>P: VoidAuthorization(authID)
            CS->>OS: UpdateOrderStatus(orderID, cancelled)
        end
    else Authorization Failed
        P-->>CS: AuthorizeFailed
    end
```

### Error Recovery & Compensation Flow

```mermaid
flowchart TD
    A[Checkout Confirm] --> B{Payment Auth}
    B -->|Success| C[Create Order]
    B -->|Failed| D[Return Auth Error]
    
    C --> E{Order Created?}
    E -->|Success| F[Capture Payment]
    E -->|Failed| G[Return Order Error]
    
    F --> H{Capture Success?}
    H -->|Success| I[Cleanup & Events]
    H -->|Failed| J[Start Compensation]
    
    J --> K[Void Authorization]
    K --> L[Cancel Order]
    L --> M[Alert DLQ]
    
    I --> N[Order Complete]
    
    D --> O[End - Failed]
    G --> O
    M --> P[End - Compensated]
```

### Atomicity & Resilience Note

- **Current Implementation**: `CreateOrderStep` runs before `PaymentAuthStep` via the in-memory `confirm_runner.go` Saga runner. Online `pending_payment` orders use a **`35-minute`** timeout (`saga_timeout_worker.go`), while COD orders create a `pending` row in `payment_db` and auto-confirm after `24h`.
- **Follow-up Hardening**: Persist Saga state in PostgreSQL, defer promo consumption until payment authorization succeeds (or add compensating rollback), emit `checkout.failed` for downstream compensation (e.g., Loyalty), and route failed compensations to a DLQ.
