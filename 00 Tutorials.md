

# Tutorials

Here we provide practical walkthroughs of using factgenie. For general documentation, please refer to other [guides](./Home) in this wiki.

Our **running example** will be the [the dataset from Shared Task in Evaluating Semantic Accuracy](https://github.com/ehudreiter/accuracySharedTask), which contains statistics from basketball games and model-generated basketball reports.


💡 *We assume that you already managed to install and run factgenie. If not, first follow the instructions in [Setup](./02-Data-Management) and return here later.*

**List of tutorials**
| Title                                                                                                            | Description                                                           |
| ---------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| [🏀 Tutorial #1: Importing a custom dataset](#-tutorial-1-importing-a-custom-dataset)                             | Loading an existing dataset and model outputs into the web interface. |
| [💬 Tutorial #2: Generating outputs](#-tutorial-2-generating-outputs)                                             | Using a local LLM for generating custom outputs for the dataset.      |
| [📊 Tutorial #3: Customizing data visualization](#-tutorial-3-customizing-data-visualization)                     | Creating a custom dataset class for better data visualization.        |
| [🤖 Tutorial #4: Annotating outputs with an LLM](#-tutorial-4-annotating-outputs-with-an-llm)                     | Using an external LLM for annotating the generated outputs.           |
| [👨‍💼 Tutorial #5: Annotating outputs with human annotators](#-tutorial-5-annotating-outputs-with-human-annotators) | Using crowdworkers for annotating the generated outputs.              |

## 🏀 Tutorial #1: Importing a custom dataset

Importing your data into factgenie can be very simple. 

In our case, we will use one of the pre-defined loaders for importing the dataset. Specifically, we will use the loader for JSONL files. To use it, we first need to preprocess the data into the required format.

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

We need to gather inputs and outputs:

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

*If you would rather wish to use a model through an external API, see the tutorial on annotating with LLMs where we use OpenAI API.*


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
To run the generated campaign, we click on the campaign name:

<img src="img/tut11.png" width="100%" style="margin-bottom: 10px" alt="Generation campaigns" style="border: 1mm solid;">

and select "Run generation":

<img src="img/tut12.png" width="100%" style="margin-bottom: 10px" alt="Generation detail" style="border: 1mm solid;">

As soon as the LLM starts generating outputs, we can see the outputs in the respective rows:

<img src="img/tut13.png" width="100%" style="margin-bottom: 10px" alt="Generated output" style="border: 1mm solid;">

Note that the outputs are **not** yet available on the Browse page. To make them available, we first need use the *Export as model outputs* button on the detail page 👇️

<img src="img/tut14.png" width="70%" style="margin-bottom: 10px" alt="Export" style="border: 1mm solid;">

Once we do that, we can see our generated outputs alonside each example:

<img src="img/tut15.png" width="100%" style="margin-bottom: 10px" alt="Browse" style="border: 1mm solid;">


## 📊 Tutorial #3: Customizing data visualization

You may have noticed that our data representation is not optimal. The raw data is too long to fit the regular model context size and the rendered tables look a bit disordered.

In this part, we will define a custom data loader that will help us solve these issues.

*💡 To follow this part of the tutorial, you need to be able to access the factgenie source files. Make sure that you have installed factgenie as an editable package (`pip install -e .`).*


### Creating a custom dataset loader


First, we go to `datasets_local.yaml` and change the class name:

```yaml
rotowire-shared-task:
  class: rotowire_shared_task.RotowireSharedTask
```
That tells us that our dataset is loaded with a class `RotowireSharedTask` in `loaders/rotowire_shared_task.py`. We will now proceed to implement this class.

Our class will implement two methods: `load_examples(split, data_path)` and `render(example)`.

The idea is that we will:
1. Transform each JSONL object into a set of Markdown tables, serving us as a compact model input.
2. Render the Markdown tables in HTML, serving us as input visualization for human annotators.


### Representing examples as Markdown tables
Our `load_examples()` method will look like this:

```python
from factgenie.loaders.dataset import Dataset
import markdown
import json

class RotowireSharedTask(Dataset):
  def load_examples(self, split, data_path):
      examples = []

      with open(f"{data_path}/{split}.jsonl") as f:
          lines = f.readlines()
          for line in lines:
              j = json.loads(line)
              summary = self.json_to_markdown_tables(data=j)
              examples.append(summary)

      return examples
```
Our method iterates over the JSONL file and represents each example as a string. The string contains a set of Markdown tables with the game statistics.

The only thing we now need to implement is the `self.json_to_markdown_tables(data)` method that creates the table.

To make our life easier, we consulted a proprietary LLM with a data sample in this case. It came up the following tranformations:

```python
import textwrap

def create_game_summary_table(self, data):
    home_team = f"{data['home_city']} {data['home_name']}"
    away_team = f"{data['vis_city']} {data['vis_name']}"

    summary_table = textwrap.dedent(
        f"""\
        #### Game Summary: {away_team} @ {home_team}
        | Team        | Quarter 1                            | Quarter 2                            | Quarter 3                            | Quarter 4                            | Final                           |
        | ----------- | ------------------------------------ | ------------------------------------ | ------------------------------------ | ------------------------------------ | ------------------------------- |
        | {away_team} | {data['vis_line']['TEAM-PTS_QTR1']}  | {data['vis_line']['TEAM-PTS_QTR2']}  | {data['vis_line']['TEAM-PTS_QTR3']}  | {data['vis_line']['TEAM-PTS_QTR4']}  | {data['vis_line']['TEAM-PTS']}  |
        | {home_team} | {data['home_line']['TEAM-PTS_QTR1']} | {data['home_line']['TEAM-PTS_QTR2']} | {data['home_line']['TEAM-PTS_QTR3']} | {data['home_line']['TEAM-PTS_QTR4']} | {data['home_line']['TEAM-PTS']} |
    """
    )
    return summary_table

def create_team_stats_table(self, data):
    home_team = f"{data['home_city']} {data['home_name']}"
    away_team = f"{data['vis_city']} {data['vis_name']}"

    team_stats_table = textwrap.dedent(
        f"""\
        #### Team Statistics
        | Statistic              | {away_team}                         | {home_team}                          |
        | ---------------------- | ----------------------------------- | ------------------------------------ |
        | Field Goal Percentage  | {data['vis_line']['TEAM-FG_PCT']}%  | {data['home_line']['TEAM-FG_PCT']}%  |
        | Three Point Percentage | {data['vis_line']['TEAM-FG3_PCT']}% | {data['home_line']['TEAM-FG3_PCT']}% |
        | Free Throw Percentage  | {data['vis_line']['TEAM-FT_PCT']}%  | {data['home_line']['TEAM-FT_PCT']}%  |
        | Rebounds               | {data['vis_line']['TEAM-REB']}      | {data['home_line']['TEAM-REB']}      |
        | Assists                | {data['vis_line']['TEAM-AST']}      | {data['home_line']['TEAM-AST']}      |
        | Turnovers              | {data['vis_line']['TEAM-TOV']}      | {data['home_line']['TEAM-TOV']}      |
    """
    )
    return team_stats_table

def create_player_stats_tables(self, data):
    def create_single_team_table(team_city, box_score):
        table = textwrap.dedent(
            f"""\
            #### {team_city} Player Statistics
            | Player | Minutes | Points | Rebounds | Assists | Field Goals | Three Pointers | Free Throws | Steals | Blocks | Turnovers |
            | ------ | ------- | ------ | -------- | ------- | ----------- | -------------- | ----------- | ------ | ------ | --------- |\n"""
        )

        for pid in box_score["PLAYER_NAME"].keys():
            if box_score["TEAM_CITY"][pid] == team_city and box_score["MIN"][pid] != "N/A":

                name = f"{box_score['FIRST_NAME'][pid]} {box_score['SECOND_NAME'][pid]}"
                fg = f"{box_score['FGM'][pid]}/{box_score['FGA'][pid]}"
                tpt = f"{box_score['FG3M'][pid]}/{box_score['FG3A'][pid]}"
                ft = f"{box_score['FTM'][pid]}/{box_score['FTA'][pid]}"

                table += f"| {name} | {box_score['MIN'][pid]} | {box_score['PTS'][pid]} | "
                table += f"{box_score['REB'][pid]} | {box_score['AST'][pid]} | "
                table += f"{fg} | {tpt} | {ft} | "
                table += f"{box_score['STL'][pid]} | {box_score['BLK'][pid]} | {box_score['TO'][pid]} |\n"

        return table

    home_table = create_single_team_table(data["home_city"], data["box_score"])
    away_table = create_single_team_table(data["vis_city"], data["box_score"])

    return f"{home_table}\n{away_table}"
```

We can now use these methods for the `json_to_markdown_tables()` method:
```python
def json_to_markdown_tables(self, data):
    markdown = f"## NBA Game Report - {data['day']}\n\n"
    markdown += self.create_game_summary_table(data)
    markdown += "\n"
    markdown += self.create_team_stats_table(data)
    markdown += "\n"
    markdown += self.create_player_stats_tables(data)
    return markdown
```

### Rendering Markdown in HTML

The second method we need to implement is the `render()` method.

As an extra step we add here explanations of the abbreviations:

```python
def add_explanations(self, html):
    abbr_mappings = {
        "Minutes": "The number of minutes played",
        "Points": "Total points scored",
        "Rebounds": "Total rebounds (offensive + defensive)",
        "Assists": "Passes that directly lead to a made basket",
        "Field Goals": "Shows makes/attempts for all shots except free throws",
        "Three Pointers": "Shows makes/attempts for shots beyond the three-point line",
        "Free Throws": "Shows makes/attempts for uncontested shots awarded after a foul",
        "Steals": "Number of times the player took the ball from the opposing team",
        "Blocks": "Number of opponents' shots that were blocked",
        "Turnovers": "Number of times the player lost the ball to the opposing team",
        "Field Goal Percentage": "The percentage of shots made (excluding free throws)",
        "Three Point Percentage": "The percentage of three-point shots made",
        "Free Throw Percentage": "The percentage of free throws made",
    }

    for term, explanation in abbr_mappings.items():
        html = html.replace(term, f'<abbr title="{explanation}">{term}</abbr>')

    return html
```

Our method `render()` method is otherwise principially very simple, as it just uses the Python [markdown](https://python-markdown.github.io/) package to convert the markdown tables to HTML:

```python
def render(self, example):
    html = markdown.markdown(example, extensions=["markdown.extensions.tables"])
    html = html.replace("<table>", '<table class="table table-hover table-sm">')
    html = self.add_explanations(html)

    return html
```

And that's it! This is our result 👇️

<img src="img/tut20.png" width="100%" style="margin-bottom: 10px" alt="Result" style="border: 1mm solid;">

We were able to reduce the number of input tokens approximately 3x. Our table are now also much more descriptive and compact.

## 🤖 Tutorial #4: Annotating outputs with an LLM

Now we can finally get to the core task of factgenie: annotating errors in the generated outputs!

For a more general guide on this, see the section on [LLM Annotations](./03-LLM-Annotations).

### Setting up GPT-4o
Similarly to the part where we generated the inputs, we need to set up the LLM that we will be accessing.

Here, we assume that we have decided to use [GPT-4o](https://openai.com/index/hello-gpt-4o/), one of the recent OpenAI models. 

The reason is that in the case of structured prediction with detailed instructions, open-source models currently lag behind the proprietary models. More importantly, it also allows us to showcase another approach.

The steps we need to do are the following:
-  [create an OpenAI account](platform.openai.com/signup),
-  obtain the [API key](https://platform.openai.com/api-keys),
-  set the API key as an environmental variable before running factgenie:

```bash
export OPENAI_API_KEY="<your_key>"
```

*If you would rather wish to use a local model running through Ollama, see the tutorial on generating outputs where we use OpenAI API.*

### Starting a campaign
We will use the page *Annotate with LLMs* and set up a new campaign there.
<img src="img/tut30.png" width="100%" style="margin-bottom: 10px" alt="Annotate with LLMs" style="border: 1mm solid;">

After we choose the campaign id and click Next, we get to the main configuration screen.

Here are the options we configured in the web interface (for the sake of brevity shown in the form of the exported YAML config):
````yaml
type: openai_metric
system_msg: You are an expert error annotation system. You undestand structured data
  and you can correcly operate with units and numerical values. You are designed to
  output token-level annotations in JSON.
model: gpt-4o-mini-2024-07-18
prompt_template: |-
  Given the input data about a basketball game:
  ```
  {data}
  ```
  Annotate all the errors in the following text:
  ```
  {text}
  ```
  Output the errors as a JSON list "annotations" in which each object contains fields  "reason", "text", and "type". The value of "text" is the text of the error. The value of "reason" is the reason for the error. The value of "type" is one of {0, 1, 2, 3} based on the following list:
  - 0: Incorrect fact: The fact in the text contradicts the data.
  - 1: Not checkable: The fact in the text cannot be checked in the data.
  - 2: Misleading: The fact in the text is misleading in the given context.
  - 3: Other: The text is problematic for another reason, e.g. grammatically or stylistically incorrect, irrelevant, or repetitive.

  The list should be sorted by the position of the error in the text.

  *Example:*
  data:
  ```
  {
   "home" : "Raptors",
   "vis" : "Eagles",
   "shots_q1_home": 5,
   "shots_total_home": 24,
   "shots_q1_vis": 8,
   "shots_total_vis": 12,
  }
  ```
  text
  ```
  In the thrilling match between the Raptors and the Eagles on the Earth Stadium, the Eagles played an even game with the Raptors. The Raptors won the match, outscoring the Eagles 24 to 8. Feel free to ask for more information about the game.
  ```
  output:
  ```{ "annotations": [{"reason": "The name of the stadium is not mentioned in the data.", "text": "on the Earth Stadium", "type": 1}, {"reason": "Misleadingly suggests that the final score was close to even.", "text": "played an even game", type: 2}, {"reason": "Eagles have scored 12 goals in total.", "text": "8", type: 0}, {"reason": "The note is irrelevant for the report.", "text": "Feel free to ask for more information about the game.", type: 3}] }
  ```
  If there are no errors in the text, "annotations" will be an empty list.
api_url: ''
model_args:
  seed: '42'
  temperature: '0'
annotation_span_categories:
- color: '#ffbcbc'
  name: Incorrect
- color: '#e9d2ff'
  name: Not checkable
- color: '#fff79f'
  name: Misleading
- color: '#bbbbbb'
  name: Other
extra_args: {}
````
A few comments regarding the configuration:
- We give very detailed instructions in the prompt, including **the number of each error category** and the specific **keys that should be included in the output JSON**. If the model would not be adhering to these instructions, factgenie would fail to parse the output annotations.
  - We also include an example of an annotation for a specific (albeit toy) example  which further helps to guide the model.
- We only include the model arguments that are allowed by the OpenAI API. Setting `temperature` to 0 and `seed` to 42 should still help us replicating the experiments.
- While the category colors are arbitrary, the categoriy position is not: the order needs to correspond to the indices specified in the prompt.


### Running a campaign
To run the generated campaign, we click on the campaign name:

<img src="img/tut31.png" width="100%" style="margin-bottom: 10px" alt="Evaluation campaigns" style="border: 1mm solid;">

and select "Run generation":

<img src="img/tut32.png" width="100%" style="margin-bottom: 10px" alt="Evaluation detail" style="border: 1mm solid;">

As soon as the LLM starts generating outputs, we can see the outputs in the respective rows:

<img src="img/tut33.png" width="100%" style="margin-bottom: 10px" alt="Generated output" style="border: 1mm solid;">

If we click on the 👁️ button, we also get to the Browse interface where we can immediately display our annotations:

<img src="img/tut34.png" width="70%" style="margin-bottom: 10px" alt="Browse" style="border: 1mm solid;">

## 👨‍💼 Tutorial #5: Annotating outputs with human annotators

