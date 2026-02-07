# 🎓 LLM Inference Controls Playground

An interactive educational tool for learning how prompt engineering and inference tuning work in large language models, with hands-on experiments using Google's Gemini API.

Learn how prompt engineering and inference tuning work — and how they differ from real fine-tuning.

## 📋 Overview

This playground demonstrates the difference between **prompt engineering**, **inference tuning**, and **real fine-tuning** through an interactive web interface. It allows users to experiment with different model parameters and system instructions to understand how they affect AI responses.

### Key Features

- 🔐 **Secure API Integration** - Validate and use your Google Gemini API key
- 🧠 **Multiple Model Selection** - Choose from available Gemini models with intelligent fallback
- 🎭 **Preset Configurations** - Pre-configured personas:
  - Innovative Thinker (Creative)
  - Factual & Precise (Conservative)
  - Funny Kid (Playful)
  - Informed Product Manager (Strategic)
  - No-Nonsense Fact Teller (Direct)
  - Custom (Full control)
- 🎛️ **Inference Parameter Controls**:
  - Temperature (Creativity dial: 0.0-1.5)
  - Top-P/Nucleus Sampling (0.0-1.0)
  - Top-K (1-100)
  - Max Output Tokens (50-2048)
- 📊 **Real-time Experimentation** - See instant results and compare different approaches
- 📘 **Built-in Educational Content** - Learn why fine-tuning differs from prompt engineering
- 📱 **Responsive Design** - Works on desktop, tablet, and mobile devices

## 🚀 Getting Started

### Prerequisites

- A Google AI Studio account (free)
- An API key from [Google AI Studio](https://aistudio.google.com/app/apikey)
- A modern web browser (Chrome, Firefox, Safari, Edge)

### Step-by-Step Setup

1. **Get Your API Key**
   - Visit [Google AI Studio](https://aistudio.google.com/app/apikey)
   - Click "Get API Key"
   - Create a new API key (free tier available)
   - Copy your API key

2. **Open the Playground**
   - Download or open `Project2_llm_inference_playground.html`
   - Open it in your web browser (no server required!)

3. **Validate Your API Key**
   - Paste your API key into the "Google Gemini API Key" field
   - Click "Validate API Key"
   - Wait for confirmation that your key is valid
   - Available models will load automatically

4. **Start Experimenting**
   - Select a preset or configure custom parameters
   - Enter a system prompt (instructions for the AI's behavior)
   - Enter a user prompt (your actual question)
   - Click "Run Prompt" and see the results

## 📖 Understanding the Concepts

### 🌡️ Temperature

Controls how creative the model's responses are:

- **0.0-0.3** (Predictable): Always picks the safest, most likely response
- **0.5-0.8** (Balanced): Mix of consistency and variety
- **1.0-1.5** (Creative): Experimental and exploratory responses

**Example**: "Explain gravity"
- Low temp: Scientific, standard definition
- High temp: Creative metaphors, unexpected angles

### 🎯 Top-P (Nucleus Sampling)

Limits responses to words covering a cumulative probability threshold.

- **0.5**: Only consider words covering top 50% of probability
- **0.9**: Consider words until 90% probability is covered
- **1.0**: Consider all possible words (most diverse)

**Analogy**: Ordering pizza with friends
- Low P: Only popular toppings
- High P: Include niche preferences too

### 🎲 Top-K

Limits choices to the K most likely next words.

- **5**: Only choose from top 5 most likely words
- **40**: Choose from top 40 possibilities
- **100**: Choose from top 100 possibilities

**Effect**: Lower K = more predictable, Higher K = more varied

### 📝 Max Output Tokens

Controls maximum response length (1 token ≈ 4 characters)

- **50-200**: Short, concise answers
- **500-1000**: Moderate, detailed answers
- **1500+**: Comprehensive, in-depth responses

## 🤔 Fine-Tuning Explained

### The Three Techniques

#### 1. Prompt Engineering (Instructions)
- **What**: Write clear instructions for the AI
- **Example**: "Act as a pirate explaining quantum physics"
- **Cost**: Free
- **Time**: Instant
- **Best for**: One-off tasks, quick experiments

#### 2. Inference Tuning (Parameters)
- **What**: Adjust temperature, top-p, top-k to change behavior
- **Example**: Set temperature to 0.2 for factual answers
- **Cost**: Free
- **Time**: Instant
- **Best for**: Controlling creativity and consistency

#### 3. Real Fine-Tuning (Retraining)
- **What**: Retrain the model with your own dataset
- **Example**: Train on 5,000 medical conversations
- **Cost**: Hundreds to thousands of dollars
- **Time**: Hours to days
- **Best for**: Domain expertise, permanent behavior changes

### Why This Playground ≠ Real Fine-Tuning

This playground shows you how to **guide** an AI that already knows how to respond. Real fine-tuning is **retraining** the model's internal weights with your specific data.

**Analogy**: 
- This playground = Giving instructions to an experienced worker
- Fine-tuning = Training someone from scratch in a specific field

## 🔒 Security & Privacy

### API Key Safety

- ✅ Your API key is **never stored** on disk
- ✅ It only exists in your browser's memory
- ✅ It's only sent to Google's official API endpoints
- ✅ It disappears when you close the page
- ⚠️ **Warning**: Never share your API key or commit it to GitHub

### How Your Data is Handled

- Your prompts are sent to Google's API for processing
- Google processes your requests according to their privacy policy
- This playground doesn't log or store your inputs or outputs

## 💡 Experiment Ideas

### 1. Compare Response Styles
```
Same prompt, different presets:
- Run with "Factual & Precise"
- Run with "Innovative Thinker"
Notice the difference in creativity and detail
```

### 2. Temperature Impact
```
Prompt: "Tell me a story about a robot"
- Set temperature to 0.2 (predictable)
- Set temperature to 1.5 (wild creativity)
Compare the outputs
```

### 3. Brevity vs Detail
```
Prompt: "Explain machine learning"
- Max tokens: 100 (concise)
- Max tokens: 500 (detailed)
See how output length affects comprehensiveness
```

### 4. Guidance Effect
```
Prompt: "What's your favorite color?"
- With system prompt: "You are a painter. Answer as an artist would."
- Without system prompt: Just answer naturally
Notice how instructions shape the response
```

## 📊 Model Selection & Fallbacks

The playground intelligently handles model selection:

1. **Flash Models** (Recommended)
   - Faster response times
   - Lower latency
   - Usually the best choice for interactive use

2. **Other Models**
   - More powerful but slower
   - Better for complex reasoning tasks

3. **Automatic Fallback**
   - If your selected model fails, the system tries alternatives
   - Ensures you can always get responses (if you have API quota)

## ⚠️ Common Issues

### "API Key Invalid"
- Double-check your key from Google AI Studio
- Make sure you have the full key (starts with `AIza...`)
- Ensure you're using the free tier or have billing enabled

### "No Models Available"
- This means your API key can't access the models API
- Check your quota and billing settings
- Try creating a new API key

### "Content Blocked by Safety Filter"
- Google's safety systems blocked your prompt
- Try rephrasing your question
- This is a protective feature to prevent misuse

### "Rate Limited"
- You've sent too many requests too quickly
- Wait a few seconds before trying again
- Free tier has lower rate limits than paid tiers

## 🎯 Educational Value

### For Students
- Understand how modern AI systems work
- See the difference between parameter tuning and training
- Experiment safely with API integration

### For Developers
- Learn about the Gemini API
- Understand inference parameters
- See error handling best practices
- Learn JavaScript async/await patterns

### For Product Teams
- Prototype different AI behaviors
- Understand trade-offs between different configurations
- Experiment with user-facing AI features

## 🛠️ Technical Details

### Built With
- **HTML5** - Structure and semantic markup
- **CSS3** - Modern styling with flexbox and gradients
- **Vanilla JavaScript** - No frameworks, pure ES6+
- **Google Generative AI API** - Gemini model access

### Browser Compatibility
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

### File Size
- Single HTML file (~60KB)
- No external dependencies
- No build process required

## 📝 Code Structure

```
HTML File Components:
├── Head
│   └── CSS Styles (all styling in one style tag)
├── Body
│   ├── API Key Setup Section
│   ├── Model Selection Section
│   ├── Response Style Presets
│   ├── Inference Controls
│   ├── Prompt Input Section
│   ├── Output Display
│   ├── Educational Content
│   └── JavaScript (all logic at bottom)
```

### Key JavaScript Functions

- `validateApiKey()` - Validates API key and loads models
- `applyPreset()` - Applies preset configurations
- `runPrompt()` - Executes API request with current settings
- `generateContent()` - Makes the actual API call
- `setupEventListeners()` - Connects UI interactions

## 🎓 Learning Outcomes

After using this playground, you'll understand:

1. ✅ How prompt engineering works
2. ✅ What inference parameters do
3. ✅ Why fine-tuning is different
4. ✅ How to work with LLM APIs
5. ✅ Trade-offs between different approaches
6. ✅ Security considerations for API keys

## 📚 Further Learning

- [Google Gemini API Documentation](https://ai.google.dev/docs)
- [Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [Fine-tuning Best Practices](https://ai.google.dev/documentation/tuning/overview)
- [Understanding Transformers](https://huggingface.co/course/chapter1/1)

## 🤝 Contributing

This is an educational project. Feel free to:
- Modify the presets to add new personalities
- Add additional explanations in the educational section
- Customize styling to match your needs
- Share improvements with others learning about LLMs

## ⚖️ License

This project is provided as-is for educational purposes.

## 💡 Tips for Best Results

1. **Start with presets** - They're optimized for different use cases
2. **Make small changes** - Adjust one parameter at a time to see its effect
3. **Use clear prompts** - The clearer your instruction, the better the result
4. **Check your quota** - Free tier has limits, monitor your usage
5. **Experiment repeatedly** - Try the same prompt with different settings to see variation

## 🎉 Have Fun!

This playground is designed for learning and experimentation. Don't be afraid to try different combinations and see what works best for your use cases. Happy exploring!

---

**Last Updated**: February 2026
**Version**: 1.0
**Status**: Production Ready ✓
