---
marp: true
theme: default
paginate: true
size: 16:9
header: 'EIP-8394 · CL breakout'
footer: 'Francesco Risitano'
style: |
  section {
    background: #f8f7f4;
    color: #171828;
    font-family: "Helvetica Neue", Arial, sans-serif;
    font-size: 26px;
    padding: 58px 70px 52px;
    justify-content: flex-start;
  }
  section::before {
    content: "";
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 6px;
    background: linear-gradient(90deg, #6245be 55%, #007b86);
  }
  h1, h2 { color: #211842; margin-top: 8px; margin-bottom: 16px; }
  h1 { font-size: 53px; }
  h2 { font-size: 45px; }
  header, footer { color: #565369; font-size: 16px; }
  p { margin-top: 0.45em; margin-bottom: 0.55em; }
  li { margin: 0.42em 0; }
  strong { color: #332275; }
  code { background: #eeebf7; color: #2c2058; }
  a { color: #4d31a8; }
  table { font-size: 22px; }
  th { background: #ece7fa; }
  td, th { padding: 9px 14px; }
  .figure { text-align: center; margin: 6px 0 12px; }
  .figure img { max-width: 100%; object-fit: contain; }
  .takeaway { font-size: 25px; border-left: 5px solid #6245be; padding-left: 16px; }
  .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 22px; margin-top: 14px; }
  .lane {
    display: grid;
    grid-template-columns: 214px 1fr 34px 1fr;
    align-items: center;
    gap: 12px;
    margin: 16px 0;
    font-size: 21px;
  }
  .lane > strong { font-size: 23px; }
  .step { background: #eee9fb; padding: 9px 14px; border-radius: 8px; }
  .refund .step { background: #e2f2f2; }
  .arrow { color: #5d43a9; font-size: 27px; text-align: center; }
  .source { font-size: 17px; color: #565369; }
---

# An occupied key makes a new deposit revert

<div class="figure"><img src="assets/legacy-front-running.svg" alt="The pool receives signed deposit data, but the operator registers the same key first with different withdrawal credentials." style="height:350px"></div>

<div class="takeaway">With EIP-8394, the pool’s deposit reverts when the key is already occupied. Topping up requires a separate call.</div>

<!--
The pool intends to create a validator with its own withdrawal credentials. If the key already exists, the legacy path can treat the deposit as a top-up. The goal is a clear transaction outcome for the funder.
-->

---

## One registry, three states

<div class="figure"><img src="assets/registry-states.svg" alt="Unused keys can become occupied by direct deposit or go through a preregistered state first. Top-ups leave an occupied key occupied." style="height:270px"></div>

- **Preregister.** Verify the proof once, store the signed-settings digest, and take no principal.
- **Finalize.** Match the settings, fund the deposit, and replace the commitment with **occupied (1)**.
- **Top up.** Fund an occupied key using the explicit top-up call.

<!--
Preregistration writes only EL state, uses no deposit slot and sends no request to the CL. A pool can keep the 120 bytes of signed settings and select the keys to fund during transaction execution. Direct deposits and finalizations share one funding path and deposit budget.
-->

---

## What the consensus layer receives

<div class="figure"><img src="assets/request-delivery.svg" alt="Funding calls emit logs. The execution layer derives separate deposit and top-up lists, and the consensus layer enqueues deposits first." style="height:460px"></div>

<!--
Direct deposits and finalizations produce the same deposit request. The EL derives an EIP-7685 batch from receipts for each nonempty request type, preserving order within each type. Preregistration creates no request. Both capacities can be read separately at execution time.
-->

---

## What changes at Izar

<div class="figure"><img src="assets/fork-handoff.svg" alt="Before Izar the execution layer records forwarded EIP-8483 keys. At Izar the EL stops forwarding legacy deposits and EIP-8483 validator registrations. The end-of-block call enables the new contract." style="height:460px"></div>

<!--
The full pre-Izar parent still needs validation under its original commitment. The last pre-fork payload and deposits already pending at Izar are separate cases. The proposal requires surviving legacy keys to be covered before new funding opens. The migration mechanism remains open.
-->

---

## What if the EL and CL disagree about a key?

<div role="img" aria-label="Three alternatives: distinguish identities with a version byte, partition the 40-byte keys by fixed patterns, or return principal to the execution layer after consensus rejection.">
<div class="lane">
  <strong>Version byte</strong><div class="step">40-byte public key</div><div class="arrow">→</div><div class="step"><strong>Version</strong> + 40-byte public key</div>
</div>
<div class="lane">
  <strong>Fixed key patterns</strong><div class="step">EIP-8483 → pattern A<br>EIP-8394 → pattern B</div><div class="arrow">→</div><div class="step">Two disjoint sets of 40-byte keys</div>
</div>
<div class="lane refund">
  <strong>CL-to-EL refund</strong><div class="step">EL accepts → CL rejects</div><div class="arrow">→</div><div class="step">Return principal through the EL</div>
</div>
</div>

<div class="takeaway">Alternatives for discussion</div>

<!--
A version stored as metadata alone would not separate identities. It would need consistent lookup and migration rules. Fixed patterns constrain key generation and need a treatment for keys generated before the fork. For CL-to-EL refunds, specify recipient and accounting across the queue and reorgs. The draft records carry no payer or refund recipient, and the funder may differ from the holder of the withdrawal credentials. The refund path would address principal recovery even when an acceptance invariant fails, while the key proposals aim to prevent an identity conflict.
-->

---

## How the contract admits funding

<div class="figure"><img src="assets/contract-admission.svg" alt="Activity diagram showing direct deposit, preregistration, finalization and top-up checks and reverts." style="width:100%;height:445px"></div>

<!--
Why receipt logs? An EL queue absorbs bursts and permits larger submissions, but adds delayed forwarding and a queued balance for pools to track. Receipt logs forward accepted requests in the same block. Capacity reads let a pool resize a batch during execution.
Why EL preregistration? A small initial deposit reserves a key by funding it early. EL preregistration lets the consensus entry wait until funding. A CL preregistration places the commitment in beacon state. An EL commitment lets the deposit contract verify and enforce the pool’s settings during funding.
Operator context: https://github.com/ethereum/EIPs/pull/12968#discussion_r4977477748 and https://github.com/ethereum/EIPs/pull/12968#issuecomment-7839879781
-->

---

## Decisions for the breakout

1. **Fork boundary.** How should the CL handle the last full pre-Izar parent and deposits already pending at activation?
2. **Key coverage.** Can the migration cover every surviving legacy-origin key? If gaps remain, which identity rule prevents overlap, and do we also need to refund rejected value?
3. **Capacity and validation.** What limits and test cases do clients need before integration?

<p class="source"><a href="https://github.com/ethereum/EIPs/pull/12968">EIP-8394 draft PR</a> · <a href="https://github.com/frisitano/EIPs/blob/d5a394b68763d97ac45eae32bcf81aede9b47e90/EIPS/eip-8394.md">Spec snapshot used in this deck</a></p>

<!--
Ask CL implementers to name the smallest migration rule they can implement and test. The launch vectors should distinguish post-fork payload rejection, the final pre-fork parent, deposits pending at upgrade, and one payload carrying both new request types.
-->

---

## Backup · Request budgets and collision resistance

- **Budget.** The draft's combined cap is provisionally **64**. The split and any deposit minimum or fee are open.
- **Operator input.** Reported batch sizes reach **30** or **100** initial deposits depending on the module, or **32** top-ups.
- **Collision analysis.** A registry-slot collision can block admission or falsely admit a top-up. Consensus still sees the full key. The settings commitment separately protects authorization.

<p class="source"><a href="https://github.com/ethereum/EIPs/pull/12968#discussion_r4977477748">Operator batch sizes</a> · <a href="https://github.com/ethereum/EIPs/pull/12968#issuecomment-7838092808">Collision discussion</a></p>

<!--
A generic chosen-pair collision in a 256-bit digest gives about 128 bits of classical collision resistance. Aliasing a particular honest key is a fixed-target problem. If 160-bit collision resistance is required, review the signed-settings digest as well as registry addressing. The draft does not implement a wider map.
-->
