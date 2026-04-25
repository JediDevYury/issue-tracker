## What models are good for?
### Opus 4.7
When a task needs deep reasoning: the answer isn't just in the code.

Problem with hidden causes 

A failure that makes no sense logically.
The cause can be multiple layers.

Hard design choices

Several requirements conflict, you need an approach that satisfies all.

### Sonnet 4.6
Everyday engineering problems.

Build a feature, fix a bug, refactor a module, add a test.

Understanding what's happening.

Following cause and effect through the codebase to explain what's happening.

### Haiku 4.5

When a task has no real decisions, just steps to execute.

Mechanical work

Find, list, reformat, rename, extract, summarize. No judgement required.

Following simple steps

Task where the steps are already written out. The model only has to execute, not decide.


### Usefull

/advisor
/fewer-permissions-prompts
/usage
/reload-plugins


#### Skills
Add disable-model-invocation: true to prevent Claude from triggering it automatically.
user-invocable	No	Set to false to hide from the / menu. Use for background knowledge users shouldn’t invoke directly. Default: true.
