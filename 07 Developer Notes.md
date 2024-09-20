# Developer Notes

Here, we will add notes that will help you to make meaningful contributions to factgenie.


## 🧑‍💻 Contributing
Please, report any bugs or enhancement ideas to [Github issues](https://github.com/kasnerz/factgenie/issues) with appropriate tags.

If you wish to implement your own change, please **fork the repository** and make a pull request.

## ⚫️ Code style
We use `black` for code formatting. You can install it with `pip install black` and run it with `black .` in the root directory of the repository.

Black can be also integrated into your IDE. For example, in VS Code, you can install the [Black formatter extension](https://marketplace.visualstudio.com/items?itemName=ms-python.black-formatter) and set the following configuration in your `settings.json`:
```json
{
    "python.formatting.provider": "black",
    "editor.formatOnSave": true,
}
```

## 📦️ Handling large files
Please, do not to commit any large files directly in the factgenie repository: use `git lfs` instead.

We currently use `git lfs` for storing the demo video of the framework.

Links to `git lfs` documentation:
   - [Git LFS configuration](https://docs.github.com/en/repositories/working-with-files/managing-large-files/configuring-git-large-file-storage)
   - [Moving a large file from git to git lfs](https://docs.github.com/en/repositories/working-with-files/managing-large-files/moving-a-file-in-your-repository-to-git-large-file-storage)
   - [Does every user need to use git lfs (no)](https://github.com/git-lfs/git-lfs/discussions/4644)
