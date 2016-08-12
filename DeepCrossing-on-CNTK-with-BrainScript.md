**Table of Contents**

- [Introduction](#introduction)
- [Embedding: Simple Embedding for Dimensionality Reduction](#embedding-simple-embedding-for-dimensionality-reduction)
- [Stacking: Combining Inputs into a Single Vector](#stacking-combining-inputs-into-a-single-vector)
- [Residual Units: Applying Deep Learning](#residual-units-applying-deep-learning)

# Introduction

Deep Crossing is a model introduced by Shan et. al. [1] as a solution to the problem of prediction given heterogeneous inputs without manual feature generation. The method has been used with a variety of raw (i.e., minimal processing, no combining/crossing features into more complex representations) dense, sparse, and text features to produce a model that provides superior performance to a state of the art model which used manual tuning.

Deep Crossing can be conceptually thought of as two separate models combined into one. To motivate this, consider the problem that Deep Crossing seeks to solve: training in the presence of heterogeneous (especially textual) inputs. Due to the success of deep learning on a variety of vision/speech tasks using raw inputs, Deep Crossing seeks to use as raw of features as possible. However whereas images and speech tend to have (relatively) low dimensionality (e.g., a 32x32x3 image has a dimension of 3,072) when compared to text inputs which can have vocabularies hundreds of thousands to even millions of words. Applying a deep learning scheme to this size of inputs is undesirable for many reasons, not limited to storage and performance constraints. Thus if we seek to apply these new techniques to text ([which we do in the last section](#residual-units-applying-deep-learning)), we must first reduce our input dimensionality to be roughly the same dimensionality as images/speech (i.e., ~1,000).

One technique used to reduce the dimensionality of the input is, instead of considering a bag of words approach where each vector index corresponds to a word in the vocabulary, to instead consider a character n-gram approach where each vector index instead corresponds to a sequence of n characters. While the vocabulary size in the word case can be in the hundreds of thousands, the dimensionality of a 3-gram (i.e., 3 character sequences in English) is ~50,000. This is already a significant reduction, and has previously been used to train models based on text inputs [2].

While using 3-grams as input provides a significant (order of magnitude) reduction in dimensionality, in order to use the deep networks above, another large (~2 order of magnitude) reduction in dimensionality is required. In order to achieve this, Deep Crossing employs an ["embedding" layer](#embedding-simple-embedding-for-dimensionality-reduction), the sole purpose of which is to achieve this reduction. For this version of deep crossing, we recommend merely using a low (~128) dimensionality embedding matrix which is learned holistically, along with the rest of the model.

Once all of the high-dimensionality inputs have been embedded in this lower dimensional space, we [combine them into a single input](#stacking-combining-inputs-into-a-single-vector), and then [apply the aforementioned deep learning techniques to this lower dimensional data](#residual-units-applying-deep-learning), resulting in a model that provides state of the art performance.

# Embedding: Simple Embedding for Dimensionality Reduction

Here we talk about the embedding step.
 
# Stacking: Combining Inputs into a Single Vector

Here we talk about the stacking step.

# Residual Units: Applying Deep Learning

Here's where we talk about Residual Units.




- [1] [Ying Shan, T. Ryan Hoens, Jian Jiao, Haijing Wang, Dong Yu, and JC Mao, “Deep Crossing: Web-Scale Modeling without Manually Crafted Combinatorial Features”, KDD 2016.](http://www.kdd.org/kdd2016/papers/files/adf0975-shanA.pdf)
- [2] [Po-Sen Huang, Xiaodong He, Jianfeng Gao, Li Deng, Alex Acero, Larry Heck, "Learning Deep Structured Semantic Models for Web Search using Clickthrough Data", ACM International Conference on Information and Knowledge Management (CIKM), October 1, 2013](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/DSSM_cikm13_talk_v4.pdf)