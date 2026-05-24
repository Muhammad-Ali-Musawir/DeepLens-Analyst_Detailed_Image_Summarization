# DeepLens Analyst: Vision-Language Extraction & Web App

## Overview
DeepLens Analyst is an advanced computer vision and natural language processing tool that leverages the **LLaVA 1.5** (Large Language-and-Vision Assistant) model. It is designed to extract dense text from images, documents, and screenshots, and generate highly accurate, context-aware summaries. 

Built with efficient inference in mind, the project utilizes 4-bit (NF4) quantization, allowing a robust 7-Billion parameter model to run efficiently on consumer-grade hardware like Google Colab's T4 GPUs.

## Project Architecture
The codebase is structured into two distinct engineering phases within a single interactive notebook. This separates the core R&D logic from the end-user deployment:

### 1. Separate Code for Logic (Backend R&D)
This section focuses entirely on model instantiation and direct inference. It provides a sandbox for testing model precision, prompt engineering, and hardware constraints without the overhead of a user interface.
* **Key Operations:** Library initialization, 4-bit quantization config, manual image preprocessing, and multi-step prompt generation.

### 2. Separate Code for WebApp (Frontend Deployment)
This section wraps the core inference logic into a professional, fully functional web application using **Gradio**.
* **Key Operations:** Drag-and-drop image ingestion, dynamic state clearing, and a clean, responsive UI for end-users to interact with the model seamlessly.

## Key Features
- **Deep Vision Analysis:** Accurately extracts raw text and interprets context from dense documents.
- **Contextual Summarization:** Instructs the AI to act as an expert analyst—extracting data first, then synthesizing a comprehensive summary.
- **Memory Efficient Inference:** Utilizes `bitsandbytes` to shrink the model size via quantization, preventing VRAM overflow while maintaining accuracy.
- **Interactive UI:** Features a complete frontend interface for easy demonstration and practical use.

## Technologies Used
- **Machine Learning Engine:** PyTorch, Hugging Face `transformers`, `accelerate`, `bitsandbytes`
- **Vision-Language Model:** `llava-hf/llava-1.5-7b-hf`
- **Frontend Framework:** Gradio
- **Image Processing:** Pillow (PIL)

## Quick Start (Google Colab / Jupyter)

1. **Install Dependencies:**
```bash
   pip install --upgrade transformers accelerate bitsandbytes gradio pillow
```

2. **Run Phase 1 (Logic):**
Execute the first section of the notebook to download the model weights (approx. 14GB) and test the inference engine directly via code.

3. **Run Phase 2 (WebApp):**
Execute the second section to launch the Gradio interface. A local and public URL will be generated. Click the public link to access the DeepLens Analyst dashboard from your browser.

## Contributing

Fork, star, or PR your enhancements! Ideas: Add TF-IDF, integrate classifiers, or visualize word clouds. Let's collaborate! 🌟

## License

MIT License — see LICENSE file for full details.
Free to use, modify, and distribute.

## About Me
I'm Muhammad Ali Musawir, a passionate Application Engineer specializing in Hardware & Software AI. Connect on LinkedIn for chats, collabs, or hires. Drop a ⭐ if this inspired you!
Built with ❤️ for Tech lovers everywhere.
