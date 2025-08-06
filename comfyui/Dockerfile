FROM ghcr.io/chain710/comfyui-torch:py3.12-cu128
ARG CHECKOUT=master
WORKDIR /app
RUN git clone https://github.com/comfyanonymous/ComfyUI.git . &&  git checkout ${CHECKOUT} && pip install -r requirements.txt --no-cache-dir
ENTRYPOINT [ "python", "/app/main.py" ]
