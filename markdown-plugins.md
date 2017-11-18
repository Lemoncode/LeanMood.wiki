Library `markdonw-it` was finally chosen as our markdown parser due to [#156](https://github.com/Lemoncode/LeanMood/issues/156).

This library represents the core of the parser to support markdown specification. However, syntax can be extended and enriched by the use of plugins. The whole set of plugins can be found [here](https://www.npmjs.com/browse/keyword/markdown-it-plugin). 

# List of release candidate plugins

[Pending to agree with team members]

# List of evaluated plugins

The following plugins have been evaluated in LeanMood successfully:


- ### `markdown-it-abbr` [v1.0.4] [5kB / 3kB minified]
  Enable abbreviations and its corresponding popups.

  Markdown example:
  ```
  This is HTML abbreviation example.

  *[HTML]: Hyper Text Markup Language
  ```
  Render:

  ![Abbreviation](blob/mditAbbr.png)



- ### `markdown-it-checkbox` [v1.1.0] [3kB / 2kB minified]
  Enable checkbox representation.

  Markdown example:
  ```
  Todo List:

  [x] Buy some fruit

  [ ] Go to gym
  ```
  Render:

  ![Checkbox](blob/mditCheckbox.png)



- ### `markdown-it-emoji` [v1.4.0] [46,3kB / same minified]
  It adds emoji and emoticons syntax support.

  Markdown example:
  ```
  ## Emojies 8-)

  Classic markup: :wink: :cry: :laughing: :yum:

  Shortcuts (emoticons): :-) :-( ;)
  ```
  Render:

  ![Emojis](blob/mditEmoji.png)



- ### `markdown-it-footnote` [v3.0.1] [12kB / 6kB minified]
  It renders footnotes with an easy syntax based on tags.

  Markdown example:
  ```
  Here is a footnote reference,[^1] and another.[^longnote]

  Here is an inline note.^[Inlines notes are easier to write, since
  you don't have to pick an identifier and move down to type the
  note.]

  This is just sample text to fill the space. Footnotes will appear at the end of the page.

  [^1]: Here is the footnote.
  [^longnote]: Here's one with multiple blocks.
  
      Subsequent paragraphs are indented to show that they
  belong to the previous footnote.

  ```
  Render:
  ![Footnotes](blob/mditFootnotes.png)

  #### WARNING: Footnotes links won't work with react-router out of the box. React-router does not support navigation to URL with hashed IDs. Refer to the following commits to see how I fixed it:
  [Commit1](https://github.com/Lemoncode/LeanMood/pull/168/commits/97e2194c635ee39641e5b96590ac0056c1a89b6a), [Commit2](https://github.com/Lemoncode/LeanMood/pull/168/commits/18edc527116ad959323a2249c8ed2fbdc8bc5209), [Commit3](https://github.com/Lemoncode/LeanMood/pull/168/commits/a8fd6bf1bb510c25cfae677a67da145c78e56e0f)

- ### `markdown-it-ins` [v2.0.0] [3kB / 2kB minified]
  Syntax to make text appear inserted.
  
  Markdown example:
  ```
  ++Inserted text++
  ```
  Render:

  ![Inserted text](blob/mditIns.png)



- ### `markdown-it-mark` [v2.0.0] [3kB / 2kB minified]
  Syntax to make text appear marked.

  Markdown example:
  ```
  ==Marked text==
  ```
  Render:

  ![Marked text](blob/mditMark.png)



- ### `markdown-it-sub` [v1.0.0] [2kB / same minified]
- ### `markdown-it-sup` [v1.0.0] [2kB / same minified]
  Subscript and superscript syntax.

  Markdown example:
  ```
  - 19^th^
  - H~2~O
  ```
  Render:

  ![Subscript and superscript](blob/mditSubSup.png)


 