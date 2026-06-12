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
    num_bytes: 20626240
    num_examples: 10856
  download_size: 4179700
  dataset_size: 20626240
configs:
- config_name: default
  data_files:
  - split: train
    path: data/train-*
---
