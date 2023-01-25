# General

The standard library has [deterministic profiling](https://docs.python.org/3/library/profile.html) available via the [cProfile](https://docs.python.org/3/library/profile.html#module-cProfile) and [profile](https://docs.python.org/3/library/profile.html#module-profile) packages. These can be formatted using the [pstats](https://docs.python.org/3/library/profile.html#module-pstats) module, whilst the former (`cProfile`) output can be visualised using [Snakeviz](https://jiffyclub.github.io/snakeviz/).

# Tensorflow 

The deep neural network framework [TensorFlow](https://www.tensorflow.org/) which utilises both CPU and GPU processors has its own profiling tools available which are useful to identify bottlenecks and improve performance.

+ [Profiling](https://www.tensorflow.org/tensorboard/tensorboard_profiling_keras)
+ [Improve Performance](https://www.tensorflow.org/guide/data_performance)
+ [Analyse Performance](https://www.tensorflow.org/guide/data_performance_analysis)

Because of the inter-play between CPU and GPU processing and the scheduling between the two one very simple improvement in execution time of code can be obtained by using [preprocessing](https://www.tensorflow.org/guide/keras/preprocessing_layers) so that the CPU prepares the next chunk of data for processing whilst the GPU is processing the current chunk. This shortens the length of a cycles and reduces the time either CPU or GPU are idle.


# Links

+ [Scalene: a high-performance, high-precision CPU, GPU, and memory profiler for Python with AI-powered optimization proposals](https://github.com/plasma-umass/scalene)
+ [SnakeViz](https://jiffyclub.github.io/snakeviz/)
+ [A profiling and performance analysis tool for TensorFlow](https://github.com/tensorflow/profiler)

