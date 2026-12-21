# Widgets

Display scripts for my chat widgets: Sources list, change-control view, on-your-return list, not-checked list, status list (no change plus not checked), copy box, what's-waiting checklist, flight ticket, and the day cards' styles. Each is loaded from a tagged release.

## Releasing a version

A chat session pushes the commit to main. I publish the release myself, which creates the tag. Sessions can't create tags or releases, and never publish one under my account unless I authorize that exact release myself.

Copyright (c) 2026 caboho. All rights reserved.

No license is granted. You may not use, copy, modify or distribute this code without written permission.

## day-card.css (open, update and close cards)

`day-card.css` holds the cards' styles: base, layout, the NEW / MOVED / MOST IMPORTANT tags, the outlined lists and the stakes line (`.dk`). The part-of-day sky icon is a static inline SVG written into each card (no script), so it shows at once and offline.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/caboho/widgets@v1.20.0/day-card.css">
<div class="od"><div><div class="ey"><svg …></svg>Close the day · Sun Nov 8, 2026 · 📍 Bogotá</div>…</div>…</div>
```

## ticket.js (flight ticket card)

Post with the chat's widget tool, changing only the data in `window.TK`. The script tag comes first and the data script calls `TKr()` itself, like the other widgets here (a data script placed before the script tag rendered an empty card in the chat) (one object per leg in `legs`; omit `via` for a nonstop; `theme` is `"light"` or `"auto"`):

```html
<div id="tk"></div><script src="https://cdn.jsdelivr.net/gh/caboho/widgets@v1.13.1/ticket.js"></script><script>window.TK={theme:"light",sr:"",airline:"Airline · Boarding itinerary",cabin:"Economy",passenger:"",date:"",booking:"",from:{code:"",city:""},to:{code:"",city:""},total:"",via:"",legs:[{flight:"",seat:"",dep:"",depAp:"",arr:"",arrAp:"",dur:"",op:"",plane:"",link:""}],conns:[],notes:[],foot:["",""]};window.TKr?TKr():document.getElementById("tk").textContent=TK.legs.map(function(l){return l.flight+" "+l.dep+" "+l.depAp+" → "+l.arr+" "+l.arrAp+(l.seat?" · seat "+l.seat:"")}).join(" | ")+" · booking "+TK.booking</script>
```

`notes` entries are `[Tabler icon name, text]`; `link` is a FlightAware page (ICAO airline code, e.g. AEA193 for UX193).

## endings.js (reply endings)

When each ending is used, and what it says: the rules file cb-reply-endings.md in my Claude memory. This section holds only the snippets. Post with the chat's widget tool. Write plain text in `window.EN` (the script escapes it; escape a double quote inside a string as `\"`). A link whose second item is a web address (https://…) opens that page in a new tab, with ↗ after its label, instead of sending a reply. If the scripts fail to load, each snippet shows its text as plain lines.

Look, set without a release by CSS custom properties on the snippet's `<div id="en">` style: for all lines `--en-font`, `--en-size`, `--en-line`, `--en-weight`, `--en-color`, `--en-link`; for one line `--en-<kind>-font`, `-size`, `-weight` or `-color` (kind: set, paused, done, still, info); spacing `--en-gap-done` (8px under ☑️ Done by Claude) and `--en-gap-set` (12px above ✅ after the ℹ️ row). Unset means the default: the ℹ️ row's sans at 14 px. A look change edits every snippet here, so all endings match. Chip colors for a link label's leading letter or row number: `--en-chip-bg`, `--en-chip-color`, `--en-chip-edge`.

**Still on you** (`k:"still"`; `s` the step; `t` the Done link's reply; `g` extra links, e.g. `[["Do it","Do it · tag"],["Guide me","Guide me · tag"]]` for a GitHub step: a link that opens a page is drawn right after the step, links that send a reply after "then click Done"; `c` commands, each shown in a Copy box):

```html
<div id="en" style="white-space:pre-wrap"></div><script src="https://cdn.jsdelivr.net/gh/caboho/widgets@v1.6.0/copy-box.js"></script><script src="https://cdn.jsdelivr.net/gh/caboho/widgets@v1.23.0/endings.js"></script><script>window.EN={k:"still",d:1,s:"step",t:"Done · tag",g:[],c:[]};window.ENr?ENr():document.getElementById("en").textContent=(EN.d?"☑️ Done by Claude\n":"")+"🔲 Still on you: "+EN.s+((EN.g||[]).length?" · "+EN.g.map(function(l){return l[0]}).join(" · "):"")+" — then click Done"+(EN.c.length?"\n"+EN.c.join("\n"):"")</script>
```

**ℹ️ row** (`k:"info"`; `r` one entry per line: `[chat, what's queued, command or ""]`; ✅ is drawn as the last line):

```html
<div id="en" style="white-space:pre-wrap"></div><script src="https://cdn.jsdelivr.net/gh/caboho/widgets@v1.6.0/copy-box.js"></script><script src="https://cdn.jsdelivr.net/gh/caboho/widgets@v1.23.0/endings.js"></script><script>window.EN={k:"info",r:[["Chat","What's queued","/outboxreceive"]]};window.ENr?ENr():document.getElementById("en").textContent=EN.r.map(function(r){return "ℹ️ "+r.filter(Boolean).join(" · ")}).join("\n")+"\n✅ All set, you're free."</script>
```

**Lone line** (`k:"set"` for ✅ All set, only when the reply posts another widget; `k:"paused"` for ✨ Paused): the ℹ️ row snippet's div and endings.js script tag, with `window.EN={k:"set"}` (or `{k:"paused"}`); fallback text: "✅ All set, you're free." (or "✨ Paused").

## copy-box.js (Copy buttons and tap-to-copy chips)

A Copy button carries its own text in a `data-t` attribute and copies with a hidden textarea and `document.execCommand('copy')` first, then `navigator.clipboard.writeText`, showing "Copied", or "Select and copy" if both fail. The text beside it stays selectable (`user-select: all`). It also draws the ℹ️ row's tap-to-copy chips. Change only TEXT, written as plain text (`<` as `&lt;`, `&` as `&amp;`); one script tag draws every `data-copy` box in the widget; if the script fails to load, the text still shows and can be selected:

```html
<div data-copy>TEXT</div><script src="https://cdn.jsdelivr.net/gh/caboho/widgets@v1.6.0/copy-box.js"></script>
```

## on-your-return.js (⌛️ On your return)

Change only `c` (the Continue line) and `r` (one entry per step: `[number, step name, what it does, optional [link label, "Label · tag" or the https address of a page, such as the log]]`); if the script fails to load, the snippet shows a plain one-line list:

```html
<div id="oyr"></div><script src="https://cdn.jsdelivr.net/gh/caboho/widgets@v1.2.0/on-your-return.js"></script><script>window.OYR={c:"Continue …",r:[["1","Step name","what it does, so we …",["Link label","Label · tag"]],["2","Step name","what it does"]]};window.OYRr?OYRr():document.getElementById("oyr").textContent="⌛️ On your return · "+OYR.c+" · "+OYR.r.map(function(r){return r[0]+" "+r[1]}).join(" · ")</script>
```
