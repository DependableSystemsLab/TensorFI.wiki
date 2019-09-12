1. Faults can only be injected during testing, not training
2. We only support multi-threaded fault injections, not multi-process
3. We assue there's only one main graph per TensorFlow session
4. There's a race condition in logging the run count for multithreaded
injections due to TensorFlow's spawning of internal threads.