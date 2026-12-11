# Hi, I'm Dongyun Lim

Computer Engineering at Purdue University. I work on computer vision, generative models and AI products.

## Featured work

**LPCVC 2027 Track 3: tampered image dataset** (Purdue VIP)
A pipeline that turns real photos into realistic tampered images with pixel masks, bounding boxes and edit descriptions, for training detectors that localize and explain manipulations.
- Segmentation with the SAM3 agent and Gemini, inpainting with Qwen-Image-Edit, object removal with LaMa
- Found and patched a diffusers bug that forced outputs to about 1 MP, so every image matches its original size
- Cut, scale and paste method for resize edits, and a guarantee that no pixel outside the mask changes
- Tight bounding boxes fitted from the pixels that actually changed
- Batch GPU jobs on Purdue's Gilbreth cluster (A100, Slurm)

**Indiana 3rd Grade Lesson Builder** (ECE 57000, AI Principles)
A web app that turns one Indiana grade 3 standard into a full lesson: timed plan, Google Slides deck, tiered practice, exit ticket and handouts. Claude drafts, reviews and fixes the lesson, and code checks answer keys, grade-level limits and reading level before the teacher sees it. Built and reviewed with a real 3rd grade teacher.

## Tools

Python · PyTorch · Hugging Face diffusers · OpenCV · Claude API · JavaScript · Slurm · Linux · Git
