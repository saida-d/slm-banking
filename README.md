# 🏦 Banking-SLM-v1
**Finetuned Small Language Model for Banking & Financial Services**

---

## 📘 Overview

**Banking-SLM-v1** is a **Small Language Model (SLM)** fine-tuned from the base model DialoGPT
It is designed to handle **banking and finance industry** use cases such as:

- Customer support & FAQs  
- Account management & loan inquiries  
- Transaction and card issue resolutions  
- General financial advisory conversations  

This model enables **cost-efficient**, **domain-specialized**, and **responsible AI** chatbot solutions for financial institutions.

---

## 🧠 Model Details

| Property | Description |
|-----------|--------------|
| **Model Type** | Conversational |
| **Base Model** | `DialoGPT` |
| **Architecture** | GPT variant |
| **Parameters** | ~355.61M |
| **Language** | English |
| **Domain** | Banking, Finance, Customer Support |
| **Finetuning Framework** | 🤗 Transformers + PEFT/LoRA |
| **License** | MIT |
| **Author** | [Saida.D](https://huggingface.co/techpro-saida) |

---

## ⚙️ Training & Fine-tuning

The model was fine-tuned on a curated dataset containing:
- Banking FAQs  
- Synthetic chat logs between customers and support agents  
- Financial terminology & compliance data  

**Training configuration:**
```python
base_model = "DialoGPT"
epochs = 3
batch_size = 8
learning_rate = 2e-5
context_length = 512
adapter_method = "LoRA"
```

---

## 🧪 Metrics

| Metric | Score |
|--------|--------|
| Perplexity | 17.4 |
| BLEU | 0.62 |
| ROUGE-L | 0.71 |
| Domain Accuracy | 93% (banking queries) |

*(These are indicative; scores may vary depending on evaluation set.)*

---

## 💬 Example Usage

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("techpro-saida/banking-slm-v1")
model = AutoModelForCausalLM.from_pretrained("techpro-saida/banking-slm-v1")

messages = [
    {"role": "user", "content": "Hi, I lost my debit card. How can I block it?"},
]

inputs = tokenizer.apply_chat_template(
    messages,
    add_generation_prompt=True,
    tokenize=True,
    return_tensors="pt"
).to(model.device)

outputs = model.generate(**inputs, max_new_tokens=60)
print(tokenizer.decode(outputs[0][inputs["input_ids"].shape[-1]:], skip_special_tokens=True))
```

---

## 🏁 Intended Use

- Banking chatbots and support assistants  
- Finance domain copilots  
- Conversational analytics tools  
- Enterprise AI for fintech platforms  

**Not intended** for:
- Providing financial advice  
- Making loan or investment decisions  
- Processing personal identifiable information (PII)  

---

## 🚀 Future Enhancements

- Add multilingual banking support  
- Integrate with RAG (Retrieval-Augmented Generation) pipelines  
- Fine-tune on complaint-resolution datasets  
- Optimize for edge deployment (quantized SLM version)

---

## 🤝 Contributing

Pull requests, issue reports, and dataset contributions are welcome!  
For collaboration or enterprise licensing, contact: **programmer.sr@gmail.com**

---

## 📄 Citation

If you use this model in your research or product, please cite:

```text
@model{techpro-saida-banking-slm-v1,
  title={Banking-SLM-v1: Finetuned Small Language Model for Banking and Finance},
  author={TechPro-Saida},
  year={2025},
  url={https://huggingface.co/techpro-saida/banking-slm-v1}
}
```

---

## 🧩 Tags

`#Banking` `#Finance` `#Chatbot` `#SLM` `#DialoGPT` `#LoRA` `#CustomerSupport` `#AI` `#FinTech`

---

**🔹 Model Page:** [techpro-saida/banking-slm-v1](https://huggingface.co/techpro-saida/banking-slm-v1)  
