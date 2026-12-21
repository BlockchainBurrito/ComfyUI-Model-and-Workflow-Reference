# ComfyUI Model and Workflow Reference

A reference for ComfyUI Windows portable users, including model files, components, hardware requirements, workflow nodes, and KSampler settings.

## Documents

| Document | Read on GitHub | Download original |
| --- | --- | --- |
| **ComfyUI Model and Workflow Reference** | [Read the complete guide](ComfyUI_Model_and_Workflow_Reference.md) | [Download Word (.docx)](ComfyUI_Model_and_Workflow_Reference.docx?raw=true) |
| **ComfyUI Model Catalog** | [Browse all 567 model entries](ComfyUI_Model_Catalog.md) | [Download Markdown (.md)](ComfyUI_Model_Catalog.md?raw=true) |
| **ComfyUI Model Catalog by Family** | [Browse model families, component groups, and hardware requirements](ComfyUI_Model_Catalog_By_Family.md) | [Download Markdown (.md)](ComfyUI_Model_Catalog_By_Family.md?raw=true) |

## Workflow guide

Learn how to:

- Identify the files required by each model family and choose the correct folders and loaders.
- Understand hardware, VRAM, precision and quantization requirements.
- Distinguish a combined checkpoint from separate diffusion models, text encoders and VAEs.
- Inspect a safetensors header to identify model architecture clues.
- Choose KSampler steps, CFG, sampler, scheduler and denoise settings for specific model variants.

[Open the workflow guide](ComfyUI_Model_and_Workflow_Reference.md)

## Model catalog

The catalog contains 567 entries grouped by model type. Each entry lists its model name, base model, model card, type, model base, path, filename and size.

[Open the model catalog](ComfyUI_Model_Catalog.md)

## Model catalog by family

The same 567 model entries are organized by model family, with checkpoints, diffusion models, text encoders, VAEs, LoRAs, ControlNets, and other relevant component and node groups listed under each family.

Each of the 72 family and overview sections includes estimated system RAM, GPU VRAM, example graphics cards, and workload-specific considerations. Hardware figures are planning estimates, not tested minimum requirements.

[Open the model catalog by family](ComfyUI_Model_Catalog_By_Family.md)

## Sources and limitations

- [ComfyUI documentation](https://docs.comfy.org/)
- [ComfyUI workflow examples](https://comfyanonymous.github.io/ComfyUI_examples/)
- [ComfyUI model list](https://github.com/Comfy-Org/ComfyUI-Manager/blob/main/model-list.json)

 install the portable version of Comfyui if you truly want to do things locally.
- [Installing ConfyUI Manually "Portable"](https://github.com/Comfy-Org/ComfyUI/blob/master/docs/installation.md#windows-portable)
- [ComfyUI-Manager](https://github.com/Comfy-Org/ComfyUI-Manager)

The catalog is a snapshot of the supplied registry. Some exact upstream base models are not documented. Hardware planning estimates and sampler presets should be checked against the exact model version and its published workflow.
