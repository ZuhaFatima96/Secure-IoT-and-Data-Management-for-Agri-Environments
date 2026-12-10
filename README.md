# Secure IoT and Data Management for Agri-Environments

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-USERNAME/YOUR-REPO/blob/main/Secure_IoT_Agri_Environments_Workshop_Lab_v1.ipynb)

A guided Python lab on protecting smart-farm sensor data. You simulate a small farm's sensor stream, attack it with spoofing, tampering and replay, catch the attacks with layered checks, and then look at compact storage and safer data sharing.

Everything runs in one notebook on synthetic data. No hardware, downloads or API keys needed.

Built for the SAgrIoT workshop series, NUST Chip Design Centre (NCDC) and RPTU.

## What you'll learn

- How spoofing, tampering and replay show up in a sensor data stream
- How to verify messages with HMAC-SHA256, and why HMAC does not encrypt anything
- Why identity, range, integrity and freshness checks work best together
- How CSV, gzip and compact binary storage compare in size
- How rounding and pseudonyms cut down what you give away when sharing farm data

## Quick start

**Google Colab (recommended):** click the badge above, then **Runtime → Run all**.

**Local Jupyter:**

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO
pip install numpy pandas matplotlib notebook
jupyter notebook Secure_IoT_Agri_Environments_Workshop_Lab_v1.ipynb
```

Step-by-step help, expected outputs and answers are in the [manual](MANUAL.md).

## Lab outline

| Section | Topic | Time |
|---|---|---|
| 1 | Create the farm dataset | 5 min |
| 2–3 | Message format and HMAC | 5 min |
| 4 | Simulate three attacks | 5 min |
| 5 | Layered detection | 8 min |
| 6 | Storage: CSV vs compact binary | 5 min |
| 7 | Privacy and data governance | 5 min |
| 8 | Real deployment controls | 2 min |
| 10–11 | Challenges and knowledge check | optional |

## Expected results

With the fixed random seed (42):

- 6,048 legitimate readings and 94 attack records (40 spoofing, 30 replay, 24 tampering)
- Every attack caught with no false alarms (TP 94, FN 0, FP 0, TN 6,048)
- Compact binary + gzip comes to about 12% of the plain CSV size

## Files

| File | Contents |
|---|---|
| `Secure_IoT_Agri_Environments_Workshop_Lab_v1.ipynb` | The lab notebook |
| `MANUAL.md` | Guide for students and instructors: setup, walkthrough, answer key, troubleshooting |

## Scope

This is a teaching simulation. It shows data-level security ideas only and does not test a real LoRaWAN, NB-IoT, MQTT, TLS or cloud setup. The keys in the notebook are for the demo only. Never hardcode real secrets like this.

*Version 1.0, December 2026*
