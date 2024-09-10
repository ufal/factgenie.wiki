
# Crowdsourcing Annotations

For collecting the annotations from human crowd workers, you typically need to:
- prepare **user-friendly web interface** for collecting the annotations,
- **monitor the progress** of the crowdworkers.

👉️ With factgenie, you won't need to spend almost any time with any of these!

<img src="img/human_eval_scheme.png" width="100%" style="margin-bottom: 10px" alt="Main screen" />




Currently, factgenie can easily integrate into the workflow of [Prolific.com](https://prolific.com). We [plan to support other crowdsourcing services](https://github.com/kasnerz/factgenie/issues/18) in the future.


---
❗️ **Important:** you should password-protect the application when you are running a human evaluation campaign so that annotators cannot access other pages. 

To enable authentication for all the pages except for the annotation page, go to `factgenie/config.yml` and set:
 - `login.active: true`
 - `login.username: YOUR_USERNAME`
 - `login.password: YOUR_PASSWORD`

See the section Configuration file on the [Setup page](../wiki/01-Setup) for more information.


---

## 👨‍💼 Setting up a crowsourcing campaign

You can easily set up a new crowsourcing campaign through the web interface:


1. Go to `/crowdsourcing` and click on **New campaign**.
2. Insert a unique campaign ID .
3. Configure the crowdsourcing campaign.
4. Select the datasets and splits you want to annotate.

Let us now look into the steps 3 and 4 in more details.

### 🛠️ Configuring the campaign

The fields you need to configure are the following:
- **Annotator instructions**: The instructions that will be shown to the annotators. You can use Markdown syntax here.
- **Show overlay**: Whether to show an introductory message with the instructions.
- **Annotator prompt**: The message shown right before the annotated text, such as "Please annotate all the errors in the text:"
- **Final message**: The message shown after the annotator has submitted the annotations. You can use Markdown syntax here. You should include the completion code here. [Here](https://researcher-help.prolific.com/hc/en-gb/articles/360009223173-Data-collection#h_01HDJXW21T4R05T9YTD10GKMXY) you can find a detailed guide for Prolific.
- **Examples per batch**: The number of examples each annotator will see.
- **Annotation granularity**: The smallest unit annotators can annotate (words / characters).
- **Shuffle  outputs**: How to shuffle outputs before batching:   
  - `dataset-level`: shuffles all the outputs in the dataset,
  - `example-level`: shuffles the outputs for each example, keeping the order of examples.
- **Idle time (minutes)**: The time after which an unfinished example can be re-assigned to a new annotator.
- **Annotation categories**: The categories you want the annotators to annotate along with the corresponding colors.
- **Flags (advanced)**: Additional information that you can collect from the annotators for each example. Each flag will be displayed as a checkbox.

### 📚️ Configuring the data
In the next step, you can select the datasets and splits you want to annotate.

Note that for make the selection process easier, we use a cartesian product of the selected datasets, splits, and model outputs (existing combinations only).

You can check the selected combinations in the box below.

After the campaign is created, the selected examples will be listed in `factgenie/annotations/<campaign-id>/db.csv`. You can edit this file before starting the campaign if you wish to customize the data selection further.

### 📜 Preparing the instructions
After the campaign is created, it should appear in the list:

<img src="img/list.png" width="100%" style="margin-bottom: 10px" alt="Main screen" />


**However, the campaign is not ready yet:** you first need to customize the page with instructions.


To customize the annotation page, go to `factgenie/templates/campaigns/<your_campaign_id>` and modify the `annotate.html` file. 

You will typically need to write custom instructions for the crowd workers, include Javascript libraries necessary for rendering your inputs, or write custom Javascript code.

You can get inspired by the [instructions for the example campaign](https://github.com/kasnerz/factgenie/blob/714d79e0c9c8d815a0c38912db3d42a836e358e0/factgenie/templates/campaigns/quintd1-human/instructions.html) in `factgenie/templates/campaigns/`.


<img src="img/page.png" width="100%" style="display: flex; margin: auto;" alt="Main screen" />


### 👁️‍🗨️ Preview the page
You can now preview the annotation page by clicking on the 👁️‍🗨️ icon. If a crowd worker opens this page, the corresponding batch of examples will be assigned to them.

Submit the annotations from the Preview page (and delete the resulting files) to ensure that everything works from your point of view.


Since we are using the dummy `PROLIFIC_PID` parameter (`test`), we can preview the page and submit annotations without having this particular batch assigned.

## 👥 Running the crowdsourcing campaign
For running the campaign, you need to run the **server with a public URL** so that it is accessible to the crowdworkers (for example through the server of your institution).

You may need to set the `host_prefix` to make factgenie work behind a reverse proxy. See the section Configuration file on the [Setup page](../wiki/01-Setup) for more information.


Once factgenie is running, you can get the link for the crowdsourcing page in the campaign detail page. Use this URL when setting up the campaign on the crowdsourcing service.

On the campaign detail page, you can also monitor how individual batches get assigned and completed.

You can immediately view the collected annotations on the `/browse` page. The annotations from each campaign can be selected in the drop-down menu above model outputs.

<img src="img/annot.png" width="60%" style="display: flex; margin: auto;" alt="Main screen" />

