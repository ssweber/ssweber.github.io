# How it fits

Ladder leaves CLICK as readable source, gets tested in Python, and comes back through the clipboard. The project file changes only when you save it in CLICK Programming Software.

<ol class="round-trip" aria-label="The CLICK round trip">
  <li class="round-trip__step">
    <span class="round-trip__where">CLICK</span>
    <strong>Save the project</strong>
    <p>Draw ladder as usual. Save <code>Machine.ckp</code>.</p>
  </li>
  <li class="round-trip__step">
    <span class="round-trip__where">ClickNick</span>
    <strong>Source refreshes</strong>
    <p>Every save regenerates the ladder as pyrung text. Your tests and notes stay put.</p>
  </li>
  <li class="round-trip__step">
    <span class="round-trip__where">ClickNick · pyrung</span>
    <strong>Simulate or test</strong>
    <p>Run it in the Simulator and ask why. Or write pytest cases and trace cause and effect. No hardware.</p>
  </li>
  <li class="round-trip__step">
    <span class="round-trip__where">ClickNick → CLICK</span>
    <strong>Paste back</strong>
    <p>Review Changes shows the rung diff. Copy to Click puts the rungs you pick on the clipboard. Paste in CLICK, save.</p>
  </li>
</ol>

<div class="round-trip__rule">
  <strong>ClickNick never edits a <code>.ckp</code>.</strong>
  The project file changes only when you save it in CLICK Programming Software. Everything else is a copy you can regenerate.
</div>

<div class="library-cards" markdown>
<div class="library-card" markdown>
<span class="library-card__name">ClickNick</span>

### The app

A Simulator for your saved program, with a Console that answers why and how. Nickname autocomplete, program checks, and your ladder (as Python) after every save, beside CLICK Programming Software. Windows.

[ClickNick →](https://pyrung.com/clicknick/)
</div>
<div class="library-card" markdown>
<span class="library-card__name">pyrung</span>

### The engine

A Python DSL that reads like ladder and scans like a CLICK, with pytest, a VS Code debugger, and cause/effect tracing. Also generates CircuitPython for the P1AM-200.

[pyrung docs →](https://pyrung.com/pyrung/)
</div>
<div class="library-card" markdown>
<span class="library-card__name">laddercodec</span>

### The codec

The compatibility layer for CLICK ladder data. Reads and writes CLICK's native representations and enables reliable round-tripping between CLICK and the pyrung/ClickNick toolchain.

[laddercodec →](https://pyrung.com/laddercodec/)
</div>
<div class="library-card" markdown>
<span class="library-card__name">pyclickplc</span>

### The wire

Modbus TCP client and server for CLICK PLCs, plus the data I/O for addresses and DataView files. Both pyrung and ClickNick are built on it.

[pyclickplc →](https://pyrung.com/pyclickplc/)
</div>
</div>

## Wiring, panels and screens

ferrule is for the wiring drawing, dinrail is for the layout of the control panel, and pycmore is for the operator screens. Each one works on its own, and none of them needs a CLICK.

<div class="library-cards" markdown>
<div class="library-card" markdown>
<span class="library-card__name">ferrule</span>

### The drawing

Control panel wiring as Python. It numbers the wires, checks the circuits and draws the pages, in US or IEC symbols. It works with any brand of parts, with or without a PLC.

[ferrule →](https://pyrung.com/ferrule/)
</div>
<div class="library-card" markdown>
<span class="library-card__name">dinrail</span>

### The panel

Control panel layouts as Python: rails, wire duct and devices. It keeps the space that each maker recommends, and draws the panel to scale with the cut list. Use the parts that it knows, or give the sizes of your own.

[dinrail →](https://pyrung.com/dinrail/)
</div>
<div class="library-card" markdown>
<span class="library-card__name">pycmore</span>

### The screens

Screens for AutomationDirect C-more panels as Python, with a preview in your browser. It can create the tags for a CLICK, Productivity or Do-more PLC. For another PLC, it uses the tags that your C-more project has. Windows.

[pycmore →](https://pyrung.com/pycmore/)
</div>
</div>
