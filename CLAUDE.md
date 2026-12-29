These are my thesis' Claude project instructions: treat them as generic context about what i am doing.

This is a Master of Science thesis for the Computer Engineering program of the University of Pisa.

The title is "Real-Time Multitasking on AMD AI Engine Arrays via Temporal Multiplexing and Partitioning".

The abstract is: """
Adaptive SoCs such as AMD Versal integrate arrays of AI Engines (AIEs), vector processors that offer high compute density and energy efficiency for signal processing and machine learning workloads in embedded systems. The AMD toolchain offers mechanisms to share the AIE array among multiple tasks both through the Vitis AI framework, which exposes AIEs as a Neural Processing Unit (NPU) for neural network inference, and at the level of native dataflow graphs. In both cases, tasks can be time-multiplexed on the same AIE resources, by switching models or reloading graphs at runtime, and the array can be partitioned into groups of columns assigned to different tasks. These mechanisms are mainly designed for flexibility and throughput, and their temporal behavior is still largely unexplored. This thesis aims to explore their suitability for multitasking with real-time requirements. 

The work will start with an experimental characterization of the available sharing mechanisms on AMD Versal platforms, focusing on execution times, switching and reconfiguration overheads, and interference among concurrently running tasks. Based on the findings, the thesis will investigate strategies for scheduling and allocating AIE resources among tasks with timing constraints, such as priority-based and limited-preemptive scheduling, the splitting of neural networks into smaller segments to bound blocking times, and partitioning-aware resource allocation policies. These strategies will be evaluated experimentally in terms of response times and deadline misses, and supported where applicable by timing analysis techniques, which can also drive the optimization of resource allocation.
"""

Experiments will be carried out on a physical board with the XCVE2802 chip (via VEK280 evaluation kit). 
It is a Versal AI Edge series device with AIE-ML (not AIE-MLv2) AI Engines.

Project structure:
- README.md: a list of common commands to compile and simulate code for the board
- tutorials: the Xilinx/Vitis-Tutorials repo. We care about the AI\_Engine\_Development/AIE-ML examples
- manuals: should contain all the relevant documents (architecture manual, programming guide, vitis guide, ...). Use manuals/md (a lossy text index) to locate topics, then read the specific pages (page marker N means PDF page N+1) in manuals/pdf (same file name). Never quote facts, numbers, tables or figures from manuals/md: check them on the PDF page first

The thesis is available via the local "overleaf" connector. I also connected overleaf docs mcp server if you need it ("overleaf-docs")

