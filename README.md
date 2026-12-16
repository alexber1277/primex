# PrimeX

PrimeX is an experimental neural architecture built from primitive blocks that are trained with a genetic algorithm.

The base architecture is kept secret for now. This document describes the capabilities and scale of the models.

## Capabilities

- **Genetic algorithm training.** A population of block clones is mutated and selected by error. Mutation is configured separately for each block.
- **Result preservation.** Turning mutation off does not reset the trained network: it stays at the best result found.
- **3D curve prediction.** The network predicts the next point of a curve. Curves are defined by formulas, several curves can be trained at once, and the main curve can branch.
- **Video stream.** Multi-layer training on a camera stream.
- **Text tokenization.** In development.

## Model parameters

Model size is measured by the number of trainable parameters.

Examples:

| Task | Parameters |
|---|---|
| Prediction of a single 3D curve | 240 |
| Video stream (stream) | 804 |

For example, describing one 3D curve takes about 240 parameters.

## Screenshots

### 3D curve

Left: model structure. Right: the curve, where the blue line is the source, the red line is the network prediction, and the yellow points are the anchor points.

**Curve length: 1000 points** (the `Size: 1000` field at the bottom right). The curve is defined and predicted over all 1000 points.

![3D curve](images/3d-curve.png)

### Stream

Model structure for the camera stream and the camera view on the right.

![Stream](images/stream.png)

## Status

Early prototype (v0.0.1). The interface and API are subject to change.
