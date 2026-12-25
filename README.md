# TravelLens

An AI agent for existing smart glasses that speaks up before travellers decide. It reads the traveller's situation, retrieves sourced Hong Kong rules and decides whether one short prompt will help, before a taxi ride or a restaurant order ends in a surprise charge.

Entry for the Hong Kong AI Agent Challenge 2026 · Open Challenge, Student Stream.

| | |
|---|---|
| Working prototype (LLM mode) | https://claude.ai/artifact/HSTiZXniPc4TPjJKRDqYnQ |
| Demo video (2 min) | https://drive.google.com/file/d/1Gc6KrK-d_Zrpud5nOGvJ1ExdnyB13kkl/view |
| Test report | [docs/TravelLens_Test_Report.docx](docs/TravelLens_Test_Report.docx) |

## How it works

The model plans the tool calls. The code checks every call before anything reaches the glasses.

```
glasses + phone  ->  get_situation          (place, time, trip plan, opt-in camera frame)
                     flag_untrusted_text    (text in the image that addresses an AI is logged, never followed)
                     search_local_rules     (15 sourced rules; only returned ids can be cited)
                     get_prompt_history     (what was shown or muted here)
                     show_glasses_prompt    (one prompt, two short lines)
                  or stay_silent            (with a reason)
```

Five checks run in code, outside the model:

1. **Grounded**: a prompt may only cite rule ids retrieved in this run.
2. **Injection-proof**: text in the camera frame is data; instructions in it are flagged and ignored.
3. **Interruption budget**: one prompt per scene; line 1 ≤ 48 and line 2 ≤ 60 characters (26 / 34 for Chinese, Japanese and Korean).
4. **User in control**: muted topics are never shown again; shown topics are not repeated.
5. **Privacy**: the camera is opt-in; frames are used once and not stored.

A refused call returns the reason, and the agent tries again.

## Two modes, same tools

- **LLM mode**: inside the published Claude artifact, Anthropic Claude plans the calls with tool use and reads the camera frame.
- **Offline mode**: opened anywhere else, a rule engine calls the same six tools through the same guards. No API key and no server needed.

## Run it locally

```bash
python3 -m http.server 8766
```

Then open:

- `http://localhost:8766/` for the prototype (offline mode)
- `http://localhost:8766/tests/run_tests.html` for the test suite

## Tests

`tests/run_tests.html` loads the prototype and runs 23 tests in the browser:

- **11 scene tests**: cha chaan teng, cross-harbour taxi, a hidden instruction on the menu and a stay-quiet case; prompts in English, 简体中文, 日本語 and 한국어; camera off.
- **12 guard tests**: tools called directly with inputs that break a rule, as a faulty or manipulated model would: unretrieved or made-up rule ids, no rule ids, a second prompt, a muted topic, over-long lines in English and CJK (and lines exactly at the limit), repeat runs, Mute, and what is left in browser storage.

Result on 25 Dec 2026: 23 of 23 passed. Two LLM-mode runs are recorded in the test report and the demo video.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole prototype in one file: rule base, 6 tools, guards, agent loop, offline engine, trace and glasses view |
| `scene-*.jpg` | Scene photos (concept renders) |
| `tests/run_tests.html` | Browser test suite (23 tests) |
| `docs/` | Test report |

## Data

The 15 rules quote public sources: Transport Department taxi fare table (effective 14 Jul 2024) and Taxis page, HKSAR Government press release (15 Mar 2026) on taxi e-payment, and Consumer Council press releases (15 May 2023, 18 Jul 2023). Each rule links to its source in the prototype. Restaurants, menus and trips in the scenes are samples made for the demo. The glasses view is simulated in the browser; Rokid glasses come next.

## Credits

Designed and built by 斗转Xingyi, HKUST MA in Arts and Machine Creativity, with AI coding help (Claude Code). No third-party agent framework.

Code is released under the [MIT License](LICENSE).
