<p align="center">
  <img src="./assets/profile-header-v2.svg" width="100%" alt="mat6rdxr293 - systems, graphics and backend" />
</p>

<p align="center">
  <a href="https://github.com/mat6rdxr293?tab=repositories"><img src="https://img.shields.io/badge/projects-6d28d9?style=for-the-badge&logo=github&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/building-MatrixOS-a21caf?style=for-the-badge" />
  <img src="https://img.shields.io/badge/location-Kazakhstan-7c3aed?style=for-the-badge" />
</p>

<p align="center">
  I mostly work below the UI layer: operating systems, graphics, backend infrastructure, cryptography, embedded hardware and small ML experiments.
</p>

---

## Hackathons & awards

<table>
<tr>
<td width="50%" valign="top">

### AIS Hackathon - 3rd place

**Aktobe, Kazakhstan - 17-19 April 2026**

Republican-level hackathon in Kazakhstan, with participants from across the country.

We built a medical AI voice assistant for DamuMed as a Chrome extension.

The assistant worked directly with the page DOM. It could find interface elements, navigate the page, click buttons, insert text and help a doctor automate repetitive actions through voice or natural-language commands.

`3rd place` `Republican level` `Kazakhstan` `Chrome Extension` `Voice AI` `DOM automation` `DamuMed`

</td>
<td width="50%" valign="top">

### InfoCheck Central Asia - Goethe-Institut

**Tashkent, Uzbekistan - 12-14 June 2026**

For the selection round, I submitted **MatrixEducation**, a school platform with role-based access, analytics, scheduling, BilimClass integration and AI features.

At the onsite hackathon I worked with **Team BeshTamga** on **Besh Tamga**, a 2D/2.5D media-literacy adventure game about misinformation, evidence and source verification.

`Unity 6.3 LTS` `URP` `C#` `2D / 2.5D` `media literacy` `International level`

<a href="https://github.com/mat6rdxr293/MatrixHackathon-goethe"><b>selection-round project</b></a>

</td>
</tr>
<tr>
<td colspan="2" width="100%" valign="top">

### Decentrathon 6.0 - Soup Kernel Challenge

**Kazakhstan - 30-31 October 2026**

**Team MatrixAI: 10th place in Kazakhstan, 1st place in Aktobe Region and the best GPU memory result in the country - 369 MiB peak, down from about 14,350 MiB in the baseline (roughly 39x less).**

The task was to make [Soup](https://github.com/MakazhanAlpamys/Soup), an open-source LLM fine-tuning tool, train faster and use less GPU memory with custom Triton kernels. The benchmark was a 4-bit LoRA fine-tune of Qwen2.5-1.5B on a single Tesla T4, with the training setup unchanged and model quality kept within 0.5% of the baseline loss.

`10th in Kazakhstan` `1st in Aktobe Region` `369 MiB peak GPU memory` `Triton` `PyTorch` `CUDA` `QLoRA`

<a href="https://github.com/MakazhanAlpamys/soup-kernel-challenge"><b>challenge description</b></a>

</td>
</tr>
</table>

<p align="center">
  <img src="https://img.shields.io/badge/AIS_Hackathon-Republican_level_3rd_place-d946ef?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Decentrathon_6.0-1st_in_Aktobe_Region_%7C_369_MiB_GPU_memory-a21caf?style=for-the-badge" />
  <img src="https://img.shields.io/badge/InfoCheck-Tashkent-7c3aed?style=for-the-badge" />
  <img src="https://img.shields.io/badge/BeshTamga-Unity_6.3-6366f1?style=for-the-badge&logo=unity&logoColor=white" />
</p>

---

## Current work

<table>
<tr>
<td width="50%" valign="top">

### `01` MatrixOS

An operating system I'm building from scratch. Current work is mostly graphics and hardware support, especially GPU bring-up on real hardware.

`C` `C++` `NVIDIA Ampere` `OpenGL` `Vulkan` `USB/HID`

**now:** graphics stack + real hardware  
**repo:** private while the low-level parts are still changing quickly

</td>
<td width="50%" valign="top">

### `02` MatrixMessenger

Messenger with my own E2EE implementation. The main focus is the protocol: key exchange, ratcheting and keeping the backend out of the plaintext path.

`Python` `FastAPI` `X25519` `Double Ratchet` `SQLAlchemy`

**now:** protocol/backend work  
**repo:** private

</td>
</tr>
<tr>
<td width="50%" valign="top">

### `03` Small LLMs

I train compact transformer models on consumer hardware to understand the full pipeline instead of only calling an API.

`PyTorch` `GQA` `RoPE` `QK-Norm` `BF16` `tokenizers`

**current scale:** ~135M parameters

</td>
<td width="50%" valign="top">

### `04` Embedded / hardware

ESP32 projects, control electronics, Bluetooth, sensors, PCB experiments and soldering. I like projects where software eventually has to interact with something physical.

`ESP32` `Bluetooth` `electronics` `prototyping`

</td>
</tr>
</table>

---

## Public projects

<table>
<tr>
<td width="50%" valign="top">

### [MatrixEducation](https://github.com/mat6rdxr293/MatrixHackathon-goethe)

My InfoCheck selection-round submission: a school platform with role-based accounts, analytics, scheduling, achievements, notifications, BilimClass integration and an AI fallback chain.

`React` `TypeScript` `Node.js` `Express`

<a href="https://github.com/mat6rdxr293/MatrixHackathon-goethe"><b>repository</b></a>

</td>
<td width="50%" valign="top">

### [Aqbobek Lyceum Portal](https://github.com/mat6rdxr293/AqbobekHachathonMatrixAI)

A school-platform prototype with dashboards, academic analytics, smart scheduling, AI features and kiosk mode.

`React` `TypeScript` `Node.js` `Express`

<a href="https://github.com/mat6rdxr293/AqbobekHachathonMatrixAI"><b>repository</b></a>

</td>
</tr>
<tr>
<td colspan="2" width="100%" valign="top">

### [hackathon-offline](https://github.com/mat6rdxr293/hackathon-offline)

One of my public hackathon builds.

<a href="https://github.com/mat6rdxr293/hackathon-offline"><b>repository</b></a>

</td>
</tr>
</table>

---

## Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=c,cpp,cs,python,ts,js,java,unity,react,nodejs,fastapi,postgres,redis,docker,linux,git,cmake,pytorch&perline=9" alt="stack" />
</p>

<table>
<tr>
<td width="25%" valign="top"><b>Systems</b><br/>C / C++<br/>Linux internals<br/>CMake<br/>OpenGL / Vulkan</td>
<td width="25%" valign="top"><b>Backend</b><br/>Python / FastAPI<br/>Node.js<br/>PostgreSQL<br/>Redis / Docker</td>
<td width="25%" valign="top"><b>Game / frontend</b><br/>C# / Unity<br/>TypeScript<br/>React / Vite</td>
<td width="25%" valign="top"><b>Hardware / ML</b><br/>ESP32<br/>electronics<br/>PyTorch<br/>transformers</td>
</tr>
</table>

---

## More milestones

<table>
<tr>
<td align="center" width="50%">

### ~135M
**parameters**  
current LLM experiments

</td>
<td align="center" width="50%">

### self-hosted
**Linux infrastructure**  
servers / networking / services

</td>
</tr>
</table>

Other things I spend time on: networking, cryptography, GPU internals and electronics.

---

## GitHub

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=mat6rdxr293&show_icons=true&hide_border=true&bg_color=0d1117&title_color=c084fc&icon_color=a855f7&text_color=c9d1d9&ring_color=d946ef" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mat6rdxr293&layout=compact&hide_border=true&bg_color=0d1117&title_color=c084fc&text_color=c9d1d9&langs_count=8" alt="Top languages" />
</p>

<p align="center">
  <img width="98%" src="https://github-readme-activity-graph.vercel.app/graph?username=mat6rdxr293&bg_color=0d1117&color=c084fc&line=a855f7&point=f0abfc&area=true&hide_border=true" alt="Contribution graph" />
</p>

<p align="center">
  <sub>Most of my current low-level work stays private while it is still changing quickly.</sub>
</p>
