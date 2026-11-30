# Premiere Pro Tasks Trim

Cut unwanted footage out of one or more videos on a single timeline, with ripple edits so no gaps are left behind, then export an `.mp4`.

## Import

1. Choose `File > Import...` (`⌘I`), and select all the videos at once.
2. Drag the clips from the `Project` panel into the empty `Timeline` panel (Premiere creates a sequence that matches the first clip), and arrange them in the order you want.
3. If a `Clip Mismatch Warning` dialog appears, click `Keep existing settings` (this keeps the sequence consistent).

## Find the Footage

With the `Timeline` panel selected:

- `␣`: Play/pause
- `J` / `K` / `L`: Play backward / pause / play forward (press `J` or `L` repeatedly to play faster)
- `←` / `→`: Move the playhead backward / forward by one frame
- `=` / `-`: Zoom the timeline in / out
- `\`: Zoom to fit the entire sequence in the timeline

## Cut

"Ripple" means the clips after the edit move over to fill the space, so no gap is left. A plain delete (`⌫`) leaves a gap. Undo a mistake with `Edit > Undo` (`⌘Z`).

### Setup

1. In the upper left of the `Timeline` panel, make sure `Linked Selection` is toggled on (the chain link icon), so video and audio stay together.
2. In the track headers on the left of the `Timeline` panel, make sure the video and audio tracks with the clip (e.g., `V1` and `A1`) are targeted (highlighted). `Q`, `W`, and `Add Edit` only affect targeted tracks.

### Trim the Start or End

1. To remove the start of a clip, move the playhead to where the useful footage begins, and choose `Sequence > Ripple Trim Previous Edit to Playhead` (`Q`).
2. To remove the end of a clip, move the playhead to where the useful footage ends, and choose `Sequence > Ripple Trim Next Edit to Playhead` (`W`).

### Remove a Middle Section

1. Move the playhead to the start of the section and choose `Sequence > Add Edit` (`⌘K`) to split the clip there.
2. Move the playhead to the end of the section and split it again (`⌘K`).
3. Switch to the `Selection Tool` (`V`), right-click the section between the two splits, and choose `Ripple Delete` (`⇧⌦`).

## Alternative: Pick Sections in the Source Monitor

For long videos, this can be faster than putting the whole video on the timeline and cutting it down.

1. In the `Project` panel, double-click a video to open it in the `Source Monitor`.
2. In the `Source Monitor`, use `J`, `K`, `L` to find the start of a section to keep, and choose `Markers > Mark In` (`I`).
3. Find the end of the section and choose `Markers > Mark Out` (`O`).
4. Choose `Clip > Insert` (`,`) to insert the section, with its audio, at the playhead in the targeted tracks (or drag the picture in the `Source Monitor` to the end of the sequence in the `Timeline` panel).
5. Repeat from step 2 to add more sections, including several sections of the same video.

### Clearing In / Out Points

- `⌥I`: Clear in point
- `⌥O`: Clear out point
- `⌥X`: Clear in and out points

## Export

1. Select the `Timeline` panel and choose `File > Export > Media...` (`⌘M`).
2. Under `Settings`, set `Format: H.264` (this makes an `.mp4`) and `Preset: Match Source - Adaptive High Bitrate` (or the closest `Match Source` or high quality preset).
3. Set `File Name` and `Location`.
4. Make sure the `Video` and `Audio` sections are both toggled on.
5. Below the preview, set `Range: Entire Source` (so the whole sequence is exported, not just an in / out range).
6. Click `Export` in the lower right. (Adobe Media Encoder is only needed to queue exports.)

## Timeline

- `HOME` / `END`: Move to the beginning / end of the sequence (if a clip is selected, this goes to the beginning or end of the selected clip, unselect with `⎋`)

## Essentials

The shortcuts to learn first: `␣`, `J` / `K` / `L`, `Q`, `W`, `⌘K`, `⇧⌦` (`Ripple Delete`), and `⌘M`.
