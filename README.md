# Workflow for using RiboNN tool for predicting translation efficiency

## Importing as a module to another workflow

### Add verification that you are using sufficient version of Snakemake at the top of your Snakefile

```python
from snakemake.utils import min_version
min_version("6.0")
```

### Import module of RiboNN workflow

```
module RiboNN_workflow:
    snakefile: github("katarinagresova/wf-RiboNN", path="workflow/Snakefile")
    config: config['RiboNN']
```

### Add RiboNN-related metadata to your config file

```yaml
MODELS_DIR: "models/" # folder where trained model weights will be download
DATA_DIR: "data/" # folder to look for input samples
RESULTS_DIR: "results/" # folder to save predictions
SAMPLES: ['sample1', 'sample2'] # input file will be constructed as DATA_DIR/{sample}.txt
BATCH_SIZE: 32
NUM_WORKERS: 2
TOP_K_MODELS: 5
```

### Import all rules from RiboNN workflow and prefix them with RiboNN_

```python
use rule * from RiboNN_workflow as RiboNN_*
```

### Define input in `all` rule

```python
rule all:
    input:
        RiboNN_all = RiboNN_all.input 
        #  expand(os.path.join(RESULTS_DIR, "{sample}_predictions.tsv"), sample=SAMPLES)
```

### Redefine input/output/params values for RiboNN rules

If the structure of input/output parameters is not suitable for you, you can redefine them:

```python
use rule get_predictions from RiboNN_workflow as RiboNN_get_predictions with:
    input:
        input_file=os.path.join(DATA_DIR, "{sample}.txt")
    output:
        os.path.join(RESULTS_DIR, "{sample}_predictions.tsv")
```

However, you still need to define RiboNN metadata in the config file, because module will look for them during import.