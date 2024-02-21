These APIs wrap those in [`rclpy.action`](https://github.com/ros2/rclpy/tree/rolling/rclpy/rclpy/action) to provide a simpler UX when dealing with ROS 2 actions.

Action clients and goal handles give way to _actionables_ and _action futures_. Actionables offer an interface to ROS 2 actions that resembles that of remote procedure calls.
These can be invoked either synchronously or asynchronously. When used asynchronously, actionables return action futures. Action futures extend on the notion of a future to
track actions' feedback, status, and result.

Both abstractions are well integrated with [ROS 2 aware scopes and processes](Process‐wide-APIs).

## Common use cases

**Note**: the following snippets make use of standard ROS 2 [`examples`](https://index.ros.org/r/examples/github-ros2-examples) and [`example_interfaces`](https://index.ros.org/p/example_interfaces). 

### Invoking an action synchronously

You can use actionables as you would use any other callable:

```python
import argparse

from example_interfaces.action import Fibonacci

from bdai_ros2_wrappers.action import Actionable
from bdai_ros2_wrappers.action import (
    ActionTimeout, ActionRejected, ActionCancelled, ActionAborted
)
import bdai_ros2_wrappers.process as ros_process

def cli() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser()
    parser.add_argument("order", type=int)
    return parser

@ros_process.main(cli())
def main(args: argparse.Namespace) -> None:
    compute_fibonacci_sequence = Actionable(Fibonacci, "fibonacci")
    if not compute_fibonacci_sequence.wait_for_server(timeout_sec=5.0):
        print(f"No {compute_fibonacci_sequence.action_name} action server found")
        return
    try:
        print(f"Computing Fibonacci sequence for order N = {args.order}...")
        result = compute_fibonacci_sequence(Fibonacci.Goal(order=args.order), timeout_sec=5.0)
        print("Sequence is", result.sequence)
    except ActionRejected:
        print("Computation rejected")
    except ActionTimeout:
        print("Computation timed out")
    except ActionAborted:
        print("Computation aborted")
    except ActionCancelled:
        print("Computation cancelled")

if __name__ == "__main__":
    main()
```

**Note**: you may use servers in the `examples_rclpy_minimal_action_server` package to test this.

All action outcomes other than nominal success are signaled using exceptions. Action feedback is ignored unless a callback is specified on call.
An optional timeout prevents pursuing (and blocking on) an action indefinitely.

### Invoking an action asynchronously

You can get a future to an ongoing action instead of blocking on it:

```python
import argparse

from example_interfaces.action import Fibonacci

from bdai_ros2_wrappers.action import Actionable
from bdai_ros2_wrappers.futures import wait_for_future
import bdai_ros2_wrappers.process as ros_process

def cli() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser()
    parser.add_argument("order", type=int)
    return parser

@ros_process.main(cli())
def main(args: argparse.Namespace) -> None:
    compute_fibonacci_sequence = Actionable(Fibonacci, "fibonacci")
    if not compute_fibonacci_sequence.wait_for_server(timeout_sec=5.0):
        print(f"No {compute_fibonacci_sequence.action_name} action server found")
        return
    print(f"Computing Fibonacci sequence for order N = {args.order}...")
    action = compute_fibonacci_sequence.asynchronously(
        Fibonacci.Goal(order=args.order), track_feedback=True
    )
    wait_for_future(action.acknowledgement, timeout_sec=5.0)
    if not action.acknowledged or not action.accepted:
        print("Computation rejected")
        return
    for feedback in action.feedback_stream(timeout_sec=5.0):
        print(f"Partial sequence is", feedback.sequence)
    wait_for_future(action.finalization, timeout_sec=5.0)
    if action.succeeded:
        print("Sequence is", action.result.sequence)
    elif action.aborted:
        print("Computation aborted")
    elif action.cancelled:
        print("Computation cancelled")
    else:
        print("Internal server error")

if __name__ == "__main__":
    main()
```

**Note**: you may use servers in the `examples_rclpy_minimal_action_server` package to test this.

Action status must be checked explicitly, and timely before attempting to access an action's result or feedback (which may not be there yet).
Action acknowledgement and finalization futures can help synchronization. Action feedback streaming simplifies (soft) real-time action monitoring.

## Reference

Read up `bdai_ros2_wrappers` API documentation for further reference on all the features that actionables and action futures offer.
