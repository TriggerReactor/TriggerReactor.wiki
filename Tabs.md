
***

### Warning! The functions described in this page is supported from v3.3.0.9-Beta, or v3.3.0 Release!

***

## What is Tabs?
We all know, Tab-Completion is a great way to improve the comfortability of usage in Command. And the developers of TriggerReactor also have known it. So we created the way to add tab-completion to CommandTrigger with `/trg cmd settab` (ref. PR [#309](https://github.com/TriggerReactor/TriggerReactor/issues/309)) . However, It has its own bugs and sometimes mal-functioning, and also hard to use. And there was no way to change tab-completion value based on another argument. So basically, it was not that useful for users. It was because we had to implement the tab-completion logic in the easiest way so that it can be represented as command use. Because of this, we had to create another logic to implement more useful functions, like checking another argument and change the list of recommendation and so on.

# Introduce Whole-New Tab-Completion logic