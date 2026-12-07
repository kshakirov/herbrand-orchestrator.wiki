# Architecture

[Русская версия](Architecture-RU)

The Prolog component represents logical topology as node and directed-edge facts scoped by topology ID. The integration uses a framed TCP control protocol to create a topology and retrieve its edges. This channel is separate from user DATA routing.

Elixir/BEAM handles operational coordination and routing; Go executes stream-processing workloads. See [Engineering Decisions](Engineering-Decisions) for proposed extensions.

## Node registration and topology validation

Elixir/BEAM registers running nodes, maps logical node IDs to BEAM process IDs (PIDs), and uses that mapping for routing. Runtime registration is separate from declaring a logical node in Prolog.

Prolog checks the logical topology. The current validation code includes predicates for identifying sources and sinks, checking their uniqueness, and searching for a directed path. A single source or sink is an optional topology constraint, not a universal requirement. Checking that every node can reach a sink is a diagnostic, not a reason to reject a topology. These predicates are not described as an automatic validation gate.
