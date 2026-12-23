<a href="https://mac-os-aditya.vercel.app/"><img src="./assets/after-hours.svg" width="100%" alt="Aditya Raj • Systems, local AI and web development. Open my desktop portfolio."></a>

<p align="center">
  <a href="https://mac-os-aditya.vercel.app/"><strong>Portfolio ↗</strong></a>&nbsp; · &nbsp;<a href="https://www.linkedin.com/in/aditya-raj-a321921b6/">LinkedIn</a>&nbsp; · &nbsp;<a href="mailto:adityabu0907@gmail.com">Email</a>&nbsp; · &nbsp;<a href="https://www.instagram.com/aditya_id__/">Instagram</a>
</p>

I’m **Aditya**, a computer science student at **Bennett University** looking for software engineering roles, especially in systems programming. I like finding out what my laptop can do, from printing a character before an OS boots to running a language model locally.

## Selected projects

<a href="https://github.com/AdityaBU0907/MyOS"><img align="left" src="./assets/boot.svg" width="72" alt=""></a>
**[MyOS](https://github.com/AdityaBU0907/MyOS)** &nbsp; `x86 Assembly` `NASM` `QEMU`<br>
I wrote a [512-byte boot sector](https://github.com/AdityaBU0907/MyOS/blob/c101431b81a8fe0ff38f7b7e0651417175c31b41/src/bootloader/boot.asm) to see what runs before the kernel. It uses BIOS interrupts to print text and read the next sector from disk.

<a href="https://github.com/AdityaBU0907/KRIYA"><img align="left" src="./assets/voice.svg" width="72" alt=""></a>
**[KRIYA](https://github.com/AdityaBU0907/KRIYA)** &nbsp; `Python` `Next.js` `Ollama`<br>
Job seekers can describe their work history out loud. My [prototype](https://github.com/AdityaBU0907/KRIYA/blob/9aba3c1853cc3e6b3ce9bc9803185a613a7066e1/VoiceToJson.py#L7-L42) uses Whisper to transcribe the audio and Llama 3.2 to extract roles, employers and dates.

<a href="https://github.com/AdityaBU0907/mac-os"><img align="left" src="./assets/terminal.svg" width="72" alt=""></a>
**[macOS Portfolio](https://github.com/AdityaBU0907/mac-os)** &nbsp; `React` `Zustand` `GSAP`<br>
I built a desktop in the browser with draggable windows and a [simulated terminal](https://github.com/AdityaBU0907/mac-os/blob/82c653a658fd1369d2079a7a3876f1faad6d8d1a/src/components/Terminal.jsx#L26-L60). [Open it](https://mac-os-aditya.vercel.app/), click **Terminal** and type `neofetch` for a little Arch Linux surprise.

<a href="https://github.com/AdityaBU0907/Multilayer-IDS"><img align="left" src="./assets/network.svg" width="72" alt=""></a>
**[Multilayer IDS](https://github.com/AdityaBU0907/Multilayer-IDS)** &nbsp; `C++` `OMNeT++` `Python`<br>
My IoT simulation compares [cloud-only and distributed intrusion detection](https://github.com/AdityaBU0907/Multilayer-IDS/blob/2dcb1f4a6e2c7b53db5a2bdaf1d90d88d50d0758/simulations/omnetpp.ini#L68-L93). It tracks latency, false alarms and energy use.

---

**My setup** &nbsp; `Arch Linux` `Hyprland` `zsh` `Neovim`

<details>
<summary><strong>Why does my boot sector end in <code>55 AA</code>?</strong></summary>

These are the [last two lines of MyOS’s bootloader](https://github.com/AdityaBU0907/MyOS/blob/c101431b81a8fe0ff38f7b7e0651417175c31b41/src/bootloader/boot.asm#L49-L50).

```nasm
times 510 - ($ - $$) db 0
dw 0xAA55
```

The first line pads the code with zeros until it’s 510 bytes long. The second writes the two-byte signature a legacy BIOS looks for. Since x86 stores the low byte first, `0xAA55` lands on disk as `55 AA`.

</details>

---

## Explore the stack

![Arch Linux](https://img.shields.io/badge/Arch_Linux-1793D1?style=flat-square&logo=archlinux&logoColor=white) ![Neovim](https://img.shields.io/badge/Neovim-57A143?style=flat-square&logo=neovim&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)

**Systems:** [MyOS](https://github.com/AdityaBU0907/MyOS) — a 512-byte boot sector built from scratch.

**Local AI:** [KRIYA](https://github.com/AdityaBU0907/KRIYA) — turning spoken work history into structured data.

**Web:** [macOS Portfolio](https://mac-os-aditya.vercel.app/) — try the browser-based terminal.

Built with curiosity, one experiment at a time.
