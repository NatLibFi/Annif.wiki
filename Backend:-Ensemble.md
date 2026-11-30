The `ensemble` backend implements a simple ensemble, i.e. a method for combining results from multiple backends. It has to be configured with source projects. Requests for subject suggestions will be re-routed to the source projects, then combined by calculating the mean of scores returned by each source backend for each concept.

It is easy to start using because it requires no algorithm-specific configuration apart from the `sources` setting.

> [!NOTE]
> Since Annif 1.5 the source projects can use a smaller subset vocabulary than the ensemble project they belong to. The ensemble project combines suggestions, aligned by URIs.

> [!TIP]
> Use the ensemble backend to improve results by combining complementary backends, such as Omikuji (associative) and MLLM (lexical).

See also the [Annif-tutorial exercise about ensemble project](https://github.com/NatLibFi/Annif-tutorial/blob/master/exercises/06_ensemble_project.md).

## Example configuration

```
[ensemble-en]
name=Ensemble English
language=en
backend=ensemble
sources=tfidf-en,mllm-en
limit=100
vocab=yso
```

The `sources` setting is a comma-separated list of projects whose results will be combined. Optional weights may be given like this:

    sources=tfidf-en:1,mllm-en:2

This setting would give twice as much weight on results from `mllm-en` compared to results from `tfidf-en`.

## Hyperparameter (weights) optimization
Instead of searching optimal weights manually it is possible to use `hyperopt` command for this.
In case of the (simple) backend, the hyperopt operation generates different combinations of the weights and computes evaluation metrics on a validation set.
The validation set should not include any of the documents in the training set. Here is an example on how to try 100 different hyperparameter combinations, running 4 jobs in parallel on multiple CPU cores:

    annif hyperopt ensemble-en --trials 100 --jobs 4 /path/to/validation-set/

## Usage

Load a vocabulary:

    annif load-vocab yso /path/to/Annif-corpora/vocab/yso-skos.ttl

Training is not possible. There is nothing to train in this simple ensemble.

Test the model with a single document:

    cat document.txt | annif suggest ensemble-en

Evaluate a directory full of files in fulltext [[document corpus|Document corpus formats]] format:

    annif eval ensemble-en /path/to/documents/

---
[[← SVC|Backend:-SVC]] | [[PAV →|Backend:-PAV]]
