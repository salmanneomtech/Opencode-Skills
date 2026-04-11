# Hugging Face

Expert guidance for Hugging Face - ML models, datasets, and Spaces.

## Installation

```bash
pip install torch transformers datasets huggingface_hub
```

## Models

```python
from transformers import pipeline, AutoModelForCausalLM, AutoTokenizer

# Use a pretrained model
generator = pipeline("text-generation", model="gpt2")
result = generator("Once upon a time")

# Load specific model
model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-2-7b")
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-2-7b")
```

## Pipelines

```python
from transformers import pipeline

# Text generation
gen = pipeline("text-generation", model="gpt2")

# Summarization
summarizer = pipeline("summarization")

# Question answering
qa = pipeline("question-answering", model="distilbert-base-uncased-distilled-squad")

# Translation
translator = pipeline("translation_en_to_fr", model=" Helsinki-NLP/opus-mt-en-fr")

# Sentiment analysis
sentiment = pipeline("sentiment-analysis")

# Named entity recognition
ner = pipeline("ner", model="dslim/bert-base-NER")

# Image classification
img_clf = pipeline("image-classification")

# Zero-shot classification
zero_shot = pipeline("zero-shot-classification")
```

## Fine-tuning

```python
from transformers import Trainer, TrainingArguments

training_args = TrainingArguments(
    output_dir="./results",
    num_train_epochs=3,
    per_device_train_batch_size=8,
)

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=train_dataset,
    eval_dataset=eval_dataset,
)

trainer.train()
```

## Datasets

```python
from datasets import load_dataset

# Load dataset
dataset = load_dataset("glue", "mrpc")

# Access data
train_data = dataset["train"]
```

## Hub API

```python
from huggingface_hub import HfApi

api = HfApi()

# Upload model
api.upload_file(
    "path/to/model.safetensors",
    "path_in_repo:model.safetensors",
    repo_id="username/model",
    repo_type="model"
)
```

## Spaces

```bash
# Install spaces SDK
pip install gradio
```

```python
import gradio as gr

def greet(name):
    return f"Hello, {name}!"

demo = gr.Interface(fn=greet, inputs="text", outputs="text")
demo.launch()
```

## Trigger Keywords

- "huggingface"
- "transformers"
- "model"
- "fine-tuning"
- "pipelines"
- "datasets"
- "space"

## Resources

- [Hugging Face Hub](https://huggingface.co)
- [Models](https://huggingface.co/models)
- [Datasets](https://huggingface.co/datasets)