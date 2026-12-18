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
  .card { padding: 17px 20px; background: #eee9fb; border-radius: 10px; }
  .flow { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 20px; margin: 24px 0; }
  .flow .card { min-height: 170px; }
  .card.teal { background: #e2f2f2; }
  .card h3 { margin: 0 0 8px; font-size: 26px; color: #292046; }
  .card p { font-size: 22px; }
  .path { font-family: "SF Mono", Consolas, monospace; font-size: 19px; }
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

<div class="flow">
<div class="card"><h3>Deposit contract</h3><p>Direct deposits and finalizations emit deposit logs. Top-ups emit top-up logs.</p></div>
<div class="card"><h3>Execution layer →</h3><p>Derive two EIP-7685 request batches from the payload’s receipts.</p></div>
<div class="card teal"><h3>Consensus layer</h3><p>For each payload, enqueue deposits before top-ups.</p></div>
</div>

<div class="takeaway">Preregistration creates no consensus request.</div>

<!--
Direct deposits and finalizations produce the same deposit request. The EL derives two EIP-7685 batches from receipts, preserving order within each type. Preregistration creates no request. Both capacities can be read separately at execution time.
-->

---

## What changes at Izar

<div class="flow">
<div class="card"><h3>Before Izar</h3><p>Record keys from forwarded EIP-8483 validator registrations.</p></div>
<div class="card"><h3>Izar block</h3><p>End legacy deposit and EIP-8483 validator registration forwarding. Enable the new contract at end of block.</p></div>
<div class="card teal"><h3>Next block</h3><p>Funding and preregistration through EIP-8394 begin.</p></div>
</div>

<div class="takeaway">Keep the last pre-fork payload’s commitment. Decide separately how to handle requests from that payload and deposits already pending.</div>

<!--
The full pre-Izar parent still needs validation under its original commitment. The last pre-fork payload and deposits already pending at Izar are separate cases. The proposal requires surviving legacy keys to be covered before new funding opens. The migration mechanism remains open.
-->

---

## What if the EL and CL disagree about a key?

<div class="grid">
<div class="card">
<h3>Separate keys at admission</h3>
<p><strong>Version prefix:</strong> add one byte before the 40-byte key and include it in validator identity.</p>
<p><strong>Fixed key patterns:</strong> reserve different patterns for EIP-8483 and EIP-8394 while keeping keys at 40 bytes.</p>
</div>
<div class="card teal">
<h3>Return principal after rejection</h3>
<p class="path">EL accepts → CL rejects → EL refund</p>
<p>Define which invariant triggers a refund, who receives it, and how the protocol pays it exactly once.</p>
</div>
</div>

<div class="takeaway">These are design alternatives. The draft specifies an occupancy registry and leaves the migration treatment open.</div>

<!--
A version stored as metadata alone would not separate identities. It would need consistent lookup and migration rules. Fixed patterns constrain key generation and need a treatment for keys generated before the fork. For CL-to-EL refunds, specify recipient and accounting across the queue and reorgs. The draft records carry no payer or refund recipient, and the funder may differ from the holder of the withdrawal credentials. The refund path would address principal recovery even when an acceptance invariant fails, while the key proposals aim to prevent an identity conflict.
-->

---

## Why receipt logs and EL preregistration?

| Alternative | Design trade-off |
| --- | --- |
| **EL queue** | Absorbs bursts and permits larger submissions. It adds delayed forwarding. Pools that track their queued ETH also need to include that balance in their accounting. Receipt logs forward accepted requests in the same block. |
| **Small initial deposit** | Reserves a key by funding it early. An unfunded EL reservation lets the CL entry wait until the pool can fund it. |
| **CL preregistration** | Makes the commitment available in beacon state. An EL commitment lets the deposit contract verify and enforce the pool’s settings during funding. |

<p class="source"><a href="https://github.com/ethereum/EIPs/pull/12968#discussion_r4977477748">Batching and queue feedback</a> · <a href="https://github.com/ethereum/EIPs/pull/12968#issuecomment-7839879781">Delegated staking workflow</a></p>

<!--
The log route gives batching contracts a per-block cap, so a quota read is useful inside the transaction. The pool can resize its batch after earlier transactions use some capacity. Preregistration eliminates resupplying the 2,264-byte proof during batch funding. Gas and implementation savings reported in the thread are preliminary.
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

## Backup · Contract admission

<div class="figure"><img src="assets/contract-admission.svg" alt="Activity diagram for direct deposits, preregistration, finalization and top-up admission and reverts." style="width:100%;height:440px"></div>

---

## Backup · Request budgets and collision resistance

- **Budget.** The draft's combined cap is provisionally **64**. The split and any deposit minimum or fee are open.
- **Operator input.** Reported batch sizes reach **30** or **100** initial deposits depending on the module, or **32** top-ups.
- **Collision analysis.** A registry-slot collision can block admission or falsely admit a top-up. Consensus still sees the full key. The settings commitment separately protects authorization.

<p class="source"><a href="https://github.com/ethereum/EIPs/pull/12968#discussion_r4977477748">Operator batch sizes</a> · <a href="https://github.com/ethereum/EIPs/pull/12968#issuecomment-7838092808">Collision discussion</a></p>

<!--
A generic chosen-pair collision in a 256-bit digest gives about 128 bits of classical collision resistance. Aliasing a particular honest key is a fixed-target problem. If 160-bit collision resistance is required, review the signed-settings digest as well as registry addressing. The draft does not implement a wider map.
-->

---

## Backup · Request delivery

<div class="figure"><img src="assets/request-delivery.svg" alt="Funding calls emit logs. The execution layer derives separate deposit and top-up lists, and the consensus layer enqueues deposits first." style="height:470px"></div>

---

## Backup · Fork handoff

<div class="figure"><img src="assets/fork-handoff.svg" alt="Before Izar the execution layer records forwarded EIP-8483 keys. At Izar old forwarding ends and the end-of-block call enables the new contract." style="height:470px"></div>
