# Vanity Forge

A BIP39 → Ethereum vanity address generator with a live, dark-themed terminal
dashboard. Generates real, importable wallets whose address starts with,
ends with, or contains a recognizable hex pattern of your choice.

```
                                    ╦  ╦╔═╗╔╗╔╦╔╦╗╦ ╦   ╔═╗╔═╗╦═╗╔═╗╔═╗
                                    ╚╗╔╝╠═╣║║║║ ║ ╚╦╝   ╠╣ ║ ║╠╦╝║ ╦║╣
                                     ╚╝ ╩ ╩╝╚╝╩ ╩  ╩    ╚  ╚═╝╩╚═╚═╝╚═╝
```

**This is a fully portable distribution.** A complete Python 3.12 runtime and
all required libraries ship inside the `python/` subfolder. Nothing needs to
be installed on the target machine — just unzip and double-click. Windows
x64 only.

---

## What it does

For every iteration, the program:

1. Generates a fresh BIP39 mnemonic (12 or 24 words) using cryptographically
   secure randomness from the operating system.
2. Derives the Ethereum private key at the standard path `m/44'/60'/0'/0/0`
   (the same path used by MetaMask, Trust Wallet, Rabby, Ledger, etc.).
3. Computes the EIP-55 checksummed address.
4. Keeps the address only if it matches the vanity pattern you specified.

Matched addresses are real, brand-new Ethereum wallets that you fully own.
The mnemonic phrase saved alongside is all you need to import the wallet
into any BIP39-compatible application.

---

## Quick start

### Double-click

Run **`vanity_forge.bat`** from Windows Explorer. The batch script switches
into the project folder and launches the bundled Python interpreter on
`vanity_forge.py`. Nothing else to configure.

### From a terminal

```
.\vanity_forge.bat
```

…or directly via the bundled interpreter:

```
.\python\python.exe vanity_forge.py
.\python\python.exe vanity_forge.py --prefix CAFE --suffix DEAD --workers 8
```

---

## Folder layout

```
vanity_forge\
├── vanity_forge.py          ← the program
├── vanity_forge.bat         ← Windows launcher (uses .\python\python.exe)
├── README.md                ← this file
├── python\                  ← bundled Python 3.12.7 + all dependencies
│   ├── python.exe
│   ├── python312.dll
│   ├── python312._pth       ← configured for Lib\site-packages
│   ├── Lib\site-packages\   ← rich, mnemonic, eth-account, …
│   └── …                    (standard library, etc.)
└── vanity_results\          ← created on first run
    ├── matches.txt
    ├── matches.jsonl
    └── stats.csv
```

The full bundle is about **80 MB** on disk. You can zip the entire
`vanity_forge\` folder and copy it to any other Windows x64 machine —
it will run there with no installation step.

---

## Interactive mode

The script walks you through:

1. **Match type** — choose how the pattern should match the address:
   - `[1]` Start only — `0xCAFE..........................................`
   - `[2]` End only — `..........................................DEAD`
   - `[3]` Anywhere — pattern appears somewhere in the address
   - `[4]` Start + End — both ends must match
   - `[5]` Custom — combine any of start / end / anywhere
2. **Pattern text** — type any word, even with non-hex letters (see
   *Auto-conversion* below).
3. **Case sensitive?** — match the EIP-55 displayed casing exactly
   (much harder; default no).
4. **Mnemonic length** — 12 words (faster, default) or 24 words.
5. **Workers** — number of parallel processes (default: half of your
   CPU cores).

A confirmation panel shows the difficulty before the search starts.

---

## Command-line mode

For repeatable runs and scripts:

```
.\python\python.exe vanity_forge.py --prefix CAFE
.\python\python.exe vanity_forge.py --suffix DEAD
.\python\python.exe vanity_forge.py --contains BEEF
.\python\python.exe vanity_forge.py --prefix CAFE --suffix DEAD
.\python\python.exe vanity_forge.py --prefix C0DE --contains BEEF --case-sensitive
.\python\python.exe vanity_forge.py --prefix CAFE --suffix DEAD --strength 256 --workers 8
```

| Flag | Description | Default |
|---|---|---|
| `--prefix HEX` | match at the start (right after `0x`) | none |
| `--suffix HEX` | match at the end | none |
| `--contains HEX` | match anywhere in the address | none |
| `--case-sensitive` | require exact EIP-55 casing | off |
| `--strength {128,256}` | mnemonic entropy: 128 = 12 words, 256 = 24 words | 128 |
| `--workers N` | parallel processes | half of CPU cores |

You can combine `--prefix`, `--suffix`, and `--contains` freely.
At least one must be provided to skip the interactive menu.

`Ctrl+C` stops the search at any time and saves a final summary.

---

## Auto-conversion (leet)

Ethereum addresses use only the 16 hex characters: `0-9` and `a-f`.
If you type a word that contains other letters, the program tries
to substitute them automatically using common leet-speak conventions:

| Letter | Becomes |
|---|---|
| `O` | `0` |
| `I`, `L` | `1` |
| `Z` | `2` |
| `H` | `4` |
| `S` | `5` |
| `G` | `6` |
| `T` | `7` |
| `Q` | `9` |

So when you type:

| Input | Becomes |
|---|---|
| `BOSS` | `B055` |
| `LOST` | `1057` |
| `IDLE` | `1D1E` |
| `BOOT` | `B007` |
| `GOOSE` | `60055` |
| `BLAZE` | `81A2E` |

**Letters with no hex equivalent and no leet substitute:**
`J K M N P R U V W X Y` — words containing these will be rejected
with a clear error pointing to the offending characters. Pick a
different word.

---

## Difficulty reference

The search space depends on pattern length, position, and casing.
Below are the *expected attempts to find one match* for case-insensitive
search:

| Pattern (single fixed position) | Difficulty | Time @ 300 addr/s (50% prob.) |
|---|---|---|
| 3 hex chars | 1 / 4 096 | ~9 seconds |
| 4 hex chars | 1 / 65 536 | ~2 minutes |
| 5 hex chars | 1 / 1 048 576 | ~40 minutes |
| 6 hex chars | 1 / 16 777 216 | ~11 hours |
| 7 hex chars | 1 / 268 435 456 | ~7 days |
| 8 hex chars | 1 / 4.3 billion | ~4 months |

**Combined Start + End** multiplies the difficulties:
`CAFE` (16⁴) × `DEAD` (16⁴) = 16⁸ ≈ 4.3 billion attempts.

**Case-sensitive** roughly doubles each letter (because EIP-55 casing
is essentially 50/50 random per letter), e.g. `CAFE` case-sensitive
≈ 32⁴ ≈ 1 million instead of 65 536.

**Throughput** depends on your CPU; expect 30–80 addr/s per core in
pure Python. The dashboard shows your live rate.

---

## Output files

All results are saved to `vanity_results/` next to the script,
regardless of where you launched it from.

| File | Format | Contents |
|---|---|---|
| `matches.txt` | Human-readable plain text | One section per match: pattern, address, private key, mnemonic |
| `matches.jsonl` | JSON Lines (one match per line) | Same data, easy to parse with `pandas.read_json("matches.jsonl", lines=True)` |
| `stats.csv` | CSV, one snapshot per minute | Timestamp, elapsed seconds, total addresses tested, matches found, current rate, configured pattern. Useful to plot throughput over long runs. |
| `stats.legacy_*.csv` | (only if upgrading from an older version) | Old-schema stats backed up automatically |

`matches.txt` example:

```
=== 2026-04-25T22:23:35 ===
Pattern:     prefix=CAFE, case_sensitive=False
Address:     0xcAFeaa0EDcCC230053229bbB90dbB9F100326E8c
Private key: 0xa1b2c3...
Mnemonic:    token what acid spike ... orbit zone
```

---

## Importing a match into MetaMask / Trust / Rabby

A match is a fully working BIP39 wallet. To use it:

1. Open MetaMask (or any other BIP39 wallet).
2. **Import wallet → Secret Recovery Phrase**.
3. Paste the 12-word (or 24-word) mnemonic from `matches.txt`.
4. The wallet displays your vanity address as account #0.

The derivation path is the standard `m/44'/60'/0'/0/0`, so every
major wallet recognizes it without configuration.

---

## Security warnings

- **`matches.txt` and `matches.jsonl` contain mnemonic phrases and
  private keys in plaintext.** Treat them like any other seed phrase:
  - Do not share them.
  - Do not paste them online (Discord, support tickets, AI chats…).
  - Do not commit them to version control. Add `vanity_results/`
    to your `.gitignore`.
- The wallets generated have **zero balance** until you fund them —
  there is nothing to steal yet, but anyone with the mnemonic
  becomes the owner the moment funds arrive.
- The bundled Python and its libraries make no network calls. The
  program runs fully offline once unpacked. You can verify by
  watching outbound connections — there are none.

---

## Performance tips

- The default of *half your CPU cores* leaves room for the
  dashboard, your editor, and the rest of your system to stay
  responsive. Bump `--workers` if you want maximum throughput
  on a dedicated machine.
- More workers than physical cores rarely helps; the bottleneck
  is PBKDF2 iterations, which are CPU-bound.
- 24-word mnemonics (`--strength 256`) are slightly slower per
  attempt than 12-word, but produce the same kind of address.
- Closing other heavy applications (browsers, IDE indexers) can
  noticeably increase the rate shown on the live dashboard.

---

## Layout of the live dashboard

```
┌── Vanity Forge ─────────────────────────────────────────────┐
│   ASCII logo + version                                      │
└─────────────────────────────────────────────────────────────┘
┌─ [*] Configuration ──┐  ┌─ [!] Matches (N) ─────────────────┐
│  Prefix      CAFE    │  │  #  Address              Time     │
│  Suffix      DEAD    │  │  1  0xCAFE..........DEAD 22:23:35 │
│  Case        no      │  │  …                                │
│  Mnemonic    12 wds  │  │                                   │
│  Workers     4       │  │                                   │
│  Difficulty  1 / 4G  │  │                                   │
└──────────────────────┘  │                                   │
┌─ [#] Live stats ─────┐  │                                   │
│  Rate     312 addr/s │  │                                   │
│  Tested   24 815     │  │                                   │
│  Elapsed  00:02:54   │  │                                   │
│  ETA(50%) 02:11      │  │                                   │
│  Hit prob 20.87 %    │  │                                   │
│  Matches  1          │  │                                   │
└──────────────────────┘  └───────────────────────────────────┘
┌─ Ctrl+C to stop & save  •  results: …\vanity_results ───────┐
└─────────────────────────────────────────────────────────────┘
```

`Configuration` (cyan) shows what you searched for.
`Live stats` (green) updates eight times per second.
`Matches` (magenta) lists every hit; the matching parts of each
address are highlighted.

---

## Troubleshooting

**The dashboard prints scrolling instead of staying in place.**
Your terminal does not support cursor positioning. Try Windows
Terminal or the integrated terminal in VS Code — both work.

**"%1 is not a valid Win32 application" when double-clicking the .bat.**
You are on a 32-bit Windows or ARM machine. The bundled Python is
Windows x64 only. Either install a 64-bit Windows or replace the
contents of `python\` with the matching embeddable build from
[python.org/downloads/windows](https://www.python.org/downloads/windows/).

**Antivirus quarantines `python.exe` or `_ssl.pyd`.**
The bundled Python is the official `python-3.12.7-embed-amd64.zip`
from python.org and is signed by the PSF. If your AV is overzealous,
add the `python\` folder to its allow-list, or re-download the zip
from python.org and re-extract.

**I want to update or add a Python package.**
Run pip directly against the bundled interpreter:

```
.\python\python.exe -m pip install --upgrade rich
.\python\python.exe -m pip install some-other-package
```

Packages install into `python\Lib\site-packages\`.

**I want to resume a long run later.**
Each run starts fresh: there is no checkpoint of "addresses already
tried" because the keyspace is far larger than anything storable.
The `stats.csv` file aggregates all sessions, so you can see the
combined throughput history across multiple runs.

---

## What's bundled

The portable build ships:

- **Python 3.12.7** — official `python-3.12.7-embed-amd64.zip`
  from [python.org](https://www.python.org/downloads/release/python-3127/)
- **rich** — terminal UI
- **mnemonic** — BIP39 phrase generation
- **eth-account** + transitive deps (`eth-keys`, `eth-utils`, `eth-rlp`,
  `eth-keyfile`, `eth-typing`, `eth-abi`, `eth-hash`, `rlp`, `parsimonious`,
  `hexbytes`, `pycryptodome`, `bitarray`, `ckzg`, `cytoolz`, `toolz`,
  `pydantic`, `pydantic-core`, `annotated-types`, `typing-extensions`,
  `typing-inspection`, `regex`)

All wheels are the official releases from [PyPI](https://pypi.org)
for Python 3.12 / Windows x64.

---

## A note on the math

Vanity address generation works because the *target subspace* is
small. With 4 hex characters there are only 65 536 valid prefixes,
so finding one specific match is fast.

This is fundamentally different from trying to guess a wallet that
already has funds: that requires hitting a specific 256-bit private
key out of 2²⁵⁶ possibilities, or a specific BIP39 seed out of 2¹²⁸
or 2²⁵⁶ possibilities. The expected attempts for either are larger
than the number of atoms in the visible universe. Vanity Forge uses
the *exact same generation pipeline*, but only filters on a tiny
substring of the address — that is why it works in seconds to days
rather than a heat-death-of-the-universe timescale.

---

## License & attribution

Single self-contained script. Free to use, modify, and share.
The mnemonics it generates are yours alone — keep them safe.
