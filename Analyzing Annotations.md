# Analyzing Annotations

Once you collect the annotations, factgenie can help you with computing basic statistics over the annotation labels:

<img src="img/analysis_scheme.png" width="70%" style="margin-bottom: 20px" alt="Analysis scheme" />

You can find the tools for the analysis at `/analyze`:
<img src="img/analysis_page.png" width="100%" style="margin-bottom: 10px" alt="Analysis page" />


On the Analysis page, there are two main interfaces:
- Individual statistics,
- Inter-annotator agreement.

## 📈 Individual statistics
This interface provides statistics about a single annotation  campaign.

<img src="img/analysis_table.png" width="100%" style="margin-bottom: 20px" alt="Analysis table" />

In the table, we can find the following columns:

- **Dataset, split, setup**: The source of the corresponding inputs (see [terminology](./Data-Management)).
- **Category**: The annotation span category label.
- **Ex. annotated**: The number of examples annotated within the campaign.
- **Count**: The total number of label occurences within annotated examples.
- **Avg. per ex.**: The average number of label occurences within annotated examples (=Count / Ex. annotated).
- **Prevalence**: A ratio of outputs containing the label (0 to 1 range).
  
The statistics are provided in full detail and also grouped by various aspects (label categories, setups, datasets).

Note that the page with individual statistics for each campaign can be also opened using the "View statistics" button on the campaign detail page.

<img src="img/analysis_view.png" width="50%" style="margin-bottom: 10px" alt="Analysis view" />

## ⚖️ Inter-annotator agreement

This interface provides a way to compute inter-annotator agreement among span labels in pairs of campaigns:

<img src="img/analysis_inter.png" width="100%" style="margin-bottom: 20px" alt="Analysis inter-annotator agreement" />

To provide you better control over the results, we do not compute the inter-annotator agreement (IAA) directly in factgenie.

Instead, the process is the following:

1. **Select here the campaign(s)** you want to compute IAA for.
2. **Download the files with pre-computed data** for the selected campaigns.
3. Use a tool of your choice to **compute the IAA yourself**.

For your convenience, we provide a 👉️ **[Jupyter notebook](https://github.com/ufal/factgenie/tree/main/factgenie/notebooks/inter_annotator_agreement.ipynb)** 👈️ showing how you can compute the **[Pearson r coefficient](https://en.wikipedia.org/wiki/Pearson_correlation_coefficient)** (dataset-level and example-level error count correlations) along with the **[γ (Gamma) score](https://pygamma-agreement.readthedocs.io/en/latest/index.html)** (fine-grained score based on span alignment) using the files exported from factgenie.