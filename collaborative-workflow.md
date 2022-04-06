# creating a task

In order to let your collaborators know what you're working on (and avoid doubling up on tasks) before you get working on any code, you'll create a new task by opening up a new "Issue" on the class repo's [Issues tab](https://github.com/net-art-and-cultures/net-artware-v3/issues). 

1. create a new "Issue" for your task, the "Title" should briefly communicate what you're working on, you can use the "comment" area to describe your task in more detail as well as any important notes your collaborators should know about (for example, files you might be editing and want to make sure no one else touches in the meantime)

# working on your task

2. open your local repo in your preferred editor to start working on your code.

### run the local server

Assuming you've already [setup your local project](project-setup), the next thing is to get started working on that task locally. In order to view your changes in the browser you'll need to run the local server.

3. open a terminal and navigate to your project's directory `cd path/to/local/project`, once there you can run the server `node server.js`. Then open a browser and request the app from the local server [http://localhost:8000](http://localhost:8000)

# pulling updates
### (downloading your collaborators contributions)

If there are updates on the class repo that you want to download and include into your local version so that it stays up to date with the progress made by the rest of the class, you can...

4. run `git pull upstream main`, which essentially means *"pull" all the most recent commits from the "main" branch of the remote repo named "upstream"*

You can do this at any point, but it's usually a good idea to pull changes from the class repo at least once before everytime you start on a new task.

### write in our coding style

When working on a shared code base with other developers, it's important to agree on a shared **code style**. A *"programming style, also known as code style, is a set of rules or guidelines used when writing the source code for a computer program. It is often claimed that following a particular programming style will help programmers read and understand source code conforming to the style, and help to avoid introducing errors."* ([wikipeida](https://en.wikipedia.org/wiki/Programming_style)) 

There are lots of opinions on the Internet regarding what the *best* JavaScript coding style is ([this article](https://codeburst.io/5-javascript-style-guides-including-airbnb-github-google-88cbc6b2b7aa) covers some of the more popular styles if you're curious). We'll be using the [StandardJS](https://standardjs.com/) coding style.

You can reference the most common [rules of this style here](https://standardjs.com/rules.html) but the easiest way to get acquainted with it is to install a [StandardJS plugin](https://standardjs.com/#are-there-text-editor-plugins) for your preferred editor. These plugins will insert red-marks in your code when there's a syntax error as well as whenever you're not conforming to the style.

5. Work on your code in your editor (conforming to our coding style), save your changes, then navigate back to the browser and refresh to request the newly saved changes. **NOTE** if you make changes to the app's [settings.json](https://github.com/net-art-and-cultures/net-artware-v3/blob/main/client-side/js/settings.json) your browser may have cached the old one, so you'll need to open a new tab to request this file separately: [http://localhost:8000/js/settings.json](http://localhost:8000/js/settings.json) (so that your browser caches the new settings) and then refresh the app's tab again.

### commit + push updates

Everytime you add new functionality to the app while working on your task (and have tested to make sure there aren't any bugs) you should create a new "commit" to the repo (a new notch in the timeline of the project's development history)

6. as your work locally, make sure to create clear `commit` messages that will make sense to your other collaborators. These should be brief, but clear.

7. The last thing you should always do after working on your task for a while (and presumably after having made a few commits as you worked) is to backup your progress to your forked repo on GitHub by `push`ing all the commits you made while working on your task.

# creating a pull request
### (submitting your completed task)

When you've completed your task, the first thing you want to do before submitting a pull request is check to make sure your code conforms to the StandardJS coding style, by running the following command in your terminal:

8. `npm run check-code-style`

If the coding style check returned an *ERR*, then fix it. Otherwise, if everything seems to be working just as you want it locally (without any bugs showing up in your web console) it's time to submit your contribution for review by creating a pull request.

9. Navigate to the [Pull Request](https://github.com/net-art-and-cultures/net-artware-v3/pulls) (PR) tab on either the class repo's page or your forked repo's page. Click on the green "New pull request" button and make sure the request is going *from* the main branch of your fork *into* the main branch of the class repo. The arrow icon between the two conveys the direction of the pull request. Give the pull request a name/title that matches the name/title of the task (ie Issue) you created in step 1.

Once the PR has been opened a page is created in the PR tab where a conversation about your contribution can take place. GitHub's PRs not only allow us to leave comments in markdown (similar to Issues), which is convenient for sharing code snippets as well as comments, but also enables you to reference lines of code from within the files being reviewed (like pull quotes). If I notice anything that needs addressing or changing before your contribution can be merged with the class repo I can start a "review" where I'll point out specific issues or requests including any bugs I find or any code which isn't conforming to the StandardJS coding style.

Once I've "merged" your PR into the class repo the task is considered "complete" the last thing you need to do is...

10. close the issue you created in step 1.

11. Lastly, before starting again from step 1, make sure your local repo is all up to date with any of your peers contributions by pulling any updates from the class repo, `git pull upstream main`
