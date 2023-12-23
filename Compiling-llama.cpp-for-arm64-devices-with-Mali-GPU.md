# Using llama.cpp with arm64 devices with Mali GPU

## Preview of code assistant model
![image](https://github.com/minfaatong/llama.cpp/assets/626341/a7370bad-c022-4c7a-aa40-3607ba6bfa37)


Tested on Orange Pi 5 Plus with 16GB configuration (with ARM Mali-G610 MP4 GPU), tested work perfectly.

## Installing required dependencies

```sh
sudo apt install build-essential g++ libncurses-dev bison felx libssl-dev libelf-dev cmake python-is-python3 git-lfs opencl-headers ocl-icd-opencl-dev
```

## Compiling CLBlast (required using OpenCL solution)

```sh
cd ~
git clone https://github.com/CNugteren/CLBlast.git
cd CLBlast
mkdir build && cd build
cmake .. -DOPENCL_INCLUDE_DIRS="/usr/include/CL" -DOPENCL_LIBRARIES="/usr/lib/aarch64-linux-gnu/libOpenCL.so
make
```

## Compiling Llama.cpp project

```sh
cd ~
git clone https://github.com/minfaatong/llama.cpp.git
cd llama.cpp
mkdir build && cd build
cmake .. -DLLAMA_CLBLAST=ON -DCLBlast_DIR=/usr/local/lib/cmake/CLBlast
cmake --build . --config Release
```

## Download models

```sh
cd ~/llama.cpp/models
cd models
wget https://huggingface.co/TheBloke/Llama-2-7b-Chat-GGUF/resolve/main/llama-2-7b-chat.Q2_K.gguf
wget https://huggingface.co/TheBloke/CodeLlama-7B-Instruct-GGUF/resolve/main/codellama-7b-instruct.Q4_K_S.gguf
wget https://huggingface.co/TheBloke/Llama-2-7b-Chat-GGUF/resolve/main/llama-2-7b-chat.Q4_K_S.gguf
wget https://huggingface.co/TheBloke/CodeNinja-1.0-OpenChat-7B-GGUF/resolve/main/codeninja-1.0-openchat-7b.Q4_K_S.gguf
```

## Testing with some model(s)

```sh
cd ~/llama.cpp/
build/bin/main -m models/<MODEL-NAME.gguf> -p "Building a website can be done in 10 simple steps:\nStep 1:" -n 400 -e
```

## Interactive chat

```sh
cd ~/llama.cpp/
build/bin/main -m models/llama-2-7b-chat.Q2_K.gguf --color \
--ctx_size 2048 \
-n -1 \
-ins -b 256 \
--top_k 10000 \
--temp 0.2 \
--repeat_penalty 1.1
```