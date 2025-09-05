# cursor-context-engineering-guide

- When starting work on an existing repository, first use a model like `gpt-5-high` and give it this prompt. This will take a long amount of time and generate this `project-context.md` then you can review it and change stuff you want. **Keep in mind not to use a model like claude sonnet here, it will actually turn out to be too expensive for this. gpt-5-high works best**
  ```txt
  You're in my project's folder. I want you to go through everything, all code files, config files, docs, tests, everything that constitutes this project.
  Then I want you to create a new document called `project-context.md` in `context_for_ai` folder. If this document already exists, read the document thoroughly, and from your exploration of the project, make any updates if needed.
  It's possible that the document may be outdated.

  This file will be the entrypoint for any AI Coding agent to look at while starting work on this project.
  Sometimes human engineers will also use this as a reference so keep it true to the project.
  This file should include both technical and non technical contexts of the project. What is the project, how can one use it, what is it's purpose, what is the user flow,
  how is the project structured, what do all code files do or supposed to do, important code snippets, technical infrastructure, how can one run it locally, any deployment details,
  and stuff like that. This should be a comprehensive document summarizing everything. There will be rolling updates to this file as coding agents or engineers keep working on the project.
  This document doesn't need to maintain history of the changes, just the latest state of the project.
  ```
  - After this is done, start a new chat as all this already would've taken up a lot of the context window.

- When starting work on an existing repo which already has a `project-context.md` file present.
  - If it's outdated, rerun the above command to update it. I rerun it sometimes even if I'm a little unsure whether this is up to date or not
  - If it's up to date, use this prompt to start work on a feature. Make sure you tag any relevant files (or drag and drop into chat window)
    ```
    To get a complete understanding of my project, read this properly @context_for_ai/project-context.md. 

    I want to work on a new feature in this project.
    ----DESCRIBE YOUR FEATURE, IN DETAIL IF POSSIBLE, MORE THE CONTEXT, BETTER THE RESULTS---

    After going through the project context document, and thinking through the feature requirement, create a new .md file
    which will contain the implementation plan and tasklist regarding this requirement. Make sure also to include a testing plan inside this file.
    While naming this new .md file, use `05_09_2025_` as a prefix for the file name, and keep it inside the `context_for_ai` folder.

    If you have any doubts, confirmations to take from me, ask me and I'll answer all your doubts, and confirm things, then you can proceed to creating the plan.
    ```
  - This will ask doubts if needed, you provide responses to those doubts, and let it create the implementation plan. Then review it and make changes.
  - After this is done, start a new chat as all this already would've taken up a lot of the context window.

- When you have a `project-context.md` file and an implementation plan + task list.
  ```
  To get a complete understanding of my project, read this properly @context_for_ai/project-context.md.

  I want to work on a new feature in this project, and we created this implementation plan describing the requirement in detail @context_for_ai/YOUR_IMPLEMENTATION_PLAN_DOCUMENT.md.

  Start work on this.
  ```

- There is a small progress circle near the chat window which shows how much % of your context window is filled up. Try to keep that under 50%. If something is exceeding that, try one step of compaction where you ask the model to summarize everything done till now into a document which another AI agent will pick up from and then start a new chat.

- For things that require terminal commands, `claude-4-sonnet` works best. Best is to let claude run commands, see the output, and iterate. You only need to jump in when absolutely needed but you do need to keep an eye on what commands is the model executing. Some example prompts below
  ```
  There is some issue with my SQS queue that's deployed to my AWS. This is the ARN of the queue QUEUE_ARN_HERE. Use terminal commands to investigate what's happening.
  I have aws cli setup. Make sure to use this aws profile `YOUR_PROFILE_NAME` and this region `ap-south-1`.
  Do not make any changes to the infra, you can only read and investigate. Always take permission from me before deciding to make changes to the infrastructure.
  ```

  ```
  While running this python script @YOUR_SCRIPT.py, I get this error `YOUR ERROR`. What is the issue?
  You can try running it yourself. cd into SOME_DIRECTORY, activate the virtual environment, and try running the script.
  Fix any issues that you make see.
  ```

  ```
  When I start my local webapp server, I get this error. `YOUR ERROR HERE`.
  I do these steps to start the server, try them and see what's the issue.
  Keep in mind that you might not be able to get an exit code once you start the server, so make sure you run it in such a way that server starts,
  your terminal exits gracefully, and you have a means of reading the logs of that server in a seperate terminal command.
  ```

  ```
  Read @project_context.md file to understand everything. This is the feature we've built `FEATURE_PLAN.md`. I want you to test out the api endpoints and all edges cases
  using curl terminal commands. The backend is running on port 5000 and the other service is running on 5001. 
  ```

- For these terminal stuff, sometimes model doesn't get an exit code from the terminal command so it just stays stuck there waiting for terminal to exit. In those cases, clicking the terminal window and pressing `q` or `ctrl c` usually works. 
