# Importing Data
In this guide ill explain on how to import data properly & what every single reference / object means.

## Step 1 - Match Info (match-info.json)
Match Info is one of the most important part of the statistics, this includes what maps were played, the score, date, event & etc.

Explanations of every single reference / object

### ```winner```
> #### Who won the match
### ```Loser```
> #### Who lost the match
### ```winscore```
> #### How many maps did the winner win
### ```Loser```
> #### How many maps did the loser win
### ```date```
> #### Date the match was played
### ```event```
> #### Name of the event
### ```map(x)```
> #### Name of the map, For example `Nisida` or `Death Lab` or `March`,
>> **If a map wasn't played and you do not know what map was left-over set it to "Unknown" or the name of the mode (For example the last map for Bo3's on events which follow the OASIS ruleset should be set to "Escort Map" as the 3rd map is always a escort map on the oasis tourneys)**
### ```m(x)win```
> #### Winner of the map
>> **if a map wasn't played or was "leftover" you should set the winner to "Leftover"**
### ```m(x)score```
> #### Scoreline of the map
>> **If you do not have a scoreline set it to `Unknown`**
>> **The scoreline of escort should be 1-0 always if it was played**
>> **If escort wasn't played set it to `" "`**

## Step 2 - Map(x) Scoreboard / Statistics (team(x)-map(x).json)
These files have a direct clone of the scoreboard for a single team.

Explanations of every single reference / object

### ```id```
> #### Nothing important, I suggest keeping the ID's same, 1-6
### ```name```
> #### Name of the player
### ```kd```
> #### K/D Ratio
### ```kill```
> #### How many kills the player got
### ```death```
> #### How many times did the player die.
>> ##### How to calculate the deaths properly.
>>> (KD) / (KILLS), always round the number to the closest full number
### ```precis```
> #### Headshots / Precision kills
### ```revis```
> #### Revives
### ```captures```
> #### Captures
### ```preciprc```
> #### Precision Procentage.
>> ##### How to calculate the precision procentage properly.
>>> (PRECIS) / (KILLS) * 100, always round to closest full number.

## Step 3 - Map(x) Overall Statistics (team(x)-overall.json)
Overall statistics for every single player.

Explanations of every single reference / object

### ```id```
> #### Nothing important, I suggest keeping the ID's same, 1-6
### ```name```
> #### Name of the player
### ```kd```
> #### K/D Ratio
>> ##### How to calculate the K/D properly.
>>> (KILLS) / (DEATHS), always round the number to the closest full number
### ```kill```
> #### How many kills the player got in total
### ```death```
> #### How many times did the player die in total
### ```precis```
> #### Headshots / Precision kills
### ```revis```
> #### Revives
### ```preciprc```
> #### Precision Procentage.
>> ##### How to calculate the precision procentage properly.
>>> (PRECIS) / (KILLS) * 100, always round to closest full number.
### ```avgobj```
> #### Average Objective
>> ##### How to calculate the average objective.
>>> (Captures) + (Captures) / (Number of maps played)
### ```avgkill```
> #### Average Kills
>> ##### How to calculate the average Kills.
>>> (Kills) + (Kills) / (Number of maps played)
### ```avgrevis```
> #### Average Revives
>> ##### How to calculate the average revives.
>>> (revives) + (revives) / (Number of maps played)


