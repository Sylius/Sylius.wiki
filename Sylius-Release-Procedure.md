# Sylius Release Procedure

To release a new version of Sylius, one must follow these steps:

* Make sure to merge all pending bug fixes, which are ready to be included in the release.
* Make sure that UPDATE.md document contains upgrade information.
* Run the subtree split and verify that all repos have been successfully updated.
* Verify that Sylius-Standard is ready.
* Tag the main application, bundles and components. (use tag.sh script)
* Push the tags upstream.
* Run the subtree split again.
* Tag the Sylius-Standard release.
* Update the version names in the documentation to latest stable release.
* Publish the blog post.
* Spread the news!