# ComfyUI Model Catalog

567 entries from [ComfyUI-Manager model-list.json](https://github.com/Comfy-Org/ComfyUI-Manager/blob/main/model-list.json), grouped by model type.

**Base Model:** The exact upstream model is listed when identified. A family reference is not proof of the exact training or parent model. Unknown base models are marked as not specified.

**Model Path:** The registry's original path is preserved. `default` means the manager or relevant custom node determines the destination. **Model Card** may link to a project or repository instead of a formal model card. Filenames are the registry's local filenames; linked files may use a different upstream filename. Sizes and links are taken from the supplied registry or identified family references; URLs have not been live-verified.

## Contents

- [Checkpoint](#checkpoint) (55)
- [Diffusion Model](#diffusion-model) (90)
- [Clip](#clip) (31)
- [CLIP Vision](#clip-vision) (8)
- [VAE](#vae) (17)
- [LoRA](#lora) (88)
- [ControlNet](#controlnet) (73)
- [Embedding](#embedding) (4)
- [Upscale](#upscale) (19)
- [AnimateDiff](#animatediff) (13)
- [AnimateDiff PIA](#animatediff-pia) (1)
- [BLIP\_MODEL](#blip_model) (1)
- [CodeFormer](#codeformer) (1)
- [CustomNet](#customnet) (2)
- [deepbump](#deepbump) (1)
- [Depth Anything](#depth-anything) (6)
- [depth-pro](#depth-pro) (1)
- [efficient\_sam](#efficient_sam) (2)
- [Face Restore](#face-restore) (3)
- [facexlib](#facexlib) (4)
- [FramePackI2V](#framepacki2v) (1)
- [GFPGAN](#gfpgan) (1)
- [GLIGEN](#gligen) (1)
- [GroundingDINO](#groundingdino) (2)
- [IC-Light](#ic-light) (3)
- [InsightFace](#insightface) (11)
- [InstanceDiffusion](#instancediffusion) (3)
- [InstantID](#instantid) (2)
- [IP-Adapter](#ip-adapter) (25)
- [Janus-Pro](#janus-pro) (2)
- [LLM](#llm) (3)
- [Model Patch](#model-patch) (1)
- [MoGe](#moge) (1)
- [Motion LoRA](#motion-lora) (8)
- [PhotoMaker](#photomaker) (2)
- [PuLID](#pulid) (2)
- [RAM](#ram) (3)
- [RGT](#rgt) (6)
- [SAM](#sam) (7)
- [SAM2](#sam2) (4)
- [SAM2.1](#sam21) (4)
- [SAM3.1](#sam31) (1)
- [seecoder](#seecoder) (3)
- [T2I-Adapter](#t2i-adapter) (18)
- [T2I-Style](#t2i-style) (1)
- [TAESD](#taesd) (8)
- [Ultralytics](#ultralytics) (18)
- [unclip](#unclip) (2)
- [zero123](#zero123) (4)

## Checkpoint

**Model Name:** [AbyssOrangeMix2 (hard)](<https://huggingface.co/WarriorMama777/OrangeMixs/tree/main/Models/AbyssOrangeMix2>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [OrangeMixs](<https://huggingface.co/WarriorMama777/OrangeMixs>)  
**Model Type:** Checkpoint  
**Model Base:** SD1.5  
**Model Path:** checkpoints/SD1.5  
**Model File Name:** [AbyssOrangeMix2\_hard.safetensors](<https://huggingface.co/WarriorMama777/OrangeMixs/tree/main/Models/AbyssOrangeMix2>)  
**Model Size:** 5.57GB

---

**Model Name:** [AbyssOrangeMix3 A1](<https://huggingface.co/WarriorMama777/OrangeMixs/tree/main/Models/AbyssOrangeMix3>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [OrangeMixs](<https://huggingface.co/WarriorMama777/OrangeMixs>)  
**Model Type:** Checkpoint  
**Model Base:** SD1.5  
**Model Path:** checkpoints/SD1.5  
**Model File Name:** [AOM3A1\_orangemixs.safetensors](<https://huggingface.co/WarriorMama777/OrangeMixs/tree/main/Models/AbyssOrangeMix3>)  
**Model Size:** 2.13GB

---

**Model Name:** [AbyssOrangeMix3 A3](<https://huggingface.co/WarriorMama777/OrangeMixs/tree/main/Models/AbyssOrangeMix3>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [OrangeMixs](<https://huggingface.co/WarriorMama777/OrangeMixs>)  
**Model Type:** Checkpoint  
**Model Base:** SD1.5  
**Model Path:** checkpoints/SD1.5  
**Model File Name:** [AOM3A3\_orangemixs.safetensors](<https://huggingface.co/WarriorMama777/OrangeMixs/tree/main/Models/AbyssOrangeMix3>)  
**Model Size:** 2.13GB

---

**Model Name:** [Comfy Org/FLUX.1 \[dev\] Checkpoint model (fp8)](<https://huggingface.co/Comfy-Org/flux1-dev/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [flux1-dev](<https://huggingface.co/Comfy-Org/flux1-dev/tree/main>)  
**Model Type:** Checkpoint  
**Model Base:** FLUX.1  
**Model Path:** checkpoints/FLUX1  
**Model File Name:** [flux1-dev-fp8.safetensors](<https://huggingface.co/Comfy-Org/flux1-dev/tree/main>)  
**Model Size:** 17.2GB

---

**Model Name:** [Comfy Org/FLUX.1 \[schnell\] Checkpoint model (fp8)](<https://huggingface.co/Comfy-Org/flux1-schnell/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [flux1-dev](<https://huggingface.co/Comfy-Org/flux1-dev/tree/main>)  
**Model Type:** Checkpoint  
**Model Base:** FLUX.1  
**Model Path:** checkpoints/FLUX1  
**Model File Name:** [flux1-schnell-fp8.safetensors](<https://huggingface.co/Comfy-Org/flux1-schnell/tree/main>)  
**Model Size:** 17.2GB

---

**Model Name:** [Depth-FM-v1 fp16 safetensors](<https://huggingface.co/Kijai/depth-fm-pruned/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [depth-fm-pruned](<https://huggingface.co/Kijai/depth-fm-pruned>)  
**Model Type:** Checkpoint  
**Model Base:** Depth-FM  
**Model Path:** checkpoints/depthfm  
**Model File Name:** [depthfm-v1\_fp16.safetensors](<https://huggingface.co/Kijai/depth-fm-pruned/tree/main>)  
**Model Size:** 1.73GB

---

**Model Name:** [Depth-FM-v1 fp32 safetensors](<https://huggingface.co/Kijai/depth-fm-pruned/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [depth-fm-pruned](<https://huggingface.co/Kijai/depth-fm-pruned>)  
**Model Type:** Checkpoint  
**Model Base:** Depth-FM  
**Model Path:** checkpoints/depthfm  
**Model File Name:** [depthfm-v1\_fp32.safetensors](<https://huggingface.co/Kijai/depth-fm-pruned/tree/main>)  
**Model Size:** 3.46GB

---

**Model Name:** [DynamiCrafter 1024 bf16 safetensors](<https://huggingface.co/Kijai/DynamiCrafter_pruned/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [DynamiCrafter\_pruned](<https://huggingface.co/Kijai/DynamiCrafter_pruned/>)  
**Model Type:** Checkpoint  
**Model Base:** DynamiCrafter  
**Model Path:** checkpoints/dynamicrafter  
**Model File Name:** [dynamicrafter\_1024\_v1\_bf16.safetensors](<https://huggingface.co/Kijai/DynamiCrafter_pruned/tree/main>)  
**Model Size:** 5.22GB

---

**Model Name:** [DynamiCrafter 512 interpolation bf16 safetensors](<https://huggingface.co/Kijai/DynamiCrafter_pruned/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [DynamiCrafter\_pruned](<https://huggingface.co/Kijai/DynamiCrafter_pruned/>)  
**Model Type:** Checkpoint  
**Model Base:** DynamiCrafter  
**Model Path:** checkpoints/dynamicrafter  
**Model File Name:** [dynamicrafter\_512\_interp\_v1\_bf16.safetensors](<https://huggingface.co/Kijai/DynamiCrafter_pruned/tree/main>)  
**Model Size:** 5.22GB

---

**Model Name:** [hunyuan\_dit\_1.0.safetensors](<https://huggingface.co/comfyanonymous/hunyuan_dit_comfyui/tree/main>)  
**Base Model:** [HunyuanDiT](<https://github.com/Tencent-Hunyuan/HunyuanDiT>) (family reference; exact base not listed)  
**Model Card:** [hunyuan\_dit\_comfyui](<https://huggingface.co/comfyanonymous/hunyuan_dit_comfyui>)  
**Model Type:** Checkpoint  
**Model Base:** Hunyuan-DiT  
**Model Path:** checkpoints/hunyuan\_dit\_comfyui  
**Model File Name:** [hunyuan\_dit\_1.0.safetensors](<https://huggingface.co/comfyanonymous/hunyuan_dit_comfyui/tree/main>)  
**Model Size:** 8.24GB

---

**Model Name:** [hunyuan\_dit\_1.1.safetensors](<https://huggingface.co/comfyanonymous/hunyuan_dit_comfyui/tree/main>)  
**Base Model:** [HunyuanDiT](<https://github.com/Tencent-Hunyuan/HunyuanDiT>) (family reference; exact base not listed)  
**Model Card:** [hunyuan\_dit\_comfyui](<https://huggingface.co/comfyanonymous/hunyuan_dit_comfyui>)  
**Model Type:** Checkpoint  
**Model Base:** Hunyuan-DiT  
**Model Path:** checkpoints/hunyuan\_dit\_comfyui  
**Model File Name:** [hunyuan\_dit\_1.1.safetensors](<https://huggingface.co/comfyanonymous/hunyuan_dit_comfyui/tree/main>)  
**Model Size:** 8.24GB

---

**Model Name:** [hunyuan\_dit\_1.2.safetensors](<https://huggingface.co/comfyanonymous/hunyuan_dit_comfyui/tree/main>)  
**Base Model:** [HunyuanDiT](<https://github.com/Tencent-Hunyuan/HunyuanDiT>) (family reference; exact base not listed)  
**Model Card:** [hunyuan\_dit\_comfyui](<https://huggingface.co/comfyanonymous/hunyuan_dit_comfyui>)  
**Model Type:** Checkpoint  
**Model Base:** Hunyuan-DiT  
**Model Path:** checkpoints/hunyuan\_dit\_comfyui  
**Model File Name:** [hunyuan\_dit\_1.2.safetensors](<https://huggingface.co/comfyanonymous/hunyuan_dit_comfyui/tree/main>)  
**Model Size:** 8.24GB

---

**Model Name:** [Kijai/SUPIR-v0F\_fp16.safetensors (pruned)](<https://huggingface.co/Kijai/SUPIR_pruned/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [SUPIR\_pruned](<https://huggingface.co/Kijai/SUPIR_pruned/tree/main>)  
**Model Type:** Checkpoint  
**Model Base:** SUPIR  
**Model Path:** checkpoints/SUPIR  
**Model File Name:** [SUPIR-v0F\_fp16.safetensors](<https://huggingface.co/Kijai/SUPIR_pruned/tree/main>)  
**Model Size:** 2.66GB

---

**Model Name:** [Kijai/SUPIR-v0Q\_fp16.safetensors (pruned)](<https://huggingface.co/Kijai/SUPIR_pruned/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [SUPIR\_pruned](<https://huggingface.co/Kijai/SUPIR_pruned/tree/main>)  
**Model Type:** Checkpoint  
**Model Base:** SUPIR  
**Model Path:** checkpoints/SUPIR  
**Model File Name:** [SUPIR-v0Q\_fp16.safetensors](<https://huggingface.co/Kijai/SUPIR_pruned/tree/main>)  
**Model Size:** 2.66GB

---

**Model Name:** [Kijai/ToonCrafter model checkpoint (interpolation fp16)](<https://huggingface.co/Kijai/DynamiCrafter_pruned/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [DynamiCrafter\_pruned](<https://huggingface.co/Kijai/DynamiCrafter_pruned>)  
**Model Type:** Checkpoint  
**Model Base:** ToonCrafter  
**Model Path:** checkpoints/ToonCrafter  
**Model File Name:** [tooncrafter\_512\_interp-fp16.safetensors](<https://huggingface.co/Kijai/DynamiCrafter_pruned/tree/main>)  
**Model Size:** 5.25GB

---

**Model Name:** [LTX-2 19B Dev](<https://huggingface.co/Lightricks/LTX-2/tree/main>)  
**Base Model:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>) (family reference; exact base not listed)  
**Model Card:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-2  
**Model Path:** checkpoints/LTX-2  
**Model File Name:** [ltx-2-19b-dev.safetensors](<https://huggingface.co/Lightricks/LTX-2/tree/main>)  
**Model Size:** 43.3GB

---

**Model Name:** [LTX-2 19B Dev FP8](<https://huggingface.co/Lightricks/LTX-2/tree/main>)  
**Base Model:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>) (family reference; exact base not listed)  
**Model Card:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-2  
**Model Path:** checkpoints/LTX-2  
**Model File Name:** [ltx-2-19b-dev-fp8.safetensors](<https://huggingface.co/Lightricks/LTX-2/tree/main>)  
**Model Size:** 27.1GB

---

**Model Name:** [LTX-2 19B Distilled](<https://huggingface.co/Lightricks/LTX-2/tree/main>)  
**Base Model:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>) (family reference; exact base not listed)  
**Model Card:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-2  
**Model Path:** checkpoints/LTX-2  
**Model File Name:** [ltx-2-19b-distilled.safetensors](<https://huggingface.co/Lightricks/LTX-2/tree/main>)  
**Model Size:** 43.3GB

---

**Model Name:** [LTX-2 19B Distilled FP8](<https://huggingface.co/Lightricks/LTX-2/tree/main>)  
**Base Model:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>) (family reference; exact base not listed)  
**Model Card:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-2  
**Model Path:** checkpoints/LTX-2  
**Model File Name:** [ltx-2-19b-distilled-fp8.safetensors](<https://huggingface.co/Lightricks/LTX-2/tree/main>)  
**Model Size:** 27.1GB

---

**Model Name:** [LTX-2.3 22B Dev](<https://huggingface.co/Lightricks/LTX-2.3/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3](<https://huggingface.co/Lightricks/LTX-2.3>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-2.3  
**Model Path:** checkpoints/LTX-2.3  
**Model File Name:** [ltx-2.3-22b-dev.safetensors](<https://huggingface.co/Lightricks/LTX-2.3/tree/main>)  
**Model Size:** 42.98GB

---

**Model Name:** [LTX-2.3 22B Dev FP8](<https://huggingface.co/Lightricks/LTX-2.3-fp8/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3-fp8](<https://huggingface.co/Lightricks/LTX-2.3-fp8>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-2.3  
**Model Path:** checkpoints/LTX-2.3  
**Model File Name:** [ltx-2.3-22b-dev-fp8.safetensors](<https://huggingface.co/Lightricks/LTX-2.3-fp8/tree/main>)  
**Model Size:** 27.14GB

---

**Model Name:** [LTX-2.3 22B Dev NVFP4](<https://huggingface.co/Lightricks/LTX-2.3-nvfp4/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3-nvfp4](<https://huggingface.co/Lightricks/LTX-2.3-nvfp4>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-2.3  
**Model Path:** checkpoints/LTX-2.3  
**Model File Name:** [ltx-2.3-22b-dev-nvfp4.safetensors](<https://huggingface.co/Lightricks/LTX-2.3-nvfp4/tree/main>)  
**Model Size:** 20.21GB

---

**Model Name:** [LTX-2.3 22B Distilled 1.1](<https://huggingface.co/Lightricks/LTX-2.3/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3](<https://huggingface.co/Lightricks/LTX-2.3>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-2.3  
**Model Path:** checkpoints/LTX-2.3  
**Model File Name:** [ltx-2.3-22b-distilled-1.1.safetensors](<https://huggingface.co/Lightricks/LTX-2.3/tree/main>)  
**Model Size:** 42.98GB

---

**Model Name:** [LTX-2.3 22B Distilled FP8](<https://huggingface.co/Lightricks/LTX-2.3-fp8/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3-fp8](<https://huggingface.co/Lightricks/LTX-2.3-fp8>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-2.3  
**Model Path:** checkpoints/LTX-2.3  
**Model File Name:** [ltx-2.3-22b-distilled-fp8.safetensors](<https://huggingface.co/Lightricks/LTX-2.3-fp8/tree/main>)  
**Model Size:** 27.50GB

---

**Model Name:** [LTX-Video 13B Distilled FP8 v0.9.7](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Base Model:** [LTX-Video](<https://github.com/Lightricks/LTX-Video>) (family reference; exact base not listed)  
**Model Card:** [LTX-Video](<https://huggingface.co/Lightricks/LTX-Video>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-Video  
**Model Path:** checkpoints/LTXV  
**Model File Name:** [ltxv-13b-0.9.7-distilled-fp8.safetensors](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Model Size:** 15.7GB

---

**Model Name:** [LTX-Video 13B Distilled FP8 v0.9.8](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Base Model:** [LTX-Video](<https://github.com/Lightricks/LTX-Video>) (family reference; exact base not listed)  
**Model Card:** [LTX-Video](<https://huggingface.co/Lightricks/LTX-Video>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-Video  
**Model Path:** checkpoints/LTXV  
**Model File Name:** [ltxv-13b-0.9.8-distilled-fp8.safetensors](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Model Size:** 15.7GB

---

**Model Name:** [LTX-Video 13B Distilled v0.9.7](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Base Model:** [LTX-Video](<https://github.com/Lightricks/LTX-Video>) (family reference; exact base not listed)  
**Model Card:** [LTX-Video](<https://huggingface.co/Lightricks/LTX-Video>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-Video  
**Model Path:** checkpoints/LTXV  
**Model File Name:** [ltxv-13b-0.9.7-distilled.safetensors](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Model Size:** 28.6GB

---

**Model Name:** [LTX-Video 13B Distilled v0.9.8](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Base Model:** [LTX-Video](<https://github.com/Lightricks/LTX-Video>) (family reference; exact base not listed)  
**Model Card:** [LTX-Video](<https://huggingface.co/Lightricks/LTX-Video>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-Video  
**Model Path:** checkpoints/LTXV  
**Model File Name:** [ltxv-13b-0.9.8-distilled.safetensors](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Model Size:** 28.6GB

---

**Model Name:** [LTX-Video 13B FP8 v0.9.7](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Base Model:** [LTX-Video](<https://github.com/Lightricks/LTX-Video>) (family reference; exact base not listed)  
**Model Card:** [LTX-Video](<https://huggingface.co/Lightricks/LTX-Video>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-Video  
**Model Path:** checkpoints/LTXV  
**Model File Name:** [ltxv-13b-0.9.7-dev-fp8.safetensors](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Model Size:** 15.7GB

---

**Model Name:** [LTX-Video 13B v0.9.7](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Base Model:** [LTX-Video](<https://github.com/Lightricks/LTX-Video>) (family reference; exact base not listed)  
**Model Card:** [LTX-Video](<https://huggingface.co/Lightricks/LTX-Video>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-Video  
**Model Path:** checkpoints/LTXV  
**Model File Name:** [ltxv-13b-0.9.7-dev.safetensors](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Model Size:** 28.6GB

---

**Model Name:** [LTX-Video 2B Distilled FP8 v0.9.8](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Base Model:** [LTX-Video](<https://github.com/Lightricks/LTX-Video>) (family reference; exact base not listed)  
**Model Card:** [LTX-Video](<https://huggingface.co/Lightricks/LTX-Video>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-Video  
**Model Path:** checkpoints/LTXV  
**Model File Name:** [ltxv-2b-0.9.8-distilled-fp8.safetensors](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Model Size:** 4.46GB

---

**Model Name:** [LTX-Video 2B Distilled v0.9.8](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Base Model:** [LTX-Video](<https://github.com/Lightricks/LTX-Video>) (family reference; exact base not listed)  
**Model Card:** [LTX-Video](<https://huggingface.co/Lightricks/LTX-Video>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-Video  
**Model Path:** checkpoints/LTXV  
**Model File Name:** [ltxv-2b-0.9.8-distilled.safetensors](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Model Size:** 6.34GB

---

**Model Name:** [LTX-Video 2B v0.9 Checkpoint](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Base Model:** [LTX-Video](<https://github.com/Lightricks/LTX-Video>) (family reference; exact base not listed)  
**Model Card:** [LTX-Video](<https://huggingface.co/Lightricks/LTX-Video>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-Video  
**Model Path:** checkpoints/LTXV  
**Model File Name:** [ltx-video-2b-v0.9.safetensors](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Model Size:** 9.37GB

---

**Model Name:** [LTX-Video 2B v0.9.1 Checkpoint](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Base Model:** [LTX-Video](<https://github.com/Lightricks/LTX-Video>) (family reference; exact base not listed)  
**Model Card:** [LTX-Video](<https://huggingface.co/Lightricks/LTX-Video>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-Video  
**Model Path:** checkpoints/LTXV  
**Model File Name:** [ltx-video-2b-v0.9.1.safetensors](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Model Size:** 5.72GB

---

**Model Name:** [LTX-Video 2B v0.9.5 Checkpoint](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Base Model:** [LTX-Video](<https://github.com/Lightricks/LTX-Video>) (family reference; exact base not listed)  
**Model Card:** [LTX-Video](<https://huggingface.co/Lightricks/LTX-Video>)  
**Model Type:** Checkpoint  
**Model Base:** LTX-Video  
**Model Path:** checkpoints/LTXV  
**Model File Name:** [ltx-video-2b-v0.9.5.safetensors](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Model Size:** 6.34GB

---

**Model Name:** [PixArt-Sigma-XL-2-1024-MS.pth (checkpoint)](<https://huggingface.co/PixArt-alpha/PixArt-Sigma/tree/main>)  
**Base Model:** [PixArt-sigma](<https://github.com/PixArt-alpha/PixArt-sigma>) (family reference; exact base not listed)  
**Model Card:** [PixArt-Sigma](<https://huggingface.co/PixArt-alpha/PixArt-Sigma/tree/main>)  
**Model Type:** Checkpoint  
**Model Base:** pixart-sigma  
**Model Path:** checkpoints/PixArt-Sigma  
**Model File Name:** [PixArt-Sigma-XL-2-1024-MS.pth](<https://huggingface.co/PixArt-alpha/PixArt-Sigma/tree/main>)  
**Model Size:** 2.47GB

---

**Model Name:** [sd\_xl\_base\_1.0.safetensors](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [stable-diffusion-xl-base-1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>)  
**Model Type:** Checkpoint  
**Model Base:** SDXL  
**Model Path:** checkpoints/SDXL  
**Model File Name:** [sd\_xl\_base\_1.0.safetensors](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/tree/main>)  
**Model Size:** 6.94GB

---

**Model Name:** [sd\_xl\_base\_1.0\_0.9vae.safetensors](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [stable-diffusion-xl-base-1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>)  
**Model Type:** Checkpoint  
**Model Base:** SDXL  
**Model Path:** checkpoints/SDXL  
**Model File Name:** [sd\_xl\_base\_1.0\_0.9vae.safetensors](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/tree/main>)  
**Model Size:** 6.94GB

---

**Model Name:** [sd\_xl\_refiner\_1.0\_0.9vae.safetensors](<https://huggingface.co/stabilityai/stable-diffusion-xl-refiner-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [stable-diffusion-xl-refiner-1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-refiner-1.0>)  
**Model Type:** Checkpoint  
**Model Base:** SDXL  
**Model Path:** checkpoints/SDXL  
**Model File Name:** [sd\_xl\_refiner\_1.0\_0.9vae.safetensors](<https://huggingface.co/stabilityai/stable-diffusion-xl-refiner-1.0/tree/main>)  
**Model Size:** 6.08GB

---

**Model Name:** [SDXL-Turbo 1.0](<https://huggingface.co/stabilityai/sdxl-turbo/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [sdxl-turbo](<https://huggingface.co/stabilityai/sdxl-turbo>)  
**Model Type:** Checkpoint  
**Model Base:** SDXL  
**Model Path:** checkpoints/SDXL-TURBO  
**Model File Name:** [sd\_xl\_turbo\_1.0.safetensors](<https://huggingface.co/stabilityai/sdxl-turbo/tree/main>)  
**Model Size:** 13.9GB

---

**Model Name:** [SDXL-Turbo 1.0 (fp16)](<https://huggingface.co/stabilityai/sdxl-turbo/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [sdxl-turbo](<https://huggingface.co/stabilityai/sdxl-turbo>)  
**Model Type:** Checkpoint  
**Model Base:** SDXL  
**Model Path:** checkpoints/SDXL-TURBO  
**Model File Name:** [sd\_xl\_turbo\_1.0\_fp16.safetensors](<https://huggingface.co/stabilityai/sdxl-turbo/tree/main>)  
**Model Size:** 6.94GB

---

**Model Name:** [Segmind-Vega](<https://huggingface.co/segmind/Segmind-Vega/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [Segmind-Vega](<https://huggingface.co/segmind/Segmind-Vega>)  
**Model Type:** Checkpoint  
**Model Base:** segmind-vega  
**Model Path:** checkpoints/segmind-vega  
**Model File Name:** [segmind-vega.safetensors](<https://huggingface.co/segmind/Segmind-Vega/tree/main>)  
**Model Size:** 3.29GB

---

**Model Name:** [stabilityai/comfyui\_checkpoints/stable\_cascade\_stage\_b.safetensors](<https://huggingface.co/stabilityai/stable-cascade/tree/main/comfyui_checkpoints>)  
**Base Model:** [Stable Cascade](<https://huggingface.co/stabilityai/stable-cascade>) (family reference; exact base not listed)  
**Model Card:** [stable-cascade](<https://huggingface.co/stabilityai/stable-cascade>)  
**Model Type:** Checkpoint  
**Model Base:** Stable Cascade  
**Model Path:** checkpoints/Stable-Cascade  
**Model File Name:** [stable\_cascade\_stage\_b.safetensors](<https://huggingface.co/stabilityai/stable-cascade/tree/main/comfyui_checkpoints>)  
**Model Size:** 4.55GB

---

**Model Name:** [stabilityai/comfyui\_checkpoints/stable\_cascade\_stage\_c.safetensors](<https://huggingface.co/stabilityai/stable-cascade/tree/main/comfyui_checkpoints>)  
**Base Model:** [Stable Cascade](<https://huggingface.co/stabilityai/stable-cascade>) (family reference; exact base not listed)  
**Model Card:** [stable-cascade](<https://huggingface.co/stabilityai/stable-cascade>)  
**Model Type:** Checkpoint  
**Model Base:** Stable Cascade  
**Model Path:** checkpoints/Stable-Cascade  
**Model File Name:** [stable\_cascade\_stage\_c.safetensors](<https://huggingface.co/stabilityai/stable-cascade/tree/main/comfyui_checkpoints>)  
**Model Size:** 9.22GB

---

**Model Name:** [stabilityai/stable-diffusion-x4-upscaler](<https://huggingface.co/stabilityai/stable-diffusion-x4-upscaler/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [stable-diffusion-x4-upscaler](<https://huggingface.co/stabilityai/stable-diffusion-x4-upscaler>)  
**Model Type:** Checkpoint  
**Model Base:** upscale  
**Model Path:** checkpoints/upscale  
**Model File Name:** [x4-upscaler-ema.safetensors](<https://huggingface.co/stabilityai/stable-diffusion-x4-upscaler/tree/main>)  
**Model Size:** 3.53GB

---

**Model Name:** [Stable Video Diffusion Image-to-Video](<https://huggingface.co/stabilityai/stable-video-diffusion-img2vid/tree/main>)  
**Base Model:** [Stable Video Diffusion](<https://huggingface.co/stabilityai/stable-video-diffusion-img2vid>) (family reference; exact base not listed)  
**Model Card:** [stable-video-diffusion-img2vid](<https://huggingface.co/stabilityai/stable-video-diffusion-img2vid>)  
**Model Type:** Checkpoint  
**Model Base:** SVD  
**Model Path:** checkpoints/SVD  
**Model File Name:** [svd.safetensors](<https://huggingface.co/stabilityai/stable-video-diffusion-img2vid/tree/main>)  
**Model Size:** 9.56GB

---

**Model Name:** [Stable Video Diffusion Image-to-Video (XT)](<https://huggingface.co/stabilityai/stable-video-diffusion-img2vid-xt/tree/main>)  
**Base Model:** [Stable Video Diffusion](<https://huggingface.co/stabilityai/stable-video-diffusion-img2vid>) (family reference; exact base not listed)  
**Model Card:** [stable-video-diffusion-img2vid-xt](<https://huggingface.co/stabilityai/stable-video-diffusion-img2vid-xt>)  
**Model Type:** Checkpoint  
**Model Base:** SVD  
**Model Path:** checkpoints/SVD  
**Model File Name:** [svd\_xt.safetensors](<https://huggingface.co/stabilityai/stable-video-diffusion-img2vid-xt/tree/main>)  
**Model Size:** 9.56GB

---

**Model Name:** [stable-diffusion-xl-refiner-1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-refiner-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [stable-diffusion-xl-refiner-1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-refiner-1.0>)  
**Model Type:** Checkpoint  
**Model Base:** SDXL  
**Model Path:** checkpoints/SDXL  
**Model File Name:** [sd\_xl\_refiner\_1.0.safetensors](<https://huggingface.co/stabilityai/stable-diffusion-xl-refiner-1.0/tree/main>)  
**Model Size:** 6.08GB

---

**Model Name:** [SUPIR-v0F.ckpt](<https://huggingface.co/camenduru/SUPIR/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [SUPIR](<https://huggingface.co/camenduru/SUPIR/tree/main>)  
**Model Type:** Checkpoint  
**Model Base:** SUPIR  
**Model Path:** checkpoints/SUPIR  
**Model File Name:** [SUPIR-v0F.ckpt](<https://huggingface.co/camenduru/SUPIR/tree/main>)  
**Model Size:** 5.33GB

---

**Model Name:** [SUPIR-v0Q.ckpt](<https://huggingface.co/camenduru/SUPIR/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [SUPIR](<https://huggingface.co/camenduru/SUPIR/tree/main>)  
**Model Type:** Checkpoint  
**Model Base:** SUPIR  
**Model Path:** checkpoints/SUPIR  
**Model File Name:** [SUPIR-v0Q.ckpt](<https://huggingface.co/camenduru/SUPIR/tree/main>)  
**Model Size:** 5.33GB

---

**Model Name:** [TencentARC/motionctrl.pth](<https://huggingface.co/TencentARC/MotionCtrl/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [MotionCtrl](<https://huggingface.co/TencentARC/MotionCtrl>)  
**Model Type:** Checkpoint  
**Model Base:** MotionCtrl  
**Model Path:** checkpoints/motionctrl  
**Model File Name:** [motionctrl.pth](<https://huggingface.co/TencentARC/MotionCtrl/tree/main>)  
**Model Size:** 4.02GB

---

**Model Name:** [v1-5-pruned-emaonly.ckpt](<https://huggingface.co/runwayml/stable-diffusion-v1-5/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [stable-diffusion-v1-5](<https://huggingface.co/runwayml/stable-diffusion-v1-5>)  
**Model Type:** Checkpoint  
**Model Base:** SD1.5  
**Model Path:** checkpoints/SD1.5  
**Model File Name:** [v1-5-pruned-emaonly.ckpt](<https://huggingface.co/runwayml/stable-diffusion-v1-5/tree/main>)  
**Model Size:** 4.27GB

---

**Model Name:** [v2-1\_512-ema-pruned.safetensors](<https://huggingface.co/stabilityai/stable-diffusion-2-1-base/tree/main>)  
**Base Model:** [Stable Diffusion 2](<https://huggingface.co/stabilityai/stable-diffusion-2>) (family reference; exact base not listed)  
**Model Card:** [stable-diffusion-2-1-base](<https://huggingface.co/stabilityai/stable-diffusion-2-1-base>)  
**Model Type:** Checkpoint  
**Model Base:** SD2  
**Model Path:** checkpoints/SD2.1  
**Model File Name:** [v2-1\_512-ema-pruned.safetensors](<https://huggingface.co/stabilityai/stable-diffusion-2-1-base/tree/main>)  
**Model Size:** 5.21GB

---

**Model Name:** [v2-1\_768-ema-pruned.safetensors](<https://huggingface.co/stabilityai/stable-diffusion-2-1/tree/main>)  
**Base Model:** [Stable Diffusion 2](<https://huggingface.co/stabilityai/stable-diffusion-2>) (family reference; exact base not listed)  
**Model Card:** [stable-diffusion-2-1](<https://huggingface.co/stabilityai/stable-diffusion-2-1>)  
**Model Type:** Checkpoint  
**Model Base:** SD2  
**Model Path:** checkpoints/SD2.1  
**Model File Name:** [v2-1\_768-ema-pruned.safetensors](<https://huggingface.co/stabilityai/stable-diffusion-2-1/tree/main>)  
**Model Size:** 5.21GB

---

**Model Name:** [Waifu Diffusion 1.5 Beta3 (fp16)](<https://huggingface.co/waifu-diffusion/wd-1-5-beta3/tree/main>)  
**Base Model:** [Stable Diffusion 2.1](<https://huggingface.co/stabilityai/stable-diffusion-2-1>) (family reference; exact base not listed)  
**Model Card:** [wd-1-5-beta3](<https://huggingface.co/waifu-diffusion/wd-1-5-beta3>)  
**Model Type:** Checkpoint  
**Model Base:** SD2.1  
**Model Path:** checkpoints/SD2.1  
**Model File Name:** [wd-illusion-fp16.safetensors](<https://huggingface.co/waifu-diffusion/wd-1-5-beta3/tree/main>)  
**Model Size:** 2.58GB

---

## Diffusion Model

**Model Name:** [city96/flux1-dev-F16.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-dev-gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-dev-F16.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Model Size:** 23.8GB

---

**Model Name:** [city96/flux1-dev-Q2\_K.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-dev-gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-dev-Q2\_K.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Model Size:** 4.03GB

---

**Model Name:** [city96/flux1-dev-Q3\_K\_S.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-dev-gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-dev-Q3\_K\_S.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Model Size:** 5.23GB

---

**Model Name:** [city96/flux1-dev-Q4\_0.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-dev-gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-dev-Q4\_0.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Model Size:** 6.79GB

---

**Model Name:** [city96/flux1-dev-Q4\_1.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-dev-gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-dev-Q4\_1.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Model Size:** 7.53GB

---

**Model Name:** [city96/flux1-dev-Q4\_K\_S.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-dev-gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-dev-Q4\_K\_S.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Model Size:** 6.81GB

---

**Model Name:** [city96/flux1-dev-Q5\_0.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-dev-gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-dev-Q5\_0.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Model Size:** 8.27GB

---

**Model Name:** [city96/flux1-dev-Q5\_1.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-dev-gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-dev-Q5\_1.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Model Size:** 9.01GB

---

**Model Name:** [city96/flux1-dev-Q5\_K\_S.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-dev-gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-dev-Q5\_K\_S.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Model Size:** 8.29GB

---

**Model Name:** [city96/flux1-dev-Q6\_K.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-dev-gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-dev-Q6\_K.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Model Size:** 9.86GB

---

**Model Name:** [city96/flux1-dev-Q8\_0.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-dev-gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-dev-Q8\_0.gguf](<https://huggingface.co/city96/FLUX.1-dev-gguf/tree/main>)  
**Model Size:** 12.7GB

---

**Model Name:** [city96/flux1-schnell-F16.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-schnell-gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-schnell-F16.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Model Size:** 23.8GB

---

**Model Name:** [city96/flux1-schnell-Q2\_K.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-schnell-gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-schnell-Q2\_K.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Model Size:** 4.01GB

---

**Model Name:** [city96/flux1-schnell-Q3\_K\_S.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-schnell-gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-schnell-Q3\_K\_S.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Model Size:** 5.21GB

---

**Model Name:** [city96/flux1-schnell-Q4\_0.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-schnell-gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-schnell-Q4\_0.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Model Size:** 6.77GB

---

**Model Name:** [city96/flux1-schnell-Q4\_1.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-schnell-gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-schnell-Q4\_1.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Model Size:** 7.51GB

---

**Model Name:** [city96/flux1-schnell-Q4\_K\_S.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-schnell-gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-schnell-Q4\_K\_S.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Model Size:** 6.78GB

---

**Model Name:** [city96/flux1-schnell-Q5\_0.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-schnell-gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-schnell-Q5\_0.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Model Size:** 8.25GB

---

**Model Name:** [city96/flux1-schnell-Q5\_1.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-schnell-gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-schnell-Q5\_1.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Model Size:** 8.99GB

---

**Model Name:** [city96/flux1-schnell-Q5\_K\_S.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-schnell-gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-schnell-Q5\_K\_S.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Model Size:** 8.26GB

---

**Model Name:** [city96/flux1-schnell-Q6\_K.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-schnell-gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-schnell-Q6\_K.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Model Size:** 9.83GB

---

**Model Name:** [city96/flux1-schnell-Q8\_0.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-schnell-gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-schnell-Q8\_0.gguf](<https://huggingface.co/city96/FLUX.1-schnell-gguf/tree/main>)  
**Model Size:** 12.7GB

---

**Model Name:** [Comfy-Org/hunyuan\_video\_image\_to\_video\_720p\_bf16.safetensors](<https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [HunyuanVideo](<https://github.com/Tencent-Hunyuan/HunyuanVideo>) (family reference; exact base not listed)  
**Model Card:** [HunyuanVideo\_repackaged](<https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Hunyuan Video  
**Model Path:** diffusion\_models/hunyuan\_video  
**Model File Name:** [hunyuan\_video\_image\_to\_video\_720p\_bf16.safetensors](<https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 25.6GB

---

**Model Name:** [Comfy-Org/hunyuan\_video\_t2v\_720p\_bf16.safetensors](<https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [HunyuanVideo](<https://github.com/Tencent-Hunyuan/HunyuanVideo>) (family reference; exact base not listed)  
**Model Card:** [HunyuanVideo\_repackaged](<https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Hunyuan Video  
**Model Path:** diffusion\_models/hunyuan\_video  
**Model File Name:** [hunyuan\_video\_t2v\_720p\_bf16.safetensors](<https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 25.6GB

---

**Model Name:** [Comfy-Org/omnigen2\_fp16.safetensors](<https://huggingface.co/Comfy-Org/Omnigen2_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** Not specified in registry  
**Model Card:** [Omnigen2\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Omnigen2_ComfyUI_repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** OmniGen2  
**Model Path:** default  
**Model File Name:** [omnigen2\_fp16.safetensors](<https://huggingface.co/Comfy-Org/Omnigen2_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 7.93GB

---

**Model Name:** [Comfy-Org/Wan2.1 i2v 480p 14B (bf16)](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.1](<https://github.com/Wan-Video/Wan2.1>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.1\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.1  
**Model Path:** diffusion\_models/Wan2.1  
**Model File Name:** [wan2.1\_i2v\_480p\_14B\_bf16.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 32.8GB

---

**Model Name:** [Comfy-Org/Wan2.1 i2v 480p 14B (fp16)](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.1](<https://github.com/Wan-Video/Wan2.1>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.1\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.1  
**Model Path:** diffusion\_models/Wan2.1  
**Model File Name:** [wan2.1\_i2v\_480p\_14B\_fp16.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 32.8GB

---

**Model Name:** [Comfy-Org/Wan2.1 i2v 480p 14B (fp8\_e4m3fn)](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.1](<https://github.com/Wan-Video/Wan2.1>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.1\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.1  
**Model Path:** diffusion\_models/Wan2.1  
**Model File Name:** [wan2.1\_i2v\_480p\_14B\_fp8\_e4m3fn.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 16.4GB

---

**Model Name:** [Comfy-Org/Wan2.1 i2v 480p 14B (fp8\_scaled)](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.1](<https://github.com/Wan-Video/Wan2.1>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.1\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.1  
**Model Path:** diffusion\_models/Wan2.1  
**Model File Name:** [wan2.1\_i2v\_480p\_14B\_fp8\_scaled.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 16.4GB

---

**Model Name:** [Comfy-Org/Wan2.1 i2v 720p 14B (bf16)](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.1](<https://github.com/Wan-Video/Wan2.1>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.1\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.1  
**Model Path:** diffusion\_models/Wan2.1  
**Model File Name:** [wan2.1\_i2v\_720p\_14B\_bf16.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 32.8GB

---

**Model Name:** [Comfy-Org/Wan2.1 i2v 720p 14B (fp16)](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.1](<https://github.com/Wan-Video/Wan2.1>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.1\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.1  
**Model Path:** diffusion\_models/Wan2.1  
**Model File Name:** [wan2.1\_i2v\_720p\_14B\_fp16.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 32.8GB

---

**Model Name:** [Comfy-Org/Wan2.1 i2v 720p 14B (fp8\_e4m3fn)](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.1](<https://github.com/Wan-Video/Wan2.1>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.1\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.1  
**Model Path:** diffusion\_models/Wan2.1  
**Model File Name:** [wan2.1\_i2v\_720p\_14B\_fp8\_e4m3fn.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 16.4GB

---

**Model Name:** [Comfy-Org/Wan2.1 i2v 720p 14B (fp8\_scaled)](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.1](<https://github.com/Wan-Video/Wan2.1>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.1\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.1  
**Model Path:** diffusion\_models/Wan2.1  
**Model File Name:** [wan2.1\_i2v\_720p\_14B\_fp8\_scaled.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 16.4GB

---

**Model Name:** [Comfy-Org/Wan2.1 t2v 1.3B (bf16)](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.1](<https://github.com/Wan-Video/Wan2.1>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.1\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.1  
**Model Path:** diffusion\_models/Wan2.1  
**Model File Name:** [wan2.1\_t2v\_1.3B\_bf16.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 2.84GB

---

**Model Name:** [Comfy-Org/Wan2.1 t2v 1.3B (fp16)](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.1](<https://github.com/Wan-Video/Wan2.1>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.1\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.1  
**Model Path:** diffusion\_models/Wan2.1  
**Model File Name:** [wan2.1\_t2v\_1.3B\_fp16.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 2.84GB

---

**Model Name:** [Comfy-Org/Wan2.1 t2v 14B (bf16)](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.1](<https://github.com/Wan-Video/Wan2.1>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.1\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.1  
**Model Path:** diffusion\_models/Wan2.1  
**Model File Name:** [wan2.1\_t2v\_14B\_bf16.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 28.6GB

---

**Model Name:** [Comfy-Org/Wan2.1 t2v 14B (fp16)](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.1](<https://github.com/Wan-Video/Wan2.1>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.1\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.1  
**Model Path:** diffusion\_models/Wan2.1  
**Model File Name:** [wan2.1\_t2v\_14B\_fp16.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 28.6GB

---

**Model Name:** [Comfy-Org/Wan2.1 t2v 14B (fp8\_e4m3fn)](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.1](<https://github.com/Wan-Video/Wan2.1>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.1\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.1  
**Model Path:** diffusion\_models/Wan2.1  
**Model File Name:** [wan2.1\_t2v\_14B\_fp8\_e4m3fn.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 14.3GB

---

**Model Name:** [Comfy-Org/Wan2.1 t2v 14B (fp8\_scaled)](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.1](<https://github.com/Wan-Video/Wan2.1>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.1\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.1  
**Model Path:** diffusion\_models/Wan2.1  
**Model File Name:** [wan2.1\_t2v\_14B\_fp8\_scaled.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 14.3GB

---

**Model Name:** [Comfy-Org/Wan2.2 i2v high noise 14B (fp16)](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.2](<https://github.com/Wan-Video/Wan2.2>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.2\_ComfyUI\_Repackaged](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.2  
**Model Path:** diffusion\_models/Wan2.2  
**Model File Name:** [wan2.2\_i2v\_high\_noise\_14B\_fp16.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 28.6GB

---

**Model Name:** [Comfy-Org/Wan2.2 i2v high noise 14B (fp8\_scaled)](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.2](<https://github.com/Wan-Video/Wan2.2>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.2\_ComfyUI\_Repackaged](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.2  
**Model Path:** diffusion\_models/Wan2.2  
**Model File Name:** [wan2.2\_i2v\_high\_noise\_14B\_fp8\_scaled.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 14.3GB

---

**Model Name:** [Comfy-Org/Wan2.2 i2v low noise 14B (fp16)](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.2](<https://github.com/Wan-Video/Wan2.2>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.2\_ComfyUI\_Repackaged](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.2  
**Model Path:** diffusion\_models/Wan2.2  
**Model File Name:** [wan2.2\_i2v\_low\_noise\_14B\_fp16.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 28.6GB

---

**Model Name:** [Comfy-Org/Wan2.2 i2v low noise 14B (fp8\_scaled)](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.2](<https://github.com/Wan-Video/Wan2.2>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.2\_ComfyUI\_Repackaged](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.2  
**Model Path:** diffusion\_models/Wan2.2  
**Model File Name:** [wan2.2\_i2v\_low\_noise\_14B\_fp8\_scaled.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 14.3GB

---

**Model Name:** [Comfy-Org/Wan2.2 t2v high noise 14B (fp16)](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.2](<https://github.com/Wan-Video/Wan2.2>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.2\_ComfyUI\_Repackaged](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.2  
**Model Path:** diffusion\_models/Wan2.2  
**Model File Name:** [wan2.2\_t2v\_high\_noise\_14B\_fp16.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 28.6GB

---

**Model Name:** [Comfy-Org/Wan2.2 t2v high noise 14B (fp8\_scaled)](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.2](<https://github.com/Wan-Video/Wan2.2>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.2\_ComfyUI\_Repackaged](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.2  
**Model Path:** diffusion\_models/Wan2.2  
**Model File Name:** [wan2.2\_t2v\_high\_noise\_14B\_fp8\_scaled.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 14.3GB

---

**Model Name:** [Comfy-Org/Wan2.2 t2v low noise 14B (fp16)](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.2](<https://github.com/Wan-Video/Wan2.2>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.2\_ComfyUI\_Repackaged](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.2  
**Model Path:** diffusion\_models/Wan2.2  
**Model File Name:** [wan2.2\_t2v\_low\_noise\_14B\_fp16.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 28.6GB

---

**Model Name:** [Comfy-Org/Wan2.2 t2v low noise 14B (fp8\_scaled)](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.2](<https://github.com/Wan-Video/Wan2.2>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.2\_ComfyUI\_Repackaged](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.2  
**Model Path:** diffusion\_models/Wan2.2  
**Model File Name:** [wan2.2\_t2v\_low\_noise\_14B\_fp8\_scaled.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 14.3GB

---

**Model Name:** [Comfy-Org/Wan2.2 ti2v 5B (fp16)](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models>)  
**Base Model:** [Wan2.2](<https://github.com/Wan-Video/Wan2.2>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.2\_ComfyUI\_Repackaged](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged>)  
**Model Type:** Diffusion Model  
**Model Base:** Wan2.2  
**Model Path:** diffusion\_models/Wan2.2  
**Model File Name:** [wan2.2\_ti2v\_5B\_fp16.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models>)  
**Model Size:** 10.0GB

---

**Model Name:** [diffusers/stable-diffusion-xl-1.0-inpainting-0.1 (diffusion\_models/fp16)](<https://huggingface.co/diffusers/stable-diffusion-xl-1.0-inpainting-0.1/tree/main/unet>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [stable-diffusion-xl-1.0-inpainting-0.1](<https://huggingface.co/diffusers/stable-diffusion-xl-1.0-inpainting-0.1>)  
**Model Type:** Diffusion Model  
**Model Base:** SDXL  
**Model Path:** diffusion\_models/xl-inpaint-0.1  
**Model File Name:** [diffusion\_pytorch\_model.fp16.safetensors](<https://huggingface.co/diffusers/stable-diffusion-xl-1.0-inpainting-0.1/tree/main/unet>)  
**Model Size:** 5.14GB

---

**Model Name:** [diffusers/stable-diffusion-xl-1.0-inpainting-0.1 (UNET)](<https://huggingface.co/diffusers/stable-diffusion-xl-1.0-inpainting-0.1/tree/main/unet>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [stable-diffusion-xl-1.0-inpainting-0.1](<https://huggingface.co/diffusers/stable-diffusion-xl-1.0-inpainting-0.1>)  
**Model Type:** Diffusion Model  
**Model Base:** SDXL  
**Model Path:** diffusion\_models/xl-inpaint-0.1  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/diffusers/stable-diffusion-xl-1.0-inpainting-0.1/tree/main/unet>)  
**Model Size:** 10.3GB

---

**Model Name:** [FLUX.1 \[Dev\] Diffusion model (scaled fp8)](<https://huggingface.co/comfyanonymous/flux_dev_scaled_fp8_test/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [flux\_dev\_scaled\_fp8\_test](<https://huggingface.co/comfyanonymous/flux_dev_scaled_fp8_test>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux\_dev\_fp8\_scaled\_diffusion\_model.safetensors](<https://huggingface.co/comfyanonymous/flux_dev_scaled_fp8_test/tree/main>)  
**Model Size:** 11.9GB

---

**Model Name:** [FLUX.1 \[Schnell\] Diffusion model](<https://huggingface.co/black-forest-labs/FLUX.1-schnell/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-schnell](<https://huggingface.co/black-forest-labs/FLUX.1-schnell>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-schnell.safetensors](<https://huggingface.co/black-forest-labs/FLUX.1-schnell/tree/main>)  
**Model Size:** 23.8GB

---

**Model Name:** [kijai/FLUX.1 \[dev\] Diffusion model (float8\_e4m3fn)](<https://huggingface.co/Kijai/flux-fp8/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [flux-fp8](<https://huggingface.co/Kijai/flux-fp8>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-dev-fp8.safetensors](<https://huggingface.co/Kijai/flux-fp8/tree/main>)  
**Model Size:** 11.9GB

---

**Model Name:** [kijai/FLUX.1 \[schnell\] Diffusion model (float8\_e4m3fn)](<https://huggingface.co/Kijai/flux-fp8/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [flux-fp8](<https://huggingface.co/Kijai/flux-fp8>)  
**Model Type:** Diffusion Model  
**Model Base:** FLUX.1  
**Model Path:** diffusion\_models/FLUX1  
**Model File Name:** [flux1-schnell-fp8.safetensors](<https://huggingface.co/Kijai/flux-fp8/tree/main>)  
**Model Size:** 11.9GB

---

**Model Name:** [kijai/lotus depth d model v1.1 (fp16)](<https://huggingface.co/Kijai/lotus-comfyui/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [lotus-comfyui](<https://huggingface.co/Kijai/lotus-comfyui>)  
**Model Type:** Diffusion Model  
**Model Base:** lotus  
**Model Path:** diffusion\_models  
**Model File Name:** [lotus-depth-d-v-1-1-fp16.safetensors](<https://huggingface.co/Kijai/lotus-comfyui/tree/main>)  
**Model Size:** 1.74GB

---

**Model Name:** [kijai/lotus depth g model v1.0](<https://huggingface.co/Kijai/lotus-comfyui/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [lotus-comfyui](<https://huggingface.co/Kijai/lotus-comfyui>)  
**Model Type:** Diffusion Model  
**Model Base:** lotus  
**Model Path:** diffusion\_models  
**Model File Name:** [lotus-depth-g-v1-0.safetensors](<https://huggingface.co/Kijai/lotus-comfyui/tree/main>)  
**Model Size:** 3.47GB

---

**Model Name:** [kijai/lotus depth g model v1.0 (fp16)](<https://huggingface.co/Kijai/lotus-comfyui/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [lotus-comfyui](<https://huggingface.co/Kijai/lotus-comfyui>)  
**Model Type:** Diffusion Model  
**Model Base:** lotus  
**Model Path:** diffusion\_models  
**Model File Name:** [lotus-depth-g-v1-0-fp16.safetensors](<https://huggingface.co/Kijai/lotus-comfyui/tree/main>)  
**Model Size:** 1.74GB

---

**Model Name:** [kijai/lotus normal d model v1.0](<https://huggingface.co/Kijai/lotus-comfyui/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [lotus-comfyui](<https://huggingface.co/Kijai/lotus-comfyui>)  
**Model Type:** Diffusion Model  
**Model Base:** lotus  
**Model Path:** diffusion\_models  
**Model File Name:** [lotus-normal-d-v1-0.safetensors](<https://huggingface.co/Kijai/lotus-comfyui/tree/main>)  
**Model Size:** 3.47GB

---

**Model Name:** [kijai/lotus normal d model v1.0 (fp16)](<https://huggingface.co/Kijai/lotus-comfyui/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [lotus-comfyui](<https://huggingface.co/Kijai/lotus-comfyui>)  
**Model Type:** Diffusion Model  
**Model Base:** lotus  
**Model Path:** diffusion\_models  
**Model File Name:** [lotus-normal-d-v1-0-fp16.safetensors](<https://huggingface.co/Kijai/lotus-comfyui/tree/main>)  
**Model Size:** 1.74GB

---

**Model Name:** [kijai/lotus normal g model v1.0](<https://huggingface.co/Kijai/lotus-comfyui/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [lotus-comfyui](<https://huggingface.co/Kijai/lotus-comfyui>)  
**Model Type:** Diffusion Model  
**Model Base:** lotus  
**Model Path:** diffusion\_models  
**Model File Name:** [lotus-normal-g-v1-0.safetensors](<https://huggingface.co/Kijai/lotus-comfyui/tree/main>)  
**Model Size:** 3.47GB

---

**Model Name:** [kijai/lotus normal g model v1.0 (fp16)](<https://huggingface.co/Kijai/lotus-comfyui/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [lotus-comfyui](<https://huggingface.co/Kijai/lotus-comfyui>)  
**Model Type:** Diffusion Model  
**Model Base:** lotus  
**Model Path:** diffusion\_models  
**Model File Name:** [lotus-normal-g-v1-0-fp16.safetensors](<https://huggingface.co/Kijai/lotus-comfyui/tree/main>)  
**Model Size:** 1.74GB

---

**Model Name:** [Kolors UNet model](<https://huggingface.co/Kwai-Kolors/Kolors/tree/main/unet>)  
**Base Model:** [Kolors](<https://github.com/Kwai-Kolors/Kolors>) (family reference; exact base not listed)  
**Model Card:** [Kolors](<https://huggingface.co/Kwai-Kolors/Kolors>)  
**Model Type:** Diffusion Model  
**Model Base:** Kolors  
**Model Path:** diffusion\_models/kolors  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/Kwai-Kolors/Kolors/tree/main/unet>)  
**Model Size:** 10.3GB

---

**Model Name:** [Kolors UNet model (fp16)](<https://huggingface.co/Kwai-Kolors/Kolors/tree/main/unet>)  
**Base Model:** [Kolors](<https://github.com/Kwai-Kolors/Kolors>) (family reference; exact base not listed)  
**Model Card:** [Kolors](<https://huggingface.co/Kwai-Kolors/Kolors>)  
**Model Type:** Diffusion Model  
**Model Base:** Kolors  
**Model Path:** diffusion\_models/kolors  
**Model File Name:** [diffusion\_pytorch\_model.fp16.safetensors](<https://huggingface.co/Kwai-Kolors/Kolors/tree/main/unet>)  
**Model Size:** 5.16GB

---

**Model Name:** [Latent Bridge Matching for Image Relighting](<https://huggingface.co/jasperai/LBM_relighting/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LBM\_relighting](<https://huggingface.co/jasperai/LBM_relighting>)  
**Model Type:** Diffusion Model  
**Model Base:** LBM  
**Model Path:** diffusion\_models/LBM  
**Model File Name:** [LBM\_relighting.safetensors](<https://huggingface.co/jasperai/LBM_relighting/tree/main>)  
**Model Size:** 5.02GB

---

**Model Name:** [LTX-2.5 22B Dev Transformer BF16](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/diffusion_models>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.5](<https://huggingface.co/Lightricks/LTX-2.5>)  
**Model Type:** Diffusion Model  
**Model Base:** LTX-2.5  
**Model Path:** diffusion\_models  
**Model File Name:** [ltx-2.5-22b-dev-transformer-bf16.safetensors](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/diffusion_models>)  
**Model Size:** 42.02GB

---

**Model Name:** [LTX-2.5 22B Dev Transformer Comfy INT8](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/diffusion_models>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.5](<https://huggingface.co/Lightricks/LTX-2.5>)  
**Model Type:** Diffusion Model  
**Model Base:** LTX-2.5  
**Model Path:** diffusion\_models  
**Model File Name:** [ltx-2.5-22b-dev-transformer-comfy-int8-convrot.safetensors](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/diffusion_models>)  
**Model Size:** 21.50GB

---

**Model Name:** [LTX-2.5 22B Distilled Transformer BF16](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/diffusion_models>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.5](<https://huggingface.co/Lightricks/LTX-2.5>)  
**Model Type:** Diffusion Model  
**Model Base:** LTX-2.5  
**Model Path:** diffusion\_models  
**Model File Name:** [ltx-2.5-22b-distilled-transformer-bf16.safetensors](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/diffusion_models>)  
**Model Size:** 42.02GB

---

**Model Name:** [LTX-2.5 22B Distilled Transformer Comfy INT8](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/diffusion_models>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.5](<https://huggingface.co/Lightricks/LTX-2.5>)  
**Model Type:** Diffusion Model  
**Model Base:** LTX-2.5  
**Model Path:** diffusion\_models  
**Model File Name:** [ltx-2.5-22b-distilled-transformer-comfy-int8-convrot.safetensors](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/diffusion_models>)  
**Model Size:** 21.50GB

---

**Model Name:** [LTX-2.5 22B Distilled Transformer NVFP4](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/diffusion_models>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.5](<https://huggingface.co/Lightricks/LTX-2.5>)  
**Model Type:** Diffusion Model  
**Model Base:** LTX-2.5  
**Model Path:** diffusion\_models  
**Model File Name:** [ltx-2.5-22b-distilled-transformer-nvfp4.safetensors](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/diffusion_models>)  
**Model Size:** 18.72GB

---

**Model Name:** [mcmonkey/Cosmos-1\_0-Diffusion-14B-Text2World.safetensors](<https://huggingface.co/mcmonkey/cosmos-1.0/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [cosmos-1.0](<https://huggingface.co/mcmonkey/cosmos-1.0>)  
**Model Type:** Diffusion Model  
**Model Base:** Cosmos-1.0  
**Model Path:** diffusion\_models/cosmos-1.0  
**Model File Name:** [Cosmos-1\_0-Diffusion-14B-Text2World.safetensors](<https://huggingface.co/mcmonkey/cosmos-1.0/tree/main>)  
**Model Size:** 28.5GB

---

**Model Name:** [mcmonkey/Cosmos-1\_0-Diffusion-14B-Video2World.safetensors](<https://huggingface.co/mcmonkey/cosmos-1.0/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [cosmos-1.0](<https://huggingface.co/mcmonkey/cosmos-1.0>)  
**Model Type:** Diffusion Model  
**Model Base:** Cosmos-1.0  
**Model Path:** diffusion\_models/cosmos-1.0  
**Model File Name:** [Cosmos-1\_0-Diffusion-14B-Video2World.safetensors](<https://huggingface.co/mcmonkey/cosmos-1.0/tree/main>)  
**Model Size:** 28.5GB

---

**Model Name:** [mcmonkey/Cosmos-1\_0-Diffusion-7B-Text2World.safetensors](<https://huggingface.co/mcmonkey/cosmos-1.0/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [cosmos-1.0](<https://huggingface.co/mcmonkey/cosmos-1.0>)  
**Model Type:** Diffusion Model  
**Model Base:** Cosmos-1.0  
**Model Path:** diffusion\_models/cosmos-1.0  
**Model File Name:** [Cosmos-1\_0-Diffusion-7B-Text2World.safetensors](<https://huggingface.co/mcmonkey/cosmos-1.0/tree/main>)  
**Model Size:** 14.5GB

---

**Model Name:** [mcmonkey/Cosmos-1\_0-Diffusion-7B-Video2World.safetensors](<https://huggingface.co/mcmonkey/cosmos-1.0/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [cosmos-1.0](<https://huggingface.co/mcmonkey/cosmos-1.0>)  
**Model Type:** Diffusion Model  
**Model Base:** Cosmos-1.0  
**Model Path:** diffusion\_models/cosmos-1.0  
**Model File Name:** [Cosmos-1\_0-Diffusion-7B-Video2World.safetensors](<https://huggingface.co/mcmonkey/cosmos-1.0/tree/main>)  
**Model Size:** 14.5GB

---

**Model Name:** [PixArt-Sigma-XL-2-1024-MS.safetensors (diffusion)](<https://huggingface.co/PixArt-alpha/PixArt-Sigma-XL-2-1024-MS/tree/main/transformer>)  
**Base Model:** [PixArt-sigma](<https://github.com/PixArt-alpha/PixArt-sigma>) (family reference; exact base not listed)  
**Model Card:** [PixArt-Sigma-XL-2-1024-MS](<https://huggingface.co/PixArt-alpha/PixArt-Sigma-XL-2-1024-MS>)  
**Model Type:** Diffusion Model  
**Model Base:** pixart-sigma  
**Model Path:** diffusion\_models/PixArt-Sigma  
**Model File Name:** [PixArt-Sigma-XL-2-1024-MS.safetensors](<https://huggingface.co/PixArt-alpha/PixArt-Sigma-XL-2-1024-MS/tree/main/transformer>)  
**Model Size:** 2.44GB

---

**Model Name:** [PixArt-Sigma-XL-2-512-MS.safetensors (diffusion)](<https://huggingface.co/PixArt-alpha/PixArt-Sigma-XL-2-512-MS/tree/main/transformer>)  
**Base Model:** [PixArt-sigma](<https://github.com/PixArt-alpha/PixArt-sigma>) (family reference; exact base not listed)  
**Model Card:** [PixArt-Sigma-XL-2-512-MS](<https://huggingface.co/PixArt-alpha/PixArt-Sigma-XL-2-512-MS>)  
**Model Type:** Diffusion Model  
**Model Base:** pixart-sigma  
**Model Path:** diffusion\_models/PixArt-Sigma  
**Model File Name:** [PixArt-Sigma-XL-2-512-MS.safetensors](<https://huggingface.co/PixArt-alpha/PixArt-Sigma-XL-2-512-MS/tree/main/transformer>)  
**Model Size:** 2.44GB

---

**Model Name:** [PixArt-XL-2-1024-MS.safetensors (diffusion)](<https://huggingface.co/PixArt-alpha/PixArt-XL-2-1024-MS/tree/main/transformer>)  
**Base Model:** [PixArt-alpha](<https://github.com/PixArt-alpha/PixArt-alpha>) (family reference; exact base not listed)  
**Model Card:** [PixArt-XL-2-1024-MS](<https://huggingface.co/PixArt-alpha/PixArt-XL-2-1024-MS>)  
**Model Type:** Diffusion Model  
**Model Base:** pixart-alpha  
**Model Path:** diffusion\_models/PixArt-Alpha  
**Model File Name:** [PixArt-XL-2-1024-MS.safetensors](<https://huggingface.co/PixArt-alpha/PixArt-XL-2-1024-MS/tree/main/transformer>)  
**Model Size:** 2.45GB

---

**Model Name:** [Qwen-Image Diffusion Model (bf16)](<https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/tree/main/split_files/diffusion_models>)  
**Base Model:** [Qwen-Image](<https://huggingface.co/Qwen/Qwen-Image>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image\_ComfyUI](<https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI>)  
**Model Type:** Diffusion Model  
**Model Base:** Qwen-Image  
**Model Path:** diffusion\_models/qwen-image  
**Model File Name:** [qwen\_image\_bf16.safetensors](<https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/tree/main/split_files/diffusion_models>)  
**Model Size:** 9.78GB

---

**Model Name:** [Qwen-Image Diffusion Model (fp8\_e4m3fn)](<https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/tree/main/split_files/diffusion_models>)  
**Base Model:** [Qwen-Image](<https://huggingface.co/Qwen/Qwen-Image>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image\_ComfyUI](<https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI>)  
**Model Type:** Diffusion Model  
**Model Base:** Qwen-Image  
**Model Path:** diffusion\_models/qwen-image  
**Model File Name:** [qwen\_image\_fp8\_e4m3fn.safetensors](<https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/tree/main/split_files/diffusion_models>)  
**Model Size:** 4.89GB

---

**Model Name:** [Qwen-Image-Edit 2509 Diffusion Model (bf16)](<https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI/tree/main/split_files/diffusion_models>)  
**Base Model:** [Qwen-Image-Edit](<https://huggingface.co/Qwen/Qwen-Image-Edit>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Edit\_ComfyUI](<https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI>)  
**Model Type:** Diffusion Model  
**Model Base:** Qwen-Image-Edit  
**Model Path:** diffusion\_models/qwen-image-edit  
**Model File Name:** [qwen\_image\_edit\_2509\_bf16.safetensors](<https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI/tree/main/split_files/diffusion_models>)  
**Model Size:** 9.78GB

---

**Model Name:** [Qwen-Image-Edit 2509 Diffusion Model (fp8\_e4m3fn)](<https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI/tree/main/split_files/diffusion_models>)  
**Base Model:** [Qwen-Image-Edit](<https://huggingface.co/Qwen/Qwen-Image-Edit>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Edit\_ComfyUI](<https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI>)  
**Model Type:** Diffusion Model  
**Model Base:** Qwen-Image-Edit  
**Model Path:** diffusion\_models/qwen-image-edit  
**Model File Name:** [qwen\_image\_edit\_2509\_fp8\_e4m3fn.safetensors](<https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI/tree/main/split_files/diffusion_models>)  
**Model Size:** 4.89GB

---

**Model Name:** [Qwen-Image-Edit Diffusion Model (bf16)](<https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI/tree/main/split_files/diffusion_models>)  
**Base Model:** [Qwen-Image-Edit](<https://huggingface.co/Qwen/Qwen-Image-Edit>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Edit\_ComfyUI](<https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI>)  
**Model Type:** Diffusion Model  
**Model Base:** Qwen-Image-Edit  
**Model Path:** diffusion\_models/qwen-image-edit  
**Model File Name:** [qwen\_image\_edit\_bf16.safetensors](<https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI/tree/main/split_files/diffusion_models>)  
**Model Size:** 9.78GB

---

**Model Name:** [Qwen-Image-Edit Diffusion Model (fp8\_e4m3fn)](<https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI/tree/main/split_files/diffusion_models>)  
**Base Model:** [Qwen-Image-Edit](<https://huggingface.co/Qwen/Qwen-Image-Edit>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Edit\_ComfyUI](<https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI>)  
**Model Type:** Diffusion Model  
**Model Base:** Qwen-Image-Edit  
**Model Path:** diffusion\_models/qwen-image-edit  
**Model File Name:** [qwen\_image\_edit\_fp8\_e4m3fn.safetensors](<https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI/tree/main/split_files/diffusion_models>)  
**Model Size:** 4.89GB

---

**Model Name:** [stabilityai/Stable Cascade: stage\_b.safetensors (UNET)](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Base Model:** [Stable Cascade](<https://huggingface.co/stabilityai/stable-cascade>) (family reference; exact base not listed)  
**Model Card:** [stable-cascade](<https://huggingface.co/stabilityai/stable-cascade>)  
**Model Type:** Diffusion Model  
**Model Base:** Stable Cascade  
**Model Path:** diffusion\_models/Stable-Cascade  
**Model File Name:** [stage\_b.safetensors](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Model Size:** 6.25GB

---

**Model Name:** [stabilityai/Stable Cascade: stage\_b\_bf16.safetensors (UNET)](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Base Model:** [Stable Cascade](<https://huggingface.co/stabilityai/stable-cascade>) (family reference; exact base not listed)  
**Model Card:** [stable-cascade](<https://huggingface.co/stabilityai/stable-cascade>)  
**Model Type:** Diffusion Model  
**Model Base:** Stable Cascade  
**Model Path:** diffusion\_models/Stable-Cascade  
**Model File Name:** [stage\_b\_bf16.safetensors](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Model Size:** 3.13GB

---

**Model Name:** [stabilityai/Stable Cascade: stage\_b\_lite.safetensors (UNET)](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Base Model:** [Stable Cascade](<https://huggingface.co/stabilityai/stable-cascade>) (family reference; exact base not listed)  
**Model Card:** [stable-cascade](<https://huggingface.co/stabilityai/stable-cascade>)  
**Model Type:** Diffusion Model  
**Model Base:** Stable Cascade  
**Model Path:** diffusion\_models/Stable-Cascade  
**Model File Name:** [stage\_b\_lite.safetensors](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Model Size:** 2.80GB

---

**Model Name:** [stabilityai/Stable Cascade: stage\_b\_lite.safetensors (UNET)](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Base Model:** [Stable Cascade](<https://huggingface.co/stabilityai/stable-cascade>) (family reference; exact base not listed)  
**Model Card:** [stable-cascade](<https://huggingface.co/stabilityai/stable-cascade>)  
**Model Type:** Diffusion Model  
**Model Base:** Stable Cascade  
**Model Path:** diffusion\_models/Stable-Cascade  
**Model File Name:** [stage\_b\_lite\_bf16.safetensors](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Model Size:** 1.40GB

---

**Model Name:** [stabilityai/Stable Cascade: stage\_c.safetensors (UNET)](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Base Model:** [Stable Cascade](<https://huggingface.co/stabilityai/stable-cascade>) (family reference; exact base not listed)  
**Model Card:** [stable-cascade](<https://huggingface.co/stabilityai/stable-cascade>)  
**Model Type:** Diffusion Model  
**Model Base:** Stable Cascade  
**Model Path:** diffusion\_models/Stable-Cascade  
**Model File Name:** [stage\_c.safetensors](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Model Size:** 14.4GB

---

**Model Name:** [stabilityai/Stable Cascade: stage\_c\_bf16.safetensors (UNET)](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Base Model:** [Stable Cascade](<https://huggingface.co/stabilityai/stable-cascade>) (family reference; exact base not listed)  
**Model Card:** [stable-cascade](<https://huggingface.co/stabilityai/stable-cascade>)  
**Model Type:** Diffusion Model  
**Model Base:** Stable Cascade  
**Model Path:** diffusion\_models/Stable-Cascade  
**Model File Name:** [stage\_c\_bf16.safetensors](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Model Size:** 7.18GB

---

**Model Name:** [stabilityai/Stable Cascade: stage\_c\_lite.safetensors (UNET)](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Base Model:** [Stable Cascade](<https://huggingface.co/stabilityai/stable-cascade>) (family reference; exact base not listed)  
**Model Card:** [stable-cascade](<https://huggingface.co/stabilityai/stable-cascade>)  
**Model Type:** Diffusion Model  
**Model Base:** Stable Cascade  
**Model Path:** diffusion\_models/Stable-Cascade  
**Model File Name:** [stage\_c\_lite.safetensors](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Model Size:** 4.12GB

---

**Model Name:** [stabilityai/Stable Cascade: stage\_c\_lite.safetensors (UNET)](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Base Model:** [Stable Cascade](<https://huggingface.co/stabilityai/stable-cascade>) (family reference; exact base not listed)  
**Model Card:** [stable-cascade](<https://huggingface.co/stabilityai/stable-cascade>)  
**Model Type:** Diffusion Model  
**Model Base:** Stable Cascade  
**Model Path:** diffusion\_models/Stable-Cascade  
**Model File Name:** [stage\_c\_lite\_bf16.safetensors](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Model Size:** 2.06GB

---

## Clip

**Model Name:** [city96/t5-v1\_1-xxl-encoder-f16.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Base Model:** [google/t5-v1\_1-xxl](<https://huggingface.co/google/t5-v1_1-xxl>) (identified in variant name)  
**Model Card:** [t5-v1\_1-xxl-encoder-gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf>)  
**Model Type:** Clip  
**Model Base:** T5  
**Model Path:** text\_encoders/t5  
**Model File Name:** [t5-v1\_1-xxl-encoder-f16.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Model Size:** 9.53GB

---

**Model Name:** [city96/t5-v1\_1-xxl-encoder-f32.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Base Model:** [google/t5-v1\_1-xxl](<https://huggingface.co/google/t5-v1_1-xxl>) (identified in variant name)  
**Model Card:** [t5-v1\_1-xxl-encoder-gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf>)  
**Model Type:** Clip  
**Model Base:** T5  
**Model Path:** text\_encoders/t5  
**Model File Name:** [t5-v1\_1-xxl-encoder-f32.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Model Size:** 19.1GB

---

**Model Name:** [city96/t5-v1\_1-xxl-encoder-Q3\_K\_L.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Base Model:** [google/t5-v1\_1-xxl](<https://huggingface.co/google/t5-v1_1-xxl>) (identified in variant name)  
**Model Card:** [t5-v1\_1-xxl-encoder-gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf>)  
**Model Type:** Clip  
**Model Base:** T5  
**Model Path:** text\_encoders/t5  
**Model File Name:** [t5-v1\_1-xxl-encoder-Q3\_K\_L.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Model Size:** 2.46GB

---

**Model Name:** [city96/t5-v1\_1-xxl-encoder-Q3\_K\_M.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Base Model:** [google/t5-v1\_1-xxl](<https://huggingface.co/google/t5-v1_1-xxl>) (identified in variant name)  
**Model Card:** [t5-v1\_1-xxl-encoder-gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf>)  
**Model Type:** Clip  
**Model Base:** T5  
**Model Path:** text\_encoders/t5  
**Model File Name:** [t5-v1\_1-xxl-encoder-Q3\_K\_M.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Model Size:** 2.3GB

---

**Model Name:** [city96/t5-v1\_1-xxl-encoder-Q3\_K\_S.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Base Model:** [google/t5-v1\_1-xxl](<https://huggingface.co/google/t5-v1_1-xxl>) (identified in variant name)  
**Model Card:** [t5-v1\_1-xxl-encoder-gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf>)  
**Model Type:** Clip  
**Model Base:** T5  
**Model Path:** text\_encoders/t5  
**Model File Name:** [t5-v1\_1-xxl-encoder-Q3\_K\_S.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Model Size:** 2.1GB

---

**Model Name:** [city96/t5-v1\_1-xxl-encoder-Q4\_K\_M.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Base Model:** [google/t5-v1\_1-xxl](<https://huggingface.co/google/t5-v1_1-xxl>) (identified in variant name)  
**Model Card:** [t5-v1\_1-xxl-encoder-gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf>)  
**Model Type:** Clip  
**Model Base:** T5  
**Model Path:** text\_encoders/t5  
**Model File Name:** [t5-v1\_1-xxl-encoder-Q4\_K\_M.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Model Size:** 2.9GB

---

**Model Name:** [city96/t5-v1\_1-xxl-encoder-Q4\_K\_S.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Base Model:** [google/t5-v1\_1-xxl](<https://huggingface.co/google/t5-v1_1-xxl>) (identified in variant name)  
**Model Card:** [t5-v1\_1-xxl-encoder-gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf>)  
**Model Type:** Clip  
**Model Base:** T5  
**Model Path:** text\_encoders/t5  
**Model File Name:** [t5-v1\_1-xxl-encoder-Q4\_K\_S.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Model Size:** 2.74GB

---

**Model Name:** [city96/t5-v1\_1-xxl-encoder-Q5\_K\_M.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Base Model:** [google/t5-v1\_1-xxl](<https://huggingface.co/google/t5-v1_1-xxl>) (identified in variant name)  
**Model Card:** [t5-v1\_1-xxl-encoder-gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf>)  
**Model Type:** Clip  
**Model Base:** T5  
**Model Path:** text\_encoders/t5  
**Model File Name:** [t5-v1\_1-xxl-encoder-Q5\_K\_M.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Model Size:** 3.39GB

---

**Model Name:** [city96/t5-v1\_1-xxl-encoder-Q5\_K\_S.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Base Model:** [google/t5-v1\_1-xxl](<https://huggingface.co/google/t5-v1_1-xxl>) (identified in variant name)  
**Model Card:** [t5-v1\_1-xxl-encoder-gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf>)  
**Model Type:** Clip  
**Model Base:** T5  
**Model Path:** text\_encoders/t5  
**Model File Name:** [t5-v1\_1-xxl-encoder-Q5\_K\_S.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Model Size:** 3.29GB

---

**Model Name:** [city96/t5-v1\_1-xxl-encoder-Q6\_K.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Base Model:** [google/t5-v1\_1-xxl](<https://huggingface.co/google/t5-v1_1-xxl>) (identified in variant name)  
**Model Card:** [t5-v1\_1-xxl-encoder-gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf>)  
**Model Type:** Clip  
**Model Base:** T5  
**Model Path:** text\_encoders/t5  
**Model File Name:** [t5-v1\_1-xxl-encoder-Q6\_K.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Model Size:** 3.91GB

---

**Model Name:** [city96/t5-v1\_1-xxl-encoder-Q8\_0.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Base Model:** [google/t5-v1\_1-xxl](<https://huggingface.co/google/t5-v1_1-xxl>) (identified in variant name)  
**Model Card:** [t5-v1\_1-xxl-encoder-gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf>)  
**Model Type:** Clip  
**Model Base:** T5  
**Model Path:** text\_encoders/t5  
**Model File Name:** [t5-v1\_1-xxl-encoder-Q8\_0.gguf](<https://huggingface.co/city96/t5-v1_1-xxl-encoder-gguf/tree/main>)  
**Model Size:** 5.06GB

---

**Model Name:** [Comfy-Org/clip\_g](<https://huggingface.co/Comfy-Org/stable-diffusion-3.5-fp8/tree/main/text_encoders>)  
**Base Model:** [CLIP](<https://github.com/openai/CLIP>) (family reference; exact base not listed)  
**Model Card:** [stable-diffusion-3.5-fp8](<https://huggingface.co/Comfy-Org/stable-diffusion-3.5-fp8>)  
**Model Type:** Clip  
**Model Base:** CLIP  
**Model Path:** default  
**Model File Name:** [clip\_g.safetensors](<https://huggingface.co/Comfy-Org/stable-diffusion-3.5-fp8/tree/main/text_encoders>)  
**Model Size:** 1.39GB

---

**Model Name:** [Comfy-Org/clip\_l](<https://huggingface.co/Comfy-Org/stable-diffusion-3.5-fp8/tree/main/text_encoders>)  
**Base Model:** [CLIP](<https://github.com/openai/CLIP>) (family reference; exact base not listed)  
**Model Card:** [stable-diffusion-3.5-fp8](<https://huggingface.co/Comfy-Org/stable-diffusion-3.5-fp8>)  
**Model Type:** Clip  
**Model Base:** CLIP  
**Model Path:** default  
**Model File Name:** [clip\_l.safetensors](<https://huggingface.co/Comfy-Org/stable-diffusion-3.5-fp8/tree/main/text_encoders>)  
**Model Size:** 246MB

---

**Model Name:** [Comfy-Org/llava\_llama3\_fp16.safetensors](<https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged/tree/main/split_files/text_encoders>)  
**Base Model:** Not specified in registry  
**Model Card:** [HunyuanVideo\_repackaged](<https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged>)  
**Model Type:** Clip  
**Model Base:** LLaVA-Llama-3  
**Model Path:** text\_encoders  
**Model File Name:** [llava\_llama3\_fp16.safetensors](<https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged/tree/main/split_files/text_encoders>)  
**Model Size:** 16.1GB

---

**Model Name:** [Comfy-Org/llava\_llama3\_fp8\_scaled.safetensors](<https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged/tree/main/split_files/text_encoders>)  
**Base Model:** Not specified in registry  
**Model Card:** [HunyuanVideo\_repackaged](<https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged>)  
**Model Type:** Clip  
**Model Base:** LLaVA-Llama-3  
**Model Path:** text\_encoders  
**Model File Name:** [llava\_llama3\_fp8\_scaled.safetensors](<https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged/tree/main/split_files/text_encoders>)  
**Model Size:** 9.09GB

---

**Model Name:** [Comfy-Org/qwen\_2.5\_vl\_fp16.safetensors](<https://huggingface.co/Comfy-Org/Omnigen2_ComfyUI_repackaged/tree/main/split_files/text_encoders>)  
**Base Model:** Not specified in registry  
**Model Card:** [Omnigen2\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Omnigen2_ComfyUI_repackaged>)  
**Model Type:** Clip  
**Model Base:** qwen-2.5  
**Model Path:** default  
**Model File Name:** [qwen\_2.5\_vl\_fp16.safetensors](<https://huggingface.co/Comfy-Org/Omnigen2_ComfyUI_repackaged/tree/main/split_files/text_encoders>)  
**Model Size:** 7.51GB

---

**Model Name:** [Comfy-Org/umt5\_xxl\_fp16.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/text_encoders>)  
**Base Model:** [UMT5 XXL](<https://huggingface.co/google/umt5-xxl>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.1\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged>)  
**Model Type:** Clip  
**Model Base:** umt5\_xxl  
**Model Path:** text\_encoders  
**Model File Name:** [umt5\_xxl\_fp16.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/text_encoders>)  
**Model Size:** 11.4GB

---

**Model Name:** [Comfy-Org/umt5\_xxl\_fp8\_e4m3fn\_scaled.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/text_encoders>)  
**Base Model:** [UMT5 XXL](<https://huggingface.co/google/umt5-xxl>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.1\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged>)  
**Model Type:** Clip  
**Model Base:** umt5\_xxl  
**Model Path:** text\_encoders  
**Model File Name:** [umt5\_xxl\_fp8\_e4m3fn\_scaled.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/text_encoders>)  
**Model Size:** 6.74GB

---

**Model Name:** [comfyanonymous/flux\_text\_encoders - t5xxl (fp16)](<https://huggingface.co/comfyanonymous/flux_text_encoders/tree/main>)  
**Base Model:** [T5](<https://huggingface.co/google/t5-v1_1-xxl>) (family reference; exact base not listed)  
**Model Card:** [flux\_text\_encoders](<https://huggingface.co/comfyanonymous/flux_text_encoders>)  
**Model Type:** Clip  
**Model Base:** T5  
**Model Path:** text\_encoders/t5  
**Model File Name:** [t5xxl\_fp16.safetensors](<https://huggingface.co/comfyanonymous/flux_text_encoders/tree/main>)  
**Model Size:** 9.79GB

---

**Model Name:** [comfyanonymous/flux\_text\_encoders - t5xxl (fp8\_e4m3fn)](<https://huggingface.co/comfyanonymous/flux_text_encoders/tree/main>)  
**Base Model:** [T5](<https://huggingface.co/google/t5-v1_1-xxl>) (family reference; exact base not listed)  
**Model Card:** [flux\_text\_encoders](<https://huggingface.co/comfyanonymous/flux_text_encoders>)  
**Model Type:** Clip  
**Model Base:** T5  
**Model Path:** text\_encoders/t5  
**Model File Name:** [t5xxl\_fp8\_e4m3fn.safetensors](<https://huggingface.co/comfyanonymous/flux_text_encoders/tree/main>)  
**Model Size:** 4.89GB

---

**Model Name:** [comfyanonymous/flux\_text\_encoders - t5xxl (fp8\_e4m3fn\_scaled)](<https://huggingface.co/comfyanonymous/flux_text_encoders/tree/main>)  
**Base Model:** [T5](<https://huggingface.co/google/t5-v1_1-xxl>) (family reference; exact base not listed)  
**Model Card:** [flux\_text\_encoders](<https://huggingface.co/comfyanonymous/flux_text_encoders>)  
**Model Type:** Clip  
**Model Base:** T5  
**Model Path:** text\_encoders/t5  
**Model File Name:** [t5xxl\_fp8\_e4m3fn\_scaled.safetensors](<https://huggingface.co/comfyanonymous/flux_text_encoders/tree/main>)  
**Model Size:** 5.16GB

---

**Model Name:** [google-t5/t5-base](<https://huggingface.co/google-t5/t5-base/tree/main>)  
**Base Model:** [T5 Base](<https://huggingface.co/google-t5/t5-base>) (family reference; exact base not listed)  
**Model Card:** [t5-base](<https://huggingface.co/google-t5/t5-base>)  
**Model Type:** Clip  
**Model Base:** T5 Base  
**Model Path:** text\_encoders/t5-base  
**Model File Name:** [model.safetensors](<https://huggingface.co/google-t5/t5-base/tree/main>)  
**Model Size:** 892MB

---

**Model Name:** [google-t5/t5-v1\_1-xxl\_encoderonly-fp16](<https://huggingface.co/mcmonkey/google_t5-v1_1-xxl_encoderonly/tree/main>)  
**Base Model:** [google/t5-v1\_1-xxl](<https://huggingface.co/google/t5-v1_1-xxl>)  
**Model Card:** [google\_t5-v1\_1-xxl\_encoderonly](<https://huggingface.co/mcmonkey/google_t5-v1_1-xxl_encoderonly>)  
**Model Type:** Clip  
**Model Base:** T5  
**Model Path:** text\_encoders/t5  
**Model File Name:** [google\_t5-v1\_1-xxl\_encoderonly-fp16.safetensors](<https://huggingface.co/mcmonkey/google_t5-v1_1-xxl_encoderonly/tree/main>)  
**Model Size:** 10.1GB

---

**Model Name:** [google-t5/t5-v1\_1-xxl\_encoderonly-fp8\_e4m3fn](<https://huggingface.co/mcmonkey/google_t5-v1_1-xxl_encoderonly/tree/main>)  
**Base Model:** [google/t5-v1\_1-xxl](<https://huggingface.co/google/t5-v1_1-xxl>)  
**Model Card:** [google\_t5-v1\_1-xxl\_encoderonly](<https://huggingface.co/mcmonkey/google_t5-v1_1-xxl_encoderonly>)  
**Model Type:** Clip  
**Model Base:** T5  
**Model Path:** text\_encoders/t5  
**Model File Name:** [google\_t5-v1\_1-xxl\_encoderonly-fp8\_e4m3fn.safetensors](<https://huggingface.co/mcmonkey/google_t5-v1_1-xxl_encoderonly/tree/main>)  
**Model Size:** 4.89GB

---

**Model Name:** [LTX-2.5 Gemma4 12B Text Encoder BF16](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/text_encoders>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.5](<https://huggingface.co/Lightricks/LTX-2.5>)  
**Model Type:** Clip  
**Model Base:** LTX-2.5  
**Model Path:** text\_encoders  
**Model File Name:** [gemma4-12b-with-proj-ltx-2.5-bf16.safetensors](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/text_encoders>)  
**Model Size:** 26.26GB

---

**Model Name:** [LTX-2.5 Gemma4 12B Text Encoder Comfy INT8](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/text_encoders>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.5](<https://huggingface.co/Lightricks/LTX-2.5>)  
**Model Type:** Clip  
**Model Base:** LTX-2.5  
**Model Path:** text\_encoders  
**Model File Name:** [gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/text_encoders>)  
**Model Size:** 15.37GB

---

**Model Name:** [Qwen 2.5 VL 7B Text Encoder](<https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/tree/main/split_files/text_encoders>)  
**Base Model:** [Qwen2.5-VL](<https://github.com/QwenLM/Qwen2.5-VL>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image\_ComfyUI](<https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI>)  
**Model Type:** Clip  
**Model Base:** Qwen-2.5-VL  
**Model Path:** text\_encoders/qwen  
**Model File Name:** [qwen\_2.5\_vl\_7b.safetensors](<https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/tree/main/split_files/text_encoders>)  
**Model Size:** 7.51GB

---

**Model Name:** [Qwen 2.5 VL 7B Text Encoder (fp8\_scaled)](<https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/tree/main/split_files/text_encoders>)  
**Base Model:** [Qwen2.5-VL](<https://github.com/QwenLM/Qwen2.5-VL>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image\_ComfyUI](<https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI>)  
**Model Type:** Clip  
**Model Base:** Qwen-2.5-VL  
**Model Path:** text\_encoders/qwen  
**Model File Name:** [qwen\_2.5\_vl\_7b\_fp8\_scaled.safetensors](<https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/tree/main/split_files/text_encoders>)  
**Model Size:** 3.75GB

---

**Model Name:** [stabilityai/Stable Cascade: text\_encoder (CLIP)](<https://huggingface.co/stabilityai/stable-cascade/tree/main/text_encoder>)  
**Base Model:** [Stable Cascade](<https://huggingface.co/stabilityai/stable-cascade>) (family reference; exact base not listed)  
**Model Card:** [stable-cascade](<https://huggingface.co/stabilityai/stable-cascade>)  
**Model Type:** Clip  
**Model Base:** Stable Cascade  
**Model Path:** text\_encoders/Stable-Cascade  
**Model File Name:** [model.safetensors](<https://huggingface.co/stabilityai/stable-cascade/tree/main/text_encoder>)  
**Model Size:** 1.39GB

---

**Model Name:** [ViT-L-14-TEXT-detail-improved-hiT-GmP-HF.safetensors \[Long CLIP L\]](<https://huggingface.co/zer0int/CLIP-GmP-ViT-L-14/tree/main>)  
**Base Model:** [CLIP](<https://github.com/openai/CLIP>) (family reference; exact base not listed)  
**Model Card:** [zer0int](<https://huggingface.co/zer0int>)  
**Model Type:** Clip  
**Model Base:** CLIP  
**Model Path:** text\_encoders/long\_clip  
**Model File Name:** [ViT-L-14-TEXT-detail-improved-hiT-GmP-HF.safetensors](<https://huggingface.co/zer0int/CLIP-GmP-ViT-L-14/tree/main>)  
**Model Size:** 931MB

---

**Model Name:** [ViT-L-14-TEXT-detail-improved-hiT-GmP-HF.safetensors \[Long CLIP L\]](<https://huggingface.co/zer0int/CLIP-GmP-ViT-L-14/tree/main>)  
**Base Model:** [CLIP](<https://github.com/openai/CLIP>) (family reference; exact base not listed)  
**Model Card:** [zer0int](<https://huggingface.co/zer0int>)  
**Model Type:** Clip  
**Model Base:** CLIP  
**Model Path:** text\_encoders/long\_clip  
**Model File Name:** [ViT-L-14-TEXT-detail-improved-hiT-GmP-TE-only-HF.safetensors](<https://huggingface.co/zer0int/CLIP-GmP-ViT-L-14/tree/main>)  
**Model Size:** 323MB

---

## CLIP Vision

**Model Name:** [CLIPVision model (IP-Adapter) CLIP-ViT-bigG-14-laion2B-39B-b160k](<https://huggingface.co/h94/IP-Adapter/tree/main/sdxl_models/image_encoder>)  
**Base Model:** Not specified in registry  
**Model Card:** [IP-Adapter](<https://huggingface.co/h94/IP-Adapter>)  
**Model Type:** CLIP Vision  
**Model Base:** ViT-G  
**Model Path:** clip\_vision  
**Model File Name:** [CLIP-ViT-bigG-14-laion2B-39B-b160k.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/sdxl_models/image_encoder>)  
**Model Size:** 3.69GB

---

**Model Name:** [CLIPVision model (IP-Adapter) CLIP-ViT-H-14-laion2B-s32B-b79K](<https://huggingface.co/h94/IP-Adapter/tree/main/models/image_encoder>)  
**Base Model:** Not specified in registry  
**Model Card:** [IP-Adapter](<https://huggingface.co/h94/IP-Adapter>)  
**Model Type:** CLIP Vision  
**Model Base:** ViT-H  
**Model Path:** clip\_vision  
**Model File Name:** [CLIP-ViT-H-14-laion2B-s32B-b79K.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/models/image_encoder>)  
**Model Size:** 2.53GB

---

**Model Name:** [CLIPVision model (Kwai-Kolors/Kolors-IP-Adapter-Plus/clip-vit-large)](<https://huggingface.co/Kwai-Kolors/Kolors-IP-Adapter-Plus/tree/main/image_encoder>)  
**Base Model:** Not specified in registry  
**Model Card:** [Kolors-IP-Adapter-Plus](<https://huggingface.co/Kwai-Kolors/Kolors-IP-Adapter-Plus>)  
**Model Type:** CLIP Vision  
**Model Base:** ViT-L  
**Model Path:** clip\_vision  
**Model File Name:** [clip-vit-large-patch14-336.bin](<https://huggingface.co/Kwai-Kolors/Kolors-IP-Adapter-Plus/tree/main/image_encoder>)  
**Model Size:** 1.71GB

---

**Model Name:** [CLIPVision model (openai/clip-vit-large)](<https://huggingface.co/openai/clip-vit-large-patch14/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [clip-vit-large-patch14](<https://huggingface.co/openai/clip-vit-large-patch14>)  
**Model Type:** CLIP Vision  
**Model Base:** ViT-L  
**Model Path:** clip\_vision  
**Model File Name:** [clip-vit-large-patch14.safetensors](<https://huggingface.co/openai/clip-vit-large-patch14/tree/main>)  
**Model Size:** 1.71GB

---

**Model Name:** [CLIPVision model (stabilityai/clip\_vision\_g)](<https://huggingface.co/stabilityai/control-lora/tree/main/revision>)  
**Base Model:** Not specified in registry  
**Model Card:** [control-lora](<https://huggingface.co/stabilityai/control-lora>)  
**Model Type:** CLIP Vision  
**Model Base:** ViT-G  
**Model Path:** clip\_vision  
**Model File Name:** [clip\_vision\_g.safetensors](<https://huggingface.co/stabilityai/control-lora/tree/main/revision>)  
**Model Size:** 3.69GB

---

**Model Name:** [Comfy-Org/clip\_vision\_h.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/clip_vision>)  
**Base Model:** Not specified in registry  
**Model Card:** [Wan\_2.1\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged>)  
**Model Type:** CLIP Vision  
**Model Base:** clip\_vision\_h  
**Model Path:** clip\_vision  
**Model File Name:** [clip\_vision\_h.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/clip_vision>)  
**Model Size:** 1.26GB

---

**Model Name:** [Comfy-Org/llava\_llama3\_vision.safetensors](<https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged/tree/main/split_files/clip_vision>)  
**Base Model:** Not specified in registry  
**Model Card:** [HunyuanVideo\_repackaged](<https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged>)  
**Model Type:** CLIP Vision  
**Model Base:** LLaVA-Llama-3  
**Model Path:** text\_encoders  
**Model File Name:** [llava\_llama3\_vision.safetensors](<https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged/tree/main/split_files/clip_vision>)  
**Model Size:** 649MB

---

**Model Name:** [Comfy-Org/sigclip\_vision\_384 (patch14\_384)](<https://huggingface.co/Comfy-Org/sigclip_vision_384/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [sigclip\_vision\_384](<https://huggingface.co/Comfy-Org/sigclip_vision_384/tree/main>)  
**Model Type:** CLIP Vision  
**Model Base:** sigclip  
**Model Path:** clip\_vision  
**Model File Name:** [sigclip\_vision\_patch14\_384.safetensors](<https://huggingface.co/Comfy-Org/sigclip_vision_384/tree/main>)  
**Model Size:** 857MB

---

## VAE

**Model Name:** [Comfy-Org/hunyuan\_video\_vae\_bf16.safetensors](<https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged/tree/main/split_files/vae>)  
**Base Model:** [HunyuanVideo](<https://github.com/Tencent-Hunyuan/HunyuanVideo>) (family reference; exact base not listed)  
**Model Card:** [HunyuanVideo\_repackaged](<https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged>)  
**Model Type:** VAE  
**Model Base:** Hunyuan Video  
**Model Path:** default  
**Model File Name:** [hunyuan\_video\_vae\_bf16.safetensors](<https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged/tree/main/split_files/vae>)  
**Model Size:** 493MB

---

**Model Name:** [Comfy-Org/Wan2.1 VAE](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/vae>)  
**Base Model:** [Wan2.1](<https://github.com/Wan-Video/Wan2.1>) (family reference; exact base not listed)  
**Model Card:** [Wan\_2.1\_ComfyUI\_repackaged](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged>)  
**Model Type:** VAE  
**Model Base:** Wan2.1  
**Model Path:** vae  
**Model File Name:** [wan\_2.1\_vae.safetensors](<https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/vae>)  
**Model Size:** 254MB

---

**Model Name:** [comfyanonymous/cosmos\_cv8x8x8\_1.0.safetensors](<https://huggingface.co/comfyanonymous/cosmos_1.0_text_encoder_and_VAE_ComfyUI/tree/main/vae>)  
**Base Model:** Not specified in registry  
**Model Card:** [cosmos\_1.0\_text\_encoder\_and\_VAE\_ComfyUI](<https://huggingface.co/comfyanonymous/cosmos_1.0_text_encoder_and_VAE_ComfyUI/tree/main>)  
**Model Type:** VAE  
**Model Base:** Cosmos-1.0  
**Model Path:** default  
**Model File Name:** [cosmos\_cv8x8x8\_1.0.safetensors](<https://huggingface.co/comfyanonymous/cosmos_1.0_text_encoder_and_VAE_ComfyUI/tree/main/vae>)  
**Model Size:** 211MB

---

**Model Name:** [FLUX.1 VAE model](<https://huggingface.co/black-forest-labs/FLUX.1-schnell/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-schnell](<https://huggingface.co/black-forest-labs/FLUX.1-schnell>)  
**Model Type:** VAE  
**Model Base:** FLUX.1  
**Model Path:** vae/FLUX1  
**Model File Name:** [ae.safetensors](<https://huggingface.co/black-forest-labs/FLUX.1-schnell/tree/main>)  
**Model Size:** 335MB

---

**Model Name:** [kl-f8-anime2](<https://huggingface.co/hakurei/waifu-diffusion-v1-4/tree/main/vae>)  
**Base Model:** [Stable Diffusion 2.1](<https://huggingface.co/stabilityai/stable-diffusion-2-1>) (family reference; exact base not listed)  
**Model Card:** [waifu-diffusion-v1-4](<https://huggingface.co/hakurei/waifu-diffusion-v1-4>)  
**Model Type:** VAE  
**Model Base:** SD2.1  
**Model Path:** vae/SD2.1  
**Model File Name:** [kl-f8-anime2.ckpt](<https://huggingface.co/hakurei/waifu-diffusion-v1-4/tree/main/vae>)  
**Model Size:** 404.7MB

---

**Model Name:** [kolors/vae/diffusion\_pytorch\_model.fp16.safetensors](<https://huggingface.co/Kwai-Kolors/Kolors/tree/main/vae>)  
**Base Model:** [Kolors](<https://github.com/Kwai-Kolors/Kolors>) (family reference; exact base not listed)  
**Model Card:** [Kolors](<https://huggingface.co/Kwai-Kolors/Kolors>)  
**Model Type:** VAE  
**Model Base:** Kolors  
**Model Path:** vae/kolors  
**Model File Name:** [diffusion\_pytorch\_model.fp16.safetensors](<https://huggingface.co/Kwai-Kolors/Kolors/tree/main/vae>)  
**Model Size:** 167MB

---

**Model Name:** [kolors/vae/diffusion\_pytorch\_model.safetensors](<https://huggingface.co/Kwai-Kolors/Kolors/tree/main/vae>)  
**Base Model:** [Kolors](<https://github.com/Kwai-Kolors/Kolors>) (family reference; exact base not listed)  
**Model Card:** [Kolors](<https://huggingface.co/Kwai-Kolors/Kolors>)  
**Model Type:** VAE  
**Model Base:** Kolors  
**Model Path:** vae/kolors  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/Kwai-Kolors/Kolors/tree/main/vae>)  
**Model Size:** 335MB

---

**Model Name:** [LTX-2.5 Audio VAE BF16](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/vae>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.5](<https://huggingface.co/Lightricks/LTX-2.5>)  
**Model Type:** VAE  
**Model Base:** LTX-2.5  
**Model Path:** vae  
**Model File Name:** [ltx-2.5-audio-vae-bf16.safetensors](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/vae>)  
**Model Size:** 0.36GB

---

**Model Name:** [LTX-2.5 Video VAE BF16](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/vae>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.5](<https://huggingface.co/Lightricks/LTX-2.5>)  
**Model Type:** VAE  
**Model Base:** LTX-2.5  
**Model Path:** vae  
**Model File Name:** [ltx-2.5-video-vae-bf16.safetensors](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/vae>)  
**Model Size:** 1.47GB

---

**Model Name:** [LTX-2.5 Video VAE Conv BF16](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/vae>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.5](<https://huggingface.co/Lightricks/LTX-2.5>)  
**Model Type:** VAE  
**Model Base:** LTX-2.5  
**Model Path:** vae  
**Model File Name:** [ltx-2.5-video-vae-conv-bf16.safetensors](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/vae>)  
**Model Size:** 1.45GB

---

**Model Name:** [OpenAI Consistency Decoder](<https://github.com/openai/consistencydecoder>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [openai/consistencydecoder](<https://github.com/openai/consistencydecoder>)  
**Model Type:** VAE  
**Model Base:** SD1.5  
**Model Path:** vae/SD1.5/openai\_consistency\_decoder  
**Model File Name:** [decoder.pt](<https://openaipublic.azureedge.net/diff-vae/c9cebd3132dd9c42936d803e33424145a748843c8f716c0814838bdc8a2fe7cb/decoder.pt>)  
**Model Size:** 2.49GB

---

**Model Name:** [orangemix.vae](<https://huggingface.co/WarriorMama777/OrangeMixs/tree/main/VAEs>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [OrangeMixs](<https://huggingface.co/WarriorMama777/OrangeMixs>)  
**Model Type:** VAE  
**Model Base:** SD1.5  
**Model Path:** vae/SD1.5  
**Model File Name:** [orangemix.vae.pt](<https://huggingface.co/WarriorMama777/OrangeMixs/tree/main/VAEs>)  
**Model Size:** 822.8MB

---

**Model Name:** [Qwen-Image VAE](<https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/tree/main/split_files/vae>)  
**Base Model:** [Qwen-Image](<https://huggingface.co/Qwen/Qwen-Image>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image\_ComfyUI](<https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI>)  
**Model Type:** VAE  
**Model Base:** Qwen-Image  
**Model Path:** vae/qwen-image  
**Model File Name:** [qwen\_image\_vae.safetensors](<https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/tree/main/split_files/vae>)  
**Model Size:** 335MB

---

**Model Name:** [sdxl\_vae.safetensors](<https://huggingface.co/stabilityai/sdxl-vae/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [sdxl-vae](<https://huggingface.co/stabilityai/sdxl-vae>)  
**Model Type:** VAE  
**Model Base:** SDXL  
**Model Path:** vae/SDXL  
**Model File Name:** [sdxl\_vae.safetensors](<https://huggingface.co/stabilityai/sdxl-vae/tree/main>)  
**Model Size:** 334.6MB

---

**Model Name:** [stabilityai/Stable Cascade: effnet\_encoder.safetensors (VAE)](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Base Model:** [Stable Cascade](<https://huggingface.co/stabilityai/stable-cascade>) (family reference; exact base not listed)  
**Model Card:** [stable-cascade](<https://huggingface.co/stabilityai/stable-cascade>)  
**Model Type:** VAE  
**Model Base:** Stable Cascade  
**Model Path:** vae/Stable-Cascade  
**Model File Name:** [effnet\_encoder.safetensors](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Model Size:** 81.5MB

---

**Model Name:** [stabilityai/Stable Cascade: stage\_a.safetensors (VAE)](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Base Model:** [Stable Cascade](<https://huggingface.co/stabilityai/stable-cascade>) (family reference; exact base not listed)  
**Model Card:** [stable-cascade](<https://huggingface.co/stabilityai/stable-cascade>)  
**Model Type:** VAE  
**Model Base:** Stable Cascade  
**Model Path:** vae/Stable-Cascade  
**Model File Name:** [stage\_a.safetensors](<https://huggingface.co/stabilityai/stable-cascade/tree/main>)  
**Model Size:** 73.7MB

---

**Model Name:** [vae-ft-mse-840000-ema-pruned](<https://huggingface.co/stabilityai/sd-vae-ft-mse-original/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [sd-vae-ft-mse-original](<https://huggingface.co/stabilityai/sd-vae-ft-mse-original>)  
**Model Type:** VAE  
**Model Base:** SD1.5  
**Model Path:** vae/SD1.5  
**Model File Name:** [vae-ft-mse-840000-ema-pruned.safetensors](<https://huggingface.co/stabilityai/sd-vae-ft-mse-original/tree/main>)  
**Model Size:** 334.6MB

---

## LoRA

**Model Name:** [animatediff/v3\_sd15\_adapter.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [animatediff](<https://huggingface.co/guoyww/animatediff>)  
**Model Type:** LoRA  
**Model Base:** SD1.x  
**Model Path:** loras/SD1.5/animatediff  
**Model File Name:** [v3\_sd15\_adapter.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Model Size:** 102.1MB

---

**Model Name:** [DMD2 LoRA (4steps)](<https://huggingface.co/tianweiy/DMD2/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [DMD2](<https://huggingface.co/tianweiy/DMD2>)  
**Model Type:** LoRA  
**Model Base:** SDXL  
**Model Path:** loras/DMD2  
**Model File Name:** [dmd2\_sdxl\_4step\_lora.safetensors](<https://huggingface.co/tianweiy/DMD2/tree/main>)  
**Model Size:** 787MB

---

**Model Name:** [DMD2 LoRA (4steps/fp16)](<https://huggingface.co/tianweiy/DMD2/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [DMD2](<https://huggingface.co/tianweiy/DMD2>)  
**Model Type:** LoRA  
**Model Base:** SDXL  
**Model Path:** loras/DMD2  
**Model File Name:** [dmd2\_sdxl\_4step\_lora\_fp16.safetensors](<https://huggingface.co/tianweiy/DMD2/tree/main>)  
**Model Size:** 394MB

---

**Model Name:** [Hyper-SD CFG LoRA (12steps) - SD1.5](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [Hyper-SD](<https://huggingface.co/ByteDance/Hyper-SD>)  
**Model Type:** LoRA  
**Model Base:** SD1.5  
**Model Path:** loras/HyperSD/SD15  
**Model File Name:** [Hyper-SD15-12steps-CFG-lora.safetensors](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Model Size:** 269MB

---

**Model Name:** [Hyper-SD CFG LoRA (12steps) - SDXL](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [Hyper-SD](<https://huggingface.co/ByteDance/Hyper-SD>)  
**Model Type:** LoRA  
**Model Base:** SDXL  
**Model Path:** loras/HyperSD/SDXL  
**Model File Name:** [Hyper-SDXL-12steps-CFG-lora.safetensors](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Model Size:** 787MB

---

**Model Name:** [Hyper-SD CFG LoRA (16steps) - SD3](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Base Model:** [Stable Diffusion 3](<https://huggingface.co/stabilityai/stable-diffusion-3-medium>) (family reference; exact base not listed)  
**Model Card:** [Hyper-SD](<https://huggingface.co/ByteDance/Hyper-SD>)  
**Model Type:** LoRA  
**Model Base:** SD3  
**Model Path:** loras/HyperSD/SD3  
**Model File Name:** [Hyper-SD3-16steps-CFG-lora.safetensors](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Model Size:** 472MB

---

**Model Name:** [Hyper-SD CFG LoRA (4steps) - SD3](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Base Model:** [Stable Diffusion 3](<https://huggingface.co/stabilityai/stable-diffusion-3-medium>) (family reference; exact base not listed)  
**Model Card:** [Hyper-SD](<https://huggingface.co/ByteDance/Hyper-SD>)  
**Model Type:** LoRA  
**Model Base:** SD3  
**Model Path:** loras/HyperSD/SD3  
**Model File Name:** [Hyper-SD3-4steps-CFG-lora.safetensors](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Model Size:** 472MB

---

**Model Name:** [Hyper-SD CFG LoRA (8steps) - SD1.5](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [Hyper-SD](<https://huggingface.co/ByteDance/Hyper-SD>)  
**Model Type:** LoRA  
**Model Base:** SD1.5  
**Model Path:** loras/HyperSD/SD15  
**Model File Name:** [Hyper-SD15-8steps-CFG-lora.safetensors](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Model Size:** 269MB

---

**Model Name:** [Hyper-SD CFG LoRA (8steps) - SD3](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Base Model:** [Stable Diffusion 3](<https://huggingface.co/stabilityai/stable-diffusion-3-medium>) (family reference; exact base not listed)  
**Model Card:** [Hyper-SD](<https://huggingface.co/ByteDance/Hyper-SD>)  
**Model Type:** LoRA  
**Model Base:** SD3  
**Model Path:** loras/HyperSD/SD3  
**Model File Name:** [Hyper-SD3-8steps-CFG-lora.safetensors](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Model Size:** 472MB

---

**Model Name:** [Hyper-SD CFG LoRA (8steps) - SDXL](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [Hyper-SD](<https://huggingface.co/ByteDance/Hyper-SD>)  
**Model Type:** LoRA  
**Model Base:** SDXL  
**Model Path:** loras/HyperSD/SDXL  
**Model File Name:** [Hyper-SDXL-8steps-CFG-lora.safetensors](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Model Size:** 787MB

---

**Model Name:** [Hyper-SD LoRA (16steps) - FLUX.1 \[Dev\]](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [Hyper-SD](<https://huggingface.co/ByteDance/Hyper-SD>)  
**Model Type:** LoRA  
**Model Base:** FLUX.1  
**Model Path:** loras/HyperSD/FLUX.1  
**Model File Name:** [Hyper-FLUX.1-dev-16steps-lora.safetensors](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Model Size:** 1.39GB

---

**Model Name:** [Hyper-SD LoRA (1step) - SD1.5](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [Hyper-SD](<https://huggingface.co/ByteDance/Hyper-SD>)  
**Model Type:** LoRA  
**Model Base:** SD1.5  
**Model Path:** loras/HyperSD/SD15  
**Model File Name:** [Hyper-SD15-1step-lora.safetensors](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Model Size:** 269MB

---

**Model Name:** [Hyper-SD LoRA (1step) - SDXL](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [Hyper-SD](<https://huggingface.co/ByteDance/Hyper-SD>)  
**Model Type:** LoRA  
**Model Base:** SDXL  
**Model Path:** loras/HyperSD/SDXL  
**Model File Name:** [Hyper-SDXL-1step-lora.safetensors](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Model Size:** 787MB

---

**Model Name:** [Hyper-SD LoRA (2steps) - SD1.5](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [Hyper-SD](<https://huggingface.co/ByteDance/Hyper-SD>)  
**Model Type:** LoRA  
**Model Base:** SD1.5  
**Model Path:** loras/HyperSD/SD15  
**Model File Name:** [Hyper-SD15-2steps-lora.safetensors](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Model Size:** 269MB

---

**Model Name:** [Hyper-SD LoRA (2steps) - SDXL](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [Hyper-SD](<https://huggingface.co/ByteDance/Hyper-SD>)  
**Model Type:** LoRA  
**Model Base:** SDXL  
**Model Path:** loras/HyperSD/SDXL  
**Model File Name:** [Hyper-SDXL-2steps-lora.safetensors](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Model Size:** 787MB

---

**Model Name:** [Hyper-SD LoRA (4steps) - SD1.5](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [Hyper-SD](<https://huggingface.co/ByteDance/Hyper-SD>)  
**Model Type:** LoRA  
**Model Base:** SD1.5  
**Model Path:** loras/HyperSD/SD15  
**Model File Name:** [Hyper-SD15-4steps-lora.safetensors](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Model Size:** 269MB

---

**Model Name:** [Hyper-SD LoRA (4steps) - SDXL](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [Hyper-SD](<https://huggingface.co/ByteDance/Hyper-SD>)  
**Model Type:** LoRA  
**Model Base:** SDXL  
**Model Path:** loras/HyperSD/SDXL  
**Model File Name:** [Hyper-SDXL-4steps-lora.safetensors](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Model Size:** 787MB

---

**Model Name:** [Hyper-SD LoRA (8steps) - FLUX.1 \[Dev\]](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [Hyper-SD](<https://huggingface.co/ByteDance/Hyper-SD>)  
**Model Type:** LoRA  
**Model Base:** FLUX.1  
**Model Path:** loras/HyperSD/FLUX.1  
**Model File Name:** [Hyper-FLUX.1-dev-8steps-lora.safetensors](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Model Size:** 1.39GB

---

**Model Name:** [Hyper-SD LoRA (8steps) - SD1.5](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [Hyper-SD](<https://huggingface.co/ByteDance/Hyper-SD>)  
**Model Type:** LoRA  
**Model Base:** SD1.5  
**Model Path:** loras/HyperSD/SD15  
**Model File Name:** [Hyper-SD15-8steps-lora.safetensors](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Model Size:** 269MB

---

**Model Name:** [Hyper-SD LoRA (8steps) - SDXL](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [Hyper-SD](<https://huggingface.co/ByteDance/Hyper-SD>)  
**Model Type:** LoRA  
**Model Base:** SDXL  
**Model Path:** loras/HyperSD/SDXL  
**Model File Name:** [Hyper-SDXL-8steps-lora.safetensors](<https://huggingface.co/ByteDance/Hyper-SD/tree/main>)  
**Model Size:** 787MB

---

**Model Name:** [ip-adapter-faceid-plus\_sd15\_lora.safetensors \[DEPRECATED\]](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter-FaceID](<https://huggingface.co/h94/IP-Adapter-FaceID>)  
**Model Type:** LoRA  
**Model Base:** SD1.5  
**Model Path:** loras/ipadapter  
**Model File Name:** [ip-adapter-faceid-plus\_sd15\_lora.safetensors](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Model Size:** 51.1MB

---

**Model Name:** [ip-adapter-faceid-plusv2\_sd15\_lora.safetensors](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter-FaceID](<https://huggingface.co/h94/IP-Adapter-FaceID>)  
**Model Type:** LoRA  
**Model Base:** SD1.5  
**Model Path:** loras/ipadapter  
**Model File Name:** [ip-adapter-faceid-plusv2\_sd15\_lora.safetensors](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Model Size:** 51.1MB

---

**Model Name:** [ip-adapter-faceid-plusv2\_sdxl\_lora.safetensors](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter-FaceID](<https://huggingface.co/h94/IP-Adapter-FaceID>)  
**Model Type:** LoRA  
**Model Base:** SDXL  
**Model Path:** loras/ipadapter  
**Model File Name:** [ip-adapter-faceid-plusv2\_sdxl\_lora.safetensors](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Model Size:** 371.8MB

---

**Model Name:** [ip-adapter-faceid\_sd15\_lora.safetensors](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter-FaceID](<https://huggingface.co/h94/IP-Adapter-FaceID>)  
**Model Type:** LoRA  
**Model Base:** SD1.5  
**Model Path:** loras/ipadapter  
**Model File Name:** [ip-adapter-faceid\_sd15\_lora.safetensors](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Model Size:** 51.1MB

---

**Model Name:** [ip-adapter-faceid\_sdxl\_lora.safetensors](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter-FaceID](<https://huggingface.co/h94/IP-Adapter-FaceID>)  
**Model Type:** LoRA  
**Model Base:** SDXL  
**Model Path:** loras/ipadapter  
**Model File Name:** [ip-adapter-faceid\_sdxl\_lora.safetensors](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Model Size:** 371.8MB

---

**Model Name:** [LCM LoRA SD1.5](<https://huggingface.co/latent-consistency/lcm-lora-sdv1-5/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [lcm-lora-sdv1-5](<https://huggingface.co/latent-consistency/lcm-lora-sdv1-5>)  
**Model Type:** LoRA  
**Model Base:** SD1.5  
**Model Path:** loras/SD1.5/lcm  
**Model File Name:** [pytorch\_lora\_weights.safetensors](<https://huggingface.co/latent-consistency/lcm-lora-sdv1-5/tree/main>)  
**Model Size:** 134.6MB

---

**Model Name:** [LCM LoRA SDXL](<https://huggingface.co/latent-consistency/lcm-lora-sdxl/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [lcm-lora-sdxl](<https://huggingface.co/latent-consistency/lcm-lora-sdxl>)  
**Model Type:** LoRA  
**Model Base:** SDXL  
**Model Path:** loras/SDXL/lcm  
**Model File Name:** [pytorch\_lora\_weights.safetensors](<https://huggingface.co/latent-consistency/lcm-lora-sdxl/tree/main>)  
**Model Size:** 393.9MB

---

**Model Name:** [LCM LoRA SSD-1B](<https://huggingface.co/latent-consistency/lcm-lora-ssd-1b/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [lcm-lora-ssd-1b](<https://huggingface.co/latent-consistency/lcm-lora-ssd-1b>)  
**Model Type:** LoRA  
**Model Base:** SSD-1B  
**Model Path:** loras/SSD-1B/lcm  
**Model File Name:** [pytorch\_lora\_weights.safetensors](<https://huggingface.co/latent-consistency/lcm-lora-ssd-1b/tree/main>)  
**Model Size:** 210.0MB

---

**Model Name:** [LTX-2 19B Distilled LoRA](<https://huggingface.co/Lightricks/LTX-2/tree/main>)  
**Base Model:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>) (family reference; exact base not listed)  
**Model Card:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>)  
**Model Type:** LoRA  
**Model Base:** LTX-2  
**Model Path:** loras  
**Model File Name:** [ltx-2-19b-distilled-lora-384.safetensors](<https://huggingface.co/Lightricks/LTX-2/tree/main>)  
**Model Size:** 7.67GB

---

**Model Name:** [LTX-2 19B IC LoRA - Canny Control](<https://huggingface.co/Lightricks/LTX-2-19b-IC-LoRA-Canny-Control/tree/main>)  
**Base Model:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>) (family reference; exact base not listed)  
**Model Card:** [LTX-2-19b-IC-LoRA-Canny-Control](<https://huggingface.co/Lightricks/LTX-2-19b-IC-LoRA-Canny-Control>)  
**Model Type:** LoRA  
**Model Base:** LTX-2  
**Model Path:** loras/LTX-2  
**Model File Name:** [ltx-2-19b-ic-lora-canny-control.safetensors](<https://huggingface.co/Lightricks/LTX-2-19b-IC-LoRA-Canny-Control/tree/main>)  
**Model Size:** 654MB

---

**Model Name:** [LTX-2 19B IC LoRA - Depth Control](<https://huggingface.co/Lightricks/LTX-2-19b-IC-LoRA-Depth-Control/tree/main>)  
**Base Model:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>) (family reference; exact base not listed)  
**Model Card:** [LTX-2-19b-IC-LoRA-Depth-Control](<https://huggingface.co/Lightricks/LTX-2-19b-IC-LoRA-Depth-Control>)  
**Model Type:** LoRA  
**Model Base:** LTX-2  
**Model Path:** loras/LTX-2  
**Model File Name:** [ltx-2-19b-ic-lora-depth-control.safetensors](<https://huggingface.co/Lightricks/LTX-2-19b-IC-LoRA-Depth-Control/tree/main>)  
**Model Size:** 654MB

---

**Model Name:** [LTX-2 19B IC LoRA - Detailer](<https://huggingface.co/Lightricks/LTX-2-19b-IC-LoRA-Detailer/tree/main>)  
**Base Model:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>) (family reference; exact base not listed)  
**Model Card:** [LTX-2-19b-IC-LoRA-Detailer](<https://huggingface.co/Lightricks/LTX-2-19b-IC-LoRA-Detailer>)  
**Model Type:** LoRA  
**Model Base:** LTX-2  
**Model Path:** loras/LTX-2  
**Model File Name:** [ltx-2-19b-ic-lora-detailer.safetensors](<https://huggingface.co/Lightricks/LTX-2-19b-IC-LoRA-Detailer/tree/main>)  
**Model Size:** 2.62GB

---

**Model Name:** [LTX-2 19B IC LoRA - Pose Control](<https://huggingface.co/Lightricks/LTX-2-19b-IC-LoRA-Pose-Control/tree/main>)  
**Base Model:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>) (family reference; exact base not listed)  
**Model Card:** [LTX-2-19b-IC-LoRA-Pose-Control](<https://huggingface.co/Lightricks/LTX-2-19b-IC-LoRA-Pose-Control>)  
**Model Type:** LoRA  
**Model Base:** LTX-2  
**Model Path:** loras/LTX-2  
**Model File Name:** [ltx-2-19b-ic-lora-pose-control.safetensors](<https://huggingface.co/Lightricks/LTX-2-19b-IC-LoRA-Pose-Control/tree/main>)  
**Model Size:** 654MB

---

**Model Name:** [LTX-2 19B LoRA - Camera Control Dolly In](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Dolly-In/tree/main>)  
**Base Model:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>) (family reference; exact base not listed)  
**Model Card:** [LTX-2-19b-LoRA-Camera-Control-Dolly-In](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Dolly-In>)  
**Model Type:** LoRA  
**Model Base:** LTX-2  
**Model Path:** loras/LTX-2  
**Model File Name:** [ltx-2-19b-lora-camera-control-dolly-in.safetensors](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Dolly-In/tree/main>)  
**Model Size:** 327MB

---

**Model Name:** [LTX-2 19B LoRA - Camera Control Dolly Left](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Dolly-Left/tree/main>)  
**Base Model:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>) (family reference; exact base not listed)  
**Model Card:** [LTX-2-19b-LoRA-Camera-Control-Dolly-Left](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Dolly-Left>)  
**Model Type:** LoRA  
**Model Base:** LTX-2  
**Model Path:** loras/LTX-2  
**Model File Name:** [ltx-2-19b-lora-camera-control-dolly-left.safetensors](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Dolly-Left/tree/main>)  
**Model Size:** 327MB

---

**Model Name:** [LTX-2 19B LoRA - Camera Control Dolly Out](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Dolly-Out/tree/main>)  
**Base Model:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>) (family reference; exact base not listed)  
**Model Card:** [LTX-2-19b-LoRA-Camera-Control-Dolly-Out](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Dolly-Out>)  
**Model Type:** LoRA  
**Model Base:** LTX-2  
**Model Path:** loras/LTX-2  
**Model File Name:** [ltx-2-19b-lora-camera-control-dolly-out.safetensors](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Dolly-Out/tree/main>)  
**Model Size:** 327MB

---

**Model Name:** [LTX-2 19B LoRA - Camera Control Dolly Right](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Dolly-Right/tree/main>)  
**Base Model:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>) (family reference; exact base not listed)  
**Model Card:** [LTX-2-19b-LoRA-Camera-Control-Dolly-Right](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Dolly-Right>)  
**Model Type:** LoRA  
**Model Base:** LTX-2  
**Model Path:** loras/LTX-2  
**Model File Name:** [ltx-2-19b-lora-camera-control-dolly-right.safetensors](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Dolly-Right/tree/main>)  
**Model Size:** 327MB

---

**Model Name:** [LTX-2 19B LoRA - Camera Control Jib Down](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Jib-Down/tree/main>)  
**Base Model:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>) (family reference; exact base not listed)  
**Model Card:** [LTX-2-19b-LoRA-Camera-Control-Jib-Down](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Jib-Down>)  
**Model Type:** LoRA  
**Model Base:** LTX-2  
**Model Path:** loras/LTX-2  
**Model File Name:** [ltx-2-19b-lora-camera-control-jib-down.safetensors](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Jib-Down/tree/main>)  
**Model Size:** 2.21GB

---

**Model Name:** [LTX-2 19B LoRA - Camera Control Jib Up](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Jib-Up/tree/main>)  
**Base Model:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>) (family reference; exact base not listed)  
**Model Card:** [LTX-2-19b-LoRA-Camera-Control-Jib-Up](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Jib-Up>)  
**Model Type:** LoRA  
**Model Base:** LTX-2  
**Model Path:** loras/LTX-2  
**Model File Name:** [ltx-2-19b-lora-camera-control-jib-up.safetensors](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Jib-Up/tree/main>)  
**Model Size:** 2.21GB

---

**Model Name:** [LTX-2 19B LoRA - Camera Control Static](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Static/tree/main>)  
**Base Model:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>) (family reference; exact base not listed)  
**Model Card:** [LTX-2-19b-LoRA-Camera-Control-Static](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Static>)  
**Model Type:** LoRA  
**Model Base:** LTX-2  
**Model Path:** loras/LTX-2  
**Model File Name:** [ltx-2-19b-lora-camera-control-static.safetensors](<https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Static/tree/main>)  
**Model Size:** 2.21GB

---

**Model Name:** [LTX-2.3 22B Distilled LoRA 1.1](<https://huggingface.co/Lightricks/LTX-2.3/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3](<https://huggingface.co/Lightricks/LTX-2.3>)  
**Model Type:** LoRA  
**Model Base:** LTX-2.3  
**Model Path:** loras/ltxv/ltx2  
**Model File Name:** [ltx-2.3-22b-distilled-lora-384-1.1.safetensors](<https://huggingface.co/Lightricks/LTX-2.3/tree/main>)  
**Model Size:** 7.08GB

---

**Model Name:** [LTX-2.3 22B IC-LoRA Clean Plate](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Clean-Plate/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3-22b-IC-LoRA-Clean-Plate](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Clean-Plate>)  
**Model Type:** LoRA  
**Model Base:** LTX-2.3  
**Model Path:** loras/ltxv/ltx2  
**Model File Name:** [ltx-2.3-22b-ic-lora-clean-plate-1.0.safetensors](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Clean-Plate/tree/main>)  
**Model Size:** 0.33GB

---

**Model Name:** [LTX-2.3 22B IC-LoRA Colorization](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Colorization/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3-22b-IC-LoRA-Colorization](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Colorization>)  
**Model Type:** LoRA  
**Model Base:** LTX-2.3  
**Model Path:** loras/ltxv/ltx2  
**Model File Name:** [ltx-2.3-22b-ic-lora-colorization-0.9.safetensors](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Colorization/tree/main>)  
**Model Size:** 0.91GB

---

**Model Name:** [LTX-2.3 22B IC-LoRA Deblur](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Deblur/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3-22b-IC-LoRA-Deblur](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Deblur>)  
**Model Type:** LoRA  
**Model Base:** LTX-2.3  
**Model Path:** loras/ltxv/ltx2  
**Model File Name:** [ltx-2.3-22b-ic-lora-deblur-0.9.safetensors](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Deblur/tree/main>)  
**Model Size:** 0.91GB

---

**Model Name:** [LTX-2.3 22B IC-LoRA Decompression](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Decompression/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3-22b-IC-LoRA-Decompression](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Decompression>)  
**Model Type:** LoRA  
**Model Base:** LTX-2.3  
**Model Path:** loras/ltxv/ltx2  
**Model File Name:** [ltx-2.3-22b-ic-lora-decompression-0.9.safetensors](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Decompression/tree/main>)  
**Model Size:** 0.91GB

---

**Model Name:** [LTX-2.3 22B IC-LoRA DubIt](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-DubIt/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3-22b-IC-LoRA-DubIt](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-DubIt>)  
**Model Type:** LoRA  
**Model Base:** LTX-2.3  
**Model Path:** loras/ltxv/ltx2  
**Model File Name:** [ltx-2.3-22b-ic-lora-dubit-0.9.safetensors](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-DubIt/tree/main>)  
**Model Size:** 2.47GB

---

**Model Name:** [LTX-2.3 22B IC-LoRA HDR](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-HDR/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3-22b-IC-LoRA-HDR](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-HDR>)  
**Model Type:** LoRA  
**Model Base:** LTX-2.3  
**Model Path:** loras/ltxv/ltx2  
**Model File Name:** [ltx-2.3-22b-ic-lora-hdr-0.9.safetensors](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-HDR/tree/main>)  
**Model Size:** 0.33GB

---

**Model Name:** [LTX-2.3 22B IC-LoRA In-Outpainting](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-In-Outpainting/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3-22b-IC-LoRA-In-Outpainting](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-In-Outpainting>)  
**Model Type:** LoRA  
**Model Base:** LTX-2.3  
**Model Path:** loras/ltxv/ltx2  
**Model File Name:** [ltx-2.3-22b-ic-lora-in-outpainting-0.9.safetensors](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-In-Outpainting/tree/main>)  
**Model Size:** 1.31GB

---

**Model Name:** [LTX-2.3 22B IC-LoRA Ingredients](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Ingredients/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3-22b-IC-LoRA-Ingredients](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Ingredients>)  
**Model Type:** LoRA  
**Model Base:** LTX-2.3  
**Model Path:** loras/ltxv/ltx2  
**Model File Name:** [ltx-2.3-22b-ic-lora-ingredients-0.9.safetensors](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Ingredients/tree/main>)  
**Model Size:** 1.31GB

---

**Model Name:** [LTX-2.3 22B IC-LoRA Motion Track Control](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Motion-Track-Control/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3-22b-IC-LoRA-Motion-Track-Control](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Motion-Track-Control>)  
**Model Type:** LoRA  
**Model Base:** LTX-2.3  
**Model Path:** loras/ltxv/ltx2  
**Model File Name:** [ltx-2.3-22b-ic-lora-motion-track-control-ref0.5.safetensors](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Motion-Track-Control/tree/main>)  
**Model Size:** 0.30GB

---

**Model Name:** [LTX-2.3 22B IC-LoRA Pixel Spatial Upscaler x2](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Pixel-Spatial-Upscaler/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3-22b-IC-LoRA-Pixel-Spatial-Upscaler](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Pixel-Spatial-Upscaler>)  
**Model Type:** LoRA  
**Model Base:** LTX-2.3  
**Model Path:** loras/ltxv/ltx2  
**Model File Name:** [ltx-2.3-22b-ic-lora-pixel-spatial-upscaler-x2-0.9.safetensors](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Pixel-Spatial-Upscaler/tree/main>)  
**Model Size:** 0.65GB

---

**Model Name:** [LTX-2.3 22B IC-LoRA Pixel Spatial Upscaler x4](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Pixel-Spatial-Upscaler/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3-22b-IC-LoRA-Pixel-Spatial-Upscaler](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Pixel-Spatial-Upscaler>)  
**Model Type:** LoRA  
**Model Base:** LTX-2.3  
**Model Path:** loras/ltxv/ltx2  
**Model File Name:** [ltx-2.3-22b-ic-lora-pixel-spatial-upscaler-x4-0.9.safetensors](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Pixel-Spatial-Upscaler/tree/main>)  
**Model Size:** 0.65GB

---

**Model Name:** [LTX-2.3 22B IC-LoRA Union Control](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Union-Control/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3-22b-IC-LoRA-Union-Control](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Union-Control>)  
**Model Type:** LoRA  
**Model Base:** LTX-2.3  
**Model Path:** loras/ltxv/ltx2  
**Model File Name:** [ltx-2.3-22b-ic-lora-union-control-ref0.5.safetensors](<https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Union-Control/tree/main>)  
**Model Size:** 0.61GB

---

**Model Name:** [LTX-2.5 22B Distilled LoRA](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/loras>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.5](<https://huggingface.co/Lightricks/LTX-2.5>)  
**Model Type:** LoRA  
**Model Base:** LTX-2.5  
**Model Path:** loras  
**Model File Name:** [ltx-2.5-22b-distilled-lora-450-bf16.safetensors](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/loras>)  
**Model Size:** 8.90GB

---

**Model Name:** [LTX-2.5 22B IC-LoRA Alpha-Gen](<https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Alpha-Gen/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.5-22b-IC-LoRA-Alpha-Gen](<https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Alpha-Gen>)  
**Model Type:** LoRA  
**Model Base:** LTX-2.5  
**Model Path:** loras  
**Model File Name:** [ltx-2.5-22b-ic-lora-alpha-gen-0.9.safetensors](<https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Alpha-Gen/tree/main>)  
**Model Size:** 1.31GB

---

**Model Name:** [LTX-Video 13B Distilled LoRA v0.9.7](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Base Model:** [LTX-Video](<https://github.com/Lightricks/LTX-Video>) (family reference; exact base not listed)  
**Model Card:** [LTX-Video](<https://huggingface.co/Lightricks/LTX-Video>)  
**Model Type:** LoRA  
**Model Base:** LTX-Video  
**Model Path:** loras  
**Model File Name:** [ltxv-13b-0.9.7-distilled-lora128.safetensors](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Model Size:** 1.33GB

---

**Model Name:** [LTX-Video ICLoRA Canny 13B v0.9.7](<https://huggingface.co/Lightricks/LTX-Video-ICLoRA-canny-13b-0.9.7/tree/main>)  
**Base Model:** [LTX-Video](<https://github.com/Lightricks/LTX-Video>) (family reference; exact base not listed)  
**Model Card:** [LTX-Video-ICLoRA-canny-13b-0.9.7](<https://huggingface.co/Lightricks/LTX-Video-ICLoRA-canny-13b-0.9.7>)  
**Model Type:** LoRA  
**Model Base:** LTX-Video  
**Model Path:** loras  
**Model File Name:** [ltxv-097-ic-lora-canny-control-comfyui.safetensors](<https://huggingface.co/Lightricks/LTX-Video-ICLoRA-canny-13b-0.9.7/tree/main>)  
**Model Size:** 81.9MB

---

**Model Name:** [LTX-Video ICLoRA Depth 13B v0.9.7](<https://huggingface.co/Lightricks/LTX-Video-ICLoRA-depth-13b-0.9.7/tree/main>)  
**Base Model:** [LTX-Video](<https://github.com/Lightricks/LTX-Video>) (family reference; exact base not listed)  
**Model Card:** [LTX-Video-ICLoRA-depth-13b-0.9.7](<https://huggingface.co/Lightricks/LTX-Video-ICLoRA-depth-13b-0.9.7>)  
**Model Type:** LoRA  
**Model Base:** LTX-Video  
**Model Path:** loras  
**Model File Name:** [ltxv-097-ic-lora-depth-control-comfyui.safetensors](<https://huggingface.co/Lightricks/LTX-Video-ICLoRA-depth-13b-0.9.7/tree/main>)  
**Model Size:** 81.9MB

---

**Model Name:** [LTX-Video ICLoRA Detailer 13B v0.9.8](<https://huggingface.co/Lightricks/LTX-Video-ICLoRA-detailer-13b-0.9.8/tree/main>)  
**Base Model:** [LTX-Video](<https://github.com/Lightricks/LTX-Video>) (family reference; exact base not listed)  
**Model Card:** [LTX-Video-ICLoRA-detailer-13b-0.9.8](<https://huggingface.co/Lightricks/LTX-Video-ICLoRA-detailer-13b-0.9.8>)  
**Model Type:** LoRA  
**Model Base:** LTX-Video  
**Model Path:** loras  
**Model File Name:** [ltxv-098-ic-lora-detailer-comfyui.safetensors](<https://huggingface.co/Lightricks/LTX-Video-ICLoRA-detailer-13b-0.9.8/tree/main>)  
**Model Size:** 1.31GB

---

**Model Name:** [LTX-Video ICLoRA Pose 13B v0.9.7](<https://huggingface.co/Lightricks/LTX-Video-ICLoRA-pose-13b-0.9.7/tree/main>)  
**Base Model:** [LTX-Video](<https://github.com/Lightricks/LTX-Video>) (family reference; exact base not listed)  
**Model Card:** [LTX-Video-ICLoRA-pose-13b-0.9.7](<https://huggingface.co/Lightricks/LTX-Video-ICLoRA-pose-13b-0.9.7>)  
**Model Type:** LoRA  
**Model Base:** LTX-Video  
**Model Path:** loras  
**Model File Name:** [ltxv-097-ic-lora-pose-control-comfyui.safetensors](<https://huggingface.co/Lightricks/LTX-Video-ICLoRA-pose-13b-0.9.7/tree/main>)  
**Model Size:** 151MB

---

**Model Name:** [Qwen-Image-Edit-2509-Lightning 4steps V1.0 (bf16)](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main/Qwen-Image-Edit-2509>)  
**Base Model:** [Qwen-Image-Edit](<https://huggingface.co/Qwen/Qwen-Image-Edit>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Lightning](<https://huggingface.co/lightx2v/Qwen-Image-Lightning>)  
**Model Type:** LoRA  
**Model Base:** Qwen-Image-Edit  
**Model Path:** loras/qwen-image-edit-lightning  
**Model File Name:** [Qwen-Image-Edit-2509-Lightning-4steps-V1.0-bf16.safetensors](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main/Qwen-Image-Edit-2509>)  
**Model Size:** 19.6GB

---

**Model Name:** [Qwen-Image-Edit-2509-Lightning 4steps V1.0 (fp32)](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main/Qwen-Image-Edit-2509>)  
**Base Model:** [Qwen-Image-Edit](<https://huggingface.co/Qwen/Qwen-Image-Edit>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Lightning](<https://huggingface.co/lightx2v/Qwen-Image-Lightning>)  
**Model Type:** LoRA  
**Model Base:** Qwen-Image-Edit  
**Model Path:** loras/qwen-image-edit-lightning  
**Model File Name:** [Qwen-Image-Edit-2509-Lightning-4steps-V1.0-fp32.safetensors](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main/Qwen-Image-Edit-2509>)  
**Model Size:** 39.1GB

---

**Model Name:** [Qwen-Image-Edit-2509-Lightning 8steps V1.0 (bf16)](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main/Qwen-Image-Edit-2509>)  
**Base Model:** [Qwen-Image-Edit](<https://huggingface.co/Qwen/Qwen-Image-Edit>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Lightning](<https://huggingface.co/lightx2v/Qwen-Image-Lightning>)  
**Model Type:** LoRA  
**Model Base:** Qwen-Image-Edit  
**Model Path:** loras/qwen-image-edit-lightning  
**Model File Name:** [Qwen-Image-Edit-2509-Lightning-8steps-V1.0-bf16.safetensors](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main/Qwen-Image-Edit-2509>)  
**Model Size:** 19.6GB

---

**Model Name:** [Qwen-Image-Edit-2509-Lightning 8steps V1.0 (fp32)](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main/Qwen-Image-Edit-2509>)  
**Base Model:** [Qwen-Image-Edit](<https://huggingface.co/Qwen/Qwen-Image-Edit>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Lightning](<https://huggingface.co/lightx2v/Qwen-Image-Lightning>)  
**Model Type:** LoRA  
**Model Base:** Qwen-Image-Edit  
**Model Path:** loras/qwen-image-edit-lightning  
**Model File Name:** [Qwen-Image-Edit-2509-Lightning-8steps-V1.0-fp32.safetensors](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main/Qwen-Image-Edit-2509>)  
**Model Size:** 39.1GB

---

**Model Name:** [Qwen-Image-Edit-Lightning 4steps V1.0](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Base Model:** [Qwen-Image-Edit](<https://huggingface.co/Qwen/Qwen-Image-Edit>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Lightning](<https://huggingface.co/lightx2v/Qwen-Image-Lightning>)  
**Model Type:** LoRA  
**Model Base:** Qwen-Image-Edit  
**Model Path:** loras/qwen-image-edit-lightning  
**Model File Name:** [Qwen-Image-Edit-Lightning-4steps-V1.0.safetensors](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Model Size:** 9.78GB

---

**Model Name:** [Qwen-Image-Edit-Lightning 4steps V1.0 (bf16)](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Base Model:** [Qwen-Image-Edit](<https://huggingface.co/Qwen/Qwen-Image-Edit>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Lightning](<https://huggingface.co/lightx2v/Qwen-Image-Lightning>)  
**Model Type:** LoRA  
**Model Base:** Qwen-Image-Edit  
**Model Path:** loras/qwen-image-edit-lightning  
**Model File Name:** [Qwen-Image-Edit-Lightning-4steps-V1.0-bf16.safetensors](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Model Size:** 19.6GB

---

**Model Name:** [Qwen-Image-Edit-Lightning 8steps V1.0](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Base Model:** [Qwen-Image-Edit](<https://huggingface.co/Qwen/Qwen-Image-Edit>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Lightning](<https://huggingface.co/lightx2v/Qwen-Image-Lightning>)  
**Model Type:** LoRA  
**Model Base:** Qwen-Image-Edit  
**Model Path:** loras/qwen-image-edit-lightning  
**Model File Name:** [Qwen-Image-Edit-Lightning-8steps-V1.0.safetensors](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Model Size:** 9.78GB

---

**Model Name:** [Qwen-Image-Edit-Lightning 8steps V1.0 (bf16)](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Base Model:** [Qwen-Image-Edit](<https://huggingface.co/Qwen/Qwen-Image-Edit>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Lightning](<https://huggingface.co/lightx2v/Qwen-Image-Lightning>)  
**Model Type:** LoRA  
**Model Base:** Qwen-Image-Edit  
**Model Path:** loras/qwen-image-edit-lightning  
**Model File Name:** [Qwen-Image-Edit-Lightning-8steps-V1.0-bf16.safetensors](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Model Size:** 19.6GB

---

**Model Name:** [Qwen-Image-Lightning 4steps V1.0](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Base Model:** [Qwen-Image](<https://huggingface.co/Qwen/Qwen-Image>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Lightning](<https://huggingface.co/lightx2v/Qwen-Image-Lightning>)  
**Model Type:** LoRA  
**Model Base:** Qwen-Image  
**Model Path:** loras/qwen-image-lightning  
**Model File Name:** [Qwen-Image-Lightning-4steps-V1.0.safetensors](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Model Size:** 9.78GB

---

**Model Name:** [Qwen-Image-Lightning 4steps V1.0 (bf16)](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Base Model:** [Qwen-Image](<https://huggingface.co/Qwen/Qwen-Image>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Lightning](<https://huggingface.co/lightx2v/Qwen-Image-Lightning>)  
**Model Type:** LoRA  
**Model Base:** Qwen-Image  
**Model Path:** loras/qwen-image-lightning  
**Model File Name:** [Qwen-Image-Lightning-4steps-V1.0-bf16.safetensors](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Model Size:** 19.6GB

---

**Model Name:** [Qwen-Image-Lightning 4steps V2.0](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Base Model:** [Qwen-Image](<https://huggingface.co/Qwen/Qwen-Image>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Lightning](<https://huggingface.co/lightx2v/Qwen-Image-Lightning>)  
**Model Type:** LoRA  
**Model Base:** Qwen-Image  
**Model Path:** loras/qwen-image-lightning  
**Model File Name:** [Qwen-Image-Lightning-4steps-V2.0.safetensors](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Model Size:** 9.78GB

---

**Model Name:** [Qwen-Image-Lightning 4steps V2.0 (bf16)](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Base Model:** [Qwen-Image](<https://huggingface.co/Qwen/Qwen-Image>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Lightning](<https://huggingface.co/lightx2v/Qwen-Image-Lightning>)  
**Model Type:** LoRA  
**Model Base:** Qwen-Image  
**Model Path:** loras/qwen-image-lightning  
**Model File Name:** [Qwen-Image-Lightning-4steps-V2.0-bf16.safetensors](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Model Size:** 19.6GB

---

**Model Name:** [Qwen-Image-Lightning 8steps V1.0](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Base Model:** [Qwen-Image](<https://huggingface.co/Qwen/Qwen-Image>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Lightning](<https://huggingface.co/lightx2v/Qwen-Image-Lightning>)  
**Model Type:** LoRA  
**Model Base:** Qwen-Image  
**Model Path:** loras/qwen-image-lightning  
**Model File Name:** [Qwen-Image-Lightning-8steps-V1.0.safetensors](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Model Size:** 9.78GB

---

**Model Name:** [Qwen-Image-Lightning 8steps V1.1](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Base Model:** [Qwen-Image](<https://huggingface.co/Qwen/Qwen-Image>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Lightning](<https://huggingface.co/lightx2v/Qwen-Image-Lightning>)  
**Model Type:** LoRA  
**Model Base:** Qwen-Image  
**Model Path:** loras/qwen-image-lightning  
**Model File Name:** [Qwen-Image-Lightning-8steps-V1.1.safetensors](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Model Size:** 9.78GB

---

**Model Name:** [Qwen-Image-Lightning 8steps V1.1 (bf16)](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Base Model:** [Qwen-Image](<https://huggingface.co/Qwen/Qwen-Image>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Lightning](<https://huggingface.co/lightx2v/Qwen-Image-Lightning>)  
**Model Type:** LoRA  
**Model Base:** Qwen-Image  
**Model Path:** loras/qwen-image-lightning  
**Model File Name:** [Qwen-Image-Lightning-8steps-V1.1-bf16.safetensors](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Model Size:** 19.6GB

---

**Model Name:** [Qwen-Image-Lightning 8steps V2.0](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Base Model:** [Qwen-Image](<https://huggingface.co/Qwen/Qwen-Image>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Lightning](<https://huggingface.co/lightx2v/Qwen-Image-Lightning>)  
**Model Type:** LoRA  
**Model Base:** Qwen-Image  
**Model Path:** loras/qwen-image-lightning  
**Model File Name:** [Qwen-Image-Lightning-8steps-V2.0.safetensors](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Model Size:** 9.78GB

---

**Model Name:** [Qwen-Image-Lightning 8steps V2.0 (bf16)](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Base Model:** [Qwen-Image](<https://huggingface.co/Qwen/Qwen-Image>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-Lightning](<https://huggingface.co/lightx2v/Qwen-Image-Lightning>)  
**Model Type:** LoRA  
**Model Base:** Qwen-Image  
**Model Path:** loras/qwen-image-lightning  
**Model File Name:** [Qwen-Image-Lightning-8steps-V2.0-bf16.safetensors](<https://huggingface.co/lightx2v/Qwen-Image-Lightning/tree/main>)  
**Model Size:** 19.6GB

---

**Model Name:** [sd\_xl\_offset\_example-lora\_1.0.safetensors](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [stable-diffusion-xl-base-1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>)  
**Model Type:** LoRA  
**Model Base:** SDXL  
**Model Path:** loras/SDXL  
**Model File Name:** [sd\_xl\_offset\_example-lora\_1.0.safetensors](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/tree/main>)  
**Model Size:** 49.6MB

---

**Model Name:** [SDXL Lightning LoRA (2steps)](<https://huggingface.co/ByteDance/SDXL-Lightning/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [SDXL-Lightning](<https://huggingface.co/ByteDance/SDXL-Lightning>)  
**Model Type:** LoRA  
**Model Base:** SDXL  
**Model Path:** loras/SDXL-Lightning  
**Model File Name:** [sdxl\_lightning\_2step\_lora.safetensors](<https://huggingface.co/ByteDance/SDXL-Lightning/tree/main>)  
**Model Size:** 393.9MB

---

**Model Name:** [SDXL Lightning LoRA (4steps)](<https://huggingface.co/ByteDance/SDXL-Lightning/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [SDXL-Lightning](<https://huggingface.co/ByteDance/SDXL-Lightning>)  
**Model Type:** LoRA  
**Model Base:** SDXL  
**Model Path:** loras/SDXL-Lightning  
**Model File Name:** [sdxl\_lightning\_4step\_lora.safetensors](<https://huggingface.co/ByteDance/SDXL-Lightning/tree/main>)  
**Model Size:** 393.9MB

---

**Model Name:** [SDXL Lightning LoRA (8steps)](<https://huggingface.co/ByteDance/SDXL-Lightning/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [SDXL-Lightning](<https://huggingface.co/ByteDance/SDXL-Lightning>)  
**Model Type:** LoRA  
**Model Base:** SDXL  
**Model Path:** loras/SDXL-Lightning  
**Model File Name:** [sdxl\_lightning\_8step\_lora.safetensors](<https://huggingface.co/ByteDance/SDXL-Lightning/tree/main>)  
**Model Size:** 393.9MB

---

**Model Name:** [Segmind-VegaRT - Latent Consistency Model (LCM) LoRA of Segmind-Vega](<https://huggingface.co/segmind/Segmind-VegaRT/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [Segmind-VegaRT](<https://huggingface.co/segmind/Segmind-VegaRT>)  
**Model Type:** LoRA  
**Model Base:** segmind-vega  
**Model Path:** loras/segmind-vega  
**Model File Name:** [pytorch\_lora\_weights.safetensors](<https://huggingface.co/segmind/Segmind-VegaRT/tree/main>)  
**Model Size:** 239.2MB

---

**Model Name:** [Theovercomer8's Contrast Fix (SD1.5)](<https://civitai.com/models/8765/theovercomer8s-contrast-fix-sd15sd21-768>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [theovercomer8s-contrast-fix-sd15sd21-768](<https://civitai.com/models/8765/theovercomer8s-contrast-fix-sd15sd21-768>)  
**Model Type:** LoRA  
**Model Base:** SD1.5  
**Model Path:** loras/SD1.5  
**Model File Name:** [theovercomer8sContrastFix\_sd15.safetensors](<https://civitai.com/api/download/models/10638>)  
**Model Size:** 113MB

---

**Model Name:** [Theovercomer8's Contrast Fix (SD2.1)](<https://civitai.com/models/8765/theovercomer8s-contrast-fix-sd15sd21-768>)  
**Base Model:** [Stable Diffusion 2.1](<https://huggingface.co/stabilityai/stable-diffusion-2-1>) (family reference; exact base not listed)  
**Model Card:** [theovercomer8s-contrast-fix-sd15sd21-768](<https://civitai.com/models/8765/theovercomer8s-contrast-fix-sd15sd21-768>)  
**Model Type:** LoRA  
**Model Base:** SD2.1  
**Model Path:** loras/SD2.1  
**Model File Name:** [theovercomer8sContrastFix\_sd21768.safetensors](<https://civitai.com/api/download/models/10350>)  
**Model Size:** 163MB

---

**Model Name:** [XLabs-AI/art\_lora.safetensors](<https://huggingface.co/XLabs-AI/flux-lora-collection/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [flux-lora-collection](<https://huggingface.co/XLabs-AI/flux-lora-collection>)  
**Model Type:** LoRA  
**Model Base:** FLUX.1  
**Model Path:** xlabs/loras  
**Model File Name:** [art\_lora.safetensors](<https://huggingface.co/XLabs-AI/flux-lora-collection/tree/main>)  
**Model Size:** 44.8MB

---

**Model Name:** [XLabs-AI/flux-ip-adapter](<https://huggingface.co/XLabs-AI/flux-ip-adapter/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [flux-ip-adapter](<https://huggingface.co/XLabs-AI/flux-ip-adapter>)  
**Model Type:** LoRA  
**Model Base:** FLUX.1  
**Model Path:** xlabs/ipadapters  
**Model File Name:** [ip\_adapter.safetensors](<https://huggingface.co/XLabs-AI/flux-ip-adapter/tree/main>)  
**Model Size:** 982MB

---

**Model Name:** [XLabs-AI/mjv6\_lora.safetensors](<https://huggingface.co/XLabs-AI/flux-lora-collection/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [flux-lora-collection](<https://huggingface.co/XLabs-AI/flux-lora-collection>)  
**Model Type:** LoRA  
**Model Base:** FLUX.1  
**Model Path:** xlabs/loras  
**Model File Name:** [mjv6\_lora.safetensors](<https://huggingface.co/XLabs-AI/flux-lora-collection/tree/main>)  
**Model Size:** 44.8MB

---

**Model Name:** [XLabs-AI/realism\_lora.safetensors](<https://huggingface.co/XLabs-AI/flux-lora-collection/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [flux-lora-collection](<https://huggingface.co/XLabs-AI/flux-lora-collection>)  
**Model Type:** LoRA  
**Model Base:** FLUX.1  
**Model Path:** xlabs/loras  
**Model File Name:** [realism\_lora.safetensors](<https://huggingface.co/XLabs-AI/flux-lora-collection/tree/main>)  
**Model Size:** 44.8MB

---

## ControlNet

**Model Name:** [animatediff/v3\_sd15\_sparsectrl\_rgb.ckpt (ComfyUI-AnimateDiff-Evolved)](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [animatediff](<https://huggingface.co/guoyww/animatediff>)  
**Model Type:** ControlNet  
**Model Base:** SD1.x  
**Model Path:** controlnet/SD1.5/animatediff  
**Model File Name:** [v3\_sd15\_sparsectrl\_rgb.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Model Size:** 1.99GB

---

**Model Name:** [animatediff/v3\_sd15\_sparsectrl\_scribble.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [animatediff](<https://huggingface.co/guoyww/animatediff>)  
**Model Type:** ControlNet  
**Model Base:** SD1.x  
**Model Path:** controlnet/SD1.5/animatediff  
**Model File Name:** [v3\_sd15\_sparsectrl\_scribble.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Model Size:** 1.99GB

---

**Model Name:** [CiaraRowles/TemporalNet1XL (1.0)](<https://huggingface.co/CiaraRowles/controlnet-temporalnet-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [controlnet-temporalnet-sdxl-1.0](<https://huggingface.co/CiaraRowles/controlnet-temporalnet-sdxl-1.0>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL/TemporalNet1XL  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/CiaraRowles/controlnet-temporalnet-sdxl-1.0/tree/main>)  
**Model Size:** 5.00GB

---

**Model Name:** [CiaraRowles/TemporalNet2](<https://huggingface.co/CiaraRowles/TemporalNet2/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [TemporalNet2](<https://huggingface.co/CiaraRowles/TemporalNet2>)  
**Model Type:** ControlNet  
**Model Base:** SD1.5  
**Model Path:** controlnet/SD1.5  
**Model File Name:** [temporalnetversion2.safetensors](<https://huggingface.co/CiaraRowles/TemporalNet2/tree/main>)  
**Model Size:** 5.71GB

---

**Model Name:** [CN-anytest\_v3-50000\_am\_dim128.safetensors (dim128/Animagine)](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [iroiro-lora](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [CN-anytest\_v3-50000\_am\_dim128.safetensors](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Model Size:** 395.7MB

---

**Model Name:** [CN-anytest\_v3-50000\_am\_dim256.safetensors (dim256/Animagine)](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [iroiro-lora](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [CN-anytest\_v3-50000\_am\_dim256.safetensors](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Model Size:** 774.4MB

---

**Model Name:** [CN-anytest\_v3-50000\_fp16.safetensors (fp16)](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [iroiro-lora](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [CN-anytest\_v3-50000\_fp16.safetensors](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Model Size:** 2.50GB

---

**Model Name:** [CN-anytest\_v3-50000\_pn\_dim128.safetensors (dim128/Pony)](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [iroiro-lora](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [CN-anytest\_v3-50000\_pn\_dim128.safetensors](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Model Size:** 395.7MB

---

**Model Name:** [CN-anytest\_v3-50000\_pn\_dim256.safetensors (dim256/Pony)](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [iroiro-lora](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [CN-anytest\_v3-50000\_pn\_dim256.safetensors](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Model Size:** 774.4MB

---

**Model Name:** [CN-anytest\_v4-marged.safetensors](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [iroiro-lora](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [CN-anytest\_v4-marged.safetensors](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Model Size:** 2.50GB

---

**Model Name:** [CN-anytest\_v4-marged\_am\_dim128.safetensors (dim128/Animagine)](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [iroiro-lora](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [CN-anytest\_v4-marged\_am\_dim128.safetensors](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Model Size:** 395.7MB

---

**Model Name:** [CN-anytest\_v4-marged\_am\_dim256.safetensors (dim256/Animagine)](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [iroiro-lora](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [CN-anytest\_v4-marged\_am\_dim256.safetensors](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Model Size:** 774.4MB

---

**Model Name:** [CN-anytest\_v4-marged\_pn\_dim128.safetensors (dim128/Pony)](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [iroiro-lora](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [CN-anytest\_v4-marged\_pn\_dim128.safetensors](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Model Size:** 395.7MB

---

**Model Name:** [CN-anytest\_v4-marged\_pn\_dim256.safetensors (dim256/Pony)](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [iroiro-lora](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [CN-anytest\_v4-marged\_pn\_dim256.safetensors](<https://huggingface.co/2vXpSwA7/iroiro-lora/tree/main/test_controlnet2>)  
**Model Size:** 774.4MB

---

**Model Name:** [control\_boxdepth\_LooseControlfp16 (fp16)](<https://huggingface.co/ioclab/LooseControl_WebUICombine/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [LooseControl\_WebUICombine](<https://huggingface.co/ioclab/LooseControl_WebUICombine>)  
**Model Type:** ControlNet  
**Model Base:** SD1.5  
**Model Path:** controlnet/1.5  
**Model File Name:** [control\_boxdepth\_LooseControlfp16.safetensors](<https://huggingface.co/ioclab/LooseControl_WebUICombine/tree/main>)  
**Model Size:** 722.6MB

---

**Model Name:** [ControlNet-HandRefiner-pruned (inpaint-depth-hand; fp16)](<https://huggingface.co/hr16/ControlNet-HandRefiner-pruned/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ControlNet-HandRefiner-pruned](<https://huggingface.co/hr16/ControlNet-HandRefiner-pruned>)  
**Model Type:** ControlNet  
**Model Base:** SD1.5  
**Model Path:** controlnet/1.5  
**Model File Name:** [control\_sd15\_inpaint\_depth\_hand\_fp16.safetensors](<https://huggingface.co/hr16/ControlNet-HandRefiner-pruned/tree/main>)  
**Model Size:** 722.6MB

---

**Model Name:** [controlnet-SargeZT/controlnet-sd-xl-1.0-depth-16bit-zoe](<https://huggingface.co/SargeZT/controlnet-sd-xl-1.0-depth-16bit-zoe/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [controlnet-sd-xl-1.0-depth-16bit-zoe](<https://huggingface.co/SargeZT/controlnet-sd-xl-1.0-depth-16bit-zoe>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [depth-zoe-xl-v1.0-controlnet.safetensors](<https://huggingface.co/SargeZT/controlnet-sd-xl-1.0-depth-16bit-zoe/tree/main>)  
**Model Size:** 5.00GB

---

**Model Name:** [controlnet-SargeZT/controlnet-sd-xl-1.0-softedge-dexined](<https://huggingface.co/SargeZT/controlnet-sd-xl-1.0-softedge-dexined/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [controlnet-sd-xl-1.0-softedge-dexined](<https://huggingface.co/SargeZT/controlnet-sd-xl-1.0-softedge-dexined>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [controlnet-sd-xl-1.0-softedge-dexined.safetensors](<https://huggingface.co/SargeZT/controlnet-sd-xl-1.0-softedge-dexined/tree/main>)  
**Model Size:** 5.00GB

---

**Model Name:** [ControlNet-v1-1 (anime; fp16)](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ControlNet-v1-1\_fp16\_safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors>)  
**Model Type:** ControlNet  
**Model Base:** SD1.5  
**Model Path:** controlnet/1.5  
**Model File Name:** [control\_v11p\_sd15s2\_lineart\_anime\_fp16.safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Model Size:** 722.6MB

---

**Model Name:** [ControlNet-v1-1 (canny; fp16)](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ControlNet-v1-1\_fp16\_safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors>)  
**Model Type:** ControlNet  
**Model Base:** SD1.5  
**Model Path:** controlnet/1.5  
**Model File Name:** [control\_v11p\_sd15\_canny\_fp16.safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Model Size:** 722.6MB

---

**Model Name:** [ControlNet-v1-1 (depth; fp16)](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ControlNet-v1-1\_fp16\_safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors>)  
**Model Type:** ControlNet  
**Model Base:** SD1.5  
**Model Path:** controlnet/1.5  
**Model File Name:** [control\_v11f1p\_sd15\_depth\_fp16.safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Model Size:** 722.6MB

---

**Model Name:** [ControlNet-v1-1 (inpaint; fp16)](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ControlNet-v1-1\_fp16\_safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors>)  
**Model Type:** ControlNet  
**Model Base:** SD1.5  
**Model Path:** controlnet/1.5  
**Model File Name:** [control\_v11p\_sd15\_inpaint\_fp16.safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Model Size:** 722.6MB

---

**Model Name:** [ControlNet-v1-1 (ip2p; fp16)](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ControlNet-v1-1\_fp16\_safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors>)  
**Model Type:** ControlNet  
**Model Base:** SD1.5  
**Model Path:** controlnet/1.5  
**Model File Name:** [control\_v11e\_sd15\_ip2p\_fp16.safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Model Size:** 722.6MB

---

**Model Name:** [ControlNet-v1-1 (lineart; fp16)](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ControlNet-v1-1\_fp16\_safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors>)  
**Model Type:** ControlNet  
**Model Base:** SD1.5  
**Model Path:** controlnet/1.5  
**Model File Name:** [control\_v11p\_sd15\_lineart\_fp16.safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Model Size:** 722.6MB

---

**Model Name:** [ControlNet-v1-1 (mlsd; fp16)](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ControlNet-v1-1\_fp16\_safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors>)  
**Model Type:** ControlNet  
**Model Base:** SD1.5  
**Model Path:** controlnet/1.5  
**Model File Name:** [control\_v11p\_sd15\_mlsd\_fp16.safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Model Size:** 722.6MB

---

**Model Name:** [ControlNet-v1-1 (normalbae; fp16)](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ControlNet-v1-1\_fp16\_safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors>)  
**Model Type:** ControlNet  
**Model Base:** SD1.5  
**Model Path:** controlnet/1.5  
**Model File Name:** [control\_v11p\_sd15\_normalbae\_fp16.safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Model Size:** 722.6MB

---

**Model Name:** [ControlNet-v1-1 (openpose; fp16)](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ControlNet-v1-1\_fp16\_safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors>)  
**Model Type:** ControlNet  
**Model Base:** SD1.5  
**Model Path:** controlnet/1.5  
**Model File Name:** [control\_v11p\_sd15\_openpose\_fp16.safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Model Size:** 722.6MB

---

**Model Name:** [ControlNet-v1-1 (scribble; fp16)](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ControlNet-v1-1\_fp16\_safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors>)  
**Model Type:** ControlNet  
**Model Base:** SD1.5  
**Model Path:** controlnet/1.5  
**Model File Name:** [control\_v11p\_sd15\_scribble\_fp16.safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Model Size:** 722.6MB

---

**Model Name:** [ControlNet-v1-1 (seg; fp16)](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ControlNet-v1-1\_fp16\_safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors>)  
**Model Type:** ControlNet  
**Model Base:** SD1.5  
**Model Path:** controlnet/1.5  
**Model File Name:** [control\_v11p\_sd15\_seg\_fp16.safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Model Size:** 722.6MB

---

**Model Name:** [ControlNet-v1-1 (shuffle; fp16)](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ControlNet-v1-1\_fp16\_safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors>)  
**Model Type:** ControlNet  
**Model Base:** SD1.5  
**Model Path:** controlnet/1.5  
**Model File Name:** [control\_v11e\_sd15\_shuffle\_fp16.safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Model Size:** 722.6MB

---

**Model Name:** [ControlNet-v1-1 (softedge; fp16)](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ControlNet-v1-1\_fp16\_safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors>)  
**Model Type:** ControlNet  
**Model Base:** SD1.5  
**Model Path:** controlnet/1.5  
**Model File Name:** [control\_v11p\_sd15\_softedge\_fp16.safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Model Size:** 722.6MB

---

**Model Name:** [ControlNet-v1-1 (tile; fp16; v11f1e)](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ControlNet-v1-1\_fp16\_safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors>)  
**Model Type:** ControlNet  
**Model Base:** SD1.5  
**Model Path:** controlnet/1.5  
**Model File Name:** [control\_v11f1e\_sd15\_tile\_fp16.safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Model Size:** 722.6MB

---

**Model Name:** [ControlNet-v1-1 (tile; fp16; v11u)](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ControlNet-v1-1\_fp16\_safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors>)  
**Model Type:** ControlNet  
**Model Base:** SD1.5  
**Model Path:** controlnet/1.5  
**Model File Name:** [control\_v11u\_sd15\_tile\_fp16.safetensors](<https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/tree/main>)  
**Model Size:** 722.6MB

---

**Model Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/InstantX/InstantID/tree/main/ControlNetModel>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [InstantID](<https://huggingface.co/InstantX/InstantID>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/instantid  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/InstantX/InstantID/tree/main/ControlNetModel>)  
**Model Size:** 2.50GB

---

**Model Name:** [InstantID/ControlNet](<https://huggingface.co/InstantX/InstantID/tree/main/ControlNetModel>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [InstantID](<https://huggingface.co/InstantX/InstantID>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL/instantid  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/InstantX/InstantID/tree/main/ControlNetModel>)  
**Model Size:** 2.50GB

---

**Model Name:** [InstantX/FLUX.1-dev Controlnet (Union)](<https://huggingface.co/InstantX/FLUX.1-dev-Controlnet-Union/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-dev-Controlnet-Union](<https://huggingface.co/InstantX/FLUX.1-dev-Controlnet-Union>)  
**Model Type:** ControlNet  
**Model Base:** FLUX.1  
**Model Path:** controlnet/FLUX.1/InstantX-FLUX1-Dev-Union  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/InstantX/FLUX.1-dev-Controlnet-Union/tree/main>)  
**Model Size:** 6.6GB

---

**Model Name:** [InstantX/SD3-Controlnet-Canny](<https://huggingface.co/InstantX/SD3-Controlnet-Canny/tree/main>)  
**Base Model:** [Stable Diffusion 3](<https://huggingface.co/stabilityai/stable-diffusion-3-medium>) (family reference; exact base not listed)  
**Model Card:** [SD3-Controlnet-Canny](<https://huggingface.co/InstantX/SD3-Controlnet-Canny>)  
**Model Type:** ControlNet  
**Model Base:** SD3  
**Model Path:** controlnet/SD3/InstantX-Controlnet-Canny  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/InstantX/SD3-Controlnet-Canny/tree/main>)  
**Model Size:** 1.19GB

---

**Model Name:** [InstantX/SD3-Controlnet-Pose](<https://huggingface.co/InstantX/SD3-Controlnet-Pose/tree/main>)  
**Base Model:** [Stable Diffusion 3](<https://huggingface.co/stabilityai/stable-diffusion-3-medium>) (family reference; exact base not listed)  
**Model Card:** [SD3-Controlnet-Pose](<https://huggingface.co/InstantX/SD3-Controlnet-Pose>)  
**Model Type:** ControlNet  
**Model Base:** SD3  
**Model Path:** controlnet/SD3/InstantX-Controlnet-Pose  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/InstantX/SD3-Controlnet-Pose/tree/main>)  
**Model Size:** 1.19GB

---

**Model Name:** [InstantX/SD3-Controlnet-Tile](<https://huggingface.co/InstantX/SD3-Controlnet-Tile/tree/main>)  
**Base Model:** [Stable Diffusion 3](<https://huggingface.co/stabilityai/stable-diffusion-3-medium>) (family reference; exact base not listed)  
**Model Card:** [SD3-Controlnet-Tile](<https://huggingface.co/InstantX/SD3-Controlnet-Tile>)  
**Model Type:** ControlNet  
**Model Base:** SD3  
**Model Path:** controlnet/SD3/InstantX-Controlnet-Tile  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/InstantX/SD3-Controlnet-Tile/tree/main>)  
**Model Size:** 1.19GB

---

**Model Name:** [jasperai/FLUX.1-dev-Controlnet-Depth](<https://huggingface.co/jasperai/Flux.1-dev-Controlnet-Depth/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [Flux.1-dev-Controlnet-Depth](<https://huggingface.co/jasperai/Flux.1-dev-Controlnet-Depth>)  
**Model Type:** ControlNet  
**Model Base:** FLUX.1  
**Model Path:** controlnet/FLUX.1/jasperai-dev-Depth  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/jasperai/Flux.1-dev-Controlnet-Depth/tree/main>)  
**Model Size:** 3.58GB

---

**Model Name:** [jasperai/Flux.1-dev-Controlnet-Surface-Normals](<https://huggingface.co/jasperai/Flux.1-dev-Controlnet-Surface-Normals/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [Flux.1-dev-Controlnet-Surface-Normals](<https://huggingface.co/jasperai/Flux.1-dev-Controlnet-Surface-Normals>)  
**Model Type:** ControlNet  
**Model Base:** FLUX.1  
**Model Path:** controlnet/FLUX.1/jasperai-dev-Surface-Normals  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/jasperai/Flux.1-dev-Controlnet-Surface-Normals/tree/main>)  
**Model Size:** 3.58GB

---

**Model Name:** [jasperai/FLUX.1-dev-Controlnet-Upscaler](<https://huggingface.co/jasperai/Flux.1-dev-Controlnet-Upscaler/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [Flux.1-dev-Controlnet-Upscaler](<https://huggingface.co/jasperai/Flux.1-dev-Controlnet-Upscaler>)  
**Model Type:** ControlNet  
**Model Base:** FLUX.1  
**Model Path:** controlnet/FLUX.1/jasperai-dev-Upscaler  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/jasperai/Flux.1-dev-Controlnet-Upscaler/tree/main>)  
**Model Size:** 3.58GB

---

**Model Name:** [monster-labs - Controlnet QR Code Monster v1 For SDXL](<https://huggingface.co/monster-labs/control_v1p_sdxl_qrcode_monster/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [control\_v1p\_sdxl\_qrcode\_monster](<https://huggingface.co/monster-labs/control_v1p_sdxl_qrcode_monster>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [control\_v1p\_sdxl\_qrcode\_monster.safetensors](<https://huggingface.co/monster-labs/control_v1p_sdxl_qrcode_monster/tree/main>)  
**Model Size:** 5.00GB

---

**Model Name:** [Qwen-Image InstantX ControlNet Inpainting](<https://huggingface.co/Comfy-Org/Qwen-Image-InstantX-ControlNets/tree/main/split_files/controlnet>)  
**Base Model:** [Qwen-Image](<https://huggingface.co/Qwen/Qwen-Image>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-InstantX-ControlNets](<https://huggingface.co/Comfy-Org/Qwen-Image-InstantX-ControlNets>)  
**Model Type:** ControlNet  
**Model Base:** Qwen-Image  
**Model Path:** controlnet/qwen-image/instantx  
**Model File Name:** [Qwen-Image-InstantX-ControlNet-Inpainting.safetensors](<https://huggingface.co/Comfy-Org/Qwen-Image-InstantX-ControlNets/tree/main/split_files/controlnet>)  
**Model Size:** 2.54GB

---

**Model Name:** [Qwen-Image InstantX ControlNet Union](<https://huggingface.co/Comfy-Org/Qwen-Image-InstantX-ControlNets/tree/main/split_files/controlnet>)  
**Base Model:** [Qwen-Image](<https://huggingface.co/Qwen/Qwen-Image>) (family reference; exact base not listed)  
**Model Card:** [Qwen-Image-InstantX-ControlNets](<https://huggingface.co/Comfy-Org/Qwen-Image-InstantX-ControlNets>)  
**Model Type:** ControlNet  
**Model Base:** Qwen-Image  
**Model Path:** controlnet/qwen-image/instantx  
**Model File Name:** [Qwen-Image-InstantX-ControlNet-Union.safetensors](<https://huggingface.co/Comfy-Org/Qwen-Image-InstantX-ControlNets/tree/main/split_files/controlnet>)  
**Model Size:** 2.54GB

---

**Model Name:** [SDXL-controlnet: OpenPose (v2)](<https://huggingface.co/thibaud/controlnet-openpose-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [controlnet-openpose-sdxl-1.0](<https://huggingface.co/thibaud/controlnet-openpose-sdxl-1.0>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [OpenPoseXL2.safetensors](<https://huggingface.co/thibaud/controlnet-openpose-sdxl-1.0/tree/main>)  
**Model Size:** 5.00GB

---

**Model Name:** [Shakker-Labs/FLUX.1-dev-ControlNet-Union-Pro](<https://huggingface.co/Shakker-Labs/FLUX.1-dev-ControlNet-Union-Pro/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-dev-ControlNet-Union-Pro](<https://huggingface.co/Shakker-Labs/FLUX.1-dev-ControlNet-Union-Pro>)  
**Model Type:** ControlNet  
**Model Base:** FLUX.1  
**Model Path:** controlnet/FLUX.1/Shakker-Labs-ControlNet-Union-Pro  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/Shakker-Labs/FLUX.1-dev-ControlNet-Union-Pro/tree/main>)  
**Model Size:** 6.6GB

---

**Model Name:** [Shakker-Labs/FLUX.1-dev-ControlNet-Union-Pro (fp8\_e4m3fn) by Kijai](<https://huggingface.co/Kijai/flux-fp8/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [flux-fp8](<https://huggingface.co/Kijai/flux-fp8>)  
**Model Type:** ControlNet  
**Model Base:** FLUX.1  
**Model Path:** controlnet/FLUX.1  
**Model File Name:** [flux\_shakker\_labs\_union\_pro-fp8\_e4m3fn.safetensors](<https://huggingface.co/Kijai/flux-fp8/tree/main>)  
**Model Size:** 3.3GB

---

**Model Name:** [stabilityai/control-lora-canny-rank128.safetensors](<https://huggingface.co/stabilityai/control-lora/tree/main/control-LoRAs-rank128>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [control-lora](<https://huggingface.co/stabilityai/control-lora>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [control-lora-canny-rank128.safetensors](<https://huggingface.co/stabilityai/control-lora/tree/main/control-LoRAs-rank128>)  
**Model Size:** 395.7MB

---

**Model Name:** [stabilityai/control-lora-canny-rank256.safetensors](<https://huggingface.co/stabilityai/control-lora/tree/main/control-LoRAs-rank256>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [control-lora](<https://huggingface.co/stabilityai/control-lora>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [control-lora-canny-rank256.safetensors](<https://huggingface.co/stabilityai/control-lora/tree/main/control-LoRAs-rank256>)  
**Model Size:** 774.5MB

---

**Model Name:** [stabilityai/control-lora-depth-rank128.safetensors](<https://huggingface.co/stabilityai/control-lora/tree/main/control-LoRAs-rank128>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [control-lora](<https://huggingface.co/stabilityai/control-lora>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [control-lora-depth-rank128.safetensors](<https://huggingface.co/stabilityai/control-lora/tree/main/control-LoRAs-rank128>)  
**Model Size:** 395.7MB

---

**Model Name:** [stabilityai/control-lora-depth-rank256.safetensors](<https://huggingface.co/stabilityai/control-lora/tree/main/control-LoRAs-rank256>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [control-lora](<https://huggingface.co/stabilityai/control-lora>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [control-lora-depth-rank256.safetensors](<https://huggingface.co/stabilityai/control-lora/tree/main/control-LoRAs-rank256>)  
**Model Size:** 774.4MB

---

**Model Name:** [stabilityai/control-lora-recolor-rank128.safetensors](<https://huggingface.co/stabilityai/control-lora/tree/main/control-LoRAs-rank128>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [control-lora](<https://huggingface.co/stabilityai/control-lora>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [control-lora-recolor-rank128.safetensors](<https://huggingface.co/stabilityai/control-lora/tree/main/control-LoRAs-rank128>)  
**Model Size:** 395.7MB

---

**Model Name:** [stabilityai/control-lora-recolor-rank256.safetensors](<https://huggingface.co/stabilityai/control-lora/tree/main/control-LoRAs-rank256>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [control-lora](<https://huggingface.co/stabilityai/control-lora>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [control-lora-recolor-rank256.safetensors](<https://huggingface.co/stabilityai/control-lora/tree/main/control-LoRAs-rank256>)  
**Model Size:** 774.4MB

---

**Model Name:** [stabilityai/control-lora-sketch-rank128-metadata.safetensors](<https://huggingface.co/stabilityai/control-lora/tree/main/control-LoRAs-rank128>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [control-lora](<https://huggingface.co/stabilityai/control-lora>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [control-lora-sketch-rank128-metadata.safetensors](<https://huggingface.co/stabilityai/control-lora/tree/main/control-LoRAs-rank128>)  
**Model Size:** 395.7MB

---

**Model Name:** [stabilityai/control-lora-sketch-rank256.safetensors](<https://huggingface.co/stabilityai/control-lora/tree/main/control-LoRAs-rank256>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [control-lora](<https://huggingface.co/stabilityai/control-lora>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [control-lora-sketch-rank256.safetensors](<https://huggingface.co/stabilityai/control-lora/tree/main/control-LoRAs-rank256>)  
**Model Size:** 774.5MB

---

**Model Name:** [stabilityai/SD3.5-Large-Controlnet-Blur](<https://huggingface.co/stabilityai/stable-diffusion-3.5-controlnets/tree/main>)  
**Base Model:** [Stable Diffusion 3.5](<https://huggingface.co/stabilityai/stable-diffusion-3.5-large>) (family reference; exact base not listed)  
**Model Card:** [stable-diffusion-3.5-controlnets](<https://huggingface.co/stabilityai/stable-diffusion-3.5-controlnets>)  
**Model Type:** ControlNet  
**Model Base:** SD3.5  
**Model Path:** controlnet/SD3.5  
**Model File Name:** [sd3.5\_large\_controlnet\_blur.safetensors](<https://huggingface.co/stabilityai/stable-diffusion-3.5-controlnets/tree/main>)  
**Model Size:** 8.65GB

---

**Model Name:** [stabilityai/SD3.5-Large-Controlnet-Canny](<https://huggingface.co/stabilityai/stable-diffusion-3.5-controlnets/tree/main>)  
**Base Model:** [Stable Diffusion 3.5](<https://huggingface.co/stabilityai/stable-diffusion-3.5-large>) (family reference; exact base not listed)  
**Model Card:** [stable-diffusion-3.5-controlnets](<https://huggingface.co/stabilityai/stable-diffusion-3.5-controlnets>)  
**Model Type:** ControlNet  
**Model Base:** SD3.5  
**Model Path:** controlnet/SD3.5  
**Model File Name:** [sd3.5\_large\_controlnet\_canny.safetensors](<https://huggingface.co/stabilityai/stable-diffusion-3.5-controlnets/tree/main>)  
**Model Size:** 8.65GB

---

**Model Name:** [stabilityai/SD3.5-Large-Controlnet-Depth](<https://huggingface.co/stabilityai/stable-diffusion-3.5-controlnets/tree/main>)  
**Base Model:** [Stable Diffusion 3.5](<https://huggingface.co/stabilityai/stable-diffusion-3.5-large>) (family reference; exact base not listed)  
**Model Card:** [stable-diffusion-3.5-controlnets](<https://huggingface.co/stabilityai/stable-diffusion-3.5-controlnets>)  
**Model Type:** ControlNet  
**Model Base:** SD3.5  
**Model Path:** controlnet/SD3.5  
**Model File Name:** [sd3.5\_large\_controlnet\_depth.safetensors](<https://huggingface.co/stabilityai/stable-diffusion-3.5-controlnets/tree/main>)  
**Model Size:** 8.65GB

---

**Model Name:** [TTPlanet/TTPLanet\_SDXL\_Controlnet\_Tile\_Realistic v2 (fp16)](<https://huggingface.co/TTPlanet/TTPLanet_SDXL_Controlnet_Tile_Realistic/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [TTPLanet\_SDXL\_Controlnet\_Tile\_Realistic](<https://huggingface.co/TTPlanet/TTPLanet_SDXL_Controlnet_Tile_Realistic>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [TTPLANET\_Controlnet\_Tile\_realistic\_v2\_fp16.safetensors](<https://huggingface.co/TTPlanet/TTPLanet_SDXL_Controlnet_Tile_Realistic/tree/main>)  
**Model Size:** 2.50GB

---

**Model Name:** [TTPlanet/TTPLanet\_SDXL\_Controlnet\_Tile\_Realistic v2 (rank256)](<https://huggingface.co/TTPlanet/TTPLanet_SDXL_Controlnet_Tile_Realistic/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [TTPLanet\_SDXL\_Controlnet\_Tile\_Realistic](<https://huggingface.co/TTPlanet/TTPLanet_SDXL_Controlnet_Tile_Realistic>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [TTPLANET\_Controlnet\_Tile\_realistic\_v2\_rank256.safetensors](<https://huggingface.co/TTPlanet/TTPLanet_SDXL_Controlnet_Tile_Realistic/tree/main>)  
**Model Size:** 774.4MB

---

**Model Name:** [xinsir/ControlNet Depth SDXL, support zoe, midias](<https://huggingface.co/xinsir/controlnet-depth-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [controlnet-depth-sdxl-1.0](<https://huggingface.co/xinsir/controlnet-depth-sdxl-1.0>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL/controlnet-depth-sdxl-1.0  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/xinsir/controlnet-depth-sdxl-1.0/tree/main>)  
**Model Size:** 2.50GB

---

**Model Name:** [xinsir/ControlNet Tile SDXL](<https://huggingface.co/xinsir/controlnet-tile-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [controlnet-tile-sdxl-1.0](<https://huggingface.co/xinsir/controlnet-tile-sdxl-1.0>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL/controlnet-tile-sdxl-1.0  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/xinsir/controlnet-tile-sdxl-1.0/tree/main>)  
**Model Size:** 2.50GB

---

**Model Name:** [xinsir/ControlNet++: All-in-one ControlNet](<https://huggingface.co/xinsir/controlnet-union-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [controlnet-union-sdxl-1.0](<https://huggingface.co/xinsir/controlnet-union-sdxl-1.0>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL/controlnet-union-sdxl-1.0  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/xinsir/controlnet-union-sdxl-1.0/tree/main>)  
**Model Size:** 2.50GB

---

**Model Name:** [xinsir/ControlNet++: All-in-one ControlNet (ProMax model)](<https://huggingface.co/xinsir/controlnet-union-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [controlnet-union-sdxl-1.0](<https://huggingface.co/xinsir/controlnet-union-sdxl-1.0>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL/controlnet-union-sdxl-1.0  
**Model File Name:** [diffusion\_pytorch\_model\_promax.safetensors](<https://huggingface.co/xinsir/controlnet-union-sdxl-1.0/tree/main>)  
**Model Size:** 2.50GB

---

**Model Name:** [xinsir/Controlnet-Canny-Sdxl-1.0 (V2)](<https://huggingface.co/xinsir/controlnet-canny-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [controlnet-canny-sdxl-1.0](<https://huggingface.co/xinsir/controlnet-canny-sdxl-1.0>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL/controlnet-canny-sdxl-1.0  
**Model File Name:** [diffusion\_pytorch\_model\_V2.safetensors](<https://huggingface.co/xinsir/controlnet-canny-sdxl-1.0/tree/main>)  
**Model Size:** 2.50GB

---

**Model Name:** [xinsir/Controlnet-Openpose-Sdxl-1.0](<https://huggingface.co/xinsir/controlnet-openpose-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [controlnet-openpose-sdxl-1.0](<https://huggingface.co/xinsir/controlnet-openpose-sdxl-1.0>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL/controlnet-openpose-sdxl-1.0  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/xinsir/controlnet-openpose-sdxl-1.0/tree/main>)  
**Model Size:** 2.50GB

---

**Model Name:** [xinsir/Controlnet-Openpose-Sdxl-1.0 (Ver. twins)](<https://huggingface.co/xinsir/controlnet-openpose-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [controlnet-openpose-sdxl-1.0](<https://huggingface.co/xinsir/controlnet-openpose-sdxl-1.0>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL/controlnet-openpose-sdxl-1.0  
**Model File Name:** [diffusion\_pytorch\_model\_twins.safetensors](<https://huggingface.co/xinsir/controlnet-openpose-sdxl-1.0/tree/main>)  
**Model Size:** 2.50GB

---

**Model Name:** [xinsir/Controlnet-Scribble-Sdxl-1.0](<https://huggingface.co/xinsir/controlnet-scribble-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [controlnet-scribble-sdxl-1.0](<https://huggingface.co/xinsir/controlnet-scribble-sdxl-1.0>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL/controlnet-scribble-sdxl-1.0  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/xinsir/controlnet-scribble-sdxl-1.0/tree/main>)  
**Model Size:** 2.50GB

---

**Model Name:** [xinsir/Controlnet-Scribble-Sdxl-1.0-Anime](<https://huggingface.co/xinsir/anime-painter/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [anime-painter](<https://huggingface.co/xinsir/anime-painter>)  
**Model Type:** ControlNet  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL/controlnet-scribble-sdxl-1.0-anime  
**Model File Name:** [diffusion\_pytorch\_model.safetensors](<https://huggingface.co/xinsir/anime-painter/tree/main>)  
**Model Size:** 2.50GB

---

**Model Name:** [XLabs-AI/flux-canny-controlnet-v3.safetensors](<https://huggingface.co/XLabs-AI/flux-controlnet-collections/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [flux-controlnet-collections](<https://huggingface.co/XLabs-AI/flux-controlnet-collections>)  
**Model Type:** ControlNet  
**Model Base:** FLUX.1  
**Model Path:** xlabs/controlnets  
**Model File Name:** [flux-canny-controlnet-v3.safetensors](<https://huggingface.co/XLabs-AI/flux-controlnet-collections/tree/main>)  
**Model Size:** 1.49GB

---

**Model Name:** [XLabs-AI/flux-depth-controlnet-v3.safetensors](<https://huggingface.co/XLabs-AI/flux-controlnet-collections/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [flux-controlnet-collections](<https://huggingface.co/XLabs-AI/flux-controlnet-collections>)  
**Model Type:** ControlNet  
**Model Base:** FLUX.1  
**Model Path:** xlabs/controlnets  
**Model File Name:** [flux-depth-controlnet-v3.safetensors](<https://huggingface.co/XLabs-AI/flux-controlnet-collections/tree/main>)  
**Model Size:** 1.49GB

---

**Model Name:** [XLabs-AI/flux-hed-controlnet-v3.safetensors](<https://huggingface.co/XLabs-AI/flux-controlnet-collections/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [flux-controlnet-collections](<https://huggingface.co/XLabs-AI/flux-controlnet-collections>)  
**Model Type:** ControlNet  
**Model Base:** FLUX.1  
**Model Path:** xlabs/controlnets  
**Model File Name:** [flux-hed-controlnet-v3.safetensors](<https://huggingface.co/XLabs-AI/flux-controlnet-collections/tree/main>)  
**Model Size:** 1.49GB

---

## Embedding

**Model Name:** [bad\_prompt Negative Embedding](<https://civitai.com/models/55700/badprompt-negative-embedding>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [badprompt-negative-embedding](<https://civitai.com/models/55700/badprompt-negative-embedding>)  
**Model Type:** Embedding  
**Model Base:** SD1.5  
**Model Path:** embeddings/SD1.5  
**Model File Name:** [bad\_prompt\_version2-neg.pt](<https://civitai.com/api/download/models/60095>)  
**Model Size:** 25KB

---

**Model Name:** [Deep Negative V1.75](<https://civitai.com/models/4629/deep-negative-v1x>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [deep-negative-v1x](<https://civitai.com/models/4629/deep-negative-v1x>)  
**Model Type:** Embedding  
**Model Base:** SD1.5  
**Model Path:** embeddings/SD1.5  
**Model File Name:** [ng\_deepnegative\_v1\_75t.pt](<https://civitai.com/api/download/models/5637>)  
**Model Size:** 226KB

---

**Model Name:** [EasyNegative](<https://civitai.com/models/7808/easynegative>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [easynegative](<https://civitai.com/models/7808/easynegative>)  
**Model Type:** Embedding  
**Model Base:** SD1.5  
**Model Path:** embeddings/SD1.5  
**Model File Name:** [easynegative.safetensors](<https://civitai.com/api/download/models/9208>)  
**Model Size:** 25KB

---

**Model Name:** [negative\_hand Negative Embedding](<https://civitai.com/models/56519/negativehand-negative-embedding>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [negativehand-negative-embedding](<https://civitai.com/models/56519/negativehand-negative-embedding>)  
**Model Type:** Embedding  
**Model Base:** SD1.5  
**Model Path:** embeddings/SD1.5  
**Model File Name:** [negative\_hand-neg.pt](<https://civitai.com/api/download/models/60938>)  
**Model Size:** 25KB

---

## Upscale

**Model Name:** [4x-AnimeSharp](<https://huggingface.co/Kim2091/AnimeSharp/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [AnimeSharp](<https://huggingface.co/Kim2091/AnimeSharp/>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** default  
**Model File Name:** [4x-AnimeSharp.pth](<https://huggingface.co/Kim2091/AnimeSharp/tree/main>)  
**Model Size:** 67.0MB

---

**Model Name:** [4x-UltraSharp](<https://huggingface.co/Kim2091/UltraSharp/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [UltraSharp](<https://huggingface.co/Kim2091/UltraSharp/>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** default  
**Model File Name:** [4x-UltraSharp.pth](<https://huggingface.co/Kim2091/UltraSharp/tree/main>)  
**Model Size:** 67.0MB

---

**Model Name:** [4x\_foolhardy\_Remacri](<https://huggingface.co/FacehugmanIII/4x_foolhardy_Remacri/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [4x\_foolhardy\_Remacri](<https://huggingface.co/FacehugmanIII/4x_foolhardy_Remacri>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** default  
**Model File Name:** [4x\_foolhardy\_Remacri.pth](<https://huggingface.co/FacehugmanIII/4x_foolhardy_Remacri/tree/main>)  
**Model Size:** 67.0MB

---

**Model Name:** [4x\_NMKD-Siax\_200k](<https://huggingface.co/gemasai/4x_NMKD-Siax_200k/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [4x\_NMKD-Siax\_200k](<https://huggingface.co/gemasai/4x_NMKD-Siax_200k>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** default  
**Model File Name:** [4x\_NMKD-Siax\_200k.pth](<https://huggingface.co/gemasai/4x_NMKD-Siax_200k/tree/main>)  
**Model Size:** 67.0MB

---

**Model Name:** [8x\_NMKD-Faces\_160000\_G](<https://huggingface.co/gemasai/8x_NMKD-Faces_160000_G/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [8x\_NMKD-Faces\_160000\_G](<https://huggingface.co/gemasai/8x_NMKD-Faces_160000_G/tree/main>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** default  
**Model File Name:** [8x\_NMKD-Faces\_160000\_G.pth](<https://huggingface.co/gemasai/8x_NMKD-Faces_160000_G/tree/main>)  
**Model Size:** 67.2MB

---

**Model Name:** [8x\_NMKD-Superscale\_150000\_G](<https://huggingface.co/uwg/upscaler/tree/main/ESRGAN>)  
**Base Model:** Not specified in registry  
**Model Card:** [upscaler](<https://huggingface.co/uwg/upscaler>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** default  
**Model File Name:** [8x\_NMKD-Superscale\_150000\_G.pth](<https://huggingface.co/uwg/upscaler/tree/main/ESRGAN>)  
**Model Size:** 67.1MB

---

**Model Name:** [ESRGAN x4](<https://huggingface.co/Afizi/ESRGAN_4x.pth/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [ESRGAN\_4x.pth](<https://huggingface.co/Afizi/ESRGAN_4x.pth>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** default  
**Model File Name:** [ESRGAN\_4x.pth](<https://huggingface.co/Afizi/ESRGAN_4x.pth/tree/main>)  
**Model Size:** 66.9MB

---

**Model Name:** [LDSR(Latent Diffusion Super Resolution)](<https://github.com/CompVis/latent-diffusion>)  
**Base Model:** Not specified in registry  
**Model Card:** [CompVis/latent-diffusion](<https://github.com/CompVis/latent-diffusion>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** upscale\_models/ldsr  
**Model File Name:** [last.ckpt](<https://heibox.uni-heidelberg.de/f/578df07c8fc04ffbadf3/?dl=1>)  
**Model Size:** 2.04GB

---

**Model Name:** [LTX-2 Spatial Upscaler](<https://huggingface.co/Lightricks/LTX-2/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** default  
**Model File Name:** [ltx-2-spatial-upscaler-x2-1.0.safetensors](<https://huggingface.co/Lightricks/LTX-2/tree/main>)  
**Model Size:** 996MB

---

**Model Name:** [LTX-2 Temporal Upscaler](<https://huggingface.co/Lightricks/LTX-2/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2](<https://huggingface.co/Lightricks/LTX-2>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** default  
**Model File Name:** [ltx-2-temporal-upscaler-x2-1.0.safetensors](<https://huggingface.co/Lightricks/LTX-2/tree/main>)  
**Model Size:** 262MB

---

**Model Name:** [LTX-2.3 Spatial Upscaler x1.5](<https://huggingface.co/Lightricks/LTX-2.3/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3](<https://huggingface.co/Lightricks/LTX-2.3>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** latent\_upscale\_models  
**Model File Name:** [ltx-2.3-spatial-upscaler-x1.5-1.0.safetensors](<https://huggingface.co/Lightricks/LTX-2.3/tree/main>)  
**Model Size:** 1.02GB

---

**Model Name:** [LTX-2.3 Spatial Upscaler x2 1.1](<https://huggingface.co/Lightricks/LTX-2.3/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3](<https://huggingface.co/Lightricks/LTX-2.3>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** latent\_upscale\_models  
**Model File Name:** [ltx-2.3-spatial-upscaler-x2-1.1.safetensors](<https://huggingface.co/Lightricks/LTX-2.3/tree/main>)  
**Model Size:** 0.93GB

---

**Model Name:** [LTX-2.3 Temporal Upscaler x2](<https://huggingface.co/Lightricks/LTX-2.3/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.3](<https://huggingface.co/Lightricks/LTX-2.3>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** latent\_upscale\_models  
**Model File Name:** [ltx-2.3-temporal-upscaler-x2-1.0.safetensors](<https://huggingface.co/Lightricks/LTX-2.3/tree/main>)  
**Model Size:** 0.24GB

---

**Model Name:** [LTX-2.5 Spatial Upscaler x2](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/latent_upscale_models>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.5](<https://huggingface.co/Lightricks/LTX-2.5>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** latent\_upscale\_models  
**Model File Name:** [ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/latent_upscale_models>)  
**Model Size:** 0.96GB

---

**Model Name:** [LTX-2.5 Temporal Upscaler x2](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/latent_upscale_models>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.5](<https://huggingface.co/Lightricks/LTX-2.5>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** latent\_upscale\_models  
**Model File Name:** [ltx-2.5-latent-temporal-upscaler-x2-bf16-1.0.safetensors](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/latent_upscale_models>)  
**Model Size:** 0.26GB

---

**Model Name:** [LTX-Video Spatial Upscaler v0.9.7](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-Video](<https://huggingface.co/Lightricks/LTX-Video>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** default  
**Model File Name:** [ltxv-spatial-upscaler-0.9.7.safetensors](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Model Size:** 505MB

---

**Model Name:** [LTX-Video Temporal Upscaler v0.9.7](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-Video](<https://huggingface.co/Lightricks/LTX-Video>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** default  
**Model File Name:** [ltxv-temporal-upscaler-0.9.7.safetensors](<https://huggingface.co/Lightricks/LTX-Video/tree/main>)  
**Model Size:** 524MB

---

**Model Name:** [RealESRGAN x2](<https://huggingface.co/ai-forever/Real-ESRGAN/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [Real-ESRGAN](<https://huggingface.co/ai-forever/Real-ESRGAN>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** default  
**Model File Name:** [RealESRGAN\_x2.pth](<https://huggingface.co/ai-forever/Real-ESRGAN/tree/main>)  
**Model Size:** 67.1MB

---

**Model Name:** [RealESRGAN x4](<https://huggingface.co/ai-forever/Real-ESRGAN/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [Real-ESRGAN](<https://huggingface.co/ai-forever/Real-ESRGAN>)  
**Model Type:** Upscale  
**Model Base:** upscale  
**Model Path:** default  
**Model File Name:** [RealESRGAN\_x4.pth](<https://huggingface.co/ai-forever/Real-ESRGAN/tree/main>)  
**Model Size:** 67.0MB

---

## AnimateDiff

**Model Name:** [AD\_Stabilized\_Motion/mm-Stabilized\_high.pth (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/manshoety/AD_Stabilized_Motion/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [AD\_Stabilized\_Motion](<https://huggingface.co/manshoety/AD_Stabilized_Motion>)  
**Model Type:** AnimateDiff  
**Model Base:** SD1.x  
**Model Path:** animatediff\_models  
**Model File Name:** [mm-Stabilized\_high.pth](<https://huggingface.co/manshoety/AD_Stabilized_Motion/tree/main>)  
**Model Size:** 1.67GB

---

**Model Name:** [AD\_Stabilized\_Motion/mm-Stabilized\_mid.pth (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/manshoety/AD_Stabilized_Motion/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [AD\_Stabilized\_Motion](<https://huggingface.co/manshoety/AD_Stabilized_Motion>)  
**Model Type:** AnimateDiff  
**Model Base:** SD1.x  
**Model Path:** animatediff\_models  
**Model File Name:** [mm-Stabilized\_mid.pth](<https://huggingface.co/manshoety/AD_Stabilized_Motion/tree/main>)  
**Model Size:** 1.67GB

---

**Model Name:** [animatediff/mm\_sd\_v15.ckpt (comfyui-animatediff) (Updated path)](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [animatediff](<https://huggingface.co/guoyww/animatediff>)  
**Model Type:** AnimateDiff  
**Model Base:** SD1.x  
**Model Path:** AnimateDiff  
**Model File Name:** [mm\_sd\_v15.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Model Size:** 1.67GB

---

**Model Name:** [animatediff/mm\_sd\_v15.ckpt (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [animatediff](<https://huggingface.co/guoyww/animatediff>)  
**Model Type:** AnimateDiff  
**Model Base:** SD1.x  
**Model Path:** animatediff\_models  
**Model File Name:** [mm\_sd\_v15.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Model Size:** 1.67GB

---

**Model Name:** [animatediff/mm\_sd\_v15\_v2.ckpt (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [animatediff](<https://huggingface.co/guoyww/animatediff>)  
**Model Type:** AnimateDiff  
**Model Base:** SD1.x  
**Model Path:** animatediff\_models  
**Model File Name:** [mm\_sd\_v15\_v2.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Model Size:** 1.82GB

---

**Model Name:** [animatediff/mm\_sdxl\_v10\_beta.ckpt (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [animatediff](<https://huggingface.co/guoyww/animatediff>)  
**Model Type:** AnimateDiff  
**Model Base:** SDXL  
**Model Path:** animatediff\_models  
**Model File Name:** [mm\_sdxl\_v10\_beta.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Model Size:** 950.1MB

---

**Model Name:** [animatediff/mmd\_sd\_v14.ckpt (comfyui-animatediff) (Updated path)](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [animatediff](<https://huggingface.co/guoyww/animatediff>)  
**Model Type:** AnimateDiff  
**Model Base:** SD1.x  
**Model Path:** AnimateDiff  
**Model File Name:** [mm\_sd\_v14.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Model Size:** 1.67GB

---

**Model Name:** [animatediff/mmd\_sd\_v14.ckpt (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [animatediff](<https://huggingface.co/guoyww/animatediff>)  
**Model Type:** AnimateDiff  
**Model Base:** SD1.x  
**Model Path:** animatediff\_models  
**Model File Name:** [mm\_sd\_v14.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Model Size:** 1.67GB

---

**Model Name:** [animatediff/v3\_sd15\_mm.ckpt (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [animatediff](<https://huggingface.co/guoyww/animatediff>)  
**Model Type:** AnimateDiff  
**Model Base:** SD1.x  
**Model Path:** animatediff\_models  
**Model File Name:** [v3\_sd15\_mm.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Model Size:** 1.67GB

---

**Model Name:** [CiaraRowles/temporaldiff-v1-animatediff.ckpt (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/CiaraRowles/TemporalDiff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [TemporalDiff](<https://huggingface.co/CiaraRowles/TemporalDiff>)  
**Model Type:** AnimateDiff  
**Model Base:** SD1.x  
**Model Path:** animatediff\_models  
**Model File Name:** [temporaldiff-v1-animatediff.ckpt](<https://huggingface.co/CiaraRowles/TemporalDiff/tree/main>)  
**Model Size:** 1.67GB

---

**Model Name:** [LongAnimatediff/lt\_long\_mm\_16\_64\_frames.ckpt (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/Lightricks/LongAnimateDiff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [LongAnimateDiff](<https://huggingface.co/Lightricks/LongAnimateDiff>)  
**Model Type:** AnimateDiff  
**Model Base:** SD1.x  
**Model Path:** animatediff\_models  
**Model File Name:** [lt\_long\_mm\_16\_64\_frames.ckpt](<https://huggingface.co/Lightricks/LongAnimateDiff/tree/main>)  
**Model Size:** 1.83GB

---

**Model Name:** [LongAnimatediff/lt\_long\_mm\_16\_64\_frames\_v1.1.ckpt (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/Lightricks/LongAnimateDiff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [LongAnimateDiff](<https://huggingface.co/Lightricks/LongAnimateDiff>)  
**Model Type:** AnimateDiff  
**Model Base:** SD1.x  
**Model Path:** animatediff\_models  
**Model File Name:** [lt\_long\_mm\_16\_64\_frames\_v1.1.ckpt](<https://huggingface.co/Lightricks/LongAnimateDiff/tree/main>)  
**Model Size:** 1.83GB

---

**Model Name:** [LongAnimatediff/lt\_long\_mm\_32\_frames.ckpt (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/Lightricks/LongAnimateDiff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [LongAnimateDiff](<https://huggingface.co/Lightricks/LongAnimateDiff>)  
**Model Type:** AnimateDiff  
**Model Base:** SD1.x  
**Model Path:** animatediff\_models  
**Model File Name:** [lt\_long\_mm\_32\_frames.ckpt](<https://huggingface.co/Lightricks/LongAnimateDiff/tree/main>)  
**Model Size:** 1.82GB

---

## AnimateDiff PIA

**Model Name:** [Leoxing/pia.ckpt](<https://huggingface.co/Leoxing/PIA/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [PIA](<https://huggingface.co/Leoxing/PIA/tree/main>)  
**Model Type:** AnimateDiff PIA  
**Model Base:** SD1.x  
**Model Path:** animatediff\_models  
**Model File Name:** [pia.ckpt](<https://huggingface.co/Leoxing/PIA/tree/main>)  
**Model Size:** 1.67GB

---

## BLIP\_MODEL

**Model Name:** [BLIP ImageCaption (COCO) w/ ViT-B and CapFilt-L](<https://github.com/salesforce/BLIP>)  
**Base Model:** Not specified in registry  
**Model Card:** [salesforce/BLIP](<https://github.com/salesforce/BLIP>)  
**Model Type:** BLIP\_MODEL  
**Model Base:** blip\_model  
**Model Path:** blip  
**Model File Name:** [model\_base\_capfilt\_large.pth](<https://storage.googleapis.com/sfr-vision-language-research/BLIP/models/model_base_capfilt_large.pth>)  
**Model Size:** 2.12GB

---

## CodeFormer

**Model Name:** [codeformer.pth](<https://github.com/sczhou/CodeFormer/releases>)  
**Base Model:** Not specified in registry  
**Model Card:** [sczhou/CodeFormer](<https://github.com/sczhou/CodeFormer/releases>)  
**Model Type:** CodeFormer  
**Model Base:** CodeFormer  
**Model Path:** facerestore\_models  
**Model File Name:** [codeformer.pth](<https://github.com/sczhou/CodeFormer/releases/download/v0.1.0/codeformer.pth>)  
**Model Size:** 376.6MB

---

## CustomNet

**Model Name:** [TencentARC/CustomNet Inpaint V1](<https://huggingface.co/TencentARC/CustomNet/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [CustomNet](<https://huggingface.co/TencentARC/CustomNet/tree/main>)  
**Model Type:** CustomNet  
**Model Base:** CustomNet  
**Model Path:** checkpoints/customnet  
**Model File Name:** [customnet\_inpaint\_v1.pt](<https://huggingface.co/TencentARC/CustomNet/tree/main>)  
**Model Size:** 5.71GB

---

**Model Name:** [TencentARC/CustomNet V1](<https://huggingface.co/TencentARC/CustomNet/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [CustomNet](<https://huggingface.co/TencentARC/CustomNet/tree/main>)  
**Model Type:** CustomNet  
**Model Base:** CustomNet  
**Model Path:** checkpoints/customnet  
**Model File Name:** [customnet\_v1.pt](<https://huggingface.co/TencentARC/CustomNet/tree/main>)  
**Model Size:** 5.71GB

---

## deepbump

**Model Name:** [Deepbump](<https://github.com/HugoTini/DeepBump>)  
**Base Model:** Not specified in registry  
**Model Card:** [HugoTini/DeepBump](<https://github.com/HugoTini/DeepBump>)  
**Model Type:** deepbump  
**Model Base:** deepbump  
**Model Path:** deepbump  
**Model File Name:** [deepbump256.onnx](<https://github.com/HugoTini/DeepBump/raw/master/deepbump256.onnx>)  
**Model Size:** 26.7MB

---

## Depth Anything

**Model Name:** [kijai/DepthAnythingV2 (vitb/fp16)](<https://huggingface.co/Kijai/DepthAnythingV2-safetensors/tree/main>)  
**Base Model:** [Depth Anything](<https://github.com/LiheYoung/Depth-Anything>) (family reference; exact base not listed)  
**Model Card:** [DepthAnythingV2-safetensors](<https://huggingface.co/Kijai/DepthAnythingV2-safetensors/tree/main>)  
**Model Type:** Depth Anything  
**Model Base:** depthanything  
**Model Path:** depthanything  
**Model File Name:** [depth\_anything\_v2\_vitb\_fp16.safetensors](<https://huggingface.co/Kijai/DepthAnythingV2-safetensors/tree/main>)  
**Model Size:** 195.0MB

---

**Model Name:** [kijai/DepthAnythingV2 (vitb/fp32)](<https://huggingface.co/Kijai/DepthAnythingV2-safetensors/tree/main>)  
**Base Model:** [Depth Anything](<https://github.com/LiheYoung/Depth-Anything>) (family reference; exact base not listed)  
**Model Card:** [DepthAnythingV2-safetensors](<https://huggingface.co/Kijai/DepthAnythingV2-safetensors/tree/main>)  
**Model Type:** Depth Anything  
**Model Base:** depthanything  
**Model Path:** depthanything  
**Model File Name:** [depth\_anything\_v2\_vitb\_fp32.safetensors](<https://huggingface.co/Kijai/DepthAnythingV2-safetensors/tree/main>)  
**Model Size:** 389.9MB

---

**Model Name:** [kijai/DepthAnythingV2 (vitb/fp32)](<https://huggingface.co/Kijai/DepthAnythingV2-safetensors/tree/main>)  
**Base Model:** [Depth Anything](<https://github.com/LiheYoung/Depth-Anything>) (family reference; exact base not listed)  
**Model Card:** [DepthAnythingV2-safetensors](<https://huggingface.co/Kijai/DepthAnythingV2-safetensors/tree/main>)  
**Model Type:** Depth Anything  
**Model Base:** depthanything  
**Model Path:** depthanything  
**Model File Name:** [depth\_anything\_v2\_vits\_fp32.safetensors](<https://huggingface.co/Kijai/DepthAnythingV2-safetensors/tree/main>)  
**Model Size:** 99.2MB

---

**Model Name:** [kijai/DepthAnythingV2 (vitl/fp16)](<https://huggingface.co/Kijai/DepthAnythingV2-safetensors/tree/main>)  
**Base Model:** [Depth Anything](<https://github.com/LiheYoung/Depth-Anything>) (family reference; exact base not listed)  
**Model Card:** [DepthAnythingV2-safetensors](<https://huggingface.co/Kijai/DepthAnythingV2-safetensors/tree/main>)  
**Model Type:** Depth Anything  
**Model Base:** depthanything  
**Model Path:** depthanything  
**Model File Name:** [depth\_anything\_v2\_vitl\_fp16.safetensors](<https://huggingface.co/Kijai/DepthAnythingV2-safetensors/tree/main>)  
**Model Size:** 670.7MB

---

**Model Name:** [kijai/DepthAnythingV2 (vitl/fp32)](<https://huggingface.co/Kijai/DepthAnythingV2-safetensors/tree/main>)  
**Base Model:** [Depth Anything](<https://github.com/LiheYoung/Depth-Anything>) (family reference; exact base not listed)  
**Model Card:** [DepthAnythingV2-safetensors](<https://huggingface.co/Kijai/DepthAnythingV2-safetensors/tree/main>)  
**Model Type:** Depth Anything  
**Model Base:** depthanything  
**Model Path:** depthanything  
**Model File Name:** [depth\_anything\_v2\_vitl\_fp32.safetensors](<https://huggingface.co/Kijai/DepthAnythingV2-safetensors/tree/main>)  
**Model Size:** 1.34GB

---

**Model Name:** [kijai/DepthAnythingV2 (vits/fp16)](<https://huggingface.co/Kijai/DepthAnythingV2-safetensors/tree/main>)  
**Base Model:** [Depth Anything](<https://github.com/LiheYoung/Depth-Anything>) (family reference; exact base not listed)  
**Model Card:** [DepthAnythingV2-safetensors](<https://huggingface.co/Kijai/DepthAnythingV2-safetensors/tree/main>)  
**Model Type:** Depth Anything  
**Model Base:** depthanything  
**Model Path:** depthanything  
**Model File Name:** [depth\_anything\_v2\_vits\_fp16.safetensors](<https://huggingface.co/Kijai/DepthAnythingV2-safetensors/tree/main>)  
**Model Size:** 49.6MB

---

## depth-pro

**Model Name:** [Depth Pro model](<https://huggingface.co/spacepxl/ml-depth-pro/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [ml-depth-pro](<https://huggingface.co/spacepxl/ml-depth-pro>)  
**Model Type:** depth-pro  
**Model Base:** depth-pro  
**Model Path:** depth/ml-depth-pro  
**Model File Name:** [depth\_pro.fp16.safetensors](<https://huggingface.co/spacepxl/ml-depth-pro/tree/main>)  
**Model Size:** 1.9GB

---

## efficient\_sam

**Model Name:** [efficient\_sam\_s\_cpu.jit \[ComfyUI-YoloWorld-EfficientSAM\]](<https://huggingface.co/camenduru/YoloWorld-EfficientSAM/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [YoloWorld-EfficientSAM](<https://huggingface.co/camenduru/YoloWorld-EfficientSAM/tree/main>)  
**Model Type:** efficient\_sam  
**Model Base:** efficient\_sam  
**Model Path:** yolo\_world  
**Model File Name:** [efficient\_sam\_s\_cpu.jit](<https://huggingface.co/camenduru/YoloWorld-EfficientSAM/tree/main>)  
**Model Size:** 106.0MB

---

**Model Name:** [efficient\_sam\_s\_gpu.jit \[ComfyUI-YoloWorld-EfficientSAM\]](<https://huggingface.co/camenduru/YoloWorld-EfficientSAM/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [YoloWorld-EfficientSAM](<https://huggingface.co/camenduru/YoloWorld-EfficientSAM/tree/main>)  
**Model Type:** efficient\_sam  
**Model Base:** efficient\_sam  
**Model Path:** yolo\_world  
**Model File Name:** [efficient\_sam\_s\_gpu.jit](<https://huggingface.co/camenduru/YoloWorld-EfficientSAM/tree/main>)  
**Model Size:** 106.0MB

---

## Face Restore

**Model Name:** [GFPGAN 1.3](<https://github.com/TencentARC/GFPGAN>)  
**Base Model:** Not specified in registry  
**Model Card:** [TencentARC/GFPGAN](<https://github.com/TencentARC/GFPGAN>)  
**Model Type:** Face Restore  
**Model Base:** face\_restore  
**Model Path:** face\_restore  
**Model File Name:** [GFPGANv1.3.pth](<https://github.com/TencentARC/GFPGAN/releases/download/v1.3.0/GFPGANv1.3.pth>)  
**Model Size:** 348.6MB

---

**Model Name:** [GFPGAN 1.4](<https://github.com/TencentARC/GFPGAN>)  
**Base Model:** Not specified in registry  
**Model Card:** [TencentARC/GFPGAN](<https://github.com/TencentARC/GFPGAN>)  
**Model Type:** Face Restore  
**Model Base:** face\_restore  
**Model Path:** face\_restore  
**Model File Name:** [GFPGANv1.4.pth](<https://github.com/TencentARC/GFPGAN/releases/download/v1.3.0/GFPGANv1.4.pth>)  
**Model Size:** 348.6MB

---

**Model Name:** [RestoreFormer](<https://github.com/TencentARC/GFPGAN>)  
**Base Model:** Not specified in registry  
**Model Card:** [TencentARC/GFPGAN](<https://github.com/TencentARC/GFPGAN>)  
**Model Type:** Face Restore  
**Model Base:** face\_restore  
**Model Path:** face\_restore  
**Model File Name:** [RestoreFormer.pth](<https://github.com/TencentARC/GFPGAN/releases/download/v1.3.4/RestoreFormer.pth>)  
**Model Size:** 290.8MB

---

## facexlib

**Model Name:** [detection\_mobilenet0.25\_Final.pth](<https://github.com/xinntao/facexlib>)  
**Base Model:** Not specified in registry  
**Model Card:** [xinntao/facexlib](<https://github.com/xinntao/facexlib>)  
**Model Type:** facexlib  
**Model Base:** facexlib  
**Model Path:** facerestore\_models  
**Model File Name:** [detection\_mobilenet0.25\_Final.pth](<https://github.com/xinntao/facexlib/releases/download/v0.1.0/detection_mobilenet0.25_Final.pth>)  
**Model Size:** 1.79MB

---

**Model Name:** [detection\_Resnet50\_Final.pth](<https://github.com/xinntao/facexlib>)  
**Base Model:** Not specified in registry  
**Model Card:** [xinntao/facexlib](<https://github.com/xinntao/facexlib>)  
**Model Type:** facexlib  
**Model Base:** facexlib  
**Model Path:** facerestore\_models  
**Model File Name:** [detection\_Resnet50\_Final.pth](<https://github.com/xinntao/facexlib/releases/download/v0.1.0/detection_Resnet50_Final.pth>)  
**Model Size:** 109.5MB

---

**Model Name:** [yolov5l-face.pth](<https://github.com/xinntao/facexlib>)  
**Base Model:** Not specified in registry  
**Model Card:** [xinntao/facexlib](<https://github.com/xinntao/facexlib>)  
**Model Type:** facexlib  
**Model Base:** facexlib  
**Model Path:** facedetection  
**Model File Name:** [yolov5l-face.pth](<https://github.com/sczhou/CodeFormer/releases/download/v0.1.0/yolov5l-face.pth>)  
**Model Size:** 187.0MB

---

**Model Name:** [yolov5n-face.pth](<https://github.com/xinntao/facexlib>)  
**Base Model:** Not specified in registry  
**Model Card:** [xinntao/facexlib](<https://github.com/xinntao/facexlib>)  
**Model Type:** facexlib  
**Model Base:** facexlib  
**Model Path:** facedetection  
**Model File Name:** [yolov5n-face.pth](<https://github.com/sczhou/CodeFormer/releases/download/v0.1.0/yolov5n-face.pth>)  
**Model Size:** 7.15MB

---

## FramePackI2V

**Model Name:** [lllyasviel/FramePackI2V\_HY](<https://huggingface.co/lllyasviel/FramePackI2V_HY>)  
**Base Model:** Not specified in registry  
**Model Card:** [FramePackI2V\_HY](<https://huggingface.co/lllyasviel/FramePackI2V_HY>)  
**Model Type:** FramePackI2V  
**Model Base:** FramePackI2V  
**Model Path:** diffusers/lllyasviel  
**Model File Name:** [\<huggingface\>](<https://huggingface.co/lllyasviel/FramePackI2V_HY>)  
**Model Size:** 25.75GB

---

## GFPGAN

**Model Name:** [GFPGANv1.4.pth](<https://github.com/TencentARC/GFPGAN/releases>)  
**Base Model:** Not specified in registry  
**Model Card:** [TencentARC/GFPGAN](<https://github.com/TencentARC/GFPGAN/releases>)  
**Model Type:** GFPGAN  
**Model Base:** GFPGAN  
**Model Path:** facerestore\_models  
**Model File Name:** [GFPGANv1.4.pth](<https://github.com/TencentARC/GFPGAN/releases/download/v1.3.4/GFPGANv1.4.pth>)  
**Model Size:** 348.6MB

---

## GLIGEN

**Model Name:** [GLIGEN textbox (fp16; pruned)](<https://huggingface.co/comfyanonymous/GLIGEN_pruned_safetensors/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [GLIGEN\_pruned\_safetensors](<https://huggingface.co/comfyanonymous/GLIGEN_pruned_safetensors>)  
**Model Type:** GLIGEN  
**Model Base:** SD1.5  
**Model Path:** gligen/SD1.5  
**Model File Name:** [gligen\_sd14\_textbox\_pruned\_fp16.safetensors](<https://huggingface.co/comfyanonymous/GLIGEN_pruned_safetensors/tree/main>)  
**Model Size:** 418.2MB

---

## GroundingDINO

**Model Name:** [GroundingDINO SwinT OGC - CFG File](<https://huggingface.co/ShilongLiu/GroundingDINO/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [GroundingDINO](<https://huggingface.co/ShilongLiu/GroundingDINO/resolve/main/GroundingDINO_SwinT_OGC.cfg.py>)  
**Model Type:** GroundingDINO  
**Model Base:** DINO  
**Model Path:** groundingdino  
**Model File Name:** [GroundingDINO\_SwinT\_OGC.cfg.py](<https://huggingface.co/ShilongLiu/GroundingDINO/tree/main>)  
**Model Size:** 1.01KB

---

**Model Name:** [GroundingDINO SwinT OGC - Model](<https://huggingface.co/ShilongLiu/GroundingDINO/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [GroundingDINO](<https://huggingface.co/ShilongLiu/GroundingDINO>)  
**Model Type:** GroundingDINO  
**Model Base:** DINO  
**Model Path:** groundingdino  
**Model File Name:** [groundingdino\_swint\_ogc.pth](<https://huggingface.co/ShilongLiu/GroundingDINO/tree/main>)  
**Model Size:** 694.0MB

---

## IC-Light

**Model Name:** [IC-Light/fbc](<https://huggingface.co/lllyasviel/ic-light/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ic-light](<https://huggingface.co/lllyasviel/ic-light>)  
**Model Type:** IC-Light  
**Model Base:** SD1.5  
**Model Path:** diffusion\_models/IC-Light  
**Model File Name:** [iclight\_sd15\_fbc.safetensors](<https://huggingface.co/lllyasviel/ic-light/tree/main>)  
**Model Size:** 1.72GB

---

**Model Name:** [IC-Light/fc](<https://huggingface.co/lllyasviel/ic-light/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ic-light](<https://huggingface.co/lllyasviel/ic-light>)  
**Model Type:** IC-Light  
**Model Base:** SD1.5  
**Model Path:** diffusion\_models/IC-Light  
**Model File Name:** [iclight\_sd15\_fc.safetensors](<https://huggingface.co/lllyasviel/ic-light/tree/main>)  
**Model Size:** 1.72GB

---

**Model Name:** [IC-Light/fcon](<https://huggingface.co/lllyasviel/ic-light/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ic-light](<https://huggingface.co/lllyasviel/ic-light>)  
**Model Type:** IC-Light  
**Model Base:** SD1.5  
**Model Path:** diffusion\_models/IC-Light  
**Model File Name:** [iclight\_sd15\_fcon.safetensors](<https://huggingface.co/lllyasviel/ic-light/tree/main>)  
**Model Size:** 1.72GB

---

## InsightFace

**Model Name:** [1k3d68.onnx](<https://huggingface.co/MonsterMMORPG/tools/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [cubiq/ComfyUI\_InstantID](<https://github.com/cubiq/ComfyUI_InstantID#installation>)  
**Model Type:** InsightFace  
**Model Base:** inswapper  
**Model Path:** insightface/models/antelopev2  
**Model File Name:** [1k3d68.onnx](<https://huggingface.co/MonsterMMORPG/tools/tree/main>)  
**Model Size:** 143.6MB

---

**Model Name:** [1k3d68.onnx](<https://huggingface.co/public-data/insightface/tree/main/models/buffalo_l>)  
**Base Model:** Not specified in registry  
**Model Card:** [cubiq/ComfyUI\_IPAdapter\_plus](<https://github.com/cubiq/ComfyUI_IPAdapter_plus?tab=readme-ov-file#faceid>)  
**Model Type:** InsightFace  
**Model Base:** inswapper  
**Model Path:** insightface/models/buffalo\_l  
**Model File Name:** [1k3d68.onnx](<https://huggingface.co/public-data/insightface/tree/main/models/buffalo_l>)  
**Model Size:** 143.6MB

---

**Model Name:** [2d106det.onnx](<https://huggingface.co/MonsterMMORPG/tools/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [cubiq/ComfyUI\_InstantID](<https://github.com/cubiq/ComfyUI_InstantID#installation>)  
**Model Type:** InsightFace  
**Model Base:** inswapper  
**Model Path:** insightface/models/antelopev2  
**Model File Name:** [2d106det.onnx](<https://huggingface.co/MonsterMMORPG/tools/tree/main>)  
**Model Size:** 5.03MB

---

**Model Name:** [2d106det.onnx](<https://huggingface.co/public-data/insightface/tree/main/models/buffalo_l>)  
**Base Model:** Not specified in registry  
**Model Card:** [cubiq/ComfyUI\_IPAdapter\_plus](<https://github.com/cubiq/ComfyUI_IPAdapter_plus?tab=readme-ov-file#faceid>)  
**Model Type:** InsightFace  
**Model Base:** inswapper  
**Model Path:** insightface/models/buffalo\_l  
**Model File Name:** [2d106det.onnx](<https://huggingface.co/public-data/insightface/tree/main/models/buffalo_l>)  
**Model Size:** 5.03MB

---

**Model Name:** [det\_10g.onnx](<https://huggingface.co/public-data/insightface/tree/main/models/buffalo_l>)  
**Base Model:** Not specified in registry  
**Model Card:** [cubiq/ComfyUI\_IPAdapter\_plus](<https://github.com/cubiq/ComfyUI_IPAdapter_plus?tab=readme-ov-file#faceid>)  
**Model Type:** InsightFace  
**Model Base:** inswapper  
**Model Path:** insightface/models/buffalo\_l  
**Model File Name:** [det\_10g.onnx](<https://huggingface.co/public-data/insightface/tree/main/models/buffalo_l>)  
**Model Size:** 16.9MB

---

**Model Name:** [genderage.onnx](<https://huggingface.co/MonsterMMORPG/tools/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [cubiq/ComfyUI\_InstantID](<https://github.com/cubiq/ComfyUI_InstantID#installation>)  
**Model Type:** InsightFace  
**Model Base:** inswapper  
**Model Path:** insightface/models/antelopev2  
**Model File Name:** [genderage.onnx](<https://huggingface.co/MonsterMMORPG/tools/tree/main>)  
**Model Size:** 1.32MB

---

**Model Name:** [genderage.onnx](<https://huggingface.co/public-data/insightface/tree/main/models/buffalo_l>)  
**Base Model:** Not specified in registry  
**Model Card:** [cubiq/ComfyUI\_IPAdapter\_plus](<https://github.com/cubiq/ComfyUI_IPAdapter_plus?tab=readme-ov-file#faceid>)  
**Model Type:** InsightFace  
**Model Base:** inswapper  
**Model Path:** insightface/models/buffalo\_l  
**Model File Name:** [genderage.onnx](<https://huggingface.co/public-data/insightface/tree/main/models/buffalo_l>)  
**Model Size:** 1.32MB

---

**Model Name:** [glintr100.onnx](<https://huggingface.co/MonsterMMORPG/tools/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [cubiq/ComfyUI\_InstantID](<https://github.com/cubiq/ComfyUI_InstantID#installation>)  
**Model Type:** InsightFace  
**Model Base:** inswapper  
**Model Path:** insightface/models/antelopev2  
**Model File Name:** [glintr100.onnx](<https://huggingface.co/MonsterMMORPG/tools/tree/main>)  
**Model Size:** 260.7MB

---

**Model Name:** [MonsterMMORPG/insightface (for InstantID)](<https://huggingface.co/MonsterMMORPG/tools/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [tools](<https://huggingface.co/MonsterMMORPG/tools/tree/main>)  
**Model Type:** InsightFace  
**Model Base:** SDXL  
**Model Path:** insightface/models  
**Model File Name:** [antelopev2.zip](<https://huggingface.co/MonsterMMORPG/tools/tree/main>)  
**Model Size:** 360.7MB

---

**Model Name:** [scrfd\_10g\_bnkps.onnx](<https://huggingface.co/MonsterMMORPG/tools/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [cubiq/ComfyUI\_InstantID](<https://github.com/cubiq/ComfyUI_InstantID#installation>)  
**Model Type:** InsightFace  
**Model Base:** inswapper  
**Model Path:** insightface/models/antelopev2  
**Model File Name:** [scrfd\_10g\_bnkps.onnx](<https://huggingface.co/MonsterMMORPG/tools/tree/main>)  
**Model Size:** 16.9MB

---

**Model Name:** [w600k\_r50.onnx](<https://huggingface.co/public-data/insightface/tree/main/models/buffalo_l>)  
**Base Model:** Not specified in registry  
**Model Card:** [cubiq/ComfyUI\_IPAdapter\_plus](<https://github.com/cubiq/ComfyUI_IPAdapter_plus?tab=readme-ov-file#faceid>)  
**Model Type:** InsightFace  
**Model Base:** inswapper  
**Model Path:** insightface/models/buffalo\_l  
**Model File Name:** [w600k\_r50.onnx](<https://huggingface.co/public-data/insightface/tree/main/models/buffalo_l>)  
**Model Size:** 174.4MB

---

## InstanceDiffusion

**Model Name:** [InstanceDiffusion/fusers](<https://huggingface.co/logtd/instance_diffusion/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [instance\_diffusion](<https://huggingface.co/logtd/instance_diffusion>)  
**Model Type:** InstanceDiffusion  
**Model Base:** SD1.5  
**Model Path:** instance\_models/fuser\_models  
**Model File Name:** [fusers.ckpt](<https://huggingface.co/logtd/instance_diffusion/tree/main>)  
**Model Size:** 832.1MB

---

**Model Name:** [InstanceDiffusion/position\_net](<https://huggingface.co/logtd/instance_diffusion/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [instance\_diffusion](<https://huggingface.co/logtd/instance_diffusion>)  
**Model Type:** InstanceDiffusion  
**Model Base:** SD1.5  
**Model Path:** instance\_models/positionnet\_models  
**Model File Name:** [position\_net.ckpt](<https://huggingface.co/logtd/instance_diffusion/tree/main>)  
**Model Size:** 643.2MB

---

**Model Name:** [InstanceDiffusion/scaleu](<https://huggingface.co/logtd/instance_diffusion/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [instance\_diffusion](<https://huggingface.co/logtd/instance_diffusion>)  
**Model Type:** InstanceDiffusion  
**Model Base:** SD1.5  
**Model Path:** instance\_models/scaleu\_models  
**Model File Name:** [scaleu.ckpt](<https://huggingface.co/logtd/instance_diffusion/tree/main>)  
**Model Size:** 53.1KB

---

## InstantID

**Model Name:** [InstantID/ip-adapter](<https://huggingface.co/InstantX/InstantID/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [InstantID](<https://huggingface.co/InstantX/InstantID>)  
**Model Type:** InstantID  
**Model Base:** SDXL  
**Model Path:** instantid/SDXL  
**Model File Name:** [ip-adapter.bin](<https://huggingface.co/InstantX/InstantID/tree/main>)  
**Model Size:** 1.69GB

---

**Model Name:** [ip-adapter.bin](<https://huggingface.co/InstantX/InstantID/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [InstantID](<https://huggingface.co/InstantX/InstantID>)  
**Model Type:** InstantID  
**Model Base:** SDXL  
**Model Path:** instantid  
**Model File Name:** [ip-adapter.bin](<https://huggingface.co/InstantX/InstantID/tree/main>)  
**Model Size:** 1.69GB

---

## IP-Adapter

**Model Name:** [InstantX/FLUX.1-dev-IP-Adapter](<https://huggingface.co/InstantX/FLUX.1-dev-IP-Adapter/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [FLUX.1-dev-IP-Adapter](<https://huggingface.co/InstantX/FLUX.1-dev-IP-Adapter>)  
**Model Type:** IP-Adapter  
**Model Base:** FLUX.1  
**Model Path:** ipadapter-flux  
**Model File Name:** [ip-adapter.bin](<https://huggingface.co/InstantX/FLUX.1-dev-IP-Adapter/tree/main>)  
**Model Size:** 5.29GB

---

**Model Name:** [ip-adapter-faceid-plus\_sd15.bin \[DEPRECATED\]](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter-FaceID](<https://huggingface.co/h94/IP-Adapter-FaceID>)  
**Model Type:** IP-Adapter  
**Model Base:** SD1.5  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter-faceid-plus\_sd15.bin](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Model Size:** 156.6MB

---

**Model Name:** [ip-adapter-faceid-plusv2\_sd15.bin](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter-FaceID](<https://huggingface.co/h94/IP-Adapter-FaceID>)  
**Model Type:** IP-Adapter  
**Model Base:** SD1.5  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter-faceid-plusv2\_sd15.bin](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Model Size:** 156.6MB

---

**Model Name:** [ip-adapter-faceid-plusv2\_sdxl.bin](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter-FaceID](<https://huggingface.co/h94/IP-Adapter-FaceID>)  
**Model Type:** IP-Adapter  
**Model Base:** SDXL  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter-faceid-plusv2\_sdxl.bin](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Model Size:** 1.49GB

---

**Model Name:** [ip-adapter-faceid-portrait-v11\_sd15.bin](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter-FaceID](<https://huggingface.co/h94/IP-Adapter-FaceID>)  
**Model Type:** IP-Adapter  
**Model Base:** SD1.5  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter-faceid-portrait-v11\_sd15.bin](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Model Size:** 64.6MB

---

**Model Name:** [ip-adapter-faceid-portrait\_sd15.bin \[DEPRECATED\]](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter-FaceID](<https://huggingface.co/h94/IP-Adapter-FaceID>)  
**Model Type:** IP-Adapter  
**Model Base:** SD1.5  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter-faceid-portrait\_sd15.bin](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Model Size:** 64.6MB

---

**Model Name:** [ip-adapter-faceid-portrait\_sdxl.bin](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter-FaceID](<https://huggingface.co/h94/IP-Adapter-FaceID>)  
**Model Type:** IP-Adapter  
**Model Base:** SDXL  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter-faceid-portrait\_sdxl.bin](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Model Size:** 749.8MB

---

**Model Name:** [ip-adapter-faceid-portrait\_sdxl\_unnorm.bin](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter-FaceID](<https://huggingface.co/h94/IP-Adapter-FaceID>)  
**Model Type:** IP-Adapter  
**Model Base:** SDXL  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter-faceid-portrait\_sdxl\_unnorm.bin](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Model Size:** 1.01GB

---

**Model Name:** [ip-adapter-faceid\_sd15.bin](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter-FaceID](<https://huggingface.co/h94/IP-Adapter-FaceID>)  
**Model Type:** IP-Adapter  
**Model Base:** SD1.5  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter-faceid\_sd15.bin](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Model Size:** 96.7MB

---

**Model Name:** [ip-adapter-faceid\_sdxl.bin](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter-FaceID](<https://huggingface.co/h94/IP-Adapter-FaceID>)  
**Model Type:** IP-Adapter  
**Model Base:** SDXL  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter-faceid\_sdxl.bin](<https://huggingface.co/h94/IP-Adapter-FaceID/tree/main>)  
**Model Size:** 1.07GB

---

**Model Name:** [ip-adapter-full-face\_sd15.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/models>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter](<https://huggingface.co/h94/IP-Adapter>)  
**Model Type:** IP-Adapter  
**Model Base:** SD1.5  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter-full-face\_sd15.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/models>)  
**Model Size:** 43.6MB

---

**Model Name:** [ip-adapter-plus-face\_sd15.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/models>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter](<https://huggingface.co/h94/IP-Adapter>)  
**Model Type:** IP-Adapter  
**Model Base:** SD1.5  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter-plus-face\_sd15.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/models>)  
**Model Size:** 98.2MB

---

**Model Name:** [ip-adapter-plus-face\_sdxl\_vit-h.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/sdxl_models>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter](<https://huggingface.co/h94/IP-Adapter>)  
**Model Type:** IP-Adapter  
**Model Base:** SDXL  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter-plus-face\_sdxl\_vit-h.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/sdxl_models>)  
**Model Size:** 847.5MB

---

**Model Name:** [ip-adapter-plus\_sd15.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/models>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter](<https://huggingface.co/h94/IP-Adapter>)  
**Model Type:** IP-Adapter  
**Model Base:** SD1.5  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter-plus\_sd15.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/models>)  
**Model Size:** 98.2MB

---

**Model Name:** [ip-adapter-plus\_sdxl\_vit-h.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/sdxl_models>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter](<https://huggingface.co/h94/IP-Adapter>)  
**Model Type:** IP-Adapter  
**Model Base:** SDXL  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter-plus\_sdxl\_vit-h.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/sdxl_models>)  
**Model Size:** 847.5MB

---

**Model Name:** [ip-adapter\_sd15.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/models>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter](<https://huggingface.co/h94/IP-Adapter>)  
**Model Type:** IP-Adapter  
**Model Base:** SD1.5  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter\_sd15.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/models>)  
**Model Size:** 44.6MB

---

**Model Name:** [ip-adapter\_sd15\_light.safetensors \[DEPRECATED\]](<https://huggingface.co/h94/IP-Adapter/tree/main/models>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter](<https://huggingface.co/h94/IP-Adapter>)  
**Model Type:** IP-Adapter  
**Model Base:** SD1.5  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter\_sd15\_light.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/models>)  
**Model Size:** 44.6MB

---

**Model Name:** [ip-adapter\_sd15\_light\_v11.bin](<https://huggingface.co/h94/IP-Adapter/tree/main/models>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter](<https://huggingface.co/h94/IP-Adapter>)  
**Model Type:** IP-Adapter  
**Model Base:** SD1.5  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter\_sd15\_light\_v11.bin](<https://huggingface.co/h94/IP-Adapter/tree/main/models>)  
**Model Size:** 44.6MB

---

**Model Name:** [ip-adapter\_sd15\_vit-G.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/models>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter](<https://huggingface.co/h94/IP-Adapter>)  
**Model Type:** IP-Adapter  
**Model Base:** SD1.5  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter\_sd15\_vit-G.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/models>)  
**Model Size:** 46.2MB

---

**Model Name:** [ip-adapter\_sdxl.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/sdxl_models>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter](<https://huggingface.co/h94/IP-Adapter>)  
**Model Type:** IP-Adapter  
**Model Base:** SDXL  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter\_sdxl.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/sdxl_models>)  
**Model Size:** 702.6MB

---

**Model Name:** [ip-adapter\_sdxl\_vit-h.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/sdxl_models>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [IP-Adapter](<https://huggingface.co/h94/IP-Adapter>)  
**Model Type:** IP-Adapter  
**Model Base:** SDXL  
**Model Path:** ipadapter  
**Model File Name:** [ip-adapter\_sdxl\_vit-h.safetensors](<https://huggingface.co/h94/IP-Adapter/tree/main/sdxl_models>)  
**Model Size:** 698.4MB

---

**Model Name:** [ip\_plus\_composition\_sd15.safetensors](<https://huggingface.co/ostris/ip-composition-adapter/tree/main>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [ip-composition-adapter](<https://huggingface.co/ostris/ip-composition-adapter>)  
**Model Type:** IP-Adapter  
**Model Base:** SD1.5  
**Model Path:** ipadapter  
**Model File Name:** [ip\_plus\_composition\_sd15.safetensors](<https://huggingface.co/ostris/ip-composition-adapter/tree/main>)  
**Model Size:** 98.2MB

---

**Model Name:** [ip\_plus\_composition\_sdxl.safetensors](<https://huggingface.co/ostris/ip-composition-adapter/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [ip-composition-adapter](<https://huggingface.co/ostris/ip-composition-adapter>)  
**Model Type:** IP-Adapter  
**Model Base:** SDXL  
**Model Path:** ipadapter  
**Model File Name:** [ip\_plus\_composition\_sdxl.safetensors](<https://huggingface.co/ostris/ip-composition-adapter/tree/main>)  
**Model Size:** 847.5MB

---

**Model Name:** [Kolors-IP-Adapter-FaceID-Plus.bin (Kwai-Kolors/Kolors-IP-Adapter-Plus)](<https://huggingface.co/Kwai-Kolors/Kolors-IP-Adapter-FaceID-Plus/tree/main>)  
**Base Model:** [Kolors](<https://github.com/Kwai-Kolors/Kolors>) (family reference; exact base not listed)  
**Model Card:** [Kolors-IP-Adapter-FaceID-Plus](<https://huggingface.co/Kwai-Kolors/Kolors-IP-Adapter-FaceID-Plus>)  
**Model Type:** IP-Adapter  
**Model Base:** Kolors  
**Model Path:** ipadapter  
**Model File Name:** [Kolors-IP-Adapter-FaceID-Plus.bin](<https://huggingface.co/Kwai-Kolors/Kolors-IP-Adapter-FaceID-Plus/tree/main>)  
**Model Size:** 2.39GB

---

**Model Name:** [Kolors-IP-Adapter-Plus.bin (Kwai-Kolors/Kolors-IP-Adapter-Plus)](<https://huggingface.co/Kwai-Kolors/Kolors-IP-Adapter-Plus/tree/main>)  
**Base Model:** [Kolors](<https://github.com/Kwai-Kolors/Kolors>) (family reference; exact base not listed)  
**Model Card:** [Kolors-IP-Adapter-Plus](<https://huggingface.co/Kwai-Kolors/Kolors-IP-Adapter-Plus>)  
**Model Type:** IP-Adapter  
**Model Base:** Kolors  
**Model Path:** ipadapter  
**Model File Name:** [Kolors-IP-Adapter-Plus.bin](<https://huggingface.co/Kwai-Kolors/Kolors-IP-Adapter-Plus/tree/main>)  
**Model Size:** 1.01GB

---

## Janus-Pro

**Model Name:** [deepseek-ai/Janus-Pro-1B](<https://huggingface.co/deepseek-ai/Janus-Pro-1B>)  
**Base Model:** [Janus](<https://github.com/deepseek-ai/Janus>) (family reference; exact base not listed)  
**Model Card:** [Janus-Pro-1B](<https://huggingface.co/deepseek-ai/Janus-Pro-1B>)  
**Model Type:** Janus-Pro  
**Model Base:** Janus-Pro  
**Model Path:** Janus-Pro  
**Model File Name:** [\<huggingface\>](<https://huggingface.co/deepseek-ai/Janus-Pro-1B>)  
**Model Size:** 7.8GB

---

**Model Name:** [deepseek-ai/Janus-Pro-7B](<https://huggingface.co/deepseek-ai/Janus-Pro-7B>)  
**Base Model:** [Janus](<https://github.com/deepseek-ai/Janus>) (family reference; exact base not listed)  
**Model Card:** [Janus-Pro-7B](<https://huggingface.co/deepseek-ai/Janus-Pro-7B>)  
**Model Type:** Janus-Pro  
**Model Base:** Janus-Pro  
**Model Path:** Janus-Pro  
**Model File Name:** [\<huggingface\>](<https://huggingface.co/deepseek-ai/Janus-Pro-7B>)  
**Model Size:** 14.85GB

---

## LLM

**Model Name:** [Kijai/ChatGLM3 (16bit)](<https://huggingface.co/Kijai/ChatGLM3-safetensors/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [ChatGLM3-safetensors](<https://huggingface.co/Kijai/ChatGLM3-safetensors/tree/main>)  
**Model Type:** LLM  
**Model Base:** ChatGLM3  
**Model Path:** LLM  
**Model File Name:** [chatglm3-fp16.safetensors](<https://huggingface.co/Kijai/ChatGLM3-safetensors/tree/main>)  
**Model Size:** 12.52GB

---

**Model Name:** [Kijai/ChatGLM3 (4bit)](<https://huggingface.co/Kijai/ChatGLM3-safetensors/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [ChatGLM3-safetensors](<https://huggingface.co/Kijai/ChatGLM3-safetensors/tree/main>)  
**Model Type:** LLM  
**Model Base:** ChatGLM3  
**Model Path:** LLM  
**Model File Name:** [chatglm3-4bit.safetensors](<https://huggingface.co/Kijai/ChatGLM3-safetensors/tree/main>)  
**Model Size:** 3.92GB

---

**Model Name:** [Kijai/ChatGLM3 (8bit)](<https://huggingface.co/Kijai/ChatGLM3-safetensors/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [ChatGLM3-safetensors](<https://huggingface.co/Kijai/ChatGLM3-safetensors/tree/main>)  
**Model Type:** LLM  
**Model Base:** ChatGLM3  
**Model Path:** LLM  
**Model File Name:** [chatglm3-8bit.safetensors](<https://huggingface.co/Kijai/ChatGLM3-safetensors/tree/main>)  
**Model Size:** 3.92GB

---

## Model Patch

**Model Name:** [LTX-2.5 Duration Head BF16](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/model_patches>)  
**Base Model:** Not specified in registry  
**Model Card:** [LTX-2.5](<https://huggingface.co/Lightricks/LTX-2.5>)  
**Model Type:** Model Patch  
**Model Base:** LTX-2.5  
**Model Path:** model\_patches  
**Model File Name:** [ltx-2.5-duration-head-bf16.safetensors](<https://huggingface.co/Lightricks/LTX-2.5/tree/main/model_patches>)  
**Model Size:** 3.84MB

---

## MoGe

**Model Name:** [kijai/MoGe\_ViT\_L\_fp16.safetensors](<https://huggingface.co/Kijai/MoGe_safetensors/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [MoGe\_safetensors](<https://huggingface.co/Kijai/MoGe_safetensors>)  
**Model Type:** MoGe  
**Model Base:** MoGe  
**Model Path:** MoGe  
**Model File Name:** [MoGe\_ViT\_L\_fp16.safetensors](<https://huggingface.co/Kijai/MoGe_safetensors/tree/main>)  
**Model Size:** 628MB

---

## Motion LoRA

**Model Name:** [animatediff/v2\_lora\_PanLeft.ckpt (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [animatediff](<https://huggingface.co/guoyww/animatediff>)  
**Model Type:** Motion LoRA  
**Model Base:** SD1.x  
**Model Path:** animatediff\_motion\_lora  
**Model File Name:** [v2\_lora\_PanLeft.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Model Size:** 77.5MB

---

**Model Name:** [animatediff/v2\_lora\_PanRight.ckpt (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [animatediff](<https://huggingface.co/guoyww/animatediff>)  
**Model Type:** Motion LoRA  
**Model Base:** SD1.x  
**Model Path:** animatediff\_motion\_lora  
**Model File Name:** [v2\_lora\_PanRight.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Model Size:** 77.5MB

---

**Model Name:** [animatediff/v2\_lora\_RollingAnticlockwise.ckpt (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [animatediff](<https://huggingface.co/guoyww/animatediff>)  
**Model Type:** Motion LoRA  
**Model Base:** SD1.x  
**Model Path:** animatediff\_motion\_lora  
**Model File Name:** [v2\_lora\_RollingAnticlockwise.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Model Size:** 77.5MB

---

**Model Name:** [animatediff/v2\_lora\_RollingClockwise.ckpt (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [animatediff](<https://huggingface.co/guoyww/animatediff>)  
**Model Type:** Motion LoRA  
**Model Base:** SD1.x  
**Model Path:** animatediff\_motion\_lora  
**Model File Name:** [v2\_lora\_RollingClockwise.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Model Size:** 77.5MB

---

**Model Name:** [animatediff/v2\_lora\_TiltDown.ckpt (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [animatediff](<https://huggingface.co/guoyww/animatediff>)  
**Model Type:** Motion LoRA  
**Model Base:** SD1.x  
**Model Path:** animatediff\_motion\_lora  
**Model File Name:** [v2\_lora\_TiltDown.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Model Size:** 77.5MB

---

**Model Name:** [animatediff/v2\_lora\_TiltUp.ckpt (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [animatediff](<https://huggingface.co/guoyww/animatediff>)  
**Model Type:** Motion LoRA  
**Model Base:** SD1.x  
**Model Path:** animatediff\_motion\_lora  
**Model File Name:** [v2\_lora\_TiltUp.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Model Size:** 77.5MB

---

**Model Name:** [animatediff/v2\_lora\_ZoomIn.ckpt (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [animatediff](<https://huggingface.co/guoyww/animatediff>)  
**Model Type:** Motion LoRA  
**Model Base:** SD1.x  
**Model Path:** animatediff\_motion\_lora  
**Model File Name:** [v2\_lora\_ZoomIn.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Model Size:** 77.5MB

---

**Model Name:** [animatediff/v2\_lora\_ZoomOut.ckpt (ComfyUI-AnimateDiff-Evolved) (Updated path)](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [animatediff](<https://huggingface.co/guoyww/animatediff>)  
**Model Type:** Motion LoRA  
**Model Base:** SD1.x  
**Model Path:** animatediff\_motion\_lora  
**Model File Name:** [v2\_lora\_ZoomOut.ckpt](<https://huggingface.co/guoyww/animatediff/tree/main>)  
**Model Size:** 77.5MB

---

## PhotoMaker

**Model Name:** [photomaker-v1.bin](<https://huggingface.co/TencentARC/PhotoMaker/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [PhotoMaker](<https://huggingface.co/TencentARC/PhotoMaker>)  
**Model Type:** PhotoMaker  
**Model Base:** SDXL  
**Model Path:** photomaker  
**Model File Name:** [photomaker-v1.bin](<https://huggingface.co/TencentARC/PhotoMaker/tree/main>)  
**Model Size:** 934.1MB

---

**Model Name:** [photomaker-v2.bin](<https://huggingface.co/TencentARC/PhotoMaker-V2/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [PhotoMaker-V2](<https://huggingface.co/TencentARC/PhotoMaker-V2>)  
**Model Type:** PhotoMaker  
**Model Base:** SDXL  
**Model Path:** photomaker  
**Model File Name:** [photomaker-v2.bin](<https://huggingface.co/TencentARC/PhotoMaker-V2/tree/main>)  
**Model Size:** 1.8GB

---

## PuLID

**Model Name:** [pulid\_flux\_v0.9.1.safetensors](<https://huggingface.co/guozinan/PuLID/tree/main>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [PuLID](<https://huggingface.co/guozinan/PuLID>)  
**Model Type:** PuLID  
**Model Base:** FLUX.1  
**Model Path:** pulid  
**Model File Name:** [pulid\_flux\_v0.9.1.safetensors](<https://huggingface.co/guozinan/PuLID/tree/main>)  
**Model Size:** 1.14GB

---

**Model Name:** [pulid\_v1.1.safetensors](<https://huggingface.co/guozinan/PuLID/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [PuLID](<https://huggingface.co/guozinan/PuLID>)  
**Model Type:** PuLID  
**Model Base:** SDXL  
**Model Path:** pulid  
**Model File Name:** [pulid\_v1.1.safetensors](<https://huggingface.co/guozinan/PuLID/tree/main>)  
**Model Size:** 984MB

---

## RAM

**Model Name:** [RAM](<https://huggingface.co/xinyu1205/recognize_anything_model/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [recognize\_anything\_model](<https://huggingface.co/xinyu1205/recognize_anything_model>)  
**Model Type:** RAM  
**Model Base:** RAM  
**Model Path:** rams  
**Model File Name:** [ram\_swin\_large\_14m.pth](<https://huggingface.co/xinyu1205/recognize_anything_model/tree/main>)  
**Model Size:** 5.63GB

---

**Model Name:** [RAM++](<https://huggingface.co/xinyu1205/recognize-anything-plus-model/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [recognize-anything-plus-model](<https://huggingface.co/xinyu1205/recognize-anything-plus-model>)  
**Model Type:** RAM  
**Model Base:** RAM  
**Model Path:** rams  
**Model File Name:** [ram\_plus\_swin\_large\_14m.pth](<https://huggingface.co/xinyu1205/recognize-anything-plus-model/tree/main>)  
**Model Size:** 3.01GB

---

**Model Name:** [tag2text](<https://huggingface.co/xinyu1205/recognize_anything_model/tree/main>)  
**Base Model:** Not specified in registry  
**Model Card:** [recognize\_anything\_model](<https://huggingface.co/xinyu1205/recognize_anything_model>)  
**Model Type:** RAM  
**Model Base:** RAM  
**Model Path:** rams  
**Model File Name:** [tag2text\_swin\_14m.pth](<https://huggingface.co/xinyu1205/recognize_anything_model/tree/main>)  
**Model Size:** 4.48GB

---

## RGT

**Model Name:** [ViperYX/RGT\_S\_x2.pth](<https://huggingface.co/ViperYX/RGT/tree/main/RGT_S>)  
**Base Model:** Not specified in registry  
**Model Card:** [RGT](<https://huggingface.co/ViperYX/RGT/tree/main>)  
**Model Type:** RGT  
**Model Base:** RGT  
**Model Path:** RGT/RGT\_S  
**Model File Name:** [RGT\_S\_x2.pth](<https://huggingface.co/ViperYX/RGT/tree/main/RGT_S>)  
**Model Size:** 135.4MB

---

**Model Name:** [ViperYX/RGT\_S\_x3.pth](<https://huggingface.co/ViperYX/RGT/tree/main/RGT_S>)  
**Base Model:** Not specified in registry  
**Model Card:** [RGT](<https://huggingface.co/ViperYX/RGT/tree/main>)  
**Model Type:** RGT  
**Model Base:** RGT  
**Model Path:** RGT/RGT\_S  
**Model File Name:** [RGT\_S\_x3.pth](<https://huggingface.co/ViperYX/RGT/tree/main/RGT_S>)  
**Model Size:** 136.1MB

---

**Model Name:** [ViperYX/RGT\_S\_x4.pth](<https://huggingface.co/ViperYX/RGT/tree/main/RGT_S>)  
**Base Model:** Not specified in registry  
**Model Card:** [RGT](<https://huggingface.co/ViperYX/RGT/tree/main>)  
**Model Type:** RGT  
**Model Base:** RGT  
**Model Path:** RGT/RGT\_S  
**Model File Name:** [RGT\_S\_x4.pth](<https://huggingface.co/ViperYX/RGT/tree/main/RGT_S>)  
**Model Size:** 136.0MB

---

**Model Name:** [ViperYX/RGT\_x2.pth](<https://huggingface.co/ViperYX/RGT/tree/main/RGT>)  
**Base Model:** Not specified in registry  
**Model Card:** [RGT](<https://huggingface.co/ViperYX/RGT/tree/main>)  
**Model Type:** RGT  
**Model Base:** RGT  
**Model Path:** RGT/RGT  
**Model File Name:** [RGT\_x2.pth](<https://huggingface.co/ViperYX/RGT/tree/main/RGT>)  
**Model Size:** 179.8MB

---

**Model Name:** [ViperYX/RGT\_x3.pth](<https://huggingface.co/ViperYX/RGT/tree/main/RGT>)  
**Base Model:** Not specified in registry  
**Model Card:** [RGT](<https://huggingface.co/ViperYX/RGT/tree/main>)  
**Model Type:** RGT  
**Model Base:** RGT  
**Model Path:** RGT/RGT  
**Model File Name:** [RGT\_x3.pth](<https://huggingface.co/ViperYX/RGT/tree/main/RGT>)  
**Model Size:** 180.5MB

---

**Model Name:** [ViperYX/RGT\_x4.pth](<https://huggingface.co/ViperYX/RGT/tree/main/RGT>)  
**Base Model:** Not specified in registry  
**Model Card:** [RGT](<https://huggingface.co/ViperYX/RGT/tree/main>)  
**Model Type:** RGT  
**Model Base:** RGT  
**Model Path:** RGT/RGT  
**Model File Name:** [RGT\_x4.pth](<https://huggingface.co/ViperYX/RGT/tree/main/RGT>)  
**Model Size:** 180.4MB

---

## SAM

**Model Name:** [MobileSAM](<https://github.com/ChaoningZhang/MobileSAM/>)  
**Base Model:** [Segment Anything](<https://github.com/facebookresearch/segment-anything>) (family reference; exact base not listed)  
**Model Card:** [ChaoningZhang/MobileSAM](<https://github.com/ChaoningZhang/MobileSAM/>)  
**Model Type:** SAM  
**Model Base:** SAM  
**Model Path:** sams  
**Model File Name:** [mobile\_sam.pt](<https://github.com/ChaoningZhang/MobileSAM/blob/master/weights/mobile_sam.pt>)  
**Model Size:** 38.8MB

---

**Model Name:** [ViT-B SAM model](<https://github.com/facebookresearch/segment-anything#model-checkpoints>)  
**Base Model:** [Segment Anything](<https://github.com/facebookresearch/segment-anything>) (family reference; exact base not listed)  
**Model Card:** [facebookresearch/segment-anything](<https://github.com/facebookresearch/segment-anything#model-checkpoints>)  
**Model Type:** SAM  
**Model Base:** SAM  
**Model Path:** sams  
**Model File Name:** [sam\_vit\_b\_01ec64.pth](<https://dl.fbaipublicfiles.com/segment_anything/sam_vit_b_01ec64.pth>)  
**Model Size:** 375.0MB

---

**Model Name:** [ViT-B SAM model (safetensors)](<https://huggingface.co/kornia/sam/tree/main>)  
**Base Model:** [Segment Anything](<https://github.com/facebookresearch/segment-anything>) (family reference; exact base not listed)  
**Model Card:** [sam](<https://huggingface.co/kornia/sam>)  
**Model Type:** SAM  
**Model Base:** SAM  
**Model Path:** sams  
**Model File Name:** [sam\_vit\_b\_01ec64.safetensors](<https://huggingface.co/kornia/sam/tree/main>)  
**Model Size:** 375.0MB

---

**Model Name:** [ViT-H SAM model](<https://github.com/facebookresearch/segment-anything#model-checkpoints>)  
**Base Model:** [Segment Anything](<https://github.com/facebookresearch/segment-anything>) (family reference; exact base not listed)  
**Model Card:** [facebookresearch/segment-anything](<https://github.com/facebookresearch/segment-anything#model-checkpoints>)  
**Model Type:** SAM  
**Model Base:** SAM  
**Model Path:** sams  
**Model File Name:** [sam\_vit\_h\_4b8939.pth](<https://dl.fbaipublicfiles.com/segment_anything/sam_vit_h_4b8939.pth>)  
**Model Size:** 2.56GB

---

**Model Name:** [ViT-H SAM model (safetensors)](<https://huggingface.co/kornia/sam/tree/main>)  
**Base Model:** [Segment Anything](<https://github.com/facebookresearch/segment-anything>) (family reference; exact base not listed)  
**Model Card:** [sam](<https://huggingface.co/kornia/sam>)  
**Model Type:** SAM  
**Model Base:** SAM  
**Model Path:** sams  
**Model File Name:** [sam\_vit\_h\_4b8939.safetensors](<https://huggingface.co/kornia/sam/tree/main>)  
**Model Size:** 2.56GB

---

**Model Name:** [ViT-L SAM model](<https://github.com/facebookresearch/segment-anything#model-checkpoints>)  
**Base Model:** [Segment Anything](<https://github.com/facebookresearch/segment-anything>) (family reference; exact base not listed)  
**Model Card:** [facebookresearch/segment-anything](<https://github.com/facebookresearch/segment-anything#model-checkpoints>)  
**Model Type:** SAM  
**Model Base:** SAM  
**Model Path:** sams  
**Model File Name:** [sam\_vit\_l\_0b3195.pth](<https://dl.fbaipublicfiles.com/segment_anything/sam_vit_l_0b3195.pth>)  
**Model Size:** 1.25GB

---

**Model Name:** [ViT-L SAM model (safetensors)](<https://huggingface.co/kornia/sam/tree/main>)  
**Base Model:** [Segment Anything](<https://github.com/facebookresearch/segment-anything>) (family reference; exact base not listed)  
**Model Card:** [sam](<https://huggingface.co/kornia/sam>)  
**Model Type:** SAM  
**Model Base:** SAM  
**Model Path:** sams  
**Model File Name:** [sam\_vit\_l\_0b3195.safetensors](<https://huggingface.co/kornia/sam/tree/main>)  
**Model Size:** 1.25GB

---

## SAM2

**Model Name:** [sam2\_hiera\_base\_plus.pt](<https://github.com/facebookresearch/sam2#model-description>)  
**Base Model:** [Segment Anything](<https://github.com/facebookresearch/segment-anything>) (family reference; exact base not listed)  
**Model Card:** [facebookresearch/sam2](<https://github.com/facebookresearch/sam2#model-description>)  
**Model Type:** SAM2  
**Model Base:** SAM  
**Model Path:** sams  
**Model File Name:** [sam2\_hiera\_base\_plus.pt](<https://dl.fbaipublicfiles.com/segment_anything_2/072824/sam2_hiera_base_plus.pt>)  
**Model Size:** 309.0MB

---

**Model Name:** [sam2\_hiera\_large.pt](<https://github.com/facebookresearch/sam2#model-description>)  
**Base Model:** [Segment Anything](<https://github.com/facebookresearch/segment-anything>) (family reference; exact base not listed)  
**Model Card:** [facebookresearch/sam2](<https://github.com/facebookresearch/sam2#model-description>)  
**Model Type:** SAM2  
**Model Base:** SAM  
**Model Path:** sams  
**Model File Name:** [sam2\_hiera\_large.pt](<https://dl.fbaipublicfiles.com/segment_anything_2/072824/sam2_hiera_large.pt>)  
**Model Size:** 857.0MB

---

**Model Name:** [sam2\_hiera\_small.pt](<https://github.com/facebookresearch/sam2#model-description>)  
**Base Model:** [Segment Anything](<https://github.com/facebookresearch/segment-anything>) (family reference; exact base not listed)  
**Model Card:** [facebookresearch/sam2](<https://github.com/facebookresearch/sam2#model-description>)  
**Model Type:** SAM2  
**Model Base:** SAM  
**Model Path:** sams  
**Model File Name:** [sam2\_hiera\_small.pt](<https://dl.fbaipublicfiles.com/segment_anything_2/072824/sam2_hiera_small.pt>)  
**Model Size:** 176.0MB

---

**Model Name:** [sam2\_hiera\_tiny.pt](<https://github.com/facebookresearch/sam2#model-description>)  
**Base Model:** [Segment Anything](<https://github.com/facebookresearch/segment-anything>) (family reference; exact base not listed)  
**Model Card:** [facebookresearch/sam2](<https://github.com/facebookresearch/sam2#model-description>)  
**Model Type:** SAM2  
**Model Base:** SAM  
**Model Path:** sams  
**Model File Name:** [sam2\_hiera\_tiny.pt](<https://dl.fbaipublicfiles.com/segment_anything_2/072824/sam2_hiera_tiny.pt>)  
**Model Size:** 149.0MB

---

## SAM2.1

**Model Name:** [sam2.1\_hiera\_base\_plus.pt](<https://github.com/facebookresearch/sam2#model-description>)  
**Base Model:** [Segment Anything](<https://github.com/facebookresearch/segment-anything>) (family reference; exact base not listed)  
**Model Card:** [facebookresearch/sam2](<https://github.com/facebookresearch/sam2#model-description>)  
**Model Type:** SAM2.1  
**Model Base:** SAM  
**Model Path:** sams  
**Model File Name:** [sam2.1\_hiera\_base\_plus.pt](<https://dl.fbaipublicfiles.com/segment_anything_2/092824/sam2.1_hiera_base_plus.pt>)  
**Model Size:** 309.0MB

---

**Model Name:** [sam2.1\_hiera\_large.pt](<https://github.com/facebookresearch/sam2#model-description>)  
**Base Model:** [Segment Anything](<https://github.com/facebookresearch/segment-anything>) (family reference; exact base not listed)  
**Model Card:** [facebookresearch/sam2](<https://github.com/facebookresearch/sam2#model-description>)  
**Model Type:** SAM2.1  
**Model Base:** SAM  
**Model Path:** sams  
**Model File Name:** [sam2.1\_hiera\_large.pt](<https://dl.fbaipublicfiles.com/segment_anything_2/092824/sam2.1_hiera_large.pt>)  
**Model Size:** 857.0MB

---

**Model Name:** [sam2.1\_hiera\_small.pt](<https://github.com/facebookresearch/sam2#model-description>)  
**Base Model:** [Segment Anything](<https://github.com/facebookresearch/segment-anything>) (family reference; exact base not listed)  
**Model Card:** [facebookresearch/sam2](<https://github.com/facebookresearch/sam2#model-description>)  
**Model Type:** SAM2.1  
**Model Base:** SAM  
**Model Path:** sams  
**Model File Name:** [sam2.1\_hiera\_small.pt](<https://dl.fbaipublicfiles.com/segment_anything_2/092824/sam2.1_hiera_small.pt>)  
**Model Size:** 176.0MB

---

**Model Name:** [sam2.1\_hiera\_tiny.pt](<https://github.com/facebookresearch/sam2#model-description>)  
**Base Model:** [Segment Anything](<https://github.com/facebookresearch/segment-anything>) (family reference; exact base not listed)  
**Model Card:** [facebookresearch/sam2](<https://github.com/facebookresearch/sam2#model-description>)  
**Model Type:** SAM2.1  
**Model Base:** SAM  
**Model Path:** sams  
**Model File Name:** [sam2.1\_hiera\_tiny.pt](<https://dl.fbaipublicfiles.com/segment_anything_2/092824/sam2.1_hiera_tiny.pt>)  
**Model Size:** 149.0MB

---

## SAM3.1

**Model Name:** [sam3.1\_multiplex\_fp16.safetensors](<https://huggingface.co/Comfy-Org/sam3.1/tree/main/checkpoints>)  
**Base Model:** [Segment Anything](<https://github.com/facebookresearch/segment-anything>) (family reference; exact base not listed)  
**Model Card:** [sam3.1](<https://huggingface.co/Comfy-Org/sam3.1>)  
**Model Type:** SAM3.1  
**Model Base:** SAM  
**Model Path:** checkpoints  
**Model File Name:** [sam3.1\_multiplex\_fp16.safetensors](<https://huggingface.co/Comfy-Org/sam3.1/tree/main/checkpoints>)  
**Model Size:** 1.75GB

---

## seecoder

**Model Name:** [seecoder anime v1.0](<https://huggingface.co/shi-labs/prompt-free-diffusion/tree/main/pretrained/pfd/seecoder>)  
**Base Model:** Not specified in registry  
**Model Card:** [prompt-free-diffusion](<https://huggingface.co/shi-labs/prompt-free-diffusion/tree/main/pretrained/pfd/seecoder>)  
**Model Type:** seecoder  
**Model Base:** SEECODER  
**Model Path:** seecoders  
**Model File Name:** [seecoder-anime-v1-0.safetensors](<https://huggingface.co/shi-labs/prompt-free-diffusion/tree/main/pretrained/pfd/seecoder>)  
**Model Size:** 1.18GB

---

**Model Name:** [seecoder pa v1.0](<https://huggingface.co/shi-labs/prompt-free-diffusion/tree/main/pretrained/pfd/seecoder>)  
**Base Model:** Not specified in registry  
**Model Card:** [prompt-free-diffusion](<https://huggingface.co/shi-labs/prompt-free-diffusion/tree/main/pretrained/pfd/seecoder>)  
**Model Type:** seecoder  
**Model Base:** SEECODER  
**Model Path:** seecoders  
**Model File Name:** [seecoder-pa-v1-0.safetensors](<https://huggingface.co/shi-labs/prompt-free-diffusion/tree/main/pretrained/pfd/seecoder>)  
**Model Size:** 1.19GB

---

**Model Name:** [seecoder v1.0](<https://huggingface.co/shi-labs/prompt-free-diffusion/tree/main/pretrained/pfd/seecoder>)  
**Base Model:** Not specified in registry  
**Model Card:** [prompt-free-diffusion](<https://huggingface.co/shi-labs/prompt-free-diffusion/tree/main/pretrained/pfd/seecoder>)  
**Model Type:** seecoder  
**Model Base:** SEECODER  
**Model Path:** seecoders  
**Model File Name:** [seecoder-v1-0.safetensors](<https://huggingface.co/shi-labs/prompt-free-diffusion/tree/main/pretrained/pfd/seecoder>)  
**Model Size:** 1.18GB

---

## T2I-Adapter

**Model Name:** [T2I-Adapter (canny)](<https://huggingface.co/TencentARC/T2I-Adapter/tree/main/models>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [T2I-Adapter](<https://huggingface.co/TencentARC/T2I-Adapter>)  
**Model Type:** T2I-Adapter  
**Model Base:** SD1.5  
**Model Path:** controlnet/SD1.5  
**Model File Name:** [t2iadapter\_canny\_sd14v1.pth](<https://huggingface.co/TencentARC/T2I-Adapter/tree/main/models>)  
**Model Size:** 308.0MB

---

**Model Name:** [T2I-Adapter (color)](<https://huggingface.co/TencentARC/T2I-Adapter/tree/main/models>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [T2I-Adapter](<https://huggingface.co/TencentARC/T2I-Adapter>)  
**Model Type:** T2I-Adapter  
**Model Base:** SD1.5  
**Model Path:** controlnet/SD1.5  
**Model File Name:** [t2iadapter\_color\_sd14v1.pth](<https://huggingface.co/TencentARC/T2I-Adapter/tree/main/models>)  
**Model Size:** 74.8MB

---

**Model Name:** [T2I-Adapter (depth)](<https://huggingface.co/TencentARC/T2I-Adapter/tree/main/models>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [T2I-Adapter](<https://huggingface.co/TencentARC/T2I-Adapter>)  
**Model Type:** T2I-Adapter  
**Model Base:** SD1.5  
**Model Path:** controlnet/SD1.5  
**Model File Name:** [t2iadapter\_depth\_sd14v1.pth](<https://huggingface.co/TencentARC/T2I-Adapter/tree/main/models>)  
**Model Size:** 309.5MB

---

**Model Name:** [T2I-Adapter (keypose)](<https://huggingface.co/TencentARC/T2I-Adapter/tree/main/models>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [T2I-Adapter](<https://huggingface.co/TencentARC/T2I-Adapter>)  
**Model Type:** T2I-Adapter  
**Model Base:** SD1.5  
**Model Path:** controlnet/SD1.5  
**Model File Name:** [t2iadapter\_keypose\_sd14v1.pth](<https://huggingface.co/TencentARC/T2I-Adapter/tree/main/models>)  
**Model Size:** 309.5MB

---

**Model Name:** [T2I-Adapter (openpose)](<https://huggingface.co/TencentARC/T2I-Adapter/tree/main/models>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [T2I-Adapter](<https://huggingface.co/TencentARC/T2I-Adapter>)  
**Model Type:** T2I-Adapter  
**Model Base:** SD1.5  
**Model Path:** controlnet/SD1.5  
**Model File Name:** [t2iadapter\_openpose\_sd14v1.pth](<https://huggingface.co/TencentARC/T2I-Adapter/tree/main/models>)  
**Model Size:** 309.5MB

---

**Model Name:** [T2I-Adapter (seg)](<https://huggingface.co/TencentARC/T2I-Adapter/tree/main/models>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [T2I-Adapter](<https://huggingface.co/TencentARC/T2I-Adapter>)  
**Model Type:** T2I-Adapter  
**Model Base:** SD1.5  
**Model Path:** controlnet/SD1.5  
**Model File Name:** [t2iadapter\_seg\_sd14v1.pth](<https://huggingface.co/TencentARC/T2I-Adapter/tree/main/models>)  
**Model Size:** 309.5MB

---

**Model Name:** [T2I-Adapter (sketch)](<https://huggingface.co/TencentARC/T2I-Adapter/tree/main/models>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [T2I-Adapter](<https://huggingface.co/TencentARC/T2I-Adapter>)  
**Model Type:** T2I-Adapter  
**Model Base:** SD1.5  
**Model Path:** controlnet/SD1.5  
**Model File Name:** [t2iadapter\_sketch\_sd14v1.pth](<https://huggingface.co/TencentARC/T2I-Adapter/tree/main/models>)  
**Model Size:** 308.0MB

---

**Model Name:** [T2I-Adapter XL (canny)](<https://huggingface.co/TencentARC/t2i-adapter-canny-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [t2i-adapter-canny-sdxl-1.0](<https://huggingface.co/TencentARC/t2i-adapter-canny-sdxl-1.0>)  
**Model Type:** T2I-Adapter  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [t2i-adapter-canny-sdxl-1.0.safetensors](<https://huggingface.co/TencentARC/t2i-adapter-canny-sdxl-1.0/tree/main>)  
**Model Size:** 316.1MB

---

**Model Name:** [T2I-Adapter XL (canny) FP16](<https://huggingface.co/TencentARC/t2i-adapter-canny-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [t2i-adapter-canny-sdxl-1.0](<https://huggingface.co/TencentARC/t2i-adapter-canny-sdxl-1.0>)  
**Model Type:** T2I-Adapter  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [t2i-adapter-canny-sdxl-1.0.fp16.safetensors](<https://huggingface.co/TencentARC/t2i-adapter-canny-sdxl-1.0/tree/main>)  
**Model Size:** 158.1MB

---

**Model Name:** [T2I-Adapter XL (depth-midas)](<https://huggingface.co/TencentARC/t2i-adapter-depth-midas-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [t2i-adapter-depth-midas-sdxl-1.0](<https://huggingface.co/TencentARC/t2i-adapter-depth-midas-sdxl-1.0>)  
**Model Type:** T2I-Adapter  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [t2i-adapter-depth-midas-sdxl-1.0.safetensors](<https://huggingface.co/TencentARC/t2i-adapter-depth-midas-sdxl-1.0/tree/main>)  
**Model Size:** 316.1MB

---

**Model Name:** [T2I-Adapter XL (depth-midas) FP16](<https://huggingface.co/TencentARC/t2i-adapter-depth-midas-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [t2i-adapter-depth-midas-sdxl-1.0](<https://huggingface.co/TencentARC/t2i-adapter-depth-midas-sdxl-1.0>)  
**Model Type:** T2I-Adapter  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [t2i-adapter-depth-midas-sdxl-1.0.fp16.safetensors](<https://huggingface.co/TencentARC/t2i-adapter-depth-midas-sdxl-1.0/tree/main>)  
**Model Size:** 158.1MB

---

**Model Name:** [T2I-Adapter XL (depth-zoe)](<https://huggingface.co/TencentARC/t2i-adapter-depth-zoe-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [t2i-adapter-depth-zoe-sdxl-1.0](<https://huggingface.co/TencentARC/t2i-adapter-depth-zoe-sdxl-1.0>)  
**Model Type:** T2I-Adapter  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [t2i-adapter-depth-zoe-sdxl-1.0.safetensors](<https://huggingface.co/TencentARC/t2i-adapter-depth-zoe-sdxl-1.0/tree/main>)  
**Model Size:** 316.1MB

---

**Model Name:** [T2I-Adapter XL (depth-zoe) FP16](<https://huggingface.co/TencentARC/t2i-adapter-depth-zoe-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [t2i-adapter-depth-zoe-sdxl-1.0](<https://huggingface.co/TencentARC/t2i-adapter-depth-zoe-sdxl-1.0>)  
**Model Type:** T2I-Adapter  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [t2i-adapter-depth-zoe-sdxl-1.0.fp16.safetensors](<https://huggingface.co/TencentARC/t2i-adapter-depth-zoe-sdxl-1.0/tree/main>)  
**Model Size:** 158.1MB

---

**Model Name:** [T2I-Adapter XL (lineart)](<https://huggingface.co/TencentARC/t2i-adapter-lineart-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [t2i-adapter-lineart-sdxl-1.0](<https://huggingface.co/TencentARC/t2i-adapter-lineart-sdxl-1.0>)  
**Model Type:** T2I-Adapter  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [t2i-adapter-lineart-sdxl-1.0.safetensors](<https://huggingface.co/TencentARC/t2i-adapter-lineart-sdxl-1.0/tree/main>)  
**Model Size:** 316.1MB

---

**Model Name:** [T2I-Adapter XL (lineart) FP16](<https://huggingface.co/TencentARC/t2i-adapter-lineart-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [t2i-adapter-lineart-sdxl-1.0](<https://huggingface.co/TencentARC/t2i-adapter-lineart-sdxl-1.0>)  
**Model Type:** T2I-Adapter  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [t2i-adapter-lineart-sdxl-1.0.fp16.safetensors](<https://huggingface.co/TencentARC/t2i-adapter-lineart-sdxl-1.0/tree/main>)  
**Model Size:** 158.1MB

---

**Model Name:** [T2I-Adapter XL (openpose)](<https://huggingface.co/TencentARC/t2i-adapter-openpose-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [t2i-adapter-openpose-sdxl-1.0](<https://huggingface.co/TencentARC/t2i-adapter-openpose-sdxl-1.0>)  
**Model Type:** T2I-Adapter  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [t2i-adapter-openpose-sdxl-1.0.safetensors](<https://huggingface.co/TencentARC/t2i-adapter-openpose-sdxl-1.0/tree/main>)  
**Model Size:** 316.1MB

---

**Model Name:** [T2I-Adapter XL (sketch)](<https://huggingface.co/TencentARC/t2i-adapter-sketch-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [t2i-adapter-sketch-sdxl-1.0](<https://huggingface.co/TencentARC/t2i-adapter-sketch-sdxl-1.0>)  
**Model Type:** T2I-Adapter  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [t2i-adapter-sketch-sdxl-1.0.safetensors](<https://huggingface.co/TencentARC/t2i-adapter-sketch-sdxl-1.0/tree/main>)  
**Model Size:** 316.1MB

---

**Model Name:** [T2I-Adapter XL (sketch) FP16](<https://huggingface.co/TencentARC/t2i-adapter-sketch-sdxl-1.0/tree/main>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [t2i-adapter-sketch-sdxl-1.0](<https://huggingface.co/TencentARC/t2i-adapter-sketch-sdxl-1.0>)  
**Model Type:** T2I-Adapter  
**Model Base:** SDXL  
**Model Path:** controlnet/SDXL  
**Model File Name:** [t2i-adapter-sketch-sdxl-1.0.fp16.safetensors](<https://huggingface.co/TencentARC/t2i-adapter-sketch-sdxl-1.0/tree/main>)  
**Model Size:** 158.1MB

---

## T2I-Style

**Model Name:** [T2I-Style model](<https://huggingface.co/TencentARC/T2I-Adapter/tree/main/models>)  
**Base Model:** [Stable Diffusion 1.5](<https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5>) (family reference; exact base not listed)  
**Model Card:** [T2I-Adapter](<https://huggingface.co/TencentARC/T2I-Adapter>)  
**Model Type:** T2I-Style  
**Model Base:** SD1.5  
**Model Path:** controlnet/SD1.5  
**Model File Name:** [t2iadapter\_style\_sd14v1.pth](<https://huggingface.co/TencentARC/T2I-Adapter/tree/main/models>)  
**Model Size:** 154.4MB

---

## TAESD

**Model Name:** [TAEF1 Decoder](<https://github.com/madebyollin/taesd>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [madebyollin/taesd](<https://github.com/madebyollin/taesd>)  
**Model Type:** TAESD  
**Model Base:** FLUX.1  
**Model Path:** vae\_approx  
**Model File Name:** [taef1\_decoder.pth](<https://github.com/madebyollin/taesd/raw/main/taef1_decoder.pth>)  
**Model Size:** 4.71MB

---

**Model Name:** [TAEF1 Encoder](<https://github.com/madebyollin/taesd>)  
**Base Model:** [FLUX.1](<https://huggingface.co/black-forest-labs/FLUX.1-dev>) (family reference; exact base not listed)  
**Model Card:** [madebyollin/taesd](<https://github.com/madebyollin/taesd>)  
**Model Type:** TAESD  
**Model Base:** FLUX.1  
**Model Path:** vae\_approx  
**Model File Name:** [taef1\_encoder.pth](<https://github.com/madebyollin/taesd/raw/main/taef1_encoder.pth>)  
**Model Size:** 4.71MB

---

**Model Name:** [TAESD Decoder](<https://github.com/madebyollin/taesd>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [madebyollin/taesd](<https://github.com/madebyollin/taesd>)  
**Model Type:** TAESD  
**Model Base:** SD1.x  
**Model Path:** vae\_approx  
**Model File Name:** [taesd\_decoder.pth](<https://github.com/madebyollin/taesd/raw/main/taesd_decoder.pth>)  
**Model Size:** 4.91MB

---

**Model Name:** [TAESD Encoder](<https://github.com/madebyollin/taesd>)  
**Base Model:** [Stable Diffusion 1.x](<https://huggingface.co/CompVis/stable-diffusion-v1-4>) (family reference; exact base not listed)  
**Model Card:** [madebyollin/taesd](<https://github.com/madebyollin/taesd>)  
**Model Type:** TAESD  
**Model Base:** SD1.x  
**Model Path:** vae\_approx  
**Model File Name:** [taesd\_encoder.pth](<https://github.com/madebyollin/taesd/raw/main/taesd_encoder.pth>)  
**Model Size:** 4.91MB

---

**Model Name:** [TAESD3 Decoder](<https://github.com/madebyollin/taesd>)  
**Base Model:** [Stable Diffusion 3](<https://huggingface.co/stabilityai/stable-diffusion-3-medium>) (family reference; exact base not listed)  
**Model Card:** [madebyollin/taesd](<https://github.com/madebyollin/taesd>)  
**Model Type:** TAESD  
**Model Base:** SD3  
**Model Path:** vae\_approx  
**Model File Name:** [taesd3\_decoder.pth](<https://github.com/madebyollin/taesd/raw/main/taesd3_decoder.pth>)  
**Model Size:** 4.94MB

---

**Model Name:** [TAESD3 Encoder](<https://github.com/madebyollin/taesd>)  
**Base Model:** [Stable Diffusion 3](<https://huggingface.co/stabilityai/stable-diffusion-3-medium>) (family reference; exact base not listed)  
**Model Card:** [madebyollin/taesd](<https://github.com/madebyollin/taesd>)  
**Model Type:** TAESD  
**Model Base:** SD3  
**Model Path:** vae\_approx  
**Model File Name:** [taesd3\_encoder.pth](<https://github.com/madebyollin/taesd/raw/main/taesd3_encoder.pth>)  
**Model Size:** 4.94MB

---

**Model Name:** [TAESDXL Decoder](<https://github.com/madebyollin/taesd>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [madebyollin/taesd](<https://github.com/madebyollin/taesd>)  
**Model Type:** TAESD  
**Model Base:** SDXL  
**Model Path:** vae\_approx  
**Model File Name:** [taesdxl\_decoder.pth](<https://github.com/madebyollin/taesd/raw/main/taesdxl_decoder.pth>)  
**Model Size:** 4.91MB

---

**Model Name:** [TAESDXL Encoder](<https://github.com/madebyollin/taesd>)  
**Base Model:** [Stable Diffusion XL 1.0](<https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>) (family reference; exact base not listed)  
**Model Card:** [madebyollin/taesd](<https://github.com/madebyollin/taesd>)  
**Model Type:** TAESD  
**Model Base:** SDXL  
**Model Path:** vae\_approx  
**Model File Name:** [taesdxl\_encoder.pth](<https://github.com/madebyollin/taesd/raw/main/taesdxl_encoder.pth>)  
**Model Size:** 4.91MB

---

## Ultralytics

**Model Name:** [Anime Eye Detector (YOLOv8n)](<https://huggingface.co/killjoyelite/anime-eye-yolov8/tree/6bceece59aa38f7fe9d3867f3e2931b11c7ff9a1>)  
**Base Model:** Not specified in registry  
**Model Card:** [anime-eye-yolov8](<https://huggingface.co/killjoyelite/anime-eye-yolov8>)  
**Model Type:** Ultralytics  
**Model Base:** yolov8  
**Model Path:** ultralytics/bbox  
**Model File Name:** [eye\_yolov8n.pt](<https://huggingface.co/killjoyelite/anime-eye-yolov8/tree/6bceece59aa38f7fe9d3867f3e2931b11c7ff9a1>)  
**Model Size:** 6.24MB

---

**Model Name:** [Anime Eye Detector (YOLOv8s)](<https://huggingface.co/killjoyelite/anime-eye-yolov8/tree/6bceece59aa38f7fe9d3867f3e2931b11c7ff9a1>)  
**Base Model:** Not specified in registry  
**Model Card:** [anime-eye-yolov8](<https://huggingface.co/killjoyelite/anime-eye-yolov8>)  
**Model Type:** Ultralytics  
**Model Base:** yolov8  
**Model Path:** ultralytics/bbox  
**Model File Name:** [eye\_yolov8s.pt](<https://huggingface.co/killjoyelite/anime-eye-yolov8/tree/6bceece59aa38f7fe9d3867f3e2931b11c7ff9a1>)  
**Model Size:** 22.5MB

---

**Model Name:** [deepfashion2\_yolov8s (segm)](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Base Model:** [Ultralytics](<https://github.com/ultralytics/ultralytics>) (family reference; exact base not listed)  
**Model Card:** [adetailer](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Type:** Ultralytics  
**Model Base:** Ultralytics  
**Model Path:** ultralytics/segm  
**Model File Name:** [deepfashion2\_yolov8s-seg.pt](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Size:** 23.9MB

---

**Model Name:** [face\_yolov8m (bbox)](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Base Model:** [Ultralytics](<https://github.com/ultralytics/ultralytics>) (family reference; exact base not listed)  
**Model Card:** [adetailer](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Type:** Ultralytics  
**Model Base:** Ultralytics  
**Model Path:** ultralytics/bbox  
**Model File Name:** [face\_yolov8m.pt](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Size:** 52.0MB

---

**Model Name:** [face\_yolov8m-seg\_60.pt (segm)](<https://github.com/hben35096/assets/releases/tag/yolo8>)  
**Base Model:** [Ultralytics](<https://github.com/ultralytics/ultralytics>) (family reference; exact base not listed)  
**Model Card:** [hben35096/assets](<https://github.com/hben35096/assets/releases/tag/yolo8>)  
**Model Type:** Ultralytics  
**Model Base:** Ultralytics  
**Model Path:** ultralytics/segm  
**Model File Name:** [face\_yolov8m-seg\_60.pt](<https://github.com/hben35096/assets/releases/download/yolo8/face_yolov8m-seg_60.pt>)  
**Model Size:** 54.8MB

---

**Model Name:** [face\_yolov8n (bbox)](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Base Model:** [Ultralytics](<https://github.com/ultralytics/ultralytics>) (family reference; exact base not listed)  
**Model Card:** [adetailer](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Type:** Ultralytics  
**Model Base:** Ultralytics  
**Model Path:** ultralytics/bbox  
**Model File Name:** [face\_yolov8n.pt](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Size:** 6.23MB

---

**Model Name:** [face\_yolov8n-seg2\_60.pt (segm)](<https://github.com/hben35096/assets/releases/tag/yolo8>)  
**Base Model:** [Ultralytics](<https://github.com/ultralytics/ultralytics>) (family reference; exact base not listed)  
**Model Card:** [hben35096/assets](<https://github.com/hben35096/assets/releases/tag/yolo8>)  
**Model Type:** Ultralytics  
**Model Base:** Ultralytics  
**Model Path:** ultralytics/segm  
**Model File Name:** [face\_yolov8n-seg2\_60.pt](<https://github.com/hben35096/assets/releases/download/yolo8/face_yolov8n-seg2_60.pt>)  
**Model Size:** 6.77MB

---

**Model Name:** [face\_yolov8n\_v2 (bbox)](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Base Model:** [Ultralytics](<https://github.com/ultralytics/ultralytics>) (family reference; exact base not listed)  
**Model Card:** [adetailer](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Type:** Ultralytics  
**Model Base:** Ultralytics  
**Model Path:** ultralytics/bbox  
**Model File Name:** [face\_yolov8n\_v2.pt](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Size:** 6.24MB

---

**Model Name:** [face\_yolov8s (bbox)](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Base Model:** [Ultralytics](<https://github.com/ultralytics/ultralytics>) (family reference; exact base not listed)  
**Model Card:** [adetailer](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Type:** Ultralytics  
**Model Base:** Ultralytics  
**Model Path:** ultralytics/bbox  
**Model File Name:** [face\_yolov8s.pt](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Size:** 22.5MB

---

**Model Name:** [hair\_yolov8n-seg\_60.pt (segm)](<https://github.com/hben35096/assets/releases/tag/yolo8>)  
**Base Model:** [Ultralytics](<https://github.com/ultralytics/ultralytics>) (family reference; exact base not listed)  
**Model Card:** [hben35096/assets](<https://github.com/hben35096/assets/releases/tag/yolo8>)  
**Model Type:** Ultralytics  
**Model Base:** Ultralytics  
**Model Path:** ultralytics/segm  
**Model File Name:** [hair\_yolov8n-seg\_60.pt](<https://github.com/hben35096/assets/releases/download/yolo8/hair_yolov8n-seg_60.pt>)  
**Model Size:** 6.77MB

---

**Model Name:** [hand\_yolov8n (bbox)](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Base Model:** [Ultralytics](<https://github.com/ultralytics/ultralytics>) (family reference; exact base not listed)  
**Model Card:** [adetailer](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Type:** Ultralytics  
**Model Base:** Ultralytics  
**Model Path:** ultralytics/bbox  
**Model File Name:** [hand\_yolov8n.pt](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Size:** 6.24MB

---

**Model Name:** [hand\_yolov8s (bbox)](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Base Model:** [Ultralytics](<https://github.com/ultralytics/ultralytics>) (family reference; exact base not listed)  
**Model Card:** [adetailer](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Type:** Ultralytics  
**Model Base:** Ultralytics  
**Model Path:** ultralytics/bbox  
**Model File Name:** [hand\_yolov8s.pt](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Size:** 22.5MB

---

**Model Name:** [person\_yolov8m (segm)](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Base Model:** [Ultralytics](<https://github.com/ultralytics/ultralytics>) (family reference; exact base not listed)  
**Model Card:** [adetailer](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Type:** Ultralytics  
**Model Base:** Ultralytics  
**Model Path:** ultralytics/segm  
**Model File Name:** [person\_yolov8m-seg.pt](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Size:** 54.8MB

---

**Model Name:** [person\_yolov8n (segm)](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Base Model:** [Ultralytics](<https://github.com/ultralytics/ultralytics>) (family reference; exact base not listed)  
**Model Card:** [adetailer](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Type:** Ultralytics  
**Model Base:** Ultralytics  
**Model Path:** ultralytics/segm  
**Model File Name:** [person\_yolov8n-seg.pt](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Size:** 6.78MB

---

**Model Name:** [person\_yolov8s (segm)](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Base Model:** [Ultralytics](<https://github.com/ultralytics/ultralytics>) (family reference; exact base not listed)  
**Model Card:** [adetailer](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Type:** Ultralytics  
**Model Base:** Ultralytics  
**Model Path:** ultralytics/segm  
**Model File Name:** [person\_yolov8s-seg.pt](<https://huggingface.co/Bingsu/adetailer/tree/main>)  
**Model Size:** 23.9MB

---

**Model Name:** [skin\_yolov8m-seg\_400.pt (segm)](<https://github.com/hben35096/assets/releases/tag/yolo8>)  
**Base Model:** [Ultralytics](<https://github.com/ultralytics/ultralytics>) (family reference; exact base not listed)  
**Model Card:** [hben35096/assets](<https://github.com/hben35096/assets/releases/tag/yolo8>)  
**Model Type:** Ultralytics  
**Model Base:** Ultralytics  
**Model Path:** ultralytics/segm  
**Model File Name:** [skin\_yolov8m-seg\_400.pt](<https://github.com/hben35096/assets/releases/download/yolo8/skin_yolov8m-seg_400.pt>)  
**Model Size:** 54.9MB

---

**Model Name:** [skin\_yolov8n-seg\_400.pt (segm)](<https://github.com/hben35096/assets/releases/tag/yolo8>)  
**Base Model:** [Ultralytics](<https://github.com/ultralytics/ultralytics>) (family reference; exact base not listed)  
**Model Card:** [hben35096/assets](<https://github.com/hben35096/assets/releases/tag/yolo8>)  
**Model Type:** Ultralytics  
**Model Base:** Ultralytics  
**Model Path:** ultralytics/segm  
**Model File Name:** [skin\_yolov8n-seg\_400.pt](<https://github.com/hben35096/assets/releases/download/yolo8/skin_yolov8n-seg_400.pt>)  
**Model Size:** 6.83MB

---

**Model Name:** [skin\_yolov8n-seg\_800.pt (segm)](<https://github.com/hben35096/assets/releases/tag/yolo8>)  
**Base Model:** [Ultralytics](<https://github.com/ultralytics/ultralytics>) (family reference; exact base not listed)  
**Model Card:** [hben35096/assets](<https://github.com/hben35096/assets/releases/tag/yolo8>)  
**Model Type:** Ultralytics  
**Model Base:** Ultralytics  
**Model Path:** ultralytics/segm  
**Model File Name:** [skin\_yolov8n-seg\_800.pt](<https://github.com/hben35096/assets/releases/download/yolo8/skin_yolov8n-seg_800.pt>)  
**Model Size:** 6.84MB

---

## unclip

**Model Name:** [illuminatiDiffusionV1\_v11 unCLIP model](<https://huggingface.co/comfyanonymous/illuminatiDiffusionV1_v11_unCLIP/tree/main>)  
**Base Model:** [Stable Diffusion 2.1](<https://huggingface.co/stabilityai/stable-diffusion-2-1>) (family reference; exact base not listed)  
**Model Card:** [illuminatiDiffusionV1\_v11\_unCLIP](<https://huggingface.co/comfyanonymous/illuminatiDiffusionV1_v11_unCLIP>)  
**Model Type:** unclip  
**Model Base:** SD2.1  
**Model Path:** checkpoints/SD2.1  
**Model File Name:** [illuminatiDiffusionV1\_v11-unclip-h-fp16.safetensors](<https://huggingface.co/comfyanonymous/illuminatiDiffusionV1_v11_unCLIP/tree/main>)  
**Model Size:** 3.98GB

---

**Model Name:** [Waifu Diffusion 1.5 unCLIP model](<https://huggingface.co/comfyanonymous/wd-1.5-beta2_unCLIP/tree/main>)  
**Base Model:** [Stable Diffusion 2.1](<https://huggingface.co/stabilityai/stable-diffusion-2-1>) (family reference; exact base not listed)  
**Model Card:** [wd-1.5-beta2\_unCLIP](<https://huggingface.co/comfyanonymous/wd-1.5-beta2_unCLIP>)  
**Model Type:** unclip  
**Model Base:** SD2.1  
**Model Path:** checkpoints/SD2.1  
**Model File Name:** [wd-1-5-beta2-aesthetic-unclip-h-fp16.safetensors](<https://huggingface.co/comfyanonymous/wd-1.5-beta2_unCLIP/tree/main>)  
**Model Size:** 3.98GB

---

## zero123

**Model Name:** [stabilityai/Stable Zero123](<https://huggingface.co/stabilityai/stable-zero123/tree/main>)  
**Base Model:** [Zero123](<https://github.com/cvlab-columbia/zero123>)  
**Model Card:** [stable-zero123](<https://huggingface.co/stabilityai/stable-zero123>)  
**Model Type:** zero123  
**Model Base:** zero123  
**Model Path:** checkpoints/zero123  
**Model File Name:** [stable\_zero123.ckpt](<https://huggingface.co/stabilityai/stable-zero123/tree/main>)  
**Model Size:** 8.58GB

---

**Model Name:** [Zero123 3D object Model](<https://huggingface.co/cvlab/zero123-weights/tree/main>)  
**Base Model:** [Zero123](<https://github.com/cvlab-columbia/zero123>) (family reference; exact base not listed)  
**Model Card:** [zero123-weights](<https://huggingface.co/cvlab/zero123-weights>)  
**Model Type:** zero123  
**Model Base:** zero123  
**Model Path:** checkpoints/zero123  
**Model File Name:** [zero123-105000.ckpt](<https://huggingface.co/cvlab/zero123-weights/tree/main>)  
**Model Size:** 15.5GB

---

**Model Name:** [Zero123 3D object Model](<https://huggingface.co/cvlab/zero123-weights/tree/main>)  
**Base Model:** [Zero123](<https://github.com/cvlab-columbia/zero123>) (family reference; exact base not listed)  
**Model Card:** [zero123-weights](<https://huggingface.co/cvlab/zero123-weights>)  
**Model Type:** zero123  
**Model Base:** zero123  
**Model Path:** checkpoints/zero123  
**Model File Name:** [zero123-165000.ckpt](<https://huggingface.co/cvlab/zero123-weights/tree/main>)  
**Model Size:** 15.5GB

---

**Model Name:** [Zero123 3D object Model](<https://huggingface.co/kealiu/zero123-xl/tree/main>)  
**Base Model:** [Zero123](<https://github.com/cvlab-columbia/zero123>) (family reference; exact base not listed)  
**Model Card:** [zero123-xl](<https://objaverse.allenai.org/docs/zero123-xl/>)  
**Model Type:** zero123  
**Model Base:** zero123  
**Model Path:** checkpoints/zero123  
**Model File Name:** [zero123-xl.ckpt](<https://huggingface.co/kealiu/zero123-xl/tree/main>)  
**Model Size:** 15.5GB

---

