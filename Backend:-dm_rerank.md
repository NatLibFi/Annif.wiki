The `dm_rerank` is an ensemble style backend that uses a decision model service such as [Jev](https://docs.typesafe.ai/introduction) to re-score/re-rank the candidate subjects proposed by the source backends. It supports any decision model with a `/v1/systemone` API endpoint [implemented in recent versions of llama.cpp](https://huggingface.co/blog/ggml-org/decision-models-in-llamacpp)


## Example configuration

A minimal configuration that relies on default values:

```
[yso-dm-fi]
name = "YSO DM Rerank"
language = "fi"
backend = "dm_rerank"
sources = "yso-mllm-fi"
endpoint = "http://localhost:9931/v1/systemone"
model-strength = 0.3
input-rules = true
limit = 100
vocab = "yso"
```

### Backend-specific parameters


Parameter |  Description
-------- | --------------------------------------------------
WIP | WIP



## Usage

Load a vocabulary:

    annif load-vocab yso /path/to/Annif-corpora/vocab/yso-skos.ttl

Training is not necessary or possible. Test the model with a single document:

    cat document.txt | annif suggest yso-dm_rerank-en

Evaluate a directory full of files in fulltext [[document corpus|Document corpus formats]] format:

    annif eval yso-dm_rerank-en /path/to/documents/

---
[[← nn_ensemble|Backend:-nn_ensemble]] | [[HTTP →|Backend:-HTTP]]
