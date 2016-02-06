# Automation:
* During the course of regular workflow, you may encounter tasks that need to be performed on a periodic basis, such as testing, database cleanup, and code refactoring, static asset compression. 

* Identify automated alternatives to all such tasks, keeping all your focus directed toward the core segment of project work itself. For instance, database cleanup scenarios can be identified and automated with `JS` scripts. Add all such scripts to the folder `utils`, and add the run time command for these tasks to the `scripts` key in [package.json](https://github.com/IEEECS-VIT/GPL/blob/master/package.json#L12).

* In extension to the point above, run the above scripts with `npm run scriptName`.

* Similarly, commentary may be scraped from any standard source and appended to the [commentary archive](https://github.com/IEEECS-VIT/GPL/tree/master/utils/commentary).

* The same applies to testing, so do have a look at [Mocha.js](https://mochajs.org/) for more details. Only bypass test failures if you know precisely what you are doing, consult with your project lead regarding the same.

# Code health:

* Maintain regular checks of website status (even this can and should be automated).

# Tests:
The following realms need attention within the scope of tests:

* Route request handlers.

* Database calls.

* Front end render operations.

* **Simulation**

# Optimization:
Remember, there is nothing better than optimized code that gets the job done (Writing code in fewer lines is not necessarily an act of optimization). You will not only reduce the load on your servers, alleviating the need for additional machines, but keep your users happy as well.

More to follow in this space.

