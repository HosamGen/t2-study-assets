# t2-study-assets

Images and survey pages for a human annotation study (Track 2: yes/no questions about pairs of photos).
Served with GitHub Pages so the Prolific survey can show the images by link.

- `pairs/`: one combined image per question, BEFORE and EDITED labelled (side by side, or stacked for wide photos); these are what the survey shows
- `images/`: the separate `h###_before.jpg` and `h###_edited.jpg` (numbered boxes already drawn)
- `examples/pairs/`, `examples/images/`: the 3 worked examples
- `survey/set_A.json`, `survey/set_B.json`: the 104 pages of each survey (instructions, 3 examples, 100 questions)
- `survey/split.json`: which question is "Question n" of each set
- `agent_brief.txt`: instructions for the browser agent that builds the surveys
- `agent_update.txt`: how to switch an already-built survey to the combined images

No answers or model outputs are in this repository. Temporary: it will be removed after the study.
