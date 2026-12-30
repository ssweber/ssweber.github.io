# Controls as code that looks like the drawing

It started with ladder: a rung in Python that still reads like a rung. The wiring, the panel and the screens came next, the same way. Here is one motor in all four.

<section class="pl-demo" data-pl-demo data-state="start" data-motor-state="on" role="group" aria-labelledby="pl-demo-title">
  <h2 id="pl-demo-title" class="pl-demo__title">The ladder</h2>
  <div class="pl-demo__views">
    <div class="pl-source">
      <div class="pl-source__label">pyrung</div>
      <div class="pl-block" role="img" aria-label="pyrung source for the Start latch and Stop reset rungs">
        <div><span class="pl-kw">with</span> <span class="pl-cls">Program</span>() <span class="pl-kw">as</span> logic:</div>
        <div class="pl-blank"></div>
        <div data-pl-condition data-code-rung="set">    <span class="pl-kw">with</span> <span class="pl-cls">rung</span>(Start):<span class="pl-anno" data-pl-condition-note>True</span></div>
        <div data-pl-body data-code-rung="set">        <span class="pl-fn">latch</span>(Motor)<span class="pl-anno" data-pl-body-note>Motor ON</span></div>
        <div class="pl-blank"></div>
        <div data-pl-condition data-code-rung="reset">    <span class="pl-kw">with</span> <span class="pl-cls">rung</span>(Stop):<span class="pl-anno" data-pl-condition-note>False</span></div>
        <div data-pl-body data-code-rung="reset">        <span class="pl-fn">reset</span>(Motor)<span class="pl-anno" data-pl-body-note>skipped</span></div>
      </div>
    </div>

    <figure class="pl-ladder">
      <figcaption>CLICK</figcaption>
      <svg viewBox="0 0 283 188" font-family="Segoe UI, sans-serif" role="img" aria-label="Two CLICK ladder rungs. Start sets Motor. Stop resets Motor.">
        <g class="pl-ladder__rung" data-ladder-rung="set" transform="translate(0 0)">
          <line x1="5" y1="4" x2="5" y2="81" stroke="#000000" stroke-width="1"/>
          <rect class="pl-ladder__live" x="100" y="55" width="13" height="19"/>
          <line x1="5" y1="64" x2="100" y2="64" stroke="#000000" stroke-width="1"/>
          <line x1="113" y1="64" x2="207" y2="64" stroke="#000000" stroke-width="1"/>
          <line x1="100" y1="55" x2="100" y2="73" stroke="#000000" stroke-width="2"/>
          <line x1="113" y1="55" x2="113" y2="73" stroke="#000000" stroke-width="2"/>
          <rect x="93" y="41" width="9" height="9" fill="#2f4a46" stroke="#000000"/>
          <text x="98" y="49" class="badge" fill="#86e0d4" text-anchor="middle">B</text>
          <text x="105" y="50" class="addr">C1</text>
          <text x="106" y="35" class="nick" fill="#1a1aff" text-anchor="middle">Start</text>
          <line x1="207" y1="64" x2="207" y2="64" stroke="#000000" stroke-width="1"/>
          <rect class="pl-ladder__live" x="221" y="53" width="45" height="23"/>
          <line x1="207" y1="64" x2="216" y2="64" stroke="#000000" stroke-width="1"/>
          <path d="M219.5 53.5 A5 11 0 0 0 219.5 74.5" fill="none" stroke="#000000" stroke-width="1"/>
          <path d="M267.5 74.5 A5 11 0 0 0 267.5 53.5" fill="none" stroke="#000000" stroke-width="1"/>
          <text x="243.5" y="68.5" class="addr" text-anchor="middle">SET</text>
          <rect x="225" y="41" width="9" height="9" fill="#2f4a46" stroke="#000000"/>
          <text x="230" y="49" class="badge" fill="#86e0d4" text-anchor="middle">B</text>
          <text x="237" y="50" class="addr">Y001</text>
          <text x="243.5" y="35" class="nick" fill="#1a1aff" text-anchor="middle">Motor</text>
        </g>
        <g class="pl-ladder__rung" data-ladder-rung="reset" transform="translate(0 77)">
          <line x1="5" y1="4" x2="5" y2="81" stroke="#000000" stroke-width="1"/>
          <rect class="pl-ladder__live" x="100" y="55" width="13" height="19"/>
          <line x1="5" y1="64" x2="100" y2="64" stroke="#000000" stroke-width="1"/>
          <line x1="113" y1="64" x2="207" y2="64" stroke="#000000" stroke-width="1"/>
          <line x1="100" y1="55" x2="100" y2="73" stroke="#000000" stroke-width="2"/>
          <line x1="113" y1="55" x2="113" y2="73" stroke="#000000" stroke-width="2"/>
          <rect x="93" y="41" width="9" height="9" fill="#2f4a46" stroke="#000000"/>
          <text x="98" y="49" class="badge" fill="#86e0d4" text-anchor="middle">B</text>
          <text x="105" y="50" class="addr">C2</text>
          <text x="106" y="35" class="nick" fill="#1a1aff" text-anchor="middle">Stop</text>
          <line x1="207" y1="64" x2="207" y2="64" stroke="#000000" stroke-width="1"/>
          <rect class="pl-ladder__live" x="221" y="53" width="45" height="23"/>
          <line x1="207" y1="64" x2="216" y2="64" stroke="#000000" stroke-width="1"/>
          <path d="M219.5 53.5 A5 11 0 0 0 219.5 74.5" fill="none" stroke="#000000" stroke-width="1"/>
          <path d="M267.5 74.5 A5 11 0 0 0 267.5 53.5" fill="none" stroke="#000000" stroke-width="1"/>
          <text x="243.5" y="68.5" class="addr" text-anchor="middle">RST</text>
          <rect x="225" y="41" width="9" height="9" fill="#2f4a46" stroke="#000000"/>
          <text x="230" y="49" class="badge" fill="#86e0d4" text-anchor="middle">B</text>
          <text x="237" y="50" class="addr">Y001</text>
          <text x="243.5" y="35" class="nick" fill="#1a1aff" text-anchor="middle">Motor</text>
        </g>
        <g class="pl-ladder__motor" aria-hidden="true">
          <circle cx="239" cy="176" r="5"></circle>
          <text x="229" y="180" text-anchor="end">Motor</text>
          <text data-motor-label x="248" y="180">ON</text>
        </g>
      </svg>
    </figure>
  </div>
</section>

**[pyrung](https://pyrung.com/pyrung/)** is where it started. It runs the rungs in the scan order of a CLICK PLC, so you can test them before there is a machine. [ClickNick](https://pyrung.com/clicknick/) then pastes them into CLICK.

<div class="tool-panel" markdown>
### The wiring

```python
with Sheet("Motor"):
    with power(L1, L2, L3):
        with wire(breaker, starter, overload):
            load(motor)
    with power(DC_24V, ret=DC_0V):
        with wire(plc.y[1], overload.trip.nc):
            load(starter)
```

[![The sheet that this code draws: the power circuit of the motor, and the PLC output that pulls in the starter](images/motor-wiring.svg)](images/motor-wiring.svg)
</div>

**[ferrule](https://pyrung.com/ferrule/)** reads a row from left to right, like the schematic. Each device is declared once, above this part of the file. ferrule numbers the wires, adds the pins and references, checks the circuits and draws the pages, in US or IEC symbols. It works with any brand of parts, with or without a PLC.

<div class="tool-panel" markdown>
### The panel

```python
with BackPanel(width=16, height=15) as panel:
    duct("1.5x3")
    with dinrail():
        device("CB1", part=breaker)
        device("M1", part=starter)
        spacer()
        device("PLC1", part=plc)
    duct("1.5x3")
```

![The back panel that this code lays out: the breaker, the starter and the PLC on one rail, between two wire ducts](images/motor-panel.svg){ .tool-panel__back-panel }
</div>

**[dinrail](https://pyrung.com/dinrail/)** stacks the wire duct and the rails in the order that you write them. It works out the positions with the space that each maker recommends, and draws the back panel to scale, with the parts and the cut list.

<div class="tool-panel" markdown>
### The screen

```python
with Screen(1, "Motor", font="grow"):
    with row():
        lamp("Motor", tag="Motor", on="RUNS", off="STOPPED", grow=1)
    with row(grow=1):
        button("Start", tag="Start", role="start", grow=1)
        button("Stop", tag="Stop", role="stop", grow=1)
```

![The screen that this code makes: a lamp that says RUNS over a Start and a Stop button](images/motor-screen.svg){ .tool-panel__screen }
</div>

**[pycmore](https://pyrung.com/pycmore/)** puts a row of buttons on the screen where the code has a row of buttons. It picks the sizes, colors and fonts, shows you the screen in your browser, and makes a file that the C-more software imports.

> Once I had Python and AI for my ladder, doing the screens and schematics by hand felt like the '90s. So I built the other three.
>
> — Sam

Each one works on its own. ferrule, dinrail and pycmore are early work, so check what they make before you use it on a machine.

<div class="visitor-paths" markdown>
<div class="visitor-path visitor-path--primary" markdown>
## Draw your ladder in CLICK?

[ClickNick](https://pyrung.com/clicknick/) sits beside CLICK Programming Software and runs your saved program in a Simulator, with no PLC attached. Work the switches, step scan by scan, and ask `why` an output is off. Windows.

`uv tool install clicknick`

[ClickNick](https://pyrung.com/clicknick/){ .md-button .md-button--primary }
</div>
<div class="visitor-path" markdown>
## Rather write it in Python?

`pip install pyrung`, then the [Quickstart](https://pyrung.com/pyrung/getting-started/quickstart/). Existing CLICK project? ClickNick generates the pyrung source from your `.ckp`.

[pyrung docs](https://pyrung.com/pyrung/){ .md-button }
</div>
</div>

## Why pyrung

CLICK PLCs ship with no simulator, no version control beyond copies of a `.ckp`, and no way to test a program short of downloading it to a real PLC. You draw the ladder in CLICK Programming Software, download it to hardware, and hope. The Structured Text crowd has options. The ladder crowd doesn't.

pyrung is that option. It is an engine that runs ladder the way a CLICK scans it, and you can reach it two ways: ClickNick simulates the program you saved in CLICK, and pyrung on its own lets you write and test the same rungs in Python first.

A simulator is only as good as its engine, so pyrung is checked against a real CLICK, one case at a time. [Does Click Have a Simulator? Now It Does](blog/click-plc-simulator.md) tells how, and the [conformance page](https://pyrung.com/pyrung/guides/conformance/) has the current count.

!!! warning "A simulator, not a substitute for testing"
    The conformance results come from one CPU, and yours may differ in ways the suite doesn't reach. Test on the real machine, with proper safeguards, before anything interacts with people. pyrung, ClickNick, dinrail and pycmore are independent projects, not affiliated with or endorsed by AutomationDirect.

## Where to start

| You want to | Start with |
|---|---|
| See your CLICK program run, with no PLC | [ClickNick](https://pyrung.com/clicknick/) |
| Write ladder in Python, and test it | [pyrung](https://pyrung.com/pyrung/getting-started/quickstart/) |
| Draw the wiring of a control panel, with any brand of parts | [ferrule](https://pyrung.com/ferrule/getting-started/quickstart/) |
| Lay out a back panel to scale, with its cut list | [dinrail](https://pyrung.com/dinrail/quickstart/) |
| Make the screens of a C-more panel, with any PLC | [pycmore](https://pyrung.com/pycmore/) |
| Learn ladder, when you know Python | [Know Python? Learn Ladder Logic.](https://pyrung.com/pyrung/learn/) |
| Run your ladder on a P1AM-200 | [pyrung for CircuitPython](https://pyrung.com/pyrung/guides/circuitpy-quickstart/) |

## Under the hood

[laddercodec](https://pyrung.com/laddercodec/) is the compatibility layer for CLICK ladder data, enabling reliable round-tripping between CLICK and the pyrung/ClickNick toolchain. [pyclickplc](https://pyrung.com/pyclickplc/) talks Modbus TCP to a CLICK PLC.

[How the pieces fit](overview.md){ .md-button } [Blog](blog/index.md){ .md-button }
