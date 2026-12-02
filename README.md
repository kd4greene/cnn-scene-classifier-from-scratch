# Scene Recognition with CNNs from Scratch: BatchNorm, Global Average Pooling & VGG

Classifying photos into **6 scene types** (buildings, forest, glacier, mountain, sea, street) from the Intel Image Classification dataset, with convolutional networks built and trained from scratch on 1,124 training images.

## Experiments
| Architecture change | Validation accuracy |
|---|---|
| Baseline CNN (Conv 32 → 64, Dense 64) | 61.9% |
| **Tuned baseline** (hyperparameters) | **79.2%** |
| + Batch normalization after each conv | 50.4% |
| + Global average pooling, BN, lower LR | 77.0% |
| + ReduceLROnPlateau | 70.5% |
| VGG-16-style deep network | 69.4% |

**Takeaway:** **deeper and fancier wasn't better.** With about 1K training images, the tuned simple CNN beat the VGG-style network, and batch norm only helped once paired with a lower learning rate. That data limit is exactly why [transfer learning](https://github.com/kd4greene/mobilenetv2-transfer-learning) pushes this same task above 92%.

**Skills:** CNN design · batch normalization · global average pooling · LR callbacks · reading learning curves

<sub>Built for Advanced Machine Learning & AI (DX703), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026.</sub>
