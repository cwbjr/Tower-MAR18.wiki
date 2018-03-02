# Tower Drill from Galvanize Inc. class g-70
<small>March of 2018</small>

## Project

Build a full-stack application that interacts with an API.

## Summary

**Tabletop Games**

Communicate with your group across the table or across the world with a tabletop game text application called  "Camp Chat".  With Camp Chat you can talk to the whole group or secretly with just the ones you want.  Never again give away secrets or have your plans foiled while passing notes around.  Allow the group to know only what you want them to know.   

## Requirments

+ CRUD: an API that can list, create, read, update, and delete data
+ Has a database backing that API that has at least 2 different tables
+ Has a front-end that uses an application framework or component library that:
    - Consumes your API (list, read, update, create, and delete actions)
    - Uses some non-trivial (charting, mapping, payment, etc.) library
    - Has at least 2 end-to-end tests

## Audience

Role-playing games traditionally played in groups of 4-12 people on a table top.  

## Technologies

| Loc | Tool |
| ----- | ------- |
| Front-end | HTML5, CSS3, Vue.js |
| Back-end | Express, Knex, PostgresQL |

### Front-end

> A Dungeon Master (game facilitator) can create a campaign chat that players can join.   
> Players can create a profile with a character name, character class, race, image for an avatar and a tagline.   
> Each player can request to join or receive a request to join a campaign chat.   
> Once a player is in their profile they can update or delete their profile.

### Back-end

| Table | Content |
| ----- | ------- |
| Races | Humen, Elf, Dwarf, etc... |
| Classes | Ranger, Druid, Fighter, etc... |
| Avatar | Images of each class and a placeholder image if an avatar is not selected. |

## Future Features

     + Self-format images when dropped in for an avatar on profiles.
     + Selecting a different skin/background for each profile.
     + emojis with a theme that matches game.
     + Game categories (D&D, War Hammer, etc...)
     + Private chat(s)
     + Secure channels for each game category.
