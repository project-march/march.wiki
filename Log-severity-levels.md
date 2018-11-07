We use the same severity levels described in the [roscpp guidelines](http://wiki.ros.org/roscpp/Overview/Logging)

## DEBUG
Information that you never need to see if the system is working properly.
- Received a message on topic X from caller Y.
- Sent 20 bytes on socket 9.
- Time spent processing a certain function.

## INFO
Small amounts of information that may be useful to a user, even if the system is working correctly.
- Node initialized.
- Started advertising on topic X with message type Y.
- A state in the statemachine has changed.

## WARN
Information that the user may find alarming, and may affect the output of the application, but is part of the expected working of the system.
- Could not load configuration file from \<path\>. Using defaults.
- Desired torque exceeds maximum torque, maximum torque is applied instead.
- Joint angle soft-limit is reached.

## ERROR
Something serious (but recoverable) has gone wrong.
- Haven't received an update on topic X for 10 seconds. Stopping robot until X continues broadcasting.
- Received unexpected NaN value in transform X. Skipping...
- Incoming message is of a different type than expected.


## FATAL
Something unrecoverable has happened. Examples:
- Motors have caught fire!
- Joint angle hard-limit is reached.
- Battery is at 3%, shutting down...