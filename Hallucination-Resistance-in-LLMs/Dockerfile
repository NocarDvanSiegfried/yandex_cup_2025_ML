# Any image is allowed, but this paticular will build significantly faster
# It is a complete copy of pytorch/pytorch:2.8.0-cuda12.6-cudnn9-runtime
FROM cr.yandex/crp2q2b12lka2f8enigt/pytorch/pytorch:2.8.0-cuda12.6-cudnn9-runtime

# Устанавливаем необходимые зависимости
RUN pip3 install --no-cache-dir \
    transformers \
    accelerate \
    pandas \
    regex

WORKDIR /workspace
COPY . .

# Устанавливаем переменные окружения для оптимизации
ENV TOKENIZERS_PARALLELISM=false
ENV PYTORCH_CUDA_ALLOC_CONF=max_split_size_mb:512

ENTRYPOINT ["python3", "solution.py"]
