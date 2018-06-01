# MathHub Configuration

The MathHub configuration is driven by three files.

  - `config.mcf`: configuring [formats](/help/surface-formats), their
    [[build targets|build-targets]],
    [[librarie|libraries]], and build profiles.
  - `catalog.mcf`: linking the [[build targets|build-targets]]
    to the Scala classes implementing them in the [MMT
    system](http://uniformal.github.io).
  - `def-build.mbt`: a Scala script that is executed by the MMT system
    to run the MathHub MMT process and server.

We will describe them in detail below

### 1\. `config.mcf`: configuring MathHub Libraries

[formats](/help/surface-formats), their [build
targets](/help/build-targets.html), [[librarie|libraries]],
and build profiles.

### 2\. `catalog.mcf`: linking build targets

[[build targets|build-targets]] to the Scala classes
implementing them in the [MMT system](http://uniformal.github.io).

### `def-build.mbt`: bootstrapping the MMT server

a Scala script that is executed by the MMT system to run the MathHub MMT
process and server.
