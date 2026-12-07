# Herbrand Orchestrator

[Русская версия](Home-RU)

Herbrand Orchestrator is the **logical control-plane component of GO STORM**, a distributed stream-processing system. It is written in SWI-Prolog.

Users define the logical computation graph. Herbrand represents topology and supplies topology information to the control layer. Elixir/BEAM coordinates execution, and Go processes the data stream. Prolog stays outside the user-data path.

The current focus is topology representation and integration with GO STORM. Cluster placement, load balancing, and failure-driven reconfiguration are proposed in [ADR-004](ADR-004-GO-STORM-Cluster-Scheduling), not presented as implemented features.

Use the sidebar to explore the architecture, engineering decisions, research, experiments, roadmap, glossary, and history.
