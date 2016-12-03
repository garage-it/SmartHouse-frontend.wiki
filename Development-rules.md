Typescript Lints
----------------
All code must pass lint rules defined in the **[tslint.json](https://github.com/garage-it/SmartHouse-frontend/blob/master/tslint.json)** file and rules from **[codelyzer](https://www.npmjs.com/package/codelyzer)** library.

TDD
---
Development process is based on **T**est **D**riven **D**evelopment. This approach means test-first development where you write a test before you write the implementation.

**:exclamation:**For us, it's generally means that **no commits** are allowed without unit / integration tests covered the new functionality (*no excuses about adding them later*).

Usual process for adding new feature:

1. Create tests for new functionality;
2. Run all tests and see if the new tests fail;
3. Implement the task;
4. Run tests again and make sure they all passed;
5. Refactor code until it's perfect.

Review process
--------------
Usually when you are working on the task you have a choice to work:

* in the separate branch or
* clone the repository

And, then, create a pull request in the end to merge changes into the master.

Every pull request firstly must be reviewed inside the team. It must collect at least _**3**_ **[ninja](https://www.review.ninja/)** stars in general (usually, 2 stars from the team members and, at least, one star outside the team).