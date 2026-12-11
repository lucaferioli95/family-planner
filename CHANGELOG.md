# Changelog

All notable changes to the Family Planner, newest first.

## 1.7.1 - 2026-12-11
- Fix: tapping a recipe in the Recipes tab (and the View toggle) did nothing; the new buttons were not connected. Also connects the footer Refresh link.

## 1.7.0 - 2026-12-11
- Recipes tab: tapping a recipe now opens the same view as from the calendar (ingredients and instructions side by side, portions adjustable, 2 by default) instead of the edit screen.
- New View | Edit toggle at the top of both screens to switch between reading and editing a recipe. Changes are saved before switching to View.

## 1.6.3 - 2026-12-04
- Extra portions are remembered: when you open a meal from the calendar, the recipe view now scales the quantities for the people it is for plus the extra portions you added (for example 2 people + 1 extra = 3 portions), and shows "+1 extra" next to the names.
- New "Refresh" link in the footer: clears the cached files and reloads the latest version from the website. Your data is kept.

## 1.6.2 - 2026-11-15
- Phone back button: with a pop-up open (recipe, cook view, calendar, week check, add meal and so on) Back now closes the pop-up instead of leaving the app. With several pop-ups stacked, each Back closes the top one.

## 1.6.1 - 2026-11-10
- Recipe view: long units no longer wrap onto a second line under the amount. Cucchiaino and cucchiaio now show as tsp and tbsp, and spicchio, pizzico, manciata, mazzetto, confezione, bustina and similar are abbreviated. The amount column also never wraps.

## 1.6.0 - 2026-11-08
- Adding a meal, last step: the "Already have it" line is now just the snowflake tick. New "+ extra portions" counter to cook for more people than the meal is for (for example to freeze); the shopping list and prep amounts scale up for the extras, nutrition stays per person.
- Week check: breakfast, lunch and dinner are no longer ticked when they only hold a loose ingredient; they need a recipe. Snacks still count with just an ingredient.

## 1.5.2 - 2026-11-08
- Week check is now per person: pick who to check at the top (it starts on the person you are viewing in the planner). A meal counts as filled for someone if it includes them, or if it is a loose ingredient not tied to a meal.

## 1.5.1 - 2026-11-08
- The Check button was hidden on wide screens (the website version) because it shared the Slides button's mobile-only styling. It now shows everywhere.

## 1.5.0 - 2026-11-08
- Adding a meal: the last step now has an "Already have it" tick. If ticked, what you add is left off the shopping list (it still counts toward nutrition), same as the snowflake on a meal.
- Planner tab: new "Check" button next to Slides. It shows every day and every meal of the week with a tick (filled) or a cross (empty), and says how many meals are still empty.

## 1.4.0 - 2026-11-05
- Shopping tab: the Week, From and To drop-downs are replaced by one calendar button showing the days you are shopping for (for example "Mon 9 – Wed 11 Nov"). Tap it, then tap a day, or two days in the same week for a range. "Whole week" and "Today" are there too. Days in weeks that have no plan are greyed out. (The old Week drop-down only appears if you still have an older week without dates.)

## 1.3.1 - 2026-11-05
- The footer now shows the app version, where it is hosted (Cloudflare) and a link to this changelog, so you can tell which version is installed.

## 1.3.0 - 2026-11-05
- New "Find an ingredient" box at the bottom of the Planner tab. Type an ingredient (accents and capitals do not matter) and it lists every day and meal in the week on screen that uses it, who it is for and the amount, with the total for the week. The suggestions list helps you pick the name.

## 1.2.2 - 2026-10-31
- In Slides view, today's day in the Mon to Sun strip is softly highlighted (gold) when the week you are viewing contains today.

## 1.2.1 - 2026-10-31
- Planner controls fit on one row: calendar button, A / L switch, prep clock icon and the Slides / List switch. The "this week" tag is gone from the button.
- The calendar is now only the month and its weeks: removed the legend text and the Today, Rename, Copy and Delete buttons.

## 1.2.0 - 2026-10-31
- Planner header decluttered on phones: the week dropdown is replaced by a calendar (tap the date button). Every row is a week; future weeks are there, weeks that already have a plan are marked, "this week" is outlined, and the week you are viewing is filled in. Tapping an empty week starts a new plan for it. Rename, copy and delete for a week moved into the calendar.
- "Things to prepare in advance" now shows as a small clock icon with the count; tap it to see the list.
- People moved to Settings. The person switch shows A and L instead of the full names.
- Removed "Clear a meal".
- In list view on a phone, swipe a meal to the left to delete it (a short swipe shows Delete, a long swipe deletes at once). There is an Undo for a few seconds.

## 1.1.0 - 2026-10-31
- On a phone, the Planner tab has a "Day slides" button: each day fills the screen and you swipe left and right between days, with a Mon to Sun strip to jump around. It opens on today when the week includes it. "List view" brings back the normal layout. The choice is remembered on that device.

## 1.0.1 - 2026-10-31
- The week summary at the bottom of the planner can now be hidden with a Hide / Show button next to its title. The choice is remembered on each device.

## 1.0.0 - 2026-10-31
- Moved hosting from Netlify to Cloudflare Workers (https://family-planner.luca-ferioli95.workers.dev/). All data stays in Supabase, so recipes, ingredients, the weekly plan and photos are unchanged.
- Includes the newer version built after the last Netlify deploy: a one-off tool to put the ingredient list into Italian (review the names before applying).
- Service worker caches bumped so installed copies pick up the new version.
