# Data Management

## 📔 Terminology
For using factgenie, you need to have two things: a **dataset** you will be working with and the corresponding **generated outputs**.

Let us first dive into these concepts!

### 📊 Dataset

A **dataset** is represented by a Python class. The class can load the examples (from the local filesystem or from another location), visualize them, and manage the corresponding generated outputs. 

Each dataset contains one or more **splits**. For example, a dataset can have `train`, `dev` and `test` splits, as it is common in a machine learning setup. The splits can be named arbitrarily – they only serve for a more fine-grained data division.

Each split contains 1 to N **examples**. The examples are our "input data": the data that were presented to the model to generate the output. It is also something that will help the annotators to assess the factual accuracy of the output. 

Generally, the examples can be anything that can be displayed in the web interface, from plain text to images, tables, or charts. However, advanced rendering may require writing custom code.

If you are not that familiar with Python and want to use one of the pre-defined data loaders, you need to choose from the several basic data formats we provide the loaders for.

### 📄 Generated outputs
**Generated outputs** are plain text strings corresponding to input examples.

Each output was generated with a specific **setup**, for example with a LLM with a particular prompt and a set of hyperparameters.

Later we will learn how to annotate the outputs, i.e. assign categories to specific text spans.

### 🥽 Overview

Here is a brief overview of the concepts as displayed on the Browse page in the web interface:

<img src="img/browse_legend.png" width="100%" style="margin-bottom: 10px" alt="Main screen" />


## 🗂️ Adding datasets
There are two ways how to add your data to factgenie:
- **basic:** using pre-defined data loaders
- **advanced:** using custom data loaders

The pre-defined data loaders support a limited set of data visualizations for common formats such as `.txt`, `.jsonl`, `.csv` or `.html`. If you decide to using the pre-defined loaders, adding a dataset is as simple as uploading the data file through the web interface.

For adding a custom data loaders, you will need to write a Python class implementing the data loader yourself. The advantage is the customizability of the data loading and rendering methods.

### 🖋️ Basic

For using a pre-defined data loader, navigate to the page `/datasets` and select **Add dataset**. You can select from the following formats:

| Format | Input                                                                                       | Notes                                                                                                                                                                                                                                                        |
| ------ | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Text   | Plain text file containing one input example per row.                                       | Each row will be displayed as a separate example. If the text contains newlines, make sure to escape them with `\n`.                                                                                                                                         |
| JSONL  | [JSONL](https://jsonlines.org) (JSON Lines) file  containing one input example per row.     | Each JSON object will be visualized using the [json2table](https://pypi.org/project/json2table/) package.                                                                                                                                                    |
| CSV    | CSV file with headers containing one input example per row.                                 | Each row will be displayed as a set of key-value pairs where the values are the row values and the keys are corresponding column headings.                                                                                                                   |
| HTML   | ZIP archive with a set of HTML documents in the root directory (and optionally external files). | Each of the HTML documents will be displayed as a separate example. The files will be sorted by name (number-aware sorting). You can include external files by using relative paths, e.g. for images in the `./img` subdirectory use `<img src="img/xyz.png"/>`. **Use only HTML snippets with simple syntax. Any code can potentially interfere with your factgenie instance.**|

Note that you will need to upload each split in a separate file.

### 🖌️ Advanced
You can also write your custom data loader. The advantage of writing a custom data loader is that you can load data in arbitrary formats and customize the data visualization to your need.

> [!WARNING]
> Make sure that you can access the factgenie folder, e.g. by installing factgenie as an editable Python package (see [Setup](./Setup)).

To write a data loader, you need to:

1. Create a new file `<your-module>.py` in [factgenie/datasets](../blob/main/factgenie/datasets).
2. Add a class to `<your-module>.py`. The class needs to be a subclass of the `Dataset` class from [factgenie/datasets/dataset.py](../blob/main/factgenie/datasets/dataset.py).
3. Implement the `load_examples()` and `render()` methods:
 - The `load_examples()` method receives two arguments: `split: str` and `data_path: str`. 
   - By default, the `data_path` will be the `factgenie/data/<dataset_id>`. You can ignore this argument if you are loading your dataset e.g. from Huggingface Datasets.
   - The method needs to return a list of examples for the given split.
 - The `render()` method will receive a specific example and needs to return a string containing a HTML representation of the example (in case source should not be displayed, it should return `None`).
4. Optionally override other methods of the `Dataset` class.
5. Add your dataset to `factgenie/data/datasets.yml` (see below).

To make your job easier, we provide a set of example data loaders in [factgenie/datasets](../blob/main/factgenie/datasets): see the section [Example Datasets](#-example-datasets) below.

> [!TIP]
> Add your custom JS libraries and CSS stylesheets needed for data visualization in `templates/crowdsourcing/custom.html`.*

## 🗒️ Adding model outputs

There are three ways of adding model outputs to factgenie:

- uploading existing outputs through the web interface,
- uploading existing outputs manually,
- generating new outputs with factgenie.

### 🕸️ Web upload
For adding the model outputs through the web interface, prepare a plain text file with one output per line: 

```
... output for example 1 ...
... output for example 2 ...
.
.
.

... output for example N ...
```
If the text contains newlines, escape them with `\n`.

In factgenie, navigate to `/model_outputs` and select **Upload outputs**. In the modal window, select the corresponding dataset and split, and input a unique identifier for the outputs.

Note that the total number of lines need to correspond with the total number of examples in the split.

### 🧤 Manually
You can add the model outputs also manually by adding them to the `factgenie/data/outputs/`. Typically, the outputs are saved in the subdirectory named by the setup used for generating them.

In the selected directory, create one or more JSONL files. Each line of a JSONL file needs to contain an object with the following structure:
```json
{
    "dataset": <dataset_id>, 
    "split": <split>, 
    "setup_id": <setup_id>, 
    "example_idx": <example_idx>, 
    "output": <model_output>,
    // optional
    "metadata": {
      <key1> : <value1>
      ...
      <keyN> : <valueN>
    }
}
```
where `example_idx` is 0-indexed and links the output to a specific example in the dataset.


### ✍️ By generating
If you do not have model outputs yet, you can also generate them directly in factgenie.

For more details, see the guide on [Generating Outputs](./Generating-Outputs).


## 👨‍🔧 Managing datasets and model outputs
Factgenie provides a user-friendly web interface for managing both the datasets and model outputs on the `/manage` page.

You can manage here existing:
- Datasets,
- Model outputs,
- Annotations.

You can also add new datasets and model outputs in the last tab (Add resources).

### 🎈 Example Datasets
On the Example Dataset tab in the *Add dataset* dialogue, you can download pre-selected datasets, model outputs, and annotations demonstrating ways how to handle both basic and more advanced kinds of data.

*💡 You are welcome to add more resources here! Please see the [Contributing](./Contributing) guidelines for more details.*

Here is an overview of the example datasets as of 04/10/2024:

| Dataset                                            | Description                                                                                                                                                                                            | Type           | Outputs | Annotations |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------- | ------- | ----------- |
| [quintd1](https://github.com/kasnerz/quintd/)      | A data-to-text generation dataset. We provide all the five subsets (`gsmarena`, `ice_hockey`, `openweather`, `owid`, `wikidata`) with custom visualizations and outputs annotated for semantic errors. | custom classes | ✅       | ✅           |
| [logicnlg](https://github.com/wenhuchen/LogicNLG)  | A table-to-text generation dataset (sample of 100 examples) loaded from [HuggingFace Datasets](https://huggingface.co/datasets/kasnerz/logicnlg).                                                      | HF dataset     | ✅       | ➖           |
| [xsum-debug](https://github.com/EdinburghNLP/XSum) | A sample of 5 examples from a text summarization dataset. Useful for debugging.                                                                                                                        | plain text     | ✅       | ➖           |
| [easy-vqa](https://github.com/vzhou842/easy-VQA)   | A toy visual question answering dataset (sample of 100 examples) using the HTML loader. The dataset demonstrates how to prepare HTML files for displaying external images.                             | HTML           | ➖       | ➖           |




### 📝 Data configuration file
The information about local datasets is stored in [factgenie/data/datasets.yml](../blob/main/factgenie/data/datasets.yml).

You can also manage the datasets manually by editing this file. Note that you need to restart the factgenie server after the edit.

See [factgenie/data/datasets_TEMPLATE.yml](../blob/main/factgenie/data/datasets_TEMPLATE.yml) for the example structure of this file.