# TypeScript 7 retries content mapper registration in VS Code

A mapper-specific `include` makes TypeScript send a relative document selector. The TypeScript 7 extension can fail to register it and repeatedly retry. No SvelteKit, build step or dev server is needed.

## Reproduce

1. Run `npm install` and open **this folder** as a trusted VS Code workspace.
2. Use the **TypeScript 7** extension (`TypeScriptTeam.native-preview` **1.0.2**). The Svelte content mapper is installed locally by npm.
3. Open `src/index.ts`. Run **TypeScript: Select TypeScript Version...** and select the workspace SDK (`7.1.1-rc`). The workspace settings enable TS7, but a nightly SDK may still be selected.
4. Open `src/App.svelte` to the side, leaving `index.ts` open. Make sure `App.svelte` is in **Plain Text** mode and **keep it focused**.
5. Run **TypeScript: Restart TS Server**. Check **Output → TypeScript 7**. If needed, use **Developer: Set Log Level... → TypeScript 7 → Trace**, then repeat the restart with `App.svelte` focused.

**Expected:** The providers register once. **Actual:** Registration can fail repeatedly with:

```text
failed to register content mapper text document sync: request failed: [-32603]: Request client/registerCapability failed with message: The "path" argument must be of type string. Received type undefined
```

If the editor becomes sluggish, run **Developer: Reload Window** to clear duplicate registrations.

## Control

Remove only `"include": ["src/**/*"]` from the `contentMappers` entry in `tsconfig.json` (and the preceding comma). Keep the top-level `"include": ["src"]`. Reload and repeat. The mapper now uses a plain `**/*.svelte` glob and registration should succeed.

Focus matters: `index.ts` loads the configured project, but if it is active during registration, the built-in TypeScript selector matches before VS Code evaluates the relative pattern.
