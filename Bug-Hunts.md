Both bugs below shipped in `src/afml` until the December 2026 audit. Every test passed and every
notebook ran, yet each one quietly changed a number a lesson relied on. That is what bugs in
financial ML usually look like: no error, just a slightly wrong answer that flatters you.

Each hunt gives you the buggy code as it was, a test that fails because of the bug, and a hint
ladder. Fix the copy here, never `src/afml`.

```bash
uv run pytest exercises/bug_hunts -q          # both fail until you fix them
uv run pytest exercises/bug_hunts -q -k pbo   # one at a time
```

Stuck? Ask Claude to `/check-my-work` on a hunt: it gives the next hint, not the answer.

| Hunt | Chapter | Symptom | Read first |
|---|---|---|---|
| [`pbo_bug.py`](https://github.com/neeland/adv_fin_ml/blob/29b2db3e6514362b0782b998e0b2e6ce15d4ee1e/exercises/bug_hunts/pbo_bug.py) | 11 · Backtest overfitting | On pure noise, PBO should be about 0.5. With 2 strategies it says 1.0. | AFML §11.6, Bailey et al. (2017) §2 |
| [`embargo_bug.py`](https://github.com/neeland/adv_fin_ml/blob/29b2db3e6514362b0782b998e0b2e6ce15d4ee1e/exercises/bug_hunts/embargo_bug.py) | 7 · Purged CV | With 50-bar labels, a 1% embargo removes nothing at all. | AFML §7.4.2, Snippet 7.2 and 7.3 |

## How the bugs were found

Not by reading the code. By asking each function a question whose answer is known:

- **A null test**: feed PBO noise, where every strategy is equally (un)skilled. The true answer
  is 0.5, whatever the number of strategies.
- **A geometry test**: count the bars between the end of a test fold and the next training
  label. With 20-bar labels and a 3% embargo on 1,000 bars it must be 20 + 30 = 50.

Write the test that knows the answer first; then trust the code.

## Hint ladder (read one at a time)

<details><summary>PBO, hint 1</summary>

Look at how the winner's out-of-sample *rank* is turned into a number between 0 and 1. With
N strategies, what values can it take? Is 0.5 one of them when N = 2?

</details>
<details><summary>PBO, hint 2</summary>

Bailey et al. define the relative rank as ω = rank / (N + 1), with ranks 1..N. Why N + 1 and
not N? Work out the values for N = 2.

</details>
<details><summary>Embargo, hint 1</summary>

Draw the timeline: test fold, then the labels that overlap it (purged), then the embargo.
Where does the code start counting the embargo?

</details>
<details><summary>Embargo, hint 2</summary>

The purge already removes the labels just after the fold whose start falls inside the test
span. The embargo should start where the purge ends: after the last bar the test labels touch.

</details>

## The code

Each file is the version that shipped, with the bug still in it.

<details><summary><code>pbo_bug.py</code></summary>

```python
"""Bug hunt 1: probability of backtest overfitting (AFML 11.6) as it shipped until Dec 2026.

The test in ``test_bug_hunts.py`` feeds it pure noise. Fix ``pbo`` here so the test passes.
"""

from __future__ import annotations

from itertools import combinations

import numpy as np
import pandas as pd


def pbo(trials: pd.DataFrame, n_blocks: int = 10) -> float:
    """Share of CSCV splits in which the in-sample winner ranks at or below the median out of
    sample. One column of returns per strategy tried."""
    blocks = np.array_split(trials.to_numpy(dtype=float), n_blocks)
    n = np.array([len(b) for b in blocks])[:, None]
    s1 = np.array([b.sum(axis=0) for b in blocks])
    s2 = np.array([(b**2).sum(axis=0) for b in blocks])

    def block_sharpe(idx):
        m = n[idx].sum()
        mean = s1[idx].sum(axis=0) / m
        sd = np.sqrt(np.maximum(s2[idx].sum(axis=0) / m - mean**2, 1e-300))
        return mean / sd

    bad, splits = 0, list(combinations(range(n_blocks), n_blocks // 2))
    for ins in splits:
        outs = [i for i in range(n_blocks) if i not in ins]
        best = np.argmax(block_sharpe(list(ins)))
        oos = block_sharpe(outs)
        # 🐞 somewhere on the next line
        bad += (oos < oos[best]).mean() + (np.sum(oos == oos[best]) - 1) / 2 / len(oos) <= 0.5
    return bad / len(splits)
```

</details>

<details><summary><code>embargo_bug.py</code></summary>

```python
"""Bug hunt 2: purged k-fold with an embargo (AFML 7.4) as it shipped until Dec 2026.

Fix ``split`` here so the test in ``test_bug_hunts.py`` passes.
"""

from __future__ import annotations

import numpy as np
import pandas as pd


def split(t1: pd.Series, n_splits: int = 5, embargo_pct: float = 0.0):
    """Yield (train, test) positions. ``t1``: label end time, indexed by label start time."""
    n = len(t1)
    t0, t1v = t1.index.to_numpy(), t1.to_numpy()
    idx = np.arange(n)
    embargo = int(n * embargo_pct)
    for test in np.array_split(idx, n_splits):
        lo, hi = t0[test[0]], t1v[test].max()
        purged = (t0 <= hi) & (t1v >= lo)
        emb = np.zeros(n, dtype=bool)
        emb[test[-1] + 1:min(test[-1] + 1 + embargo, n)] = True  # 🐞 where does this start?
        yield idx[~purged & ~emb], test
```

</details>

<details><summary><code>test_bug_hunts.py</code></summary>

```python
"""Each test asks a question whose answer is known. Both fail until you fix the bug."""

import numpy as np
import pandas as pd
import pytest
from embargo_bug import split
from pbo_bug import pbo


@pytest.mark.parametrize("n_strategies", [2, 10])
def test_pbo_is_one_half_on_noise(n_strategies):
    rng = np.random.default_rng(0)
    runs = [pbo(pd.DataFrame(rng.normal(size=(240, n_strategies))), n_blocks=6)
            for _ in range(300)]
    assert np.mean(runs) == pytest.approx(0.5, abs=0.05), "noise has no skill to overfit"


@pytest.mark.parametrize("embargo_pct, gap", [(0.0, 20), (0.01, 30), (0.03, 50)])
def test_embargo_starts_where_the_purge_ends(embargo_pct, gap):
    n, horizon = 1_000, 20
    t1 = pd.Series(np.minimum(np.arange(n) + horizon, n - 1), index=np.arange(n))
    train, test = next(s for i, s in enumerate(split(t1, 5, embargo_pct)) if i == 1)
    first_after = train[train > test[-1]][0]
    # bars between the last test bar and the first training label after it
    assert first_after - test[-1] - 1 == gap
```

</details>

Finished both? The [audit report](https://github.com/neeland/adv_fin_ml/wiki/Audit-Report-December-2026) explains each bug and what it changed.

---

Source: [`exercises/bug_hunts`](https://github.com/neeland/adv_fin_ml/tree/29b2db3e6514362b0782b998e0b2e6ce15d4ee1e/exercises/bug_hunts)
