## Release 0.4

### New features

- Visdom/TFBoard integration
- PyTorch Lightning DataModule integration
- MLflow integration
- Catalyst integration
- Exporter that exports tensor data to real-world data sample
- Storing blob data through model/experiment
- `stock diff` command
- `stock import` to work with custom importers
- More pytorch datasets to be supported through `stock import`

### Improvements

- Test suite for all OS
- Python API documentation
- Use bulk importer from hangar for `stock import`
- `make_torch_dataset` to take transforms
- Make experiment API to take activations
- Extend `stock import` to all pytorch datasets
- Make variable-sized image store in `stock import`
- Document versioning
- Release management

### Stockroom Universe

- Data redundancy checker (find data leaks from test / val to train easily)
- Effective partial cloning for required data in each node for distributed training


***

## TBD

### New Features

- StockRoom UI
- Git Hooks for git integration
- Auto-magic column creation
- Branching and merging (stock history in head.stock file)
- integrate cml.dev


### Stockroom Universe

- Move `make_torch_dataset` to universe
- Activation / output analysis
- Model deployment
- Classify most wrongly predicted classes
- Lime and Shape and fromage for Model diff
- Hyperparameter sweep
- Distribution shift difference between data diff
- Tensor decomposition and tensorly
- On GPU data augmentation on dataset level
