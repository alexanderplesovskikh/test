---
dataset_info:
  features:
  - name: input
    dtype: large_string
  - name: output
    dtype: large_string
  - name: instruction
    dtype: large_string
  splits:
  - name: train
    num_bytes: 21115471
    num_examples: 11117
  download_size: 4276405
  dataset_size: 21115471
configs:
- config_name: default
  data_files:
  - split: train
    path: data/train-*
---
