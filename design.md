# Design
*DeepVisualInsight visualizes the training process of a classification neural network. We make this tool a plugin of tensorboard thus more user-friendly to other research. So this implementation mainly contains two parts: DeepVisualInsight backend and a tensorboard plugin frontend.*
## Tensorboard Plugin
1. visualize given dataset in 2D space: single frame or animation
> - require 2D data([dataset_size, 2]) from backend
> - single frame related code: data.ts -> projectUmap() (to be refactored)
> - animation related code: data.ts -> projectTSNE() (to be refactored)

2. visualize the boundary
> - require grid([dataset_size, 2]) and color([dataset_size, 3]) information from backend
> - add data information: data.ts -> projectUmap() & projectTSNE(), update dataset information: data.ts -> stepCallback() (inside projectUmap() & projectTSNE)

3. highlight mislabeled data
> - require mislabel information([dataset_size]) from the backend
> - in the search bar, typing "mislabel_true" or "mislabel_false": utils.ts -> getSearchPredicate()

4. display evaluation information
> - TBD

5. highlight the original image of the selected point
> - original code already supported

6. load tensordata, metadata, sprite data to frontend
> - already supported. Will write guide on how to do it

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
