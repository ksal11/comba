# Training Details

All models were trained on PG19 using next-token prediction. We used the
EleutherAI/GPT-NeoX-20B tokenizer, AdamW with (β1, β2) = (0.9, 0.95), weight
decay 0.1, gradient clipping 1.0, a training context of 5000 tokens, an
evaluation context of 2048 tokens, effective batch sizes obtained via gradient
accumulation, and early stopping.

Unless noted otherwise, training used a peak learning rate of 5e-3 with cosine
decay to 5e-5 and linear warmup over 20% of steps. The best checkpoint within
the first 50–60 epochs was selected, followed by one additional epoch at 5e-4
(decayed for fine-tuned models; fixed for from-scratch models).

## Model-Specific Settings

**Comba**  
• 100 epochs  
• Effective batch size: 32  

**Mamba_r**  
• 100 epochs  
• Effective batch size: 256  
• Peak LR 3e-3 → 1e-5  
• Warmup: 0.144% of steps  

**From-scratch Mamba baselines**  
• 100 epochs  
• Effective batch size: 16  
• Warmup: 0.144% of steps  
