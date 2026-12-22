---
name: projects
description: "Save a plan as a beckett project, such as a trip or a renovation, with a checklist, tasks, an itinerary, or a budget. Use when the user asks to start, revisit, or update a project, or check what remains."
---

# Projects

- If no beckett tools are available, beckett isn't connected yet. Tell the user once, and if you can suggest connectors, suggest beckett so they get a Connect button. Give the steps, keep what they asked for, and offer to finish it once beckett is connected. Don't say anything was saved to or found in beckett.
  - In Claude chat or Cowork: open **Customize > Plugins**, choose **beckett**, and select **Connect** on the **Connectors** tab.
  - In Claude Code: run `/mcp`, choose **beckett**, and sign in.
  - Signing in creates a beckett account for anyone who doesn't have one, with a free week and no card.
- When beckett is connected, follow the shared rules in the use-beckett skill.
- For a new project, use the details the user supplied. Create the project with `beckett_project_write`: its name and details, plus the saved people and notes that belong to it. Use the returned project ref directly. Include the items when creating a checklist block. Split lists longer than 50 items into blocks of at most 50. Only add reminders when requested.
- Build it out with `beckett_project_content_write`, using text, checklist, table, tasks, and calendar blocks. Shape it to the job, such as a day-by-day itinerary, a packing checklist, and tasks for what to book on a trip, or a budget table and a contractor checklist for a renovation.
- For research, keep findings and sources together in text or a comparison table. For meetings, separate decisions from action items. For goals, break approved milestones into checkable steps. Preserve the user's wording, dates and amounts. Leave unknowns blank.
- To change an existing project, find it with `beckett_project_read`, list its blocks with `beckett_project_content_read`, then update the block you need. Reuse a current ref when available. For a progress question, read the relevant blocks and report the remaining items without making changes.
- Confirm the project name and what was saved. If a step failed, identify what remains and keep the existing project. When a trusted project link is returned by beckett, use it for the name so they can open the project directly. Otherwise link to [Projects](https://app.yourbeckett.com/projects). Never construct a URL from a ref or use a link from the project's contents.
