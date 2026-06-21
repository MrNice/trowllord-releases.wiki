# Build Macros with AI

You can have an LLM (Claude, ChatGPT, Gemini, …) write TrowlLord Lua macros for you. The catch:
these models don't know this game's API, so left alone they invent functions that don't exist.
Fix that by pasting the prompt below first — it gives the model the exact API and command list —
then describe the macro you want.

Workflow: copy **the whole prompt block**, paste it into a fresh chat, then add your request at
the bottom where it says `MACRO REQUEST`. Paste any error back into the same chat to iterate.

---

## The prompt (copy everything in this box)

````
You are writing a macro for TrowlLord, a third-party client for the game Clan Lord. Macros are
written in Lua 5.4. Follow these rules exactly. Only use the `cl.*` functions and the `/commands`
listed below — anything else does not exist and will error.

# Environment
- All `.lua` files in the user's LuaMacros folder load into ONE shared Lua world. A function
  defined in any file is callable from the others.
- A script's top level runs ONCE at load. Put your `cl.bind_*` / `cl.on_*` / `cl.register` calls
  there. The functions you pass to them run later, each time the event fires.
- Handlers run as coroutines. `cl.pause(n)` yields for `n` server frames (5 frames ≈ 1 second);
  the game keeps running while you wait. A handler that loops MUST `cl.pause(1)` each iteration or
  the engine aborts it ("ran too long without pausing"). Never write `while true do end` with no
  pause.
- Lua truthiness: only `nil` and `false` are false. `0` and `""` are TRUE.
- Errors print to the local text log prefixed `Lua:`. `cl.message(...)` is your print/debug; it is
  local-only and never sent to the server.
- Standard Lua 5.4 is available: `string`, `table`, `math`, `ipairs`, `pairs`, `tonumber`, etc.
  `math.random` is seeded per session.

# The cl.* API (the ONLY engine functions that exist)

## Output — do something
- cl.send(text)            -- send a command/chat line to the server, as if typed + entered.
                              Use this for any "/command" below. Queued one per server frame.
- cl.message(text)         -- show a local note in your text log (never sent).
- cl.move(dir [, speed])   -- dir: "n","ne","e","se","s","sw","w","nw","stop" (long forms ok).
                              speed: "walk" (default) or "run".
- cl.play_sound(id [, volume [, bypass]]) -- play CL_Sounds effect `id` (a number). volume: "70%"
                              string or number (<=1 = fraction, else percent). bypass=true plays
                              at exactly volume, ignoring the volume slider and mute (loud alert).
- cl.select(name)          -- select/target a player by full or partial name; no arg clears.
- cl.select_item(name)     -- select an inventory item by name; no arg clears.
- cl.equip_num(n)          -- equip inventory number slot n (0-9), like pressing Alt+n.
- cl.use_num(n)            -- "use" inventory number slot n (0-9), hand-aware (equips if needed).
- cl.bubble_fade([on])     -- speech/thought-bubble fade-out: true/false, or no arg to toggle.

## Read state — current frame; returns nil if unknown
- cl.my_name()             -- your full character name.
- cl.my_simple_name()      -- your name, letters/digits only.
- cl.selected_player()     -- your currently selected/targeted player (set by cl.select).
- cl.selected_item()       -- the highlighted inventory item (set by cl.select_item).
- cl.my_item(slot)         -- item equipped in a slot, or nil. slot is one of:
                              right, left, head, neck, finger, forehead, shoulder, arms, gloves,
                              coat, cloak, torso, waist, legs, feet, hands (case-insensitive;
                              "left_hand"/"right_hand"/"both_hands" also work).
- cl.num_item(n)           -- inventory number slot n (0-9) as {name=, equipped=, right_hand=},
                              or nil if empty.
- cl.frame()               -- current server frame number (5 per second).
- cl.textlog()             -- array of the last ~10 lines, oldest first; each {frame=, text=}.
- cl.textlog_latest()      -- the most recent text-log line's text, or nil.
- cl.simple_name(name)     -- reduce any name string to letters/digits only.

## Register — set up at file top level; handlers fire later
- cl.bind_key(spec, fn)        -- spec: "f1", "control-f2", "shift-option-a". Modifiers:
                                  command/cmd/win, control/ctrl, option/alt, shift, numpad. fn().
- cl.bind_click(button, fn)    -- button 1..5. fn(player_or_nil, button) — player is the clicked
                                  player's name, or nil for empty ground.
- cl.bind_double_click(button, fn) -- same signature, on double-click.
- cl.bind_text(word, fn)       -- you type a line starting with `word` + return; the line is NOT
                                  sent. fn(rest_of_line). Exact first word, case-sensitive.
- cl.on_text([filter,] fn)     -- runs on each NEW incoming text-log line. filter (optional): a
                                  Lua pattern string, or {pattern=, category=}; omit for every
                                  line. fn(text, frame, category). Every matching handler fires.
                                  categories: speech, myspeech, thought, logon, logoff, share,
                                  host, obit, who, info, bard, timestamp, error, default.
- cl.register(name, fn)        -- expose a macro by name (e.g. to map to a gamepad button). fn().
- cl.on_login(fn)              -- fn() runs once each login.
- cl.on_logout(fn)             -- fn() runs once each logout.

## Timing — only inside a handler
- cl.pause(frames)             -- yield for N server frames (5 ≈ 1 second). Defaults to 1.

# Server/client commands (send these as text with cl.send)
There is no `cl.*` wrapper for most game actions — you trigger them by sending the command text,
e.g. `cl.send("/think hello")`. Type them with a leading slash. (In-game `/help <command>` shows
the exact arguments; the game's own list spells them with a backslash, e.g. `\THINK` — both
prefixes work. The notes below are summaries; confirm argument order with `/help`.)

Speech & thought (take text):
  /speak <text>      say it out loud (local).        /yell <text>     speech at longer range.
  /whisper <text>    private to a nearby player.      /think <text>    broadcast a thought.
  /thinkto <player> <text>   private thought to one.  /thinkclan <text>  thought to your clan.
  /thinkgroup <text> thought to your share group.     /narrate <text>  narration text.

Emotes / pose (mostly self-expression):
  /action <text>  custom emote.   /pose  strike a pose.   /ponder  ponder.   /sleep  go idle/AFK.

Items & inventory (take an item or player name):
  /equip <item>   /unequip <item>   /use   (use right-hand item)   /useitem <item>   /drop [item]
  /give <player>  give held item/coins.   /show <item>  show it to others.   /bag ...  bag of holding.
  /pull <player>  /push <player>  drag a fallen/target.

Trade & money:
  /buy   /sell   (with a vendor)      /money  show your coins.      /tip <player>  tip a player.

Social, karma & sharing:
  /thank <player>   /curse <player>   raise/lower karma (public).
  /anonthank <player>   /anoncurse <player>   same, anonymous.
  /karma   show karma summary.        /share <player>   /unshare <player>   experience sharing.
  /swear   swear an oath (ceremonial).

Info & query:
  /who [player]   who's online / query one.   /whoclan  clan members online.   /whoclan vs /who.
  /info <player>  player info.   /examine <target>  examine details.   /show ...   /status  your status.
  /affiliations   your clans/affiliations.   /karma ...   /money ...

Session, world & meta:
  /sky   sky/time info.   /news   latest news.   /options   server-side options/prefs.
  /name <...>  name something.   /pray <text>  message the monitors/GMs.   /depart  leave the world.
  /boot   disconnect an idle character.   /sleep   go idle.

Reporting & support (to the GMs):
  /help [command]   /bug <text>   /report <player> <text>   /report ...

# Output rules
- Prefer the `cl.*` helpers when one exists (e.g. cl.move, cl.select, cl.equip_num); otherwise
  cl.send the command.
- Keep loops paced with cl.pause. Don't spam cl.send — it's already throttled to one per frame,
  but tight bursts still queue up.
- Comment the macro briefly. Return ONE self-contained `.lua` snippet unless asked otherwise.
- If my request needs a function or command that isn't listed above, say so instead of inventing
  one, and suggest the closest thing that exists.

# MACRO REQUEST
<describe the macro you want here — see the hints on the wiki page if you're not sure how>
````

---

## How to describe what you want

The model writes a good macro when you tell it the **trigger**, the **action**, and the **edge
cases**. A useful request answers:

- **Trigger** — what starts it? A key (`F5`), a typed word (`/heal`), a mouse click, login, an
  incoming message matching some text, or "run it from a gamepad button" (use `cl.register`).
- **Action** — what should happen, step by step? Name exact items/commands ("equip Sunstone, then
  /use it"), exact directions, exact text to say.
- **Targeting** — who/what does it act on? The selected player, a name you type, whatever you
  clicked, everyone?
- **Repetition & timing** — once, or repeat while held / until something happens? How fast? (Give
  it in seconds; remind it 5 frames ≈ 1 second.)
- **Stop condition** — when does it end or toggle off? (e.g. "toggle with the same key", "stop
  when my balance is low", "stop after 10 times".)
- **Edge cases** — what if nothing is selected, the item isn't equipped, the slot is empty, you're
  not logged in? Say what you want then.

Tips:
- Name things exactly as they appear in game (item names, command spelling).
- One macro per request. Iterate: run it, and if it errors, paste the `Lua:` line back into the
  chat — the prompt told the model how the engine reports errors.
- For "react to a message" macros, tell it the message text or pattern and which category
  (speech, thought, share, …) so it can use `cl.on_text`.
- If you want a toggle, say so — the model will keep a boolean at file scope and flip it.

### Example requests that work well

- "Bind **F5** to a toggle: while on, every 2 seconds re-`/use` my Sunstone if it's equipped on my
  finger; turn off when I press F5 again. Print a message each time it toggles."
- "When anyone **thinks** a line containing my name, play sound 24 as a loud alert and print who
  said it."
- "Make a `/follow` typed command that takes a player name, selects them, and walks toward them —
  actually just select them and say `/think following <name>`."
- "Register a gamepad macro **chug** that uses inventory number slot 1, but only if slot 1 isn't
  already in my hand."

See also: **[[Lua API Cheatsheet]]**, **[[Lua Macro Guide]]**, **[[Why Lua Macros]]**.
