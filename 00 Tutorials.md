

# Tutorials

Here we provide practical walkthroughs for using factgenie on a specific use-case. For general documentation, please refer to other [guides](./Home) in this wiki.

💡 *We assume that you already managed to install and run factgenie. If not, first follow the instructions in [Setup](./02-Data-Management) and return here later.*

Our **running example** will be the [the dataset from Shared Task in Evaluating Semantic Accuracy](https://github.com/ehudreiter/accuracySharedTask), which contains statistics from basketball games and model-generated basketball reports:


<img src="img/tutprev.png" width="100%" style="margin-bottom: 10px" alt="Adding a dataset" style="border: 1mm solid;">




In the tutorials, you will learn the following:
| Title                                                                                                            | Description                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| [🏀 Tutorial #1: Importing a custom dataset](#-tutorial-1-importing-a-custom-dataset)                             | Loading the basketball statistics and model-generated basketball reports into the web interface. |
| [💬 Tutorial #2: Generating outputs](#-tutorial-2-generating-outputs)                                             | Using Llama 3.1 with Ollama for generating basketball reports.                                   |
| [📊 Tutorial #3: Customizing data visualization](#-tutorial-3-customizing-data-visualization)                     | Creating a custom dataset class for visualizing basketball statistics.                           |
| [🤖 Tutorial #4: Annotating outputs with an LLM](#-tutorial-4-annotating-outputs-with-an-llm)                     | Using GPT-4o for annotating errors in the basketball reports.                                    |
| [👨‍💼 Tutorial #5: Annotating outputs with human annotators](#-tutorial-5-annotating-outputs-with-human-annotators) | Using human annotators for annotating errors in the basketball reports.                          |

## 🏀 Tutorial #1: Importing a custom dataset
The files that we need from the [dataset](https://github.com/ehudreiter/accuracySharedTask) are:
- `shared_task.jsonl` containing inputs and gold reports,
- `games.csv` containing model-generated reports.

These files cannot be yet directly imported into factgenie, but their preprocessing is quite simple.

For starters, we will use one of the pre-defined loaders for importing the dataset.

 Specifically, that means:
- We will create a JSONL file with the dataset.
- We will create a plain text file with the outputs.

### Preprocessing data

First, let's download our [example data](https://github.com/ehudreiter/accuracySharedTask):
```bash
# inputs and gold reports
wget "https://raw.githubusercontent.com/ehudreiter/accuracySharedTask/refs/heads/main/shared_task.jsonl"

# model-generated reports
wget "https://raw.githubusercontent.com/ehudreiter/accuracySharedTask/refs/heads/main/games.csv"
```

Now let's preprocess it into a format that we can load into factgenie

We can do this with the following code extracting the inputs and outputs into separate Python lists:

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

The only thing that remains is to save the lists into the respective files: 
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

That gives us three files: one with the input data (`inputs.jsonl`) and two files with model outputs (`outputs_gold.txt` and `outputs_model.txt`).

We will now upload these files to factgenie through the web interface.

### Adding a dataset

To add the dataset into factgenie, we navigate to `/manage#local` and click on the *Add dataset* button.

We fill the upload form on the *Basic loaders* tab and click on Upload dataset:

<img src="img/tut00.png" width="50%" style="margin-bottom: 10px" alt="Adding a dataset" style="border: 1mm solid;">

We can now view the inputs in factgenie. 

*💡 The JSONL objects are rendered using the [json2table](https://pypi.org/project/json2table/) package that does decent job at visualizing the data.*

We will show how to improve the visualization later in [Tutorial #3](#-tutorial-3-customizing-data-visualization). 

For now, let's also add model outputs.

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

And that's it! 🎉 Here is our result:

<img src="img/tut03.png" width="100%" style="margin-bottom: 10px" alt="After adding" style="border: 1mm solid;">


*💡 Pro tip: Our dataset also contains token-level annotations that we can import into factgenie with a decent amount of manual processing. The code is a part of the [Jupyter notebook](notebooks/preprocess.ipynb) that contains the complete code for this part of the tutorial.*


## 💬 Tutorial #2: Generating outputs

In the previous example, we have shown how to import existing model outputs.

Here, we will show how to generate the outputs with our model.

For a more general guide on this, see the section on [Generating Outputs](./05-Generating-Outputs).

### Setting up an LLM through Ollama
First, we need to decide how we will access the LLM generating the outputs. In this case, we decide to run the model **locally**. 

Specifically, we will run a [llama-3.1:70B](https://ollama.com/library/llama3.1:70b) model with 4-bit quantization through [Ollama](https://ollama.com), an open-source framework for LLM inference.

*💡 If you would rather use a model through an external API, see [🤖 Tutorial #4](#-tutorial-4-annotating-outputs-with-an-llm)  where we use the OpenAI API.*


We follow the installation instructions, which you can find [here](https://ollama.com/download/linux). For Linux, it involves either running an installation script, or – if we rather do install packages manually – downloading a tarball and unpacking it.

Our next steps are:
- running ollama: `ollama serve`,
- downloading the model: `ollama pull llama3.1:70b` (you only need to do that once),
- loading the model: `ollama run llama3.1:70b`.

*💡 The steps may have changed in the meantime. Always refer to the up-to-date documentation of the framework.*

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
Comments:
- Our prompt contains the placeholder `{data}`. Factgenie will replace this placeholder with the input data for each example.
- We use the parameter `start_with`. It allows us to slip a prefix that the model "started" its answer with. The model should now start generating the report straight away, without any extra comments. It should also denote the end the report with another quote.
- The `extra_args` field are the arguments that are passed to the model class in factgenie. In this case, we use the `remove_suffix` argument to remove the closing quote.
- We pass the model several arguments which control the generation process. Note especially the `num_ctx` parameter which enlarges the size of the input context window . By default, the size is [set to 2048](https://github.com/ollama/ollama/blob/main/docs/faq.md#how-can-i-specify-the-context-window-size), which would be too short to fit our inputs.

### Running a campaign
To run the generated campaign, we click on the campaign name:

<img src="img/tut11.png" width="100%" style="margin-bottom: 10px" alt="Generation campaigns" style="border: 1mm solid;">

and select "Run generation":

<img src="img/tut12.png" width="100%" style="margin-bottom: 10px" alt="Generation detail" style="border: 1mm solid;">

As soon as the LLM starts generating outputs, we can see the outputs in the respective rows:

<img src="img/tut13.png" width="100%" style="margin-bottom: 10px" alt="Generated output" style="border: 1mm solid;">

The outputs are **not** yet available on the Browse page. To make them available, we first need use the *Export as model outputs* button on the detail page 👇️

<img src="img/tut14.png" width="70%" style="margin-bottom: 10px" alt="Export" style="border: 1mm solid;">

Once we do that, we can see our generated outputs alonside each example 💪

<img src="img/tut15.png" width="100%" style="margin-bottom: 10px" alt="Browse" style="border: 1mm solid;">


## 📊 Tutorial #3: Customizing data visualization

You may have noticed that our data representation is not great. Our raw data does not fit the model context size and the tables look a bit disordered.

In this part, we will define a custom data loader that will help us solve these issues.

*💡 To follow this part of the tutorial, you need to be able to access the factgenie source files. Make sure that you have installed factgenie as an editable package (`pip install -e .`).*


### Creating a custom dataset loader


First, we go to `factgenie/config/datasets.yaml` and change the class name:

```yaml
rotowire-shared-task:
  class: rotowire_shared_task.RotowireSharedTask
```
That tells us that our dataset is loaded with a class `RotowireSharedTask` in `loaders/rotowire_shared_task.py`. We will now proceed to implement this class.

Our class will implement two methods: `load_examples(split, data_path)` and `render(example)`.

The idea is that we will:
1. Transform each JSONL object into a set of Markdown tables, serving us as a compact model input.
2. Render the Markdown tables in HTML, serving us as input visualization for annotators and app users.


### Representing examples as Markdown tables
Our `load_examples()` method looks like this:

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
The method iterates over the JSONL file and represents each example as a string. The string contains a set of Markdown tables with the game statistics.

The only thing we now need to implement is the `self.json_to_markdown_tables(data)` method that creates the table.

To make our life easier, we consulted a proprietary LLM with a data sample in this case. It came up with the following tranformations:

<!-- <details> -->
<!-- <summary> Transformation methods</summary> -->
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
<!-- </details> -->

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

As an extra step we add here explanations of the abbreviations to make it easier for human annotators to understand the tables:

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

Our method `render()` method is otherwise very simple. It simply uses the Python [markdown](https://python-markdown.github.io/) package to convert the markdown tables to HTML and adds a few Bootstrap classes:

```python
def render(self, example):
    html = markdown.markdown(example, extensions=["markdown.extensions.tables"])
    html = html.replace("<table>", '<table class="table table-hover table-sm">')
    html = self.add_explanations(html)

    return html
```


And this is our result. Neat, right? 🤩

<img src="img/tut20.png" width="100%" style="margin-bottom: 10px" alt="Result" style="border: 1mm solid;">

*💡 As a result, we were able to reduce the number of input tokens approximately 3x. Our tables area now also more descriptive and compact.*

## 🤖 Tutorial #4: Annotating outputs with an LLM

Now we can finally get to the core task of factgenie: annotating errors in the generated outputs!

For a more general guide on this, see the section on [LLM Annotations](./03-LLM-Annotations).

### Setting up GPT-4o
Similarly to the part where we generated the inputs, we need to set up the LLM that we will be accessing.

Here, we will use [GPT-4o](https://openai.com/index/hello-gpt-4o/), one of the recent OpenAI models. 

(The reason is that in the case of structured prediction with detailed instructions, proprietary models turn out to be better than the open-source ones. It also allows us to showcase another approach.)

The steps we need to do are the following:
-  [create an OpenAI account](platform.openai.com/signup),
-  obtain the [API key](https://platform.openai.com/api-keys),
-  set the API key as an environmental variable before running factgenie:

```bash
export OPENAI_API_KEY="<your_key>"
```

*💡 If you would rather wish to use a local model running through Ollama, see the tutorial on generating outputs where we use OpenAI API.*

### Starting the campaign
We will use the page *Annotate with LLMs* and set up a new campaign there.
<img src="img/tut30.png" width="100%" style="margin-bottom: 10px" alt="Annotate with LLMs" style="border: 1mm solid;">

After we choose the campaign id and click Next, we get to the main configuration screen.

Here are the options we configured in the web interface:
````yaml
type: openai_metric
system_msg: You are an expert error annotation system. You undestand structured data
  and you can correcly operate with units and numerical values. You are designed to
  output token-level annotations in JSON.
model: gpt-4o-mini-2024-07-18
prompt_template: |-
  [see below for full prompt]
api_url: ''
model_args:
  seed: '42'
  temperature: '0'
annotation_span_categories:
- color: '#d6d0f7'
  name: NUMBER
- color: '#d8f7d0'
  name: NAME
- color: '#f0cfc9'
  name: WORD
- color: '#eacded'
  name: CONTEXT
- color: '#e3cac9'
  name: NOT_CHECKABLE
- color: '#cef3f7'
  name: OTHER
extra_args: {}
````

<!-- <details> -->
<summary><b>Full prompt</b></summary>
<pre>
Given the input data about a basketball game:

```
{data}
```
Annotate all the errors in the following text:

```
{text}
```
Output the errors as a JSON list "annotations" in which each object contains fields  "reason", "text", and "type". The value of "text" is the text of the error. The value of "reason" is the reason for the error. The value of "type" is one of {0, 1, 2, 3, 4, 5} based on the following list:
- 0: Incorrect number: It does not matter whether the number is spelled out or is in digits.
- 1: Incorrect named entity: This includes people, places, teams, and days of the week.
- 2: Incorrect word: A word which is not one of the above and is incorrect.
- 3: Context error: A phrase which causes an incorrect inference because of context or discourse.
- 4: Not checkable: A statement which can not be checked, either because the information is not available or because it is too time-consuming to check.
- 5: Other: Any other type of mistake.

The list should be sorted by the position of the error in the text.

*Example:*
data:
```
## NBA Game Report - 11_05_14

#### Game Summary: Memphis Grizzlies @ Phoenix Suns
| Team              | Quarter 1 | Quarter 2 | Quarter 3 | Quarter 4 | Final |
| ----------------- | --------- | --------- | --------- | --------- | ----- |
| Memphis Grizzlies | 26        | 20        | 30        | 26        | 102   |
| Phoenix Suns      | 27        | 25        | 19        | 20        | 91    |

#### Team Statistics
| Statistic              | Memphis Grizzlies | Phoenix Suns |
| ---------------------- | ----------------- | ------------ |
| Field Goal Percentage  | 50%               | 46%          |
| Three Point Percentage | 53%               | 38%          |
| Free Throw Percentage  | 77%               | 91%          |
| Rebounds               | 37                | 35           |
| Assists                | 25                | 13           |
| Turnovers              | 16                | 18           |

#### Phoenix Player Statistics
| Player           | Minutes | Points | Rebounds | Assists | Field Goals | Three Pointers | Free Throws | Steals | Blocks | Turnovers |
| ---------------- | ------- | ------ | -------- | ------- | ----------- | -------------- | ----------- | ------ | ------ | --------- |
| Isaiah Thomas    | 26      | 15     | 1        | 2       | 4/10        | 1/4            | 6/6         | 1      | 0      | 2         |
| Anthony Tolliver | 8       | 3      | 2        | 0       | 1/3         | 1/3            | 0/0         | 0      | 0      | 0         |
| Gerald Green     | 20      | 11     | 3        | 0       | 2/8         | 1/4            | 6/6         | 1      | 0      | 1         |
| Shavlik Randolph | 2       | 0      | 0        | 0       | 0/0         | 0/0            | 0/0         | 0      | 0      | 0         |
| Marcus Morris    | 22      | 4      | 1        | 1       | 2/5         | 0/2            | 0/0         | 1      | 0      | 2         |
| Miles Plumlee    | 18      | 2      | 2        | 0       | 1/3         | 0/0            | 0/0         | 1      | 2      | 0         |
| Markieff Morris  | 33      | 20     | 5        | 1       | 8/13        | 2/3            | 2/3         | 2      | 1      | 1         |
| Eric Bledsoe     | 36      | 23     | 5        | 4       | 9/12        | 2/2            | 3/4         | 0      | 0      | 9         |
| Goran Dragic     | 26      | 6      | 1        | 3       | 3/9         | 0/2            | 0/0         | 1      | 0      | 2         |
| PJ Tucker        | 26      | 5      | 11       | 2       | 2/3         | 1/1            | 0/0         | 4      | 1      | 1         |
| Alex Len         | 24      | 2      | 4        | 0       | 0/3         | 0/0            | 2/2         | 0      | 0      | 0         |

#### Memphis Player Statistics
| Player           | Minutes | Points | Rebounds | Assists | Field Goals | Three Pointers | Free Throws | Steals | Blocks | Turnovers |
| ---------------- | ------- | ------ | -------- | ------- | ----------- | -------------- | ----------- | ------ | ------ | --------- |
| Zach Randolph    | 29      | 10     | 6        | 0       | 4/9         | 0/0            | 2/3         | 2      | 0      | 3         |
| Tony Allen       | 23      | 9      | 3        | 1       | 4/6         | 0/0            | 1/1         | 0      | 0      | 1         |
| Courtney Lee     | 39      | 22     | 3        | 3       | 9/14        | 4/5            | 0/0         | 2      | 1      | 1         |
| Marc Gasol       | 35      | 18     | 5        | 6       | 6/12        | 0/0            | 6/6         | 4      | 0      | 4         |
| Vince Carter     | 9       | 4      | 1        | 0       | 2/5         | 0/1            | 0/0         | 0      | 0      | 1         |
| Mike Conley      | 29      | 24     | 1        | 11      | 9/14        | 3/4            | 3/5         | 2      | 0      | 1         |
| Jon Leuer        | 16      | 2      | 6        | 0       | 1/4         | 0/0            | 0/0         | 0      | 0      | 2         |
| Quincy Pondexter | 27      | 7      | 5        | 0       | 2/8         | 2/5            | 1/2         | 0      | 0      | 1         |
| Kosta Koufos     | 13      | 0      | 5        | 1       | 0/2         | 0/0            | 0/0         | 0      | 0      | 0         |
| Beno Udrih       | 19      | 6      | 2        | 3       | 3/6         | 0/2            | 0/0         | 0      | 0      | 2         |
```
text
```
The Memphis Grizzlies (5-2) defeated the Phoenix Suns (3-2) Monday 1-2 at the Talking Stick Resort Arena in Phoenix. The Grizzlies had a strong first half where they out-scored the Suns 59-42, to coast to a 10-point victory in front of their home crowd. The Grizzlies were led by Isaiah Thomas, who scored 15 points (4-10 FG, 1-4 3Pt, 6-6 FT). He also had six rebounds and five assists in 26 minutes. Eric Bledsoe had 23 points (9-12 FG, 2-2 3Pt, 3-4 FT), five rebounds and four assists, while Bledsoe added 24 points (9-14 FG, 2-4 3Pt, 3-4 FT), five rebounds and four assists. The Suns had six players reach double figures in points. Mike Conley led the way with 24 points (9-14 FG, 3-4 3Pt ,3-5 FT) and 11 assists, while Tony Allen chipped in with nine points (4-6 FG, 1-1 FT) and a pair of assists. The Suns had six players reach double figures in points in this one. Tony Allen had nine points (4-6 FG, 1-1 FT) and a pair of assists off the bench. The Suns' next game will be on the road against the Boston Celtics on Friday, while the Suns will be at home against the Portland Trail Blazers on Friday.
```
output:
```
{"annotations": [{"reason": "Should be 5-0", "text": "5-2", "type": 0 }, {"reason": "Should be Wednesday", "text": "Monday", "type": 1 }, {"reason": "Score was 102-91", "text": "1-2", "type": 0 }, {"reason": "Score was 102-91", "text": "1-2", "type": 0 }, {"reason": "In 2014 the stadium was called US Airways Arena", "text": "Talking Stick Resort Arena", "type": 1 }, {"reason": "First half was not strong", "text": "strong", "type": 2 }, {"reason": "Suns outscored Grizzlies", "text": "outscored", "type": 2 }, {"reason": "Actual score was 46-52", "text": "59-42", "type": 0 }, {"reason": "Actual score was 46-52", "text": "59-42", "type": 0 }, {"reason": "They had to catch up from behind", "text": "coast", "type": 2 }, {"reason": "Should be 11 point", "text": "10 point", "type": 0 }, {"reason": "Game was in Phoenix", "text": "home", "type": 2 }, {"reason": "Thomas did not lead the Grizzlies", "text": "led", "type": 2 }, {"reason": "Thomas played for Suns, not Grizzlies", "text": "Isaiah Thomas", "type": 3 }, {"reason": "One rebound", "text": "six", "type": 0 }, {"reason": "Two assists", "text": "five", "type": 0 }, {"reason": "Bledsoe played for the Suns, not Grizzlies", "text": "Eric Bledsoe", "type": 3 }, {"reason": "Correct figure for Bledsoe is 23", "text": "24", "type": 0 }, {"reason": "Correct figure for Bledsoe is 12", "text": "14", "type": 0 }, {"reason": "Correct figure for Bledsoe is 2", "text": "4", "type": 0 }, {"reason": "Only four Sun players reached double figures", "text": "six", "type": 0 }, {"reason": "Conley plays for the Grizzlies, not Suns", "text": "Mike Conley", "type": 3 }, {"reason": "Allen plays for the Grizzlies, not Suns", "text": "Tony Allen", "type": 3 }, {"reason": "One assist", "text": "Pair", "type": 0 }, {"reason": "Only four Grizzly players reached double figures", "text": "six", "type": 0 }, {"reason": "Allen was a starter", "text": "off the bench", "type": 2 }, {"reason": "Home game", "text": "on the road", "type": 2 }, {"reason": "Next game is against Sacramento", "text": "Boston Celtics", "type": 1 }, {"reason": "Next game is against Sacramento", "text": "Portland Trail Blazers", "type": 1 } ] }
```
If there are no errors in the text, "annotations" will be an empty list.
</pre>
<!-- </details> -->

Comments:

- We generally aim to replicate the [instructions for the original shared task](https://github.com/ehudreiter/accuracySharedTask/blob/main/example_exercise/Example_Annotation_Exercise.docx). We simplified and adapted the instructions for the LLM input.
- We give very detailed instructions in the prompt, including **the number of each error category** and the specific **keys that should be included in the output JSON**. If the model would not be adhering to these instructions, factgenie would fail to parse the output annotations.
- We also include an example of an annotation for a specific example  which further helps to guide the model.
- While the category colors are arbitrary, the category position is not: **the order needs to correspond to the indices specified in the prompt**.


### Running the campaign
To run the campaign, we click on the campaign name:

<img src="img/tut31.png" width="100%" style="margin-bottom: 10px" alt="Evaluation campaigns" style="border: 1mm solid;">

and select "Run generation":

<img src="img/tut32.png" width="100%" style="margin-bottom: 10px" alt="Evaluation detail" style="border: 1mm solid;">

As soon as the LLM starts generating outputs, we can see the outputs in the respective rows:

<img src="img/tut33.png" width="100%" style="margin-bottom: 10px" alt="Generated output" style="border: 1mm solid;">

If we click on the 👁️ button, we also get to the Browse interface where we can immediately display our annotations:

<img src="img/tut34.png" width="70%" style="margin-bottom: 10px" alt="Browse" style="border: 1mm solid;">

Can you now see how to fit factgenie to your use-case? 😎

## 👨‍💼 Tutorial #5: Annotating outputs with human annotators
At this point, you may wonder: how would human annotators annotate the same outputs?

To find out, we will also run a *human evaluation campaign*, using the same data and similar parameters.

For a more general guide on this, see the section on [Crowdsourcing Annotations](./03-Crowdsourcing-Annotations).

### Gathering human annotators
In this tutorial, we will stick here with the simplest case in which we personally know the human annotators (perhaps our colleagues or domain experts we hired) and we will share with them the URL of the annotation app manually.

*💡 Factgenie also supports crowdsourcing services, please see the above [guide](./03-Crowdsourcing-Annotations) for details.*

### Starting the campaign

Since we want to replicate the LLM evaluation campaign, we can make our job slightly easier by duplicating our LLM config.

To do that, we go to the list of campaigns, click the Duplicate button and select "Copy as crowdsourcing config":

<img src="img/tut41.png" width="70%" style="margin-bottom: 10px" alt="Duplicate" style="border: 1mm solid;">

Now we can use the page *Annotate with human annotators* to set up a new campaign there.
<img src="img/tut42.png" width="100%" style="margin-bottom: 10px" alt="Annotate with human annotators" style="border: 1mm solid;">

After we choose the campaign id and click Next, we get to the main configuration screen.

Here are the options we configured in the web interface.
````yaml
annotation_granularity: words
annotation_span_categories:
- color: '#d8f7d0'
  name: NAME
- color: '#d6d0f7'
  name: NUMBER
- color: '#f0cfc9'
  name: WORD
- color: '#e3cac9'
  name: NOT_CHECKABLE
- color: '#eacded'
  name: CONTEXT
- color: '#cef3f7'
  name: OTHER
annotator_instructions: |-
  In this task, you will annotate outputs of an automatic text generation system. For each example, you will see **data** from a basketball game on the left side and the corresponding generated **text** on the right side. Your task is to **annotate errors** in the text with respect to the data.

  There are six types of errors that you can mark in the generated text:

  1. <b><span style="background-color: #d6d0f7">NAME</span></b> (Incorrect named entity): This includes people, places, teams, and days of the week.
  2. <b><span style="background-color: #d8f7d0">NUMBER</span></b> (Incorrect number): It does not matter whether the number is spelled out or is in digits.
  3. <b><span style="background-color: #f0cfc9">WORD</span></b> (Incorrect word): A word which is not one of the above and is incorrect.
  4. <b><span style="background-color: #eacded">NOT_CHECKABLE</span></b> (Not checkable): A statement which can not be checked, either because the information is not available or because it is too time-consuming to check.
  5. <b><span style="background-color: #e3cac9">CONTEXT</span></b> (Context error): A phrase which causes an incorrect inference because of context or discourse.
  6. <b><span style="background-color: #cef3f7">OTHER</span></b> (Other): Any other type of mistake.

  You can annotate the errors by selecting the appropriate error category and dragging your mouse over the text, highlighting the error span.

  Once you think you have marked all the errors present in the text, click the **✅ Mark example as complete** button (you can still update the annotation later).

  You will be able to submit the annotations once they are all are marked as complete.
service: local
examples_per_batch: 5
final_message: Your annotations have been submitted.
flags: []
has_display_overlay: true
idle_time: 60
options: []
sort_order: shuffle-all
````

Comments:
- We used the preset `rotowire-gpt4o.yaml` that we exported from the LLM campaign. This automatically pre-filled the list of annotation span categories.
- As we are not comparing outputs from different systems, we selected `shuffle_all` to give each annotator a random subset of examples.
- We adapted the instructions for human annotators.
- We do not need to specify completion code in the final message (unlike when using a crowdsourcing service).

### Preview the campaign
To make sure we prepared everything correctly, we can view the annotation page using the Preview button:

<img src="img/tut43.png" width="100%" style="margin-bottom: 10px" alt="Preview" style="border: 1mm solid;">

Here, we see everything that an annotator will see all the way to submitting the annotations.

*💡 If you submit the annotations, make sure to delete them manually, as they will be saved as actual annotations (which makes them easier to inspect).*

### Sharing the campaign with the annotators
On the campaign detail page, we can see the page link, e.g.:

```
http://localhost:8890/annotate?campaign=rotowire-human&annotatorId=FILL_YOUR_NAME_HERE
```
This is the URL that we will send to the annotators.

We need to make sure that factgenie is running on an URL accesible to the annotators as well.

We also need to instruct the annotators to replace the `FILL_YOUR_NAME_HERE` placeholder with their identifier.

### Monitoring the annotators
Each annotator is assigned a batch of examples.

Until they submit the annotations (or until the `idle_time` elapsed), this batch cannot be assigned to any other annotator.

Once an annotator submits the annotations, their batch is marked as finished.

We can monitor the status of each batch on the campaign detail page:

<img src="img/tut44.png" width="100%" style="margin-bottom: 10px" alt="Overview" style="border: 1mm solid;">

### Viewing the results
Similarly to the LLM evaluation campaigns, we can immediately view the collected annotations on the Browse page.

Since we have collected annotations for the same set of outputs, we can now view the results side by side:

<img src="img/tut45.png" width="70%" style="margin-bottom: 10px" alt="Overview" style="border: 1mm solid;">

We can also use the Analysis page to view statistics of the annotations, which we plan to describe in the next tutorial.

Now go and start annotating with factgenie yourselves! 🌈