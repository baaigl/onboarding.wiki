# Cache Configuration

By default, package managers like conda and LLM libraries like HuggingFace will save things in your home folder. Your home folder has a disk space limit of 10GB, so _you should change this setting_.

# Conda

When installing conda, I recommend having conda save your packages in a directory like `/projectnb/<project_name>/<your_username>/`. If you're worried about losing your configs, you can save text-file specifications of your environments in your home folder or in `/project/<project_name>/` somewhere.

# HuggingFace

By default, HuggingFace will download language models and save them into a cache folder in your home directory. You will want to change this by adding something like this to your `.bashrc`:
```
export HF_HOME=/projectnb/<project_name>/<your_username>/.cache/huggingface/
```