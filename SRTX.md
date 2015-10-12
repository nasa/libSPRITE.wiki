There are several libraries included now, but the heart is the Simple RunTime eXecutive (SRTX).
Simple because:
- Limited to running on a single machine (can be multiprocessor/multicore). I.e, non-distributed.
- Provides a [[task scheduler|Scheduler]]. Tasks may be periodic or aperiodic.
- Provides [[deterministic publish/subscribe|PubSub]] mechanism.
- Provides the ability have multiple task schedules.

## Tasks
A developer may create tasks by creating a derived class from `SRTX::Task`. The basic task structure has three primary methods; `init`, `execute`, and `terminate`, along with a constructor and destructor. A `start` method and some `get/set` methods are also inherited from the base `SRTX::Task` class, but should not be overridden.

When the task's `start` method is called, the task's `init` method is executed. If the `init` method returns `false`, then the task will not be scheduled. The developer should return `false` if initialization fails, and the task is not valid. It may also make sense to return `false` from `init` if it is a "run once" task that has completed all of it's required actions in the `init` method and does not need to be periodically scheduled.

If the `init` method returns `true` and the tasks is periodic, then the task is registered with the schedule which will thenceforth schedule the task at the assigned rate until the task's `stop` method is called or the `execute` function returns `false`. If the execute method returns `false`, the task thread terminates and is no longer executed. It is appropriate to return `false` if the task is no longer runnable. A task be also be written to return `false` if it is a "run once" task that completes it's required activity in the `execute` function.

The `terminate` method of a task is called when the task's `stop` method is called.

Note that tasks may be stopped and restarted. A restart would rerun the `init` method and behave the same as a normal `start`.

### Task attributes.
The following attributes of a task can be set:

* Period
* Priority
* Schedule presence
* Stack size.

See the `SRTX::Task_properties` class for detailed definition.

#### Setting period.
The task period is set in number of nanoseconds (units::Nanoseconds). No periodic task may be set to run faster than the scheduler. Setting the task period to zero makes the task aperiodic.

Aperiodic tasks have their `execute` functions run continuously. The developer is responsible for having a blocking call in the `execute` method or, if it is a "run once" task, return `false` from the `execute` method. Failure to do so will result in a task that runs continuously.

#### Setting priority.
Tasks in SRTX are built upon the operating system's thread. Valid priorities lie between the range of `SRTX::MIN_PRIO` and `SRTX::MAX_PRIO`.

#### Schedule presence
Schedule presence is represented as a bitmask with the value `1 << n` when `n` represents of the schedule number. There are 32 possible schedules. The system is initialized to schedule zero. The default task property value is to place the task in all schedules and does not need to modified in most cases.

#### Stack size
A default stack size is set for tasks and does not typically need to be modified, but if your task has unusually high stack usage, it can be set to a higher value.