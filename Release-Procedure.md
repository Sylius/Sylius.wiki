# Sylius Release Procedure

To release a new version of Sylius, one must complet the following steps:

* Make sure to merge all pending bug fixes, which are ready to be included in the release;
* Make sure that ``UPDATE.md`` contains the most important upgrade instructions;
* Make sure that ``CHANGELOG.md`` contains the most significant changes; 
* Run the subtree split and verify that all repos have been successfully updated;
* Verify that Sylius-Standard is ready;
* Tag the main application, bundles and components using the ``tag.sh`` script
* Push the tags upstream;
* Run the subtree split again;
* Tag the Sylius-Standard release;
* Update branch aliases on all ``composer.json`` files;
* Merge all relevant documentation PRs;
* Publish the blog post;
* Spread the news!