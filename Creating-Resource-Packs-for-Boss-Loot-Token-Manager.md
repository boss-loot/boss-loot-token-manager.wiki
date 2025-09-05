To add your own assets to Boss Loot Token Manager (BLTM), you only need few things:

## 1. Define the resources Object in your module
This object should contain your token definitions using any structure you like.
Example (resources.js):
```js
const resources = {
  undead: {
    skeleton1: {
      color1: {
        static: 'modules/your-module-name/artwork/skeleton-1-static.webp',
        animated: 'modules/your-module-name/artwork/skeleton-1-animated.webm',
      },
    },
  },
};
```

## 2. Register the Pack with BLTM
In your module.js, register the resource pack using the bltm.ready hook:
```js

Hooks.once('bltm.ready', () => {
  Hooks.call('bltm.register.pack', resources, 'my-pack-id', 0);
});
```
 - my-pack-id must be a unique string, used as the ID of your pack inside BLTM.
 - The hook must be called after Foundry is ready.
 - The optional 4th argument (integer) is the pack priority (default 0), used when checking for duplicate assets. Higher numbers take precedence. If you’re unsure, just leave it at 0.
   - Example: if both Pack A (priority 5) and Pack B (priority 10) contain the same file, Pack B’s asset will be used.
   - If duplicate check is disabled (module settings), priority is ignored.

Here are some examples used by **Boss Loot Token Packs**:

| Pack ID | Description                 |
|---------|-----------------------------|
| td00    | Top Down Tokens Pack 00     |
| td01    | Top Down Tokens Pack 01     |
| pt01    | Portrait Tokens Pack 01     |
| blcp    | Boss Loot Collection Premium |

## 3. Verify Integration
If all the steps were followed correctly, then when you activate your module you should be able to see it in the BLTM interface.
To view your assets:

 - Open Boss Loot Token Manager in Foundry.
 - Use the search box with `my-pack-id*` to filter and display your assets.