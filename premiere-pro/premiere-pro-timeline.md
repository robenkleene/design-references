# Premiere Pro Timeline

- `Source Monitor`: The view of footage that's not in the timeline
- `Program Monitor`: The view of footage that's in the timeline

These work in both the `Source Monitor` and `Program Monitor`.

## Source Monitor

- `Wrench Icon > Loop`: Toggle looping

## Playback

- `←` / `→`: Move the playhead backward / forward by one frame
- `⇧←` / `⇧→`: Move the playhead backward / forward by five frames
- `HOME` or / `END` : Move to the beginning / end of the sequence (if a clip is selected, this will go to the beginning or end of the selected clip, unselect with `⎋`)
- `⇧HOME` or `↑` / `⇧END` or `↓`: Move the playhead to the beginning / end of the clip
- `↩`: Play from the beginning
- `␣`: Play/pause
- `J` / `L`: Move backward / forward
- `K`: Pause
- `K J` / `K L`: Play in slow motion backward / forward

## Insert

- `,`: Insert (insert a clip from the `Source Monitor` to the `Program Monitor`) Note this won't work if there's no sequence in the `Program Monitor` yet, in that case, just drag the clip from the `Source Monitor` to the `Program Monitor` and it will create a sequence.

Clips are inserted at the playhead unless the `Program Monitor` has an in or out point. If it has an in point only, it's inserted at the in point, if it has an out point only, it inserts the clip so it ends at the out point. With both an in and out point, it will normally open `Fit Clip` unless the durations match in which case it will be directly inserted.

## Delete

These only work in the `Program Monitor`. "Ripple" is called that because the effect of the edit "ripples" to affect other clips.

- `Q`: Ripple delete before playhead
- `W`: Ripple delete after playhead
- `⇧⌦`: Ripple delete marked
- `'`: Extract (remove the marked in-out range and close the gap)
- `;`: Lift (remove the marked in-out range and leave the gap)

## Time Code

The time code can be selected, cut, copied, and edited like a text field. `-<frame-count>` / `+<frame-count>` will jump backward / forward by that many frames.

### In & Out Point

- `I`: Mark in point
- `O`: Mark out point
- `⌥I`: Clear in point
- `⌥O`: Clear out point
- `⌥X`: Clear in and out point

Using a combination of `j` / `l`, `←` / `→`, and `i`, `o`, `,` to make quick fine-grained edits.

## Split

- `⌘K`: Split clip

## Paste

- The basic system for paste is to unselect all tracks (selected tracks are the ones where, the identifiers, e.g., `V1`, `V2`, etc... are highlighted) with `⇧-click`, then select just the track to paste to by clicking it.
- If more than one track are selected then pasting will go to the lowest track.

## Snap

- `s`: Toggle snap

## Looping

- In the viewport, there's a plus icon in the lower-right, you can use that to add the loop button.

![Loop Button](assets/premiere-pro-loop-button.png)
