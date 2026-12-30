# Atlas · Ten requests for two open slots

[Back to my portfolio](https://github.com/rayanhaddad)

Atlas tests trading strategies on historical data and tracks new signals in simulation. One of its limits controls how many positions the simulated portfolio can hold. The challenge is making sure several processes respect the same limit at the same time.

## Where the race happens

Suppose one slot is left. Two workers can both read the same count before either records its request.

| Step | Worker A | Worker B |
| --- | --- | --- |
| 1 | Reads one available slot | |
| 2 | | Reads one available slot |
| 3 | Claims the slot | |
| 4 | | Acts on its earlier count and claims the same slot |

Both workers followed the rule locally. Together, they exceeded the limit.

## The fix

Atlas checks capacity and reserves a slot in one **atomic operation**. Once a worker reserves the last slot, the next worker sees that reservation before deciding whether to proceed.

```mermaid
flowchart TD
    A["Concurrent requests"] --> B["Check capacity and reserve atomically"]
    B --> C{"Slot reserved?"}
    C -->|Yes| D["Continue in simulation"]
    C -->|No| E["Decline request"]
```

## Stress test

In a December 2026 test, ten independent processes submitted requests simultaneously with capacity set to two. Atlas accepted **2** requests and declined **8**. The limit held.

That test checks one specific property of the software. Investment performance is a separate question. For that, Atlas compares backtests on held-out data with signals recorded as new data arrives, and stress-tests assumptions such as transaction costs.
