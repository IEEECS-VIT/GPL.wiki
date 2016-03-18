GPL is built atop [Express](http://expressjs.com/), a lightweight and fast framework for Node.js, designed with a wide variety of applications in mind. Do checkout the project structure in order to gain better understanding.

Traditional database outfits like SQL and the like have been done away with in favour of the more contemporary [MongoDB](https://www.mongodb.org). This allows greater flexibility with the exact storage format, as MongoDB does not enforce a schema by default.

More information on the release cycle of GPL can be found [here] (https://github.com/IEEECS-VIT/GPL/releases).

Sno |  Directory | Remarks
:-: |    :-:     |  :-:   
 1  |[bin](https://github.com/IEEECS-VIT/GPL/tree/master/bin)|Holds the www application initiation script.
 2  |[database](https://github.com/IEEECS-VIT/GPL/tree/master/database)  |A collection of database operation modules. 
 3  |[public](https://github.com/IEEECS-VIT/GPL/tree/master/public)  |Static assets.
 4  |[routes](https://github.com/IEEECS-VIT/GPL/tree/master/routes) |A collection of request handlers.
 5  |[tests](https://github.com/IEEECS-VIT/GPL/tree/master/tests) |The test suite for GPL.
 6  |[utils](https://github.com/IEEECS-VIT/GPL/tree/master/utils) | Automation utility scripts. 
 7  |[views](https://github.com/IEEECS-VIT/GPL/tree/master/views)   |Front end layouts.
 8  |[worker](https://github.com/IEEECS-VIT/GPL/tree/master/worker) |Simulation related tasks.
 9  |[.codeclimate.yml](https://github.com/IEEECS-VIT/GPL/tree/master/.codeclimate.yml)|Denotes Codeclimate specification.
 10  |[.csslintrc](https://github.com/IEEECS-VIT/GPL/tree/master/.gitattributes)|Specifies CSSLint specification.
 11  |[.eslintignore](https://github.com/IEEECS-VIT/GPL/tree/master/.gitattributes)|Specifies files to be ignored from ESLint analysis.
 12  |[.eslintrc](https://github.com/IEEECS-VIT/GPL/tree/master/.gitattributes)|Specifies ESLint rules.
 13  |[.gitattributes](https://github.com/IEEECS-VIT/GPL/tree/master/.gitattributes)|Specifies file handling protocols.
 14  |[.gitignore](https://github.com/IEEECS-VIT/GPL/tree/master/.gitignore) |Specifies sensitive files to be excluded from the version control index.  
 15 |[app.js](https://github.com/IEEECS-VIT/GPL/tree/master/app.js) |Application bootstrapper, and middleware loader.
 16 |[LICENSE](https://github.com/IEEECS-VIT/GPL/tree/master/LICENSE)  |Self explanatory. 
 17 |[package.json](https://github.com/IEEECS-VIT/GPL/tree/master/package.json)|Specifies application metadata.
 18 |[Procfile](https://github.com/IEEECS-VIT/GPL/tree/master/Procfile) |Specifies application startup command.
 19 |[README.md](https://github.com/IEEECS-VIT/GPL/tree/master/README.md) |Brief setup instructions. 