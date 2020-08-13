## Release 0.3

### New features

- Auto-magic column creation
- Storing blob data through model/experiment
- Exporter
- Visdom/TFBoard integration

### Improvements

- Extend `stock import` to more pytorch datasets
- Share-able write-enabled Stock object
- Use bulk importer from hangar for `stock import`
- Make experiment API to take activations
- `.keys()` should return relevant names
- Python API documentation
- Test suite / coverage / auto-release

### Stockroom Universe

- Move `make_torch_dataset` to universe
- Data redundancy checker (find data leaks from test / val to train easily)

### Bug fixes

- Column creation should happen in context manager since we implicitly create columns in `.model`


***

## Release 0.4

### New features

- `stock diff` command
- MLflow integration
- Catalyst integration

### Improvements

- Test suite for all OS
- Extend `stock import` to all pytorch datasets
- Make variable-sized image store in `stock import`
- Document versioning

### Stockroom Universe

- Effective partial cloning for required data in each node for distributed training


***

## TBD

### New Features

- Git Hooks for git integration
- Branching and merging (stock history in head.stock file)
- integrate cml.dev
- Run() as a concept
	- Mark experiments under run id
	- auto fetching of system details
	- Autocommit

### Stockroom Universe

- Activation / output analysis
- Model deployment
- Classify most wrongly predicted classes
- Lime and Shape and fromage for Model diff
- Hyper parameter sweep
- Distribution shift difference between data diff
- Tensor decompostion and tensorly
- On GPU data augmentation on dataset level
