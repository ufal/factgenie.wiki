# Data Management

## 📔 Terminology
Before you start using factgenie, you need to have a **dataset** and the corresponding **generated outputs**. You will need to load each of these separately into factgenie.

We assume that you already have these from your previous experiments.

Let us first dive into these concepts!

### 📊 Dataset

A **dataset** is one of the basic concepts in factgenie. It contains the input data, it can visualize them, and it can load the corresponding outputs. 

For now, lets focus on the input data.

Each dataset contains one or more **splits**. For example, a dataset can have `train`, `dev` and `test` splits as it is common in a machine learning setup. Note that in factgenie, the splits can be named arbitrarily: they will only serve us for a more fine-grained data division.

Each split contains 1 to N **examples**. The examples are our "input data": the data that were presented to the model to generate the output. More importantly, it is something that will help the annotators to assess the factual accuracy of the output. 

How can the examples look like? Generally, the examples can be **anything that can be displayed in the web interface**, form plain text to images to charts. However, if you are not familiar with Python and want to use one of the pre-defined data loaders, you will need to do away with one of the several basic data formats.

Note that you **can use factgenie to visualize the dataset** itself, i.e., without having any outputs (but not vice versa).

### 📄 Generated outputs
The **generated outputs** are plain text strings corresponding to input examples.

Each output was generated with a specific **setup**, for example a LLM with a particular prompt and a set of hyperparameters.



## ▶️ Adding datasets
There are two ways how to integrate your data into factgenie:
- **basic:** using pre-defined data loaders
- **advanced:** using custom data loaders

The pre-defined data loaders support a limited set of data visualizations for common formats such as `.txt`, `.jsonl`, `.csv` or `.html`. If you decide to using the pre-defined loaders, adding a dataset is as simple as uploading the data file through the web interface.

For adding a custom data loaders, you will need to write a Python class implementing the data loader yourself. The advantage is the customizability of the data loading and rendering methods.

### Basic

For using a pre-defined data loader, navigate to `/datasets` and select **Add dataset**. You can select from the following formats:

| Format | Input                                                                           | Notes                                                                                                                    |
| ------ | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Text   | Plain text file containing one input example per row.                           | If the text contains newlines, make sure to escape them as `\\n`.                                                        |
| JSONL  | [JSON Lines](https://jsonlines.org) file  containing one input example per row. | Each object will be visualized using the [json2table](https://pypi.org/project/json2table/) package.                     |
| CSV    | CSV file with headers containing one input example per row.                     | Each example will be displayed as a set of key-value pairs where keys are column headings and values are the row values. |
| HTML   |                                                                                 |                                                                                                                          |

You will need to upload each split in a separate file.

### Advanced
You can also write your custom data loader. For that, you will need to:

1. Create a new file `<your-module>.py` in [factgenie/loaders](factgenie/loaders).
2. Add a class to `<your-module>.py` that subclasses the `Dataset` class from [factgenie/loaders/dataset.py](factgenie/loaders/dataset.py).
3. Implement the `load_data()` and `render()` methods.
4. Optionally override any other methods of the `Dataset` class.
5. Add your dataset to `datasets.yml`.


You can get inspired by the example datasets in [factgenie/loaders](factgenie/loaders).


