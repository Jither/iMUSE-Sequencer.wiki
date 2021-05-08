# Background
A large part of iMUSE is its integration with SCUMM. The simplest part of this are loops and "hooks". **Loops** can be defined through iMUSE messages in the MIDI data - and a SCUMM script can clear the loop. **Hooks** are a different kind of iMUSE message, which can define jumps, transposition (of a single part or the entire piece), enabling/disabling of parts (instruments), program changes, or change of volume. These will be triggered when SCUMM sets e.g. the active jump hook to their ID. (They can also trigger unconditionally, if their ID is 0).

The third, more complex, integration is **markers** and the **queue**. Markers are basically cuepoints in the MIDI data. The queue is used for queuing iMUSE commands to be executed when a specific marker is hit.

SCUMM's response to markers is so diverse from place to place that it wouldn't make sense to hardcode into the sequencer. Also, many of the classic iMUSE pieces consist of multiple MIDI chunks in the game data being stringed together through hooks and markers. With the current command line interface, specifying to load multiple MIDI files could quickly become cumbersome.

Hence, the iMUSE Sequencer scripting language (pending a better name).

# The language
The language is very inspired by SCUMM - because why the heck not. As such, it will have features - and limitations - that many a programmer (much less non-coder) will never have encountered before. To understand this, let's have a look at the syntax of SCUMM - particularly the parts that the iMUSE Sequencer replicates.

The SCUMM syntax is somewhat similar to C with a dash of Lisp and Pascal. Here are some of the unconventional features:

* Like Lisp, and unlike most other languages, SCUMM allows hyphens in keywords and identifiers - e.g. `woodtick-theme`. This brings with it some limitations:
  * In order to distinguish a subtraction (`apples-oranges`) from an identifier with a dash in it, the original SCUMM compilers checked against known keywords and identifiers. ISSL (let's call it that for now) instead requires a space between an identifier and a minus: `apples - oranges`.
  * While SCUMM does have operators for increment and decrement (`++` and `--`), they are only allowed as *prefix* (e.g. `++x`). Why? Because `x--` is a valid identifier. This could also be fixed with a space between identifier and operator. I elected not to.

* SCUMM's loops have semantics closer to Pascal (or BASIC) than to most other languages. Specifically:
  * The `for` loop is declared as e.g. `for x = 1 to 5 ++`. Note the increment operator at the end, which is not seen in most (if any) other languages - it can obviously be replaced with `--` for decrement, e.g. `for y = 5 to 1 --`. In ISSL, `++` is optional (increment used by default).
  * Instead of a `do/while` loop, you'll find a `do/until` loop, more reminiscent of Pascal's `repeat/until`.

* While SCUMM has all of the commonly used C-style operators - from `+` and `&&` to `==` and `!=`, it also includes a few keyword aliases, specifically:
  * `is` (`=` or `==`)
  * `is-not` (`!=`)
  * `and` (`&&`)
  * `or` (`||`)
  * `not` (`!`)

* Single line comments start with `;`. There are no multi-line comments.

* Notably, there are no statement separators or terminators. Newline generally doesn't function as a statement separator either (a la e.g. Javascript). The one exception I can think of is that commands (calls) will end at a line break, unless the line break is escaped with a backslash (`\`). Yes, this means that the example below can actually be written on a single line and parse the same - except for the `stop-music`/`start-music` commands, which would be parsed as a single command if placed on the same line.

Specific to ISSL, braces around blocks of statements (in e.g. an `if` statement or `for` loop) are *required*, even if there's only a single statement.

A SCUMM script had a number of declarative sections - declaring a room's sounds, objects etc. - the same goes for ISSL.

So, here is an example ISSL script (anything here may change during development):

    ; Definition of constants
    define woodtick-theme       = 0
    define bar-theme            = 1
    define cartographers-theme  = 2
    define laundry-theme        = 3
    define inn-theme            = 4
    define woodshop-theme       = 5

    ; This is actually verbatim the way SCUMM defined sounds for a room - here it's used to indicate
    ; to the sequencer what files to load and give each an ID for later reference.
    sounds
    {
        'wood'      woodtick-theme
        'woodbar'   bar-theme
        'woodcart'  cartographers-theme
        'woodlaun'  laundry-theme
        'woodinn'   inn-theme
        'woodshop'  woodshop-theme
    }

    trigger during woodtick-theme                       ; I may rename "trigger" to "action"
    {
        name is 'Enter Bar'
        shortcut is a                                   ; This will likely change - defines shortcut keys for triggers
        
        enqueue woodtick-theme marker 0
        {
            jump-to woodtick-theme track random(1,5) \  ; Example of command spanning multiple lines by way of backslash
                beat 4 tick 400
        }
        enqueue woodtick-theme marker 1
        {
            stop-music bar-theme
            start-music bar-theme
        }
    }

`name is 'Enter Bar'` is straight out of SCUMM's syntax for naming objects. Here it's used for giving the trigger a display name (for e.g. a menu). Of course, because `is` is just an alias for `=`, it could be `name = 'Enter Bar'`. `name` is just a built-in variable tied to the trigger.

`jump-to` is an iMUSE command, of which there are quite a few. The script above shows a verbose version of the call - many of the words are basically parameter names and can be left out, yielding:

    jump-to woodtick-theme random(1,5) 4 400

It's probably worth noting that unlike much of the rest, this syntax bears *no* resemblance to how triggers were actually declared in the original SCUMM - although it does look quite a bit like other SCUMM commands. iMUSE was never a first class citizen in the SCUMM language.

`trigger` may be renamed to `action`, because `trigger` is actually the original term for the list of commands we're putting in the queue above.

Actions are the only place in ISSL that is currently intended to allow actual imperative scripting, rather than declarations. Although not shown above, scripting can be both outside and inside the `enqueue` statement (e.g. for enqueueing triggers conditionally).

You can think of actions as functions in a conventional programming language. This is also why `shortcut is a` will likely change: It makes more sense to define this outside the action, since the intention is for actions to not only be callable through keypresses (or mouse clicks when/if a graphical as opposed to console based GUI shows up), but also make them callable at a specific time during playback - in order to allow non-interactive recording to a "rendered" MIDI file.

This might e.g. look like:

    action enter-bar during woodtick-theme
    {
        name is "Enter bar"
        enqueue woodtick-theme marker 0
        {
            ...
        }
    }

    events
    {
        key a: enter-bar                           ; trigger enter-bar action when "a" is pressed
        time 82.240: enter-bar                     ; trigger enter-bar at beat 82 tick 240
        measure 20 beat 2 tick 240: enter-bar      ; more verbose version of "time 82.240"
    }

`action ... during woodtick-theme`, by the way, indicates that this action should only be active while woodtick-theme is playing. This is due to the iMUSE queue being rather fickle: It *is* indeed a queue, and if you enqueue a trigger for a sound while it's not playing, and there isn't anything in place to *start* it playing, then the marker will never be reached, the trigger will never be triggered, and later triggers in the queue won't be triggered either, because they have to wait for the first trigger to dequeue.