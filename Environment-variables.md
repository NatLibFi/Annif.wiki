The following table summarizes environment variables that can be used to configure Annif and some of its supporting features:

| Variable | Default | Description |
| --- | --- | --- |
| `ANNIF_PROJECTS` | `projects.{cfg,toml,d}` | Path to the projects configuration file or directory (override with `--projects` CLI option) |
| `ANNIF_DATADIR` | `data` | Directory for storing vocabularies, models, and other data files |
| `ANNIF_PROJECTS_INIT` | `.*` (match all) | Regex pattern to filter which projects are initialized at startup |
| `ANNIF_MAX_FORM_MEMORY_SIZE` | 20_000_000 (20 MB) | Maximum size for form data (limits the suggest method of the REST API) |
| `ANNIF_MAX_CONTENT_LENGTH` | 20_000_000 (20 MB) | Maximum size for request bodies (limits all methods of the REST API) |
| `HF_HOME` | `~/.cache/huggingface` | Hugging Face cache directory location|

## Annif-specific variables

### `ANNIF_PROJECTS`

Specifies the path to the projects configuration file or directory. Annif uses this to discover and load project definitions.

- **Accepts:** Path to a `.cfg` or `.toml` file, or a directory containing such files.
- **Example:** `ANNIF_PROJECTS=my-projects/my-projects.cfg`

See [[Project configuration]] for details on project configuration files.

### `ANNIF_DATADIR`

Specifies the directory where Annif stores its data files, including loaded vocabularies and trained models.

- **Accepts:** Absolute or relative path
- **Example:** `ANNIF_DATADIR=/home/user/my-data`

### `ANNIF_PROJECTS_INIT`

A regular expression pattern used to filter which projects are initialized: only projects whose IDs match this pattern will be initialized at startup. This can be useful in deployments with multiple instances where you want to control which projects are loaded in each instance.

- **Accepts:** A valid Python regex pattern
- **Example:** `ANNIF_PROJECTS_INIT=.*-fi` (initialize only Finnish projects)

### `ANNIF_MAX_FORM_MEMORY_SIZE`

This variable is passed to Flask as its [`MAX_FORM_MEMORY_SIZE`](https://flask.palletsprojects.com/en/stable/config/#MAX_FORM_MEMORY_SIZE) setting.

- **Accepts:** Integer value in bytes
- **Example:** `ANNIF_MAX_FORM_MEMORY_SIZE=50000000`

### `ANNIF_MAX_CONTENT_LENGTH`

This variable is passed to Flask as its [`MAX_CONTENT_LENGTH`](https://flask.palletsprojects.com/en/stable/config/#MAX_CONTENT_LENGTH) setting.

- **Accepts:** Integer value in bytes
- **Example:** `ANNIF_MAX_CONTENT_LENGTH=100000000`

## Related environment variables

### `HF_HOME`

Used [by the hugginface_hub](https://huggingface.co/docs/huggingface_hub/en/package_reference/environment_variables#hfhome) library via `annif download` CLI command to specify a cache directory for downloaded models.

See [[Hugging Face Hub integration]] for more details.

---

[[← Getting started|Getting-started]] | [[System requirements →|System-requirements]]
