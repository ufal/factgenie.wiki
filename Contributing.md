# Contributing

Here, we will add notes that will help you to make meaningful contributions to factgenie.

## 🔊 Join us on Slack

If you want to get a quick feedback or actively participate in development of factgenie, join our public **Slack workspace**:

<a href="https://join.slack.com/t/factgenie/shared_invite/zt-2u180yy81-3zCR7mt8EOy55cxA5zhKyQ"><img width="150px" alt="Join us on Slack" src="./img/slack.png"></a>

## 👷 As a user

We hope that you find factgenie useful! With your feedback, we can make it even better.

### 🪲 Report issues
Please, report any bugs or enhancement ideas to [Github issues](https://github.com/kasnerz/factgenie/issues) with appropriate tags.

### 👏 Spread the word
You can help us immensely by:
- using factgenie for your experiments,
- recommending factgenie to your friends and colleagues,
- sharing factgenie on social media.


### 💬 Cite us
If you use factgenie for your experiments, please cite our [INLG 2024 System Demonstrations paper](https://aclanthology.org/2024.inlg-demos.5/).



## 👨‍💻 As a developer

### 🤝 Help us!
We are developing factgenie in a small team of people along with many other ongoing projects. Sadly, that means that we can put only a limited amount of energy into ongoing factgenie development.

If you are a developer that can help us with making factgenie better, you are thus welcome aboard!

### 🗳️ Add resources
The simplest way you can help is by adding external resources: datasets, model outputs, and annotations that are available in factgenie for download.

These resources show users what is possible in factgenie and provide a stepping stone for their own projects. In some cases, the users may use your resources for their own experiments directly.

*💡 Please, read the [Data Management](./Data-Management) page first to understand the concepts mentioned here.*

To add a resource, you need to:
- Write a custom dataset loader.
- On top of the required methods, also implement the `download()` method that downloads the dataset (optionally along with model outputs and annotations) from an external source.
  - See `loaders/dataset.py` and existing loaders for more details.
- Add your dataset to `datasets.yml`.
- Make a pull request (see below).

### 🛠️ Solve issues
We welcome any pull requests solving the open issues in our [issue tracker](https://github.com/kasnerz/factgenie/issues)!

### 🧪 How to push your changes
If you wish to integrate your change into factgenie, please **fork the repository** and make a pull request.

Here is a step-by-step guide:
1. **Fork the repository**: Click the "Fork" button at the top right of the repository page.
2. **Clone your fork**: 
    ```sh
    git clone https://github.com/your-username/factgenie.git
    ```
3. **Create a branch**: 
    ```sh
    git checkout -b your-branch-name
    ```
4. **Make your changes**: Implement your feature or bug fix.
5. **Commit your changes**: 
    ```sh
    git commit -m "Description of your changes"
    ```
6. **Push to your fork**: 
    ```sh
    git push origin your-branch-name
    ```
7. **Create a Pull Request**: Go to the original repository and click "New Pull Request".


We will try to review and merge your pull request as soon as possible.

### ⚫️ Code style
We use [black](https://github.com/psf/black) for code formatting. You can install it with `pip install black` and run it with `black .` in the root directory of the repository.

Black can be also integrated into your IDE. For example, in VS Code, you can install the [Black formatter extension](https://marketplace.visualstudio.com/items?itemName=ms-python.black-formatter) and set the following configuration in your `settings.json`:
```json
{
    "python.formatting.provider": "black",
    "editor.formatOnSave": true,
}
```

Note that we are using the line length of 120 characters, as noted in `pyproject.toml`:
```yaml
[tool.black]
line-length = 120

```

### 📦️ Handling large files
Please, do not to commit any large files directly in the factgenie repository: use `git lfs` instead.

We currently use `git lfs` for storing the demo video of the framework.

Links to `git lfs` documentation:
   - [Git LFS configuration](https://docs.github.com/en/repositories/working-with-files/managing-large-files/configuring-git-large-file-storage)
   - [Moving a large file from git to git lfs](https://docs.github.com/en/repositories/working-with-files/managing-large-files/moving-a-file-in-your-repository-to-git-large-file-storage)
   - [Does every user need to use git lfs (no)](https://github.com/git-lfs/git-lfs/discussions/4644)
