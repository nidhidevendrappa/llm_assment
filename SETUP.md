# Environment Setup Guide

## 📋 Quick Setup Steps

### 1. Install Required Packages
```bash
pip install python-dotenv openai transformers torch pandas
```

### 2. Set Up Your OpenAI API Key

1. **Get your API key**: Go to [OpenAI API Keys](https://platform.openai.com/api-keys)
2. **Create a new key** or copy an existing one
3. **Edit the `.env` file** in the project root:
   ```
   OPENAI_API_KEY=sk-your-actual-api-key-here
   ```
   Replace `your-openai-api-key-here` with your real API key

### 3. Verify Setup
Run any notebook - it should show:
```
✅ Using OpenAI with API key from .env
```

## 🔒 Security Notes

- ✅ `.env` file is in `.gitignore` (won't be committed to git)
- ✅ API key is loaded securely from environment variables
- ✅ Fallback to GPT-2 if API key is missing/invalid

## 🚀 Ready to Run!

All notebooks now automatically:
1. Load your API key from `.env`
2. Use OpenAI if key is valid
3. Fall back to local GPT-2 if needed
4. Save results as markdown files

Just run any notebook in the `notebooks/` folder!