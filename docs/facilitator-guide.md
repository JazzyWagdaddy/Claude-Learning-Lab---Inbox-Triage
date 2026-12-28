# Facilitator guide

The learning lab has three 15-minute sessions. This repository covers **Do it**.

| Session | Minutes | What happens |
|---|---|---|
| Learn it | 15 | Present the "Inbox Triage with Claude" deck, including the live demo |
| Do it | 15 | Learners run Parts 1 to 5 of this lab |
| Share it | 15 | Pairs compare rules, then report to the group |

In a one-hour slot, this leaves 15 minutes for arrival, setup problems, and questions.

## Do it: timing

| Clock | Part | What to say |
|---|---|---|
| 0:00 | 1 | "You are Jordan. It is 8:00 AM Tuesday. Turn your own email off for this chat." |
| 4:00 | 2 | "Open Handled first. Where is the renewal notice?" |
| 8:00 | 3 | "Claude did what you asked. What did you forget to ask?" |
| 12:00 | 4 | "Two of these emails are trouble. Find them." |
| 14:00 | 5 | "Write down the rule you will share." |

The extension takes about 5 more minutes. Point fast finishers to it: Track A for new users, Track B for advanced users. Assign it to everyone else as homework.

## Share it: timing

| Clock | Activity | Prompt |
|---|---|---|
| 0:00 | Pairs, 5 minutes | "Show your partner the rule you added. Would it have caught the Marcus Bell promise?" |
| 5:00 | Group, 8 minutes | "What did Claude get wrong? What rule fixes it?" Collect the best rules where everyone can see them |
| 13:00 | Close, 2 minutes | Show the "Try It This Week" slide. Ask each person to name one next step |

Pair a new user with an advanced user where you can. Remind learners to share rules, not real emails.

## Before the session

- [ ] Run Parts 1 to 4 yourself, in the Claude plan your learners use.
- [ ] Check the menu names in Track A against your current screen.
- [ ] Ask the client's IT team whether learners may connect work email. If not, assign Track B to everyone.
- [ ] Confirm that learners can open GitHub from their work network. If not, send them the files.

## If something goes wrong

| Problem | Fix |
|---|---|
| A learner cannot attach files | Copy the raw text of `sample-inbox.md` and paste it |
| Claude reads the learner's real inbox | Turn the connector off in the **+** menu and start a new chat |
| Claude finds the Marcus Bell promise in Part 1 | Good. Ask the learner to add the rule so it happens every time |
| Claude sorts an email differently from the key | Ask the learner to defend the choice |
| A learner cannot save a skill | Compare the draft with `starter/inbox-triage-lab/SKILL.md` instead |

## Privacy

- Use the sample inbox for every demo.
- Ask learners not to share their screens in Track A.
- Do not commit real email to this repository.

## Publish this lab

1. Create a repository on GitHub and upload everything in this folder. Keep the folder structure, because the links depend on it.
2. Open `README.md` on GitHub and test each link.
3. Optional: in **Settings > General**, select **Template repository** so others can copy the lab.
4. Learners need read access. Use a public repository, or invite them to a private one.
5. The answer key is visible to anyone who can open the repository. Remove it if you want to share it later.
