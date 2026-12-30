# NOVA · Message Content

## Automatic moderation

When a server enables NOVA’s word filter, NOVA checks ordinary messages when members send or edit them. If a non-exempt member’s text matches a blocked phrase, NOVA deletes the message and alerts staff. Slash commands can configure the filter, but they don’t deliver the text of unrelated conversations or later edits. Neither test required a command or a mention of NOVA.

### New message

The lower alert shows NOVA deleting a new message in #chat for a blocked word or phrase. The role update above it is unrelated.

![New message moderation alert](media/automod-new.png)

### Edited message

Two frames from the same recording show a member changing “Hello everyone” to “Test” and the resulting staff alert. NOVA identifies the violation as an edit and reports the deletion.

![Edited message moderation alert](media/automod-edit.png)

Member details are masked in both examples.

## Additional use · Prefix commands

A member sends `,identity` as ordinary server text. NOVA reads the prefix and replies with its identity panel.

![Command and reply](media/command.png)

The help command also displays privacy options.

![Help result](media/help.png)
