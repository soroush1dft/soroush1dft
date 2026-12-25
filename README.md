# Hi, I'm Soroush 👋

### I build machine learning that reconstructs images from brain activity, forecasts mental health symptoms, and puts trading ideas through hard tests.

AI engineer in Marburg, Germany, working between neuroscience, mental health and markets. I cover the whole path: the maths, the model, the experiment, and the product people log in to.

[![Follow on GitHub](https://img.shields.io/badge/GitHub-Follow-181717)](https://github.com/soroush1dft) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2)](https://www.linkedin.com/in/soroush-daftarian) [![Email](https://img.shields.io/badge/Email-Write_to_me-444444)](mailto:soroush.dft@gmail.com) [![AFFECTcast](https://img.shields.io/badge/Live-affectcast.com-2E7D32)](https://affectcast.com)

> Most of my current work is in private repositories while the papers and experiments are still in progress. This page is the short version of all of it. **Follow** if you want to see what becomes public.

---

## What I'm working on

### 🧠 Reconstructing images from brain activity

What does each part of the brain contribute to what we see? I take 7T fMRI recordings of people looking at photos and try to rebuild those photos from **one brain region at a time**, across 180 regions of the cortex.

- Regression models map brain signals to the latent space of a pretrained generative model (VDVAE).
- Each reconstruction is scored for visual similarity, emotional content and memorability, so every region gets a profile of what it carries.
- The data is the Natural Scenes Dataset (8 people), and the method builds on [Brain-Diffuser](https://github.com/ozcelikfu/brain-diffuser).

`PyTorch` `fMRI` `generative models` `Slurm`

Paper in preparation. Earlier public code: [HCP_MMP1_Reconstruction](https://github.com/soroush1dft/HCP_MMP1_Reconstruction); a full rewrite is in progress.

### 📈 Forecasting mental health symptoms

With a research team, I work on **[AFFECTcast](https://affectcast.com)**, which forecasts how a person's depressive symptoms may develop from their questionnaire history. I help build the platform and connect the forecasting models to it, so that patients and clinicians can use them.

`PyTorch` `sequence models` `FastAPI` `React` `Docker`

### 🎲 Testing trading ideas honestly

Markets are a good place to learn how easily a backtest can fool you. In my own research I study fat tails, options and the *range* a price is likely to stay in, rather than its exact path. I include trading costs, set the pass rules in advance, and keep the newest data sealed for one final test.

Most ideas fail, including a signal that pointed the right way in every test month and still lost money after costs. Finding out why is the useful part.

`Python` `LightGBM` `options` `walk-forward testing`

---

## Also on my desk

| Project | The idea |
|---|---|
| **Shift Flow** | A reporting and feedback platform for research groups, used every week by my lab. Next.js, PostgreSQL, Docker, Discord bot. |
| **LLM agents for research** | Agents that must argue for a thesis, face a critic, and pass fixed risk rules that no model can override. |
| **AI and formal proofs** | An early experiment in letting agents write Lean 4 proofs, with the compiler as the judge. |

I'm happy to talk about the ideas behind any of these.

## Code you can open today

| Repository | What's inside |
|---|---|
| [Brain networks and image reconstruction](https://github.com/soroush1dft/DifferentNetworksHCPMMP1Glasser) | Earlier fMRI experiments with VDVAE, CLIP and Versatile Diffusion |
| [Number theory and cryptography](https://github.com/soroush1dft/Discrete-Mathematics-Number-Theory-and-Cryptography) | Notebooks on RSA, Miller–Rabin, the Chinese remainder theorem and differential cryptanalysis |
| [Breaking the Vigenère cipher](https://github.com/soroush1dft/IndexOfCoincidence) | Recovers the key length, the key and then the plaintext, using the index of coincidence |
| [Bachelor's thesis](https://github.com/soroush1dft/Bachelor_Degree_Thesis) | Notebooks from my computer engineering degree, including stock price forecasting with stacked LSTMs |

## Toolbox

| Area | Tools |
|---|---|
| **Machine learning** | PyTorch, scikit-learn, LightGBM, LangChain, LangGraph |
| **Data and maths** | Python, NumPy, pandas, SciPy, SQL, Lean 4 |
| **Products** | FastAPI, TypeScript, Next.js, React, PostgreSQL |
| **Infrastructure** | Docker, Linux, Slurm, GPU clusters |

## Background

- **Now:** machine learning engineer at Psycontrol Lab, AI engineer at AFFECTcast, and studying business mathematics (Wirtschaftsmathematik) at the University of Marburg
- **Before:** computer engineering at the University of Isfahan, then data analysis and equity research in finance
- **Languages:** Persian, English, German

---

**Follow along** if you like brains, probability, or models that have to survive contact with real data. If you work on something similar, [write to me](mailto:soroush.dft@gmail.com).
