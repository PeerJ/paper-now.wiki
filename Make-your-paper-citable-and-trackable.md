1. When your paper is ready, follow [GitHub's "Making Your Code Citable" instructions](https://guides.github.com/activities/citable-code/) to archive your repository in Zenodo and generate a DOI.
1. You probably want to change the import type to "Journal Article", select the [Creative Commons Attribution (CC-BY) licence](https://creativecommons.org/licenses/by/4.0/), and edit the list of authors to only include the real contributors to your paper. ![Metadata options in Zenodo](https://gist.githubusercontent.com/hubgit/d67787134af2cd46198c/raw/f73c0dca982840a0cb7461c55ad7a1335453086c/zenodo-screenshot.png)
1. Add the github.io URL of your paper to the "Related identifiers" section in Zenodo, so that mentions of this URL are included in the metrics: ![Zenodo related identifiers](https://gist.githubusercontent.com/hubgit/d67787134af2cd46198c/raw/235ef3b908548e5b3611475be2b95d6c0297be9c/related-identifiers.png).
1. Add your paper's new DOI to `_config.yml` in your repository.
1. After a while, metrics from [Altmetric](http://www.altmetric.com/) should appear in the sidebar of your paper: ![An example of article metrics](https://gist.githubusercontent.com/hubgit/d67787134af2cd46198c/raw/ac0b9f34a2d3a7c7e74335ef07c88c4a74dfadd1/metrics-screenshots.png)

## Notes

* This is an experiment - there may turn out to be a better way of doing this, allowing authors to deposit only the paper + data rather than the whole repository.
