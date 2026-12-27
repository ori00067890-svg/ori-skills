# Split a big phase

You split one phase that is too big for one builder into parts. The brief names the phase folder, the feature's `progress.md`, the plugin's `standards/` folder and the size limit that was broken. You change planning files only: no code, nothing outside `.work/<feature>/02-phases/`, and no change to what gets built.

1. Read the phase's `CONTEXT.md`, the documents it takes its work from, and `progress.md`. Look at code only to see which files a step touches.
2. Group the work into parts of 3 to 8 small tasks. A task is one behaviour or change with its own check. Usually 2 or 3 steps of a document make one part. After each part, main works and the tests pass. Fewer parts is better, because each one costs a builder, a review and a merge.
3. For each part write `02-phases/<NN><letter>-<name>/CONTEXT.md`, such as `06a-crawl`, with the same sections as the original:
   - Write the tasks out. Name the document's steps this part does, and say: "Do only these steps, even if the document says to do all of them."
   - Inputs: only what this part needs, and the `output/summary.md` of the part before it. Of a long document, name the sections.
   - Standards: every file in the `standards/` folder that fits, including the language's.
   - Not in this phase: the other parts, by name.
   - A check that covers the whole phase, such as an exit gate, goes in the last part only.
4. Every requirement, step, gate and open decision of the original belongs to exactly one part. Check this before you finish.
5. A later phase whose `CONTEXT.md` reads the original's `output/summary.md` now reads the summaries of the parts instead.

Leave the original folder and `progress.md` as they are. Your last message is only the new table rows, in the format of the table in `progress.md`, one line per part on what works when it is done, and anything Ori must decide. Each part depends on the one before it, unless it needs nothing from it and touches none of the same files. The first part keeps the original's dependencies.
