## Release 0.3

### New features

- Auto-magic column creation
- Storing blob data through model/experiment

### Improvements

- Extend the stock import to more pytorch datasets
- Make experiment API to take activations
- `.keys()` should return relevant names
- Python API documentation
- Test suite / coverage / auto-release

### Stockroom Universe

- Move `make_torch_dataset` to universe
- Data redundancy checker (find data leaks from test / val to train easily)

### Bug fixes

- Column creation should happen in context manager since we implicitly create columns in `.model`