# Automations

An automation is a rule that does something for you when something happens. Each rule has a trigger (for example, "status changed"), optional conditions (for example, "priority is urgent"), and an action (for example, "assign to Dana").

## How many runs you get

Each time a rule's action happens counts as one run. The monthly limit depends on your plan:

| Plan | Runs per month |
|---|---|
| Starter | 250 |
| Growth | 5,000 |
| Enterprise | Unlimited |

When you reach the limit, rules stop running until the first day of next month. Admins can buy an add-on pack of 1,000 extra runs under Admin > Billing > Add-ons. The extra runs last until the end of the month.

## A rule isn't firing

Check the rule's scope first. A rule only runs in the projects it is limited to, so it does nothing for tasks in other projects. Change the scope under Automations > the rule > Scope.

## ERR-4104: automation loop detected

ERR-4104 means a rule triggered itself too many times. This happens when a rule's action also matches its own trigger: for example, a rule that changes the status when the status changes. Larkspan stops a rule after it triggers itself 10 times in one minute.

To fix it, add a condition that is false after the action has run, so the rule stops triggering itself.
