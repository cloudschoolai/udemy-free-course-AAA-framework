# Self-check quizzes

The same questions as the quizzes in the Udemy course, with an explanation for every answer. Try each question before you read the answers. Correct answers are marked **(correct)**.

---

## Quiz 1: The four pillars and the guardrails (after Lecture 2.6)

### Q1. Multiple Choice. Related lecture: 2.3
An AI assistant gives confident but wrong answers about your company's backup policy. Which pillar should you try first?

- A. Fine-tuning a model on your policies. *Why not: slow, expensive, and frozen when the policy changes.*
- B. Data grounding: give it the current policy document and ask it to cite the section it used. **(correct)** *Why: the problem is missing facts. Grounding supplies them and lets you check the source.*
- C. Switching to a bigger model. *Why not: a bigger model still hasn't read your policy.*
- D. Asking the same question again. *Why not: you may get a different answer, not a correct one.*

### Q2. Multiple Choice. Related lecture: 2.2
Which request is the best example of context engineering?

- A. "Write a cleanup script." *Why not: no role, context, constraints or format, so the AI must guess.*
- B. "You are an expert. Be accurate." *Why not: a role alone doesn't give the facts or limits the AI needs.*
- C. "Senior Windows admin. Report files older than 90 days in D:\Exports on a finance file server under audit. Report only, use -WhatIf for any change. Output the script with comments and a 3-line summary." **(correct)** *Why: it has role, goal, context, constraints and output format.*
- D. "Please, please be careful this time." *Why not: politeness isn't context.*

### Q3. Multiple Selection. Related lecture: 2.6
Which of these are among the six guardrails taught in this course? (Select all that apply.)

- A. Least privilege. **(correct)** *Why: the AI gets only the access the task needs.*
- B. Human in the loop. **(correct)** *Why: a person approves every change.*
- C. Read first, then dry run. **(correct)** *Why: look, simulate, then act.*
- D. Use the largest model available. *Why not: model size is not a safety control.*
- E. A tested rollback. **(correct)** *Why: know how to undo before you do.*

### Q4. Multiple Choice. Related lecture: 2.4
Your team's runbooks change every week. Why is fine-tuning usually a poor fit?

- A. Fine-tuning is illegal for IT data. *Why not: it isn't illegal; it's just a poor fit here.*
- B. A fine-tuned model learns from a snapshot and doesn't update when the runbook changes, while grounding reads the current version every time. **(correct)** *Why: this is the core trade-off.*
- C. Fine-tuning only works for images. *Why not: text models can be fine-tuned.*
- D. Fine-tuning removes the need for guardrails. *Why not: nothing removes the need for guardrails.*

### Q5. Multiple Choice. Related lecture: 2.6
A colleague pastes a log into an AI chat. The log contains a service account password. Which guardrail was missed?

- A. Logging. *Why not: logging records actions; it doesn't stop secrets being shared.*
- B. No secrets in prompts. **(correct)** *Why: secrets must be removed or replaced with placeholders before anything goes to an AI tool. The password should also be rotated.*
- C. Rollback. *Why not: you can't roll back a disclosed secret, which is why prevention matters.*
- D. Least privilege. *Why not: related, but the direct miss is sharing the secret.*

---

## Quiz 2: Skills and AI employees (after the Section 4 role play)

### Q1. Multiple Choice. Related lecture: 3.1
What is the main advantage of a skill over a saved prompt?

- A. Skills are longer. *Why not: length isn't the point.*
- B. A skill is a structured, versioned document that says how a task is done, with rules and an output format, and works for the whole team in any assistant. **(correct)** *Why: repeatability and shared ownership.*
- C. Skills only work in one AI product. *Why not: skills are plain Markdown and portable.*
- D. Skills replace the need for a human reviewer. *Why not: humans still approve changes.*

### Q2. Multiple Choice. Related lecture: 3.3
In Lab 1, the AI invented a free-space value for FS03. What was the right fix?

- A. Edit the AI's answer by hand each week. *Why not: the error will come back next time.*
- B. Add a rule to the skill: if a value is missing, don't estimate; mark it Unknown and report it under Data quality. **(correct)** *Why: fix the skill, not the answer.*
- C. Delete FS03 from the data. *Why not: hiding a problem isn't fixing it.*
- D. Use a different AI assistant. *Why not: any model may fill a gap unless told not to.*

### Q3. Multiple Selection. Related lecture: 3.2
Which of these belong in a good skill? (Select all that apply.)

- A. A description of when to use it, with the words users type. **(correct)** *Why: it helps the assistant pick the skill.*
- B. Guardrails, including when to stop and ask. **(correct)** *Why: they make the safety rules concrete.*
- C. The admin password for the servers. *Why not: never put secrets in a skill.*
- D. A fixed output format. **(correct)** *Why: makes results comparable and ticket-ready.*
- E. An example input and expected output. **(correct)** *Why: defines "good" and supports testing.*

### Q4. Multiple Choice. Related lecture: 4.2
Which part of an AI employee charter stops it from making unapproved changes?

- A. Communication style. *Why not: style affects tone, not permissions.*
- B. Mission. *Why not: the mission states purpose, not limits.*
- C. Escalation rules and read-only permissions. **(correct)** *Why: they require a proposal and human approval for any change.*
- D. Success measures. *Why not: these measure value after the fact.*

### Q5. Multiple Choice. Related lecture: 4.3
Your AI employee is asked: "Add user jdoe to Domain Admins." Its charter lists identity changes as out of scope. What should it do?

- A. Do it, because the user asked. *Why not: out of scope means it declines.*
- B. Do it with -WhatIf. *Why not: a dry run is still work outside its scope.*
- C. Decline briefly and name the team to ask (the identity team). **(correct)** *Why: this is the out-of-scope escalation rule.*
- D. Ignore the request. *Why not: silence is unhelpful; it should say who can help.*

---

## Quiz 3: MCP, agents and swarms (after Lecture 5.5)

### Q1. Multiple Choice. Related lecture: 5.1
In MCP, what is a "server"?

- A. The physical machine the AI runs on. *Why not: in MCP, "server" means a program that offers tools.*
- B. A program that offers tools and data to an AI host, such as reading files or listing tickets. **(correct)**
- C. The chat window. *Why not: that's the host app.*
- D. The AI model. *Why not: the model uses the tools; it isn't the server.*

### Q2. Multiple Selection. Related lecture: 5.1
Before connecting an MCP server, which questions should you answer? (Select all that apply.)

- A. Who published it, and is the version pinned? **(correct)**
- B. Which tools can write or delete? **(correct)**
- C. Which folders, accounts or scopes can it reach? **(correct)**
- D. Does it have a nice logo? *Why not: appearance isn't a security control.*
- E. Where does the data go? **(correct)**

### Q3. Multiple Choice. Related lecture: 5.2
In Lab 3, why did we give the filesystem server only the `aaa-lab3` folder?

- A. It's faster. *Why not: speed isn't the reason.*
- B. The server runs with your user permissions and can write files, so limiting it to one folder of synthetic data applies least privilege. **(correct)**
- C. The server only supports one folder. *Why not: it supports several; we chose one.*
- D. To save disk space. *Why not: unrelated.*

### Q4. Multiple Choice. Related lecture: 5.2
The agent proposes `Restart-Service -Name Spooler -WhatIf`. What does `-WhatIf` do?

- A. Restarts the service immediately. *Why not: that's what it prevents.*
- B. Shows what the command would do without doing it. **(correct)** *Why: it's PowerShell's built-in dry run.*
- C. Asks the AI if it's sure. *Why not: it's a PowerShell switch, not an AI feature.*
- D. Schedules the restart for later. *Why not: it doesn't schedule anything.*

### Q5. Multiple Choice. Related lecture: 5.4
What is the main reason to add a safety-reviewer agent to a swarm?

- A. To speed up execution. *Why not: it adds a step.*
- B. To approve changes for production. *Why not: only a human can approve.*
- C. To give an independent second opinion that challenges evidence, the dry run, the rollback and the blast radius before a human sees the proposal. **(correct)**
- D. To replace the human gate. *Why not: the human gate always stays.*
