# Thunderbird — Attachment Panel Relayout

A `userChrome.css` snippet that moves the **attachment panel** to a more
logical position in Thunderbird's interface, both when **reading** and when
**composing** email.

---

## What it does

### Reading a message

By default Thunderbird stacks the message pane like this:

```
┌─────────────────────────┐
│  Header (From / To …)   │
├─────────────────────────┤
│  Message body           │
├─────────────────────────┤
│  Attachment panel  ▼    │  ← buried at the bottom
└─────────────────────────┘
```

After applying the snippet the order becomes:

```
┌─────────────────────────┐
│  Header (From / To …)   │
├─────────────────────────┤
│  Attachment panel  ▲    │  ← visible right after the header
├─────────────────────────┤
│  Message body           │
└─────────────────────────┘
```

Attachments are now immediately visible just below the header.

### Composing a message

The same logic is applied to the compose window.  The attachment bucket is moved
**above** the editor area, between the header and the message body, so you
always see what files are attached while you write. The attachment bucket is
also capped at `120 px` in height (scrollable) to avoid it eating into the
writing area.

---

## Installation

1. Find (or create) your Thunderbird **profile folder**:
   - Open Thunderbird → *Help* → *Troubleshooting Information*
   - Click **Open Profile Folder**

2. Inside the profile folder, open (or create) the sub-folder `chrome/`.

3. Copy `userChrome.css` into that folder.  
   If a `userChrome.css` already exists, append the contents of this file to
   it.

4. Enable `userChrome.css` loading in Thunderbird — it is **off by default**:
   - Open Thunderbird → *Edit* → *Preferences* (or the hamburger menu →
     *Settings*)
   - In the URL bar of the Settings tab type `about:config` and press Enter
   - Search for `toolkit.legacyUserProfileCustomizations.stylesheets`
   - Set the preference to **`true`**

5. Restart Thunderbird completely.

---

## Compatibility

| Thunderbird version | Status |
|---|---|
| 115 (Supernova) | ✅ Tested |
| 128 (ESR) | ✅ Tested |
| Older releases | ⚠️ Untested — element IDs may differ |

The snippet targets stable internal element IDs (`#messagepanebox`,
`#attachmentView`, `#composeContentBox`, etc.).  Future Thunderbird releases
may rename these IDs; check the
[Thunderbird source](https://searchfox.org/comm-central/source) if something
breaks after an update.

---

## How it works

### Reading pane

The trick is straightforward: `#messagepanebox` is turned into a **flexbox
column** and the three children are given explicit `order` values so that
`#attachmentView` (order 2) sits between `#singleMessage` / the header
(order 1) and `#messagepane` / the body (order 3).  
The `#attachment-splitter` drag handle is hidden because it would appear in
an awkward position and resizing is not needed.

### Compose window

`#composeContentBox` is turned into a **CSS grid** with the contacts sidebar
spanning all rows on the left and the toolbar / format bar / attachment bucket
/ editor stacked in rows on the right.  Both splitters (`#headersSplitter`,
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
