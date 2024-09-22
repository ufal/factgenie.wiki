# Generating outputs
As described on the [Data Management](./02-Data-Management) page, we generally assume that you have externally generated model outputs.

However, factgenie also enables you to **generate the outputs** for your datasets without leaving the web interface!

<img src="img/llm_gen_scheme.png" width="100%" style="margin-bottom: 10px" alt="LLM generation" />


Generating the outputs is based on prompting LLMs through an API. It is therefore very similar to the process of 🤖 [gathering LLM annotations](./03-LLM-Annotations), to which we point for more details.


## 🚦 Setting up an LLM generation campaign
Setting up the generation campaign is analogous to the evaluation campaign:

1. Go to `/llm_campaign?mode=llm_gen` and click on **New LLM campaign**.
2. Insert a unique campaign ID .
3. Configure the LLM generator.
4. Select the datasets and splits you want to annotate.

### 🛠️ Configuring the LLM generation model
Compared to the evaluation campaign, there is the following extra field in the configuration dialog:
- **Start with**: A string that the model needs to use at the beginning of its generated text.
  - This can be used, e.g., for easier parsing of the model outputs by prefixing them with `Here is the answer:\n"` and stripping the final quote.

You will not find here the *Annotation categories* as they are not needed for generation.


#### 💬 Configuring the prompt
For including the input data in the prompt, use the `{data}` placeholder.

❗️Make sure you escape **other curly braces** (using ``{{`` and ``}}``) in the prompt to prevent errors with string formatting.


The model outputs are received as a plain text, so you do not need to provide any specific instructions in the prompt.

## 🤖 Running a LLM generation campaign

You can find (and customize) the campaign files in `factgenie/generations/<llm-eval-id>`.

Note the **/generations** directory is used here, as opposed to the **/annotations** directory used for the annotation campaigns.

You can see the generated outputs immediately on the campaign detail page:

<img src="img/llm_gen_detail.png" width="80%" style="margin-bottom: 10px" alt="LLM generation detail" />

## ▶️ Exporting generated outputs
The generated outputs **do not** automatically appear in the Browse page or among model outputs.

To export the outputs from the campaign, wait until the campaign is finished and then click on **Export as model outputs**:

<img src="img/llm_gen_export.png" width="50%" style="margin-bottom: 10px" alt="LLM generation detail" />

After filling the setup name, factgenie converts the campaign outputs into full-featured model outputs that can be viewed and managed:

<img src="img/llm_gen_output.png" width="60%" style="margin-bottom: 10px" alt="LLM generation output" />


## 💻 Command line interface
Alternatively, you can run a generation campaign from the command line using `factgenie run-llm-campaign`.

First, make sure that you prepared a `.yaml` configuration file in `factgenie/config/llm-gen` with corresponding parameters.

Then run the following command:

```bash
factgenie run-llm-campaign \
  --mode llm_gen \
  --campaign_id "campaign_id" \
  --dataset_id "dataset_id" \
  --split "split" \
  --llm_metric_config "config_file_name"
  [--overwrite]
```

Example:
```bash
factgenie run-llm-campaign --mode llm_gen --campaign_id llm-gen-test --dataset_id quintd1-ice_hockey --split test --setup_id llama2 --llm_metric_config ollama-d2t.yaml
```

If you use the `--overwrite` flag, any campaign with the existing `campaign_id` will be removed first.