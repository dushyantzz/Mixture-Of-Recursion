# Transformer vs Mixture-of-Recursions (MoR) Visualization
A beginner-friendly comparison showing how the revolutionary "Mixture-of-Recursions" paper improves upon the classic "Attention is All You Need" Transformer architecture.

## 🎯 What This Project Does
This interactive visualization demonstrates the key difference between:

Transformers (2017): Fixed computation - every token gets the same processing power

Mixture-of-Recursions (2025): Adaptive computation - each token gets only what it needs

## 🚀 Key Features
Interactive heatmaps showing computation per token

Real efficiency metrics comparing both approaches

Customizable input - test with your own sentences

Beginner-friendly explanations with clear comments

Visual proof-of-work perfect for LinkedIn/portfolio

## 📊 What You'll See
Simple words like "is" → 1-2 processing steps

Complex words like "revolutionary" → 4-6 processing steps

Result: Up to 50% reduction in total computation while maintaining accuracy

# Run the main simulation
example_sentence = "AI is revolutionary because it adapts to every scenario."
tokens, transformer_steps, mor_steps = simulate_token_computation(example_sentence)
create_computation_heatmap(tokens, transformer_steps, mor_steps)
💡 Why This Matters
2x faster inference

50% less memory usage

Democratizes AI - makes powerful models accessible to everyone

Environmentally friendly - reduced computational requirements

## 📈 Perfect For
AI researchers and enthusiasts

Students learning about modern NLP architectures

Anyone wanting to understand the next evolution in AI efficiency

LinkedIn proof-of-work demonstrations

## 🔗 Based On
"Attention Is All You Need" (Vaswani et al., 2017)

"Mixture-of-Recursions" (Google DeepMind, 2025)

Transformers made AI possible for tech giants. MoR makes AI possible for EVERYONE.



