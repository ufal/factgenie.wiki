

# Tutorials

Here we provide practical walkthroughs of using factgenie. For general documentation, please refer to other [guides](./Home) in this wiki.

Our **running example** will be the [the dataset from Shared Task in Evaluating Semantic Accuracy](https://github.com/ehudreiter/accuracySharedTask), which contains statistics from basketball games and model-generated basketball reports.


👉️ *We assume that you already managed to install and run factgenie. If not, first follow the instructions in [Setup](./02-Data-Management) and return here later.*

**List of tutorials**
| Title                                                                                | Description                                                                                   |
| ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| [🏀 Tutorial #1: Importing a custom dataset](#-tutorial-1-importing-a-custom-dataset) | Loading an existing dataset along with the correponding model outputs into the web interface. |
| [💬 Tutorial #2: Generating outputs](#-tutorial-2-generating-outputs)                 | Using a locally running LLM for generating custom outputs for the dataset.                    |


## 🏀 Tutorial #1: Importing a custom dataset

Importing your data into factgenie can be very simple. 

In our case, we will use one of the pre-defined loaders for importing the dataset. Specifically, we will use the loader for JSONL files.

For the model outputs, we need to create a plain text file containing our outputs, one output per line.

### Preprocessing data

First, let's download the files from our [example dataset](https://github.com/ehudreiter/accuracySharedTask):
```bash
# inputs and gold reports
wget "https://raw.githubusercontent.com/ehudreiter/accuracySharedTask/refs/heads/main/shared_task.jsonl"

# model-generated reports
wget "https://raw.githubusercontent.com/ehudreiter/accuracySharedTask/refs/heads/main/games.csv"
```

Now let's preprocess our data.

We will first gather lists of inputs and outputs:

```python
import pandas as pd
import json

inputs = []
outputs_models = []
outputs_gold = []

# load the model outputs
games_csv = pd.read_csv('games.csv')

# collect the inputs, model outputs and gold outputs
with open('shared_task.jsonl', 'r') as f:
    for line, game in zip(f, games_csv.iterrows()):
        j = json.loads(line)

        outputs_models.append(game[1]['GENERATED_TEXT'])
        outputs_gold.append(j['cleaned_text'])

        # remove any outputs from the input data
        for key in ['cleaned_text', 'detokenized_text', 'summary']:
            j.pop(key)

        inputs.append(j)
```

And save the lists into respective files: 
```python
# save the inputs into a JSONL file
with open('inputs.jsonl', 'w') as f:
    for i in inputs:
        f.write(json.dumps(i) + '\n')

# save the outputs into text files
with open('outputs_gold.txt', 'w') as f:
    for o in outputs_gold:
        f.write(o + '\n')

with open('outputs_model.txt', 'w') as f:
    for o in outputs_models:
        f.write(o + '\n')
```

### Adding a dataset

To add the dataset into factgenie, we navigate to `/manage#local` and click on the *Add dataset* button.

After we fill the upload form on the *Basic loaders* tab and click on Upload dataset, our dataset will be loaded.

<img src="img/tut00.png" width="50%" style="margin-bottom: 10px" alt="Adding a dataset" style="border: 1mm solid;">

We can now view the inputs in factgenie. The inputs are rendered using the [json2table](https://pypi.org/project/json2table/) package that does decently good job at visualizing the data. 

We will show how to improve the visualization later, but for now let's also add model outputs.

### Adding model outputs

To add the model outputs into factgenie, we navigate to `/manage#outputs` and click on the *Add model outputs* button.

We fill out the form twice, once for every set of outputs (gold and model):

<table>
  <tr>
<img src="img/tut01.png" width="50%" style="margin-bottom: 10px" alt="Adding model outputs" style="border: 1mm solid;">
<img src="img/tut02.png" width="50%" style="margin-bottom: 10px" alt="Adding model outputs" style="border: 1mm solid;">
  </tr>
</table>

After we upload the corresponding files, we can view them in factgenie alongside the inputs.

The result looks like this:

<img src="img/tut03.png" width="100%" style="margin-bottom: 10px" alt="After adding" style="border: 1mm solid;">


---
*Sidenote: Accidentally, our example dataset also contains expert-created token-level annotations. We can import them into factgenie if we convert them to the expected format. If you are curious how to do this, see the associated Jupyter notebook. But for the rest of the tutorial, we only focus on generating our custom annotations.*

---


## 💬 Tutorial #2: Generating outputs

In the previous example, we have shown how to import existing model outputs. But what if you do not have any outputs yet, or you want to generate new ones?

We will show how to generate outputs **directly in factgenie** for our example dataset. 

For a more general guide on this, see the section on [Generating Outputs](./05-Generating-Outputs).

### Setting up an LLM through Ollama
First, we need to decide how we will access the LLM generating the outputs. In this case, we decide to run the model **locally**. Specifically, we will run a [llama-3.1:70B](https://ollama.com/library/llama3.1:70b) model with 4-bit quantization through the open-source [Ollama](https://ollama.com) framework 🦙

*If you would rather wish to use a model through an external API, see the next tutorial where we use OpenAI API.*


We follow the installation instructions, which you can find [here](https://ollama.com/download/linux). For Linux, it involves either running an installation script, or – if we rather do install packages manually, perhaps because of missing administrator rights – downloading a tarball and unpacking it.

Our next steps are:
- running ollama: `ollama serve`,
- downloading the model: `ollama pull llama3.1:70b` (you only need to do that once),
- loading the model: `ollama run llama3.1:70b`.

*Note that the steps may have changed in the meantime: always refer to the up-to-date documentation of the framework.*

From now on, we assume that the model API is accessible at `http://localhost:11434/api/`.


### Starting a campaign
We will use the page *Generate with LLMs* and set up a new campaign there.
<img src="img/tut10.png" width="100%" style="margin-bottom: 10px" alt="Generation page" style="border: 1mm solid;">

After we choose the campaign id and click Next, we get to the main configuration screen.

Here are the options we configured in the web interface (for the sake of brevity shown in the form of the exported YAML config):
````yaml
type: ollama_gen
model: llama3.1:70b
prompt_template: |-
  Given the JSON-structured data about a basketball game:
  ```
  {data}
  ```
  Generate a one-paragraph basketball summary in natural language.

  Make sure that your report is firmly grounded in the provided data.
system_msg: You are an expert automatic data reporting system.
start_with: |-
  Sure, here is the summary:
  "
api_url: http://localhost:11434/api/
model_args:
  num_ctx: '16384'
  num_predict: '1024'
  seed: '42'
  temperature: '1.0'
  top_k: '50'
  top_p: '0.9'
extra_args:
  remove_suffix: '"'
````
A few comments regarding the configuration:
- Our prompt contains the placeholder `{data}`. Factgenie will replace this placeholder with the input data for each example.
- We use the parameter `start_with`. It allows us to slip a prefix that the model "started" its answer with. The model should now start generating the report straight away, without any rather unhelpful comments. It should also denote the end the report with another quote.
- The `extra_args` field are the arguments that are passed to the model class in factgenie. In this case, we use the fact that our model class can strip away a suffix specified in the `remove_suffix` and let it remove the closing quote that we guided the model towards.
- We pass the model several arguments which control the generation process. Note especially the `num_ctx` parameter which enlarges the size of the input context window . **The size is [set by default to 2048](https://github.com/ollama/ollama/blob/main/docs/faq.md#how-can-i-specify-the-context-window-size), which would truncate our input!**

### Running a campaign