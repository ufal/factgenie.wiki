
### 4) Annotate the outputs with LLMs

The `factgenie` uses [ollama](https://ollama.com/) to run local LLMs and [openai-python](https://github.com/openai/openai-python) API to OpenAI LLMs to gather annotations.




For setting up the LLMs for annotation, the `factgenie` needs just the `ollama` or `openai` URL to connect to.
For collecting the annotations from an LLM, you will first need to get access to one. The options we recommend are:

- [OpenAI API](https://openai.com/api/): After you create an account, set the `OPENAI_API_KEY` environment variable to your API key. Note that you will need to pay per token for the service.
- [Ollama](https://ollama.com): An open-source framework for running LLMs locally. After you start the model, create a config file in `factgenie/config/llm-eval` with the respective API URL (see `factgenie/llm-eval/config/ollama-llama3.yaml` for an example).

In general, you can integrate factgenie with any API that allows decoding responses as JSON (or any API as long as you can get a JSON by postprocessing the response).

You also need to customize the YAML configuration file in `factgenie/config/llm-eval` by setting the model prompt optionally along with the system message, model parameters, etc.
Keep in mind the prompt needs to **ask the model to produce JSON outputs in the following format**:
```
{
  "errors": [
    { 
      "text": [TEXT_SPAN],
      "type": [ANNOTATION_SPAN_CATEGORY]},
    ...
  ]
}
```
The provided examples should help you with setting up the prompt.

Once you have the configuration file ready, you should:
- Go to factgenie `/llm_eval` webpage.
- Click on **New LLM eval** and select the campaign identifier.
- In the **Data** section:
  - Select the datasets and splits you want to annotate. 
- In the **LLM config** section:
  - Select your customized configuration file.
- In the **Error categories** section:
  - Select the error categories you specified in the prompt.

Your eval should appear in the list:

<img src="factgenie/static/img/github/llm_eval.png" width="100%" style="margin-bottom: 10px" alt="Main screen" />

Now you need to go to the campaign details and run the evaluation. The annotated examples will be marked as `finished`:

<img src="factgenie/static/img/github/llm_eval_detail.png" width="70%" style="margin-bottom: 10px" alt="Main screen" />