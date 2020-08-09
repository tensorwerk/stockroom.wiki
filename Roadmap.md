# New Features
- Release management using Github Actions
- Test suite running and coverage using Github Actions (for all OS)
- Git Hooks for git integration
- Branching and merging
- Exporter
- MLflow integration
- Create columns automatically
- integrate cml.dev
- Make everything logs through experiment
	- Blob data
	- Activations from models
- Run() as a concept
	- Mark experiments under run id
	- auto fetching of system details
	- Autocommit
- `stock diff` through CLI
- Integration with Visdom/TFBoard



# Improvements
- Extend the stock import to all the pytorch datasets
- `.keys()` should return relevant names
- Use bulk importer from hangar for `stock import`
- Document versioning: Best candidate now is https://github.com/containous/structor
- Make variable-sized image store in `stock import` (currently it resize to the same size)
- API doc
- .stock folder with commit history instead of last commit - this helps us to have multiple stockcommit under one git commit


# Stockroom Universe
- Finding duplicates in the data
- Deploying model
- `make_torch_dataset`
- Automatically classify which all inputs are being wrongly classified (active learning)
- Lime and Shape for Model diff
- hyper parameter sweep
- Distribution shift difference between data diff
- Diffing the output of activation for a same set of input
- Keep a set of reference inputs and run the same ref inputs through two different versions of models and look at the output
- Same as 2, but look at the output of each layer's activation
- Tensor decompostion and tensorly
- On GPU data augmentation on dataset level
- Effectively partial clone the data on each shard on a multi node training