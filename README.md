# Historical Bitcoin and Windows XP cryptography research

**Mélik Lemariey** · Independent research · Updated **December 28, 2026**

How much of an early Bitcoin experiment can be reproduced today? This catalogue follows the evidence from the January 2009 Windows distribution through native Bitcoin 0.1.5 experiments to measurements of Windows XP SP3, CryptGenRandom and OpenSSL 0.9.8h. Each row states what the experiment measured and how far its result extends.

## Status at a glance

**50 catalogue entries.** Each entry is counted once under its primary result. Named review pairs and artifacts that document the same experiment share a row. A zero means no entry carries that primary status.

| Status | Entries | Meaning |
| --- | ---: | --- |
| COMPLETED | 18 | The study or deliverable was finished within its stated scope. |
| VERIFIED | 24 | A recorded comparison or acceptance test passed for the stated result. |
| PARTIAL | 7 | A substantive result exists and part of the stated objective remains open. |
| ONGOING | 0 | Work is active and has no final verdict. |
| NOT TESTED | 0 | The stated test has no recorded execution. |
| INCONCLUSIVE | 1 | The available trials do not settle the stated question. |
| REFUTED | 0 | The evidence contradicts the stated proposition. |

## Historical software, wallets and mining

| ID | Research project | Main result | Status | Resources |
| --- | --- | --- | --- | --- |
| HISTORICAL-BUILD-01 | Bitcoin VERSION=101 reproducible build | Two clean builds matched both the 6,440,960-byte Windows executable and its RAR archive byte for byte. The reference is the surviving January 10, 2009 distribution. | VERIFIED | [Public build and verification records](https://github.com/Melik159/bitcoin-0.1.0-reproducible-build) |
| FORENSIC-01 | January 2009 distribution forensics | The 161-file corpus passed its integrity check. Several contemporary WinRAR versions reproduced the archive, leaving the original archiver version unresolved. | COMPLETED | Private research |
| HISTORICAL-WALLET-01 | Wallet compatibility across VERSION=101 and 0.1.5 | Bitcoin 0.1.5 opened a copy of the laboratory wallet created by VERSION=101. All four database records and the complete wallet file remained byte-identical in this test. | VERIFIED | Private research |
| HISTORICAL-RNG-01 | Historical RandAddSeed comparison | In a controlled replay of a captured 0.1.5 execution, removing the additional call's contributions changed the result. Restoring them reproduced the reference exactly. | VERIFIED | Private research |
| MINING-NATIVE-02 | Two-node native mining with Bitcoin 0.1.5 | Two isolated nodes accepted the first laboratory block. The experiment was then frozen and archived. | VERIFIED | Private research |
| MINING-NATIVE-03 | Two-node, 100-block mining campaign | The final archived status records both laboratory nodes at height 100, with agreement on the target block. | VERIFIED | Private research |
| V101-MINER-NATIVE-01 | Native VERSION=101 miner instrumentation | The third acquisition passed the recorded miner-path replay check. The earlier attempts are retained as evidence of what their instrumentation missed. | VERIFIED | Private research |
| V101-COINBASE | Historical miner and coinbase validation | The rebuilt executable produced a difficulty-one laboratory block using an instrumented OpenSSL library. The acquisition qualified the native coinbase reference for that run. | VERIFIED | Private research |

## Windows XP capture and experimental replay

| ID | Research project | Main result | Status | Resources |
| --- | --- | --- | --- | --- |
| XP-CGR-LAB | Windows XP acquisition toolkit | The published laboratory includes an XP CryptGenRandom probe and instrumentation for recording API calls. Only the Windows acquisition work is included here. | COMPLETED | [Public laboratory](https://github.com/Melik159/xp-cgr-lab) |
| XP-CGR-REPLAY | Blockwise Windows XP replay | The published artifact covers eight analysis blocks and two independently captured 32-byte calls. Both returned buffers were reproduced from the inputs retained for replay. | VERIFIED | [Public artifact](https://github.com/Melik159/xp-cgr-replay) |
| CGR32 / STRICT-E2E | Strict end-to-end single-call replay | The strict artifact verifies one instrumented 32-byte CryptGenRandom invocation byte for byte through to the buffer seen by the caller. | VERIFIED | [Public artifact](https://github.com/Melik159/xp-cgr-strict-e2e) |
| E2E-01 | Bitcoin 0.1.5 end-to-end series, first capture | The acquisition has separate OpenSSL and elliptic-curve replay records. The elliptic-curve check passed for this run. | VERIFIED | Private research |
| E2E-02 | Bitcoin 0.1.5 end-to-end series, capture setup | The run manifest and instrumentation records survive. No separate final pass for this run was established in the material reviewed. | PARTIAL | Private research |
| E2E-03 | Bitcoin 0.1.5 end-to-end series, provider replay | The retained provider replay for the first recorded call passed its exact comparison. | VERIFIED | Private research |
| E2E-04 | Bitcoin 0.1.5 end-to-end series, provider repeat | A separate acquisition also passed the recorded provider replay comparison for its first call. | VERIFIED | Private research |
| E2E-05 | Bitcoin 0.1.5 end-to-end series, paired calls | The archived validations contain passing provider comparisons for two calls and a passing kernel replay check for one of them. | VERIFIED | Private research |
| DAYBREAK | Controlled reproduction of a Bitcoin 0.1.5 run | Two isolated executions using a known internal-state profile reproduced the laboratory reference. Blind prediction was outside the tested result. | VERIFIED | Private research |
| JUNE-2025 | Historical OpenSSL instrumentation | The June 2025 Windows instrumentation retained 653 named records in 14 families alongside OpenSSL traces. The execution image and a clock calibration shared with the later boot series were unavailable. | COMPLETED | Private research |

## Experimental controls and observability

| ID | Research project | Main result | Status | Resources |
| --- | --- | --- | --- | --- |
| RSC-01 | Offline experiment controller | The controller qualified observation, fixture manipulation, replay and comparison on the retained inputs. Its qualification covered offline operation. | VERIFIED | Private research |
| RSC-02 | Controlled native interventions | Paired native runs documented which observations changed after controlled interventions under a common baseline. | COMPLETED | Private research |
| RSC-03 | Blind validation of observable properties | The blind protocol qualified. No predictive signal exceeded the baseline models on the tested observables. | VERIFIED | Private research |
| RSC-04 | Sensitivity and distance analysis | The analysis qualified sensitivity for the tested native interventions. Broader native sweeps had partial coverage. | PARTIAL | Private research |
| RSC-05 | Demonstrator qualification | The demonstrator passed its documented qualification checks for the laboratory workflow. | VERIFIED | Private research |
| RSC-06 | Conditional reconstruction and replay | The native-reference comparison qualified from retained experimental inputs. Independent cold reconstruction remained open. | PARTIAL | Private research |
| MULTISOURCE-01 | Controlled multi-input comparison | Exactly one of 4,096 predefined laboratory configurations matched the reference in the tested design. This count applies only to that finite experiment. | VERIFIED | Private research |
| BOOT-100 | Fresh-image and persistent-reboot comparison | All 100 native acquisitions passed, split evenly between fresh-image starts and persistent reboots. The separate blind profile assessment was partial. | VERIFIED | Private research |
| RUN-A | Historical laboratory run A | The retained observations support documentary and timing constraints. Reproducing the original run from external observations alone remains unestablished. | PARTIAL | Private research |
| THETA-ATLAS | Joint-domain and observability atlas | The final inventory distinguishes 38 domains or projections and documents dependencies among observations. Its timing counts describe a projection only. | COMPLETED | Private research |
| RUN-B / TOOLHELP | Run B observation controls | Ten acquisitions passed the phase-one controls, five in each arm. Neither reconstruction mode underwent a blind internal-state trial. | PARTIAL | Private research |
| SYNTH-ID | Identifiability in synthetic generators | An explicit counter model measured how many initial states and histories share each observation. The resulting equivalence classes apply to the model used in this experiment. | COMPLETED | Private research |

## Windows XP cold starts and the system observatory

| ID | Research project | Main result | Status | Resources |
| --- | --- | --- | --- | --- |
| MN04 | Cold-start characterization | The study separated archived mining evidence, 500 measurements on fresh Linux VMs and 25,000 synthetic observations. The latter two populations are methodological controls. | COMPLETED | Private research |
| MN05 | Windows XP SP3 cold starts | All 100 canonical boots passed the technical checks. Four preparatory runs were recorded separately. | VERIFIED | Private research |
| MN06 | Windows XP source provenance | A retrospective study organized 153,027 observations from the 100 MN05 boots into 472 categories. A category denotes an observable and need not correspond to an independent physical source. | COMPLETED | Private research |
| MN07 | Windows XP System Physiology Observatory | The offline observatory indexes the original 153,027 MN05 guest events and their provenance. It reuses the MN05 population. | COMPLETED | Private research |
| MN08 | Documentary coverage of value domains | The audit classified 8,968 category–field pairs from the observatory. Its scope was the documentation available for each field. | COMPLETED | Private research |
| MN08B / MN08C | Independent review and consolidation of MN08 | The initial classifications underwent an independent critical review followed by a consolidated edition that preserved the review history. | COMPLETED | Private research |
| MN09 | Windows XP SP3 specifications audit | The study consolidated the evidence behind the field classifications into a reviewed specifications audit. | COMPLETED | Private research |
| MN10 | Arbitration of documentary claims | The review separated the evidence for the general uptime contract from the unresolved interpretation of file-version data. | COMPLETED | Private research |
| MN11 | Independent follow-up to the documentary arbitration | The review retained the MN10 classifications. The scientific verdict in the release remained partial. | PARTIAL | Private research |
| MN12 | Scientific consolidation of MN07–MN11 | The bilingual synthesis and evidence index were completed. The scientific conclusions retained the unresolved items from the earlier reviews. | PARTIAL | Private research |
| MN13 | Theoretical synthesis | An English and French manuscript consolidated the observational results and their limits. Its contribution is a scientific synthesis of the existing corpus. | COMPLETED | Private research |
| MN14 | Executable Windows XP laboratory | The laboratory manager ran isolated XP instances from the reference image and retained execution receipts. Its single-call cold-start campaign is listed separately below. | COMPLETED | Private research |
| MN15 | Integration of the June 2025 corpus | The integration verified the historical corpus crosswalk and kept its execution and time base distinct from the MN05–MN14 series. | VERIFIED | Private research |

## Recent measurement campaigns and document forensics

| ID | Research project | Main result | Status | Resources |
| --- | --- | --- | --- | --- |
| CGR64-COLD100 | Single-call CGR64 cold-start metrology | All 100 boots passed, producing 500 public call events. The protocol retained timing and status metadata and discarded the 64-byte outputs. | VERIFIED | Private research |
| CGR64X2-BASELINE | Paired CGR64 calls and statistical baseline | The campaign recorded 100 boots from one installation and held out 20 for blind testing. Neither call showed a predictive advantage with the permitted observations in that test. | COMPLETED | Private research |
| XP-TCG-B | Native Bitcoin chain under XP/TCG, batch B | All 20 receipts qualified instrumented VERSION=101 execution through its first elliptic-curve generation. Batch A had stopped after an isolation check failed. | VERIFIED | Private research |
| XP-CLOCK | Pre-target clock metrology under Windows XP | Four qualification attempts available at the review cut-off retained failing receipts. A qualified clock series had yet to be established at that cut-off. | INCONCLUSIVE | Private research |
| INFO-METROLOGY | Information theory and statistical metrology | The audit found no entropy estimator in the canonical MN04–MN12 corpus. A separate measurement module tested estimators on observable discrete data and synthetic distributions with known properties. | COMPLETED | Private research |
| CLOCK-METROLOGY | Prospective clock measurement controls | A frozen, balanced 80-block design produced clock-difference analyses and empirical distributions. The measured quantities were relative timing differences. | COMPLETED | Private research |
| WHITEPAPER-PDF | Bitcoin white paper PDF forensics | Independent verification reproduced all three previously proposed PDF identifiers from the specified document inputs. The result establishes consistency, without establishing uniqueness or authorship. | VERIFIED | Private research |

## Scientific publications

Mélik Lemariey, *An Empirical Analysis of CryptGenRandom in Windows XP SP3 and Its Historical Relevance to Bitcoin 0.1.5* (2026). Technical preprint, HAL version 1. It reports the experimental boundaries known at publication. [HAL record](https://hal.science/hal-05611907v1) · [Author-hosted PDF](https://meliklemariey.com/research/files/cryptgenrandom-xp-sp3-2026-04-30.pdf)

The blockwise replay research also has a public companion artifact with a separate account of what was reproduced from captured inputs. [Artifact overview](https://github.com/Melik159/xp-cgr-replay)

## Public references

- [January 2009 Bitcoin build and verification records](https://github.com/Melik159/bitcoin-0.1.0-reproducible-build)
- [Windows XP single-call replay reference](https://github.com/Melik159/xp-cgr-strict-e2e)
- [Author’s publication index](https://meliklemariey.com/research/)

## Scientific scope and limits

The January 10 archive has internal version 101. Its relationship to the January 8 launch package and the identity of the original build machine remain unresolved. The mining, wallet and coinbase results here concern isolated laboratory chains and wallets.

A byte-exact replay demonstrates agreement given the inputs supplied in that test. Independent prediction requires a separate blind protocol with the relevant inputs withheld. Two projects that analyze the same boots add evidence about those boots without increasing the sample size. Timing variation alone gives no quantitative estimate of cryptographic entropy.

“Private research” means that this catalogue provides an aggregate result and the supporting material is held privately. The linked public preprint and artifacts retain their own scopes and release histories.

[meliklemariey.com](https://meliklemariey.com) · [github.com/Melik159](https://github.com/Melik159)
