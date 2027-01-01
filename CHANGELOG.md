# Changelog

Updates to the Adder language, Lab and Guide.

## Language v0.85.29 · Lab & Guide v0.42.1 (2026-12-31)

### Fixed

- **Use a match in a condition**: You can put a match directly in an if test. The editor suggests how to finish the match before it asks for the rest of the test.

## Language v0.85.28 · Lab & Guide v0.42.1 (2026-12-31)

### Fixed

- **Check a product before saving it**: If a product is too large, Adder stops before changing your result, even when a reading from memory falls outside its declared range.

## Language v0.85.27 · Lab & Guide v0.42.1 (2026-12-31)

### Fixed

- **Read a list after an output changes it**: A function now gets the same value as a direct read when an earlier output writes to the list.

## Language v0.85.26 · Lab & Guide v0.42.1 (2026-12-31)

### Fixed

- **Matches and drawings**: A match now tells 1 and 257 apart. When a case replaces a grid with another drawing, the grid stays out of the new picture and returns in its own colors.

## Language v0.85.25 · Lab & Guide v0.42.1 (2026-12-31)

### Fixed

- **A clearer message about waits**: If a calculation tries to pause, Adder shows where to put the wait so it still delays the right action.

## Language v0.85.24 · Lab & Guide v0.42.0 (2026-12-31)

### Added

- **Updates in the Lab**: When a new version is ready, the Lab shows a notice without interrupting your work. On phones you also have more room for code.

## Language v0.85.24 · Lab & Guide v0.41.6 (2026-12-31)

### Fixed

- **Reading colors in memory**: A helper sees the color a handler just changed, and each output watches the byte that holds its color.

## Language v0.85.23 · Lab & Guide v0.41.6 (2026-12-31)

### Fixed

- **Find the next line after unfinished text**: An unfinished string leaves the next line available for editing. The outline selects the whole name you wrote, including accents.

### Changed

- **See startup progress in VS Code**: Enable 256 KiB of RAM expansion in the emulator to see Deep scroll’s progress message while it builds the starfield.

## Language v0.85.22 · Lab & Guide v0.41.6 (2026-12-31)

### Fixed

- **Starting values in structs**: Fields now use the same checked inputs and defaults whether you write the struct name or leave it out.
- **Reading a saved record**: After you load a record from disk, calculations use the field values you saved.

## Language v0.85.21 · Lab & Guide v0.41.5 (2026-12-30)

### Fixed

- **Changing flags in memory**: The editor suggests changes you can make and keeps arguments you have already typed. Messages explain how to update a flag at a memory address.

## Language v0.85.20 · Lab & Guide v0.41.4 (2026-12-30)

### Fixed

- **Reading a Ring**: A read through a binding keeps its starting value. A read from storage includes changes up to the point the item is removed.

## Language v0.85.19 · Lab & Guide v0.41.3 (2026-12-30)

### Fixed

- **Keep each scheduled write**: A clocked output now writes on each tick, even when the value stays the same. If a later output would replace a scheduled register write, the earlier write still reaches the chip at its next frame opening.

## Language v0.85.18 · Lab & Guide v0.41.3 (2026-12-30)

### Fixed

- **Pass the current list to a function**: After a handler changes a list in RAM, an ordinary output now sees the change whether it reads an item directly or passes the list to a function.

## Language v0.85.17 · Lab & Guide v0.41.2 (2026-12-30)

### Fixed

- **Sample a field safely**: A sample that needs a check for a missing record now waits until that check passes, even when you put the sample on its own line.
- **Use local names in samples**: A sample can use a name you declare in the same branch of its input.
- **Find a bad index sooner**: A sample reports an invalid index on the line that reads it, even when a later condition skips the result.

## Language v0.85.16 · Lab & Guide v0.41.1 (2026-12-30)

### Improved

- **Build large calculations faster**: Some programs that divide by a fixed number now build faster and use the same space and time on the C64.

## Language v0.85.15 · Lab & Guide v0.41.1 (2026-12-30)

### Fixed

- **Give a record new field values**: You can swap or shift fields in one assignment, using the values each input sees when it runs. If an input fails, Adder skips the replacement and keeps any changes that already took effect.

## Language v0.85.14 · Lab & Guide v0.41.1 (2026-12-30)

### Fixed

- **Local constants keep their value**: A local constant keeps the value it read from a binding when its declaration ran, even if you pass the saved value through another name or the binding gives a different answer later.

## Language v0.85.13 · Lab & Guide v0.41.1 (2026-12-30)

### Fixed

- **Record inputs run in written order**: Later inputs see changes made by earlier ones, even when an earlier input supplies a known size.
- **Keep reading an unchanged list item**: After you check that an item is present, a call that changes only a different known slot leaves that check valid.

## Language v0.85.12 · Lab & Guide v0.41.0 (2026-12-30)

### Added

- **Search and filter the full changelog**: The Changelog page now groups releases by month and minor series, searches change descriptions as well as versions, and filters by Breaking, Added, Changed, Improved or Fixed.

### Improved

- **A fresher Lab welcome and grouped release notes**: The Lab welcome screen now highlights current examples, the debugger, exports and Language laws, groups recent releases by minor series, and stays quiet on routine patch fixes for returning visitors.

## Language v0.85.12 · Lab & Guide v0.40.11 (2026-12-29)

### Fixed

- **Check text in the order you write it**: Placing text now checks the text before the row and column. If a check fails, you see the first error and the previous layout stays in place.
- **Catch errors in text calculations**: Trimming or searching text now checks its inputs even when the answer is already known. A search also checks labeled arguments in the order you write them.

## Language v0.85.11 · Lab & Guide v0.40.10 (2026-12-29)

### Fixed

- **Keep the same sample in an output**: Naming a sample in an output with no clock of its own keeps the reading from its event when all the inputs are available before handlers run.

## Language v0.85.10 · Lab & Guide v0.40.9 (2026-12-29)

### Improved

- **Quicker whole-number wrapping**: Some wraps use fewer bytes and leave more time for the rest of the frame.

## Language v0.85.9 · Lab & Guide v0.40.9 (2026-12-29)

### Fixed

- **Correct flags after zero arithmetic**: Assembly now sees the correct accumulator and flags when it reads the result of adding or subtracting zero.

## Language v0.85.8 · Lab & Guide v0.40.9 (2026-12-28)

### Fixed

- **Read and update flags in RAM**: The interpreter now reads flags placed in RAM correctly and keeps the other flags in the byte when a handler sets or clears a flag in a placed list.

## Language v0.85.7 · Lab & Guide v0.40.9 (2026-12-28)

### Fixed

- **Read updated list cells**: When a handler writes a number to a list cell in RAM, an ordinary output in the interpreter now reads that cell's current value in the same frame, directly or through a named window.

## Language v0.85.6 · Lab & Guide v0.40.9 (2026-12-28)

### Fixed

- **Keep a placed list item up to date**: An ordinary binding directly to a placed list item now restores its value by the end of the frame in which a handler's write reaches it.

## Language v0.85.5 · Lab & Guide v0.40.9 (2026-12-28)

### Fixed

- **Correct division and remainders**: Adder now stops before storing an out-of-range answer and keeps the finished value when storing it in a wider number.

## Language v0.85.4 · Lab & Guide v0.40.9 (2026-12-27)

### Improved

- **Count matches with less work**: When you only ask how many items pass a filter, Adder can sometimes skip making a separate list.

## Language v0.85.3 · Lab & Guide v0.40.8 (2026-12-27)

### Fixed

- **Save a chosen key's state**: You can now save whether a key chosen during play is held in a variable, field or list element.

## Language v0.85.2 · Lab & Guide v0.40.8 (2026-12-27)

### Fixed

- **Changes to local Rings and Pools**: The interpreter now updates the caller's local collection when a function appends to a Ring, adds to a Pool or clears a Pool through a `mut` parameter.

## Language v0.85.1 · Lab & Guide v0.40.8 (2026-12-27)

### Fixed

- **Correct whole-number wrapping**: The wrap function now gives the right whole number when the program used to stop or the answer fell outside the chosen range. Some of those calculations can take more space or time to keep the full answer.

## Language v0.85.0 · Lab & Guide v0.40.8 (2026-12-27)

### Improved

- **Clearer checks and costs**: The Guide explains when Adder checks numbers during play and how to read a shortened cycle figure.

## Language v0.85.0 · Lab & Guide v0.40.7 (2026-12-27)

### Breaking

- **A list that can be nil takes a whole list**: With `row: [2 of Number<u8>]?` and `spare: Number<u8>?`, `row = spare` is now refused, because one value that may be missing isn't a list. Unwrap it and write every item instead, as in `if v = spare then row = [v, v] end`.

### Improved

- **Smarter branch range tracking**: Saving a comparison in a `const` (like `const visible = x < 38`) or reading a read-only struct field inside an `if` now keeps its range proof inside the branch, skipping unnecessary checks. Undercrypt shrinks from 32,760 to 31,264 bytes.

### Fixed

- **Checked slice and growable-list copies**: Copying into a slice, copying a growable list or binding a growable list to a smaller number range now checks every live item before writing anything, stopping on the first value that does not fit and leaving the old items and length intact.
- **Exact ranges for mutable arguments**: Passing a value, list or struct field with a smaller number range to a `mut` parameter expecting a wider range is now refused while compiling, so a helper cannot store an out-of-range number back into your variable. Matching ranges (like `Number<u8>` and `Number<0...255>`) and generic `mut` helpers keep compiling.
- **Fractional expressions keep enough room**: Intermediate sums and negations next to a smaller fraction, like `push + (far + push)` or `speed + -speed`, no longer stop early when the final answer fits. Real overflows at the destination still stop as expected.
- **Accurate absolute values**: `abs` now works reliably on constant numbers (including rounded fractions like `abs(-0.05)`) and on the smallest signed values (`3.5 - abs(-128)`), across call, member and pipe styles.
- **Written decimal lists in min and max**: Calls such as `min([0.05, 1.0])` and `max([0, 0.05])` now compile using their stored decimal steps, while declared variable ranges still check written numbers before rounding.
- **Negated calculations and absolute values**: Expressions like `-(x + y)`, `-(if yes then a else -2.0 end)` and `-abs(c)` now compute the inner value before checking the negated result, and `abs` checks fractional destinations before storing.
- **Bindings keep their declared type**: Reading a binding such as `x: Number<u8>? <- raw` or `b: [3 of Number<u16>] <- small` now always gives the right answer. Some reads used to give a wrong value or stop the compiler, for example with `??`, `if v = x` or a single item.
- **Functions keep their declared types**: A function declared to return `Number<u16>?` or a list now returns exactly that, even when its last line gives a smaller number. One value passed or returned where a list is declared fills every item.
- **One value for a whole list**: `sum`, `min` and searches such as `last_index` now give the right answer when one value fills the list, as in `b: [40 of Number<u8>] <- raw`.
- **Interpreter matches the C64**: Storing wrapped or clamped list math such as `xs +% 1` in a list that can be `nil` no longer stops the interpreter.
- **Fallbacks can hold a wider range**: A read such as `maybe ?? 255` can return either the present number or the wider fallback. Any wrapping or clamping inside the fallback still uses the optional's range. The place that stores the result checks its own range.
- **Numbers are checked when they enter a place**: Start values, bindings, function arguments and results now stop on values outside their declared range. When you read a binding that calls a function, its arguments are checked even if the function never uses them.

## Language v0.84.8 · Lab & Guide v0.40.7 (2026-12-25)

### Improved

- **Faster board updates**: When you edit a few items in a fixed list, Adder can update just those results or screen cells. This can take extra memory and setup time.
- **Draw a mirror pattern**: Try Mirror board in Learn Adder to draw four matching trails with a joystick and erase them with fire.

## Language v0.84.7 · Lab & Guide v0.40.6 (2026-12-25)

### Improved

- **Faster totals**: When you edit a few items in a fixed list, Adder can update a sum, count, `any` or `all` with each edit. The cost report shows which edits do that work.

## Language v0.84.6 · Lab & Guide v0.40.5 (2026-12-25)

### Improved

- **Smaller fixed-list loops**: `sum`, `min`, `max`, `any`, `all`, `first_index` and `last_index` on long fixed lists now run in a compact loop instead of repeating code for every item. `min` and `max` can take more cycles that way, so Adder still picks the faster version when a frame gets tight, or you can mark code `fast` for speed and `small` to stay compact.

## Language v0.84.5 · Lab & Guide v0.40.4 (2026-12-25)

### Improved

- **Faster reads from records in lists**: Reading one item or checking the length of a list or `String` inside a chosen record, like `boxes[i].items[0]` or `length(boxes[i].name)`, now reads it directly instead of copying the rest of the list or text.
- **Much smaller Pool slot counts**: Counting occupied slots with `length(pool.slots)` now takes the same small code as `length(pool)`, without slowing down Pool updates.

## Language v0.84.4 · Lab & Guide v0.40.3 (2026-12-25)

### Improved

- **Faster division by fixed numbers**: Dividing a non-negative 16-bit whole number by a fixed number, like `score / 10` or `score % 10` on a `Number<u16>`, can now take far fewer cycles without making your program larger. Mark code `fast` to spend extra bytes for an even faster version.

## Language v0.84.3 · Lab & Guide v0.40.2 (2026-12-24)

### Improved

- **Smaller, faster grid screen updates**: Using nested `map` over rows and cells to update `System.screen.text` or `System.screen.color` now runs in a compact loop that computes each cell once instead of rebuilding rows repeatedly. Updating all 25 rows at once can still take more than one frame.

## Language v0.84.2 · Lab & Guide v0.40.1 (2026-12-24)

### Improved

- **Automatic lookup tables**: When a calculation depends on one small input with up to 256 possible values, Adder can precompute the answers into a lookup table while building your program. Ordinary code uses a table only when it keeps your program smaller (use `fast` to spend extra bytes for speed), and the cost report shows the table size.

## Language v0.84.1 · Lab & Guide v0.40.0 (2026-12-24)

### Fixed

- **Consistent record lookups**: When a function chooses a record, like `boxes[pick()].items[0]`, Adder now calls that function once instead of running it again for the bounds check, so the check and the read or update always use the same record.

## Language v0.84.0 · Lab & Guide v0.40.0 (2026-12-24)

### Added

- **Flicker-free whole-picture canvases**: Pass `whole_picture: true` to `System.screen.canvas(...)` to draw each new picture off-screen and flip it in all at once, keeping colors, sprites and `picture.shown` in step. The screen stays blank until the first picture is ready, and programs that check sprite-to-sprite collisions need extra free video memory for the second picture.

## Language v0.83.1 · Lab & Guide v0.39.1 (2026-12-24)

### Improved

- **Smaller checked lists**: Checking every number in a long list now takes less space, so a 100-item fractional list copy drops from 7,181 to 1,552 bytes. Use `fast` when speed matters more than program size.

## Language v0.83.0 · Lab & Guide v0.39.1 (2026-12-24)

### Breaking

- **Whole division stays whole**: Dividing two whole numbers now always drops the remainder, even when the answer goes into a fraction, so `1 / 3` gives `0`. To keep the fraction, write `1.0 / 3.0` or convert one input, as in `Number<u8.8>(a) / b`. A note shows you when a dropped remainder goes straight into a fraction.
- **More exact decimal remainders**: `5.5 % 0.3` now stays exact until the answer is stored, and gives `0.1015625` instead of `0.0859375`.

### Improved

- **Smaller, faster sums with zero**: Adding or subtracting zero now compiles to a plain copy where the answer and every check stay the same. Raster Flight shrinks from 10,616 to 10,360 bytes, and the upper bound on work per PAL frame falls by 334 cycles.
- **Smaller picture and page programs**: Programs that place pictures on a canvas or show pages of text now leave out drawing code they never use, saving up to about 1,800 bytes. One that was slightly too big for memory may now fit. Sensor Desk drops from 7,900 to 7,700 bytes. A frame may take up to four cycles longer.
- **Smaller list fills**: Filling a list with one changing value now checks its range once instead of once for every item. A 40-item fill can save about 1,000 bytes.

### Fixed

- **Divisions stored as fractions**: Negated divisions such as `-(a / b)`, and divisions inside an `if` choice, now give the right value on the C64 when they go into a fraction.
- **Numbers in a fractional range**: A number outside a range such as `Number<0.0...9.0>` now stops the program when it goes into a start value, a binding, an optional value, a `??` fallback, a function input or a function result. Each of these used to let some through.
- **Lists in narrower bindings**: A list bound to a smaller range, as in `near: [3 of Number<0...9>] <- distances`, now has each number checked. It used to stop on good numbers or fail to compile.
- **Wrapping and clamping into fractions**: `+%`, `-%`, `+|` and `-|` on two whole numbers now give the right answer when it goes into a fraction, as in `level = steps +| 1`.
- **Fractions in stop messages**: When a fraction doesn't fit in a list that grows or in an enum field, the message now shows the right number.

## Language v0.82.1 · Lab & Guide v0.39.0 (2026-12-23)

### Fixed

- **Damaged files caught on load**: Loading a saved file now returns `.damaged` when a number inside it falls outside its declared range, instead of handing your program a value it cannot expect.
- **Lists of eight signed numbers**: A constant list such as `[-1, 0, -1, 0, 1, 0, 1, 0]` now compiles instead of stopping with an internal error.
- **Sums in parentheses**: Number sums such as `(1000.0 + 127)` now compile with or without the parentheses.
- **Consistent fractional products**: `(100 / 3) * Number<i16.8>(2.5)` now gives `83.328125` in both the interpreter and the compiled program.
- **Interpreter matches the C64**: A `??` fallback now clamps and checks its range as the compiled program does, and `-(-1)` no longer stops the interpreter.
- **Correct limits for large fractions**: The message for a number that is too large now gives the full range a fraction can hold.

## Language v0.82.0 · Lab & Guide v0.39.0 (2026-12-23)

### Added

- **Indexed canvas lines (`lines(vertices, edges: pairs)`)**: Canvas line drawings can now connect shared points using a constant list of index pairs, keeping unique points once instead of repeating shared corners, raising the practical edge count within the 85-point canvas limit, and working with value-first, pipe, and member calls, `inverted()`, conditionals, and multicolor canvases.

### Improved

- **Smaller, faster Wireframe example**: The rotating prism example now stores 16 corners and 24 index pairs per pose, shrinking from 9,481 to 6,225 program bytes (10,096 to 6,512 bytes of resident memory) and cutting worst-case frame work from 5,122 to 1,693 PAL cycles while turning about 15% faster.

## Language v0.81.6 · Lab & Guide v0.38.3 (2026-12-23)

### Fixed

- **Accurate sprite coordinates in helpers and cycles**: Reading a sprite's coordinate through a helper called on different record types now returns the position you wrote, and placing a sprite directly with `cycle(...)` now applies the screen offset in call, member and pipe forms alike.

## Language v0.81.5 · Lab & Guide v0.38.3 (2026-12-23)

### Improved

- **Smaller drive programs**: Programs that only load, save, write or copy files now link only the drive routines and storage they use, shrinking drive-using programs by roughly 750 to 1,590 bytes with no behavior change.

## Language v0.81.4 · Lab & Guide v0.38.3 (2026-12-23)

### Fixed

- **Wider numbers beside narrow fractions**: A number written next to a narrow fractional value—such as `260.0 + depth` or `depth + (if flag then 260.0 else 1.0 end)`—now widens cleanly instead of being refused, while numbers that already fit keep the exact same compiled code. The Reference also clarifies that direct fractional destinations check the written number before rounding.

## Language v0.81.3 · Lab & Guide v0.38.2 (2026-12-23)

### Improved

- **Smaller, faster division and remainder**: General division and remainder now work at the narrowest byte width proven safe for their operands, shrinking programs that divide and leaving more room in each frame (for example, Scrollable world drops from 10,746 to 10,490 bytes and 14,677 to 12,226 PAL frame cycles). The Guide's cost figures reflect the new totals.

## Language v0.81.2 · Lab & Guide v0.38.1 (2026-12-22)

### Improved

- **Smaller, faster fixed-range clamps**: Expressions like `clamp(x, in: 144...855) - 144` now compile directly with fewer bytes and cycles for non-negative whole numbers, keeping the same checks and results. Mixed-size, signed, fractional and changing-bound clamps keep their previous behavior.
- **Checked clamp law**: The Language laws page at adder.run/laws.html now includes the clamp law and its standalone public proof bundle.

## Language v0.81.1 · Lab & Guide v0.38.1 (2026-12-22)

### Improved

- **More in the cheat sheet**: New examples show how to use `bool` and `Flags` for yes-or-no choices, and how to add to a list that grows and take the last item back.
- **Clearer Guide rules**: The Reference now explains when a nested `if` needs its own `end`, how to show a Pool's items as sprites, why a pipe sometimes needs a named step, and how items leave a Queue.

### Fixed

- **Scrollable world figures**: The Guide shows the example's current frame costs.

## Language v0.81.1 · Lab & Guide v0.38.0 (2026-12-21)

### Fixed

- **Fractional multiply and divide**: Dividing by a small fraction now gives the right answer, and out-of-range results stop before they are used. Some programs get slightly larger, and a few divisions by a number that can reach zero now need a narrower range or an `if` guard.

## Language v0.81.0 · Lab & Guide v0.38.0 (2026-12-21)

### Added

- **Recursive enums**: An enum case can hold another value of the same enum, like `fork(left: Route, right: Route)`, with repeated branches stored once and the same match cost at any depth. Build values before the program runs for constants, variables, `match`, fieldless `==` checks and plain functions; they cannot go inside lists, other types, callbacks, `work` or files, and graphs that loop back belong in an indexed list.
- **Language laws page**: Visit adder.run/laws.html to see Adder's checked guarantees, with examples, counterexamples and what each proof covers. Model proofs come with a public bundle you can run yourself; compiler proofs are checked by the maintainers.

### Improved

- **Example picker previews**: The Lab example picker now shows recorded previews, groups Learn Adder into five chapters and lets you search by controls as well as title. Benchmarks and probes list only documented examples.
- **Controls and Guide links**: Learn Adder and Classics examples now show their controls and a link to the matching Guide section beside the C64 screen. Sound-only examples also note when audio is muted.
- **Updated learning examples**: Seven learning examples now show live status rows and clearer on-screen prompts, and Load status is now Signal lock. Star chart joins Learn Adder as a working recursive-enum example.

### Fixed

- **Logbook keeps going after many mode switches**: Switching modes more than 255 times no longer stops the program.

## Language v0.80.13 · Lab & Guide v0.36.1 (2026-12-10)

### Fixed

- **Pass functions through helpers**: Programs that pass functions through helpers now build, including functions with copied local values and values held in optionals or fixed lists.

### Improved

- **Smaller function calls**: Passing a function through helpers with a call now costs the same as the matching pipe.

## Language v0.80.12 · Lab & Guide v0.36.1 (2026-12-10)

### Fixed

- **Helpers keep their own values**: A helper's own names no longer read or change a value in the function that called it when the names match.

## Language v0.80.11 · Lab & Guide v0.36.1 (2026-12-10)

### Fixed

- **Slow starts keep going**: The Lab, the VS Code emulator and the Adder splash keep waiting on a slow or busy computer and carry on when you return to a background tab.

## Language v0.80.11 · Lab & Guide v0.36.0 (2026-12-10)

### Improved

- **Smaller running totals**: Two-byte running totals that stop at zero can take less space and less frame work.

## Language v0.80.10 · Lab & Guide v0.36.0 (2026-12-10)

### Fixed

- **Read Rings and Pools through helpers**: Reading a Ring or Pool through a `mut` parameter now builds without stopping the compiler.
- **Helpers use the right record**: Reading or changing a list, Ring or Pool through a `mut` parameter now uses the record you passed, including records in lists and inside other records, and leaves its neighbors alone.
- **Change either byte of a number**: Writing `.lo` or `.hi` through a `mut` parameter now builds and changes the number you passed, including numbers held in records and lists.

## Language v0.80.9 · Lab & Guide v0.36.0 (2026-12-10)

### Improved

- **Smaller programs**: The compiler can now choose a smaller program that uses a little more stored data while keeping total memory use the same or lower.

## Language v0.80.8 · Lab & Guide v0.36.0 (2026-12-10)

### Improved

- **Smaller projects with assembly**: Unused values from included files no longer take space just because their names match an instruction.

### Fixed

- **Helpers give the right positions**: Numbers that build-time helpers read from records, or put into records, now match the rest of the program when those numbers also place sprites and the helper is used with one record type. In earlier releases, a picture, a sprite or a stored number could be 24 off. The reported picture fault through a drawing helper affected every earlier release.
- **Sprite positions cost only what you use**: Unused top-level declarations in included files no longer change how sprite positions are stored, saving space and frame work in affected programs.

## Language v0.80.7 · Lab & Guide v0.36.0 (2026-12-09)

### Fixed

- **Rings and Pools in records keep the right values**: Reading and changing their items now keeps the right values and leaves neighboring records alone. Array fields inside Pool items also keep the right values when you change them. Very large programs that use a Ring or Pool inside records can need more memory than before, and programs that only fit with wrong answers may now be refused for memory.

## Language v0.80.6 · Lab & Guide v0.36.0 (2026-12-09)

### Improved

- **Smaller sprite projects**: Programs that place sprites now leave out unused values and helpers from included files.

## Language v0.80.5 · Lab & Guide v0.36.0 (2026-12-09)

### Fixed

- **Reliable Ring and Pool copies**: Copying a whole Ring or Pool now keeps its items and leaves each copy independent. Some copies could previously change data or fail to compile. Copying a one-place Ring or Pool of large items now makes a smaller program but takes longer; mark the handler `fast` for the old speed.

## Language v0.80.4 · Lab & Guide v0.36.0 (2026-12-09)

### Fixed

- **Screen choices build from files**: A program that switches between ScreenCode pages in place now builds from a file or project instead of failing with a false memory error.

## Language v0.80.3 · Lab & Guide v0.36.0 (2026-12-09)

### Fixed

- **Reliable list edits**: Removing or inserting an item in a list of structs now keeps the other items and their order. These edits could previously leave wrong data.

## Language v0.80.2 · Lab & Guide v0.36.0 (2026-12-09)

### Fixed

- **Build record maps from files**: Mapping a fixed list of records with a captured value now builds from a file or project.

## Language v0.80.1 · Lab & Guide v0.36.0 (2026-12-09)

### Fixed

- **Loop over lists of structs**: Lists of structs at some sizes, such as 256 items, now compile when you loop over them or read their items.

## Language v0.80.0 · Lab & Guide v0.36.0 (2026-12-09)

### Breaking

- **Choose what travels**: Disks, cartridges and playable links carry generated art plus the files you list in `extra_files` in `project.json`, so unrelated files stay behind and cost reports count only what ships. A program with no `project.json` carries no data files; add one to list what it needs.
- **List files once**: Replace the automatic folder sweep, `companionFiles` or `diskFiles` with `extra_files`; the command line, Lab and editor all use that list, including files whose names you build while the program runs.
- **Catch forgotten files**: If your program loads a file by a quoted name and that file is in the project but not in `extra_files`, the disk or cartridge build stops and tells you what to add. Plain `.prg` builds still work.

### Fixed

- **Single files on cartridges**: A single program outside a project no longer takes along every file in its folder, so it builds as a cartridge instead of being refused.

## Language v0.79.0 · Lab & Guide v0.35.1 (2026-12-08)

### Improved

- **Smaller title pictures**: Other cases can borrow a canvas picture's memory while the picture stays packed, with the picture restored on every return and no added frame work; unpacking at startup can take longer.
- **Borrow picture memory in other cases**: A list placed with `at` over a canvas picture's memory is allowed when only cases that never show the picture use it.
- **More room for other settings**: A match that only changes sound, the border or sprites skips display setup, so some programs that exceeded the frame limit now compile.

### Fixed

- **Pictures stay up beside other matches**: A match that only changes the border or another setting no longer replaces a picture shown by a different match.
- **Hires titles come back intact**: Picture memory changed between visits is restored when a hires title returns. When its own case writes into picture memory, a write cannot be bounded, or restoring would not fit, Adder draws the picture again instead, which can leave the title blank for a few frames.

## Language v0.78.0 · Lab & Guide v0.35.0 (2026-12-08)

### Breaking

- **Keep interrupt returns safe**: Variables placed with `at` over an interrupt vector or RESTORE handler that Adder sets in your program are now refused, including one-byte values and words that cross into them. Place the variable elsewhere, or use it in a program where Adder does not keep those bytes.

## Language v0.77.3 · Lab & Guide v0.34.2 (2026-12-08)

### Fixed

- **Assembly beside a canvas**: Stores to available memory near `$FF40` now compile in canvas programs without an internal error.
- **Clear placement errors**: A value that crosses into the interrupt vectors in a canvas program now gets a placement error instead of an internal error.

## Language v0.77.2 · Lab & Guide v0.34.2 (2026-12-07)

### Improved

- **Smaller pictures in cases**: A fixed full-screen canvas can take less memory inside a case or beside unrelated assembly, interrupts and expansion transfers, with no drawing work in later frames. Startup can take longer while it unpacks, and a returning case restores its colors.

## Language v0.77.1 · Lab & Guide v0.34.1 (2026-12-07)

### Fixed

- **Correct sprite collisions**: Fixed canvas pictures keep ordinary drawing when a program reads `hit_background`, so early collision checks show the right sprites.

## Language v0.77.0 · Lab & Guide v0.34.0 (2026-12-07)

### Improved

- **Use PNG art directly**: `Picture(file:)` converts colors outside the palette and crowded cells to the nearest colors that fit, with a note describing what changed.

## Language v0.76.2 · Lab & Guide v0.33.2 (2026-12-07)

### Improved

- **Smaller still pictures**: A full-screen canvas picture that never changes can now be stored packed and drawn once at startup, so it takes much less memory and no drawing time in later frames. Startup can take a little longer while it unpacks.

## Language v0.76.1 · Lab & Guide v0.33.1 (2026-12-07)

### Improved

- **Smaller startup assembly**: Assembly used only at startup can share memory with buffers filled later when Adder can prove its reads, writes and addresses are safe.

## Language v0.76.0 · Lab & Guide v0.33.0 (2026-12-07)

### Added

- **Build cartridges from code**: Pass `cartridge: "easyflash"` or `"magic-desk"` to `compile`, then give its `startupRestore` to `packageProgram`. `adder costs` and `cost-diff` accept `--cartridge` too.

### Improved

- **Title screens use less RAM**: Code and text used only in `when start` can share memory with screens or buffers filled later, when the whole program gets smaller. Startup takes a little longer while that memory is restored.

### Fixed

- **Complete startup comparisons**: Cost comparisons include work done only on the first RUN and in `when start`.

## Language v0.75.0 · Lab & Guide v0.32.0 (2026-12-06)

### Added

- **Keep a game running**: Set `"stop_key": false` in `project.json` so RUN/STOP and RUN/STOP+RESTORE no longer end your program; you can still read the key, and each frame skips the stop check.

### Breaking

- **Catch misspelled project settings**: Extra top-level names in `project.json` now stop compilation instead of being ignored; use only `entry`, `stop_key`, `assets`, `companionFiles` or `diskFiles`.

## Language v0.74.1 · Lab & Guide v0.31.8 (2026-12-06)

### Improved

- **Smaller fixed messages**: Fixed text in `print` and `println` can share one printer across different line lengths, so repeated messages can cost little more than their text.

## Language v0.74.0 · Lab & Guide v0.31.7 (2026-12-06)

### Breaking

- **Hidden sprites start sooner**: A fixed sprite with `shown: false` is set once before interrupts and `when start`, saving frame work in programs with interrupt routines, assembly or mapped memory. If assembly or an interrupt switches that sprite on before the first frame, it now stays on until that code switches it off, instead of being hidden again by the binding on the first frame.

### Fixed

- **Hidden sprite positions**: Assembly and mapped memory see the correct picture position of a hidden sprite, including when assembly switches it on.

## Language v0.73.8 · Lab & Guide v0.31.6 (2026-12-06)

### Improved

- **Cheaper paddle stop check**: Programs that read a paddle, and no joystick, keyboard or mouse, spend one fewer cycle each frame on the RUN/STOP check, with no extra space.

## Language v0.73.7 · Lab & Guide v0.31.6 (2026-12-06)

### Improved

- **Lighter raster interrupts**: Programs with raster interrupts can spend less time on setup each frame, and groups of interrupts can run faster.

### Changed

- **Earlier raster handlers**: In a program with several raster interrupts or color bands, handlers can now start about 10 cycles earlier on their line when every row is at picture row 204 or earlier, so hand-timed assembly may need its delay adjusted.

## Language v0.73.6 · Lab & Guide v0.31.5 (2026-12-06)

### Improved

- **Hidden sprites cost less**: A fixed sprite with `shown: false` adds no frame work in programs without interrupt routines, mapped memory, or assembly that reaches hardware or memory outside the program. With the default shape, it also takes no extra space.
- **Fixed settings beside assembly**: Fixed colors and pictures are set once when the program starts, even with assembly that uses only private program values, leaving more spare time in programs without interrupt routines.

### Fixed

- **Match a known value**: A `const` can use a `match` on a fixed value whether an optional is present or absent, without a false changing-input error.

## Language v0.73.5 · Lab & Guide v0.31.5 (2026-12-06)

### Improved

- **Padding on its own line**: Cost reports, the Lab and VS Code leave alignment gaps and the jumps over them out of source and runtime byte counts and list them separately.

## Language v0.73.2 · Lab & Guide v0.31.4 (2026-12-06)

### Improved

- **Leaner startup**: Leading `when start` assignments to numbers, colors or flags can leave no frame checks in programs without key, timer or change events, clock readings or assembly.

### Fixed

- **Keep cost explanations**: The Lab and CLI keep `fast` explanations on handler lines that need no code.

## Language v0.73.1 · Lab & Guide v0.31.3 (2026-12-05)

### Fixed

- **See startup progress**: The Lab shows a program's own screen after about a second of startup with its display on, so Deep scroll can show its starfield-building message after you turn on RAM expansion.

## Language v0.73.1 · Lab & Guide v0.31.2 (2026-12-05)

### Improved

- **Faster REU transfers**: Use `if reu.capacity_kib >= N` or `guard reu.capacity_kib >= N` with tight bank and offset ranges to speed up REU transfers; a 20-byte store example's frame bound falls from 479 to 345 cycles.

## Language v0.73.0 · Lab & Guide v0.31.2 (2026-12-05)

### Added

- **Name part of a list in assembly**: `asm writes(screens[1 - front])` says your assembly changed only the hidden screen, so Adder shows it without copying.

## Language v0.72.0 · Lab & Guide v0.31.1 (2026-12-05)

### Breaking

- **Minimum and maximum read lists**: Write `Number.min(a, b)` → `min([a, b])` and `Number.max(a, b)` → `max([a, b])`, with the same compiled code for a pair of numbers.
- **Minimum and maximum in pipes**: Write `a |> Number.min(b)` → `[a, b] |> min` and `a |> Number.max(b)` → `[a, b] |> max`.

### Improved

- **Faster mixed-size lists**: `min` and `max` can take less time when a list mixes number sizes; the eight-item minimum's upper bound falls from 346 to 273 cycles, with a few more bytes in exchange for that speed.
- **Current number examples**: The Guide, example programs and editor help use list minimums and maximums.

## Language v0.71.2 · Lab & Guide v0.31.0 (2026-12-05)

### Fixed

- **Draw a history with map**: Mapped drawings of a history now work when the callback reads fields such as `p.x`, with multicolor outlines, and with the member and pipe forms of `map` and `zip_with`.
- **Choose drawing maps with if**: Select mapped drawing lists in an `if` expression without compiler errors.
- **Catch misaligned outlines**: Multicolor outlines now refuse x coordinates that can become odd through `mut` helpers or REU fetches and swaps.

## Language v0.71.1 · Lab & Guide v0.31.0 (2026-12-05)

### Added

- **A clearer example list**: Follow Learn and Classics first, and turn on benchmarks and probes when you want to explore further.
- **More things to build**: Try Signal log, Wave defense, Alarm clock, Fire flash and Deep scroll (which needs 256 KiB of expansion RAM), or validate crew details in Call sign.
- **The finished tutorial game**: Jupiter Lander in Classics is the Quickstart's exact final program.

### Improved

- **Clearer Snake food**: Snake duel uses nil when there is no food to collect.
- **Smaller Load status**: The signal game saves its best run with less code.
- **Visible startup progress**: Deep scroll tells you when it is building its starfield.

## Language v0.71.1 · Lab & Guide v0.30.1 (2026-12-04)

### Improved

- **Smaller examples**: The Adder splash, Snake Duel, Load status and Wireframe are smaller and do less work each frame.

### Fixed

- **Consistent examples**: The Guide, starter projects and Lab samples use calls for one calculation and pipes for chains.
- **Useful suggestions**: Text and rounding errors offer examples you can use, including when your program has a function with the same name.
- **Clear calculation hovers**: Hover a calculation to see its value first and the same inputs as signature help.
- **Quick String checks**: Empty and full checks on stored text use the same small calculation as a length test.
- **Reliable nil tests**: The interpreter runs a calculation once when comparing its result with `nil`, matching the machine.

## Language v0.71.0 · Lab & Guide v0.30.0 (2026-12-04)

### Added

- **Calculation styles**: Use `map(xs, scale)`, `xs.map(scale)` or `xs |> map(scale)` for the same result and cost.
- **Text chains**: Place and style text with a pipe chain such as `Text("Hi") |> at(row: 0, col: 0) |> width(20)`.
- **Readings in bounds**: Use `0..<length(line)` for a live loop or `Number<0..<length(values)>` for a fixed bound, with the same rules and cost as member readings.
- **List sums as readings**: Write `scores.sum`, `sum(scores)` or `scores |> sum` for the total of a list.
- **Running totals in calls and pipes**: `sum(speed)` and `speed |> sum()` keep a running total, just like `speed.sum()`.

### Breaking

- **Cooldown reading**: `cd.ready` → `is_ready(cd)`.
- **Pool tests**: `sparks.any(where: low)` → `sparks |> map(low) |> any`. A test that can fail runs on every live item before `any` starts.
- **Inverted drawings**: `points.outline().inverted` → `points |> outline() |> inverted()`.
- **Rising events**: `b.rising` → `rising(b)`.
- **Falling events**: `b.falling` → `falling(b)`.
- **Trimming in pipes**: `value |> trim` → `value |> trim()`.
- **Trimming starts in pipes**: `value |> trim_start` → `value |> trim_start()`.
- **Trimming ends in pipes**: `value |> trim_end` → `value |> trim_end()`.
- **List sums in pipes**: `scores |> sum()` → `scores |> sum`.
- **Reversing in pipes**: `value |> reverse` → `value |> reverse()`.
- **Flattening in pipes**: `value |> flatten` → `value |> flatten()`.
- **Absolute values in pipes**: `value |> abs` → `value |> abs()`.
- **Previous values in pipes**: `value |> previous` → `value |> previous()`.
- **Latest event values**: `signal.latest()` → `latest(signal)`.
- **Labels in calls**: `index_of(value: name, "W")` → `index_of(name, "W")`; the value you work on comes first, without a label.
- **Lists in calls**: `map(values: xs, transform: f)` → `map(xs, transform: f)`; other inputs keep their labels.
- **Length in pipes**: `xs |> length()` → `xs |> length`.
- **First items in pipes**: `xs |> first()` → `xs |> first`.
- **Last items in pipes**: `xs |> last()` → `xs |> last`.
- **Minimums in pipes**: `xs |> min()` → `xs |> min`.
- **Maximums in pipes**: `xs |> max()` → `xs |> max`.
- **Empty checks in pipes**: `xs |> is_empty()` → `xs |> is_empty`.
- **Full checks in pipes**: `xs |> is_full()` → `xs |> is_full`.
- **Capacity in pipes**: `xs |> capacity()` → `xs |> capacity`.
- **Any tests in pipes**: `xs |> any()` → `xs |> any`.
- **All tests in pipes**: `xs |> all()` → `xs |> all`.
- **First matching places in pipes**: `xs |> first_index()` → `xs |> first_index`.
- **Last matching places in pipes**: `xs |> last_index()` → `xs |> last_index`.
- **Clamp ranges**: `n.clamp(0...9)` → `clamp(n, in: 0...9)`; the range has the same label in calls and pipes.
- **Wrapping ranges**: `n.wrap(0...9)` → `wrap(n, in: 0...9)`; the range has the same label in calls and pipes.
- **Unused calculations**: `n |> add(2)` on a line of its own → `n = add(n, 2)` when the function only works out a value.

### Improved

- **Smaller pipe calculations**: Unsigned absolute values, String searches after trimming and calls to your own functions take the same small code in a pipe as in a direct call.
- **Smaller collection pipes**: `map` and `filter` pipes can take less space and update faster; startup can take a few more cycles.
- **Smaller rounded calculations**: Rounding a grouped calculation, such as `floor(x * 256)`, can take less space and work.

### Fixed

- **Name errors**: Unknown words give ordinary name errors, the compiler points out values that hide a calculation name, and your own functions keep their meaning in calls and pipes.
- **Reliable call choices**: Generic functions and function values keep their meaning in pipes, and declaring a function later cannot change an earlier calculation.
- **Actions in calculations**: `do(value, perform)` and `value |> do(perform)` keep the same code and cost; some calculated lists can take more space and work than before.
- **Actions with calculated text**: `do(trim(name), show)` now runs its action instead of silently skipping it.
- **Stored function hints**: Hover over a stored function in a pipe to see its inputs and answer.
- **Clear calculation hints**: Messages show the right parentheses, labels and item-test form for your value.
- **Queue readings**: A Queue's length and capacity stay read-only, and your own functions with the same name keep working in calls and pipes.
- **Pool snapshots**: A Pool calculation keeps its items even when a callback changes the Pool.
- **Earlier values in pipes**: `|> previous()` and `|> sampled()` remember the same values as direct calls. Correct sampling can take a little more space and time than before.
- **Rectangle hit tests**: Stored and literal rectangles agree at negative coordinates, wide boxes and empty edges, and keep their arguments' original values when a later argument changes them.
- **Consistent reading costs**: Ring ends and empty/full checks keep the same small code in calls, pipes and members, including inside handlers.
- **Consistent calculation costs**: Calls, members and pipes keep the same cost for sprite lists, color cadences and list reductions.

## Language v0.70.3 · Lab & Guide v0.29.14 (2026-12-04)

### Fixed

- **Disk programs start reliably**: Programs such as Load status now show their screen and explain missing files when started from BASIC or the Lab.
- **No more frozen disk programs**: If the drive can't report its status, loads and saves now return a failure instead of waiting for a key.
- **Keep your saved files**: Save bindings wait for the first value change before writing, including when the program starts.

## Language v0.70.2 · Lab & Guide v0.29.14 (2026-12-03)

### Improved

- **Faster list building**: Filters and loops that build a list run faster and stay compact; mark a handler `fast` to spend more space for more speed.
- **Smaller short pipelines**: A short `filter` pipeline takes less space, for a few more cycles at startup.

### Fixed

- **Checked list reads**: A guard such as `if length(items) > 0 then` lets its matching `items[0]` read skip a second check, making programs smaller.
- **Safe builder helpers**: Helpers that fill a list while choosing their input keep the usual full-list check.
- **Changes through helpers**: The interpreter keeps list and String changes made through a `mut` parameter, matching compiled programs.

## Language v0.70.1 · Lab & Guide v0.29.13 (2026-12-03)

### Fixed

- **Safer RUN/STOP**: Joystick, paddle and mouse programs check for interference before quitting, adding about 20–35 cycles to their worst-case frame; a program at its exact frame limit may now be refused. Programs that read only keys, or nothing, keep their usual check and cost.
- **Empty text checks**: `starts_with("")` and `ends_with("")` no longer cause a compiler error in some programs.
- **Assembly at frame boundaries**: Assembly blocks can end at a frame boundary.

## Language v0.70.0 · Lab & Guide v0.29.12 (2026-12-03)

### Breaking

- **Filter fixed lists**: Filtering `[n of T]` changes its result from `[n of T?]` → `[up to n of T]`, closing the gaps between kept items.
- **Filter optional places**: Filtering `[n of T?]` changes its result from `[n of T?]` → `[up to n of T]`; use map returning `nil` to keep the original places.
- **Compact filter chains**: Compact filters can make programs smaller, but filtering more than eight items or two-byte numbers can take longer than before. Use map returning `nil` when places should stay fixed.
- **Optional Pool data**: `Pool of (n of T?)` → `Pool of (n of Item)` with `struct Item(value: T?)`; a Pool uses `nil` to mean an empty place.

### Added

- **Calculate over Pool and Ring items**: Use `for`, `map`, `sum`, `min`, `max`, `reduce`, `find` and `contains` over a Pool's items, or a Ring's from oldest to newest.
- **Read collection state**: Use `capacity`, `is_empty` and `is_full` where they fit, including Queue readings and `is_empty` on Flags.
- **Read String ends**: `first(text)` and `last(text)` give an optional character, including for empty Strings.
- **Fill optional places**: `values.add(item)` also accepts numbers, characters and Boolean values, returning a place or `nil` when full.

### Improved

- **Faster list calculations**: Mapping and filtering growable lists can take less time and space.

### Fixed

- **Use every Pool place**: Pools with more than 129 places now add, walk, update, search and clear every item.
- **Pick a Pool from a list**: `pools[i]` keeps reading the same Pool even if `i` changes partway through a call, and searches work inside conditions.
- **Keep the values you add**: Ring and Pool keep optional fields, negative numbers and fractions as you wrote them, and Ring keeps optional items too.

## Language v0.69.1 · Lab & Guide v0.29.11 (2026-12-03)

### Fixed

- **Clearer include message from diagnose**: Checking one file that uses `include` with `diagnose` now points at the include line and suggests checking the project, instead of reporting errors about the missing declarations.

## Language v0.69.0 · Lab & Guide v0.29.10 (2026-12-03)

### Breaking

- **List length**: `count(xs)` → `length(xs)` counts present items, including `false`.
- **Pool length**: `pool.count` → `pool.length`.
- **Queue length**: `queue.count()` → `queue.length`.
- **Add to a Pool**: `pool.spawn(item)` → `pool.add(item)` still returns `false` when full.
- **Append to a Queue**: `queue.add(item)` → `queue.append(item)` still drops a full queue's new item and fires `dropped`.
- **Append to a Ring**: `ring.push(item)` → `ring.append(item)` still overwrites the oldest item.
- **First Ring item**: `ring.oldest` → `ring.first`.
- **Last Ring item**: `ring.newest` → `ring.last`.
- **Select a Ring item**: `ring.sample(i)` → `ring[i]`, with zero selecting the newest item.
- **Select a Wave item**: `wave.entry_at(i)` → `wave[i]`.
- **Find a Pool item**: `pool.first(where: test)` → `find(pool, test)` returns the first matching live item.
- **Find list endpoints**: `first(xs)` and `last(xs)` now skip empty places on optional-slot lists; write `xs[0]` for the first place.

### Fixed

- **Select a collection**: Adding to a Pool or appending to and reading a Ring selected from a list now works without a compiler crash.
- **Collection spelling help**: Retired collection names point to their replacements, and automatic fixes preserve the surrounding expression.

## Language v0.68.0 · Lab & Guide v0.29.9 (2026-12-03)

### Breaking

- **Pipe steps**: `xs :> f()` → `xs |> f()`.
- **Read rising edges**: `b.rising()` → `b.rising`.
- **Read falling edges**: `b.falling()` → `b.falling`.
- **Check empty text**: `s.is_empty()` → `s.is_empty`.
- **Label count domains**: `e.count(0...255)` → `e.count(in: 0...255)`.
- **Label cycle domains**: `e.cycle(Color)` → `e.cycle(in: Color)`.
- **Join computed lists**: `append(xs, ys)` → `xs ++ ys`; function results work on either side too.
- **Clearer append guidance**: Adding one item points to `xs.append(item)`; the Guide explains each replacement.

## Language v0.67.6 · Lab & Guide v0.29.8 (2026-12-02)

### Breaking

- **Wave values must be constant**: `Wave(entries: [n, 29])` now fails to compile when `n` is a `var`, since it silently produced zeroes before. Make `n` a `const`, or use an ordinary list for changing data.

### Fixed

- **Wave value guidance**: The diagnostics reference explains which value changes and how to keep a Wave fixed.

## Language v0.67.5 · Lab & Guide v0.29.7 (2026-12-02)

### Breaking

- **Waves need their values**: `Wave()` and `Wave(entries: 17)` now fail to compile because they silently produced zeroes. Supply the complete list, such as `Wave(entries: [17, 29])`.

## Language v0.67.4 · Lab & Guide v0.29.7 (2026-12-02)

### Fixed

- **Reliable long histories**: Rings with more than 128 slots now return the correct newest and sampled values as their history wraps.

## Language v0.67.3 · Lab & Guide v0.29.7 (2026-12-02)

### Fixed

- **Larger wave tables**: Waves with more than 256 entries now return the right record when you select an index above 255.

## Language v0.67.2 · Lab & Guide v0.29.7 (2026-12-02)

### Fixed

- **Checked wave reads**: Reading past the end of a Wave now stops the program instead of returning unrelated data. Indexes the compiler can prove are in range cost nothing extra.
- **Wave lookup in the Guide**: The reference now shows the supported `entry_at(index)` spelling and explains its index bounds.

## Language v0.67.1 · Lab & Guide v0.29.6 (2026-12-02)

### Fixed

- **Keys beside a joystick**: Key reads reject joystick interference through another held key; conflicting keys read as released until the shared lines are free.
- **Keyboard guidance**: The Guide explains conflicting controls, and the cost report shows its keyboard advice once per program.

## Language v0.67.0 · Lab & Guide v0.29.5 (2026-12-02)

### Breaking

- **String search**: Search with `s.index_of(pattern)` or `index_of(s, pattern)`, replacing the String member `find`; list `find` still returns the first item passing a test.

### Added

- **Pipe String and growable list calculations**: Use `name |> trim() |> length` or call `length(trim(name))` directly; Pools and Rings keep their member readings.

### Fixed

- **Clearer call errors**: A list search on a String points to `index_of`, and changes written as free calls or pipes point to member calls such as `xs.pop()` and `name.append("!")`.
- **Call your own fields**: A callable struct field named `index_of` keeps working alongside String search.

## Language v0.66.0 · Lab & Guide v0.29.4 (2026-12-02)

### Fixed

- **Clearer Guide examples**: Comments, sample messages and cost figures in the Guide now match what the compiler does.

## Language v0.66.0 · Lab & Guide v0.29.3 (2026-12-02)

### Added

- **Set flags by case**: Read `flags[.poisoned]` or assign `true` or `false` to switch that case.

## Language v0.65.0 · Lab & Guide v0.29.2 (2026-12-02)

### Added

- **Growable list stacks**: Take the last item out with `xs.pop()`. Use a list that grows in place of `Deck`.

### Fixed

- **Clearer pop errors**: Calling `pop()` on a fixed list or String now names the missing member.

## Language v0.64.1 · Lab & Guide v0.29.1 (2026-12-02)

### Fixed

- **Timers beside ROM letters**: A canvas program with a `System.clock.interrupt` routine now keeps running that routine when it also uses a letter from a built-in font.

## Language v0.64.0 · Lab & Guide v0.29.1 (2026-12-02)

### Added

- **Compare whole structs**: Use `==` or `!=` on two values of the same named struct when every field can be compared.

## Language v0.63.0 · Lab & Guide v0.29.0 (2026-12-02)

### Added

- **RUN/STOP as a key**: A program that reads `.run_stop` or `System.keyboard.run_stop` now gets RUN/STOP like any other key, so an editor can cancel a prompt with it; hold RUN/STOP and press RESTORE to end such a program.
- **RUN/STOP in the Guide**: The keyboard reference explains how RUN/STOP ends a program and how to keep it as a key.

## Language v0.62.0 · Lab & Guide v0.28.1 (2026-12-02)

### Added

- **Long calculations in a sum**: In `work`, a helper can take several frames before its result is used in an addition or subtraction, as in `scan(input) + 1`.

## Language v0.60.0 · Lab & Guide v0.27.0 (2026-12-02)

### Added

- **Logbook**: A new Learn Adder example, just before Crew console: a 20-line text editor that splits, joins, cuts and pastes lines and saves pages to disk.

## Language v0.60.0 · Lab & Guide v0.26.13 (2026-12-02)

### Improved

- **Clearer assembly timing**: Adder uses its own count when it can and adds a note in the editor and cost report. If a block still needs a `cycles(...)` allowance and the compiler can show it is too low, the note asks you to raise it.

## Language v0.59.5 · Lab & Guide v0.26.12 (2026-12-02)

### Improved

- **Quicker start with built-in fonts**: A program that shows a built-in font now keeps its screen beside the character set the machine already has, so it no longer copies 4 KB of fonts at start-up and is about 90 bytes smaller.

## Language v0.59.4 · Lab & Guide v0.26.12 (2026-12-02)

### Improved

- **Faster manual work**: Fixed jobs whose only use is finish can deliver a proved answer directly. Short, fixed resume loops can trade file bytes for faster updates.

## Language v0.59.3 · Lab & Guide v0.26.12 (2026-12-02)

### Improved

- **Faster named actions**: Calling an action with one known target avoids copying a dispatch tag, while keeping the same argument checks and effects.

## Language v0.59.2 · Lab & Guide v0.26.12 (2026-12-02)

### Improved

- **Smaller changing helpers**: A resultless helper called once with known changing arguments can update those values as efficiently as writing out the assignments.

## Language v0.59.1 · Lab & Guide v0.26.12 (2026-12-02)

### Improved

- **Smaller sprite helpers**: A helper that passes coordinates directly into a sprite and fills in fixed fields can be as small and fast as writing the sprite binding out by hand.

## Language v0.59.0 · Lab & Guide v0.26.12 (2026-12-02)

### Added

- **Disk loads beside your own screen**: A program that shows its own list of text or colors and also loads or saves on the disk drive now compiles. The list is copied to the screen instead of shown in place, and the cost report says why.

## Language v0.58.0 · Lab & Guide v0.26.12 (2026-12-02)

### Added

- **Check assembly cycle allowances**: Adder catches an allowance that is too short for the assembly and shows the proved minimum in `adder costs --explain-frame`.

## Language v0.57.2 · Lab & Guide v0.26.12 (2026-12-02)

### Improved

- **Smaller screen-code grids**: Converting a whole grid of `Char` with `ScreenCode(...)` while the font can change now takes about a ninth of the code and half the time.

## Language v0.57.1 · Lab & Guide v0.26.12 (2026-12-02)

### Improved

- **Faster partial pages**: Showing some rows of one page from a list of `Char` pages, such as `System.screen.text[0..<20] <- pages[i][0..<20]`, now takes about a third of the time and a sixth of the code.

## Language v0.57.0 · Lab & Guide v0.26.12 (2026-12-01)

### Added

- **Choose between whole screens**: Bind the screen to an `if` or `match` over pages, such as `if ready then decks[i] else notice end`, and the program switches pages in a few cycles instead of running out of memory. Pages must be `ScreenCode`; whole screens of `Char` are still refused, with advice on converting them.

## Language v0.56.0 · Lab & Guide v0.26.12 (2026-12-01)

### Added

- **See what fills a frame**: Run `adder costs game.adder --explain-frame` to see the source paths and shared work that set the frame bound.

## Language v0.55.6 · Lab & Guide v0.26.12 (2026-12-01)

### Improved

- **Quicker page start**: Programs that flip between two text pages set them up a few cycles sooner, and some files are a few bytes smaller.

## Language v0.55.5 · Lab & Guide v0.26.12 (2026-12-01)

### Improved

- **Fewer memory trips**: Some frame handlers use fewer bytes and cycles by keeping a value in the processor after two branches join.

## Language v0.55.4 · Lab & Guide v0.26.12 (2026-12-01)

### Improved

- **Faster canvas updates**: The compiler can spend a few more bytes to keep a busy loop on one memory page when the worst frame saves at least 32 cycles on every video standard.

## Language v0.55.3 · Lab & Guide v0.26.12 (2026-12-01)

### Improved

- **Quicker start, smaller files**: Programs with text pages and other zero-page state begin a little sooner and some files are a few bytes smaller, because start-up no longer clears values it sets again straight away.

## Language v0.55.2 · Lab & Guide v0.26.12 (2026-12-01)

### Improved

- **Steadier text speed**: Text drawing no longer slows down when other code changes size and moves the character table across a memory page. Some text programs get smaller, and a few draw each frame faster for a few more bytes.

## Language v0.55.1 · Lab & Guide v0.26.12 (2026-12-01)

### Improved

- **Loop in changing assembly**: Copy or update a list in assembly with a counted loop, or declare its cycle budget when the compiler cannot count the iterations.

## Language v0.55.0 · Lab & Guide v0.26.12 (2026-12-01)

### Added

- **Wrap REU row fetches**: Fetch rows from a repeating bank range with `wrap:`. Rows a whole number of pages apart can transfer faster with or without wrapping.

## Language v0.54.0 · Lab & Guide v0.26.12 (2026-12-01)

### Added

- **State-changing assembly functions**: Write a struct's own fields or a function's `mut` arguments in assembly, with checked writes and a cycle bound at each call.

## Language v0.53.30 · Lab & Guide v0.26.12 (2026-12-01)

### Improved

- **Faster frame handlers**: Code under `when System.screen.frame` no longer checks a condition that is always true, saving a few bytes and cycles every frame.

## Language v0.53.29 · Lab & Guide v0.26.12 (2026-12-01)

### Improved

- **Faster repeated copies**: Generated loops can skip a larger alignment gap when it lowers the program's cycle bound within the same memory budget.

## Language v0.53.26 · Lab & Guide v0.26.12 (2026-11-30)

### Improved

- **Smaller assembly blocks**: A named number you use in an `asm` block, such as `lda #ink`, no longer takes a byte of its own, and a block that ends in a `jmp` or `rts` skips its unreachable exit byte.

## Language v0.53.25 · Lab & Guide v0.26.12 (2026-11-30)

### Improved

- **Smaller assembly handlers**: A variable that an `asm` block changes but nothing waits on no longer costs a spare byte or extra stores each frame.

## Language v0.53.24 · Lab & Guide v0.26.12 (2026-11-30)

### Improved

- **Quicker start for programs that print text**: A program that prints to the screen now clears and prepares its text in one pass, so Hello World starts about a quarter faster and its file is 32 bytes smaller.

## Language v0.53.23 · Lab & Guide v0.26.12 (2026-11-30)

### Improved

- **Lighter RUN/STOP check**: Every program spends less time each frame watching for RUN/STOP, and most programs are a few bytes smaller.

## Language v0.53.22 · Lab & Guide v0.26.12 (2026-11-30)

### Improved

- **Faster signed wrapping subtraction**: Subtracting with `-%` into ranges such as `Number<-2048...2047>` uses less memory and fewer cycles.

## Language v0.53.17 · Lab & Guide v0.26.12 (2026-11-30)

### Improved

- **Keep substantial compiler savings**: The compiler can choose a much smaller or faster build when a few bytes or cycles would otherwise rule it out.

## Language v0.53.16 · Lab & Guide v0.26.12 (2026-11-30)

### Fixed

- **Text using a font declared below it**: Writing characters to `System.screen.text` now uses the font bound to `System.screen.font` in that same frame, even when the font binding appears later in your file.

## Language v0.53.11 · Lab & Guide v0.26.12 (2026-11-30)

### Improved

- **Smaller clamped updates**: Updates such as `n = n +| 3` skip a limit they cannot cross while keeping the same range.

## Language v0.53.10 · Lab & Guide v0.26.12 (2026-11-30)

### Fixed

- **Slice assignments inside functions**: Assigning to a slice with a computed endpoint such as `cells[left..<(left + 3)] = cells[0..<3]` now compiles inside a function body just as it does in a loop or handler.

## Language v0.53.9 · Lab & Guide v0.26.12 (2026-11-30)

### Fixed

- **Conversions around list helpers**: Wrapping a list helper such as `count(values[i])` in a matching `Number<...>(...)` conversion now compiles and still checks the index on `values[i]`.

## Language v0.53.8 · Lab & Guide v0.26.12 (2026-11-30)

### Fixed

- **Reused numbers after assignment**: Updating a variable and then multiplying or repeatedly adding it no longer combines the new value with a factor from before the update.

## Language v0.53.7 · Lab & Guide v0.26.12 (2026-11-30)

### Improved

- **Reuse fast memory**: Startup and frame handlers can reuse fast-memory cells for values they no longer need, leaving more room for busy parts of your program.

## Language v0.53.6 · Lab & Guide v0.26.12 (2026-11-30)

### Improved

- **Steadier startup**: Shared decoding, arithmetic and data-copy loops keep their speed as your program changes, with any added padding shown in the cost report.

## Language v0.53.5 · Lab & Guide v0.26.12 (2026-11-30)

### Improved

- **Keep faster memory reads**: Memory-load savings survive startup layout changes when they pay for the extra work within one frame.

## Language v0.53.4 · Lab & Guide v0.26.12 (2026-11-29)

### Improved

- **Scaling by the same number**: `n * 2 / 2` is now just `n`, so it skips the slow 32-bit multiply and divide and still checks that the answer fits.

## Language v0.53.3 · Lab & Guide v0.26.12 (2026-11-29)

### Improved

- **Short text on a full row**: Binding a short String to a whole screen row now updates only its own cells; the rest of the row is filled with spaces once, when the program starts.

## Language v0.53.2 · Lab & Guide v0.26.12 (2026-11-29)

### Improved

- **Faster record updates**: `pair = Pair(x: pair.x + 1, y: pair.y)` now stores only the field that changes, as `pair.x = pair.x + 1` does.
- **Output groups bound once**: An `output` group bound to one simple value now costs what writing each output out by hand does.

## Language v0.53.1 · Lab & Guide v0.26.12 (2026-11-29)

### Improved

- **Faster collection pipelines**: `xs |> map(f) :> filter(g)` now builds its answer in place instead of copying each stage's list, so it runs as fast as writing each element out by hand.
- **Faster sums over short lists**: A `for` loop that adds each item of a short list to a total now runs as the sum written out, when the total can't overflow.
- **Faster small rings**: A `Ring` of up to eight small items that a program only pushes and samples now costs what shifting a list by hand does.

## Language v0.53.0 · Lab & Guide v0.26.12 (2026-11-29)

### Added

- **Save with a binding**: `saved: Result of Receipt? <- System.drive[8].save("best", record)` saves `record` each time it changes and holds what the drive answered. Nothing is saved at start, and a value that changes every frame is refused, since each change writes the disk.

### Improved

- **Load status**: The example saves its best score with a binding and shows the read and the save on their own lines.

## Language v0.52.1 · Lab & Guide v0.26.12 (2026-11-29)

### Improved

- **Faster calls that pass a list**: A function called from several places no longer copies a list argument at every call when it is cheaper to read the list where it lies or hand it over by address.

## Language v0.52.0 · Lab & Guide v0.26.12 (2026-11-29)

### Added

- **Fixed-size messages**: Declare a message with `wire Name(bytes: N)` and place each field at a byte or at bits. `Name.decode(bytes)` gives the value, or `nil` when the bytes are malformed, and `value.encode()` gives the bytes back. Both compile to about the code you would write by hand.
- **Share a message layout**: `adder layout program.adder Name` prints a wire's layout as JSON, so a tool on another computer can build its side of the message from the same declaration.

### Improved

- **Taking a high byte needs no check**: `Number<u8>(word.shift_right(8))` now knows its result fits in a byte, so it no longer adds a range check.

## Language v0.51.2 · Lab & Guide v0.26.12 (2026-11-29)

### Improved

- **More fast memory**: Busy programs can keep more values in fast memory, reducing frame work with a small memory and startup cost to preserve BASIC's state.

## Language v0.51.1 · Lab & Guide v0.26.12 (2026-11-20)

### Fixed

- **Keep saved fractions exact**: Fractional numbers now retain their full value when saved and loaded in the reference interpreter, including inside records and lists.

## Language v0.51.0 · Lab & Guide v0.26.12 (2026-11-20)

### Added

- **Fonts built from the machine's letters**: `Font(fn(c) -> Glyph)` builds a font one character at a time, and `Font.lowercase[c]` or `Font.uppercase[c]` keeps the machine's own glyph for any character you don't redraw. The program copies those glyphs from the computer at startup or after a load, so its files never carry them.
- **Look up a font by character**: `font[Char("#")]` gives the glyph that character shows in that font.
- **Match a character by its quote**: In a `match` on a `Char`, write the character itself as the pattern, as in `"#" -> wall`.
- **Longer function values**: Inside brackets, a function value can start its body on the line after `->`, so a `match` reads naturally inside a call.

### Improved

- **Art by level**: Its deck fonts keep the machine's letters and redraw only the five map tiles, so the example no longer carries its own alphabet.

## Language v0.50.2 · Lab & Guide v0.26.12 (2026-11-20)

### Improved

- **Lighter lists from data**: Mapping a constant list into a fixed list or sprite formation can now take the same space and frame work as writing out the results, while keeping checks and snapshots where needed.

## Language v0.50.1 · Lab & Guide v0.26.12 (2026-11-19)

### Fixed

- **Accurate sprite hits**: Sprites hidden by the upper or lower border no longer report hits against hidden screen graphics.

## Language v0.50.0 · Lab & Guide v0.26.11 (2026-11-19)

### Added

- **Build sprite formations from data**: Use `map`, a bounded loop or a function returning `Sprite` to prepare raster sprite rows with the same interrupt cost as a literal formation; foreground construction still counts toward your frame budget.
- **Read bindings in callbacks**: A function expression can capture a binding's current ordinary value when it is created, keeping that snapshot for its later synchronous calls.

## Language v0.49.0 · Lab & Guide v0.26.11 (2026-11-19)

### Breaking

- **One row for the screen**: `interrupt(line:)` and `deadline(line:)` now use picture rows, matching sprites and color bands: row 0 is the top of the picture, and negative rows are in the upper border. Existing calls using chip raster lines need 51 subtracted from their `line:` argument; the examples and Guide already use picture rows.

## Language v0.48.4 · Lab & Guide v0.26.11 (2026-11-19)

### Improved

- **Scroll colors beside a sprite**: A single unexpanded sprite with a fixed Y position can fit beside a scrolling color grid when its early raster binding finishes before drawing begins.

## Language v0.48.3 · Lab & Guide v0.26.11 (2026-11-19)

### Improved

- **Smaller, quicker programs**: The compiler removes more values that are loaded but never used, so many programs shrink by a few bytes and run a few cycles faster, and programs that work with strings often shrink by about 100 bytes.

## Language v0.48.2 · Lab & Guide v0.26.11 (2026-11-19)

### Fixed

- **Keep frame values fast**: Adding work to `when start` no longer pushes frequently used frame values out of fast memory, and the cost report names values that stay in ordinary RAM.

## Language v0.48.1 · Lab & Guide v0.26.11 (2026-11-18)

### Improved

- **Smaller programs**: Programs leave out start-up code they never use, so an empty program is now 179 bytes instead of 246.
- **Quicker start**: A program that never checks whether it runs on PAL or NTSC no longer waits up to a frame at start to find out.
- **Fewer missed speedups**: The compiler no longer turns down a faster version of your program just because it takes a few more cycles once at startup.
- **Lighter spare-time work**: Each frame of `work` returns to the wait directly, without an extra jump.

## Language v0.48.0 · Lab & Guide v0.26.11 (2026-11-18)

### Breaking

- **Catch counts that run out**: Adder refuses a count of a never-ending frame event or beat when nothing can restart it, and suggests `.cycle()` to wrap or `.countdown(from:)` to stay at an end.

### Fixed

- **Clearer frame limits**: When scrolling colors and raster sprites take too long, the error names the video standard and how many cycles the frame is over budget.

## Language v0.47.0 · Lab & Guide v0.26.11 (2026-11-18)

### Added

- **Use region rows directly**: Read and bind a region’s text and color rows with local coordinates, and read its camera through `.scroll.x` and `.scroll.y`.
- **Fill screen-code rows with short text**: `ScreenCode("READY")` can fill a wider fixed row, with spaces converted through the same font map as the text.

## Language v0.46.1 · Lab & Guide v0.26.11 (2026-11-18)

### Improved

- **Cartridges start sooner**: A Magic Desk or EasyFlash cartridge reaches your program about 1.6 seconds sooner after power-on.

### Fixed

- **Leave a cartridge program**: Pressing RUN/STOP in a program started from a cartridge now restarts the computer into BASIC, showing `READY.`

## Language v0.46.0 · Lab & Guide v0.26.11 (2026-11-17)

### Added

- **Drop stale work**: Add `.latest()` to a bound job, as in `route <- route_to(target).latest()`, to start again with new inputs instead of finishing an out-of-date run. The binding keeps its last finished answer, and if inputs change too fast for any run to finish, runs finish again until they settle.
- **Build tables with windows**: Constant builders can fill a fixed-width slice at a calculated position, just like writing its cells one by one.

### Improved

- **Lighter status lines**: Full 40-character lines built with `++` and `digits()` need less temporary storage and less work.
- **Smaller changing rows**: Rows built from current values take less code to show as text or colors.
- **Smaller blank grids**: Filling a stored grid with a font’s space uses less code, at the cost of more work for the one-time fill.
- **Smaller grid copies**: Showing rows from a stored grid uses less code, including character conversion with a chosen font. Startup estimates can be higher.

### Fixed

- **Search from a scrolling helper**: Use `find_index` and other list callbacks inside helpers that read a `Scrollable` value without compiler errors.
- **Recognize a reserved word**: Using a word such as `at` as a parameter name now explains that it is reserved and suggests renaming it.

## Language v0.45.4 · Lab & Guide v0.26.11 (2026-11-17)

### Fixed

- **Choose a screen color**: Use an `if` or `match` directly to choose one color for the screen.
- **Find errors in included files**: Bracket errors point to the included file and its own line numbers.
- **Keep list labels together**: Formatting keeps comments beside their list items, including nested lists.
- **Load a different file**: Changing a load's filename or retry counter starts a fresh read.
- **Keep art on disk**: Matching an enum case no longer keeps a same-named font's pixels in memory.
- **Name a chosen font**: Select a loaded font through another binding, or load one while showing a fixed font, without compiler errors.

## Language v0.45.3 · Lab & Guide v0.26.11 (2026-11-13)

### Fixed

- **Loops in `work` stop where you say**: A loop such as `for i in 0..<n` inside `work` now runs `n` times. Before, it always ran to the largest value `n` could hold, which gave wrong answers.

## Language v0.45.2 · Lab & Guide v0.26.11 (2026-11-13)

### Fixed

- **Bound jobs take turns**: When several bound `work` jobs share the time left in a frame, each now gets its turn, so one busy job can no longer keep another waiting forever. Answers may arrive on different frames than before, and a tight `.within(frames: n)` may need a larger number when jobs share time.

## Language v0.45.1 · Lab & Guide v0.26.11 (2026-11-13)

### Fixed

- **Work inside a `match` case that names its value**: Binding a `work` job inside a case such as `t ->` now compiles. The job starts over whenever that value changes, like everything else in the case.

## Language v0.45.0 · Lab & Guide v0.26.11 (2026-11-13)

### Added

- **Work written like a function**: Declare `work name(inputs): Result` and call it as `name(inputs)`, with no type needed in front. Work with no inputs is fine too. The `work Type.name(...)` form stays for work that belongs to a value.

## Language v0.44.0 · Lab & Guide v0.26.11 (2026-11-12)

### Breaking

- **Progress needs `publish`**: Reading `answer.progress` from `work` that never says `publish value` is now refused, with a message showing where to add it. Before, it compiled and showed nothing.

### Changed

- **Clearer help for a first `work`**: Writing `work name(...)` without a type now explains the `work Type.name(value: Type): Result` form and how to call it.

## Language v0.43.1 · Lab & Guide v0.26.11 (2026-11-12)

### Fixed

- **Bound work fits where hand-driven work fits**: A `work` job bound with `<-` is no longer refused for time when the same job fits if a handler runs it with `job.resume()`.
- **`changed` offered for job answers**: Typing `when answer.` on a bound `work` answer now suggests `changed`, and hovering it explains it.

## Language v0.43.0 · Lab & Guide v0.26.11 (2026-11-11)

### Added

- **Hand a job several values at once**: Call bound `work` on a struct built in place, as in `answer <- View(x: a, y: b).total()`. The job takes a copy of the values when it starts and runs again when any of them has changed.

### Fixed

- **First mistake reported first**: When two named arguments to a `work` call are both wrong, Adder now reports the one written first.

## Language v0.42.3 · Lab & Guide v0.26.11 (2026-11-11)

### Fixed

- **Bound work on structs**: A bound `work` job called on a struct, such as `answer <- view.total()`, compiles again. Version 0.42.0 refused it with a message about `!=`.

## Language v0.42.2 · Lab & Guide v0.26.11 (2026-11-11)

### Changed

- **Draw a job's answer directly**: Show the picture from a bound `work` job with `pixels(image ?? blank, ...)`. It now costs the same as copying each finished picture into a variable first, so you no longer need the extra variable.

## Language v0.42.1 · Lab & Guide v0.26.11 (2026-11-11)

### Fixed

- **Fallbacks for job answers**: Naming a fallback such as `field <- answer ?? blank` and drawing it now compiles; some picture widths stopped the compiler with an internal error.
- **Small answers stay put**: A one-byte answer from a bound `work` job is no longer lost while the job runs again.

## Language v0.42.0 · Lab & Guide v0.26.11 (2026-11-11)

### Breaking

- **Bound work always finishes**: When an input changes while a bound `work` job is running, the job now finishes first and then runs again with the newest values, and the binding keeps its last answer in the meantime. Before, the job restarted on every change, so an input that changed every frame meant no answer at all. To drop stale work, assign a new job in a handler.

## Language v0.41.0 · Lab & Guide v0.26.11 (2026-11-11)

### Breaking

- **Clearer names for running a job by hand**: A job kept in a variable now uses `job.resume()` to do its next part and `job.finish()` to do everything that is left. These replace `job.step()` and `job.run()`.

## Language v0.40.3 · Lab & Guide v0.26.11 (2026-11-10)

### Changed

- **Faster line edits**: Inserting or removing a line in a list of long text lines is much quicker, so a text editor can do it within one frame. Reading a line from such a list takes slightly longer, and the cost report shows which lists work this way.

## Language v0.40.2 · Lab & Guide v0.26.11 (2026-11-10)

### Fixed

- **Inserting text into a list**: `lines.insert("NEW LINE", at: 1)` now stores the text correctly. Before, inserting text written in quotes could garble the new line.

## Language v0.40.1 · Lab & Guide v0.26.11 (2026-11-10)

### Changed

- **More room for keyboard programs**: When a program handles a key on one frame and redraws on another, Adder no longer counts both against the same frame, so more programs fit. Your program runs exactly as before; only the estimate is tighter.

## Language v0.40.0 · Lab & Guide v0.26.11 (2026-11-10)

### Added

- **Share helper loops**: A pure helper function or method with a long loop can now be called from more than one `work`, and each job keeps its own place in the loop. Each extra `work` that calls it adds its own copy of the helper's code, so the program grows.

## Language v0.39.4 · Lab & Guide v0.26.11 (2026-11-10)

### Fixed

- **Fixed calculations in unused branches**: A program that repeats a fixed calculation, such as `103 - 45`, inside a branch that never runs now compiles instead of stopping with an internal error.

## Language v0.39.3 · Lab & Guide v0.26.11 (2026-11-09)

### Changed

- **Faster moving line drawings**: When every line on a canvas moves, Adder compares the cost of clearing the old area once with erasing each line, so small drawings redraw sooner too.

## Language v0.39.2 · Lab & Guide v0.26.11 (2026-11-09)

### Changed

- **Faster moving line drawings**: When every line on a canvas moves, Adder clears the old area once instead of repairing each line, so pictures redraw sooner.

## Language v0.39.1 · Lab & Guide v0.26.11 (2026-11-09)

### Changed

- **Quicker large compiles**: Large programs such as Snake duel can compile sooner and produce the same C64 program.

## Language v0.39.0 · Lab & Guide v0.26.11 (2026-11-08)

### Changed

- **Faster whole pictures**: Calculate a complete pixel image in `work` for smaller programs and quicker updates that repaint only changed rows.
- **Canvas pixels and named colors**: Draw editable pixel rows, recolor pictures through enum values, and build optional stroke and picture lists with `map` or `zip_with`.
- **Move pixel fields**: Canvas pixel rows follow the whole-pixel camera, and enums with shared values can also promise protocol members.

## Language v0.38.1 · Lab & Guide v0.26.10 (2026-11-08)

### Changed

- **Faster text padding**: Shorter Strings fill fixed text lines faster, including struct fields and screen rows, while keeping their length checks.

## Language v0.38.0 · Lab & Guide v0.26.10 (2026-11-08)

### Breaking

- **Share view helpers**: Use protocols to share helpers and scroll ordinary text beside a fixed 40-column HUD; this replaces the screen's fine-scroll offsets with whole-pixel camera coordinates.

## Language v0.37.0 · Lab & Guide v0.26.9 (2026-11-08)

### Changed

- **Lighter sprite rows**: Raster sprites take less time and space, and a fixed sprite can stay on screen without an interrupt or repeated preparation.
- **More sprites over terrain**: Show complete sprites at fixed raster rows with `on System.screen.interrupt(line:)` and reuse a slot after its earlier sprite finishes, with checked timing and one completed view for sprites and scrolling terrain.

## Language v0.36.0 · Lab & Guide v0.26.8 (2026-11-08)

### Changed

- **Leave calculations early**: Use `guard condition else value` in a function or op to return a fallback and keep the remaining calculation easy to read.

## Language v0.35.0 · Lab & Guide v0.26.7 (2026-11-08)

### Changed

- **Load art by level**: Use `System.drive[8].load` to read fonts, sprites and sprite lists from art companions bundled with your disk or cartridge.

## Language v0.34.1 · Lab & Guide v0.26.6 (2026-11-08)

### Changed

- **More room for art**: Programs can reuse a packed font or sprite copy's memory after startup, with a little more loading work when an owned screen holds the copy.

## Language v0.34.0 · Lab & Guide v0.26.6 (2026-11-08)

### Changed

- **Short text fits**: Fill a fixed text destination with a shorter literal or String, and Adder adds the remaining spaces; text that is too long still reports both lengths.

## Language v0.33.1 · Lab & Guide v0.26.5 (2026-11-08)

### Changed

- **Loads finish in the interpreter**: Typed loads now return a value or a named failure without an explicit frame clock, and `attempt:` starts a fresh read.

## Language v0.33.0 · Lab & Guide v0.26.5 (2026-11-08)

### Changed

- **Call shared assembly helpers**: The compiler now counts bounded startup helpers automatically, so you can leave out `cycles(...)` when it can count every call; keep an allowance for helpers it cannot count.

## Language v0.32.4 · Lab & Guide v0.26.4 (2026-11-08)

### Changed

- **Format nested choices**: Formatting keeps nested `match` and `if` expressions intact, so your program still compiles and behaves the same way.

## Language v0.32.3 · Lab & Guide v0.26.4 (2026-11-08)

### Changed

- **Faster loops over lists**: Loops that update one list from another, like a field of cells, now run several times faster when you write them the natural way, and sums that always fit skip their clamping.

## Language v0.32.2 · Lab & Guide v0.26.4 (2026-11-08)

### Changed

- **Slightly smaller, faster programs**: Some value copies now take one instruction instead of two.

## Language v0.32.1 · Lab & Guide v0.26.4 (2026-11-08)

### Changed

- **Faster loops over grids**: Index arithmetic that stays the same inside a loop is now worked out once, so a loop like `field[base + col * 64 + row]` runs about five times faster by static estimate.

## Language v0.32.0 · Lab & Guide v0.26.4 (2026-11-08)

### Breaking

- **Fetch rows with a slice**: Fill several rows from the RAM expansion with `reu.fetch(into: mut back[13..<25], bank: 0, offset: 6656, stride: 512)`. `reu.fetch_rows` is gone; pass a slice of rows to `reu.fetch` instead.

## Language v0.31.0 · Lab & Guide v0.26.3 (2026-11-08)

### Breaking

- **Multiply then divide naturally**: Write `a * b / c` and Adder keeps the exact product, so `30000 * 2 / 2` gives `30000` instead of overflowing. `Number.mul_div` is gone; write `a * b / c` instead.

## Language v0.30.0 · Lab & Guide v0.26.2 (2026-11-08)

### Breaking

- **Clearer load errors**: A damaged file now fails with `.damaged`, and a file saved as a different type fails with `.wrong_type`. Code that matched `.device_error(code: 74)` for these should match the new names; `.device_error` now carries only errors the drive reports.

## Language v0.29.2 · Lab & Guide v0.26.1 (2026-11-07)

### Changed

- **Faster feedback while you type**: In VS Code, errors and warnings appear right after each edit instead of waiting for cost figures, and costs are worked out only while you're looking at them.

## Language v0.29.1 · Lab & Guide v0.26.1 (2026-11-07)

### Fixed

- **Clear text errors**: Text with a backtick, brace or tilde now gets a clear error instead of showing spaces, because the C64 font has no picture for them. `ScreenCode("...")` still accepts them for custom-font tiles.

## Language v0.29.0 · Lab & Guide v0.26.1 (2026-11-07)

### Added

- **Place assembly programs**: Use `--origin` and `--limit` with `adder compile --asm` to choose where your assembly program loads and keep it inside a memory range.

## Language v0.28.2 · Lab & Guide v0.26.1 (2026-11-06)

### Changed

- **Smaller constant products**: Multiplying a small range of whole numbers by a constant can make your program smaller and faster, while mapped inputs keep their overflow checks.

## Language v0.28.1 · Lab & Guide v0.26.1 (2026-11-06)

### Changed

- **Smaller mapped programs**: Programs using mapped memory take less space and do less work each frame when nothing watches that memory for changes.

## Language v0.28.0 · Lab & Guide v0.26.1 (2026-11-06)

### Fixed

- **Edit as the Lab opens**: Replacing the starting example keeps your text without joining it to the example.

## Language v0.28.0 · Lab & Guide v0.26.0 (2026-11-06)

### Added

- **Choose your C64 colors**: Choose Vibrant or Realistic colors in the Lab, player and VS Code emulator, even before Run, and keep your choice on your device.

## Language v0.27.7 · Lab & Guide v0.25.9 (2026-11-06)

### Changed

- **Faster compiles**: Larger games such as Snake Duel compile about 9% faster.

## Language v0.27.6 · Lab & Guide v0.25.9 (2026-11-06)

### Changed

- **Faster compiles**: Larger programs such as Crew Console compile about 26% faster.

## Language v0.27.5 · Lab & Guide v0.25.9 (2026-11-06)

### Fixed

- **Reachable emulator actions**: Scroll through every emulator menu action, including Settings, in short tablet and phone layouts.

## Language v0.27.5 · Lab & Guide v0.25.8 (2026-11-06)

### Fixed

- **Know your final foe**: Undercrypt keeps the bone guard's name after a fatal counterattack instead of naming a crypt wraith.

## Language v0.27.5 · Lab & Guide v0.25.7 (2026-11-06)

### Fixed

- **Steady color updates**: Changing one color in a region is now a little faster and takes the same time every frame on a real C64.

## Language v0.27.4 · Lab & Guide v0.25.7 (2026-11-06)

### Fixed

- **Room for more screens**: Programs that combine large data with several owned screens now compile instead of running out of room.

## Language v0.27.3 · Lab & Guide v0.25.7 (2026-11-06)

### Changed

- **Lighter emulation**: The emulator now does its housekeeping only when something is about to happen, so the Lab and VS Code use less computer time per frame. Programs keep exactly the same timing.

## Language v0.27.3 · Lab & Guide v0.25.6 (2026-11-06)

### Changed

- **Faster picture drawing**: The emulator now draws the screen eight pixels at a time, so the Lab and VS Code use much less computer time per frame.

## Language v0.27.3 · Lab & Guide v0.25.5 (2026-11-06)

### Fixed

- **Unused addresses read like a real C64**: Reading an unused I/O address, or the unused top bits of color memory, now gives the same value a real C64 gives.

## Language v0.27.3 · Lab & Guide v0.25.4 (2026-11-06)

### Changed

- **Lighter video emulation**: The emulator now plans each screen line's video work once instead of on every cycle, so the Lab and VS Code use less computer time per frame.

## Language v0.27.3 · Lab & Guide v0.25.3 (2026-11-06)

### Changed

- **Lighter timer emulation**: The emulator now updates the C64's timer chips only when something is about to change, so the Lab and VS Code use less computer time per frame.

## Language v0.27.3 · Lab & Guide v0.25.2 (2026-11-06)

### Changed

- **Faster fast-forward**: Fast-forward with sound off no longer pauses every few frames, so programs get ahead faster in the Lab.

## Language v0.27.3 · Lab & Guide v0.25.1 (2026-11-06)

### Fixed

- **Clearer drawing helpers**: A function that builds a drawing now tells you when it reads a changing value that must be passed in as a parameter, as other functions do.

## Language v0.27.2 · Lab & Guide v0.25.1 (2026-11-06)

### Fixed

- **Frame messages point at the frame**: When a frame has too much work, the message now names a line that runs every frame, never the start-up code in `when start`.

## Language v0.27.1 · Lab & Guide v0.25.1 (2026-11-06)

### Fixed

- **Paddles on a canvas**: Small canvas programs that use a paddle now compile, and still wait the time a paddle needs before its first reading.

## Language v0.27.0 · Lab & Guide v0.25.0 (2026-11-05)

### Added

- **Names in your own language**: Name variables, functions and types in any script, such as `größe` or `距離`; keywords stay in English.
- **Type names with any capital**: A name that starts with a capital letter in any alphabet, such as `Ölfass`, names a type.
- **Comments in any language**: Write comments with any characters, emoji included.
- **Look-alike names are caught**: Two names that look the same but use different letters, such as Latin `cop` and Cyrillic `сор`, get a message that points at both.

### Fixed

- **One message per stray character**: A character Adder can't read is reported once, and the rest of your program is still checked.

## Language v0.26.0 · Lab & Guide v0.24.1 (2026-11-05)

### Changed

- **One set of icons**: Every button in the Lab now uses the same icon style, and close, check and arrow buttons keep their size in any font.

## Language v0.26.0 · Lab & Guide v0.24.0 (2026-11-05)

### Added

- **Reload a local folder**: Choose Reload from folder in the Project menu to pick up files changed outside the Lab. Unsaved edits stay in the folder's recovery copy under Saved in this browser.

## Language v0.26.0 · Lab & Guide v0.23.0 (2026-11-05)

### Added

- **EasyFlash with an REU**: Cartridges marked REU-aware now load with an REU enabled, as on the 1541 Ultimate; build one with `adder compile --cartridge easyflash --reu-aware`. Standard EasyFlash cartridges still need REU None.

## Language v0.25.9 · Lab & Guide v0.22.1 (2026-11-03)

### Fixed

- **List updates in loops**: Programs that store a variable declared inside a loop into a list now compile.

## Language v0.25.8 · Lab & Guide v0.22.1 (2026-11-03)

### Improved

- **Faster picture builds**: Programs with layered pictures compile sooner, and the finished program and its checks stay the same.

## Language v0.25.7 · Lab & Guide v0.22.1 (2026-11-03)

### Improved

- **Faster builds with loops**: Programs with loops compile sooner, and the finished program and its checks stay the same.

## Language v0.25.6 · Lab & Guide v0.22.1 (2026-11-02)

### Improved

- **Faster picture builds**: Programs with layered pictures and page colors compile sooner, and the finished program and its checks stay the same.

## Language v0.25.5 · Lab & Guide v0.22.1 (2026-11-02)

### Improved

- **Faster headless emulation**: Programs that pause picture updates use less computer time while the C64 hardware keeps running.

## Language v0.25.5 · Lab & Guide v0.22.0 (2026-11-02)

### Improved

- **Faster list fills**: Loops that fill a byte list with the same value can use less memory and leave more time in each frame.

### Fixed

- **Remember lists in ops**: Calls to an `op` can remember each list item's previous value without a compiler error.
- **Meet frame deadlines**: Programs can meet a handler's deadline by using larger, faster copies of long values.
- **Current calculations**: A loop that reads a calculation again after changing one of its inputs now gets the updated value.

## Language v0.25.4 · Lab & Guide v0.22.0 (2026-11-01)

### Added

- **Run without drawing**: Headless emulator programs can pause picture updates while the C64's hardware keeps running.

### Fixed

- **Clean video changes**: Switching between PAL and NTSC clears unused picture rows in the emulator.

## Language v0.25.4 · Lab & Guide v0.21.3 (2026-11-01)

### Changed

- **Lighter C64 emulation**: The C64 emulator in the Lab and VS Code needs less computer time per frame.

## Language v0.25.4 · Lab & Guide v0.21.2 (2026-10-31)

### Fixed

- **Crew registration cursor**: The cursor stays visible after you type all 24 characters of an answer.

## Language v0.25.4 · Lab & Guide v0.21.1 (2026-10-31)

### Fixed

- **Brighter colors in VS Code**: The extension's emulator now includes the SaturatedC64 palette used by the Lab.

## Language v0.25.3 · Lab & Guide v0.21.1 (2026-10-31)

### Changed

- **Brighter C64 colors**: The emulator now uses the SaturatedC64 palette for a more colorful picture.

## Language v0.25.3 · Lab & Guide v0.21.0 (2026-10-31)

### Added

- **Join the community**: Open the Adder Discord from the Lab toolbar or the phone's More menu, just before Ko-fi.

## Language v0.25.3 · Lab & Guide v0.20.0 (2026-10-31)

### Fixed

- **Reliable numeric conversions**: Converting a local value named `after` or another built-in member name no longer crashes the compiler.

## Language v0.25.2 · Lab & Guide v0.20.0 (2026-10-31)

### Fixed

- **Clearer region name errors**: When a local name repeats a screen region, Adder points to the conflicting declaration and asks for a different name.

## Language v0.25.1 · Lab & Guide v0.20.0 (2026-10-31)

### Fixed

- **Clearer font errors**: Oversized font collections now show a memory error instead of crashing the compiler.

## Language v0.25.0 · Lab & Guide v0.20.0 (2026-10-29)

### Added

- **Optional paths**: Use `nil` for a whole path in a fixed `paths.lines()` list to erase it while keeping its place and any paths that cross it.

## Language v0.24.0 · Lab & Guide v0.20.0 (2026-10-29)

### Added

- **Multiply then divide**: Use `Number.mul_div(a, b, c)` to multiply then divide when the product is too large for ordinary arithmetic. Inputs and the result must be whole numbers from `-32768` to `32767`.

## Language v0.23.0 · Lab & Guide v0.20.0 (2026-10-29)

### Added

- **Helpers in work**: A `work` block can now spread a bounded loop inside a named pure function across several frames. This works when the call is the whole value of a local variable or the block's final result.

## Language v0.22.8 · Lab & Guide v0.20.0 (2026-10-29)

### Improved

- **Smaller multiplication**: Multiplying a whole number in `-112...112` by a fraction in `-1.0...1.0` can take less program space and work, with the same numeric checks.

## Language v0.22.7 · Lab & Guide v0.20.0 (2026-10-29)

### Improved

- **Smaller division**: Dividing an unsigned whole number by a changing byte can take less program space and work, with the same zero and range checks.

## Language v0.22.6 · Lab & Guide v0.20.0 (2026-10-29)

### Fixed

- **Records from work**: `work` can return a record from either `if` branch, including a branch that creates local values.

## Language v0.22.5 · Lab & Guide v0.20.0 (2026-10-29)

### Improved

- **Smaller work programs**: Lists filled with constant values inside `work` can take less program space, at the cost of more setup time. Tight frame budgets keep the faster form.

## Language v0.22.4 · Lab & Guide v0.20.0 (2026-10-29)

### Fixed

- **Stepped work loops**: Consecutive bounded loops in `work` no longer get a false frame-limit error when each part fits the frame budget.

## Language v0.22.3 · Lab & Guide v0.20.0 (2026-10-29)

### Fixed

- **Characters in expressions**: `Char("A")` stays a character when you compare it, pass it to a function or put it in a list.

## Language v0.22.2 · Lab & Guide v0.20.0 (2026-10-29)

### Fixed

- **Filling nested lists**: Nested list fields such as `(cells: [1, 2])` now fill each row with the value written for it.

## Language v0.22.1 · Lab & Guide v0.20.0 (2026-10-29)

### Fixed

- **Shared assembly deadlines**: Deadline checks now count the time of verified, bounded shared assembly routines that declare `cycles(...)`.

## Language v0.22.0 · Lab & Guide v0.20.0 (2026-10-29)

### Added

- **Loop over text and lists**: `for c in line` reads each character, and `for i in 0..<line.length` visits its positions. `for x in xs` also works with lists that grow.

### Changed

- **Less copying with text**: Functions, methods and list helpers can read lines without extra copies. `kept = lines |> filter(f)` can also fill `kept` directly.
- **Quicker line lengths**: `lines[row].length` now needs less work.
- **Lower frame estimates**: The compiler's worst-case frame estimates are lower for Sensor Desk, Snake Duel and Undercrypt.

### Fixed

- **Filtering long lines**: Filtering strings with a capacity of 255 or more no longer drops characters. A failed callback leaves the previous result unchanged.

## Language v0.21.0 · Lab & Guide v0.19.0 (2026-10-28)

### Breaking

- **Slicing a string**: Write `name[0..<5]` instead of `name.slice(start: 0, end: 5)`, the same way you slice a list. A binding of a slice follows the string, and a `var` copies it.
- **Emptying a slot**: On a list of optionals, write `windows[2] = nil` instead of `windows.remove(at: 2)`. `remove` now always closes the gap.

### Added

- **Insert and remove in a string**: `line.insert("x", at: 3)` and `line.remove(at: 3)` change a string where it lies. A full string refuses an insert and stays as it was.
- **Lists that grow**: `[up to 20 of String<38>]` holds up to 20 lines, with `append`, `insert(item, at:)`, `remove(at:)`, `clear()` and `length`.
- **Helpers on lists that grow**: `map`, `filter`, `find`, `reduce` and the other list helpers work on the items the list holds, and `filter` leaves no gaps.
- **Slices and comparison**: `lines[2..<5]` slices a list that grows, and `a == b` and `when lines.changed` look at the items a list holds, not the spare places behind them.
- **Any capacity**: A parameter written `xs: [up to n of String<38>]` takes a list that grows of any capacity.
- **Saving lists that grow**: `save` and `load` keep a list's length. Loading a file with more items than the list holds fails with `.device_error(code: 74)` and leaves the list as it was.

### Fixed

- **Inserting named values**: List inserts keep the item and position they first read, including values named through bindings to the list's own items.
- **Emptied places**: In a list of optional numbers or records, `==` and `when xs.changed` now treat every `nil` alike. Emptying a place that was already empty no longer counts as a change, whatever it held in between.

## Language v0.20.0 · Lab & Guide v0.18.0 (2026-10-28)

### Breaking

- **Placed text has a new spelling**: Write `System.screen.content <- Text("SCORE").at(row: 0, col: 2)` instead of `System.screen.text <- Text(row: 0, col: 2, content: "SCORE")`. Add `.width(16)`, `.height(3)` or `.wrapped(.word)` for a box. `System.screen.text` is now only the grid of character cells.
- **Text parts join with `++`**: Write `Text("SCORE ") ++ Text(score.digits(4)).ink(.yellow)` instead of a list of parts with `color:`. Text color is now always spelled `ink`.
- **Justified text**: Write `.aligned(.justified)` instead of `.justified()`.
- **Cursors**: The typed line's cursor is `.cursor(.flashing)`, and its type is `CursorStyle`, which also has `.hidden`.
- **Fonts**: `Charset` is now `Font`, as in `Font.lowercase`.
- **Lettering**: Letter a canvas with `Text("SCORE").font(face).place(x: 16, y: 8)`.

### Changed

- **Help while you type**: After `Text(...)`, completion offers its placement words, and a missing `.at` gets a fix that keeps your text.

## Language v0.19.0 · Lab & Guide v0.17.1 (2026-10-28)

### Breaking

- **Comparing two lists gives one answer**: `a == b` on two lists is now `true` only when every place matches, and `!=` is its opposite. For a true or false per place, write `zip_with(a, b, fn(x, y) -> x == y)`. Comparing a list with one value, as in `xs == 0`, still checks each place.

### Changed

- **Smaller programs**: Long copies and comparisons now use a short loop instead of one instruction per byte. A line marked `fast`, or a frame that needs the speed, still spells them out. In our benchmark, one program shrank from 7,641 to 5,097 bytes.
- **Faster check for a changed page**: Noticing that a loaded page of 20 lines has changed takes about half the time it did. In our benchmark it dropped from 32,295 to 15,669 cycles.
- **Faster row reads**: Reading an 80-byte row picked by a changing index takes 1,191 cycles instead of 1,643, and much less code.

### Fixed

- **Long lists of Strings**: A program that watches a list of 256 or more Strings builds again.
- **Optional Strings compare by their text**: `==` on optional Strings no longer looks at leftover characters past the end.
- **Clearer messages**: Error messages name types the way you wrote them.

## Language v0.18.8 · Lab & Guide v0.17.0 (2026-10-28)

### Fixed

- **Strings from a list at a changing index**: Passing `lines[k]` to a function, reading one of its characters, or appending it now gives that line's own text. Before, lines with some lengths, such as `String<6>`, could show the first line's characters instead.

## Language v0.18.7 · Lab & Guide v0.17.0 (2026-10-28)

### Changed

- **Faster signed division**: Dividing signed numbers by constant powers of two uses less code and work while keeping rounding toward zero.

## Language v0.18.6 · Lab & Guide v0.17.0 (2026-10-28)

### Fixed

- **Direct REU checks**: Use `reu.verify(...)` directly in `if` conditions, including combined Boolean tests.
- **Safe condition checks**: Changing an index in a condition keeps later list accesses checked against its current value.

## Language v0.18.5 · Lab & Guide v0.17.0 (2026-10-28)

### Fixed

- **Safer drawing over frames**: Drawing spread over several frames now checks it has room to save where it stopped, and leaves time for pausing, resuming and the time sprites take from the processor. Some drawings may take longer to finish, and jobs that cannot fit are caught when you compile.

## Language v0.18.4 · Lab & Guide v0.17.0 (2026-10-28)

### Fixed

- **Reliable canvas jobs**: Canvas jobs compile reliably when their work is split across frames.
- **Optional list updates**: Updating optional records in a list keeps their signed fields intact, including across work turns.

## Language v0.18.3 · Lab & Guide v0.17.0 (2026-10-28)

### Fixed

- **Optional values in work**: Unwrap optional values inside work loops with `if item = value`, including nested loops and separate bindings with the same name.
- **Filled lists in work**: Work bodies can initialize a list from one value, including records and optional elements, without a compiler crash.

## Language v0.18.2 · Lab & Guide v0.17.0 (2026-10-28)

### Fixed

- **Canvas jobs**: Canvas programs can keep a work job in a variable and step it in a handler while setting the canvas color.

## Language v0.18.1 · Lab & Guide v0.17.0 (2026-10-28)

### Changed

- **Faster line editing**: Changing a String picked by a changing index, like `lines[row]`, now happens where it lies. In our benchmark, shortening a 38-character line takes 60 cycles instead of 5,379, and copying one takes 655 instead of 5,365.

### Fixed

- **Clearer `truncate` error**: A failed `truncate(length:)` now says the length can't be longer than the String's current length.

## Language v0.18.0 · Lab & Guide v0.17.0 (2026-10-28)

### Breaking

- **Every frame is checked**: If the compiler can't work out how long a frame takes, it now stops and points to the line. Programs that load or save files still build, and the cost report explains why their timing is unknown.
- **Slow drawing loops are caught**: A loop that draws rows while the screen is being shown is now checked turn by turn. If it would fall behind the picture, the compiler tells you by how much.

### Added

- **Fetch many rows at once**: `reu.fetch_rows` copies several rows from the RAM expansion into a screen or grid in one call. If any row is out of range, nothing is copied.
- **Screen codes in the expansion**: You can store and fetch `ScreenCode` lists in the RAM expansion, just like byte lists.
- **Fill the hidden screen directly**: When you flip between two screens, fetches into the one that isn't showing land in place, with no extra copy.
- **Colors from the expansion**: `reu.fetch_rows` can fill the screen's colors. The new colors appear at the start of the next frame, together with that frame's text, scroll and sprites.
- **Deadlines beside other transfers**: A `.deadline(line:)` handler can now share a program with other REU transfers, as long as they touch different memory.
- **Long setup is fine**: Slow work in `when start` no longer counts against a `.deadline(line:)` handler.
- **Scrolling example**: A new Lab example scrolls a large map stored in the RAM expansion with the joystick. It needs a 256 KiB expansion.
- **Guide: building a picture**: The RAM Expansion chapter shows how to fetch rows and colors for a scrolling screen, and what each costs.

### Changed

- **Faster row fetches**: In our benchmark, fetching 25 rows with `fetch_rows` takes 3,401 cycles, less than half the 7,390 of 25 separate `fetch` calls.
- **Faster single transfers**: `reu.fetch` and `reu.store` do less setup work. In our benchmark, 25 separate row fetches dropped from 13,340 to 7,390 cycles.
- **Faster window stores**: Storing a 512-byte window from a list now takes 713 cycles instead of about 7,000.

### Fixed

- **Sprites keep up with scrolling**: In programs that manage their own screen, sprites and colors now change on the same frame as the scroll, so a sprite no longer jumps ahead of the background.
- **Window copies fill every cell**: Copying between moving windows no longer skips the last few cells or writes past them.
- **Whole-screen conversion fits**: `ScreenCode(grid)` on a full 25-by-40 grid no longer runs out of memory.
- **Wrapping math is timed**: Frames that use `+%` or `-%` now get a checked timing like any other.
- **Color registers read back correctly**: A variable placed on a color register now reads the same value the chip would.

## Language v0.17.0 · Lab & Guide v0.16.2 (2026-10-27)

### Breaking

- **Plain window starts**: A slice whose start or end changes something, picks a random number or remembers earlier values is now refused. Store the start first, as in `const origin = next(mut pos)`, then use `xs[origin..<(origin + 4)]`; the error shows you how.

### Changed

- **Copies explained**: The cost tooltip now says when a copy keeps a `const` at its earlier value.

### Fixed

- **Constants keep their value**: A `const` now keeps the value it had when you made it, so `const t = a`, `a = b`, `b = t` swaps correctly. A `const` whose source never changes still costs nothing.
- **Screens flipped inside functions**: Flipping your double-buffered screen inside a function no longer lets a later write land on the picture being shown.
- **Fields named cells**: A struct field named `cells` now works inside a list of structs.
- **Formatting keeps mut**: Formatting `reu.fetch(into: mut row, ...)` keeps the `mut`, so the program still compiles.

## Language v0.16.0 · Lab & Guide v0.16.0 (2026-10-27)

### Breaking

- **Memory-preserving reset**: Emulator integrations now use `powerOn()` for fresh memory; `reset()` preserves RAM, color RAM and held inputs.
- **Complete saved state**: Emulator snapshots now use format 5. Older formats are refused before the running machine changes.

### Added

- **Verified RAM assembly**: Run bounded, named assembly routines from RAM, with supported frame deadlines and clocks, including typed loops and calls between local routines. The Guide explains what Adder accepts and how to fix refusals.
- **Reproducible emulator setup**: Choose the supported VIC and CIA models and zeroed, patterned or seeded initial RAM explicitly.

### Fixed

- **Selective assembly checks**: Programs without verified assembly skip its extra proof work.
- **Reliable warm loading**: Programs still load when the browser cannot check a saved snapshot, and cancelling a load leaves the running program alone.
- **Paused reload input**: Reloading while paused discards queued input so old key presses do not reach the next run.
- **SID preview startup**: Tune previews now set up the memory layout and screen settings that their timing and interrupt checks need.

## Language v0.15.0 · Lab & Guide v0.15.0 (2026-10-27)

### Added

- **Breakpoints and logpoints**: Stop at a source line or 6502 address, or record a message and an optional byte or word while execution continues.
- **Value watches**: Keep up to 32 signed or unsigned byte and word readings beside your paused program, and follow them into Memory.
- **Browser debug controls**: Embedded emulator hosts can configure bounded debug points and read captured events without changing the program's bytes.

### Changed

- **Focused Lab workspace**: Keep Source, 6502 and C64 together, with Values, Memory, Profile and Log in a shared drawer below your work.
- **Connected inspection**: Follow addresses and labels between instructions, memory and source without moving execution, then return to the paused instruction.
- **Quieter controls**: Compact debugger rows, clearer screen inspection and refined emulator controls leave more room for your program.
- **Simpler example browsing**: Choose examples by title and description without picture previews.

### Fixed

- **Inspection on phones**: Pause and resume from every inspection topic, with controls kept clear of phone safe areas.
- **Debug-point editing**: Address errors identify the field to fix, and cancelling or removing a point keeps keyboard focus in the dialog.
- **Saved project deletion**: Deleting a browser-saved project asks for confirmation before removing it.

## Language v0.14.0 · Lab & Guide v0.14.0 (2026-10-26)

### Added

- **Pause and step**: Pause the C64 without losing its state, then advance one machine step at a time.
- **Memory viewer**: Browse copied RAM or mapped memory, follow labels and see which bytes changed.
- **Screen inspector**: Select the picture to inspect its current screen, color, character, bitmap and sprite data with keyboard, touch or pointer controls.
- **Source inspector**: While a program is paused, jump to its source lines where supported, and read its global one-byte numbers and `bool` values that each have their own memory location.
- **Source profiling**: Measure a bounded execution interval and see how source, runtime, interrupt and wait cycles contribute to it.
- **Hardware explorer**: Compare CPU-visible memory with RAM, inspect banking and capture a bounded window of selected CPU bus accesses.
- **Picture downloads**: Save the latest C64 picture as a PNG, including its borders and display proportions.
- **Fullscreen play**: Expand the C64 picture and controls without restarting the machine or changing your capture settings.
- **Clipboard typing**: Paste supported text into the focused C64 using ordinary keyboard input, with progress and cancellation.
- **Silent fast-forward**: Run silent programs faster when your device allows it. Enabling sound restores normal C64 timing first.
- **Example previews**: See small recorded pictures in the example picker, with short motion previews when you request them.
- **Cartridge files**: Load and restart supported Normal, Ultimax, Magic Desk and EasyFlash images in the Lab, shared player and VS Code emulator. Unsupported layouts and REU combinations explain their limits before replacing your run.
- **SID asset tool**: Inspect SID files and render length-limited WAV previews of single-chip PSID v1 and v2 tunes. Each import recipe lists what still needs checking before the tune can play on a C64.

### Fixed

- **Volume-only samples**: Volume-register samples now play through filtered 6581 audio. The smaller residual effect on 8580 chips remains unsupported.
- **VIC control readback**: Reading the horizontal display-control register now returns the settings your program wrote, plus the high bits the chip always sets.

## Language v0.13.0 · Lab & Guide v0.13.0 (2026-10-26)

### Breaking

- **First sample**: `sampled` now takes its first reading on the first clock tick, including frame zero, instead of skipping it during startup. Other time-based members start up as before.

### Added

- **Readable binding calculations**: Put local constants, variables and bounded loops between `<-` and `end`, then finish with the value your binding or output needs.
- **Binding execution clocks**: Choose when a value or output updates with `on clock`; ordinary values hold their completed result between activations.
- **Initialized samples**: Give `sampled` a `from:` value so consumers have a checked answer before the first capture.
- **Shared raster captures**: Capture one complete `Publication.current` value at a fixed raster line and share it with later accepted outputs, even when foreground code publishes between them.
- **Binding and sampling guidance**: The Guide and editor explain local calculations, the clocks that decide when a binding runs, and samples with a starting value, including what a binding timed to a raster line can read.

### Fixed

- **Sums in value choices**: A `sum` inside an `if` keeps advancing on its own clock when another answer is selected.

## Language v0.12.0 · Lab & Guide v0.12.4 (2026-10-26)

### Fixed

- **Undercrypt knight layers**: The knight's armor and plume now animate over the dungeon tile without an extra static figure underneath.

## Language v0.12.0 · Lab & Guide v0.12.3 (2026-10-26)

### Fixed

- **Connected Undercrypt walls**: Dungeon walls now join cleanly at corners and passage entrances, without leftover floor strips crossing open corridors.

## Language v0.12.0 · Lab & Guide v0.12.2 (2026-10-26)

### Fixed

- **Readable Undercrypt messages**: The Chronicle describes keys, gates and healing barrels in words, so dungeon tiles no longer interrupt its sentences.

## Language v0.12.0 · Lab & Guide v0.12.1 (2026-10-25)

### Fixed

- **Input controls while scrolling**: Opening a device brings its panel into view, and the dock keeps the emulator toolbar usable as you scroll.

## Language v0.12.0 · Lab & Guide v0.12.0 (2026-10-25)

### Added

- **Input controls in the picture**: Open a compact gamepad and mouse dock in the Lab or shared player to see connection status and switch input capture on or off.
- **Direct controller connection**: If automatic detection misses your controller, use the browser’s device picker where WebHID is available. Supported controllers start capturing automatically and show the name the browser provides.
- **Separate mouse capture**: Turn mouse input off without stopping keyboard or gamepad input, and choose touchpad mode separately on touch screens.

## Language v0.12.0 · Lab & Guide v0.11.1 (2026-10-25)

### Changed

- **Less clutter around the C64**: The Lab and shared player leave out the gamepad status and general keyboard and loading instructions beneath the screen, bringing the controls closer to the picture.

## Language v0.12.0 · Lab & Guide v0.11.0 (2026-10-25)

### Added

- **Input carets**: Add `caret: .steady` or `caret: .flashing` to a `Text` view of `keyboard.line` to show where the next character goes. Character-wrapped input boxes support movement by rows.
- **Commodore editing keys**: Input boxes follow the two physical cursor keys and their shifted directions, alongside DEL, INST, HOME, CLR and RETURN.
- **Cursor keys in the emulator**: Turn on **Cursor keys** in the Lab or VS Code emulator to edit with your arrow keys; turn it off to steer joystick 2.
- **Three-prompt form**: The Crew Registration example collects and echoes three answers with a visible caret, and the Comms log shows a flashing caret while you compose.

## Language v0.11.2 · Lab & Guide v0.10.0 (2026-10-25)

### Changed

- **Thinner snakes in Snake duel**: Each snake is one cell wide on a roomier 32 by 20 board, and every head is a lighter red or blue so you can spot it even where the snakes cross. Running into your own body now ends the round, and it is a draw if both snakes do it on the same move.

## Language v0.11.2 · Lab & Guide v0.9.0 (2026-10-25)

### Changed

- **Gentler Snake duel bites**: A bite on the other snake now takes just that snake's last segment, wherever your head enters its body, so one slip no longer costs most of a snake. You still earn a segment for each bite, and a snake cut down to its head still loses.
- **Snakes cross in Snake duel**: Your head carries on through the other snake after a bite, and a cell both snakes hold shows as a red and blue checker. Biting yourself still cuts your snake at the bite.

## Language v0.11.2 · Lab & Guide v0.8.3 (2026-10-25)

### Changed

- **Live typing in wrapped text**: A wrapped `Text` that shows what you are typing, such as the Comms log's compose box, now draws your letters within a frame or two instead of after you stop. A 75-character message settles in 4 frames instead of 16.
- **Smaller Comms log**: The Comms log is 2,174 bytes smaller and uses 2,192 fewer bytes of memory.
- **Leaner wrapped text**: Word-wrapped text of up to 255 characters, such as the Comms log's compose box, can use about 125 bytes less program and memory and plan its rows a little faster, when nothing else about the program gets bigger, slower or heavier.
- **Plain reads of the keyboard line**: Showing `keyboard.line` directly or in parentheses gets the same fast typing path as a `draft <- keyboard.line` name.
- **Faster String copies and prints**: Assigning one String to another, and printing text that can only hold printable characters to a region, can run faster and shrink a program when nothing else about it gets heavier.
- **Smaller appends**: Appending to a String of up to 255 characters can save a few bytes, when the program does not get bigger, slower or heavier anywhere else.

### Fixed

- **String bindings keep their limit**: Binding a longer String, such as an eight-character `keyboard.line`, to a `String<4>` now stops at the character that does not fit instead of writing past it.
- **Repeated String changes**: `.changed` compares the text a String shows, including Strings inside structs, lists and optionals, so growing and shrinking one within a step no longer reports a change every frame.
- **Wrapped text of the keyboard line**: A wrapped `Text` with `content: keyboard.line` written directly now shows what you type instead of staying blank.
- **Centered and right-aligned draft**: A `Text` that shows `draft <- keyboard.line` with `.aligned(.center)` or `.aligned(.trailing)` now shows what you type instead of staying blank.
- **Appending, clearing and truncating**: `append`, `clear` and `truncate` now refresh values and `Text` that depend on the String, just as assigning a new String does.

## Language v0.11.1 · Lab & Guide v0.8.3 (2026-10-25)

### Fixed

- **25 Hz clocks with color updates**: Shuttle and Snake Duel can now use `System.clock.interval(ms: 40)`, including alongside a raster routine.
- **Safer clock intervals**: The compiler now catches fractional periods that could miss ticks and gives clearer advice when an interval is too short.

### Changed

- **More accurate frame budgets**: Programs with color updates and raster routines now include the full time needed to read the clock. A nearly full frame may need less work.

## Language v0.11.0 · Lab & Guide v0.8.2 (2026-10-25)

### Breaking

- **Clocks with a long start-up**: A program whose first frame runs for four or more screen refreshes, such as a big loop in `when start` beside `System.clock.interval(...)`, is now refused with advice to add a `wait` inside `when start`. Its first clock reading could otherwise wrap and silently lose time.

### Added

- **Faster clock intervals**: `System.clock.interval(ms: 40)` gives 25 ticks a second on PAL and NTSC whenever the compiler can show the clock is read often enough. `costs` reports how long the clock can go unread on each video standard.
- **Clocks beside raster routines**: A `System.screen.interrupt(line:)` routine can share a program with an interval or timer unless it changes which sprites show or the vertical scroll, and the compiler counts the routine's time when it checks the clock.
- **Clearer clock guidance**: The Guide explains the longest gap between clock reads and shows a 40 ms interval next to a raster routine.

### Changed

- **More careful frame check**: A raster routine that starts just before a frame and is slowed by the screen enough to still be running when the frame starts is now counted in that frame, so in rare cases a nearly full frame is refused where it used to compile. The example and benchmark programs are unchanged.

## Language v0.10.3 · Lab & Guide v0.8.1 (2026-10-25)

### Fixed

- **Routines written as data bytes**: A `jsr` to a routine written as raw bytes, such as `.byte 96`, now compiles like the same routine written as `rts` instead of stopping with a storage error.

## Language v0.10.2 · Lab & Guide v0.8.1 (2026-10-25)

### Fixed

- **No stray text selection**: Holding or dragging the C64 picture and its controls no longer selects the text around them.

## Language v0.10.2 · Lab & Guide v0.8.0 (2026-10-25)

### Added

- **Joystick and Mouse buttons**: On a device with a touch screen, show or hide the on-screen joystick and turn the picture into a touchpad from buttons beside Keyboard, in the Lab and the player.
- **Mouse for opened files**: Turn Mouse on for a PRG or disk you open from your device, and the file restarts with a mouse you can move with your cursor or finger.

### Fixed

- **Landscape phones**: The C64 picture now shows in the Lab's narrow landscape panel instead of shrinking to nothing.

### Changed

- **Easier touch targets**: The control buttons and the joystick's Hold tag are at least 44 pixels tall to tap.

## Language v0.10.2 · Lab & Guide v0.7.0 (2026-10-24)

### Added

- **Two-player Snake duel**: Steer red and blue snakes with two joysticks, eat food, bite off tails and grow by one segment for every meal and every bite of your rival, in a new playable example.
- **Two browser controllers**: Play together in the Lab with the first gamepad on joystick 2 and the second on joystick 1.

## Language v0.10.2 · Lab & Guide v0.6.0 (2026-10-24)

### Fixed

- **Mouse cursor edges**: A sprite that follows the mouse stays at the bottom of the picture when you keep moving down, instead of jumping above it.

## Language v0.10.1 · Lab & Guide v0.6.0 (2026-10-24)

### Added

- **Playable share links**: Share your compiled program with chosen emulator settings in a compressed link that opens directly in the player.
- **Load local programs and disks**: Open a PRG, D64, D71 or D81 in the emulator while keeping your source project intact.
- **Gamepads and touch controls**: Play with connected browser gamepads or the on-screen controller, with clear connection guidance and reliable button release.

## Language v0.10.1 · Lab & Guide v0.5.53 (2026-10-24)

### Fixed

- **Visible welding sparks**: Deck patrol shows its rising sparks and lets you fire safely throughout the engineer's movement range.
- **Correct Pool slot views**: Read and map `Pool.slots` without losing present values or mixing up their fields.
- **Configured cooldowns**: A timer declared with `: Cooldown` keeps the period you chose, matching an inferred declaration.
- **Consistent crossing signals**: Bay crossing keeps its red light and hold message together until the lane is clear.
- **Long-running comms logs**: The transmission count stops at 999 while new messages keep arriving and the sent status stays correct.
- **Current authoring guidance**: The Guide clarifies bindings, strings, callbacks, jobs and costs, and Crew console explains sprite coordinates correctly.

## Language v0.10.0 · Lab & Guide v0.5.52 (2026-10-24)

### Breaking

- **Handler deadlines**: Attach a completion requirement to a frame or raster trigger with `.deadline(line:)`, such as `when System.screen.frame.deadline(line: 50)`. This replaces the detached `before(line:)` clause.

### Changed

- **Deadline help**: Get completion suggestions, argument hints and hover explanations for supported deadline headers, with complete examples in the Guide.

## Language v0.9.0 · Lab & Guide v0.5.49 (2026-10-24)

### Added

- **Reusable Pool callbacks**: Pass an inline function or a saved callback to a Pool's `step`, `any` or `first`. An inline callback can capture a local value, such as a paddle reading, for that call. Updates still run in the same order with the same checks.

### Fixed

- **Clearer Pool callback errors**: Invalid callback forms now receive source-level errors instead of failing inside the compiler.

## Language v0.8.41 · Lab & Guide v0.5.47 (2026-10-24)

### Changed

- **A shared Adder identity**: Lab uses compact typography, while Guides, Welcome and the splash have more room to read. A lowercase wordmark and slanted warm bars connect them.
- **Offline Guide fonts**: Generated Guides include their fonts, styles and licenses so they look the same when opened locally.

### Fixed

- **A calmer welcome**: Read the startup note in a roomier dialog with simple tabs, steady scrolling and a Continue button that stays in view.

### Added

- **Self-playing Snake**: The splash starts a Snake game that eats, grows and restarts on its own, with warm colors spread along its entire body.

## Language v0.8.41 · Lab & Guide v0.5.46 (2026-10-24)

### Added

- **Full release history**: Browse every release on the new Changelog page, linked from the Language Guide and Lab.

### Changed

- **Recent releases in the Lab**: The Lab's changelog now shows the five most recent releases.

## Language v0.8.41 · Lab & Guide v0.5.45 (2026-10-24)

### Changed

- **Clearer bounds and ranges**: Read bounds and ranges more easily in Lab and VS Code: type brackets follow the type color, and range markers follow numbers. Comparisons, arrows and pipes keep their usual quiet styling.

## Language v0.8.40 · Lab & Guide v0.5.44 (2026-10-24)

### Added

- **Writable windows**: Name a slice or rectangle over mutable or mapped memory and edit its cells directly with a writable window.
- **Share complete settings**: Share related settings with interrupts using `Publication`. Each read gets a complete old or new value, and saved copies stay unchanged.
- **Compile-time deadlines**: Set a deadline with `before(line:)`. Adder checks at compile time that a frame handler finishes, or a raster interrupt returns, before that line.

## Language v0.8.39 · Lab & Guide v0.5.43 (2026-10-24)

### Added

- **Publishing interrupt settings**: Use `Publication(initial:)` to share related settings with screen and timer interrupts. Saved copies stay unchanged when you publish updates.
- **Flexible publication updates**: Build a replacement with list functions or pipes, then publish it directly or from a foreground `action`. Failed updates keep the previous value.

### Fixed

- **REU handle checks**: Publications and work progress now reject REU handles, which cannot be copied as ordinary values.
- **Read-only published values**: REU transfers can no longer overwrite a publication's current value. Copy it into a `var` when you need to edit it.
- **Clearer error locations**: Read-only and interrupt errors now point to the calls you wrote and explain how to fix them.

## Language v0.8.38 · Lab & Guide v0.5.42 (2026-10-24)

### Added

- **Editable window cells**: Named windows over variables or mapped memory let you edit selected cells, including rectangles. Use a `var` for a separate copy.

### Fixed

- **Compact rectangle copies**: Rectangular copies keep compact row-copy code when their bounds are known.
- **Rectangle bounds checks**: An invalid rectangle now stops before writing any of its cells.
- **Mapped REU transfers**: The reference evaluator now handles REU fetches and swaps into mapped memory correctly.
- **Restored mapped outputs**: Mapped outputs now restore their values after a handler or REU transfer overwrites them, even when the output value hasn't changed.

## Language v0.8.37 · Lab & Guide v0.5.41 (2026-10-24)

### Added

- **Piped list calculations**: Write calculations left to right with `|>` or `:>`, using list functions such as `map`, `filter` and `reduce`.
- **Sensor desk example**: Try Sensor desk to learn list calculations and log a whole batch with `action` and `do`.
- **Compile-time assertions**: Check constant relationships with `#assert condition, "message"`. Failed checks point to your code; passing checks add no runtime work.
- **Longer calculations**: Let long calculations take several display refreshes with `#allow frame_skips`. Adder still checks timing-sensitive work and reports the gap between updates.

### Changed

- **Consistent list functions**: List calculations now use standalone functions and explicit callbacks. The examples, Guide and editor help use the same spelling.
- **Shared map work**: Consecutive numeric `map` calls can now share work and memory when their calculations cannot fail.

### Fixed

- **List and action fixes**: Piped and direct sprite calculations now agree on positions. Character lists also work with formatted digits, and actions work through included files.
- **Compact sprite positions**: Sprite positions using named numeric limits now compile as compactly as those using literal limits.

## Language v0.8.36 · Lab & Guide v0.5.40 (2026-10-24)

### Added

- **Pipes and lists in practice**: Sensor desk teaches list calculations, missing readings and whole-batch logging. The Quickstart also introduces pipes with a runnable example.

### Fixed

- **Correct sprite positions**: Fixed sprite positions in inline and piped calculations.
- **Character lists and included actions**: `append` now accepts character lists with `digits()` results. Actions in included files work as they do in a single file.

## Language v0.8.35 · Lab & Guide v0.5.39 (2026-10-24)

### Added

- **Actions in pipelines**: Use `action` for screen and region work inside a pipeline. `do(value, action)` runs the action once for the whole value, then passes that value onward.

## Language v0.8.34 · Lab & Guide v0.5.38 (2026-10-24)

### Added

- **Fixed-list transformations**: Transform fixed lists with `map`, `filter`, `reduce` and `scan`. Other helpers combine lists, search them, or rearrange their entries.
- **List functions as callbacks**: Give a standard list function a complete type signature to reuse it as a callback. Your own functions can still use the same names.

### Changed

- **Shared map calculations**: Compatible consecutive numeric maps now share intermediate work and memory.
- **Consistent list semantics**: List calculations use standalone functions and explicit callbacks. Filtering keeps slot positions, and `count` counts present values, including `false`.

## Language v0.8.33 · Lab & Guide v0.5.37 (2026-10-24)

### Added

- **Function pipes**: Pass a value into the next function with `|>` or the Commodore-friendly `:>`. Both spellings work with named functions and function values.

## Language v0.8.32 · Lab & Guide v0.5.36 (2026-10-24)

### Changed

- **Leaner REU stores**: REU stores from stable mapped memory can avoid temporary copies when the source is guaranteed to stay unchanged.
- **Smaller, faster text programs**: Some text programs now use less memory and run faster.

### Fixed

- **Consistent REU fills**: REU fills now work through the command line and project API as well as standalone source.

## Language v0.8.31 · Lab & Guide v0.5.35 (2026-10-23)

### Fixed

- **Steady iPhone address entry**: The Ultimate address input stays in place when the iPhone keyboard opens, making addresses easier to enter.
- **Welcome waits for you**: The welcome screen no longer interrupts if you start using the Lab while it loads; open it yourself when you are ready.

## Language v0.8.31 · Lab & Guide v0.5.34 (2026-10-23)

### Fixed

- **Steady phone address entry**: Ultimate address entry keeps focus as phone keyboards open or resize, and search fields in the top-bar menus stay usable.

## Language v0.8.31 · Lab & Guide v0.5.33 (2026-10-23)

### Changed

- **Responsive Lab editing**: Keep editing while compilation, C64 startup, language help, image work and project saves run in the background without freezing the editor or controls.
- **Smoother large projects**: Large projects open more smoothly as the Lab loads optional panels on demand, reuses unchanged files and displays long listings a screenful at a time.

### Fixed

- **Sound when you choose**: Typing and Run no longer open an audio device; enable sound from the C64 controls, or retry unavailable sound while the program keeps running silently.
- **Finish image edits first**: Run, Save, downloads and project switching wait for accepted image edits. The Lab warns before leaving unsaved work and explains how to retry interrupted background tasks.
- **Virtual disk files retained**: Changing REU settings keeps files already saved to the mounted virtual disk.

## Language v0.8.31 · Lab & Guide v0.5.32 (2026-10-23)

### Added

- **REU hardware choices**: Choose a 128 KiB to 16 MiB REU in Lab or VS Code, with optional images and Commodore or Ultimate behavior. Lab checks image sizes and keeps mounted disks when restarting; a stock C64 remains the default.

## Language v0.8.31 · Lab & Guide v0.5.31 (2026-10-23)

### Added

- **REU storage in Adder**: Detect an REU and its capacity, then store, fetch, swap, verify or fill byte windows across banks. Frame costs include DMA time; the Guide covers insufficient expansion memory.

## Language v0.8.30 · Lab & Guide v0.5.30 (2026-10-23)

### Added

- **REU hardware emulation**: Hosts can emulate 128 KiB to 16 MiB REUs with preloaded images and Commodore, Ultimate or Ultimate extended behavior. Transfers share machine time with the display and timers; snapshots retain expansion data and controls.

### Fixed

- **Sprite and REU timing**: On NTSC, sprites now take their bus cycles at the right moments where one screen line ends and the next begins. REU transfers also leave the processor its turn on the bus when the video chip hands it back.

## Language v0.8.29 · Lab & Guide v0.5.30 (2026-10-23)

### Added

- **Shared Adder libraries**: Share stateless functions between Adder projects in `.addl` libraries (WIP), with automatic call checks, memory layout and initialization. Initial support takes one or two byte inputs and returns a byte.
- **Library inspection and help**: Inspect library functions and requirements in the CLI or Lab; completions, signatures and hovers use the same interface and refresh when it changes.
- **Compiled library example**: Try Compiled Math Lab to call a shared library and see its results. The Guide covers building, inspecting and using libraries with the installed CLI, plus assembly callers.

## Language v0.8.28 · Lab & Guide v0.5.29 (2026-10-23)

### Added

- **Exported C64 functions**: Export stateless functions for C64 programs (WIP), with one or two byte inputs, a byte result, chosen addresses, safety checks and resource costs. The Guide includes an assembly caller.

### Changed

- **Faster repeat builds**: Switching projects and undoing edits builds faster by reusing recent results. Edited code still gets checked, and compiler integrations can keep their own caches.
- **Lighter list loops**: Some short loops that mark or move list entries need less setup; Adder uses the shortcut when the complete program gets smaller and faster within its limits.
- **Smaller repeated messages**: Repeated message endings can share more code. Snake saves another 16 bytes with the same startup, message and frame costs.

### Fixed

- **Installed CLI examples**: Follow library and assembly examples using installed `adder` commands and local files, with instructions for copying generated bindings and loading both programs.

## Language v0.8.23 · Lab & Guide v0.5.26 (2026-10-22)

### Changed

- **Shared message endings**: Repeated message endings take less space. Snake saves 72 bytes without extra memory or slower startup or frames; source costs still count all executed work.

## Language v0.8.22 · Lab & Guide v0.5.26 (2026-10-22)

### Changed

- **Less loop setup**: Some short loops that mark or shift list entries need less setup, without using more memory or slowing startup.

## Language v0.8.21 · Lab & Guide v0.5.26 (2026-10-22)

### Changed

- **Smaller wrapping updates**: Some bounded wrapping counter updates compile to smaller, faster code while preserving the same values and checks.

## Language v0.8.20 · Lab & Guide v0.5.26 (2026-10-22)

### Changed

- **C64 keyboard and joystick**: Open or hide on-screen C64 keyboard and Joystick 2 controls, with latched directions, sticky modifiers and key banks. They open by default on touch screens; a shorter layout leaves more screen space.

## Language v0.8.20 · Lab & Guide v0.5.25 (2026-10-22)

### Changed

- **Fewer repeated color fills**: Setting a constant screen color with constant row, column or region accents avoids redundant per-frame fills; Adder draws those accents at startup.

## Language v0.8.19 · Lab & Guide v0.5.25 (2026-10-22)

### Changed

- **Lighter C64 emulation**: The C64 emulator uses less temporary memory and copies less at breakpoints. Cycle counts follow what happens on the bus, and `sei` now blocks an interrupt that arrives while the video chip has paused the processor.

## Language v0.8.19 · Lab & Guide v0.5.24 (2026-10-22)

### Fixed

- **Accessible CLI help**: The command-line Guide replaces an inaccessible repository link while keeping public cost documentation and built-in command help available.

## Language v0.8.19 · Lab & Guide v0.5.23 (2026-10-22)

### Changed

- **Faster VS Code help**: VS Code completions and hints respond faster and stay available during background builds. Editing refreshes the help for your code.
- **Single assembly view**: The cost pane shows authored assembly once, with source links, branch navigation and cost figures still available.
- **CLI quick reference**: The Guide adds a quick CLI reference for projects, compilation, costs, formatting and the language server, linked from Quickstart and supported by fuller command help.

## Language v0.8.19 · Lab & Guide v0.5.22 (2026-10-22)

### Changed

- **Project checks in VS Code**: VS Code checks included files in their project context, finds shared declarations, labels and assets, and keeps inline costs attached to the right source when switching files or reusing builds.
- **Costs beside your code**: Click compact cost hints beside your code. The pane shows source costs, indented assembly and scrollable project totals; an optional editor frame summary starts off.
- **Language help without builds**: Get completions, signatures, hovers and navigation without building or loading assets, even with incomplete calls. Hovering no longer measures costs, and unused-`fast` checks avoid compilation.
- **Loop and byte examples**: The Guide explains loops with changing ends. Examples use blank-font padding in the splash and shorter room and character-map code in Undercrypt.

## Language v0.8.19 · Lab & Guide v0.5.16 (2026-10-22)

### Changed

- **Leaner record lists**: Adder stores a list of records in whichever form saves memory or CPU cycles, as long as no other program cost goes up.

## Language v0.8.18 · Lab & Guide v0.5.16 (2026-10-22)

### Changed

- **Shared output calculations**: Related outputs can share an integer calculation, making some programs smaller or faster without extra storage or slower startup.

## Language v0.8.17 · Lab & Guide v0.5.16 (2026-10-22)

### Changed

- **Shared output change checks**: Related consecutive outputs can share change checks without changing timing or order. Signal Test saves 16 program bytes and 20 worst-case frame cycles.

## Language v0.8.16 · Lab & Guide v0.5.21 (2026-10-22)

### Changed

- **Snake and Classics**: Conduit is now Snake in Classics, alongside Jupiter Lander, Mystify and Plasma after the learning path; all four remain on the examples disk.

## Language v0.8.16 · Lab & Guide v0.5.20 (2026-10-22)

### Changed

- **Source and assembly together**: Explore bytes, cycles and assembly for each source file, follow branches and copy selections. Cost views follow unsaved edits, and the Lab frame meter links to busy code.
- **Compact toolbar in narrow windows**: Narrow windows move Hot load and downloads into More, keeping primary commands on one row. Phones group Guide and device actions there; wide windows keep dedicated controls.

## Language v0.8.16 · Lab & Guide v0.5.19 (2026-10-22)

### Changed

- **Editor options nearby**: Formatting, wrapping, text size and phone cost visibility sit beside the editor, with Options on phones; desktop About and release notes sit beside Guide and Ko-fi.
- **Compact build status**: Running status and build figures share one compact line; scroll the figures on narrow screens with touch or keyboard to reach every value.

## Language v0.8.16 · Lab & Guide v0.5.18 (2026-10-22)

### Changed

- **Clearer Lab command layout**: Desktop Guide, Ko-fi and More sit beside the title, with Run, Save and device actions below; sending to Ultimate and its settings share one control.

### Fixed

- **Single button outlines**: Disabled toolbar buttons keep one clean outline while retaining their larger touch targets.

## Language v0.8.16 · Lab & Guide v0.5.17 (2026-10-22)

### Changed

- **Grouped commands and status**: Project, run, download and help actions stay grouped, while status and build figures move below the workspace; phones use a compact Stats control.
- **Easier menu navigation**: Menus stay within the window, support keyboard navigation and restore focus when closed; larger touch targets and one More destination simplify About and release history.

## Language v0.8.16 · Lab & Guide v0.5.16 (2026-10-22)

### Added

- **Read and write bytes**: Use `.lo` and `.hi` to read bytes from two-byte whole-number expressions as `Number<u8>`, or assign them on a `Number<u16>` variable without masks or division.
- **Loops with changing bounds**: Use changing upper bounds in loops such as `0..<count` when their integer types have known maxima; empty ranges skip, and frame costs include the maximum turns.
- **Longer assembly branches**: Conditional branches in `asm` can reach beyond `-128...127` bytes; Adder adds a longer jump when needed, so more assembly labels stay reachable.

### Changed

- **Less work for unchanged state**: Bindings share compact change flags, including for rows in small lists, so idle frames skip anything that hasn't changed. Frame costs count only the outputs each path can reach.
- **Keyboard checks and timer reads**: Keyboard `stroke` and `dropped` conditions avoid copying six-byte records; multi-byte variables changed by timer interrupts recheck the high byte to avoid mixed values.
- **Colors for text rows**: Color a text-row slice with one `Color` value using `System.screen.color[row][a..<b] <- color`, alongside assembly that leaves its screen addresses and variables alone.

## Language v0.8.15 · Lab & Guide v0.5.15 (2026-10-22)

### Added

- **Four text backgrounds**: Use four text backgrounds with `System.screen.extended_background` alongside `System.screen.background`, then pick each character's glyph and background with `ScreenCode(glyph: 0...63, background: 0...3)`.
- **Fill unused font slots**: Fill a 256-character font from a shorter glyph list with `Charset(glyphs, fill:, map:)`, using `fill: blank_glyph` for unused slots.
- **Whole number sine waves**: Turn a `0...255` phase into a whole-number sine wave with `phase.sine(lo...hi)`, using tables built at compile time or a shared 256-byte runtime table.

### Changed

- **Faster table and grid loops**: Stepped reads from 256-entry tables can run faster in loops and `.map(...)`. Short inner loops over 2D screen and color grids can match hand-written speed.

## Language v0.8.14 · Lab & Guide v0.5.14 (2026-10-22)

### Changed

- **Smaller private byte updates**: Eligible private byte increments and decrements use one instruction. The private-field example drops from 22 to 16 cycles and saves eight bytes; the Guide reflects these costs.

## Language v0.8.13 · Lab & Guide v0.5.13 (2026-10-22)

### Changed

- **Keyboard and joystick guidance**: The Guide explains how joysticks share keyboard wiring, which combinations can cause misleading key readings, and how to test supported controls.

## Language v0.8.13 · Lab & Guide v0.5.12 (2026-10-22)

### Fixed

- **Reliable graphics startup**: Large projects initialize sprites, fonts and screens correctly and restore their original contents when you run the program again.

## Language v0.8.12 · Lab & Guide v0.5.12 (2026-10-22)

### Changed

- **Smaller fixed-point calculations**: Bounded coordinate and fixed-point calculations use less memory and code. Mandelbrot shrinks from 2,898 to 2,043 bytes, with worst-case frame costs falling from 15,163 to 2,695 cycles.
- **Quicker list results and loops**: List-building functions copy less data, and eligible private byte loops run faster. The 40-cell example's worst-case frame cost falls from 2,393 to 2,076 cycles.
- **Cheaper frame updates**: Values written every frame cost less to update, while change events, histories and device writes keep their existing behavior.
- **Updated frame cost examples**: The Guide's oversized-frame messages now reflect the smaller generated programs.

## Language v0.8.11 · Lab & Guide v0.5.11 (2026-10-21)

### Added

- **Code navigation in the Lab**: Use `F12` for definitions and `include` files; the Lab also adds references, renaming, a symbol outline, cross-file read/write highlights and compiler-checked fixes.

## Language v0.8.11 · Lab & Guide v0.5.10 (2026-10-21)

### Added

- **Editor language server**: Use `adder lsp --stdio` for editor diagnostics and fixes, navigation, renaming, completion, formatting and byte/cycle costs. Integrations can use `@adder/compiler/lsp` and `@adder/compiler/service`.
- **VS Code extension**: Use `adder-vscode.vsix` in desktop VS Code or `vscode.dev` for highlighting, byte/cycle hints, cost/assembly reports and a C64 emulator with automatic disk mounting and reload-on-save.

### Changed

- **Binding details on hover**: Lab hovers for `const`, `var` and `<-` bindings show resolved types alongside hardware, function and cost details.

## Language v0.8.10 · Lab & Guide v0.5.9 (2026-10-21)

### Changed

- **Faster bounded division**: Bounded division in `fast` code can use a shared table; ordinary and `small` code keep their compact approach. The divide-by-320 example shrinks from 537 to 470 bytes and from 2,232 to 84 worst-case frame cycles.
- **Tighter guarded copy costs**: When a loop copies a list only while a `bool` flag is set and then clears the flag, cost reports count the copy once instead of on every turn. Every flag test still counts, and the Lab and Guide explain when this applies.
- **Cheaper typed input**: Typed keyboard input uses less frame time, with the same typing and queue behavior. The sample's worst-case frame cost falls from 8,992 to 5,163 cycles.
- **Accurate list memory checks**: Memory checks now count lists filled at startup and how data lines up, keep ordinary data out of the C64's I/O addresses, and accept programs whose final memory layout fits.
- **Clearer video standard errors**: The emulator rejects unsupported video standards with a clear error, leaving the running machine and pending audio unchanged.

## Language v0.8.9 · Lab & Guide v0.5.8 (2026-10-21)

### Changed

- **Visible screens with timers**: Text and bitmap displays start normally in hardware-timer programs, including those whose raster routines begin inactive.
- **Reliable timer program compilation**: Timer programs compile correctly when they need private temporary storage, and working-memory reports match the bytes actually reserved.
- **Quicker native keyboard input**: The native keyboard editor leaves more frame time for other work alongside assembly and interrupts on PAL and NTSC, with unchanged typing behavior.

## Language v0.8.8 · Lab & Guide v0.5.8 (2026-10-21)

### Changed

- **Cost details at a glance**: Hover or focus a cycle figure for cost and memory details, then open it in the 6502 inspector's Woven or Flow view.
- **See what calls change**: Call costs and hovers describe changes with the names you wrote, with exact fields, ranges and helper details available when needed.
- **Clearer inspector costs**: The inspector separates each line's own bytes from work it shares with other lines or leaves for later, and labels costs that are unknown, declared, trusted or per loop turn.

## Language v0.8.7 · Lab & Guide v0.5.7 (2026-10-21)

### Changed

- **Smaller arithmetic for packed coordinates**: Multiplying or dividing by 256 and other large powers of two produces smaller code for packed coordinates, with the same range checks.
- **Cheaper hardware cell bindings**: A binding that reads a fixed cell of a hardware list now uses less code, memory and update time. Reading the whole list, a slice or a changing index keeps its existing checks.
- **Accurate text frame errors**: When text takes too long to draw in one frame, the error shows the frame limit and the cycles needed, without false overlap errors. Adder also stops retrying text options that are already turned off.
- **Expansion reads and project loading**: The emulator reads back expansion-port writes when no cartridge owns `$DE00` through `$DFFF`. Projects load faster by skipping dependency and build folders.

## Language v0.8.6 · Lab & Guide v0.5.7 (2026-10-21)

### Added

- **Plasma example**: Try the 60 fps `Plasma` example in `Learn Adder`: dithered graphics, four background colors, per-cell colors and a sprite banner.

### Changed

- **Faster screen and color loops**: Multi-row screen and color fills can run in one pass if the frame's work finishes before the beam reaches the bottom row. Indexed reads and column offsets also run faster.
- **Less repeated work**: Some loops and helpers produce smaller, faster code by reusing values across branches and calls.
- **Quicker private calculations**: Small private calculations use less memory and update faster, with the same event timing, sound changes and retained text.
- **Fewer record and list copies**: Functions returning records or lists can fill new local values directly, reducing copying and working memory.
- **Smaller numeric helpers**: Numeric helpers can produce smaller code for known byte values and constants, sharing code when a separate version would cost more.
- **Automatic savings in the Guide**: The Guide explains automatic size and speed savings that need no `fast` mark.
- **Cheaper repeated frame events**: Repeated frame events with the same interval can use less code and memory while keeping their schedules.
- **Cheaper list fills**: Loops that write fixed numbers into lists need less temporary storage and address setup, with existing index and value checks preserved.

## Language v0.8.5 · Lab & Guide v0.5.7 (2026-10-21)

### Changed

- **Release notes on return visits**: Returning to the Lab after an unseen release opens the Welcome dialog's `Changelog` tab, and dismissing it marks the entry as read.

## Language v0.8.5 · Lab & Guide v0.5.6 (2026-10-20)

### Changed

- **Faster bounded helper calls**: Helpers can run faster with less memory when all callers supply values within known bounds, even through nested calls.
- **Quicker row updates**: Row-update loops can run faster when helpers change cells or windows, while nested calls and overlapping copies keep their existing order.
- **Less temporary struct memory**: Private struct fields can use less temporary memory, and harmless overwritten assignments no longer need code or workspace.
- **Correct snapshots and failure locations**: Local constants in mutable helpers keep values captured before a parameter changes, and failed result checks point to the helper's result line.
- **Correct values in shared methods**: Methods shared across different value bounds preserve each call's values correctly, including text rows and event counters.

## Language v0.8.4 · Lab & Guide v0.5.6 (2026-10-20)

### Changed

- **Smaller struct programs**: Repeated methods on same-size structs can share code and memory, shrinking programs that use text regions, collections or your own structs.
- **Correct returned callbacks**: Struct methods that change a passed variable return the chosen callback correctly across repeated calls.
- **Less function setup and storage**: Unused locals and harmless unused assignments need no code or storage, and character-only printing no longer reserves word-wrapping space.
- **Smaller, quicker text scrolling**: Full-screen text can scroll in one frame whenever it fits, even with infrequent printing. Hello World and row-at-a-time text programs get smaller.
- **Smaller repeated printing**: Fixed-text printing, short left-aligned lines and stable-row fills need less repeated work. Hello World uses less program and working memory.
- **Correct method receiver snapshots**: Read-only methods keep the original receiver value when a later argument changes that same object.

## Language v0.8.3 · Lab & Guide v0.5.6 (2026-10-20)

### Changed

- **Larger source files**: Large `.adder` files and comments are no longer capped at 65,535 characters; compiled `.prg` files still have to fit the C64's memory.
- **Simpler Language Reference**: The Language Reference uses examples and keyword/operator tables instead of BNF boxes and a separate Grammar Summary chapter.

## Language v0.8.2 · Lab & Guide v0.5.5 (2026-10-20)

### Added

- **Disk and cartridge exports**: Export PRG, D64, D71, D81, Magic Desk or EasyFlash projects from the Lab or command line, including companion data and auto-booting cartridges. No extra disk tool is needed.
- **File operations and saved state**: Use virtual drives 8 through 11 for file operations, bounded streams on C64 hardware, and bundled ROM assets in cartridges. Snapshots keep disks and open files; project reloads keep saved files.

## Language v0.8.1 · Lab & Guide v0.5.4 (2026-10-20)

### Added

- **Standalone Adder command**: Create projects with `adder new`, including Sprite & Sound, Text & Input, Bitmap Canvas and Minimal templates. Compile, inspect costs and format source from the command line.

## Language v0.8.1 · Lab & Guide v0.5.3 (2026-10-20)

### Changed

- **Smaller canvas downloads**: Canvas `.prg` downloads omit empty working memory. `mystify.prg` shrinks by over 11 KB (90%) with unchanged frame speed.
- **Packed graphics assets**: Tile maps, fonts and sprites pack automatically and unpack before the first frame, saving over 6.6 KB in games such as `Scroller` and `Walker`.
- **Faster five-digit formatting**: Formatting 16-bit scores and counters with `.digits(5)` saves 350 to 850 cycles per call, leaving more frame time for HUD updates.
- **Smaller, faster disk files**: Sparse `Disk.save` and `Disk.load` data cuts 1541 save sizes and transfer times by 40% to 85%, with file-integrity checks on load.

## Language v0.8.0 · Lab & Guide v0.5.2 (2026-10-20)

### Added

- **Delete saved browser projects**: Delete old browser projects with the button beside each entry under `Project` > `Saved in this browser`.

## Language v0.8.0 · Lab & Guide v0.5.1 (2026-10-19)

### Added

- **Automatic source formatting**: Format `.adder` files with two-space indentation, consistent spacing and aligned data rows while preserving comments and inline assembly.
- **Editor wrapping and formatting**: Use `Wrap` for long editor lines without disturbing cycle costs, `Format` (`Shift+Alt+F`) for consistent source, and automatic indentation on `Enter`.
- **Simpler screen text bindings**: Bind strings, character arrays or single characters directly to `System.screen.text`, and use `.digits(N)` in choices, concatenation and interpolated strings.
- **Project entry files**: Set a folder project's entry file with `"entry"` in `project.json`, or let Adder use `main.adder`.
- **Guided learning chapters**: The project picker's `Learn Adder` examples are grouped into four chapters, with the file tree hidden for single-file examples and opened for multi-file projects.

### Changed

- **Clearer starter examples**: Early `Learn Adder` examples put the main idea at the top with less setup.

## Language v0.7.0 · Lab & Guide v0.4.2 (2026-10-19)

### Added

- **Constant tables and fonts**: Build tables and fonts in `const` declarations using pure functions, local variables, loops, branches and constant-range `.map`, with no runtime calculation.

### Changed

- **Easier Desktop window controls**: Desktop title bars and close buttons are easier to grab, and Port 2 joysticks can move the cursor and drag windows alongside the 1351 mouse.

## Language v0.6.0 · Lab & Guide v0.4.1 (2026-10-18)

### Added

- **Bounded ASCII strings**: Use fixed-capacity ASCII `String<N>` values with interpolation, concatenation, slicing, trimming, editing, number formatting and parsing, plus live display through `Text` and `TextPage`.
- **Functions as values**: Functions can accept and return typed functions such as `fn(Digit): Digit`, and list `.map` and `.filter` accept named functions or inline closures.
- **In-place mutable parameters**: Use `mut` parameters to let helpers update variables, struct fields and list items without copying, with dependent screen bindings refreshed automatically.
- **Background job progress**: Background `work` jobs can report progress with `publish value`, giving each frame a `.progress` snapshot alongside `.running`.
- **Mode resources and interrupt helpers**: Mode `case` blocks can own displays, queues, jobs and scrolling, with automatic cleanup on mode changes. Raster and timer interrupts gain locals, branching, helpers and `asm`, with cycle-budget checks.
- **String and callback examples**: Try complete greeting, command-parser, high-score and calculator projects, plus an interactive digit-transform example in the Guide.
- **Help for new language features**: The editor and Guide explain strings, function values, mutable parameters, background progress and interrupts, including costs and which variables calls change.

### Changed

- **Faster callbacks and comparisons**: Known callbacks in `.map` and `.filter` run faster, including hardware sprite loops, and short string and slice comparisons are quicker.
- **Faster matches and division**: Dense numeric `match` blocks and eligible constant division can run faster, and frequently used loop variables get priority in faster memory. Full-screen tile maps need less startup and idle work.
- **Updated learning examples**: `Flares` uses `flares.map(flare_sprite)`, Desktop reorders windows with `raise(mut wins, p)`, and the nav computer counts primes in a background job with a live progress bar.
- **Sound guidance and Atlas controls**: The Language Reference explains `Envelope` and `Tone` in more detail, and Atlas Studio has simpler tile-size and zoom controls.

### Fixed

- **Consistent background progress snapshots**: Multi-byte `.progress` and `String<N>` snapshots stay consistent across frames, including reads from raster or timer interrupts. They reset correctly when you reenter a mode.
- **Trailing spaces in keyboard input**: Submitted keyboard lines keep trailing spaces and their exact lengths.
- **Steadier mouse and paddle tracking**: The emulator tracks the 1351 mouse and paddles more steadily, without startup jumps.

## Language v0.3.0 · Lab & Guide v0.2.0 (2026-10-17)

### Added

- **Sound and sprite controls**: Control pulse and combined SID waveforms with full `Tone` settings, filters and volume. Read Voice 3's oscillator/envelope and use sprite expansion, priority, multicolor and collision flags.
- **Built-in game collections**: Use fixed-capacity `Pool` values for active game objects, `Ring` queues, shuffled `Deck` values, `Rect` hitboxes, frame `Cooldown` timers, `Wave` tables and `Flags` bitsets.
- **Disk jobs and file streams**: `System.drive[8...11]` supports reactive `load` and `save` jobs, bounded `file(name).read(capacity:)` streams and clear disk errors. Projects can export multiple `.d64` disks.
- **Canvas lines, paths and circles**: Draw lines, connected paths and exact midpoint circles on hires or multicolor canvases, with automatic background restoration and `.inverted` overlays.
- **Release notes in the Lab**: The Lab toolbar has a `Changelog` button, and the Welcome dialog has a `Changelog` tab.

### Changed

- **Consistent color names**: Use `color` for foregrounds, cursors and palettes, and `background` for canvas backgrounds in hires and multicolor modes.
- **Expanded learning examples**: Updated `Engine Room`, `Jupiter Lander`, `Deck Patrol` and `Crew Console` demonstrate SID filtering, `Rect.overlaps` hitboxes, `Pool` + `Cooldown` particle sparks and windowed drawing.
- **Clearer project entry badges**: Multi-file projects show an `entry` badge on the main file's editor tab and file-tree row, replacing the dot indicator.

## Language v0.1.0 · Lab & Guide v0.1.3 (2026-10-17)

### Changed

- **Compact Desktop example**: The Desktop (`Crew Console`) example combines its artwork into one sprite/tile sheet, compiling to 2,211 bytes with a worst-case frame cost of 5,204 cycles.

### Fixed

- **Ready-to-use artwork declarations**: Asset Studio tile entries copy `Picture(...)` declarations ready to use, and new layers inherit the entry's chosen color.

## Language v0.1.0 · Lab & Guide v0.1.2 (2026-10-17)

### Added

- **Artwork drawing tools**: Draw, fill, move, wrap, flip or clear artwork in Atlas & Charset Studio, with undo/redo, clickable neighboring previews and saved zoom/tool settings.

## Language v0.1.0 · Lab & Guide v0.1.1 (2026-10-17)

### Added

- **Browser Lab and Guide**: The browser Lab and Guide launch at `https://lab.adder.run/`, with an `Open the Lab` link from `https://adder.run/`.

### Changed

- **Refreshed example artwork**: Built-in examples have refreshed sprites, character sets and project descriptions.

## Language v0.1.0 · Lab & Guide v0.1.0 (2026-10-16)

### Added

- **Visible version numbers**: Check Language and Lab & Guide versions with `adder --version`, in the Lab toolbar and Welcome dialog, or in the Quickstart and Reference guides.
- **Welcome dialog**: The Welcome dialog shows emulator loading status, steps to start a project and release notes.
