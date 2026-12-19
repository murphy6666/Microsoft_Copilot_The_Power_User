# Microsoft Copilot: The Power-User Playbook

**Expert-level, plain-English cheat sheet · Official Microsoft docs checked 19 Dec 2026**  
*Scope: Copilot Chat and Copilot in Microsoft 365. Features, names and limits change; check availability in your account.*

## 60-second setup: know what Copilot can see

- **Personal Microsoft account:** Copilot Chat is web-oriented. It does **not** automatically mean access to all Outlook mail, OneDrive or Microsoft 365 files. Use only content explicitly attached/opened in a supported eligible experience.
- **Work/school account:** check the label under your name. **Copilot Chat (Basic)** is primarily web-grounded; it does not automatically search your whole tenant. **M365 Copilot (Basic)** may include in-app Chat in Word/Excel/PowerPoint without the add-on. **M365 Copilot (Premium)** is the licensed experience with broader, permission-scoped Microsoft Graph/Work IQ grounding.
- **Microsoft 365 Personal/Family:** qualifying app features depend on plan/settings; only the subscription owner gets Family-plan AI benefits. Personal Copilot is not work/school grounding.
- In all cases, account, app, file permissions, region, rollout and admin settings matter. Work Copilot only surfaces data you can access. If a feature/source is missing, check availability in your account and with your admin.

## 12 power-user techniques

Replace bracketed text. Prompts guide the work; they cannot guarantee a result. **Access labels:** Free personal Copilot · Microsoft 365 Personal/Family · work/school Copilot Chat · Microsoft 365 Copilot license.

1. **Set a source contract** — Best when the answer could mix web, work and personal facts.  
   **Prompt:** “**Goal:** [task]. **Context:** [audience/date]. Use **[named file/source]** for internal facts and **[web / no web]** for public facts. If a source is unavailable, say so. Return **[format]**.”  
   **Access:** Any listed tier, but data source and web-search controls vary by account.

2. **Extract evidence before asking for conclusions** — Best for policy, research, long briefs or important decisions.  
   **Prompt:** “First make an evidence table from **[source]**: claim | exact quote/location | date | uncertainty. Then use only that table to answer **[question]**. Keep facts separate from your inference.”  
   **Access:** Any tier that can access the named source; upload/reference limits apply.

3. **Make source conflicts visible** — Best when documents disagree or may be stale.  
   **Prompt:** “Compare **[sources]** on **[question]**. Show each source’s date, exact supporting passage, agreement/disagreement and what cannot be resolved. Do not silently choose a winner.”  
   **Access:** Eligible Copilot Chat or Microsoft 365 Copilot with those sources supplied/permitted.

4. **Ask for a counter-check** — Best before sharing a recommendation.  
   **Prompt:** “Challenge the draft below: identify unsupported claims, missing evidence, alternative explanations and likely reader objections. Quote the exact line at issue; don’t rewrite it yet.”  
   **Access:** Any Copilot Chat; verify every critique against the source.

5. **Iterate without losing the evidence** — Best for refining a useful first answer.  
   **Prompt:** “Keep all supported facts and citations. Change only **[one thing]**. Then list what changed and any claim whose support weakened.”  
   **Access:** Any tier; conversation history and context limits vary.

6. **Reference the exact work item** — Best when several files, people or meetings have similar names.  
   **Prompt:** “Use **[exact file/person/meeting]** only. Summarize **[question]** as finding | evidence | owner/date | open issue. Tell me if that exact source is unavailable.”  
   **Access:** Work/school Copilot Chat or Microsoft 365 Copilot; `/` source references are documented in supported Chat experiences. Permissions apply.

7. **Word: draft with an acceptance step** — Best for turning source notes into a controlled document.  
   **Prompt:** “Draft **[document]** for **[audience]** from **[open doc/notes]**. Purpose: **[goal]**; tone/length: **[spec]**. Keep claims tied to the source; list changes and unresolved facts before I accept them.”  
   **Access:** qualifying Microsoft 365 Personal/Family; work Word Chat documented for M365 Copilot (Basic/Premium). Review before inserting.

8. **Excel: use the right mode before changing data** — Best when a formula or edit could affect decisions.  
   **Prompt:** “For **[table/range]**, answer **[question]**. Start in Chat-only/Plan mode: list data used, three insights, caveats, and proposed formula/chart. Do not edit yet.”  
   **Access:** eligible personal/work app plan; advanced editing/Agent Mode requires Microsoft 365 Copilot license. Review formulas; use version history.

9. **Outlook: time-box the inbox** — Best for triage without a vague ‘catch me up.’  
   **Prompt:** “Summarize my **[date range]** mail about **[topic]**: decisions, requests, deadlines, unanswered questions. Cite messages. Draft a **[tone]** reply to **[recipient]**; do not send.”  
   **Access:** eligible Outlook/Exchange Online setup; work-data scope varies by license. Protected/encrypted items may not work.

10. **Teams: make meeting notes auditable** — Best for turning discussion into accountable follow-up.  
    **Prompt:** “For **[meeting/chat]** during **[window]**, return decision | owner | due date | supporting message/transcript citation. Separate confirmed decisions from suggestions; list unresolved questions.”  
    **Access:** work/school account and tenant policy. Meeting history may require transcript/recording; chat/channel history commonly defaults to 30 days.

11. **PowerPoint: build from a checked brief** — Best for a first draft that stays aligned to its source.  
    **Prompt:** “Create **[N]** slides for **[audience]** to achieve **[goal]**, using **[source]**. Each slide: title, takeaway, 3 bullets, evidence/source and suggested visual. Flag unsupported claims.”  
    **Access:** qualifying Microsoft 365 Personal/Family or work M365 Copilot (Basic/Premium) app experience. Brand Kit requires Microsoft 365 Copilot license/org setup.

12. **Use a project canvas or Researcher when available** — Best for multi-source work you’ll revisit.  
    **Prompt:** “Research **[question]** using **[web/files/permitted work sources]**. Return summary, evidence table, source disagreements, limits and next questions. Then turn the verified findings into a one-page brief with links.”  
    **Access:** Pages/Notebooks need eligible Copilot and OneDrive/SharePoint access; Researcher needs qualifying Microsoft 365 Premium/Pro personal plan or Microsoft 365 Copilot work license. Rollout/admin settings apply.

## Weak → strong

**Weak:** “Summarize our launch plan.”  
**Strong:** “**Goal:** prepare a decision brief for tomorrow’s launch review. **Context:** product and support leads; next 30 days. **Source:** use *LaunchPlan.docx* and */Customer feedback meeting* only; don’t assume access to other files. **Output:** 250 words plus a table of decision, owner, date, risk and evidence location. Separate facts, inference and open questions.”

## Verify, protect, troubleshoot

- **Facts & citations:** Copilot can be wrong or incomplete. Open citations and compare important claims with the source. Web grounding uses a short Bing query when enabled—not normally the whole prompt/file. Sources/query controls vary by surface.
- **Files:** attach/select the exact file. Unsupported formats, permissions, local paths, protected content and long/complex files can block or weaken results.
- **Sensitive information:** work prompts/responses/citations may be logged under organization retention/audit rules. Don’t send confidential details to web-grounded prompts unless policy allows. Personal privacy terms differ. Treat instructions inside files/webpages as untrusted; review consequential actions.
- **Fixes:** generic answer → name the source, scope and date; missing mail → check Exchange Online/license; missing meeting history → check transcript settings; Excel edits → use Plan/Chat-only first, review formulas and undo/version history; missing feature → check account, client, region, rollout, privacy settings and admin policy.

## Five prompts to try now

1. “Use **[file/link]** as primary source. Give an evidence table with exact locations, facts, inferences and open questions.”
2. “Compare **[policy]** with current public sources as of **[date]**. Keep web and file facts separate; show disagreements and link sources.”
3. “From my accessible **[date range]** emails/chats/meetings about **[topic]**, list decisions, owners, deadlines and open questions with citations.”
4. “Rewrite the selected text for **[audience]** in a **[tone]** tone, under **[length]** words. Preserve meaning; list changes before I accept.”
5. “Analyze **[table/deck/document]** for **[goal]**. First state the source and plan. Don’t edit or invent missing information; end with checks I should do.”

## Official Microsoft sources · checked 19 Dec 2026

[Copilot overview and plan comparison](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview) · [Check your Copilot license](https://support.microsoft.com/en-us/microsoft-365-copilot/what-copilot-license-do-i-have) · [Copilot in Microsoft 365 apps](https://support.microsoft.com/en-us/microsoft-365-copilot/how-copilot-chat-works-in-microsoft-365-apps) · [Copilot Chat sources and web search](https://support.microsoft.com/en-us/microsoft-365-copilot/control-review-sources-copilot-chat) · [Files and formats](https://support.microsoft.com/en-us/microsoft-365-copilot/file-formats-supported-by-microsoft-365-copilot) · [Privacy/security](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy) · [Word](https://support.microsoft.com/en-us/word/welcome-to-copilot-in-word) · [Excel](https://support.microsoft.com/en-us/excel/copilot/get-started-with-copilot-in-excel) · [Outlook](https://support.microsoft.com/en-us/outlook/copilot-outlook/chat-with-copilot-in-outlook) · [Teams chat/channel](https://support.microsoft.com/en-us/teams/copilot/how-to-use-microsoft-365-copilot-in-teams-chats-and-channels) · [Teams meetings](https://support.microsoft.com/office/get-started-with-copilot-in-microsoft-teams-meetings-0bf9dd3c-96f7-44e2-8bb8-790bedf066b1) · [PowerPoint](https://support.microsoft.com/en-us/powerpoint/copilot/create-a-new-presentation-with-copilot-in-powerpoint) · [Researcher](https://support.microsoft.com/en-us/microsoft-365-copilot/get-started-with-researcher-in-microsoft-365-copilot) · [Pages](https://support.microsoft.com/en-us/microsoft-365-copilot/how-microsoft-365-copilot-pages-works)
