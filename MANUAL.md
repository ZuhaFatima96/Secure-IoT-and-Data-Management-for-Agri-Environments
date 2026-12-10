# Lab Manual: Secure IoT and Data Management for Agri-Environments

This manual is for anyone using the lab from GitHub: students working through it on their own, and instructors running it as a workshop. It covers how to get the notebook running, what each section does, what output to expect, and how to change the lab for your own use.

**Contents**

1. [Before you start](#1-before-you-start)
2. [Get the notebook running](#2-get-the-notebook-running)
3. [The scenario](#3-the-scenario)
4. [Section-by-section walkthrough](#4-section-by-section-walkthrough)
5. [Challenges and knowledge check](#5-challenges-and-knowledge-check)
6. [Running it as a workshop](#6-running-it-as-a-workshop)
7. [Answer key](#7-answer-key)
8. [Changing the lab](#8-changing-the-lab)
9. [Troubleshooting](#9-troubleshooting)
10. [Scope and limitations](#10-scope-and-limitations)

---

## 1. Before you start

You need one of these:

- **Google Colab:** a web browser and a Google account. Nothing to install.
- **Your own computer:** Python 3 with `numpy`, `pandas`, `matplotlib` and Jupyter.

You don't need sensors, network hardware, a dataset download or an API key. The notebook makes its own data.

Basic Python is enough. If you can run cells and read a pandas table, you're set.

## 2. Get the notebook running

### Option A: Google Colab

1. Click the **Open in Colab** badge in the README.
   Or go to [colab.research.google.com](https://colab.research.google.com), choose **File → Open notebook → GitHub**, and paste this repository's URL.
2. If Colab warns that the notebook was not authored by Google, click **Run anyway**. The notebook only uses standard Python libraries and makes no network calls.
3. Choose **Runtime → Run all**.
4. Check that the first code cell prints `Environment ready.` and that no cell shows an error.

To keep your own edits, use **File → Save a copy in Drive**.

### Option B: Local Jupyter

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO
pip install numpy pandas matplotlib notebook
jupyter notebook Secure_IoT_Agri_Environments_Workshop_Lab_v1.ipynb
```

Then restart the kernel and run all cells (in the **Kernel** menu), and check for `Environment ready.`

### How to work through it

- Run the cells in order. Later sections reuse tables made earlier.
- Stop at each **Discuss** prompt and each **Challenge**, and guess the result before you run anything.
- If a cell acts strangely after you edit it, run everything again from the top.

## 3. The scenario

Three sensors on a small farm send soil moisture, air temperature, humidity and battery voltage every five minutes for a week. A monitoring platform receives the messages. You then play the attacker, slip fake messages into the stream, and test whether the platform's checks catch them.

| Setting | Value |
|---|---|
| Devices | `field_A`, `field_B`, `greenhouse_1` |
| Reporting interval | 5 minutes |
| Time span | 7 days, starting 2026-06-01 00:00 |
| Readings | 2,016 per device, 6,048 in total |
| Attack records | 94 (40 spoofing, 30 replay, 24 tampering) |
| Signed fields | `node_id`, `timestamp`, `seq`, `soil_moisture`, `air_temp`, `humidity`, `battery_v` |
| Random seed | 42, so everyone gets the same data |

The three attacks, and what each one breaks:

| Attack | What it breaks | Caught by |
|---|---|---|
| Spoofing | Authenticity: who sent it? | Device allow-list and per-device key |
| Tampering | Integrity: was it changed? | HMAC tag (and the range check) |
| Replay | Freshness: is it new? | Duplicate `(node_id, seq)` check |

## 4. Section-by-section walkthrough

Each part below says what the section does and what you should see. All numbers assume the fixed seed (42).

### Section 1: Create the dataset

The notebook builds a week of readings for the three devices. Temperature follows a daily wave (the greenhouse runs 4 °C warmer), humidity drops as temperature rises, soil moisture dries out through the day and jumps back at 06:00 (simulated irrigation), and battery voltage slowly falls from about 4.1 V to 3.7 V.

**Check:** `Total legitimate readings: 6048`, then a table starting with the 00:00 readings of all three devices. The plots show a repeating sawtooth for soil moisture and a daily wave for temperature.

Why fake data? Because we need to know exactly which records are attacks, so we can test the defences honestly.

### Section 2: Message format

Each message carries a device ID, a timestamp, a sequence number, three measurements and the battery voltage. The main point here: a device ID is only a **claim**. The receiver needs some way to check it.

### Section 3: HMAC

Each device signs every message with its own secret key using HMAC-SHA256. The receiver recomputes the tag using the key of the device the message claims to come from. If the tags don't match, the message was changed, or it was signed by someone without the right key.

HMAC shows who sent a message and that it wasn't changed. It does **not** encrypt anything. Anyone can still read the message.

**Check:** `Legitimate messages verified: [True, True, True, True, True]` and `All verified: True`.

> The keys are made inside the notebook only so the lab can run on its own. Real devices need proper key provisioning, protected storage (for example a secure element) and key rotation.

### Section 4: Simulate three attacks

| Attack | How it is built | Records |
|---|---|---|
| Spoofing | Unregistered device `field_X` sends 8 % soil moisture, signed with a guessed key | 40 |
| Tampering | `field_B` soil moisture changed to 99 % between 10:00 and 12:00 on 4 June, keeping the old tag | 24 |
| Replay | 30 genuine `field_A` messages sent again, unchanged | 30 |

**Check:** legitimate 6,048, spoofing 40, replay 30, tampering 24 (6,142 records in total).

In the plot, the red dots are attack records. The tampered values (99 %) stand out, but the spoofed values (8 %) and the replays sit inside the normal range and are hard to spot by eye. Keep in mind that the red colour comes from the `is_attack` label, which a real receiver would never have.

### Section 5: Layered detection

Four checks run on every record. A record is rejected if any of them flags it.

| Check | Question it asks |
|---|---|
| `unknown_device` | Is this device registered? |
| `out_of_range` | Are the values within sensible limits? |
| `bad_signature` | Does the HMAC tag match the content? |
| `replay` | Have we already seen this device and sequence number? |

**Check, flags per check:** unknown_device 40, out_of_range 24, bad_signature 64, replay 54. These add up to more than 94 because one record can trip several checks.

**Check, which check caught which attack:**

| Attack | unknown_device | out_of_range | bad_signature | replay |
|---|---|---|---|---|
| legitimate | 0 | 0 | 0 | 0 |
| replay | 0 | 0 | 0 | 30 |
| spoofing | 40 | 0 | 40 | 0 |
| tampering | 0 | 24 | 24 | 24 |

Replay is caught only by the replay check, and spoofing gets past the range check. That's the whole case for layering: each check catches something the others miss. Tampering also trips the replay check, but only because the altered copy reuses an existing `(node_id, seq)`. That is a side effect of how the attack was modelled.

**Check, evaluation:** TP 94, FN 0, FP 0, TN 6,048.

A perfect score here only means the checks work against attacks we wrote ourselves. It is not a real-world security guarantee.

> The replay check is plain duplicate detection. Real systems require a counter that always goes up (often with a small window for late messages), because a replayed message whose original never arrived is not a duplicate.

### Section 6: Storage formats

The 6,048 legitimate records are stored three ways: plain CSV, CSV with gzip, and a compact 21-byte binary record with gzip. The binary form keeps every field but rounds sensor values to a fixed precision.

| Format | Bytes | Share of CSV |
|---|---|---|
| CSV | 650,873 | 100 % |
| CSV + gzip | 251,978 | 38.7 % |
| Compact binary + gzip | 77,256 | 11.9 % |

Binary record layout (little-endian): node code 1 byte, Unix time 8 bytes, `seq` 4 bytes, then soil, temperature and humidity stored ×100 (2 bytes each) and battery stored ×1000 (2 bytes). The receiver has to know this layout, the scale factors and the node-code mapping, or it can't decode anything.

**Check:** the error check shows maximum rounding errors of about 0.005 for soil, temperature and humidity, and 0.0005 V for battery.

> Your gzip sizes may be a few hundred bytes off. See [Troubleshooting](#9-troubleshooting).

### Section 7: Privacy and governance

Before data goes to a partner, exact coordinates are rounded to one decimal place (roughly 10 km) and owner names are swapped for salted hash references.

**Check:**

| Device | Shared lat, lon | owner_ref |
|---|---|---|
| field_A | 33.7, 73.0 | `farm_452de5bd` |
| field_B | 33.7, 73.1 | `farm_9937800e` |
| greenhouse_1 | 33.6, 73.0 | `farm_16b1b225` |

Pseudonymisation is not anonymisation. Someone with extra information may still work out which farm is which.

The section ends with a governance checklist (ownership, consent, access, minimisation, retention, deletion, accountability). Settle these before any farm data is shared.

### Section 8: Real deployment controls

No code here. This section links the lab to what a real farm needs at the device, network and platform levels: device authentication, TLS, access control, secure boot and signed updates, network segmentation and data minimisation. It also separates three terms people often mix up: HMAC checks a message, TLS protects the connection, and AES encrypts data.

## 5. Challenges and knowledge check

**Section 10 challenges.** Guess the outcome before you run each one.

| Challenge | What to do |
|---|---|
| A. Range checks | In the Section 5 checks cell, change soil moisture `between(5, 60)` to `between(5, 100)`. Re-run that cell and the evaluation cell. Is tampering still caught? |
| B. Message integrity | Run the starter cell that changes `battery_v` after signing. Does HMAC notice? |
| C. Replay with a new timestamp | Run the starter cell that resends a message 5 minutes later. Which checks flag it? |
| D. Data sharing | In the Section 7 cell, round coordinates to two decimals instead of one. Is the shared table still safe? |
| E. Design question | The duplicate check misses a replay whose original never arrived. How could a receiver catch it? |

**Section 11 knowledge check.** Answer in your own words:

1. What is the difference between spoofing and tampering?
2. Why can a replayed message have a valid HMAC?
3. Does HMAC encrypt sensor data?
4. Why should each device have its own key?
5. Why is a sequence number useful?
6. What is the difference between pseudonymisation and anonymisation?
7. Name two security controls that are outside the scope of this Python simulation.

Answers are in the [answer key](#7-answer-key).

## 6. Running it as a workshop

The notebook goes with a 60–90 minute talk. The hands-on core takes about 35–45 minutes, depending on discussion.

- **60 minutes:** run Sections 1–5 live, then show Sections 6–8 briefly.
- **90 minutes:** run everything and add the challenges.

A few tips:

- Run the whole notebook once before the session to make sure it works in your setup.
- Ask students to guess each result before running it.
- Point out that the red attack dots and the TP/FN numbers depend on labels a real receiver never has.

## 7. Answer key

Answers are folded so students can try first. The Section 4 and Section 6 discussion answers are already written into the notebook, under each prompt.

<details>
<summary><b>Section 5 discussion</b></summary>

- **Why does the replayed message still have a valid HMAC?** It is an exact copy of a message the real device signed. Content and tag are unchanged, so verification passes. Only the freshness check catches it.
- **For irrigation, which is worse: a false positive or a false negative?** Both cost something. A false negative lets a fake reading drive decisions: the spoofed 8 % readings look like dry soil and could trigger watering that isn't needed. A false positive throws away a real reading, which could delay watering when it is needed. Too many false positives also teach operators to ignore alerts.

</details>

<details>
<summary><b>Challenges A–E</b></summary>

- **A.** With the range widened to 5–100, `out_of_range` drops to 0, but all 24 tampered records are still caught by the HMAC check, and the final score doesn't change. Limits have to match the real sensors, and with layering one loose setting doesn't open a hole by itself.
- **B.** Yes. Verification goes from `True` to `False`, because `battery_v` is part of the signed message. Any field left out of the signature could be changed without anyone noticing.
- **C.** The copy is flagged by the duplicate check **and** fails HMAC, because the timestamp is signed too. Without the key, the attacker can't make a valid tag for the new timestamp.
- **D.** With two decimals the shared coordinates are exactly the internal ones (33.68, 73.05 and so on), because they were only stored to two decimals in the first place. That's roughly 1 km precision, which gives away the registered location. Neighbours, buyers, local officials, or anyone who checks satellite maps or land records could identify the farm. Not safe to share.
- **E.** Keep the last accepted sequence number for each device and reject any message whose number isn't higher, with a small window for messages that arrive out of order. Because `seq` is signed, the attacker can't just bump it.

</details>

<details>
<summary><b>Section 11 knowledge check</b></summary>

1. Spoofing fakes **who** sent a message (an unauthorised device claims an identity). Tampering changes **what** a genuine message says after it was signed.
2. It is an exact copy of a message the real device signed. HMAC checks the content and the key, not whether the message is new.
3. No. HMAC gives authenticity and integrity, not confidentiality. TLS or proper encryption is needed to hide the data.
4. So that one stolen key only exposes one device, not the whole farm, and each message can be tied to one device.
5. It lets the receiver tell new messages apart from repeated or old ones, which is how replays get caught.
6. Pseudonymisation swaps names for codes, but the farm can still be identified with extra information. Anonymisation means it can't be identified at all.
7. Any two of: TLS, secure boot and signed firmware updates, key management (provisioning, rotation, revocation), network segmentation, device authentication at the gateway, platform access control.

</details>

## 8. Changing the lab

- **Different data:** change the seed in the first code cell (`np.random.default_rng(42)`). The expected numbers in this manual assume seed 42.
- **Stricter or looser limits:** edit `range_ok` in the Section 5 checks cell. Real limits depend on the sensors, crop, soil and climate.
- **Another device:** add it to the `nodes` dictionary in Section 1, and add an owner name to the `owner` list in Section 7 (that list has one entry per device, so the cell breaks without it). The device's key is created for you in Section 3.
- **Another attack:** copy one of the attack blocks in Section 4. Take some rows from `legitimate`, change them, set `is_attack = 1` and a new `attack_type`, and add the result to the `pd.concat([...])` list. Then re-run Section 5 to see which checks catch it.
- **Real datasets:** for work beyond this lab, IoT security datasets such as Edge-IIoTset and ToN_IoT are used in research. Check the current source, licence and file size first.

## 9. Troubleshooting

| Problem | Fix |
|---|---|
| gzip sizes are slightly different (for example 252,469 instead of 251,978) | Normal. Compressed size depends on the zlib library in your Python build. The CSV size (650,873 bytes) and every other number should match exactly. |
| `NameError`, for example `name 'legitimate' is not defined` | A cell was skipped. Run all cells from the top. |
| Odd results after editing a cell | Old values are still in memory. Restart and run all. |
| Numbers no longer match this manual after a challenge | Expected. Undo your edit, then restart and run all to get back to the reference results. |
| Colab says the notebook was not authored by Google | Click **Run anyway**. |
| `ModuleNotFoundError` when running locally | Run `pip install numpy pandas matplotlib notebook`. |

## 10. Scope and limitations

- All readings and attacks are synthetic. The lab shows the ideas; it does not test a real LoRaWAN or NB-IoT radio, MQTT broker, TLS connection, secure boot, firmware update, cloud access control or key-management service.
- The perfect detection score only applies to the attacks written for this lab.
- The replay check is simple duplicate detection, not a full increasing counter with a window.
- The keys and the pseudonym salt are hardcoded for the demo only. Never hardcode real secrets in code or notebooks.

---

**Take-home message:** trust the sender, verify the message, check freshness, protect the communication path, and manage farm data responsibly.
