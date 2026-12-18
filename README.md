# beckett

Save what you work on with Claude in [beckett](https://www.yourbeckett.com/). Check things off on your phone and make changes from Claude, the web, or the beckett app.

## Set it up

1. Add the beckett plugin from the Claude directory.
2. On the plugin's **Connectors** tab, connect beckett. In Claude Code, run `/mcp` and choose beckett.
3. Sign in to beckett, or create an account. A new account starts with a free week, no card needed.
4. Approve the connection and select **Finish setup** to return to Claude.
5. Tell Claude what you want to save, or choose `beckett:start` from the slash menu.

To stop sharing, disconnect beckett in Claude's connector settings.

## Try asking

- **`/beckett:projects`** Turn the trip we planned into a project with an itinerary, a packing checklist and a table for costs.
- **`/beckett:today`** Help me schedule this week's tasks around my appointments. Show me the plan before moving anything.
- **`/beckett:meal-plan`** Help me plan three dinners. Save the recipes we pick, put them on my meal plan and add the ingredients to my grocery list.
- **`/beckett:habits`** Help me plan a lifting routine I can follow on my phone. Ask about my goals and equipment first.
- **`/beckett:notes`** Save the main ideas from this conversation so I can find them later.

Later you can ask what's left on the packing list, which tasks still need a date, or how your logged sets compare with your workout targets.

## More ways to use beckett

From a conversation with Claude, you can:

- Keep track of people: who someone is, how you know them, and what you've noted about them
- Plan your days with reminders, calendar events, and a focus list for today
- Run projects with checklists, notes, and linked tasks
- Track habits and goals, and look back at how things are going
- Plan meals from your saved recipes and build the grocery list
- Save links, books, movies, and shows for later

Deleting takes two steps. Claude first prepares the deletion of one exact record, then deletes it with a short-lived confirmation.

The plugin also adds skills for everyday jobs, which you can pick from the `/` menu: `beckett:start`, `beckett:today`, `beckett:notes`, `beckett:people`, `beckett:birthdays`, `beckett:reminders`, `beckett:calendar`, `beckett:projects`, `beckett:check-ins`, `beckett:habits`, `beckett:recipes`, `beckett:meal-plan`, `beckett:grocery-list`, `beckett:watchlist`, and `beckett:bookmarks`. Another skill helps Claude choose the right beckett tool for each request.

## Data

The plugin itself stores nothing and runs no code on your computer. It points Claude at beckett's server, `https://api.yourbeckett.com/mcp`, which you authorize with OAuth.

When Claude calls a beckett tool, it sends that request's details to beckett, such as a note to save or a search query. beckett returns the matching data from your account. beckett doesn't receive your full Claude conversation. What beckett stores, and for how long, is covered in the [beckett privacy policy](https://yourbeckett.com/privacy).

## Support

Visit [yourbeckett.com/support](https://yourbeckett.com/support). Terms of service: [yourbeckett.com/terms](https://yourbeckett.com/terms).
