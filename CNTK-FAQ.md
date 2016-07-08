At this page we present the answers to some of the most common questions we get about CNTK and related Subjects.

#### What is the CNTK from Microsoft?
CNTK, the Computational Network Toolkit, is a highly flexible tool for deep learning. Arbitrary computation graphs are easy to create from a high-level description language and most training parameters are easily configurable. Popular network types are fully supported with state of the art parallel training performance and full suite of training algorithms are built into the toolkit. You can easily experiment with a wide range of architectures and training recipes with no long compilation cycles involved.

#### Training deep learning models can be time intensive, can CNTK help with this?
For mission critical AI research, we believe efficiency and performance are important criteria. CNTK was designed for peak performance for not only CPUs but also single-GPU, multi-GPU, and multi-machine-multi-GPU scenarios. Additionally, Microsoft’s 1-bit compression technique or Block momentum technique dramatically reduced communication costs -- enabling highly scalable parallel training on a large number of GPUs spanning multiple machines.

#### Is CNTK flexible enough for my own network?
In addition to a wide variety of built-in computation nodes, CNTK provides a plug-in architecture allowing users to define their own computation nodes. So if your workload requires special customization, CNTK makes that easy to do. Readers are also fully customizable allowing support for arbitrary input formats.

#### What are the key training algorithms supported by CNTK?
Today CNTK supports the following algorithms:
* Feed Forward
* CNN
* RNN
* LSTM
* Sequence-to-Sequence.

#### What about Reinforcement Learning with CNTK?
September 2016, we plan to release CNTK as a library with the Reinforcement Learning pipelines enabled.

#### CNTK config language (NDL) is great, but I want more freedom in creating my network, creating new nodes, or streaming in my unique data format.  Will CNTK support lower level programming, (via Python or other languages)?
September 2016 we plan to release the new CNTK APIs supporting both Python, C++, and .Net (C#) bindings, so you will be able to configure your networks, create new nodes, as well as programmatically feed the data from your own Python, C++, and .Net programs.

#### Is CNTK only optimized for Speech Recognition Training?
No. CNTK is used in production for the Speech Recognition as well as Image and Text training.
