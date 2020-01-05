# Introduction

This page describes a proposed release plan for the 0.2 release. In order to define milestones and tasks for the release, we first define the project objectives we hope to accomplish for the release.

The goals of the 0.2 release are:

1. To define a clear direction for the library design with respect to core interfaces
2. A good UX and a sticky adoption path for new users
3. Practical usability for real-world problems and research

Deliberately out of scope for the release are:

- Stable API - we expect further refinement, and potentially fundamental design changes with more research and usage occurs. 
- Production-ready Usage - some issues may remain post-release, so long as they are not sufficiently large as to interview with goals 2 & 3 above

# Milestones

There are four major areas with outstanding tasks:

1. Library support for typed tensors

2. Library support for optimizers

3. Improve resource management and GPU support, address any scalability issues

4. Stabilize and Converge Typed / Untyped APIs

5. Examples, documentation, and other onboarding materials

## Approach: Iterate Until Documentation-Worthy

One of the challenges in defining a release path is that implementation goals will require research and usage to define, so it doesn't make sense to define a detailed feature/implementation list up-front. At the same time, we need to be able to define when a milestone is at a completed-enough stage to be marked as release ready. How do we define completion in this context?

For each milestone we take an iterative approach where we research/implement/refine. The definition of done is when this iteration has converged sufficiently that the team implements several reference examples and tests using the feature as well as tutorials to onboard new users.

Thus tasks pertaining to milestone #4, "Examples, documentation, and other onboarding materials", are considered definition of done proof points for milestones 1, 2, & 3.

## Milestone 1: Library support for typed tensors

- Library modules supporting typed tensors implemented
- Test suite with coverage of library modules implemented
- Multiple examples available in `examples/` using typed tensors with `README.md` descriptions
- Introductory tutorials on use of typed tensors walking through several examples
- Haddock docs for library API

[Pull Requests](https://github.com/hasktorch/hasktorch/issues?utf8=%E2%9C%93&q=+label%3A%220.2+typed+dimensions%22+)

## Milestone 2: Library support for optimizers

- Research different language representations of optimization and converge on interface
- Library modules supporting optimizer functionality implemented
- Standard algorithms implemented: SGD, SGD-momentum, Adam, AdamW, RMSProp
- Test suite with coverage of library modules implemented
- Multiple examples using the optimizer library interface in `examples/` with `README.md` descriptions
- Introductory tutorials using the optimizer interface
- Haddock docs for library API

[Pull Requests](https://github.com/hasktorch/hasktorch/issues?utf8=%E2%9C%93&q=label%3A%220.2+optimizers%22+)

## Milestone 3: Improve resource management and GPU support, address any scalability issues

- Multiple test implementations using medium-scale image and NLP applications 
- Test for failure modes of resource allocation / deallocation on GPUs
- Address major issues identified in the course of above test implementations
- Represent cuda devices in type representation of tensors
- Implement, to the extent possible, graceful failures and recovery for gpu operations
- Implement GPU-supporting versions of select examples
- Write introductory tutorial on GPU usage

[Pull Requests](https://github.com/hasktorch/hasktorch/issues?utf8=%E2%9C%93&q=+label%3A%220.2+scaling+%26+gpu%22+)

## Milestone 4: Stabilize and Converge Typed / Untyped APIs

- Stabilie signatures of high level APIs
- Converge discrepancies between type and untyped APIs

## Milestone 5: Examples, documentation, and other onboarding materials

- Extend examples suite to include canonical neural network examples - MNIST, CIFAR, NLP applications
- Write introductory materials and API documents for milestones 1-3

[Pull Requests](https://github.com/hasktorch/hasktorch/issues?utf8=%E2%9C%93&q=+label%3A%220.2+examples+%26+docs%22+)

## Milestone 6: Module or Pattern for data loading

- Implement or provide a solution for an analogue to pytorch's dataloader / dataset patterns