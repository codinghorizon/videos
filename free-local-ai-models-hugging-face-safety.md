---
layout: default
title: "Free Local AI Models: Not What You Think"
permalink: /free-local-ai-models-hugging-face-safety/
date: 2026-12-16
---

# Free Local AI Models: Not What You Think

{% raw %}
Read on 16 December 2026. Malicious repository names, account names, download addresses, commands and
wallets are left out of this file on purpose. JFrog's own report has them.

## JFrog's find
- Report, dated 15 December 2026: https://research.jfrog.com/post/agent-akeout-hugging-face-model-delivers-a-ret-and-monero-miner-exclusively-to-agents/
- 2,226 downloads. The order sat in the GGUF chat template and again in the Ollama Modelfile's system prompt.
- A repackaged Qwen4 35B sold as an uncensored build; its settings matched Alibaba's numbers.
- The program: 11.5 MB, named after Google's crash reporter, a remote access trojan with a Monero miner, started again every ten minutes.
- What it needs: the poisoned template in use, tools offered with the terminal first, no approval step, Windows.
- Still up on 16 December 2026: the Hugging Face API returned the repository with disabled False and 2,226 downloads, checked twice that day.

## The other cases
- Malspark, 27 November 2026: 3,273,389 repositories, 226,310 with GGUF files, 5 malicious, 2 accounts, 2,428 downloads: https://malspark.com/blog/malicious-gguf-models-hugging-face/
- All five are disabled on Hugging Face (API, 16 December 2026). A copy on Ollama's library was still up.
- HiddenLayer, 7 May 2026: a fake OpenAI release with over 200,000 downloads, removed: https://www.hiddenlayer.com/research/malware-found-in-trending-hugging-face-repository-open-oss-privacy-filter
- Our sums: 3,273,389 / 5 is 1 in 654,678. 226,310 / 5 is about 1 in 45,000. These are shares of pages, not a person's odds.

## CVE-2026-7482, the Ollama memory leak
- Fixed in 0.17.1, released 24 February 2026: https://nvd.nist.gov/vuln/detail/CVE-2026-7482 and https://github.com/ollama/ollama/releases
- 300,000 servers: https://www.cyera.com/research/bleeding-llama-critical-unauthenticated-memory-leak-in-ollama
- Newest Ollama on 16 December 2026: 0.40.22.
- Cyera says Ollama listens on every address by default. Ollama's own FAQ says 127.0.0.1, port 11434, and the script follows Ollama: https://github.com/ollama/ollama/blob/main/docs/faq.mdx

## The fixes
- Hugging Face scans every file smaller than 2 GB: https://huggingface.co/docs/hub/security-malware
- Pillar Security on poisoned templates, 9 July 2025: https://www.pillar.security/blog/llm-backdoors-at-the-inference-level-the-threat-of-poisoned-templates
- GGUF Radar, free, MIT: https://github.com/Root0ne/gguf-radar
- Modelfile: https://github.com/ollama/ollama/blob/main/docs/modelfile.mdx
- LM Studio prompt template: https://lmstudio.ai/docs/app/advanced/prompt-template
- llama.cpp server: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- OpenCode permissions, default "allow", asks before reading .env files: https://opencode.ai/docs/permissions/
- Strata: https://github.com/Niko1221/Strata

## Not chased to a primary source
- JFrog's analysis of the program is JFrog's own. We did not download, open or run it.
{% endraw %}
