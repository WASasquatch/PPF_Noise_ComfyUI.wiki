This is the workflow I built to more fully compare two types of noise. PPF looks sharpest and has enough detail in the current settings. This is the setting for generating noise with CPU.
![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/d992e56e-74fe-4fd5-abd3-d0945e28f158)
 When generating noise with CUDA, the results are different, especially the bright cyan in the upper right corner, which directly affects the color of the light in the generated image
![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/f43d88c9-2bfe-4432-b8c4-c6037b1cb7ba)

This may be the setting with the highest sharpness in CUDA mode, without overly bright cyan
![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/53f04737-a7de-4883-815d-cca04ed4ab28)
I would choose CUDA mode for this cat. It's fluffy, cute, proportionate, and uniquely charming, despite being oddly ugly. The 768 resolution is just the interface scaled up to fill the 1440 screen. That way, I can still count those fur 
![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/63cfcf7e-462c-4310-9763-425eaed19f64)


The six images are generated using different methods:  PPF with cfgrescale (this feature is not enabled in the example), PPF with default noise, default noise only, PPF only without cfgrescale, plasma k sampler, and plasma sampler with 20% default noise
![plasma add_00070](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/7738330d-6a54-4dc9-b065-1b41850c0ae4)
![plasma ks unadd_00099](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/e1b838d2-466a-4973-8c02-4bbfff4bab37)
![ppf un add unfreeg_00074](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/424ed48e-0dc3-4e77-b717-3a1d6c9c30fe)
![ppf  add_00130](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/76c3f600-bc2a-4248-aae5-24a7dd01b7ed)
![ppf un add_00147](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/69084185-6062-4e2e-aa24-f64abd2ae0b7)
![org latent_00024](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/9aad642d-184e-4ddb-ad8f-ecf32f2ef376)
![plasma ks unadd_00098](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/eec6eea8-8b1f-46bd-b5fa-204f54a900ca)
![ppf  add_00129](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/cc3f1b0f-3e8b-4a55-9d93-b7af97656f76)
![ppf un add_00146](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/ac39747e-c4b0-46a5-9a3e-98c9b6aecb61)
![plasma add_00069](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/7ad05022-ccfd-42fe-80ad-708038411749)
![ppf un add unfreeg_00073](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/5cb30b5d-6919-4616-9ac3-20550d2dfdd7)
![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/7c81fa66-761c-43b7-a0d2-bc59f09a5d9c)
![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/2a1f5b99-0f14-4577-9830-7473b04cd079)
![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/b95aeee7-7b89-49f8-8ef5-9c50a9ffc5f3)
![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/2951bbe0-2709-40ae-a94b-ba4960f3fde4)
![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/7b72213b-1eb2-4c0f-8981-6b0d747ed052)
![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/c30dc7d1-fe55-4973-a920-3dfaacb77f83)

This is for testing purposes, so it focuses more on comparison. In my ideal workflow, I would use ttnloder (for more diverse clip weight control), connected to ttnk sampler and plasmaK sampler (the results from these two samplers are different), with a high CFG value like 12, connected to cfgrescal. Once I find the setting with the highest sharpness for the PPF node, I would no longer make adjustments and control the generated images by controlling the weights of the prompts
![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/d6ede6f9-6794-4fe6-b0c9-e8215149ee33)
Like this, we can directly modify the weights of the prompts or these parameters: ppf scale 2-2048, cfg 8-20 or even higher, cfgrescal 0-1, and steps 20-50 perhaps. I usually iterate only 20 times

![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/ee64f5ff-56da-4a4d-8553-2cae6f15de90)
This is a 768*768 2.1gen model picture. I scaled the Comfy interface to fill my 2560*1440 display
![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/faa6257f-f25a-4ffc-8417-dd5bf0b046c1)
![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/dc323b51-42d5-42b3-bc72-7c951d648c6f)
Sometimes, something like this happens, where the character only appears in the corners of the image
![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/8cb4d081-53e6-4339-b3ae-3dcf7ef162be)
When this happens, switching to any model will generate distorted images
![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/d2d66bdf-094f-43ef-894b-b8f5786f4723)
some sampler will fix this,like eulera-karra
![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/75225aaf-0025-46b6-8e6a-a488d0da9382)

![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/c719d6ce-acfe-417c-98bc-0d4e1df672db)

or you can add org noise
![image](https://github.com/WASasquatch/PPF_Noise_ComfyUI/assets/3257317/7108f8a6-856c-49b4-af28-95919408a546)
It seems that this is due to an error in accurately aligning the latent space of the VAE

