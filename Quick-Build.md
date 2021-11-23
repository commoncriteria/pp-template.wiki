To provide authors quicker and better feedback on the CI/CD github workflows, a new workflow has been created: The "Quick_Build" workflow. 
The QuickBuild workflow is a work in progress, so there might be mistakes and fixes in the future.

## Steps:
### gh-pages
QuickBuild requires that your project's gh-pages is turned on.
To do this open your project's "Settings" and select "Pages" from the menu on the left.
Make sure that the "Source" branch is set to "gh-pages". 

### badges branch
QuickBuild requires that your project have a "badges" branch.
Make a fresh clone of your project and follow the directions listed 
[here](https://github.com/emibcn/badge-action#commit-the-changes-to-dedicated-branch).
Feel free to delete this local copy when you're finished.

### Workflow
Now that you have your two new branchs, you can get the QuickBuild workflow.
The easiest ways is probably to save 
[the gpcp QuickBuild workflow](https://raw.githubusercontent.com/commoncriteria/gpcp/master/.github/workflows/quick_build.yml)
into your projects _.github/workflow_ directory.
After this you can click on your projects "Actions" tab and see QuickBuild in action.

### README
Now that your project has a QuickBuild Github Action it's time to show off the outputs.
The best place is probably in your project's README file.
The easiest way to do this is probably by copying the chunk of lines in the 
[GPCP's README](https://raw.githubusercontent.com/commoncriteria/gpcp/master/README.md
)
that are after the title and tailoring them to fit your project (i.e. Replace all 'gpcp' with your project's name).
