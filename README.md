# Storage Manager

Zero-dependency, SSR-safe TypeScript helper for browser **Web Storage** (`localStorage` & `sessionStorage`) with built-in availability checks and React hook ergonomics.

[![Storage Manager CI](https://github.com/lc-2025/storage-manager/actions/workflows/ci.yml/badge.svg)](https://github.com/lc-2025/storage-manager/actions/workflows/ci.yml) [![Storage Manager CD](https://github.com/lc-2025/storage-manager/actions/workflows/cd.yml/badge.svg)](https://github.com/lc-2025/storage-manager/actions/workflows/cd.yml)

**NPM Registry:** [https://npmjs.com/package/@lc-2025/storage-manager](https://npmjs.com/package/@lc-2025/storage-manager)

---

## Overview

**`@lc-2025/storage-manager`** provides a clean, type-safe abstraction over the native browser `Storage API`. It validates runtime storage availability before executing operations—preventing runtime exceptions in SSR contexts, private browsing modes, or restricted iframes—and powers state persistence in [`@lc-2025/theme-switcher`](https://github.com/lc-2025/theme-switcher).

### Key Capabilities

- **Zero Runtime Dependencies:** Pure ESM TypeScript output compiled directly via `tsc` with bundled `.d.ts` declarations.
- **Safe Feature Detection:** Guards `localStorage` and `sessionStorage` access against missing `window` objects (SSR) and disabled browser storage quotas.
- **Framework-Agnostic & React Ready:** Works identically inside React components (`useStorage`) or plain TypeScript/JavaScript modules.
- **Batch Cleanup Support:** Supports single-key reads/writes alongside multi-key removal (`deleteStorages`).

### Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Core & Compilation** | TypeScript 5.9 (`tsc` ESM + `.d.ts`), Native Web Storage API |
| **Testing & Quality** | Jest 30 (`jsdom`), Testing Library, ESLint 9, Prettier 3 |
| **CI/CD & Distribution** | Node.js 22 LTS, Husky, GitHub Actions, NPM Registry (Provenance) |

---

## Getting Started

### Installation

```bash
npm install @lc-2025/storage-manager
```

### Usage

#### Inside a React Component (`localStorage` — default)

```tsx
import { useStorage } from '@lc-2025/storage-manager';

export const UserPreferences = () => {
  const { getStorage, setStorage } = useStorage();

  const handleSave = () => {
    setStorage('preferredLocale', 'en-US');
  };

  const currentLocale = getStorage('preferredLocale');

  return (
    <button type="button" onClick={handleSave}>
      Current locale: {currentLocale ?? 'default'}
    </button>
  );
};
```

#### As a Standalone Utility (`sessionStorage`)

```ts
import { useStorage } from '@lc-2025/storage-manager';

const { getStorage, setStorage, deleteStorages } = useStorage('session');

export const syncSessionDraft = (draftPayload: string) => {
  setStorage('draftBuffer', draftPayload);

  const saved = getStorage('draftBuffer');
  if (saved) {
    // Process draft and clean up session keys
    deleteStorages(['draftBuffer', 'draftTimestamp']);
  }
};
```

---

## API Reference

### `useStorage(type?)`

Initializes a safe storage accessor bound to either `localStorage` or `sessionStorage`.

| Parameter | Type | Default | Description |
| :--- | :--- | :---: | :--- |
| `type` | `'local' \| 'session'` | `'local'` | Selects the underlying Web Storage engine. |

#### Returned Methods

| Method | Signature | Description |
| :--- | :--- | :--- |
| `getStorage` | `(item: string) => string \| null` | Safely retrieves the stored value for `item`, or `null` if missing/unavailable. |
| `setStorage` | `(item: string, value: string) => void` | Safely writes `value` under `item` when storage is available. |
| `deleteStorages` | `(items: string[]) => void` | Iterates over `items` and removes each key from storage. |

---

## Local Development & Contributing

Requires **Node.js `>=22 <=22.20.0`** and **npm `>=10`**. See [CONTRIBUTING.md](./.github/CONTRIBUTING.md) for commit and PR guidelines.

| Command | Description |
| :--- | :--- |
| `npm install` | Installs dev dependencies and configures Husky git hooks. |
| `npm run lint` | Runs ESLint auto-fix and Prettier formatting/validation. |
| `npm run test` | Runs **Jest** unit tests in interactive watch mode. |
| `npm run test:ci` | Runs deterministic **Jest** tests for CI pipelines. |
| `npm run build` | Compiles TypeScript sources and `.d.ts` declarations into `dist/`. |
| `npm run deploy` | Publishes the package to NPM with `--provenance --access public`. |

---

## License

Released under the [MIT License](./LICENSE).
