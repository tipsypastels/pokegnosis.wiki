# Build Options
Gnosis lets you customize your experience in various ways. These options are not available in the patch version - to play the game with one or more of these settings enabled, you must build your own copy of the game and pass in the option name as an environment variable. For example, with the `NO_HERBS` option, you can use:

```bash
make NO_HERBS=1
```

---

### `NO_HERBS`
Forces Gnosis to use the original names for healing items (Potion, Burn Heal, etc) instead of the new herb versions introduced in the game (Healing Herb, Soothing Herb, etc). This is a convenience feature for players who don't want to learn the new names, but is not the recommended game experience.