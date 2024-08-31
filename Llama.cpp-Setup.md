# Linux Setup
## Notes
+ There's now a docker container that gets published so these steps aren't really needed unless setting up on a base machine
+ You can see [computer setup](https://github.com/cole-titze/computer-setup/tree/main/rpi) for more information
## Machine Setup
+ Install git lfs (large file storage)
```
sudo apt update
sudo apt full-upgrade
sudo apt install git-lfs
sudo apt install python3-venv
git lfs install
```
+ Follow [CUDA setup for WSL](https://docs.nvidia.com/cuda/wsl-user-guide/index.html#getting-started-with-cuda-on-wsl-2) if needed
+ Add nvcc to path
```
export PATH="/usr/local/cuda/bin:$PATH"
export LD_LIBRARY_PATH="/usr/local/cuda/lib64:$LD_LIBRARY_PATH"
```
## Model Setup
+ Clone [llama.cpp](https://github.com/ggerganov/llama.cpp)
```
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
```
+ Choose build method
+ CPU
```
make
```
+ GPU (CUDA)
```
make GGML_CUDA=1
```
+ Clone the model (Ex. [Llama 3](https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct/tree/main/original))
```
cd models
git clone https://huggingface.co/meta-llama/Meta-Llama-3-8B
```
+ Setup the python venv
```
cd ../
python -m venv .env
source .env/bin/activate
python -m pip install -r requirements.txt
```
+ Convert the model to gguf
```
python convert_hf_to_gguf.py models/Meta-Llama-3-8B-Instruct
```
## Quantization (needed for computers with less than 16GB VRAM)
```
./llama-quantize ./models/Meta-Llama-3-8B-Instruct/ggml-model-f16.gguf ./models/Meta-Llama-3-8B-Instruct/ggml-model-Q4_K_M.gguf Q4_K_M
```
## Server
+ TODO: Find more info on standing up API's
## Run conversation
```
llama-cli -m your_model.gguf -p "You are a helpful assistant" -cnv
```

