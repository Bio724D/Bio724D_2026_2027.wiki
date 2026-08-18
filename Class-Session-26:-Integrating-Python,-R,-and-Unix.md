## Learning goals

* Idiomatic Python
* Explore the integration of Python, R, and Unix computing environments

## Reading

* [Refactoring long boolean expressions](https://www.pythonmorsels.com/refactoring-boolean-expressions/)


## Duke supported Virtual Machines

* Make sure your VM is powered on at https://vcm.duke.edu/

## Create a new conda environment

```
conda create -n science
conda activate science
```

## Install Python, R, and other tools via Conda

* NOTE: I recommend you do the install in this order -- I ran into some version conflicts otherwise.

```
# Python-based tools for building pipelines
conda install xonsh snakemake

# Python packages
conda install matplotlib click scikit-image  jupyterlab

# R-packages
conda install r-base r-tidyverse  r-quarto r-languageserver radian

```


## Install Jupyter,  extensions to your VM in VS Code 


## Working with Jupyter remotely via VS Code


## Install R (REditorSupport), Quarto, and Live Preview (MS) in VS Code

