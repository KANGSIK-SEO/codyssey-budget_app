# File-Based Household Budget Console Program

**Mission Number:** B2-1
**Stage:** AI/SW Fundamentals / Python and Git In-Depth
**Study Time:** 60 hours (1.5 weeks)

## Structure (Module Separation)

```
budget_app/
├── __main__.py        # Entry point for python -m budget_app
├── cli.py             # Argument parsing + command dispatch
├── services.py        # Business logic + validation
├── storage.py         # File I/O (generator streaming, atomic replacement)
├── models.py          # @dataclass (Transaction/Category/Budget)
└── decorators.py      # Common concerns (exceptions/time measurement)
data/                  # Persistent storage (3 files)
├── transactions.jsonl
├── categories.jsonl
└── budgets.jsonl
docs/
└── 평가대비_노트.md    # Notes for peer review presentation/QA preparation
```

## Key Implementation Points

### Generator Streaming
`TransactionStore.stream()` `yield`s the file line by line. It does not load the entire file into memory → safe for large volumes of data.
`list_recent` / `search` / `export_csv` / `summary` all receive and process this stream directly.

### Atomic update/delete
`replace_all` writes to a temporary file, then does an atomic swap with `os.replace`. If something fails midway, the original file is preserved.

### Separating Common Concerns with Decorators
`@trace_errors` (`decorators.py`):
- ValueError → friendly guidance + exit 2
- FileNotFoundError → hint about the data directory
- Other exceptions → print only the type+message (no stack trace)

`@timed("label")` — prints execution time to stderr only when the `--profile` option is given.

### Type Hints
Applied throughout, e.g. `Transaction.amount: int`, `tags: List[str]`, and in function signatures → lets the IDE/type checker verify contracts.

### Option Notation
Since the PDF spec mixes single-dash (`-from`) and double-dash (`--from`) notation, **both forms are supported**.
Uses the argparse pattern `add_argument("-from", "--from", dest=...)`.

## Running

```bash
cd budget_app
python3 -m budget_app -h                                     # Help
python3 -m budget_app add                                    # Interactively add a transaction
python3 -m budget_app list --limit 10
python3 -m budget_app search --from 2026-05-01 --to 2026-05-31 --category food --q 저녁
python3 -m budget_app summary --month 2026-05 --top 3
python3 -m budget_app budget set --month 2026-05 --amount 100000
python3 -m budget_app category add health
python3 -m budget_app update --id TX-000001 --memo "수정됨"
python3 -m budget_app delete --id TX-000002
python3 -m budget_app export --out export.csv --month 2026-05
python3 -m budget_app import --from import.csv
```

## Storage Format
JSONL (1 line = 1 record). Human-readable, and simple since it's append-only. Persistent storage is split across 3 files:
- `transactions.jsonl` — transaction history
- `categories.jsonl` — list of categories
- `budgets.jsonl` — monthly budgets

The default storage folder is `./data`. It can be changed with `--data-dir <path>`.

## CSV Schema (import/export)

| column | required | format |
|---|---|---|
| date | Y | YYYY-MM-DD |
| type | Y | income/expense |
| category | Y | a registered category |
| amount | Y | positive integer |
| memo | N | string |
| tags | N | comma-separated |

Common: UTF-8, header included.

## Error Policy
- Printing stack traces is forbidden — only print in the form `[Error] cause` + `[Hint] solution`
- Exit code 0 on normal termination, exit code 2 on error termination

## Peer Review Preparation
See `docs/평가대비_노트.md`. It organizes the design decisions, key data flow, and anticipated questions.
