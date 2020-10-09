# Tasking Framework

The Tasking Framework is a library to support reactive and concurrent programming in C++ for systems with static memory constraints. 

The main elements of the Tasking Framework are the three classes Channel, Task (together with its Inputs), and Scheduler.
The Channel class will be specialized to a data container to hold the published data. 
The Task class is specialized for the processing of data read out from the incoming channels.
The Scheduler class provides a thread pool to execute its associated tasks.
A task becomes activated when all its inputs become activated.
The inputs of a task establish the connection between tasks and incoming channels.
The activation of an input is correlated with the number of push calls on the connected channel.
The activation of a task will add the task to the queue of pending tasks and wake up a free executor in the scheduler, if a free one is available.

For the Channel class three specializations are available directly in the Tasking Framework, the classes Barrier, Event and PeriodScheduleTrigger.
The Barrier class can be used if the number of activations to signal is unknown at compile time.
The Event and PeriodScheduleTrigger classes provide timing functionalities in the Tasking Framework.  

More details how to use the Tasking Framework can be found in the following: 
- [Minimal program](./Minimal_Program.md)
- [Specialization of channels](./Specialization_of_Channels.md)
- [Specialization of tasks](./Spezialization_of_Tasks.md)
- [Activation of tasks](./Activation_of_Tasks.md)
- [Identification of tasks and channels](./Identifikation_of_Tasks_and_Channels.md)
- [Application of events](./Application_of_Events.md)
- [Usage of barriers](./Usage_of_Barriers.md)
- [Task groups](./Task_Groups.md)
- [Unit tests](./Unit_Tests.md)
