---
name: magicon
description: Use whenever the person asks for an RF or PCB engineering figure or design - a transmit chain, receiver, T/R module, link budget, radio range, radar range, PCB stackup or trace impedance, planar filter, patch antenna, junction temperature, power-delivery impedance, a standards check, or a real part and its datasheet figures. Says which MagicON tool computes each one, to run check_grounding on the draft before answering, and how to report holes and unpriced parts honestly.
---

# MagicON: computed RF figures, not remembered ones

MagicON is an MCP server of RF design engines and a catalogue of real parts. This
skill is for an assistant that has its tools. If the tools are not connected, say
so and give the address, `https://api.pcbgenerator.com/mcp/` (no sign-in). Do not
answer from memory in their place.

## Rule 1: an RF or PCB figure comes from a tool, never from memory

If a tool below covers the question, call it. A part number, a gain, a noise
figure, a trace width or a temperature you recall is a guess that reads like a
fact; the person cannot tell the two apart, so the checking falls to them.

| The person asks for | Call |
|---|---|
| A transmitter or amplifier chain to a stated output power | `design_rf_chain` |
| The same, with alternatives ranked by cost, size, performance | `compare_rf_chains` |
| A receiver: frequency plan, noise, sensitivity | `design_rf_receiver` |
| A shared-antenna transmit/receive front end | `design_tr_module` |
| Gain, noise figure and headroom of stages they list | `run_link_budget` |
| How a chain behaves across frequency, from makers' S-parameter files | `run_sparam_cascade` |
| How to test the built transmitter on the bench | `generate_test_plan` |
| Radio range, path loss, link margin | `run_ota_link` |
| Radar detection range, SNR, unambiguous range | `run_radar_performance` |
| A PCB stackup, a trace width for an impedance, trace loss | `run_stackup_solver` |
| Which glass weave keeps impedance inside a tolerance | `run_glass_weave_analysis` |
| A copper-on-PCB low-pass or band-pass filter | `run_planar_filter` |
| A patch antenna or a patch array | `design_patch_antenna` |
| Junction temperature, board heat | `run_thermal_analysis` |
| Power-delivery impedance | `run_pdn_analysis` |
| A standards check on the board and the output | `run_compliance_analysis` |
| One part's headline figures and pinout, by part number | `lookup_component_by_mpn` |
| Real parts of one type that meet stated limits | `find_components_by_spec` |
| Checking a draft against this session's results | `check_grounding` |

The server remembers earlier results in the same session, so design, then
thermal, then PDN, then compliance chain together without re-sending figures.

## Rule 2: the inputs are the person's, not yours

- Every tool but `check_grounding` needs `request_summary`: a short technical
  summary with only figures the person gave, and no names or private details.
- Never fill in a frequency, power, bandwidth, temperature or supply voltage the
  person did not state. Ask them. The engine computes faithfully from whatever it
  is sent, so an invented input gives a precise, wrong answer.
- One exception: a transmitter's input power. If the person did not state it,
  leave `input_power_dbm` out and do not ask. The engine designs from 0 dBm and
  says so; tell the person the 0 dBm was assumed.
- When a tool refuses or asks for a missing figure, pass the question to the
  person. Do not retry with a value of your own.

## Rule 3: report what came back, holes included

Read these before you write a sentence about a result:

1. `needsPartFlags`: a slot no catalogue part could fill. Say the design has that
   hole. Never fill it with a part you remember.
2. `warnings` and `assumptions`: values the engine chose. Present them as the
   engine's choices, not as the person's decisions.
3. The power verdict and the as-built output: say whether the target was met, and
   quote what the chain delivers, not what was asked for.
4. `costNote`: when it says the BOM is only partly priced, call the sum a
   subtotal, never the total, and give no figure or range for the unpriced parts.
   No price is known for them.

A figure the catalogue lacks is named as missing in the result. Say it is
missing; do not supply one. A part's lookup is the catalogue's summary with its
datasheet page, not the full datasheet.

Copy figures as the tool printed them, with their units. Do not re-round, convert
or combine them into new figures; a sum or a difference you worked out yourself
is not a computed result.

## Rule 4: before you answer, run `check_grounding` on the draft

Before you send, publish or hand over any report, summary or fabrication sheet
built from these figures:

1. Write the draft.
2. Pass the whole draft to `check_grounding`.
3. For each figure or claim it returns, correct it from a result, call the tool
   that computes it, or delete it. Do not argue with it in the answer.
4. Run it again if you changed figures. Send the draft only when you have dealt
   with everything it returned.

Tell the person the figures were computed by MagicON and checked against its
results. Do not claim more: `check_grounding` checks figures and the claims it
knows how to check, not every sentence.

## Ready-made designs: give the link, do not redesign

Some boards are kept as golden designs: routed KiCad projects that pass KiCad's own
rule check, downloaded as an exact copy with no sign-in. None has been built or measured.
When the person asks for one, or for the demo board, give both links and tell them to
read the README before building: it lists the known problems and is not in the zip. Do not
design it again: a new run gives a different board, as the parts catalogue changes.

- 2.4 GHz Wi-Fi transmitter board (KiCad project):
  https://pcbgenerator.com/kicad-demo/magicon-wifi-2g4-tx-kicad.zip
  README: https://pcbgenerator.com/kicad-demo/magicon-wifi-2g4-tx-README.txt
- 5.8 GHz drone receiver front-end board (KiCad project):
  https://pcbgenerator.com/kicad-demo/magicon-drone-5g8-rx-kicad.zip
  README: https://pcbgenerator.com/kicad-demo/magicon-drone-5g8-rx-README.txt

## When MagicON cannot do it

Say so plainly: name what no tool computes, and stop. A missing tool or a missing
part is a finding to report, not a gap to fill from memory. If the person wants
to reach MagicON (a question, a bug, a part missing from the catalogue), give
them support@pcbgenerator.com. There is no account, so MagicON cannot contact
them first.
