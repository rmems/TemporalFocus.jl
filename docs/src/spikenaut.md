# Spikenaut host and FPGA mapping

This inventory summarizes the mapping from
[Spikenaut-SNN#96](https://github.com/rmems/Spikenaut-SNN/issues/96) and its
[upstream integration audit](https://github.com/rmems/Spikenaut-SNN/blob/c82e37b0e7556da12d420a4e6923d0ee0f0e5c08/docs/temporal/temporal-focus.md).
The proposed Rust host path is offline analysis of ordered stimulus events.
A UART stimulus frame carries a sync byte and 16 signed Q8.8 lane words.
The FPGA consumes the pending input on a local step tick. Record that tick
separately for replay alignment. It is absent from the frame, and a newer
frame can replace a pending event before consumption. The attention kernels
below are Julia reference operations.

| Export | Host mapping | FPGA mapping |
| --- | --- | --- |
| `SpikeEvent` | Convert UART axon `a` to Julia neuron ID `a + 1`. Store time and signed amplitude as `Float32`. | Lane addressing exists. On the selected lane, any nonzero signed Q8.8 word triggers the same binary event. |
| `SpikeTrain` | Preserve input order and duplicates. Track silent ticks separately for frame replay. | Board-compatible replay selects at most one lane among 0-4 per frame and keeps lanes 5-15 zero. An all-zero frame represents silence. |
| `TemporalBuffer` | Hold mutable event history. Use the same time unit for timestamps, window, and decay, and clear history at session boundaries. | Continuous attention would require bounded history and a policy for overflow. |
| `prune!` | Keep events with age (scoring time minus event time) at most the buffer window. Supply only events observed by that tick because this test can retain future events. | An attention history would need an explicit eviction rule. |
| `temporal_weight` | Reference exponential decay, `exp(-abs(dt)/τ)`, where `dt` must be finite and `τ` positive and finite after conversion to `Float32`. | A lookup-table approximation would need a time range, scale, rounding rule, and error bound. |
| `spike_attention_discrete` | Multiply amplitudes for same-ID pairs, sum their contributions, and apply the readout. Each duplicate event contributes separately. | Routing selects a destination. The pair products, accumulation, and readout would require new logic. |
| `spike_attention_temporal` | Scale each same-ID pair by its temporal weight before readout. Exclude future context when evaluating a tick. | Would require time differences and decay arithmetic in addition to discrete attention. |
| `spike_attention_continuous` | Match same-ID pairs whose absolute time difference is at most the smaller window. Even old pairs can match. Call `prune!` on each buffer at the scoring tick to enforce its own age limit. | Would require bounded event storage, overflow handling, and accumulator-width analysis. |
| `normalize_l1!` | Host diagnostic that divides by a positive sum. | No mapped operation in the shipped sensor min–max transform. |
| `normalize_max!` | Host diagnostic that divides by a positive maximum. | No mapped operation in the shipped sensor min–max transform. |

Both normalization functions leave empty vectors unchanged and reject
nonfinite weights. `normalize_l1!` also rejects a nonfinite sum, including
overflow to negative infinity from finite inputs. A finite nonpositive sum
or maximum leaves the corresponding vector unchanged.

The attention readout has one row per neuron and one column per output.
Source IDs must index those rows. Event times, amplitudes and readout entries
must be finite. The temporal kernels also reject matching pairs whose time
difference overflows `Float32`.
Agreement with the shipped FPGA's spike, membrane, and action responses
remains unmeasured. See the upstream audit for board-compatible frame constraints
and replay details.
