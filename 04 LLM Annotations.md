
# LLM Annotations

Factgenie enables you to annotate spans in the generated outputs using LLMs queried via an API.

<img src="img/llm_eval_scheme.png" width="100%" style="margin-bottom: 10px" alt="Main screen" />


## ✨ LLM APIs
Currently, factgenie supports the following APIs:
- [OpenAI API](https://github.com/openai/openai-python) for querying proprietary OpenAI models,
- [Ollama API](https://ollama.com/) for querying models running locally.

You can also integrate factgenie with any API that allows decoding responses as JSON (or any API as long as you can get a JSON by postprocessing the response): see [factgenie/metrics.py](factgenie/metrics.py). We welcome your contributions!

## 🚦 Setting up LLM eval

You can easily set up a new LLM eval through the web interface:


1. Go to `/llm_eval` and click on **New LLM eval**.
2. Insert a unique campaign ID .
3. Select one of the existing configurations or create your custom one.
4. Select the datasets and splits you want to annotate.
5. Voilà, your campaign is ready!

Let us now look into the steps 3 and 4 in more details.

### 🛠️ Configuring LLM evaluator

The pre-defined YAML configurations for LLM campaigns are stored in [factgenie/config/llm-eval](factgenie/config/llm-eval). If you wish, you can edit these files manually, but anything can be also handled through the web interface.

The files contain initial configurations that can be modified when starting a new campaign.

The fields you need to configure are the following:
- `API`: One of the APIs defined in [factgenie/metrics.py](factgenie/metrics.py),
- `Model`: The model you are querying. For OpenAI API, this will be sent in the `model` argument.
- `Prompt template`: The prompt for the model. 
  - **IMPORTANT: see below for the instructions for setting up the prompt.**
- `System message`: For OpenAI API, this will be sent in the `system_message` parameter.
- `API URL`: For Ollama API, this is the API URL, e.g. http://my-server.com:11434/api/generate. The parameter is ignored for OpenAI API.
- `Model arguments`: Additional arguments for the model API.
- `Error categories`: The error categories you specified in the prompt (make sure you did that!). You can also customize the color coding of the error categories that will be later used in the web interface.
- `Extra arguments`: Additional arguments for the metric.

Here you can also save the configuration in a YAML file for the next time.

After creating the campaign, all the configuration parameters will be saved in the LLM evaluation campaign folder (`factgenie/annotations/<llm-eval-id>/metadata.json`).

#### 💬 Configuring prompt
It is important to set up the prompt for the model correctly so that you get accurate results from the LLM evaluator.

First, you will probably need to include the input data and the generated output in the prompt. For that, you can use the **placeholders**:
  - `{data}` for inserting the raw representation of the input data,
  - `{text}` for inserting the output text.
  
The placeholders will be replaced with the actual values for each example. Make sure you **double-escape any other curly brace** in our prompt to prevent errors.

We also need to parse the model response. Even though we force-decode JSON response with API parameters , you still need to **ask the model to produce JSON outputs in a specific format**:
  ```
  {
    "annotations": [
      { 
        "text": [TEXT_SPAN],
        "type": [ANNOTATION_SPAN_CATEGORY]
      },
      ...
    ]
  }
  ```

  where:
  -  `TEXT_SPAN` is the actual text snippet from the output.
  -  `ANNOTATION_SPAN_CATEGORY` is a number from the list of error categories (see below).


Note that we do not ask for indices since that would be unreliable, we perform forward string matching instead:
  - If we match the string in the output, we shift the initial position for matching the next string to the next character after the currently matched string.
  - If we do not match the string in the output, we ignore the annotation.

For instructing the model about the **annotation categories**, you can include a variant of the following snippet in the prompt (customized to your needs):

```
The value of "type" is one of {{0, 1, 2, 3}} based on the following list:
- 0: Incorrect fact: The fact in the text contradicts the data.
- 1: Not checkable: The fact in the text cannot be checked in the data.
- 2: Misleading: The fact in the text is misleading in the given context.
- 3: Other: The text is problematic for another reason, e.g. grammatically or stylistically incorrect, irrelevant, or repetitive.
```


The provided examples should help you with setting up the prompt.

### 📚️ Configuring data
In the next step, you can select the datasets and splits you want to annotate.

Note that for make the selection process easier, we select a cartesian product of the existing datasets, splits, and model outputs.

You will see the selected combinations in the box below.

After the campaign is created, the selected examples will be listed in `factgenie/annotations/<llm-eval-id>/db.csv`. You can edit this file before starting the campaign if you wish to customize the data selection further.

## 🤖 Running LLM eval
After the LLM evaluation campaign is created, it should appear in the list on the `/llm_eval` page:

<img src="img/llm_eval.png" width="100%" style="margin-bottom: 10px" alt="Main screen" />

Now you need to go to the campaign details and run the evaluation. The annotated examples will be marked as `finished`:

<img src="img/llm_eval_detail.png" width="70%" style="margin-bottom: 10px" alt="Main screen" />

You can view the annotations from the model as soon as they are received.