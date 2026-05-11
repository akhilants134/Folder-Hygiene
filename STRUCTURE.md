# Project Structure

## Overview

Feature-based architecture. Each feature owns its code. Shared UI, hooks, utilities, and base services live in dedicated folders.

## Current State

The current `src/` folder is flat and contains 30 files:

- App.jsx
- Button.jsx
- CartItem.jsx
- CartSummary.jsx
- CheckoutModal.jsx
- Dashboard.jsx
- EmptyState.jsx
- ErrorMessage.jsx
- LoginForm.jsx
- LogoutButton.jsx
- Modal.jsx
- Navbar.jsx
- OrderCard.jsx
- OrdersList.jsx
- ProductCard.jsx
- ProductList.jsx
- Spinner.jsx
- apiClient.js
- cartService.js
- formatCurrency.js
- index.css
- loginService.js
- main.jsx
- ordersService.js
- productsService.js
- truncateText.js
- useCart.js
- useDebounce.js
- useLogin.js
- useProducts.js

Time to find the cart checkout logic in this flat structure: about 4 hours for a new engineer, because the cart UI, cart state, checkout modal, and checkout service are split across unrelated root-level files.

## File Mapping

- App.jsx -> src/App.jsx
- main.jsx -> src/main.jsx
- index.css -> src/index.css

- LoginForm.jsx -> src/features/auth/LoginForm.jsx
- useLogin.js -> src/features/auth/useLogin.js
- loginService.js -> src/features/auth/loginService.js
- LogoutButton.jsx -> src/features/auth/LogoutButton.jsx

- CartItem.jsx -> src/features/cart/CartItem.jsx
- CartSummary.jsx -> src/features/cart/CartSummary.jsx
- CheckoutModal.jsx -> src/features/cart/CheckoutModal.jsx
- cartService.js -> src/features/cart/cartService.js
- useCart.js -> src/features/cart/useCart.js

- ProductCard.jsx -> src/features/products/ProductCard.jsx
- ProductList.jsx -> src/features/products/ProductList.jsx
- productsService.js -> src/features/products/productsService.js
- useProducts.js -> src/features/products/useProducts.js

- Dashboard.jsx -> src/features/orders/Dashboard.jsx
- OrdersList.jsx -> src/features/orders/OrdersList.jsx
- OrderCard.jsx -> src/features/orders/OrderCard.jsx
- ordersService.js -> src/features/orders/ordersService.js

- Button.jsx -> src/components/Button.jsx
- Modal.jsx -> src/components/Modal.jsx
- Spinner.jsx -> src/components/Spinner.jsx
- EmptyState.jsx -> src/components/EmptyState.jsx
- ErrorMessage.jsx -> src/components/ErrorMessage.jsx
- Navbar.jsx -> src/components/Navbar.jsx

- useDebounce.js -> src/hooks/useDebounce.js

- formatCurrency.js -> src/utils/formatCurrency.js
- truncateText.js -> src/utils/truncateText.js

- apiClient.js -> src/services/apiClient.js

## Target Folder Tree

```text
src/
├── App.jsx
├── main.jsx
├── index.css
├── components/
│   ├── Button.jsx
│   ├── EmptyState.jsx
│   ├── ErrorMessage.jsx
│   ├── Modal.jsx
│   ├── Navbar.jsx
│   └── Spinner.jsx
├── features/
│   ├── auth/
│   │   ├── LoginForm.jsx
│   │   ├── LogoutButton.jsx
│   │   ├── loginService.js
│   │   └── useLogin.js
│   ├── cart/
│   │   ├── CartItem.jsx
│   │   ├── CartSummary.jsx
│   │   ├── CheckoutModal.jsx
│   │   ├── cartService.js
│   │   └── useCart.js
│   ├── orders/
│   │   ├── Dashboard.jsx
│   │   ├── OrderCard.jsx
│   │   ├── OrdersList.jsx
│   │   └── ordersService.js
│   └── products/
│       ├── ProductCard.jsx
│       ├── ProductList.jsx
│       ├── productsService.js
│       └── useProducts.js
├── hooks/
│   └── useDebounce.js
├── services/
│   └── apiClient.js
└── utils/
    ├── formatCurrency.js
    └── truncateText.js
```

## Folder Rules

### features/

One subfolder per product area. Put feature-specific UI, hooks, and services here when they only make sense in that feature. Examples: `features/cart/CartSummary.jsx`, `features/auth/useLogin.js`, `features/orders/ordersService.js`.

### components/

Reusable UI that multiple parts of the app can share. If it is a generic visual element and not tied to one domain, it belongs here. Examples: `Button.jsx`, `Modal.jsx`, `Spinner.jsx`, `EmptyState.jsx`.

### hooks/

Shared hooks with no feature-specific business logic. Examples: `useDebounce.js`.

### utils/

Pure functions with no React dependency and no side effects. Examples: `formatCurrency.js`, `truncateText.js`.

### services/

Shared infrastructure and base API clients. Feature-specific API calls stay inside the feature folder. Example: `apiClient.js`.

## Adding a New Feature

1. Create `src/features/[feature-name]/`.
2. Add the feature's components, hooks, and service calls inside that folder.
3. Move anything shared by 2+ features into `src/components/`, `src/hooks/`, `src/utils/`, or `src/services/`.
4. Update imports so the feature only reaches into shared folders when needed.
5. Update this file with the new feature folder and its ownership rules.

## Decision Tree

1. Is it used by exactly one feature?
   - Yes: place it in `src/features/[feature-name]/`
   - No: continue
2. Is it a UI component that renders JSX?
   - Yes: place it in `src/components/`
   - No: continue
3. Is it a custom React hook?
   - Yes: place it in `src/hooks/` if shared, or in the owning feature folder if feature-specific
   - No: continue
4. Is it a pure function with no React dependency?
   - Yes: place it in `src/utils/`
   - No: place it in `src/services/`

## Before vs After

Before, the project hid everything in one flat `src/` directory, so cart, auth, products, and orders logic were interleaved at the same level. That made it hard to know where a new file belonged or where to look for a specific workflow.

After, each domain has a dedicated feature folder and shared code is separated by responsibility. For example, cart checkout lives together in `src/features/cart/`, so a new engineer can find `CartSummary.jsx`, `CheckoutModal.jsx`, and `cartService.js` immediately.
