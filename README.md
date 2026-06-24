# CLANE: Continual Learning of Actions on Neuromorphic Hardware from Event Cameras

This repository accompanies the paper **"CLANE: Continual Learning of Actions on Neuromorphic Hardware from Event Cameras"** (ICANN 2026, Paper 860).

CLANE is an end-to-end spiking neural network with continual-learning capability for event-based human action recognition, deployed on Intel Loihi 2. It combines a spiking 2D CNN feature extractor with CLP-SNN as its on-chip learning head, extended to action clips via a Temporal Aggregation Layer and a fixed-point Normalization Layer (both novel Loihi 2 modules). On the THU-EACT-50 dataset it reaches competitive 10-shot incremental accuracy while delivering >100x energy reduction and 16x lower latency over a same-sized CNN+GRU pipeline on an edge GPU, validated through iso-algorithm cross-platform benchmarking.

## Status

Code release is in preparation. This repository currently serves as the project landing page; implementation, deployment scripts, and benchmarking code will be added here.

## Authors

Elvin Hajizada, Michael Neumeier, Edward Paxon Frady, Yulia Sandamirskaya, Axel von Arnim, Bing Li, Eyke Hüllermeier.

## Citation

If you use this work, please cite:

```bibtex
@inproceedings{hajizada2026clane,
  title     = {CLANE: Continual Learning of Actions on Neuromorphic Hardware from Event Cameras},
  author    = {Hajizada, Elvin and Neumeier, Michael and Frady, Edward Paxon and Sandamirskaya, Yulia and von Arnim, Axel and Li, Bing and H{\"u}llermeier, Eyke},
  booktitle = {International Conference on Artificial Neural Networks (ICANN)},
  year      = {2026}
}
```

## License

To be determined.
