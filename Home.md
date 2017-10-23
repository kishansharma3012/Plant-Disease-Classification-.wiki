# Plant-Disease-Classification

## Motivation

Crop diseases are a major threat to agricultural production and often ruin a good yield.Identification and proper treatment of the disease can be hindered by farmer’s in experience and  lack  of  knowledge.   The  task  of  plant  disease  detection  can  be  posed  as  a  standard computer vision problem and existing tools can be employed to solve this.  In this work,we propose four deep learning based classification models trained to assist farmers in this process.  These models can be put in a mobile-app or internet based service for farmers,leading  to  quicker  interventions  that  can  be  implemented  to  reduce  the  effects  of  crop diseases on food supply

## Introduction and Background

We performed classification task on the Plant Village Dataset to identify 26 diseases (or absence thereof).  Primarily, four widely popular architectures were considered due to their excellent performance in classification tasks.  Pre-trained weights along with apt modifications to the network were used to fit our problem.  With these changes,  we were able to obtain test accuracies of 98-99% and in some cases, as good as current state of the art [1].Most  cited  work  on  this  problem  was  performed  by Mohanty et al [1]which  is,  as our search reveals, the current state-of-the-art with 99.35% accuracy, and also the basis of inspiration for us to work on this task.  Other similar well known work is from Wang et al[2]where 98% accuracy was achieved while working with a custom web-scraped dataset.