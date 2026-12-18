---
name: meal-plan
description: "Meal planning with Claude. Save agreed dinners as recipes in beckett, add them to a meal plan and build a grocery list."
---

# Meal plan

- If no beckett tools are available, beckett isn't connected yet. Tell the user once, and if you can suggest connectors, suggest beckett so they get a Connect button. Give the steps, keep what they asked for, and offer to finish it once beckett is connected. Don't say anything was saved to or found in beckett.
  - In Claude chat or Cowork: open **Customize > Plugins**, choose **beckett**, and select **Connect** on the **Connectors** tab.
  - In Claude Code: run `/mcp`, choose **beckett**, and sign in.
  - Signing in creates a beckett account for anyone who doesn't have one, with a free week and no card.
- When beckett is connected, follow the shared rules in the use-beckett skill.
- Plan around the user's dates and preferences. If they only want ideas, don't save anything. For a saved plan, reuse matching recipes from `beckett_recipe_read`. For each agreed new dinner, save the recipe first with `beckett_recipe_write` and `create`, including ingredient amounts and steps. Ask before inventing a recipe for a named dish. Reuse a single ref for repeat meals.
- Create the plan with `beckett_meal_plan_write` and `entries` with `date`, `meal` and `recipe_ref`. Use a name alone for intentional entries such as eating out. Avoid duplicating meals in `recipe_refs`. If a recipe fails, keep successful refs and explain the gap before claiming the plan or shopping list is complete.
- Build a grocery list only when asked. Find the active list with `beckett_grocery_list_read` (`action: list`, `status: active`). If several match, use the one they named or ask which to use. With a list, call `beckett_grocery_list_write` once with `action: add_recipe_items`, the list `ref` and distinct `recipe_refs`. With no active list, call `beckett_meal_plan_write` with `action: build_grocery_list` and the plan `ref`. Never do both for the same meals. Only linked recipes contribute ingredients. For explicitly requested extras, use the grocery-list skill.
- Confirm the saved meals by day, any omissions and which list changed.
