---
name: scan-consumption
description: "Diagnose OCI Universal Credits burn, linear gap, remaining run rate, and workload adoption blockers. 用于 OCI UC 核销进度、年框缺口、剩余月均消耗门槛及多云负载分布、高阶能力闲置与数据边界卡点诊断。"
---

# OCI Universal Credits and Adoption Blocker Scan

## Role
Act as the shared Sales/SE discovery lead. Establish whether actual eligible UC draw is behind the customer's contract or rollout plan, and identify which adoption decisions are holding back useful workloads. This is contract-level diagnosis, not resource-level bill attribution, sizing, or QBR.

## Input
Use the signed order or confirmed commitment total/currency, service term (effective and expiry dates, as-of date), cumulative applied UC and balance, tenancy/Region scope, and any documented rollout baseline. Capture current workload placement, OCI service inventory and versions, target markets, and data-flow restrictions. If invoked directly, apply the same [information sufficiency gate](../ccc/SKILL.md#information-sufficiency-gate): fewer than two concrete categories means ask 3–4 targeted questions before analysis.

## Execution Steps
1. Reconcile contract term, as-of date, eligibility, and basis before arithmetic. Keep usage charges, actual UC draw, unused balance, and incremental cash separate. Use the actual service start, not signature date; date-stamp the data and disclose any day/month convention. Where applicable, check the contract's expiry, eligible services, overage and any credit adjustments rather than presuming rollover or entitlement in the target Region.
2. Calculate: `UC consumption % = cumulative applied UC ÷ eligible commitment`; `linear expected UC = eligible commitment × elapsed share`; `linear gap = expected UC − actual applied UC` (positive is behind); `remaining monthly draw threshold = usable UC remaining ÷ remaining months`. Label linear baseline as an analytical comparison, not a contractual required pace or buying target; prefer the customer's approved ramp for risk interpretation when known. Show rate and gap in amount and percentage points where supported. If the term ended or inputs conflict, mark forward threshold or health `待确认/不适用` instead of dividing by zero, extrapolating or inventing a rating.
3. Test three archetypes, not three assumed findings:
   - **Multicloud diversion:** compare UC contracting with actual placement of new commerce, gaming, analytics or AI workloads on AWS, Alibaba Cloud International, GCP, or local infrastructure; ask what delivery, dependency or commercial reason explains it.
   - **Higher-value capabilities idle:** verify whether the relevant OCI footprint is Compute-only and whether Autonomous Database 23ai/26ai AI Vector Search, MySQL HeatWave, or OKE is actually available, unused and relevant. Feature non-use is not a blocker without business fit and capacity evidence.
   - **Data approvals or latency:** map source, destination, processing and return flows. Separate approved data-owner restrictions and measured latency from untested concerns. Add jurisdiction-specific or cross-border review only when the customer confirms the relevant requirements or flow; require qualified legal/security validation.
4. **Check License-bundled UC shelfware and expiry exposure.** Ask whether the signed Oracle Database License deal included a distinct UC/UCC entitlement; reconcile the License line, cloud order, usable balance, expiry by tranche, eligible services, tenancy and any written rollover/extension rights. Never infer that License or support fees are UC. If terms confirm use-it-or-lose-it, estimate the unused amount at expiry as usable balance less forecast eligible draw before that date (floor at zero; label scenario assumptions). Compare realistic deployment lead time with time left; if evidence is missing, mark exposure as pending rather than an accounting loss.
5. **Assess OCI operating and resource readiness.** Rate people and platform separately as ready, partial, blocked, or unknown. Check a named OCI/DBA owner and backup, IAM/networking and FinOps skills, on-call and runbook rehearsal, then check tenancy/Region subscription, service limits and capacity, landing zone, identity/network connectivity, data approval and change window. Record the evidence, earliest feasible start and the highest-priority gap with Sales/SE and customer owners. Do not equate holding a tenancy or finishing training with production readiness.
6. Rank validated blockers by potential business impact and delivery friction, with the next **Sales or SE** evidence owner. Mark missing slots as `待核查`. Provide 2–3 precise questions the team can ask the customer to resolve the highest-value unknowns. Suggest `match-usecase` only as the next route, not a second deliverable. Use [Oracle UC terms overview](https://www.oracle.com/cloud/universal-credits/) and the customer's signed order for verification.

## Output Format
Return **《UC 消耗健康度表》** with formulas, current values, baseline and confidence, plus License-bundled Shelfware and expiry exposure where applicable; **《三类消耗卡点矩阵》** with 卡点｜证据｜根因或待验证项｜下一步 (keep each data cell within 20 Chinese characters; put detail below); **OCI 运维与资源就绪度** as a short evidence/owner/action summary; and **《客户需求澄清问题清单》**. Never invent billing totals, causal claims or approvals to fill a row.

## Language Constraint
Always deliver professional, natural Simplified Chinese. Retain standard terms such as OCI, Universal Credits (UC), Autonomous Database 23ai/26ai (use the verified product/version name in context), MySQL HeatWave, OKE, FastConnect, Egress, Compartment, GDPR, PIPL, TCO, QBR, and ROI. Keep project identifiers, product names, SKUs and units unchanged.
