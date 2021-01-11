# Design
*DeepVisualInsight visualizes the training process of a classification neural network. We make this tool a plugin of tensorboard thus more user-friendly to other research. So this implementation mainly contains two parts: DeepVisualInsight backend and a tensorboard plugin frontend.*
## Tensorboard Plugin
## DeepVisualInsight Visualization
1. visualize training and testing samples in 2D space
> - Projection function
2. visualize boundary of a classification network
> - Definition of "boundary"
> - Projection function
> - Inverse function
3. animation of the training process
> - "Stable" Dimension Reduction, temporal preservence
4. pinpoint a training sample and get detailed information such as label and raw image.
5. propose new informative samples to revise the decision boundary
6. research can manually label the similarity between specific training samples 
