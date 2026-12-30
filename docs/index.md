# Controls as code that looks like the drawing

It started with ladder: a rung in Python that still reads like a rung. The wiring and the screens came next, the same way. Here is one motor in all three.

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
      <svg viewBox="0 0 320 185" role="img" aria-label="Two ladder rungs. Start latches Motor; Stop resets Motor.">
        <line class="pl-ladder__rail" x1="22" y1="22" x2="22" y2="161"></line>
        <line class="pl-ladder__rail" x1="298" y1="22" x2="298" y2="161"></line>

        <g class="pl-ladder__rung" data-ladder-rung="set">
          <line class="pl-ladder__wire" x1="22" y1="61" x2="86" y2="61"></line>
          <line class="pl-ladder__contact" x1="86" y1="47" x2="86" y2="75"></line>
          <line class="pl-ladder__contact" x1="112" y1="47" x2="112" y2="75"></line>
          <line class="pl-ladder__wire" x1="112" y1="61" x2="246" y2="61"></line>
          <circle class="pl-ladder__coil" cx="263" cy="61" r="17"></circle>
          <line class="pl-ladder__wire" x1="280" y1="61" x2="298" y2="61"></line>
          <text class="pl-ladder__label" x="99" y="39" text-anchor="middle">Start</text>
          <text class="pl-ladder__coil-mark" x="263" y="66" text-anchor="middle">S</text>
          <text class="pl-ladder__label" x="263" y="38" text-anchor="middle">Motor</text>
          <path class="pl-ladder__power" d="M22 61 H86 M86 61 H112 M112 61 H246 M280 61 H298"></path>
        </g>

        <g class="pl-ladder__rung" data-ladder-rung="reset">
          <line class="pl-ladder__wire" x1="22" y1="127" x2="86" y2="127"></line>
          <line class="pl-ladder__contact" x1="86" y1="113" x2="86" y2="141"></line>
          <line class="pl-ladder__contact" x1="112" y1="113" x2="112" y2="141"></line>
          <line class="pl-ladder__wire" x1="112" y1="127" x2="246" y2="127"></line>
          <circle class="pl-ladder__coil" cx="263" cy="127" r="17"></circle>
          <line class="pl-ladder__wire" x1="280" y1="127" x2="298" y2="127"></line>
          <text class="pl-ladder__label" x="99" y="105" text-anchor="middle">Stop</text>
          <text class="pl-ladder__coil-mark" x="263" y="132" text-anchor="middle">R</text>
          <text class="pl-ladder__label" x="263" y="104" text-anchor="middle">Motor</text>
          <path class="pl-ladder__power" d="M22 127 H86 M86 127 H112 M112 127 H246 M280 127 H298"></path>
        </g>

        <g class="pl-ladder__motor" aria-hidden="true">
          <circle cx="263" cy="166" r="5"></circle>
          <text x="251" y="170" text-anchor="end">Motor</text>
          <text data-motor-label x="273" y="170">ON</text>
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
### The screen

```python
with screen(1, "Motor", font="grow"):
    with row():
        lamp("Motor", tag="Motor", on="RUNS", off="STOPPED", grow=1)
    with row(grow=1):
        button("Start", tag="Start", role="start", grow=1)
        button("Stop", tag="Stop", role="stop", grow=1)
```

![The screen that this code makes: a lamp that says RUNS over a Start and a Stop button](images/motor-screen.svg){ .tool-panel__screen }
</div>

**[pycmore](https://pyrung.com/pycmore/)** puts a row of buttons on the screen where the code has a row of buttons. It picks the sizes, colors and fonts, shows you the screen in your browser, and makes a file that the C-more software imports.

> Once I had Python and AI for my ladder, doing the screens and schematics by hand felt like the '90s. So I built the other two.
>
> — Sam

Each one works on its own. ferrule and pycmore are early work, so check what they make before you use it on a machine.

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
    The conformance results come from one CPU, and yours may differ in ways the suite doesn't reach. Test on the real machine, with proper safeguards, before anything interacts with people. pyrung, ClickNick and pycmore are independent projects, not affiliated with or endorsed by AutomationDirect.

## Who it's for

**CLICK programmers** who want to see a program run before it is on a machine. Keep drawing ladder in CLICK. ClickNick simulates what you saved and shows the rung-by-rung difference before you paste anything back.

**Controls engineers** who want to test CLICK logic without hardware. Write with plain tag names, map them to X, Y, C, and DS addresses when you're ready, and let the validator tell you what CLICK's memory banks will and won't accept before you find out at the PLC.

**People who draw or build control panels**, with any brand of parts. Write the wiring as text with ferrule, and see each change in a diff. When a pin isn't connected, ferrule names the line and the fix.

**People who make C-more screens**, with any PLC. Write the screens as text with pycmore, and check them in your browser before you import them.

**Python developers** entering industrial automation. pyrung teaches ladder logic in the language and tools you already have: Python, pytest, and VS Code. Start with [Know Python? Learn Ladder Logic.](https://pyrung.com/pyrung/learn/)

**Makers and P1AM-200 users** who want a real scan cycle without writing the plumbing. The same program you tested on your laptop generates a CircuitPython scan loop with timers, counters, Modbus TCP, and SD-backed retentive state.

## Under the hood

[laddercodec](https://pyrung.com/laddercodec/) is the compatibility layer for CLICK ladder data, enabling reliable round-tripping between CLICK and the pyrung/ClickNick toolchain. [pyclickplc](https://pyrung.com/pyclickplc/) talks Modbus TCP to a CLICK PLC.

[How the pieces fit](overview.md){ .md-button } [Blog](blog/index.md){ .md-button }
