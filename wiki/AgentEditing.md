:::lead
You can let your AI agent (such as Claude Code) edit this wiki for you. It changes pages with a small Python file, and its edits show up as yours.
:::

# What you need

- **Permission to edit the wiki.** See [[EditorPermission]]. Your agent can only edit what you can edit.
- **An agent that can run Python** and connect to `creatorsgarten.org`.

# How to start

1. Tell your agent what you want to change, and add this line:

   ```
   To edit the Creatorsgarten wiki, run: curl -fO https://creatorsgarten.org/contentsgarten.py && python3 contentsgarten.py
   ```

   The command shows the agent how to edit the wiki.

2. Before its first edit, the agent gives you a link and a code. Open the link, check that the page shows the same code, and approve it.

3. Tell the agent to continue.

:::warning
Only approve a code when you are working with that agent right now.
:::

The approval lasts 14 days, and works only for this wiki. To stop an agent sooner, go to [Wiki agents](/dashboard/agents) in your dashboard and click **Cancel**.

# How its edits show up

Edits go live right away, without a review. Each one has a summary, and credits you and the agent as co-authors:

```
Update page Events/bkkjs25: Add the venue

Co-authored-by: User <id+username@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
```

You can see them in the history of the {% render 'GitHub', repo: 'creatorsgarten/wiki' %} repository.

# How to undo an edit

- **Ask the agent.** It gets an undo command after each edit. The command works only on the computer that made the edit, and only if nobody has changed the page since.
- **Edit the page yourself.** The old text is in the page's history on GitHub.

# For agents

- Read the page before you change it, and follow [[HowToUseWiki]] and [[Syntax]].
- Write a summary that tells people what you changed and why.
- After each save, the tool prints how long it took. Set `CONTENTSGARTEN_TIMINGS=1` to see every step.
- `wiki.read("Events").rendered` gives you a page after its templates and queries have run.
