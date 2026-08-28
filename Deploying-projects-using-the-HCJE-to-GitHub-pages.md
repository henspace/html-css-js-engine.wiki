Assuming you have installed the HCJE as a submodule, see [Getting started](getting-started), you can can easily deploy your project to [GitHub Pages](https://docs.github.com/en/pages). To do this there are two approaches.

# Building locally then committing the build

The first approach is to build everything on your local machine and then commit the built site to GitHub.

1. Change the *outputDir* in your *build-config.json* file to *./docs*.
1. Following the GitHub instructions and select *Branch* for your publishing source and *docs* as the folder. Refer to the [Publish from a branch](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-from-a-branch) documentation.
1. Build your project on your local machine.
1. Commit to GitHub making sure your *docs* folder is included in the commit.

# Building on GitHub

The alternative approach is to build the files on GitHub. These means you don't have to commit the build files each time.

1. Ensure the *outputDir* in your *build-config.json* file is set to  *./build*.
1. **Copy** the *.github/workflow/* folder from the HCJE *resources_for_submodule_users* into the root of your project.
1. Make sure you do not include your local *build* folder when you commit your changes. The build is going to take place on GitHub.
1. Follow the instructions for [Publishing with a custom workflow](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-with-a-custom-github-actions-workflow). You can skip the suggested workflow templates as there is already a template in the *.github/workflow/* folder.
