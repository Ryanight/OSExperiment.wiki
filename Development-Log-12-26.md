Welcome to the OSExperiment wiki!
# PCR 任务的改进
使用事件队列作为主体运行框架，运用 `Ready，Running，Finished` 三个队列进行任务的分配，而调度算法都是基于这三个队列进行任务分配。