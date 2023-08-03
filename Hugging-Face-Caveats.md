# Memory leak

```py
def preprocess_logits_for_metrics(logits, labels):
    """
    Original Trainer may have a memory leak. 
    This is a workaround to avoid storing too many tensors that are not needed.
    """
    pred_ids = torch.argmax(logits[0], dim=-1)
    return pred_ids, labels


```

# T5 training 

```py
model = transformers.AutoModelForSeq2SeqLM.from_pretrained(model_ckpt, torch_dtype=torch_dtype)

training_args = transformers.TrainingArguments(
    output_dir=get_outdir(model_full_name),
    num_train_epochs=epochs,
    learning_rate=learning_rate,
    per_device_train_batch_size=train_batch_size,
    per_device_eval_batch_size=eval_batch_size,
    weight_decay=weight_decay,
    evaluation_strategy='steps',
    eval_steps=eval_step,
    disable_tqdm=False,
    logging_steps=logging_steps,
    push_to_hub=False, 
    report_to='tensorboard',
    log_level='error',
    optim='adamw_torch',
    save_steps=save_steps)

trainer = transformers.Trainer(
    model=model,
    args=training_args, 
    compute_metrics=compute_metrics,
    train_dataset=train_set,
    eval_dataset=eval_set,
    tokenizer=tokenizer,
    preprocess_logits_for_metrics=preprocess_logits_for_metrics)

```

# RoBERTa training

```py
model = transformers.AutoModelForSequenceClassification.from_pretrained(
    cfg.model_ckpt, num_labels=num_labels, torch_dtype=cfg.torch_dtype).to(cfg.device)

training_args = transformers.TrainingArguments(
    output_dir=get_outdir(model_full_name),
    num_train_epochs=epochs,
    learning_rate=learning_rate,
    per_device_train_batch_size=train_batch_size,
    per_device_eval_batch_size=eval_batch_size,
    weight_decay=weight_decay,
    evaluation_strategy='steps',
    eval_steps=eval_step,
    disable_tqdm=False,
    logging_steps=logging_steps,
    push_to_hub=False, 
    report_to='tensorboard',
    log_level='error',
    optim='adamw_torch',
    save_steps=save_steps)

trainer = transformers.Trainer(
    model=model,
    args=training_args, 
    compute_metrics=compute_metrics,
    train_dataset=train_set,
    eval_dataset=eval_set,
    tokenizer=tokenizer)
```

# Constrained decoding

```py
def build_prefix_allowed_tokens_fn(allowed_sequences):
    """Returns a function that provides next allowed tokens based on the prefix `seq`."""
    t = trie.MarisaTrie(allowed_sequences)
    
    def fn(unused_batch_id, seq):
        return t.get(seq)
    
    return fn


allowed_sequences = [[0] + tokenizer.encode(x) for x in class_text_map.values()]
batch_outs = model.generate(
    input_ids=batch_input_ids, 
    attention_mask=batch_attention_mask, 
    max_length=max_decoding_length,
    prefix_allowed_tokens_fn=build_prefix_allowed_tokens_fn(allowed_sequences),
)
```