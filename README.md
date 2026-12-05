# Simple Neuron Simulator

A small, browser-based **leaky integrate-and-fire (LIF) neuron simulator**. It uses a leaking-fountain analogy to show how a neuron accumulates incoming signals, gradually loses voltage between signals, and produces an output spike when its voltage reaches a threshold.

## Project files

- `index.html` — page structure, SVG visualization, styles, and simulation controls.
- `neuron.js` — neuron model, simulation loop, drawing logic, and control handling.

## Run it

No build tools, packages, or server are required.

1. Keep `index.html` and `neuron.js` in the same directory.
2. Open `index.html` in a modern web browser.

If your browser restricts local scripts, start a simple local server from the project directory:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## How the simulator works

The simulator represents the neuron's membrane voltage as a normalized value:

- `0` represents the resting level.
- `1` represents the firing threshold.
- Each incoming signal adds a fixed amount (`KICK = 0.5`).
- Between inputs, the voltage decays exponentially toward rest.
- When the voltage reaches or exceeds the threshold, the neuron emits a spike and resets to `0`.

The continuous leaky integrate-and-fire equation is:

\[
\tau \frac{du}{dt} = -(u-u_{rest}) + R I(t)
\]

Between incoming signals, the normalized voltage follows:

\[
L(t+\Delta t) = L(t)e^{-\Delta t/\tau}
\]

Incoming signals are generated randomly. At each 1 ms simulation step, the probability of an input arriving is `rateHz / 1000`.

## Controls

- **Signals arriving per second** — changes the average rate of incoming signals.
- **Memory (leak time constant)** — changes how quickly the voltage decays. A larger time constant means slower leakage and longer-lasting inputs.
- **Preset buttons** — quickly switch between quiet, busy, very busy, short-memory, and long-memory settings.

The visualization shows the voltage trace, incoming-signal markers, output-spike markers, and a fountain-like tube whose water level represents the neuron's voltage.

## Try these experiments

1. Select **Quiet input** and observe how often the neuron fires.
2. Select **Very busy input** and compare the output spike frequency.
3. Keep the input rate steady and compare **Short memory** with **Long memory**.
4. Notice that the same number of inputs can have different effects depending on how close together they arrive.

## Model parameters

The main simulation parameters are defined near the top of `neuron.js`:

| Parameter | Default | Meaning |
|---|---:|---|
| `KICK` | `0.5` | Voltage added by one incoming signal |
| `WINDOW_MS` | `200` | Time span shown in the plots |
| `SIM_MS_PER_SECOND` | `80` | Simulation milliseconds per real second |
| `rateHz` | `150` | Average incoming-signal rate |
| `tauMs` | `20` | Leak time constant |

## Scope and limitations

This is an educational, simplified model—not a detailed biological neuron simulation. It does not model the shape of an action potential, different synaptic strengths or locations, refractory periods, or the detailed electrical properties of a real cell. Its purpose is to demonstrate the basic **integrate → leak → threshold → fire → reset** behavior.

## License

No license is specified. Add a license file if you intend to distribute or reuse the project publicly.
