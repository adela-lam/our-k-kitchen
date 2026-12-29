# Our K Kitchen · 우리 집 식단

**A Korean and English meal planner that turns a weekly budget into a menu and a shopping list.**

I made it so my family can plan dinners in Korean, use what is already in the kitchen, and spend less time asking "what are we eating tonight?"

![A short tour: the week, swapping a meal, the shopping list, the pantry, recipes, eating out, and switching to Korean](images/tour.gif)

The tour uses sample meals. The real planner is private, because it holds my family's plans.

## What it does

- **Plans the week.** Set a budget, and it fills breakfast, lunch and dinner. Swap, shuffle or keep any meal.
- **Writes the shopping list.** It takes off what you already have and adds up the cost by section.
- **Knows the pantry.** Jars show what is full, half full or run out, and what to eat first.
- **Cooks Korean food properly.** 218 dishes, 60 of them side dishes (banchan) that are made in batches and kept in the fridge.
- **Fits the person.** Spice level, dairy, portions and daily nutrition goals are set for each login.
- **Helps on nights out.** 124 places to eat, sorted by price, kind of food and area, with a "Pick for us" button.

## A look inside

![This week's menu, with the budget and today's breakfast](images/week.jpg)

| Shopping list | Pantry |
|---|---|
| ![Shopping list grouped by section](images/shopping-list.jpg) | ![Pantry shelves with drawn jars](images/pantry.jpg) |

| Recipes | Eat out |
|---|---|
| ![Recipe cards with filters](images/recipes.jpg) | ![Restaurants by price](images/eat-out.jpg) |

**On a phone, in Korean**

![The week, the pantry and the recipes on a phone, in Korean](images/phone-korean.jpg)

**Dark mode**

![The Food Vibe page in dark mode](images/dark.jpg)

## How it is built

- Plain HTML, CSS and JavaScript, with no framework, so there is little that can break with an update
- Vercel for hosting and small server functions, with a Postgres database on Neon
- Separate logins, each with its own private plan
- Keeps working offline, saves again when the internet is back, and has backups that can be restored
- Automated tests for the planner, logins and saving

## My role

I came up with the idea and directed the product: the features, the look, the words and every round of feedback. The code was written with Claude, an AI coding assistant.

## Interested?

The code is private, but I'm happy to walk you through it. [Message me on LinkedIn](https://www.linkedin.com/in/adelawlam/).

## Rights

© 2026 Adela Lam. All rights reserved. Please ask before reusing any of the pictures or text.
