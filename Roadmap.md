# New Features
- Release management using Github Actions
- Test suite running and coverage using Github Actions (for all OS)
- Git Hooks for git integration
- Branching and merging
- Exporter
- MLflow integration
- Create columns automatically
- integrate cml.dev
- Effectively partial clone the data on each shard on a multi-node training
- Make everything logs through experiment
	- Blob data
	- Activations from models
- Run() as a concept
	- Mark experiments under run id
	- auto fetching of system details
	- Autocommit
- `stock diff` through CLI
- Integration with Wisdom/TFBoard



# Improvements
- Extend the stock import to all the pytorch datasets
- `.keys()` should return relevant names
- Use bulk importer from hangar for `stock import`
- Document versioning: Best candidate now is https://github.com/containous/structor
- Make variable-sized image store in `stock import` (currently it resize to the same size)
- API doc
- .stock folder with commit history instead of last commit - this helps us to have multiple stockcommit under one git commit

