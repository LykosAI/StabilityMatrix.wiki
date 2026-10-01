> **Current documentation:** See the [Inference overview](https://docs.lykos.ai/stability-matrix/inference/overview.html) and [Text to Image walkthrough](https://docs.lykos.ai/stability-matrix/inference/text-to-image.html) in the [official docs](https://docs.lykos.ai).
>
> This legacy guide and its screenshots are retained for reference. Detailed model-loader choices and advanced add-ons such as ControlNet, FreeU, HiRes Fix, and FaceDetailer are not fully covered by those pages yet; consult the [docs index](https://docs.lykos.ai/stability-matrix/) for available and planned topics.

# Using Inference in Stability Matrix

The **Inference** tab in Stability Matrix lets you easily generate images or videos with a straightforward interface powered by ComfyUI for optimal performance.

---

## Getting Started
To use the Inference tab, you'll first need to install **ComfyUI** or **ComfyUI-Zluda**:

1. Navigate to the **Packages** tab.
2. Click the **Add Packages** button at the bottom.

<img width="864" alt="image" src="https://github.com/user-attachments/assets/87d4ceba-297f-48a5-b79e-2a4df90315fd" />

---

## Accessing the Inference Tab
After installing ComfyUI, open the **Inference** tab from the sidebar (second from the top):

<img width="155" alt="image" src="https://github.com/user-attachments/assets/e9cb6fec-8a1f-4901-9b0e-5ec9534bbce0" />

You'll see the Inference interface:

![image](https://github.com/user-attachments/assets/21d549da-5931-4a7b-8f60-bf08b0851487)

Let's explore each component in detail:

---

### Launching ComfyUI

If ComfyUI isn't running yet, click the **Launch** button to start it:

<img width="1913" alt="image" src="https://github.com/user-attachments/assets/e6f82411-7554-4446-a23f-bd836077f6c1" />

---

### Selecting a Model
Use the **Model Selector** to choose the model for your image generation:

<img width="1913" alt="image" src="https://github.com/user-attachments/assets/6b700f90-b88d-48db-a496-127d8eed7b8d" />

Click the dropdown to see available models, including metadata and preview images:

<img width="409" alt="image" src="https://github.com/user-attachments/assets/a19285cf-798c-4786-b7da-67522e6899e8" />

Advanced options (VAE selection, CLIP skip, LoRAs) can be found by clicking the ⚙️ icon:

<img width="547" alt="image" src="https://github.com/user-attachments/assets/2ebb2d03-6d7e-47c5-8295-60b88f8faed5" />

#### Loading UNet-only Models (e.g., Flux)
For special cases like UNet-only models (without text encoder or VAE):

1. Enable **Model Loader** from the ⚙️ menu:

<img width="250" alt="image" src="https://github.com/user-attachments/assets/29de3239-90f2-4983-bed1-a005dd9055f8" />

2. Choose the correct model loader based on your file type:
   - **GGUF**: `.gguf`
   - **nf4**: `cool_model_nf4.safetensors`
   - **UNet**: All other `.safetensors` files

Selecting a loader may prompt additional options to appear. For example, Flux.1-Dev using Q4_0 GGUF:

<img width="350" alt="image" src="https://github.com/user-attachments/assets/f3a09e17-e9ab-4d43-b07f-0fca3f8c14c4" />

---

### Configuring Sampler Settings
Here, you'll set essential generation parameters such as sampler, scheduler, CFG scale, width, and height:

<img width="1913" alt="image" src="https://github.com/user-attachments/assets/65fd9244-b984-48b5-82b5-b998e29df7bf" />

- Click the **➕ button** at the bottom to enable addons like ControlNet, FreeU, or CFG Rescale:

<img width="372" alt="image" src="https://github.com/user-attachments/assets/889081e8-6510-4f66-b404-47b0f42505ca" />

---

### Additional Sampling Steps
Add extra sampling steps like HiRes Fix or FaceDetailer from the **➕ button** next to "Steps":

<img width="361" alt="image" src="https://github.com/user-attachments/assets/08b9f2ec-ff6a-48ae-a7b1-91a0c4cbb669" />

By default, HiresFix and Upscaler are included but disabled. Toggle these on as needed:

<img width="340" alt="image" src="https://github.com/user-attachments/assets/55a63c8c-7ef1-42de-8a2a-b3a45567c22b" />

---

### Managing Seeds and Batch Generation
<img width="1913" alt="image" src="https://github.com/user-attachments/assets/15fdc7a8-ddde-46b0-b05b-8d022881d43e" />

Control seed settings and batch generation:

- **Seed**:
  - Random seed (new each time): The button will display a D20 🎲.
  - Custom seed: Lock by clicking 🎲 and enter your desired value.

![image](https://github.com/user-attachments/assets/eec7eedc-4191-400b-9c15-9dbad8687822)
![image](https://github.com/user-attachments/assets/d4a5036a-748f-475b-b7ba-9a4b24532a93)

- **Batch Size**: Number of images per generation.
- **Batch Count**: Number of batches to execute.

---

### Writing Prompts
<img width="1913" alt="image" src="https://github.com/user-attachments/assets/bff3c9ce-42c3-42ae-a89a-608f8b8f66ee" />

Input your generation prompts here. Inference supports auto-completion and suggestions:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/5afbac4f-e4cf-4ccf-b11d-99102f92c9fe" />

#### Prompt Syntax

Inference supports structured syntax for prompts with modifiers to refine results.

<img width="750" alt="image" src="https://github.com/user-attachments/assets/0c4d7e89-d925-4aee-b42c-1945bede6411" />

---

### Viewing Results
Generated images appear in the **Preview** area and automatically save to the **Gallery**:

<img width="1913" alt="image" src="https://github.com/user-attachments/assets/3ec603e5-51f8-482a-b2a8-3816795da39e" />

---

## Managing the Gallery
View all generated images in the Gallery. **You can drag an image from the Gallery into any other control on the Inference page to re-load all settings that created that image.**

<img width="1918" alt="image" src="https://github.com/user-attachments/assets/882b20c1-1f30-4117-8ab9-c4a6c55ffe3a" />


---

### Customizing the Interface
Drag components by their title bars to rearrange or resize the layout to suit your workflow:

https://github.com/user-attachments/assets/43f86416-1ecb-46b9-a89b-d4c7b013d77b

---

You're all set to generate images and videos with ease using Inference!

