You might be getting messages about CORS when trying to import Wiki pages. You might be wondering what is CORS and why is it standing in my way?

To cut the story short - CORS is there to protect YOU from malicious javascript. Browsers will not allow javascript to access different websites and do bad stuff in your name without you knowing about it. But that also means that if page is not configured to allow scripts from anywhere to access it even innocent calls might get blocked. And in that case nothing can be done on the script side.

You can check if you're really having CORS issues by following the steps here: [How to debug CORS request?](https://stackoverflow.com/questions/12173990/how-can-you-debug-a-cors-request-with-curl)

Currently you can use wiki source import for any wiki to avoid CORS issues. [Check out how to.](https://github.com/rlach/wiki-import/blob/master/README.md#wiki-source-import)