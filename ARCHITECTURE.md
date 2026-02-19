# Architecture: shrew-data

`shrew-data` manages data loading, preprocessing, and augmentation. It provides efficient, parallelized pipelines to feed data into the model, decoupling I/O speed from training speed.

## Core Concepts

- **Dataset Trait**: Abstract interface for accessing samples (`get`, `len`). Both map-style (indexable) and iterable datasets are supported.
- **DataLoader**: Orchestrates sampling (random/sequential), batching, and collating of data. Supports multi-threaded fetching via `async_loader`.
- **Transforms**: Composable operations to preprocess data (e.g., normalization, resizing, tensor conversion).
- **Built-in Datasets**: Implementations for common benchmarks like MNIST, ImageFolder, and CSV files.

## File Structure

| File | Description | Lines of Code |
| :--- | :--- | :--- |
| `mnist.rs` | Downloader and parser for the MNIST handwritten digit dataset. | 463 |
| `combinators.rs` | Functional combinators for datasets: `Map`, `Filter`, `Zip`, `Chain`, `Batch`, allowing pipeline construction. | 387 |
| `augment.rs` | Image augmentation primitives: `RandomCrop`, `RandomHorizontalFlip`, `Normalize`. | 354 |
| `async_loader.rs` | A multi-threaded background loader that prefetches batches to prevent GPU starvation. | 343 |
| `loader.rs` | The standard `DataLoader` logic for batch sampling and collation. | 283 |
| `image_folder.rs` | Standard dataset for directory-based image classification datasets (e.g., ImageNet structure). | 267 |
| `csv_dataset.rs` | Generic CSV file loader with configurable parsing and type conversion. | 229 |
| `transform.rs` | Defines the `Transform` trait for applying operations to input data. | 119 |
| `lib.rs` | Crate root. | 62 |
| `dataset.rs` | Fundamental `Dataset` and `IterableDataset` traits. | 42 |
