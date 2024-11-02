# Generating outputs
As described on the [Data Management](./02-Data-Management) page, we generally assume that you have externally generated model outputs.

However, factgenie also enables you to **generate the outputs** for your datasets without leaving the web interface!

<img src="img/llm_gen_scheme.png" width="100%" style="margin-bottom: 10px" alt="LLM generation" />


Generating the outputs is based on prompting LLMs through an API. It is therefore very similar to the process of 🤖 [gathering LLM annotations](./03-LLM-Annotations) to which we point for more details.


## 🚦 Setting up an LLM generation campaign
Setting up the generation campaign is analogous to the evaluation campaign:

1. Go to `/llm_campaign?mode=llm_gen` and click on **New LLM campaign**.
2. Insert a unique campaign ID .
3. Configure the LLM generator.
4. Select the datasets and splits you want to annotate.

### 🛠️ Configuring the LLM generation model
Compared to the evaluation campaign, there is only the following extra field in the configuration dialog:
- **Start with**: A string that the model needs to use at the beginning of its generated text.
  - This can be used, e.g., for easier parsing of the model outputs by prefixing them with `Here is the answer:\n"` and stripping the final quote.

On the contrary, you will not find here the *Annotation categories* as they are not needed for generation.


#### 💬 Configuring the prompt
For including the input data in the prompt, use the `{data}` placeholder.

The model outputs are received as a plain text, so you do not need to provide any specific instructions in the prompt.

## 🤖 Running a LLM generation campaign

You can find (and customize) the campaign files in `factgenie/generations/<llm-eval-id>`.

*💡 Note the **/generations** directory is used here, as opposed to the **/annotations** directory used for the annotation campaigns.*

You can see the generated outputs immediately on the campaign detail page:

<img src="img/llm_gen_detail.png" width="80%" style="margin-bottom: 10px" alt="LLM generation detail" />

## ▶️ Exporting generated outputs
The generated outputs **do not** automatically appear in the Browse page or among model outputs.

To export the outputs from the campaign, click on **Export as model outputs**:

<img src="img/llm_gen_export.png" width="50%" style="margin-bottom: 10px" alt="LLM generation detail" />

After filling the setup id, factgenie converts the campaign outputs into proper model outputs that can be viewed and managed:

<img src="img/llm_gen_output.png" width="60%" style="margin-bottom: 10px" alt="LLM generation output" />


## 💻 Command line interface
Alternatively, you can run a generation campaign from the command line using `factgenie run-llm-campaign`, see the page on [command line interface](./CLI).