# Inference in Stability Matrix
The Inference tab allows you to generate images or video directly in Stability Matrix, with a simple interface and a ComfyUI backend for the best performance.

## Getting Started
You will need **ComfyUI** or **ComfyUI-Zluda** installed in order to use Inference. You can install ComfyUI from the "Add Packages" button at the bottom of the Packages tab.

<img width="864" alt="image" src="https://github.com/user-attachments/assets/87d4ceba-297f-48a5-b79e-2a4df90315fd" />

## Using Inference
Once ComfyUI is installed, you can now navigate to the Inference tab.
The Inference tab is the 2nd tab from the top in the sidebar:

<img width="155" alt="image" src="https://github.com/user-attachments/assets/e9cb6fec-8a1f-4901-9b0e-5ec9534bbce0" />

In the Inference tab, you'll be greeted with a screen that looks like this:

![image](https://github.com/user-attachments/assets/21d549da-5931-4a7b-8f60-bf08b0851487)

Lets break down each section:
### Launch Button
<img width="1913" alt="image" src="https://github.com/user-attachments/assets/e6f82411-7554-4446-a23f-bd836077f6c1" />

Use this to start the ComfyUI backend if it's not running.

### Model Selector
<img width="1913" alt="image" src="https://github.com/user-attachments/assets/6b700f90-b88d-48db-a496-127d8eed7b8d" />

This is where you'll select the checkpoint or model to use for image generation. Clicking on the dropdown menu will show your installed models:

<img width="409" alt="image" src="https://github.com/user-attachments/assets/a19285cf-798c-4786-b7da-67522e6899e8" />

Models with metadata will be shown with extra information and preview images in the list.

Additional model options, such as VAE selection, CLIP skip, and LoRAs can be found in the ⚙️ menu:
<img width="547" alt="image" src="https://github.com/user-attachments/assets/2ebb2d03-6d7e-47c5-8295-60b88f8faed5" />

### Loading Flux or other UNet-only models in Inference
In some cases you may need to load a UNet-only model (a model with no text encoder or vae baked in), such as Flux.1-dev.

- Enable the Model Loader option from the ⚙️ menu

<img width="250" alt="image" src="https://github.com/user-attachments/assets/29de3239-90f2-4983-bed1-a005dd9055f8" />

- Select the appropriate model loader for your filetype:
  - GGUF: .gguf
  - nf4 : cool_model_nf4.safetensors
  - UNet : all other .safetensors

Depending on your selection, several more dropdowns may appear. These are necessary for selecting the text encoder(s) and VAE that the UNet-only model will use. An example for Flux.1-Dev using the Q4_0 GGUF:

<img width="350" alt="image" src="https://github.com/user-attachments/assets/f3a09e17-e9ab-4d43-b07f-0fca3f8c14c4" />

### Sampler Settings
<img width="1913" alt="image" src="https://github.com/user-attachments/assets/65fd9244-b984-48b5-82b5-b998e29df7bf" />


Here is where you can choose the sampler, scheduler, CFG scale, width/height, etc. 

Click the ➕ button at the bottom to enable Addons like ControlNet, FreeU, or CFG Rescale.


<img width="372" alt="image" src="https://github.com/user-attachments/assets/889081e8-6510-4f66-b404-47b0f42505ca" />

### Additional Sampling Steps

To enable additional sampling steps, such as HiRes Fix or FaceDetailer, you can add them from the ➕ button next to "Steps":

<img width="361" alt="image" src="https://github.com/user-attachments/assets/08b9f2ec-ff6a-48ae-a7b1-91a0c4cbb669" />


HiresFix and Upscaler come added by default, but disabled. To enable an additional sampling step, ensure the toggle switch is set to enabled if you want to use them.

<img width="340" alt="image" src="https://github.com/user-attachments/assets/55a63c8c-7ef1-42de-8a2a-b3a45567c22b" />


### Seed and Batch Size
<img width="1913" alt="image" src="https://github.com/user-attachments/assets/15fdc7a8-ddde-46b0-b05b-8d022881d43e" />

When the seed card is showing a D20 🎲, the seed will be randomized for every generation:

![image](https://github.com/user-attachments/assets/eec7eedc-4191-400b-9c15-9dbad8687822)

To choose your own seed, first lock the seed by clicking the 🎲 button, then the seed text box will become editable. You can also randomize a seed manually by clicking the 🔃 button

![image](https://github.com/user-attachments/assets/d4a5036a-748f-475b-b7ba-9a4b24532a93)


*Batch Size* refers to the number of images generated during a single generation.
*Batch Count* refers to the number of times a batch will be executed.


### Rearranging the layout
You can drag components around from their title bars to re-arrange or re-size the layout to your liking.

https://github.com/user-attachments/assets/43f86416-1ecb-46b9-a89b-d4c7b013d77b


