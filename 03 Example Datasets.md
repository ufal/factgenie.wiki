# Example Datasets
 Factgenie comes pre-packaged with several datasets demonstrating ways how to handle both basic and more advanced kinds of data.

Here is an overview:

| Dataset                                           | Description                                                                                                                                                                                                                            | Type           | Outputs | Annotations |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | ------- | ----------- |
| [quintd1](https://github.com/kasnerz/quintd/)     | A data-to-text generation dataset. We provide all the five subsets (`gsmarena`, `ice_hockey`, `openweather`, `owid`, `wikidata`) with custom visualizations and outputs annotated for semantic errors.                                 | custom classes | ✅       | ✅           |
| [logicnlg](https://github.com/wenhuchen/LogicNLG) | A table-to-text generation dataset (sample of 100 examples) loaded from [HuggingFace Datasets](https://huggingface.co/datasets/kasnerz/logicnlg).                                                                                      | HF dataset     | ✅       | ➖           |
| [xsum](https://github.com/EdinburghNLP/XSum)      | A text summarization dataset (sample of 100 examples) using the basic plain text loader. We also provide hallucination annotations from [this repository](https://github.com/google-research-datasets/xsum_hallucination_annotations). | plain text     | ✅       | ✅           |
| [easy-vqa](https://github.com/vzhou842/easy-VQA)  | A toy visual question answering dataset using the HTML loader. The dataset demonstrates how to prepare HTML files for displaying external images.                                                                                      | HTML           | ➖       | ➖           |

If you do not want to have the datasets in factgenie, you can remove them through the web interface (see [Data Management](../02-Data-Management) for more details).

You can also remove them manually: `cd factgenie && rm -r data/* outputs/* annotations/*`. 

