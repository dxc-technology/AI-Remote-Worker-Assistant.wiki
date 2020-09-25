# Design
* The wireframe (Adobe) and prototype (HMTL) are in 2 different technologies. When we created the prototype, we had to translate the wireframe design into something that could be built using our HTML CSS templates. We need to provide the UX designer with the CSS templates, make sure that the wireframe is created using elements that match the template.
* The prototype was started before the GitHub repo was ready. We wasted some time merging existing code. We need to make sure the repo is the first thing created and that *all* work starts in the repo. The time saved in skipping this step will be wasted later on.
* Prototyping the user experience is the most important design document. It makes it easier to trim features and communicate scope. Almost every project should start with a clickable prototype or storyboard.

# Deploy
* It was really difficult getting Azure to host the Flask app as advertised. We need to investigate deployments and see which combinations of technologies and platforms actually work together. We need an extra day to look for a combination of deployment tech that works with our *hello world* application
* Based on the results of the above, we need an automated action for creating a cloud-based web app deploying a Flask app to it. We need to test it for different variations of app functionality and deployment.