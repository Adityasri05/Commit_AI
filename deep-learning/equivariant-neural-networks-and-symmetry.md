# Equivariant Neural Networks and Symmetry

## Invariance versus equivariance

A function f is invariant to transformation g when f(g·x)=f(x). It is equivariant when transforming the input transforms the output predictably: f(g·x)=rho(g)f(x), where rho describes the output transformation. For image classification, rotation invariance may be useful. For object detection or pose estimation, rotating the image should rotate predicted coordinates, so equivariance is the more appropriate property.

## Why encode symmetry?

When a task has known symmetries, an architecture that respects them can share statistical strength across transformed examples. This may improve sample efficiency and reduce the need to learn the same relationship repeatedly. It does not guarantee better performance when the assumed symmetry is wrong.

## Examples

- Convolution is translation equivariant, subject to boundary and stride details.
- Group-equivariant CNNs extend convolution to groups such as rotations and reflections.
- E(3)-equivariant networks are useful for 3D geometry, where rotations and translations should not arbitrarily change physical predictions.

## Design checklist

1. Identify the transformation group relevant to the data.
2. Decide whether outputs should be invariant or equivariant.
3. Check boundary conditions, discretization and augmentation assumptions.
4. Test the property numerically by comparing f(g·x) with rho(g)f(x).
5. Compare against a standard architecture at similar compute and data budgets.

## Equivariance test sketch

    with torch.no_grad():
        lhs = model(transform_input(x))
        rhs = transform_output(model(x))
        error = (lhs - rhs).abs().mean()
    print('equivariance error:', error.item())

The transform functions must implement the same known geometric transformation on inputs and outputs. Pixel interpolation and boundaries can create approximation error.

## Pitfalls

- Not every dataset has the assumed symmetry; gravity, viewpoint or orientation may matter.
- Invariance can discard useful directional information.
- Rotations on a pixel grid require interpolation.
- Equivariance tests need numerical tolerances and boundary-aware comparisons.

## Further reading

- Cohen and Welling, Group Equivariant Convolutional Networks.
- Weiler and Cesa, General E(2)-Equivariant Steerable CNNs.
