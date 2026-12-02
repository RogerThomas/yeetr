# Parameter Types

## Path

```python
from pathlib import Path


def main(path: Path, *, output: Path | None = None) -> None:
    ...
```

```bash
yeet app.py input.pdf --output out.txt
```

## Literal choices

```python
from typing import Literal


def main(*, format: Literal["json", "csv"] = "json") -> None:
    ...
```

```bash
yeet app.py --format csv
```

PEP 695 type aliases work anywhere their underlying type works, including
collection elements:

```python
from typing import Literal


type ModelCode = Literal["nl2", "ch4"]


def main(*, models: list[ModelCode] | None = None) -> None:
    ...
```

```bash
yeet app.py --models nl2 --models ch4
```

## Enum choices

```python
from enum import StrEnum


class Format(StrEnum):
    JSON = "json"
    CSV = "csv"


def main(*, format: Format = Format.JSON) -> None:
    ...
```

```bash
yeet app.py --format csv
```

Enums parse from their member values and the function receives the enum
member (`Format.CSV` in the example above). Choice values are shown in
help output and invalid values fail during argument parsing.

## Dates, times, UUIDs, and decimals

```python
import datetime
import decimal
import uuid


def main(
    day: datetime.date,
    *,
    started: datetime.datetime | None = None,
    at: datetime.time | None = None,
    token: uuid.UUID | None = None,
    amount: decimal.Decimal = decimal.Decimal("0"),
) -> None:
    ...
```

```bash
yeet app.py 2025-06-01 --started 2025-06-01T09:30:00 --at 09:30:00 \
  --token 8b0d1f52-9a45-4a7e-9c3b-2f6a1d2e3f40 --amount 19.99
```

`datetime.datetime`, `datetime.date`, and `datetime.time` parse ISO 8601
strings via `fromisoformat`. `uuid.UUID` and `decimal.Decimal` parse their
standard string forms. Invalid values fail during argument parsing with a
clear error.

## Tuples

```python
def main(point: tuple[int, float], *, values: tuple[int, ...] = ()) -> None:
    ...
```

```bash
yeet app.py 1 2.5 --values 3 4 5
```

Fixed-width tuples such as `tuple[int, float]` consume exactly one CLI value
per element and coerce each element according to its annotation. Variable
tuples such as `tuple[int, ...]` consume one or more values unless they have
a default, in which case zero values are allowed.

## Variadic positional args (`*args`)

`*args` maps to a trailing variadic positional CLI argument. The annotation
on `*args` is the **element type** (not `list[T]`):

```python
from pathlib import Path


def main(dst: Path, *sources: Path) -> None:
    ...
```

```bash
yeet app.py dst src1 src2 src3
```

By default `*args` accepts zero or more values (argparse `nargs="*"`). Use
`Arg(min=1)` to require at least one — `min` only has an effect here; it is
ignored on any other parameter:

```python
from typing import Annotated
from yeetr import Arg


def main(*sources: Annotated[Path, Arg(min=1, help="Source paths")]) -> None:
    ...
```

Keyword-only options remain `--flags` after `*args`. `**kwargs` is not
supported.

## Supported Primitives

`str`, `int`, `float`, `bool`, `pathlib.Path`, `datetime.datetime`,
`datetime.date`, `datetime.time`, `uuid.UUID`, `decimal.Decimal`,
`typing.Literal[...]`, `enum.Enum` subclasses, `T | None`, `list[T]`,
`tuple[T, U]`, and `tuple[T, ...]`. Anything else raises a clear
`YeetrError`; a [converter](#derived-types-converter) derives any other type.

## Derived types (`converter=`)

`converter=` derives the function-facing value from a CLI value, so yeetr can handle
domain types it doesn't build in. yeetr inspects the converter's single
(annotated) parameter, coerces the raw CLI string to *that* type with its
normal machinery, then calls the converter to produce the value passed to the
function:

```python
from pathlib import Path
from typing import Annotated
from yeetr import Opt


def read_bytes(path: Path) -> bytes:
    return path.read_bytes()


def main(*, pdf_bytes: Annotated[bytes, Opt(converter=read_bytes)]) -> None:
    ...
```

```bash
yeet app.py --pdf-bytes input.pdf
```

Here yeetr sees `read_bytes` takes a `Path`, coerces `"input.pdf"` to a
`Path`, and calls `read_bytes` with it. The outer annotation (`bytes`) is
only the function-facing type — yeetr never coerces to it; the converter is
trusted for the output.

The converter's input type drives everything user-facing: `--help` shows the
input type, and the [path validators](path-validators.md) compose —
`Opt(converter=read_bytes, exists=True)` validates the intermediate `Path`
before the converter runs. If the converter raises `ValueError` or `TypeError`,
the failure is reported as a normal argument error.

A converter always receives the single CLI value once and returns the whole
value, never one item at a time. This holds when the function-facing type
is a `list` or `tuple`. A converter that needs several items splits the value
itself:

```python
def to_ids(text: str) -> list[int]:
    return [int(part) for part in text.split(",")]


def main(*, ids: Annotated[list[int], Opt(converter=to_ids)]) -> None:
    ...
```

```bash
yeet app.py --ids=1,2,3
```

A default goes on the converter's parameter, as a CLI value. yeetr runs the
converter on it only when the option is omitted, and `--help` shows it as
written:

```python
def load_projects(folder: Path = Path("./projects")) -> list[Project]:
    ...


def main(*, projects: Annotated[list[Project], Opt(converter=load_projects)]) -> None:
    ...
```

| Default | Result when the option is omitted |
| --- | --- |
| On the converter's parameter | The converter runs on that default |
| `= None` on the function's parameter | The function gets `None`; the converter does not run |
| Any other default on the function's parameter | `YeetrError` |
| Both of the first two | `YeetrError` |

The converter must be a callable taking exactly one type-annotated parameter;
anything else raises `YeetrError` at parser-build time. `converter=` is not
supported on variadic `*args`, and `bool`, `list`, and `tuple` converter input
types are rejected.

## Next steps

[Parameter Metadata](parameter-metadata.md) covers attaching help text,
aliases, and env var fallback to any of these types. [Path Validators](path-validators.md)
covers `exists`/`file_okay`/`dir_okay`/`readable`/`writable` checks, which
also apply to `Path`-typed lists, tuples, and `*args` shown above.
