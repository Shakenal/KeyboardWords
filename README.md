# English Keyboard Dictionary (`en_US`)

This repository contains a compiled American English (`en_US`) wordlist and word frequency dataset optimized for modern keyboard input and spell-checking.

## File Overview

* `keyboard_dict_clean_release.txt`: The final cleaned, deduplicated, and frequency-sorted American English wordlist with casing preserved (formatted as `<word> <frequency>`).
* `LICENSE`: Full text of the Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0).
* `SCOWL-Copyright`: Original copyright and license notices for the SCOWL / English Speller Database.

## License

The derived dictionary data in this repository is licensed under the **Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)**.

Under this license, you are free to:
* **Share** — copy and redistribute the material in any medium or format for any purpose, even commercially.
* **Adapt** — remix, transform, and build upon the material for any purpose, even commercially.

Under the following terms:
* **Attribution** — You must give appropriate credit, provide a link to the license, and indicate if changes were made.
* **ShareAlike** — If you remix, transform, or build upon the material, you must distribute your contributions under the same license as the original.

For the full legal text, see the [`LICENSE`](./LICENSE) file or visit [https://creativecommons.org](https://creativecommons.org).

## Acknowledgments & Attribution

This derived wordlist was constructed by intersecting, filtering, and supplementing the following upstream open-source datasets:

1. **SCOWL / English Speller Database (ESDB)**
   * **Author:** Kevin Atkinson and contributors
   * **Source Repository:** [https://github.com/en-wl/wordlist](https://github.com/en-wl/wordlist) (generated output via [https://github.com/en-wl/wordlist-diff](https://github.com/en-wl/wordlist-diff))
   * **Role:** Used for standardized American English (`en_US`) spelling verification and proper-noun capitalization.
   * **License:** Permissive BSD/MIT-like license (see the [`SCOWL-Copyright`](./SCOWL-Copyright) file for complete notices).

2. **FrequencyWords**
   * **Author:** Hermit Dave
   * **Source Repository:** [https://github.com/hermitdave/FrequencyWords](https://github.com/hermitdave/FrequencyWords)
   * **Role:** Used for modern English word frequency ranking (derived from the OpenSubtitles corpus).
   * **License:** Frequency data licensed under **CC BY-SA 4.0**; extraction scripts licensed under the **MIT License**.

## Summary of Modifications

To optimize this dataset for modern keyboard input and spell-checking, the following processing steps were applied to the upstream sources:
1. Intersected SCOWL `en_US` standard spellings with the top 50,000 high-frequency words from FrequencyWords.
2. Restored standard capitalization for proper nouns (e.g., `London`, `Google`, `Monday`).
3. Supplemented with common English contractions (e.g., `don't`, `I'm`) and modern technology/brand vocabulary (e.g., `iPhone`, `WiFi`, `ChatGPT`).
4. Filtered out profanity, slurs, and explicit terms for general-audience compatibility.
