# Architecture

[Русская версия](Architecture-RU)

The Prolog component represents logical topology as node and directed-edge facts scoped by topology ID. The integration uses a framed TCP control protocol to create a topology and retrieve its edges. This channel is separate from user DATA routing.

Elixir/BEAM handles operational coordination and routing; Go executes stream-processing workloads. See [Engineering Decisions](Engineering-Decisions) for proposed extensions.
