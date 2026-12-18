# Wenyi Zhang

Creative technologist in New York, working on interactive systems with generative AI, real-time graphics and robotics. Currently at [Volvox Labs](https://volvoxlabs.com/), authoring and running motion for industrial robot arms.

## Play in the browser

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://iris.wenyizhang.com/"><img src="https://www.wenyizhang.com/images/projects/iris/card.webp" alt="Iris" width="100%"></a>
      <p><b><a href="https://iris.wenyizhang.com/">Iris</a></b><br>
      A watercolour to paint on. Water and pigment are simulated live in WebGPU compute shaders, so the painting keeps unfolding after the brush stops.<br>
      <sub>WebGPU · WGSL · TypeScript · Web Audio</sub></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://play.wenyizhang.com/"><img src="https://www.wenyizhang.com/images/lab/player-two.webp" alt="Player Two" width="100%"></a>
      <p><b><a href="https://play.wenyizhang.com/">Player Two</a></b><br>
      A pocket console of twelve dancing players, each made from a single photograph by a chain of generative models on fal (BRIA, SAM 3D Body, FLUX.2).<br>
      <sub>TypeScript · three.js · MediaPipe · fal</sub></p>
    </td>
  </tr>
</table>

## Robotics

Motion for industrial arms is authored procedurally, checked against what the hardware can survive, rehearsed in simulation and then run live.

- **Expressive robot motion** (Volvox Labs): a procedural library of 70 gestures, each starting and ending at rest and annotated with Laban effort qualities; sequences rehearsed in an Isaac Sim model of the room, then run on a Fairino FR20 that draws in UV light.
- **[houdini-robot-toolkit](https://github.com/wzhang1998/houdini-robot-toolkit)**: a Houdini digital asset that drives a 6-axis arm along a drawn curve, validates the move against joint and TCP limits, and blocks export until it is safe.
- **[Robot Darkroom](https://www.wenyizhang.com/projects/robot-darkroom)**: an industrial arm prints photographs in ultraviolet light inside a glass room; show system rehearsed in an Isaac Sim twin and composed live in TouchDesigner.
- **[Cascade](https://www.wenyizhang.com/projects/cascade)**: 32 lifts and two robot arms keep printed cubes moving around a loop, commissioned in Isaac Sim before the rig existed.

## In development

- **[Somebody Else's Room](https://www.wenyizhang.com/lab/somebody-elses-room)**: the last night before moving out of a flat in New York, and a night that keeps starting over. A short game rendered live in the browser.

## Tools

Isaac Sim · OpenUSD · Houdini / VEX · TouchDesigner · WebGPU / WGSL · three.js · TypeScript · Python · fal · ComfyUI

[Website](https://www.wenyizhang.com/) · [LinkedIn](https://www.linkedin.com/in/wenyizhang-work/) · [Instagram](https://www.instagram.com/orietur42/)
