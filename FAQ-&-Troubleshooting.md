> **Current documentation:** Start with [Common Issues](https://docs.lykos.ai/stability-matrix/troubleshooting/common-issues.html) in the [official docs](https://docs.lykos.ai). For relocating your library, see [Data Directory](https://docs.lykos.ai/stability-matrix/getting-started/data-directory.html); for ComfyUI model paths, see [Shared Folders](https://docs.lykos.ai/stability-matrix/advanced/shared-folders.html).
>
> This legacy page is retained for additional details. The existing-package import procedure, off-screen window reset, and custom `extra_model_paths.yaml` example below do not yet have direct replacements in those docs.

# FAQ

## 1. Can I move Stability Matrix to another drive or computer?
- Yes, the Data Directory in both Portable mode and selected directory mode is able to be moved to another computer.
  - In portable mode, simply move the "Data" folder along with the app (keeping them in the same destination directory). 
  - In selected directory mode, move the app and the Data Directory separately. When you start the app for the first time after moving, it will prompt you to select a Data Directory again - select the destination where you moved the new Data Directory and it will be recognized.
> The Data Directory holds platform-specific assets and should not be moved to another Operating System type (i.e. Windows -> Linux)

## 2. Can I import an existing local Package to Stability Matrix?
- Yes, if you have a standard install of our supported packages (main package folder should contain a "venv") you can move the package folder under `(Data)/Packages` where `(Data)` is your selected Data folder. After that navigate to the Package page and it should show as an "Unknown Package"
> ℹ️ **Note** - The import will move existing model files into the shared model folder in `(Data)/Models`, it may take a few minutes depending on disk speed. If there are conflicts with existing files the import may fail, if this is the case please remove existing model files before importing then manually move to the shared folder as required.  

<img width="277" alt="image" src="https://github.com/LykosAI/StabilityMatrix/assets/13956642/d00e7a23-7cf4-4b91-847d-b001579aad3b">

Next, follow the prompt to select the type and version of the package. If you're not sure about the version, you can select the latest.

<img width="277" alt="image" src="https://github.com/LykosAI/StabilityMatrix/assets/13956642/1d087fb4-61b5-4ba6-9126-8002173fb05f">

# Troubleshooting

## 1. The app starts but is not visible / appears to be off-screen
> We've added more checks from v2.1.0 onwards, but this sometimes happened in multi-monitor setups when the last saved window position is out of 
bounds. 

To fix this start the app once with the launch argument `--reset-window-position`

## 2. Stability Matrix keeps overwriting my changes to ComfyUI's `extra_model_paths.yaml` file!
When Model Sharing is set to "Config" for ComfyUI, we always update the `stability_matrix` section with links to our model folders. If you want to add your own, you'll need to add your extra paths outside of the `stability_matrix` section. For example, a new category named `foobar`:

```
foobar:
  checkpoints: C:\My\path\to\checkpoints
  ... etc ...
stability_matrix:
  checkpoints: G:\SMData\Data\Data\Models\StableDiffusion
  vae: G:\SMData\Data\Data\Models\VAE
  loras: >-
    G:\SMData\Data\Data\Models\Lora

    G:\SMData\Data\Data\Models\LyCORIS
  upscale_models: >-
    G:\SMData\Data\Data\Models\ESRGAN

    G:\SMData\Data\Data\Models\RealESRGAN

    G:\SMData\Data\Data\Models\SwinIR
  embeddings: G:\SMData\Data\Data\Models\TextualInversion
... etc ...
```

Please check the [ComfyUI example file](https://github.com/comfyanonymous/ComfyUI/blob/master/extra_model_paths.yaml.example) for more details.