<!-- SECOURSES:START -->
<div align="center">

# Stable Cascade Simple Gradio App: The First SECourses Version

**The compact February 2024 version of the SECourses Stable Cascade app: one Python file for text to image up to 4096 pixels, with FP16, CPU offload and batch options.**

<a href="https://www.patreon.com/posts/98410661"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="Stable Cascade 1-Click Installer &amp; Gradio App With 275 Styles"></a>
<a href="https://furkangozukara.com/apps/stable-cascade-1-click-installer-gradio-app-with-275-styles/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=q0cYhalUUsc"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **Made for SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[Stable Cascade 1-Click Installer & Gradio App With 275 Styles](https://www.patreon.com/posts/98410661)**
>
> Not a member, or want to use it in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Built on: [Stability-AI/StableCascade](https://github.com/Stability-AI/StableCascade)

This repository holds the first SECourses app for Stable Cascade, published a few days after Stability AI released the model. The whole program is one short `app.py` on top of the standard diffusers pipelines, so it is easy to read and change.

Development continued in [NewSD](https://github.com/FurkanGozukara/NewSD). That version has 275 styles, 4-bit and 8-bit loading, multi-line prompts and metadata, and it is the one that the Patreon installers download today.

## What you get

- Batch size up to 20 and up to 200 images from one prompt.
- Separate steps and guidance for the prior and the decoder.
- Every image is saved in `outputs` with the date and time as its name.
- xFormers attention is switched on for both stages.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=q0cYhalUUsc"><img src="https://img.youtube.com/vi/q0cYhalUUsc/maxresdefault.jpg" width="100%" alt="Stable Cascade Runs on a 5 GB GPU: Stability AI&#x27;s 2024 Image Model on Your Own Windows PC"></a><br><a href="https://www.youtube.com/watch?v=q0cYhalUUsc"><b>Stable Cascade Runs on a 5 GB GPU: Stability AI&#x27;s 2024 Image Model on Your Own Windows PC</b></a><br><a href="https://furkangozukara.com/videos/stable-cascade-runs-on-a-5-gb-gpu-stability-ai-s-2024-image-model-on/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=PKDeMdEObNo"><img src="https://img.youtube.com/vi/PKDeMdEObNo/maxresdefault.jpg" width="100%" alt="No GPU? Run Stable Cascade (2024) in the Cloud: Free Kaggle Account, RunPod or Massed Compute"></a><br><a href="https://www.youtube.com/watch?v=PKDeMdEObNo"><b>No GPU? Run Stable Cascade (2024) in the Cloud: Free Kaggle Account, RunPod or Massed Compute</b></a><br><a href="https://furkangozukara.com/videos/no-gpu-run-stable-cascade-2024-in-the-cloud-free-kaggle-account/">Chapters, notes and transcript</a></td>
</tr>
</table>

## Start options

- `python app.py` loads both models in BF16 for RTX 3000 series and newer GPUs.
- `--fp16` uses FP16 for older GPUs.
- `--lowvram` keeps idle models in system memory.
- `--torch_compile` compiles the models with Torch.
- `--share` opens a public Gradio link.

Install Torch and xFormers for your GPU first, then the packages in `requirements.txt` (diffusers, accelerate, safetensors and transformers) and Gradio.

The page layout comes from a Hugging Face Space ([configuration reference](https://huggingface.co/docs/hub/spaces-config-reference)).

## 📖 Guides on furkangozukara.com

- [Stable Cascade 1-Click Installer & Gradio App With 275 Styles](https://furkangozukara.com/apps/stable-cascade-1-click-installer-gradio-app-with-275-styles/): Stable Cascade, the model Stability AI released in February 2024, in an advanced Gradio app with 275 styles, multi-line prompts and FP8 mode for 5 GB VRAM.
- [Best Local AI Image Model 2026: 6 Tested on Text, Edits and VRAM](https://furkangozukara.com/guides/best-local-ai-image-model/): Six open image models on 11 poster and photo-edit jobs: seconds, peaks, text errors, side-by-side outputs, a pick per GPU from 8 to 32 GB, free ComfyUI steps.
- [AI Image Generation and Editing Apps](https://furkangozukara.com/topics/ai-image/): Text-to-image and image editing apps and guides: Qwen Image, FLUX, HiDream, SANA, Forge, Automatic1111, InstantID, IC-Light, background removal and more.

## 🧩 Related SECourses apps and posts

- **[Stable Cascade Full Tutorial: 1-Click Gradio App for Windows & Cloud](https://www.patreon.com/posts/104475733)**: Stable Cascade, Stability AI's predecessor of SD3, in two video tutorials: 1-click install of our Gradio app on Windows, Massed Compute, RunPod and Kaggle. ([guide](https://furkangozukara.com/apps/stable-cascade-full-tutorial-1-click-gradio-app-for-windows-cloud/))
- **[SwarmUI Auto Installer & Ultimate Image and Video Model Downloader](https://www.patreon.com/posts/114517862)**: SwarmUI auto installer with extensions plus a unified AI models downloader for SwarmUI, ComfyUI, Automatic1111 and Forge, with 105 ready SwarmUI presets. ([guide](https://furkangozukara.com/apps/swarmui-auto-installer-ultimate-image-and-video-model-downloader/))

## ❓ Questions and answers

**Should I use NewSD or NewSD_Main?**

Use NewSD. This repository is the earlier and simpler code and has no low precision loading.

**Where is the installer for the Stable Cascade app?**

The [Stable Cascade post on Patreon](https://www.patreon.com/posts/98410661) has the installers for the current version on Windows, RunPod, Massed Compute and Kaggle.

**Which image sizes work with Stable Cascade?**

The size sliders move in steps of 128 pixels. 1920x1152 and 1536x1536 work, while 1920x1080 fails.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

<!-- SECOURSES:END -->
