First, this page requires a general understanding of JAVA plugins, not MineLand C++ code. 

This is the first HOW IT WORKS page here. So, first I will explain a way to recreate it. 

We do not want the first argument to be a player. So this check (Skript to make it easier for you to understand):
```yaml
on join:
    set {joined::%uuid of player%} to "true"
    set {uuid::%player%} to "%uuid of player%"
```
^ What this skript is doing, is setting up saved variables, meaning that these can be used to identify the player. **uuid** variable allows to store a temporary (requires player to be online) placeholder. Then, we will be setting the **Joined** state of the player's uuid to "true", which prepares us for later. Since this player is online (on join) event happens after they join, you can use the placeholder.

Next, instead of letting the plugin, or skript in this case let it do defaults, we want the first arg to be a text, not player.
```yaml
command /ban [<text>] [<text>] [<text>]:
    trigger:
        if {joined::%{uuid::%arg-1%}%} is "true":
        else:
            send "user.not.exist" to player
```
Since in this case, SKRIPT isn't case sensitive, we don't need to parse arg-1 as player. But a way to do this, if you are using a cracked server is:
```yaml
command /ban [<text>] [<text>] [<text>]:
    trigger:
        set {_p} to arg-1 parsed as player
        if {_p} is set:
        else:
```
Instead of checking if the (non case sensitive) IGN with UUID *only premium accounts have UUIDs*, it checks if the server recognises the argument as a player that has joined, through parsing it as a player. 

Part 2: Text -> Timespan parsing:
```yaml
command /ban [<text>] [<text>] [<text>]:
    trigger:
        if {joined::%{uuid::%arg-1%}%} is "true":
            replace all "d" with " days" in {_ts1}
            replace all "h" with " hours" in {_ts1}
            replace all "m" with " minutes" in {_ts1}
            replace all "s" with " seconds" in {_ts1}
            set {_ts2} to {_ts1} parsed as timespan
            if {_ts2} is set:
                set {timespan::%{uuid::%arg-1%}%} to {_ts2}
            else:
                send "duration.not.exist" to player
        else:
            send "user.not.exist" to player
```
The reason we are doing a bunch of replacing, is because skript and java only recognise **x hours x minutes** or **x minutes x seconds** as timespans, not **xdxhxmxs**. And if there is any text in {_ts1}, it will fail to parse to a timespan, and the var will not be set.

For reason recognition, we can consider adding a **-s** with this code:
```
    if {_r} contains "-s":
        set {silent} to "true"
        replace all "-s" with "" in {_r}
```
This code would be after we set {_r}

```yaml
command /ban [<text>] [<text>] [<text>]:
    trigger:
        if {joined::%{uuid::%arg-1%}%} is "true":
            replace all "d" with " days" in {_ts1}
            replace all "h" with " hours" in {_ts1}
            replace all "m" with " minutes" in {_ts1}
            replace all "s" with " seconds" in {_ts1}
            set {_ts2} to {_ts1} parsed as timespan
            if {_ts2} is set:
                set {timespan::%{uuid::%arg-1%}%} to {_ts2}
                if arg-3 is set:
                    set {r} to arg-3
                    if {r} contains "-s":
                        set {silent} to "true"
                        replace all "-s" with "" in {_r}
                        (IGNORE) Your ban code would go here. I'm not coding an easy thing for you :)
                else:
                    send "reason.not.exist" to player
            else:
                send "duration.not.exist" to player
        else:
            send "user.not.exist" to player
```
In this code, we are seeing if the command has a third argument, or the reason, and if so we check if it contains "-s" and is setting {silent}, which would cancel the broadcast to "true". I am not actually going to recode their ban system, this is just how it works
# HOW_IT_WORKS