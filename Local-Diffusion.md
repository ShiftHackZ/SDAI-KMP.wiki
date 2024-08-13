## Available models

All the models available is Local Diffusion are hosted in [ShiftHackZ/Local-Diffusion-Models-SDAI-ONNX](https://github.com/ShiftHackZ/Local-Diffusion-Models-SDAI-ONXX) repository.

## How to load custom model

1. Make sure you installed SDAI FOSS (either from [GitHub Releases APK](https://github.com/ShiftHackZ/Stable-Diffusion-Android/releases) or [F-Droid](https://f-droid.org/packages/com.shifthackz.aisdv1.app.foss). (build from Google Play does not allow custom model loading)

2. Navigate to your default `Download` directory in internal storage.

    1. Create `SDAI` directory (if it's not already there)

    2. Inside `SDAI` directory create `model` directory.

3. Inside `Download/SDAI/model` directory place the folders/files from downloaded model, there should be at least 4 directories: text_encoder, tokenizer, unet, vae_decoder (see screenshot for example).

![image](https://github.com/user-attachments/assets/24401698-5988-4d25-b3db-9a94e9035c00)
![image](https://github.com/user-attachments/assets/56a16bc7-0f8d-4e72-8f1c-5ce605ed3d3e)

4. In the SDAI FOSS select `Local Diffusion` generation provider.
5. On the configure page, set:
    1. Enable `Load custom model`;
    2. Click `Setup permission`, Select SDAI FOSS, Enable `Allow access to manage all files`.

![image](https://github.com/user-attachments/assets/00310673-5cba-4e61-9ec1-fc88776e3ae6)
![image](https://github.com/user-attachments/assets/236edef2-7e4e-4c0d-9d9f-2a9158d9630e)
![image](https://github.com/user-attachments/assets/0b141224-cd56-4081-a309-a470ca8052f2)

6. Return back to the SDAI FOSS app, scroll down, click `Setup`.

7. Try to generate something in txt2img mode, if model loaded you will see progress pop up, and after a while a generated image.

![image](https://github.com/user-attachments/assets/4b83d30a-c224-4835-82d9-25de84564a42)
![image](https://github.com/user-attachments/assets/3052b468-3410-4a1c-a301-4534f6a7d831)

_Please note that Local Diffusion is experimental beta feature, you may experience slow performance and/or some crashes depending on model and android device._
