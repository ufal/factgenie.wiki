

# Practical walkthroughs

Here we provide a set of practical walkthroughs of using factgenie on example use-cases. For general documentation, please refer to other [guides](./Home) in this wiki.

Our **running example** will be the [the dataset from Shared Task in Evaluating Semantic Accuracy](https://github.com/ehudreiter/accuracySharedTask). 

The dataset contains statistics from basketball games and model-generated basketball reports.


👉️ *We assume that you already managed to install and run factgenie. If not, first follow the instructions in [Setup](./02-Data-Management) and return here later.*


## 🏀 Use-case #1: Importing a custom dataset

Importing your data into factgenie can be very simple. 


For the dataset itself, we can use one of the pre-defined loaders. Here, we are going to use the loader for JSONL files.

For the model outputs, we need to create a plain text file containing our outputs (one output per line).

### Preprocessing data

First, let's download the required files from our [example dataset](https://github.com/ehudreiter/accuracySharedTask):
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

We can now view the inputs in factgenie. The inputs are internally rendered using the [json2table](https://pypi.org/project/json2table/) package that does decently good job at visualizing the data. 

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

After we upload the corresponding files, we can view them in factgenie alongside the inputs 🎉

The result looks like this:

<img src="img/tut03.png" width="100%" style="margin-bottom: 10px" alt="After adding" style="border: 1mm solid;">


---
*Sidenote: Accidentally, our example dataset also contains expert-created token-level annotations. We can also import them into factgenie if we convert them to the expected format. If you are curious how to do this, see the associated Jupyter notebook. However, for the rest of the tutorial, we focus here on generating our custom annotations.*

---


## 💬 Use-case #2: Generating outputs