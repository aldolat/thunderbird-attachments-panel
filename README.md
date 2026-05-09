# Thunderbird Attachment Panel Relayout

A `userChrome.css` snippet for those who want the **attachment panel** above the
message body in Thunderbird, both when **reading** and when **composing** email.

- [What it does](#what-it-does)
  - [Reading a message](#reading-a-message)
  - [Composing a message](#composing-a-message)
- [Installation](#installation)
- [Compatibility](#compatibility)
- [How it works](#how-it-works)
  - [Reading pane](#reading-pane)
  - [Compose window](#compose-window)
- [Contributing](#contributing)
- [License](#license)

## What it does

### Reading a message

By default Thunderbird stacks the message pane like this:

```
┌─────────────────────────┐
│  Header (From / To …)   │
├─────────────────────────┤
│  Message body           │
├─────────────────────────┤
│  Attachment panel  ◄    │  ← buried at the bottom
└─────────────────────────┘
```

After applying the snippet the order becomes:

```
┌─────────────────────────┐
│  Header (From / To …)   │
├─────────────────────────┤
│  Attachment panel  ◄    │  ← visible right after the header
├─────────────────────────┤
│  Message body           │
└─────────────────────────┘
```

Attachments are now immediately visible just below the header.

### Composing a message

The same logic is applied to the compose window.  The attachment bucket is moved
**above** the editor area, between the header and the message body. The
attachment bucket is also capped at `120 px` in height (scrollable) to avoid it
eating into the writing area.

---

## Installation

1. Find (or create) your Thunderbird **profile folder**:
   - Open Thunderbird → *Help* → *Troubleshooting Information*
   - In Profile Folder click **Open path**

2. Inside the profile folder, open (or create) the sub-folder `chrome` (all
   underscore).

3. Copy `userChrome.css` into that folder.  
   If a `userChrome.css` already exists, append the contents of this file to
   it.

4. Enable `userChrome.css` loading in Thunderbird — it is **off by default**:
   - Open Thunderbird → *Settings* → *General* → *Config Editor...*
   - In the search field search for `toolkit.legacyUserProfileCustomizations.stylesheets`
   - Set the preference to **`true`**

5. Restart Thunderbird.

---

## Compatibility

| Thunderbird version | Status |
|---|---|
| 115 (Supernova) | ✅ Tested |
| 128 (ESR) | ⚠️ Untested — element IDs may differ |
| Older releases | ⚠️ Untested — element IDs may differ |

The snippet targets internal element IDs (`#messagepanebox`,
`#attachmentView`, `#composeContentBox`, etc.).  Future Thunderbird releases
may rename these IDs; check the
[Thunderbird source](https://searchfox.org/comm-central/source) if something
breaks after an update.

---

## How it works

### Reading pane

The trick is straightforward: `#messagepanebox` is turned into a **flexbox
column** and the three children are given explicit `order` values so that
`#attachmentView` (order 2) sits between `#singleMessage` (the header, order 1)
and `#messagepane` (the body, order 3).  
The `#attachment-splitter` drag handle is hidden because it would appear in
an awkward position and resizing is not needed.

### Compose window

`#composeContentBox` is turned into a **CSS grid** with the contacts sidebar
spanning all rows on the left and the toolbar / attachment bucket / format bar /
editor stacked in rows on the right.  Both splitters (`#headersSplitter`,
`#attachmentSplitter`) are hidden for the same reason as above.

---

## Contributing

Pull requests are welcome.  If the snippet breaks after a Thunderbird update,
please open an issue with:

- Your Thunderbird version
- Which part of the layout is broken (reading / composing / both)

---

## License

GNU GPLv3.
