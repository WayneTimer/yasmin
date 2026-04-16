# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

YASMIN (Yet Another State MachINe) is a ROS 2 library for implementing robot behaviors using Finite State Machines (FSM). It supports both Python and C++ and is structured as a multi-package ROS 2 workspace.

## Build and Test Commands

```shell
# Build all packages (from ~/ros2_ws root)
colcon build

# Build specific package
colcon build --packages-select yasmin

# Run tests (supported for yasmin, yasmin_ros, yasmin_factory, yasmin_pcl)
colcon test --packages-select yasmin yasmin_ros yasmin_factory yasmin_pcl
colcon test-result --verbose

# Run a single Python test file
cd ~/ros2_ws && colcon test --packages-select yasmin --pytest-args "-k test_blackboard"

# Docker build/run shortcuts
make docker_build
make docker_run
```

## Code Formatting

- **Python**: Black with `--line-length 90`. Run: `black . --line-length 90`
- **C++**: clang-format version 18 (uses project default style). Run: `clang-format -i <file>`

## Package Architecture

The repository is a ROS 2 workspace with these packages (all version 5.0.0, GPL-3.0):

### `yasmin` — Core Library
The foundation with **no ROS dependencies**. Implements the FSM primitives in C++17 and exposes them to Python via **pybind11 bindings**.

- `include/yasmin/` — C++ headers: `state.hpp`, `state_machine.hpp`, `blackboard.hpp`, `concurrence.hpp`, `cb_state.hpp`, `logs.hpp`
- `src/yasmin/` — C++ implementations + pybind11 binding files (`*_pybind11.cpp`)
- `yasmin/yasmin/` — Python package; `__init__.py` wraps the pybind11 `.so` modules and provides `YASMIN_LOG_*` helpers
- `test/` — Parallel Python (`pytest`) and C++ (`gtest`) tests for each core class

**Key classes**: `State`, `StateMachine` (inherits `State`), `Blackboard`, `Concurrence`, `CbState`

### `yasmin_ros` — ROS 2 Integration
Adds ROS 2-aware states on top of `yasmin`. All states use a shared **`YasminNode`** singleton.

- `ActionState` — Wraps ROS 2 action clients
- `ServiceState` — Wraps ROS 2 service clients
- `MonitorState` — Subscribes to topics and drives transitions on received messages
- `PublisherState` — Publishes a message and transitions
- `GetParametersState` — Reads ROS 2 parameters onto the blackboard
- `TfBufferState` — Creates a tf2 buffer/listener shared via blackboard
- `RosSerializePyState` / `RosDeserializePyState` — Serialize/deserialize ROS messages for cross-language state data sharing
- `basic_outcomes.py` — Constants: `SUCCEED`, `ABORT`, `FAIL`, `CANCEL`, `TIMEOUT`, `RETRY`
- Call `set_ros_loggers()` to route YASMIN logs through `rclpy`

### `yasmin_msgs` — ROS 2 Message Definitions
Defines `State.msg`, `StateMachine.msg`, and `Transition.msg` used by the viewer.

### `yasmin_viewer` — Web Viewer
`YasminViewerPub` publishes FSM state at a configurable rate over ROS 2 topics so the web viewer can display real-time execution. Instantiate with `YasminViewerPub(sm, "FSM_NAME")`.

### `yasmin_editor` — GUI Editor
Qt5-based graphical editor for visually constructing FSMs. Saves/loads XML files compatible with `yasmin_factory`. Depends on `yasmin_plugins_manager` for plugin discovery. Launch with `ros2 run yasmin_editor yasmin_editor`.

### `yasmin_factory` — XML State Machine Loader
`YasminFactory` parses XML files to instantiate `StateMachine`, `Concurrence`, and `State` objects at runtime — including both Python (`type="py"`) and C++ (`type="cpp"`) states.

**XML format**:
```xml
<StateMachine name="Demo" outcomes="done" start_state="Foo">
  <Param name="my_param" default_type="int" default_value="3"/>
  <Key name="shared_data" type="in/out" description="..."/>
  <State name="Foo" type="py" module="my_pkg.foo_state" class="FooState">
    <ParamRemap old="state_param" new="my_param"/>
    <Transition from="outcome1" to="Bar"/>
    <Transition from="outcome2" to="done"/>
  </State>
  <State name="Bar" type="cpp" class="my_pkg/BarState">
    <Transition from="outcome3" to="Foo"/>
  </State>
  <FinalOutcome name="done" description="Terminal outcome"/>
</StateMachine>
```

### `yasmin_plugins_manager` — Plugin Discovery
`PluginManager` scans installed ROS 2 packages for `plugins.xml` files (via `pluginlib`) and builds a cache of available states (both C++ and Python). Used by the editor and factory.

### `yasmin_cli` — Command-Line Interface
```shell
ros2 run yasmin_cli yasmin <verb> [args]
# Verbs: list, info, run, validate, edit, test, print, viewer
```

### `yasmin_pcl` — Point Cloud Library States
C++ states for PCL operations (filtering, segmentation, I/O) usable in FSMs.

### `yasmin_demos` — Examples
Demo Python and C++ nodes in `yasmin_demos/`, XML state machine definitions in `state_machines/`.

## Core Concepts

**States** implement `execute(blackboard: Blackboard) -> str`, returning one of the declared outcome strings. Cancel support is via `cancel_state()` / `is_canceled()`.

**Blackboard** is a shared dict-like store (`blackboard["key"] = value`). States annotate keys with `add_input_key("key", "description")` / `add_output_key("key", "description")` and add a description via `set_description("...")`.

**StateMachine** is itself a `State`, enabling hierarchical nesting. States are added with:
```python
sm.add_state("NAME", state_instance, transitions={"outcome": "NEXT_STATE_OR_OUTCOME"})
```

**Concurrence** runs multiple states in parallel. An `outcome_map` maps combinations of child outcomes to an overall outcome; a `default_outcome` fires when no map entry matches.

**Logging** — always use `yasmin.YASMIN_LOG_INFO/WARN/ERROR/DEBUG()` rather than `print` or `logging.*`. In ROS 2 contexts call `set_ros_loggers()` early in `main()`.
