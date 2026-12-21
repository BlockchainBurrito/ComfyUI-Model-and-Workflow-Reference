# ComfyUI Model and Workflow Reference

[Download original Word document](ComfyUI_Model_and_Workflow_Reference.docx?raw=true) | [Model catalog](ComfyUI_Model_Catalog.md) | [Repository home](README.md)

Windows portable edition. Use the original Word document page index to identify downloaded files, choose their folders and loader fields, verify the model family, and look up compatible workflow settings.

| **Word page** | **Section**                                                  | **Question answered**                                                 |
|-----------|--------------------------------------------------------------|-----------------------------------------------------------------------|
| **1**     | Index and workflow overview                                  | Where in the workflow does each component go?                         |
| **2–6**   | Hardware and model selection                                 | Which GPU, VRAM, RAM and precision are suitable? What reduces memory? |
| **7**     | Core generation folders                                      | Where do checkpoints, diffusion models, encoders and VAEs go?         |
| **8**     | Modification and reference folders                           | Which files work with which model families?                           |
| **9**     | Processing, video and audio folders                          | Which files go into processing and media folders?                     |
| **10**    | Loader field reference                                       | Which filename goes into which field on a node?                       |
| **11–12** | Model family packages and release explanations               | Why is a checkpoint included, separate, or not required?              |
| **13**    | Civitai file details and settings                            | What do format, precision and full/pruned mean?                       |
| **14–17** | Header inspection, tensor dictionary, signatures and example | How do I identify unknown weights and verify my conclusion?           |
| **18–20** | KSampler definitions, presets, model-specific guidance       | How and why do I choose settings for each model?                      |
| **21**    | Troubleshooting and model record                             | How do I remember a working setup?                                    |

### Workflow at a glance

| **Load components**                                               | **Modify / condition**                                               | **Start latent**                                | **Sample**                                        | **Decode / save**                        |
|-------------------------------------------------------------------|----------------------------------------------------------------------|-------------------------------------------------|---------------------------------------------------|------------------------------------------|
| **Load Checkpoint OR Load Diffusion Model + matching CLIP + VAE** | Optional compatible LoRA / patch; encode prompt; optional ControlNet | Empty latent or VAE Encode; matching dimensions | KSampler; model-appropriate settings and guidance | VAE Decode; optional upscale; Save Image |

<img width="2400" height="1195" alt="image" src="https://github.com/user-attachments/assets/35b9a9ce-3982-495b-b66f-d76c7f7826be" />

Core rule: the exact file contents and release instructions determine the loader. A .safetensors extension or model family alone does not establish a complete checkpoint.

## Hardware reference: what determines whether a model will run

A model is not limited to one GPU brand or capacity by its name. The exact model release, weight precision, supported backend, and workload determine whether it can run. Check the GPU first, then memory, storage and model files.

| **Hardware component**      | **What it does in ComfyUI**                                                                                                                                | **What to check before selecting a model**                                                                                                                             |
|-----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **GPU and compute backend** | Performs most denoising and image-generation computation. CUDA, ROCm, DirectML, XPU and other backends differ in supported models, kernels and data types. | Verify the GPU is supported by the installed ComfyUI/PyTorch build. Windows portable NVIDIA/CUDA packages do not automatically support every other GPU.                |
| **Dedicated GPU VRAM**      | Holds active model weights, tensors, attention/workspace buffers and decoder data.                                                                         | Task Manager → Performance → GPU → Dedicated GPU memory. Advertised capacity is not all free: Windows and other apps use some.                                         |
| **System RAM**              | Holds model data loaded from disk, offloaded components and CPU processing buffers.                                                                        | 16 GB may suffice for smaller SD workflows; 32 GB is a useful starting target for larger models; 64 GB or more can help heavily offloaded large models.                |
| **CPU**                     | Coordinates execution and handles some preprocessing and offloaded computation.                                                                            | CPU-only execution is much slower for many workflows. A fast GPU is usually more important than a faster CPU for generation.                                           |
| **SSD / disk**              | Stores checkpoints, diffusion models, text encoders, VAEs and cache.                                                                                       | Download size is storage usage, not peak VRAM. Large releases may use tens of GB per variant. Keep adequate free SSD space for models and Windows pagefile.            |
| **Shared / unified memory** | Integrated/shared memory can be used by some backends but is not the same as dedicated VRAM.                                                               | Do not add dedicated and shared Windows GPU memory and treat the result as available VRAM. Apple unified memory and integrated GPUs require backend-specific guidance. |

### Find your hardware on Windows

Windows Task Manager: press Ctrl+Shift+Esc, open Performance, select GPU and note the exact GPU name, Dedicated GPU memory, and current usage. Select Memory to see installed and available system RAM.

For NVIDIA GPUs, run this in Command Prompt:

```bat
nvidia-smi --query-gpu=name,memory.total,memory.used,driver_version --format=csv
```

[NVIDIA System Management Interface documentation](https://docs.nvidia.com/deploy/nvidia-smi/index.html) — GPU memory and driver reporting.

Hardware requirements here are planning estimates, not tested minimums. Different operating systems, drivers, ComfyUI/PyTorch versions and optimized nodes can change support and memory usage.

## Model families: parameter size, precision and practical VRAM targets

Estimated sizes below refer only to the main denoising network, not an entire checkpoint. FP16/BF16 estimates use 2 bytes per parameter; FP8 estimates use roughly 1. Actual files, activations, encoders, decoder and runtime overhead are additional. GB = decimal gigabytes.

| **Model / variant**                    | **Approx. denoiser size** | **Main weights: 16-bit / 8-bit** | **Practical VRAM planning target**                                                            | **Lower-VRAM approach / compatibility**                                                                                                                             |
|----------------------------------------|---------------------------|----------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **SD 1.5**                             | 0.86B                     | 1.7 GB / 0.9 GB                  | 4–6 GB at modest resolution                                                                   | FP16; 512×512; batch 1. Combined checkpoint includes more than denoiser.                                                                                            |
| **SDXL, Pony XL, Illustrious XL**      | 2.6B                      | 5.2 GB / 2.6 GB                  | 8–12 GB at ~1024²                                                                             | FP16; batch 1, tiled VAE or offload on constrained GPUs.                                                                                                            |
| **SDXL Turbo, Lightning, LCM**         | ~2.6B base                | 5.2 GB / 2.6 GB                  | 8–12 GB at compatible resolution                                                              | Few steps affect time, not necessarily weight size. Lightning/LCM LoRA files are smaller than the base model.                                                       |
| **SD 3.5 Large / Large Turbo**         | ~8B                       | 16 GB / 8 GB                     | 16–24 GB with offload or reduced precision                                                    | Compatible FP8/quantized weights, separate text encoders; CPU offload.                                                                                              |
| **FLUX.1 Dev / Kontext Dev / Schnell** | ~12B                      | 24 GB / 12 GB                    | 24 GB+ for BF16 with staged offload; 16–24 GB with FP8                                        | 8–12 GB may require stronger quantization and substantial offload. Kontext uses reference latents; Schnell has fewer sampling steps, not necessarily fewer weights. |
| **Z-Image Turbo**                      | ~6B                       | 12 GB / 6 GB                     | 16 GB+ using BF16 with staged loading; 12–16 GB reduced precision/offload                     | Compatible FP8 / quantized release; Qwen3 encoder is separate. Lower capacities may require aggressive offload.                                                     |
| **Qwen-Image**                         | ~20B                      | 40 GB / 20 GB                    | 24–32 GB with compatible FP8 + offload; 48 GB+ for BF16 with staged loading                   | Lower VRAM may require heavy quantization/offload and ample system RAM. Large text encoder and VAE are extra.                                                       |
| **Wan video 1.3B / 14B (examples)**    | 1.3B / 14B                | 2.6 / 1.3 GB; 28 / 14 GB         | Depends strongly on frames, resolution and variant; larger video models need much more memory | Shorter clips, lower size, batch 1, quantization and offload; verify exact video workflow.                                                                          |

Illustrative planning bands, not benchmarks or a promise that a model fits entirely in VRAM. Apple unified memory and GPU backends are not equivalent. Source model cards appear in the compatibility and KSampler sections; some parameter counts are rounded architecture estimates.

## Precision and quantization: compare the same 12B model

The following comparison uses a hypothetical 12-billion-parameter denoiser such as a FLUX.1-class model. The lower-precision format must actually be supported by the release and loader. Safetensors is a storage format, not a precision.

| **Weight type / label** | **Nominal bits per weight** | **12B model raw weights** | **Trade-off / loader considerations**                                                                                              |
|-------------------------|-----------------------------|---------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| **FP32**                | 32                          | 48 GB                     | Highest size. Often impractical on consumer GPUs for large generators.                                                             |
| **FP16**                | 16                          | 24 GB                     | Half precision; commonly supported on modern GPUs. More memory than FP8.                                                           |
| **BF16**                | 16                          | 24 GB                     | Same storage size as FP16, with wider exponent range and different precision. Backend must support it adequately.                  |
| **FP8**                 | 8                           | 12 GB                     | Smaller stored weights. Often uses scale tensors; computation may use a different precision, and runtime may upcast or dequantize. |
| **GGUF Q8 / Q8_0**      | ~8                          | ~12 GB plus overhead      | Quantized weights; requires an appropriate compatible GGUF loader and runtime.                                                     |
| **GGUF Q6 / Q6_K**      | ~6                          | ~9 GB plus overhead       | Middle-memory option; exact effective bits and compatibility vary.                                                                 |
| **GGUF Q5 / Q5_K_M**    | ~5                          | ~7.5 GB plus overhead     | More aggressive compression; may change outputs, performance or quality.                                                           |
| **GGUF Q4 / Q4_K_M**    | ~4                          | ~6 GB plus overhead       | Often used for constrained memory; quality and speed are workload-dependent.                                                       |

### How to estimate and choose a download

**Raw weight estimate:** Parameters in billions × bits per weight ÷ 8 = approximate decimal GB. Example: 12B × 16 ÷ 8 = 24 GB. Quantization scales, mixed-precision tensors and packaging add overhead.

**Same family, different file sizes:** Compare same variant and components: a checkpoint with text encoders and VAE is larger than denoiser-only weights of the same precision. Do not treat the file size as peak VRAM.

[GGUF format specification](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md) — Container structure and quantization metadata; check the actual ComfyUI loader documentation.

Raw size estimates use decimal GB; GPU tools may report GiB or MiB instead (24 decimal GB is about 22.35 GiB). Smaller storage precision is not automatically faster and does not reduce every intermediate tensor.

## GPU VRAM tiers: how to select which models to try

Use this as a starting decision chart for ordinary Windows image generation at batch 1. Identify the actual board and dedicated VRAM first. Model RAM/offload demand and backend support matter as much as the listed GPU name.

| **Dedicated VRAM** | **Example NVIDIA GPUs (capacity variants matter)** | **Good starting models / formats**                                                                                                                       | **Typical system RAM planning target** |
|--------------------|----------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------|
| **4–6 GB**         | RTX 3050 6 GB; older 4–6 GB cards                  | SD 1.5 FP16 at 512×512 or similar; some SDXL workflows with careful offload, not guaranteed.                                                             | 16 GB; more if offloading              |
| **8 GB**           | RTX 3060 Ti 8 GB; RTX 4060 8 GB                    | SDXL FP16 with optimized/low-memory workflow; large flow models only with compatible stronger quantization and heavy offload.                            | 16–32 GB                               |
| **12 GB**          | RTX 3060 12 GB; RTX 4070 12 GB                     | SDXL variants; try compatible reduced-precision Z-Image or FLUX with CPU offload.                                                                        | 32 GB; 64 GB may help heavy offload    |
| **16 GB**          | RTX 4060 Ti 16 GB; RTX 4080 16 GB                  | SDXL comfortably in many workflows; reduced-precision FLUX and Z-Image; larger models depend on staged loading.                                          | 32–64 GB                               |
| **24 GB**          | RTX 3090 24 GB; RTX 4090 24 GB                     | Many FLUX workflows with FP8/quantization or staged BF16 loading; Z-Image; Qwen-Image FP8 may need offload.                                              | 32–64 GB                               |
| **32 GB**          | RTX 5090 32 GB                                     | Larger flow models with more headroom; Qwen-Image FP8 with staged loading; 12B BF16 model still needs encoder/decoder and runtime headroom.              | 64 GB practical for bigger workflows   |
| **48 GB+**         | RTX A6000 48 GB; RTX 6000 Ada 48 GB                | More scope for large BF16 generators; 20B BF16 weights consume ~40 decimal GB before overhead. Video and large batch workloads may still be constrained. | 64–128 GB depending on workflow        |

Representative board examples, not purchase advice or guaranteed model performance. The same GPU product may be sold with different VRAM capacities (e.g., RTX 4060 Ti 8 GB or 16 GB). A newer GPU can be faster at the same VRAM; capability and memory are distinct.

## Reduce memory use: settings, workflow and troubleshooting

| **What to change**                      | **Memory impact / trade-off**                                                                                                      | **What to do in ComfyUI**                                                                                                                                      |
|-----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Resolution (width × height)**         | More pixels create larger latents and attention/activation work; doubling both dimensions quadruples pixel count.                  | Start at model-appropriate native resolution (e.g., SD 1.5 ~512², SDXL/FLUX generally ~1024²). Reduce dimensions if needed; respect model dimension multiples. |
| **Batch size**                          | More images sampled in parallel usually require more memory.                                                                       | Set batch_size=1. Generate several sequential jobs rather than a large batch.                                                                                  |
| **Video length and frame dimensions**   | Temporal attention and frame latents add substantial memory.                                                                       | Start with short clips and lower resolution. Increase incrementally.                                                                                           |
| **Model precision / quantization**      | Lower stored-weight precision can reduce GPU memory; runtime support and quality differ.                                           | Use a compatible publisher variant. Keep loader weight_dtype default unless workflow says otherwise. GGUF may need special nodes.                              |
| **CPU offload and system RAM**          | Moves inactive model parts to RAM; can allow a larger model, but transfer costs and RAM use increase.                              | Use supported ComfyUI memory-management options. Keep enough RAM and free SSD space. More RAM does not create more dedicated VRAM.                             |
| **VAE decoding / upscaling**            | Large output decoding and image enhancement can create a separate peak.                                                            | Try compatible tiled VAE decode or tiled upscale when the failure occurs during decoding/enhancement.                                                          |
| **ControlNet, references, extra nodes** | Additional weights or conditioning increase workload and can create peaks.                                                         | Test the basic model first, then add one compatible control, LoRA or reference node at a time.                                                                 |
| **Steps, CFG, sampler**                 | Mostly control quality, compute time and model behavior; some methods have extra buffers. Lower steps do not shrink model weights. | Do not use an incorrect sampler/CFG merely to solve out-of-memory. Fit the model with memory-related changes first.                                            |

### Check an out-of-memory failure instead of guessing

Run a single-image test while watching Task Manager’s dedicated VRAM and system RAM (or NVIDIA: nvidia-smi -l 1). If the failure happens at model load, try a compatible lower-precision release or offload. If it happens during sampling/decoding, reduce dimensions or batch and consider tiled processing.

From the portable root, list supported ComfyUI startup options:

```bat
python_embeded\python.exe -s ComfyUI\main.py --help
```

Check your installed version before enabling any low-VRAM or CPU option. Offloading, smaller precision and reduced resolution may affect speed or image quality; actual limits depend on the workflow and backend.

## Core generation folders: model examples and filenames

Base directory: C:\ComfyUI_Local\ComfyUI_windows_portable\ComfyUI\models

<table>
<colgroup>
<col style="width: 14%" />
<col style="width: 19%" />
<col style="width: 18%" />
<col style="width: 28%" />
<col style="width: 19%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Folder</strong></th>
<th><strong>Purpose</strong></th>
<th><strong>Model examples / associated family</strong></th>
<th><strong>Example filenames</strong></th>
<th><strong>Node and filename field</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>checkpoints</strong></td>
<td>One packaged generation model; may include encoder and VAE.</td>
<td>SD 1.5<br />
SDXL</td>
<td>v1-5-pruned-emaonly.safetensors<br />
sd_xl_base_1.0.safetensors</td>
<td>Load Checkpoint → ckpt_name</td>
</tr>
<tr class="even">
<td><strong>diffusion_models</strong></td>
<td>Standalone diffusion / transformer weights.</td>
<td>FLUX.1 Kontext Dev<br />
Z-Image Turbo</td>
<td>flux1-kontext-dev.safetensors<br />
z_image_turbo_bf16.safetensors</td>
<td>Load Diffusion Model → unet_name</td>
</tr>
<tr class="odd">
<td><strong>unet</strong></td>
<td>Alternate location for standalone diffusion weights.</td>
<td>FLUX.1 Schnell</td>
<td>flux1-schnell.safetensors</td>
<td>Load Diffusion Model → unet_name</td>
</tr>
<tr class="even">
<td><strong>clip</strong></td>
<td>Alternate text encoder directory.</td>
<td>SDXL / FLUX CLIP-L<br />
SDXL CLIP-G</td>
<td>clip_l.safetensors<br />
clip_g.safetensors</td>
<td>Load CLIP → clip_name; DualCLIPLoader → clip_name1 / clip_name2</td>
</tr>
<tr class="odd">
<td><strong>text_encoders</strong></td>
<td>Prompt encoder weights.</td>
<td>Z-Image Turbo Qwen3 4B<br />
FLUX.1 T5 XXL</td>
<td>qwen_3_4b.safetensors<br />
t5xxl_fp16.safetensors</td>
<td>Load CLIP / DualCLIPLoader; matching type</td>
</tr>
<tr class="even">
<td><strong>vae</strong></td>
<td>Converts between images and model latents.</td>
<td>FLUX / Z-Image AE<br />
SDXL VAE</td>
<td>ae.safetensors<br />
sdxl_vae.safetensors</td>
<td>Load VAE → vae_name</td>
</tr>
<tr class="odd">
<td><strong>configs</strong></td>
<td>Older model configuration files.</td>
<td>SD 1.x<br />
SD 2.x</td>
<td>v1-inference.yaml<br />
v2-inference-v.yaml</td>
<td>Specialized checkpoint loader → config_name when exposed</td>
</tr>
<tr class="even">
<td><strong>diffusers</strong></td>
<td>Model directory with separate component files.</td>
<td>SDXL Diffusers release</td>
<td>model_index.json<br />
unet/diffusion_pytorch_model.safetensors</td>
<td>Diffusers Loader → model_path / directory selector</td>
</tr>
</tbody>
</table>

Rows pair model examples and filenames in order. A compatible CLIP-L or VAE can sometimes be reused; do not assume every release uses the same file. Example filenames are representative and have not all been checked live.

## Modification and reference folders: model examples and filenames

<table>
<colgroup>
<col style="width: 14%" />
<col style="width: 19%" />
<col style="width: 18%" />
<col style="width: 28%" />
<col style="width: 19%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Folder</strong></th>
<th><strong>Purpose</strong></th>
<th><strong>Model examples / associated family</strong></th>
<th><strong>Example filename(s)</strong></th>
<th><strong>Node and filename field</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>loras</strong></td>
<td>Styles, characters or trained model alterations.</td>
<td>SDXL Lightning adaptation</td>
<td>sdxl_lightning_4step_lora.safetensors</td>
<td>Load LoRA → lora_name</td>
</tr>
<tr class="even">
<td><strong>embeddings</strong></td>
<td>Textual inversion token vectors.</td>
<td>SD 1.5</td>
<td>EasyNegative.safetensors<br />
badhandv4.pt</td>
<td>CLIP Text Encode prompt → embedding:EasyNegative (without extension)</td>
</tr>
<tr class="odd">
<td><strong>hypernetworks</strong></td>
<td>Legacy model alteration.</td>
<td>Compatible legacy SD model</td>
<td>my_style.pt (illustrative training name, not a verified release)</td>
<td>Hypernetwork Loader → hypernetwork_name</td>
</tr>
<tr class="even">
<td><strong>model_patches</strong></td>
<td>Model-specific alteration/control weights.</td>
<td>Z-Image Turbo Fun ControlNet</td>
<td>Z-Image-Turbo-Fun-Controlnet-Union-2.1.safetensors</td>
<td>Model-specific patch node; select its model filename field</td>
</tr>
<tr class="odd">
<td><strong>controlnet</strong></td>
<td>Pose, depth, edges or other structure.</td>
<td>SD 1.5 Canny<br />
SD 1.5 OpenPose</td>
<td>control_v11p_sd15_canny.pth<br />
control_v11p_sd15_openpose.pth</td>
<td>Load ControlNet Model → control_net_name</td>
</tr>
<tr class="even">
<td><strong>clip_vision</strong></td>
<td>Reference image feature encoder.</td>
<td>Wan CLIP vision H<br />
FLUX Redux SigCLIP</td>
<td>clip_vision_h.safetensors<br />
sigclip_vision_patch14_384.safetensors</td>
<td>Load CLIP Vision → clip_name</td>
</tr>
<tr class="odd">
<td><strong>style_models</strong></td>
<td>Compatible reference-image style conditioning.</td>
<td>FLUX.1 Redux</td>
<td>flux1-redux-dev.safetensors</td>
<td>Load Style Model → style_model_name</td>
</tr>
<tr class="even">
<td><strong>photomaker</strong></td>
<td>Compatible identity conditioning.</td>
<td>PhotoMaker v1 / v2</td>
<td>photomaker-v1.bin<br />
photomaker-v2.bin</td>
<td>PhotoMaker-specific loader → model selector</td>
</tr>
<tr class="odd">
<td><strong>gligen</strong></td>
<td>Bounding-box based object placement.</td>
<td>GLIGEN SD 1.4</td>
<td>gligen_sd14_textbox_pruned.safetensors</td>
<td>GLIGEN Loader → gligen_name</td>
</tr>
</tbody>
</table>

LoRAs and ControlNets must match the architecture they were trained for. Specialized nodes may expose different filename fields. Check their own installation instructions.

## Processing, video and audio folders: model examples and filenames

<table>
<colgroup>
<col style="width: 17%" />
<col style="width: 16%" />
<col style="width: 18%" />
<col style="width: 28%" />
<col style="width: 19%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Folder</strong></th>
<th><strong>Purpose</strong></th>
<th><strong>Model examples / associated family</strong></th>
<th><strong>Example filenames</strong></th>
<th><strong>Node and filename field</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>upscale_models</strong></td>
<td>Increase image resolution after decoding.</td>
<td>RealESRGAN / UltraSharp</td>
<td>4x-UltraSharp.pth<br />
RealESRGAN_x4plus.pth</td>
<td>Load Upscale Model → model_name</td>
</tr>
<tr class="even">
<td><strong>latent_upscale_models</strong></td>
<td>Enlarge model latent representation.</td>
<td>LTX Video spatial upscaler</td>
<td>ltxv-spatial-upscaler-0.9.8.safetensors</td>
<td>Matching latent upscaler → model selector</td>
</tr>
<tr class="odd">
<td><strong>vae_approx</strong></td>
<td>Fast preview or approximate decoding.</td>
<td>SD 1.x TAESD<br />
SDXL TAESDXL</td>
<td>taesd_decoder.pth<br />
taesdxl_decoder.pth</td>
<td>Preview decoder selection / compatible VAE loader</td>
</tr>
<tr class="even">
<td><strong>background_removal</strong></td>
<td>Remove or isolate background.</td>
<td>U²-Net / rembg</td>
<td>u2net.onnx</td>
<td>Compatible background removal node → model selector</td>
</tr>
<tr class="odd">
<td><strong>detection</strong></td>
<td>Detect faces, people or objects.</td>
<td>Ultralytics YOLOv8</td>
<td>yolov8n.pt</td>
<td>Compatible detector loader → model selector</td>
</tr>
<tr class="even">
<td><strong>geometry_estimation</strong></td>
<td>Depth or geometry prediction.</td>
<td>Depth Anything V2</td>
<td>depth_anything_v2_vitl.pth</td>
<td>Compatible geometry loader → model selector</td>
</tr>
<tr class="odd">
<td><strong>frame_interpolation</strong></td>
<td>Generate intermediate video frames.</td>
<td>RIFE 4.7</td>
<td>rife47.pth</td>
<td>Compatible interpolation loader → model selector</td>
</tr>
<tr class="even">
<td><strong>optical_flow</strong></td>
<td>Estimate motion between video frames.</td>
<td>RAFT</td>
<td>raft-things.pth</td>
<td>Compatible optical-flow loader → model selector</td>
</tr>
<tr class="odd">
<td><strong>audio_encoders</strong></td>
<td>Convert audio to model conditioning.</td>
<td>Wan audio conditioning / wav2vec2</td>
<td>wav2vec2_large_english_fp16.safetensors</td>
<td>Compatible audio encoder loader → model selector</td>
</tr>
</tbody>
</table>

Some YOLO, RIFE, U²-Net, RAFT and depth releases are used by custom nodes with their own model directories. The example is not a guarantee that the native folder or every node recognizes the file. Avoid untrusted pickle-based model files (.pt, .pth, .ckpt).

## Loader field reference: exactly where each filename goes

| **Component**                   | **Folder under models** | **Node**              | **Field name**               | **Example filename / value**                       |
|---------------------------------|-------------------------|-----------------------|------------------------------|----------------------------------------------------|
| **Combined checkpoint**         | checkpoints             | Load Checkpoint       | ckpt_name                    | sd_xl_base_1.0.safetensors                         |
| **Standalone generation model** | diffusion_models / unet | Load Diffusion Model  | unet_name                    | flux1-kontext-dev.safetensors                      |
| **Single text encoder**         | text_encoders / clip    | Load CLIP             | clip_name; type              | qwen_3_4b.safetensors; lumina2 for Z-Image example |
| **Two text encoders**           | text_encoders / clip    | DualCLIPLoader        | clip_name1; clip_name2; type | clip_l.safetensors; t5xxl_fp16.safetensors; flux   |
| **VAE**                         | vae                     | Load VAE              | vae_name                     | ae.safetensors                                     |
| **Image reference encoder**     | clip_vision             | Load CLIP Vision      | clip_name                    | sigclip_vision_patch14_384.safetensors             |
| **LoRA**                        | loras                   | Load LoRA             | lora_name                    | sdxl_lightning_4step_lora.safetensors              |
| **ControlNet**                  | controlnet              | Load ControlNet Model | control_net_name             | control_v11p_sd15_canny.pth                        |
| **Upscale model**               | upscale_models          | Load Upscale Model    | model_name                   | 4x-UltraSharp.pth                                  |

### DualCLIPLoader example (FLUX.1 Dev / Kontext)

| **clip_name1**         | **clip_name2**         | **type** | **Output and next node** |
|------------------------|------------------------|----------|--------------------------|
| **clip_l.safetensors** | t5xxl_fp16.safetensors | flux     | CLIP → CLIP Text Encode  |

Both encoder files belong in models/text_encoders (or models/clip). The actual workflow may reverse the two encoder selections, or use an appropriate quantized T5 release. CLIP text and CLIP Vision image encoders are not interchangeable.

## Model family compatibility: combined checkpoint or separate files

The table shows specific representative releases. “Not required” applies to a separately loaded example, not to every download in that family. A component marked included is stored inside the example checkpoint.

<table>
<colgroup>
<col style="width: 11%" />
<col style="width: 18%" />
<col style="width: 24%" />
<col style="width: 25%" />
<col style="width: 19%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Model family</strong></th>
<th><strong>Checkpoint example / status</strong></th>
<th><strong>Diffusion model</strong></th>
<th><strong>Text encoder(s)</strong></th>
<th><strong>VAE</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>SD 1.5</strong></td>
<td>v1-5-pruned-emaonly.safetensors</td>
<td>Included</td>
<td>CLIP-L (included)</td>
<td>SD 1.5 VAE (typically included in this example)</td>
</tr>
<tr class="even">
<td><strong>SDXL</strong></td>
<td>sd_xl_base_1.0.safetensors</td>
<td>Included</td>
<td>CLIP-L + CLIP-G (included)</td>
<td>SDXL VAE (included)</td>
</tr>
<tr class="odd">
<td><strong>FLUX.1 Dev</strong></td>
<td>Not required for split release</td>
<td>flux1-dev.safetensors</td>
<td>clip_l.safetensors<br />
t5xxl_fp16.safetensors</td>
<td>ae.safetensors</td>
</tr>
<tr class="even">
<td><strong>FLUX.1 Kontext Dev</strong></td>
<td>Not required for your inspected file</td>
<td>flux1-kontext-dev.safetensors</td>
<td>clip_l.safetensors<br />
t5xxl_fp16.safetensors</td>
<td>ae.safetensors</td>
</tr>
<tr class="odd">
<td><strong>Z-Image Turbo</strong></td>
<td>Not required for example workflow</td>
<td>z_image_turbo_bf16.safetensors</td>
<td>qwen_3_4b.safetensors</td>
<td>ae.safetensors</td>
</tr>
<tr class="even">
<td><strong>Qwen-Image</strong></td>
<td>Not required for split example</td>
<td>qwen_image_fp8_e4m3fn.safetensors</td>
<td>qwen_2.5_vl_7b_fp8_scaled.safetensors</td>
<td>qwen_image_vae.safetensors</td>
</tr>
</tbody>
</table>

### How the parts connect

| **Combined checkpoint**                                                                                                                                | **Separate-component release**                                                                                                                     |
|--------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| **Load Checkpoint supplies MODEL, CLIP and VAE if those weights are included. MODEL → KSampler. CLIP → text encoding. VAE → VAE Decode / VAE Encode.** | Load Diffusion Model supplies MODEL. Matching text encoder loader supplies CLIP. Load VAE supplies VAE. Connect each to the same downstream roles. |

Both packaging methods can implement the same architecture. Repackaged all-in-one versions also exist for newer families; check the exact release. A filename alone cannot establish which components are bundled.

## Why model families are packaged differently

Checkpoints are a distribution convenience, not a different generation mechanism. Separate weights allow the text encoders and VAE to be reused, swapped for compatible precision variants, or distributed independently. Combined weights simplify loading. Select the format the publisher provides.

| **Model family**         | **Why the example uses this packaging**                                                                                                                              | **Where to read the model specification**                                                            |
|--------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| **SD 1.5**               | Many ComfyUI/A1111 checkpoint releases bundle U-Net, CLIP-L and VAE. The publisher also distributes separate components in Diffusers format.                         | [SD 1.5 model repository](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5) |
| **SDXL**                 | Common checkpoint files bundle the two CLIP text encoders and VAE with the generator. Separate Diffusers packages also exist.                                        | [SDXL Base model card](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0)       |
| **FLUX.1 Dev / Schnell** | The standalone transformer is commonly distributed independently because the two reusable text encoders and AE are separate components. AIO repacks can bundle them. | [FLUX.1 Dev model card](https://huggingface.co/black-forest-labs/FLUX.1-dev)                  |
| **FLUX.1 Kontext Dev**   | Context/editing transformer uses the FLUX encoder/AE components. The exact file inspected in this guide has diffusion weights only.                                  | [FLUX.1 Kontext Dev model card](https://huggingface.co/black-forest-labs/FLUX.1-Kontext-dev)  |
| **Z-Image Turbo**        | The example loads the generator, Qwen3 4B text encoder and AE separately. Turbo is an accelerated variant, not a packaging format.                                   | [Z-Image Turbo model card](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo)                   |
| **Qwen-Image**           | The generator uses a compatible Qwen vision-language text encoder and its dedicated VAE. Example ComfyUI release exposes them as separate files.                     | [Qwen-Image model card](https://huggingface.co/Qwen/Qwen-Image)                               |

### ComfyUI sources for workflow and loader implementation

[Official ComfyUI model workflows](https://comfyanonymous.github.io/ComfyUI_examples/) — Example workflow JSON and model downloads. Find your exact family or variant and inspect the loader nodes.

[ComfyUI model-loading source](https://github.com/Comfy-Org/ComfyUI/blob/master/comfy/sd.py) — Implementation of checkpoint loading and external component recognition.

The publisher links explain architecture and release details; example precision variants and filenames in this guide have not all been live-verified. Some model cards show Diffusers Python workflows rather than ComfyUI nodes.

## Civitai file details: what each setting means and why it matters

<table>
<colgroup>
<col style="width: 16%" />
<col style="width: 26%" />
<col style="width: 32%" />
<col style="width: 24%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Label / option</strong></th>
<th><strong>Meaning</strong></th>
<th><strong>What to do with it</strong></th>
<th><strong>What it does not prove</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Type: Checkpoint</strong></td>
<td>Civitai model category.</td>
<td>Read the exact version description and linked workflow.</td>
<td>Does not prove encoder and VAE weights are included.</td>
</tr>
<tr class="even">
<td><strong>Base Model: SDXL / FLUX / etc.</strong></td>
<td>Architecture family.</td>
<td>Match LoRAs, VAE, text encoder and compatible workflow.</td>
<td>Does not determine the exact variant or packaging.</td>
</tr>
<tr class="odd">
<td><strong>SafeTensor<br />
.safetensors</strong></td>
<td>Tensor storage format; supports a readable JSON header.</td>
<td>Prefer trusted safetensors weights; inspect the header if unclear.</td>
<td>Does not identify a model’s role.</td>
</tr>
<tr class="even">
<td><strong>FP32 / FP16 / BF16</strong></td>
<td>Numerical precision. FP16 and BF16 use 16 bits/weight; FP32 uses 32.</td>
<td>Use compatible precision for your GPU and loader. Lower precision can save memory.</td>
<td>Does not say which components are bundled.</td>
</tr>
<tr class="odd">
<td><strong>FP8 / quantized / GGUF</strong></td>
<td>Reduced precision or compressed weights; GGUF is a container.</td>
<td>Check exact architecture, quantization and required loader; some GGUF releases use custom nodes.</td>
<td>Does not guarantee identical speed, quality or compatibility.</td>
</tr>
<tr class="even">
<td><strong>Full / Pruned / EMA-only</strong></td>
<td>Version-specific packaging; pruned may remove training state or other weights. EMA-only keeps EMA weights where provided.</td>
<td>Read the file description; inspect component groups if unsure.</td>
<td>Full is not synonymous with complete checkpoint.</td>
</tr>
<tr class="odd">
<td><strong>All-in-one / CLIP + VAE included</strong></td>
<td>Strong indication of a complete packaged model.</td>
<td>Load Checkpoint, confirm usable outputs.</td>
<td>Not verified merely by filename.</td>
</tr>
<tr class="even">
<td><strong>UNET/transformer only</strong></td>
<td>Strong indication of standalone diffusion weights.</td>
<td>Load Diffusion Model, plus required external encoder(s) and VAE.</td>
<td>Does not tell you exactly which encoder or VAE.</td>
</tr>
</tbody>
</table>

[Safetensors specification](https://github.com/huggingface/safetensors) — File structure and header metadata.

[ComfyUI documentation](https://docs.comfy.org/) — Loader options and model-specific workflow tutorials; verify Civitai creator instructions for fine-tunes.

## Identify an unclear download: read the header and decide

The following command reads the JSON header of a safetensors file, not its tensor data. From Windows Command Prompt, use your portable installation directory and replace the final quoted path with your model file.

```bat
cd /d C:\ComfyUI_Local\ComfyUI_windows_portable
python_embeded\python.exe -c "import json,struct,sys; from collections import Counter; f=open(sys.argv[1],'rb'); n=struct.unpack('<Q',f.read(8))[0]; assert 0<n<=100000000; h=json.loads(f.read(n)); print(*Counter('.'.join(k.split('.')[:2]) if k.startswith(('model.','conditioner.','text_encoders.')) else k.split('.')[0] for k in h if k!='__metadata__').most_common(),sep='\n')" "C:\path\model.safetensors"
```



### Decision chart: observed contents → file classification → loader

| **Recognizable weight groups present**                       | **Likely file classification**              | **Folder / loader**                                  |
|--------------------------------------------------------------|---------------------------------------------|------------------------------------------------------|
| **Diffusion + actual text encoder(s) + actual VAE**          | Combined checkpoint                         | checkpoints / Load Checkpoint                        |
| **Diffusion only; no recognized independent encoder or VAE** | Standalone diffusion model (confirm family) | diffusion_models or unet / Load Diffusion Model      |
| **Diffusion + only one of the other components**             | Partial checkpoint or specialized package   | Check exact release; add missing matching components |
| **Standalone prompt encoder**                                | Text encoder                                | text_encoders or clip / appropriate CLIP loader      |
| **Standalone image/latent encoder and decoder**              | VAE candidate                               | vae / Load VAE                                       |
| **LoRA or ControlNet key patterns**                          | Add-on weights, not a complete generator    | loras / controlnet / model_patches as appropriate    |
| **Unrecognized or mixed patterns**                           | Unknown or special model                    | Check source or creator workflow; do not guess       |

Numbers are counts of tensor entries. They do not determine CFG, denoise, steps or whether a file is complete. A direct model-card/workflow match and successful compatible loader remain stronger confirmation. This header command is for safetensors only.

## Tensor names: meaning, associated model and example file

<table>
<colgroup>
<col style="width: 22%" />
<col style="width: 31%" />
<col style="width: 18%" />
<col style="width: 27%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Observed tensor name / prefix</strong></th>
<th><strong>What it indicates</strong></th>
<th><strong>Associated model example</strong></th>
<th><strong>Example filename(s)</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>model.diffusion_model<br />
input_blocks / output_blocks</strong></td>
<td>U-Net or diffusion weights. May be part of a combined package.</td>
<td>Stable Diffusion 1.5 / SDXL</td>
<td>v1-5-pruned-emaonly.safetensors<br />
sd_xl_base_1.0.safetensors</td>
</tr>
<tr class="even">
<td><strong>double_blocks + single_blocks</strong></td>
<td>FLUX-style transformer weight groups.</td>
<td>FLUX.1 Dev / Kontext</td>
<td>flux1-kontext-dev.safetensors</td>
</tr>
<tr class="odd">
<td><strong>joint_blocks (x_block / context_block)</strong></td>
<td>SD3-style joint transformer clue.</td>
<td>SD 3.5 Large</td>
<td>sd3.5_large.safetensors</td>
</tr>
<tr class="even">
<td><strong>cond_stage_model / conditioner.embedders</strong></td>
<td>Actual text encoding/conditioning weights inside common checkpoints.</td>
<td>SD 1.5 / SDXL checkpoint</td>
<td>v1-5-pruned-emaonly.safetensors<br />
sd_xl_base_1.0.safetensors</td>
</tr>
<tr class="odd">
<td><strong>text_model / encoder.block / model.layers</strong></td>
<td>Examples of CLIP, T5 or language-model encoder groups. Must match exact architecture.</td>
<td>CLIP-L / T5 XXL / Qwen3</td>
<td>clip_l.safetensors<br />
t5xxl_fp16.safetensors<br />
qwen_3_4b.safetensors</td>
</tr>
<tr class="even">
<td><strong>first_stage_model / vae; encoder + decoder</strong></td>
<td>VAE in a package, or a standalone image/latent model.</td>
<td>SDXL checkpoint / FLUX AE</td>
<td>sd_xl_base_1.0.safetensors<br />
ae.safetensors</td>
</tr>
<tr class="odd">
<td><strong>lora_up / lora_down / lora_A / lora_B</strong></td>
<td>LoRA adapters; not full model weights.</td>
<td>SDXL Lightning LoRA</td>
<td>sdxl_lightning_4step_lora.safetensors</td>
</tr>
<tr class="even">
<td><strong>control_model / zero_convs / controlnet_*</strong></td>
<td>ControlNet clues in compatible releases.</td>
<td>SD 1.5 Canny ControlNet</td>
<td>control_v11p_sd15_canny.pth</td>
</tr>
<tr class="odd">
<td><strong>vision_model / visual</strong></td>
<td>Vision or multimodal encoder clues.</td>
<td>FLUX Redux SigCLIP</td>
<td>sigclip_vision_patch14_384.safetensors</td>
</tr>
<tr class="even">
<td><strong>img_in / txt_in / guidance_in</strong></td>
<td>Internal diffusion-model projections; do NOT imply bundled text encoder or VAE.</td>
<td>FLUX.1 Kontext</td>
<td>flux1-kontext-dev.safetensors</td>
</tr>
</tbody>
</table>

These filenames are representative model examples, not promises that every repack uses identical prefixes. The inspection command applies only to safetensors; the .pth ControlNet is a separate format. Prefixes can be nested under wrappers.

## Model architecture signatures: what to recognize and where to verify

<table style="width:100%;">
<colgroup>
<col style="width: 26%" />
<col style="width: 22%" />
<col style="width: 27%" />
<col style="width: 23%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Family clue / observed name pattern</strong></th>
<th><strong>Likely family</strong></th>
<th><strong>Example filename</strong></th>
<th><strong>What remains unknown</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>input_blocks, middle_block, output_blocks</strong></td>
<td>Classic SD U-Net: SD 1.x, SD 2.x, SDXL and derivatives</td>
<td>v1-5-pruned-emaonly.safetensors<br />
sd_xl_base_1.0.safetensors</td>
<td>Need context dimensions and exact release to distinguish SDXL, Pony and Illustrious.</td>
</tr>
<tr class="even">
<td><strong>double_blocks + single_blocks, img_in / txt_in</strong></td>
<td>FLUX.1-style transformer</td>
<td>flux1-kontext-dev.safetensors</td>
<td>Variant (Dev, Kontext, Schnell) and training settings cannot be inferred from group counts alone.</td>
</tr>
<tr class="odd">
<td><strong>joint_blocks, x_block, context_block</strong></td>
<td>SD3 / SD3.5-style transformer</td>
<td>sd3.5_large.safetensors</td>
<td>Exact variant, encoder combination and settings.</td>
</tr>
<tr class="even">
<td><strong>noise_refiner + context_refiner, layers</strong></td>
<td>Z-Image / Lumina-style clue</td>
<td>z_image_turbo_bf16.safetensors</td>
<td>Exact Z-Image family or Turbo variant.</td>
</tr>
<tr class="odd">
<td><strong>transformer_blocks with img_in / txt_in</strong></td>
<td>Possible Qwen-Image or other transformer</td>
<td>qwen_image_fp8_e4m3fn.safetensors</td>
<td>Generic pattern; require additional keys and tensor shapes.</td>
</tr>
<tr class="even">
<td><strong>patch_embedding, blocks, time_embedding, text_embedding</strong></td>
<td>Possible Wan video diffusion model</td>
<td>wan2.1_t2v_1.3B_fp16.safetensors (representative release name)</td>
<td>Generic pattern; confirm specific model</td>
</tr>
</tbody>
</table>

### Check your installed ComfyUI source rather than guessing

```bat
findstr /n /i /c:"double_blocks" /c:"single_blocks" "ComfyUI\comfy\model_detection.py" "ComfyUI\comfy\ldm\flux\model.py"
```

From your portable directory, run that as one command. Replace the searched name with another identifier for an unfamiliar model. The detection code also checks tensor dimensions and key combinations.

[ComfyUI model detection](https://github.com/Comfy-Org/ComfyUI/blob/master/comfy/model_detection.py) — Architecture rules and supported models.

[Official FLUX source](https://github.com/black-forest-labs/flux/blob/main/src/flux/model.py) — Dual-stream and single-stream block definitions.

Source locations are provided for independent verification, but their live contents were not checked for this revision. Model signatures are clues, not universal IDs.

## Worked example: your FLUX.1 Kontext Dev file

File: flux1-kontext-dev.safetensors. These are the actual top-level groups from your inspection. Counts are stored tensor entries, not KSampler settings.

| **Observed name** | **Count** | **What it means**                                                        |
|-------------------|-----------|--------------------------------------------------------------------------|
| **double_blocks** | 456       | Dual-stream transformer weights process separate image and text streams. |
| **single_blocks** | 304       | Single-stream transformer weights process combined features.             |
| **final_layer**   | 4         | Final output projection of the diffusion network.                        |
| **guidance_in**   | 4         | Embedded guidance input; not KSampler CFG itself.                        |
| **time_in**       | 4         | Denoising timestep embedding.                                            |
| **vector_in**     | 4         | Additional conditioning vector.                                          |
| **img_in**        | 2         | Receives incoming image latent features; not a VAE.                      |
| **txt_in**        | 2         | Receives already encoded text; not CLIP or T5.                           |

**Architecture:** Recognizable FLUX.1 identifiers. 456 ÷ 24 = 19 double blocks and 304 ÷ 8 = 38 single blocks, consistent with the per-block output and FLUX.1 structure. Counts alone do not establish Kontext.

**Conclusion:** The exact release and absence of recognizable VAE or independent text-encoder groups support standalone diffusion loading.

| **Required component** | **Filename**                                | **Folder / node field**                                            |
|------------------------|---------------------------------------------|--------------------------------------------------------------------|
| **Diffusion model**    | flux1-kontext-dev.safetensors               | diffusion_models / Load Diffusion Model: unet_name                 |
| **Text encoders**      | clip_l.safetensors + t5xxl_fp16.safetensors | text_encoders / DualCLIPLoader: clip_name1 / clip_name2, type flux |
| **VAE**                | ae.safetensors                              | vae / Load VAE: vae_name                                           |
| **Checkpoint**         | Not required for this file                  | No Load Checkpoint node                                            |

[FLUX.1 Kontext Dev model card](https://huggingface.co/black-forest-labs/FLUX.1-Kontext-dev) — Exact variant and model usage; use a matching Kontext workflow for reference-image conditioning.

## KSampler settings: what they control and why they change

| **Setting**   | **What it does**                                              | **Why to adjust it**                                                                      | **How to choose it**                                                                           |
|---------------|---------------------------------------------------------------|-------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| **Seed**      | Selects initial noise.                                        | Keep fixed while comparing settings.                                                      | Any seed; use random when seeking variation.                                                   |
| **Steps**     | Number of denoising iterations.                               | Distilled models are trained for fewer steps; more is not always better.                  | Use exact variant’s recommended count or range.                                                |
| **CFG**       | Conventional classifier-free prompt guidance scale.           | Too high can cause harsh or overcooked images; CFG 1 normally bypasses negative guidance. | Conventional SD models \> 1; many distilled/flow workflows use 1 plus model-specific guidance. |
| **Sampler**   | Numerical denoising method (euler, dpmpp_2m, etc.).           | Trained accelerated models may require particular methods.                                | Use recommended model pair before experimenting.                                               |
| **Scheduler** | Noise level distribution across steps (simple, karras, etc.). | Changes how sampling time is distributed.                                                 | Use the sampler/scheduler pair in the example workflow.                                        |
| **Denoise**   | How much starting latent is regenerated.                      | Lower values preserve input more for image editing.                                       | Text-to-image normally 1.0; image-to-image start 0.25–0.65 depending on preservation.          |

### Common pairs and when they are used

| **Sampler + scheduler**    | **Typical use**                  | **Why**                                   |
|----------------------------|----------------------------------|-------------------------------------------|
| **dpmpp_2m + karras**      | Ordinary SD 1.5 / SDXL           | Common detailed, stable baseline.         |
| **euler + simple**         | Many modern flow-based models    | Common matching workflow pair.            |
| **res_multistep + simple** | Z-Image Turbo screenshot example | Exact example uses eight-step sampling.   |
| **lcm + sgm_uniform**      | LCM-accelerated models           | Matching accelerated model/LoRA required. |

Denoise guide: 0.10–0.25 minor changes; 0.25–0.45 detail enhancement; 0.45–0.65 moderate change; 0.65–0.90 substantial regeneration; 1.00 full text-to-image denoising.

[ComfyUI sampler implementation](https://github.com/Comfy-Org/ComfyUI/blob/master/comfy/samplers.py) — Sampler and scheduler behavior; actual presets are model-specific, not encoded by tensor groups.

## KSampler starting presets: ordinary and flow-based models

These are practical starting test values, not official universal defaults. When the creator recommends different settings for your exact version, use those. Denoise 1.0 for ordinary text-to-image.

| **Model / variant**    | **Steps** | **CFG** | **Sampler**     | **Scheduler** | **Why / extra guidance**                                                             | **Model source to verify**                                                                |
|------------------------|-----------|---------|-----------------|---------------|--------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| **SD 1.5**             | 25        | 7       | dpmpp_2m        | karras        | Traditional diffusion guidance. More steps than distilled models.                    | [SD 1.5 card](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5)  |
| **SDXL**               | 30        | 6       | dpmpp_2m        | karras        | Standard XL baseline; follow fine-tune notes.                                        | [SDXL card](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0)       |
| **Pony XL**            | 30        | 6       | euler_ancestral | normal        | SDXL derivative; exact fine-tune prompts and settings matter.                        | [Civitai model versions](https://civitai.com/models)                               |
| **Illustrious XL**     | 28        | 5       | euler_ancestral | normal        | SDXL derivative; use creator recommendations.                                        | [Civitai model versions](https://civitai.com/models)                               |
| **SD 3.5 Large**       | 28        | 4.5     | euler           | sgm_uniform   | Non-Turbo variant; sample and guidance vary by release.                              | [SD 3.5 Large card](https://huggingface.co/stabilityai/stable-diffusion-3.5-large) |
| **FLUX.1 Dev**         | 25        | 1       | euler           | simple        | FluxGuidance often starts around 3.5; keep KSampler CFG at 1 in compatible workflow. | [FLUX.1 Dev card](https://huggingface.co/black-forest-labs/FLUX.1-dev)             |
| **FLUX.1 Kontext Dev** | 25        | 1       | euler           | simple        | Use matching Kontext workflow with reference-image conditioning; verify guidance.    | [Kontext Dev card](https://huggingface.co/black-forest-labs/FLUX.1-Kontext-dev)    |
| **Qwen-Image**         | 30        | 2.5     | euler           | simple        | Use exact Qwen image workflow; follow any specified model-sampling shift.            | [Qwen-Image card](https://huggingface.co/Qwen/Qwen-Image)                          |

### Comparing settings correctly

Use the same model, seed, prompt, resolution and input latent. Change one value at a time. Verify that the loader type, latent node, guidance node and model-sampling patch are correct before attributing a poor result to KSampler.

Publisher model cards may express settings in Diffusers terminology; use the compatible ComfyUI example workflow to map those settings to sampler/scheduler names. These starting presets were not individually live-verified.

## KSampler starting presets: accelerated models and your Z-Image workflow

| **Model / variant**       | **Steps** | **CFG** | **Sampler**     | **Scheduler** | **Why / compatibility**                | **Model card**                                                                             |
|---------------------------|-----------|---------|-----------------|---------------|----------------------------------------|--------------------------------------------------------------------------------------------|
| **SDXL Turbo**            | 4         | 1       | euler_ancestral | sgm_uniform   | Distilled for few steps.               | [SDXL Turbo](https://huggingface.co/stabilityai/sdxl-turbo)                         |
| **SDXL Lightning 4-step** | 4         | 1       | euler           | sgm_uniform   | Match exact 4-step checkpoint/LoRA.    | [Lightning](https://huggingface.co/ByteDance/SDXL-Lightning)                        |
| **SDXL LCM**              | 6         | 1.5     | lcm             | sgm_uniform   | Requires compatible LCM model/LoRA.    | [LCM LoRA](https://huggingface.co/latent-consistency/lcm-lora-sdxl)                 |
| **SD 3.5 Large Turbo**    | 4         | 1       | euler           | simple        | Turbo variant, not standard Large.     | [SD 3.5 Turbo](https://huggingface.co/stabilityai/stable-diffusion-3.5-large-turbo) |
| **FLUX.1 Schnell**        | 4         | 1       | euler           | simple        | Distilled Schnell variant, not Dev.    | [Schnell](https://huggingface.co/black-forest-labs/FLUX.1-schnell)                  |
| **Z-Image Turbo**         | 8         | 1       | res_multistep   | simple        | Your screenshot’s eight-step workflow. | [Z-Image Turbo](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo)                    |

### Your Z-Image Turbo example: required fields

| **Node**                                          | **Filename or setting**                                                       | **Field / connection**                                   |
|---------------------------------------------------|-------------------------------------------------------------------------------|----------------------------------------------------------|
| **Load Diffusion Model**                          | z_image_turbo_bf16.safetensors (representative file; screenshot is truncated) | unet_name                                                |
| **Load CLIP**                                     | qwen_3_4b.safetensors                                                         | clip_name; type lumina2                                  |
| **Load VAE**                                      | ae.safetensors                                                                | vae_name                                                 |
| **EmptySD3LatentImage**                           | 1024 × 1024, batch 1                                                          | width, height, batch_size                                |
| **ModelSamplingAuraFlow**                         | 3.00                                                                          | shift                                                    |
| **KSampler**                                      | 8 steps; CFG 1.0; res_multistep; simple; denoise 1.00                         | steps, cfg, sampler_name, scheduler, denoise             |
| **ConditioningZeroOut / VAE Decode / Save Image** | Negative conditioning; decode and save                                        | KSampler negative; VAE Decode samples; Save Image images |

A Turbo or Lightning label alone is not a guarantee of the required step count. Use the exact variant’s published recommendations. The Z-Image settings above are from your screenshot.

## Troubleshooting and reusable model record

| **Symptom**                                         | **Check first**                                                                                         |
|-----------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| **File missing from dropdown**                      | Folder, extension, matching loader node, and refresh model list or restart ComfyUI.                     |
| **Missing CLIP or VAE warning**                     | Checkpoint may not contain both. Load missing compatible component separately.                          |
| **Tensor shape or architecture error**              | Model family, compatible encoder/VAE, latent node and LoRA/control architecture.                        |
| **Poor result / prompt mismatch**                   | Exact model workflow, guidance, model shift, dimensions, steps, CFG, sampler and scheduler.             |
| **Image edit changes too much / insufficient VRAM** | Lower denoise for more preservation; reduce resolution/batch or use supported lower precision for VRAM. |

### Save one record for each model you download

| **Field**                     | **Your entry** | **Field**                       | **Your entry** |
|-------------------------------|----------------|---------------------------------|----------------|
| **Exact model + variant**     |                | Source URL / version            |                |
| **Family / resolution**       |                | Checkpoint filename or N/A      |                |
| **Diffusion filename or N/A** |                | Text encoder(s) / loader type   |                |
| **VAE / latent node**         |                | Required LoRA / control / nodes |                |
| **Steps / CFG / denoise**     |                | Sampler / scheduler             |                |
| **Guidance / shift**          |                | Saved workflow path             |                |

[ComfyUI official documentation](https://docs.comfy.org/) — Tutorials and node reference.

[ComfyUI example workflows](https://comfyanonymous.github.io/ComfyUI_examples/) — Example model files and workflows.

[Civitai models](https://civitai.com/models) — Creator descriptions and version choices.

All source links are provided for independent checking; live repository contents were not available to verify during this edit. Confirm exact filename, model version, compatibility and recommended settings before downloading.
