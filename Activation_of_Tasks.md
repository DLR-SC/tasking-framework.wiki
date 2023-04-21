# Activation of Tasks

Each task holds an array of inputs, which establish the connection to incoming messages and manage the activation state of a task. 
When a task becomes activated, it is queued as a pending task according to the scheduling policy and wakes up a free executor for the execution of pending tasks. If no executor is free, no signal is sent.
Each input has to be configured before the system starts, otherwise the task will never become activated. It is recommended to configure the inputs in the task constructor.

There are two calls to configure the inputs, one with a reference to a channel, one without. 
For the second configuration call the connection to a channel has to be established outside of the task specialization.

In the following example the task becomes activated whenever `push` is called on the connected channel:
```C++
inputs[0].configure(1);
```

When the task should activate with five push operations on the channel, e.g. for a multi-sampling in the task:
```C++
inputs[0].configure(5);
```

If a task has more than one input, then by default the task becomes activated when on *all* connected channels the configured number of push operations has been called.
E.g., in the following configuration the task will be activated when on `channel1` two pushes, on `channel2` five pushes, and on `channel3` one push have occurred.
```C++
inputs[0].configure(channel1, 2);
inputs[1].configure(channel2, 5);
inputs[2].configure(channel3, 1);
```

An input channel can also optionally be configured with the number of expected pushes as 0. Such an input is always activated.
In the following example the task gets activated whenever a push operation on `channel2` happens.
```C++
inputs[0].configure(channel1, 0);
inputs[1].configure(channel2, 1);
```

The configuration of an input has an additional flag `final`, which is by default false.
In the following example the task becomes activated when on `channel1` two pushes, on `channel2` five pushes, and on `channel3` one push happens, or whenever a push on `chanel3` is called.
```C++
inputs[0].configure(channel1, 2);
inputs[1].configure(channel2, 5);
inputs[2].configure(channel3, 1, true);
```

The `final` flag can be used to define time-outs.
E.g. to define a task which is started with two push operations on the channel or when the connected event is triggered.
```C++
inputs[0].configure(channel, 2);
inputs[1].configure(event, 0, true);
```

When a task will be executed, the application programmer can check the number of notifications at an input with two methods:
```C++
inputs[0].isActivated()
```
In the first form a true is delivered when on the connected channel enough push operations are called for the defined activation state.
For optional inputs this request will always be true.
In this case it is better to test the number of notifications on a channel, which is equal to the number of push operations 
```C++
inputs[0].getNotifications()
```

By default, the number of activations of an input cannot become greater than the specified configuration value.
If a task becomes activated, a push operation on channel will not be counted in the number of activations at the corresponding input, only in the number of missed activations. 
This number is copied into the number of activations when the task is reset after its execution. 
By this means, the input can become activated again immediately.
For the example of a time-out, this means that when the event is fired while the task is activated, the task will be reactivated immediately after the task finishes its processing and all its inputs are reset.
This behaviour is not expected for a time-out, so long as the input is not configured in the non-synchronized mode.
This configuration can be changed with the corresponding setter method.
A correct configuration of a time-out is the following (To prevent endless loops, `configure` will do it for you if optionally):
```C++
inputs[0].configure(channel, 2);
inputs[1].configure(event, 0, true);
inputs[1].setSynchron(false);
```
The number of activations can become greater than the specified configuration value in the non-synchronized mode.
But in non-synchronized mode, push operations will be lost when the reset operation of a task is processed.
In synchronized mode, push operations during the activation state of a task are counted when the reset operation of a task is processed and will not be lost.

The default condition can be replaced by a custom Booelan expression with the setter method `setActivateCondition`. The expression should be a function returning a Boolean and expecting as parameter a constant reference to the input array. A final and activated input will overrule a false return value of this custom function.