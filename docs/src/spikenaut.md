# Spikenaut host and FPGA mapping

This inventory summarizes the mapping from
[Spikenaut-SNN#96](https://github.com/rmems/Spikenaut-SNN/issues/96) and its
[upstream integration audit](https://github.com/rmems/Spikenaut-SNN/blob/c82e37b0e7556da12d420a4e6923d0ee0f0e5c08/docs/temporal/temporal-focus.md).
The proposed Rust host path is offline analysis of ordered stimulus events.
The current FPGA UART path carries a selected input event as a lane and
consumption tick. The attention kernels below are Julia reference operations.

| Export | Host mapping | FPGA mapping |
| --- | --- | --- |
| `SpikeEvent` | Convert UART axon `a` to Julia neuron ID `a + 1`. Store time and signed amplitude as `Float32`. | Lane addressing exists. On the selected lane, any nonzero signed Q8.8 word triggers the same binary event. |
| `SpikeTrain` | Preserve input order and duplicates. Track silent ticks separately for frame replay. | Replay sends frames containing a selected lane event or silence. Use consumption ticks for alignment because a new frame can replace a pending event. |
| `TemporalBuffer` | Hold mutable event history. Use the same time unit for timestamps, window, and decay, and clear history at session boundaries. | Continuous attention would require bounded history and a policy for overflow. |
| `prune!` | Evict events older than the window at the scoring tick. Supply only events observed by that tick because age-based pruning can retain future events. | An attention history would need an explicit eviction rule. |
| `temporal_weight` | Reference exponential decay, `exp(-abs(dt)/τ)`, for finite `dt` and positive finite `τ`. | A lookup-table approximation would need a time range, scale, rounding rule, and error bound. |
| `spike_attention_discrete` | Multiply amplitudes for same-ID pairs, sum their contributions, and apply the readout. Each duplicate event contributes separately. | Routing selects a destination. The pair products, accumulation, and readout would require new logic. |
| `spike_attention_temporal` | Scale each same-ID pair by its temporal weight before readout. Exclude future context when evaluating a tick. | Would require time differences and decay arithmetic in addition to discrete attention. |
| `spike_attention_continuous` | Apply temporal attention only to pairs within the smaller buffer window. Prune both histories at the scoring tick to exclude old pairs. | Would require bounded event storage, overflow handling, and accumulator-width analysis. |
| `normalize_l1!` | Host diagnostic that divides by a positive sum. | No mapped operation in the shipped sensor min–max transform. |
| `normalize_max!` | Host diagnostic that divides by a positive maximum. | No mapped operation in the shipped sensor min–max transform. |

Both normalization functions leave empty vectors and vectors with nonpositive
denominators unchanged. The attention readout has one row per neuron and one column per
output. Agreement with the shipped FPGA's spike, membrane, and action responses
remains unmeasured. See the upstream audit for board-compatible frame constraints
and replay details.
