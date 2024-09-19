# Embedding-based Neural Network Training Visualizer --- VS Code Extension --- State of Development

Our visualizer aims at providing a convenient way that *requires minimum configuration and adaptation effort* to *visualize and monitor* PyTorch-based neural models outputs in the training process. Our VS Code extension may achieve that by integrating our visualization algorithms with quick access to training results when using VS Code for model development.

For example, we may want model developers working on like vision models or language models to easily (after quick configuration) have a new perspective of the training outputs other than accuracy and loss.

This page will track all the milestones we might need to achieve.

## Data Compatibility

+ [ ] Revise the old specification of training results to be visualized, i.e., the redundant data structure of in the old demo (as well as the backend data loading process), since we don't need more than ten files in each epoch  [issue](https://github.com/code-philia/time-travelling-visualizer/issues/38)
+ [ ] Covert training results of popular models (mainly from HuggingFace), ensure the visualization could be done and provide tutorials [issue](https://github.com/code-philia/time-travelling-visualizer/issues/39)

|  Status  | Model with link | Dataset with link |
| --- | --- | --- |
| &#9744; | [yolov5](https://github.com/ultralytics/yolov5/releases/download/v7.0/yolov5n.pt) | [MNIST](https://huggingface.co/datasets/ylecun/mnist) |
| &#9744; | [codebert-base](https://huggingface.co/microsoft/codebert-base) | [HumanEval](https://huggingface.co/datasets/openai/openai_humaneval) |
| &#9744; | [codet5-base](https://huggingface.co/Salesforce/codet5-base) | [HumanEval](https://huggingface.co/datasets/openai/openai_humaneval) |


## Visualization Flexibility

+ [ ] Allow filtering data samples (implemented in the web version, but requiring better user experience when transferred to the extension version) [issue](https://github.com/code-philia/time-travelling-visualizer/issues/40)
+ [ ] Allow setting multi-levels of a target data sample, i.e. `snippet->sentence->token`, with each level projected to a new *visualization space* displayed in a new *visualization panel* (should also be filtered, then we have 3 or more dimensions of data selection: epoch, filter, projection space, etc.) [issue](https://github.com/code-philia/time-travelling-visualizer/issues/41)
+ [ ] Allow setting pairs of data sample (like between code and comment) [issue](https://github.com/code-philia/time-travelling-visualizer/issues/42)

## UI Optimization

+ [ ] Re-design metadata view and labels on the canvas, displaying prettier style and multiple fields of the data sample [issue](https://github.com/code-philia/time-travelling-visualizer/issues/43)

## End-to-end Examples

+ [ ] Complete a demo of visualizing a training process of at least 700 epochs with animation, from one of our own trained models [issue](https://github.com/code-philia/time-travelling-visualizer/issues/44)
