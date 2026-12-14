# Tasks
<!-- next-id: 34 -->

- [ ] T-0001 Close out CAPA-2026-014: eyes detaching on Fox hand puppet {type: task; people-involved: Meera Ilangovan; projects: PRJ-0001; tags: CAPA & Complaints, Product Safety; urgency: this week; priority: high; due-date: 2026-12-16; status: in progress; received-datetime: 2026-10-05 09:12}
  - origin: Email "CAPA-2026-014 – button eyes detaching (Fox)" from Meera Ilangovan (5 Oct)
  - description: Two returns via Hedgerow Toys reported a Fox eye pulling free under light tension. Root cause was thread-tension drift on sewing station 4; Fox and Badger switched to safety-lock eyes from batch FX-2608.
  - link: [CAPA log](https://pennywhistle.sharepoint.example/sites/QA/CAPA-Log.xlsx)
  - feed-key: mail|CAPA-2026-014 – button eyes detaching (Fox)
  - comment: {author: agent}
    Effectiveness check is the last open step. The CAPA must be closed before the ISO 9001 audit on 19 Jan.
  - comment: {author: user}
    Ask Meera whether the existing EN 71-1 tension fixture fits the new safety-lock eyes or needs a new jaw.
  - [x] Root cause analysis signed off
  - [x] Change Fox and Badger to safety-lock eyes (ECN-0412)
  - [ ] Effectiveness check: tension-test 32 units from batch FX-2611
  - [ ] Close the CAPA in the log and tell Lena Brandt
- [ ] T-0032 Prepare for ISO 9001 recertification audit – opening meeting {type: task; projects: PRJ-0003; urgency: later; priority: high; due-date: 2027-01-19; due-time: 09:30; prep-estimate-duration: PT4H; prep-booked-duration: PT2H}
  - origin: Sub-tasks of T-0003, the meeting "ISO 9001 recertification audit – opening meeting"
  - [x] Confirm dates with Oliver
  - [ ] Book the Loft meeting room for all three days
  - [ ] Name a guide for each area being audited
- [ ] T-0005 Run the Q4 internal audit programme {type: process; people-involved: Tomasz Kowalczyk; projects: PRJ-0003; tags: Audit & Certification; urgency: soon; priority: high; due-date: 2027-01-01; status: in progress; received-datetime: 2026-10-19 10:00}
  - origin: Email "Internal audit schedule Q4 2026" from Tomasz Kowalczyk (19 Oct)
  - description: Four audits must be finished, with findings raised, before the recertification audit. No auditor audits their own area.
  - link: [Internal audit schedule](https://pennywhistle.sharepoint.example/sites/QA/Audits/Internal-Audit-Schedule-2026.xlsx)
  - feed-key: mail|Internal audit schedule Q4 2026
  - comment: {added-datetime: 2026-12-11 16:20; author: email; acknowledged: no; changed: due-date; from: 2026-12-25; to: 2027-01-01; sender: P-0004}
    Tomasz Kowalczyk says the Stageworks assembly audit moves a week, to fit around the Mk4 first-article inspection, so the programme finishes a week later.
  - [x] 7.5 Documented information – Tomasz (2 minor findings)
  - [x] 8.4 Control of external providers – Meera
  - [ ] 8.5 Production – Stageworks assembly – Tomasz
  - [ ] 8.3 Design and development – Academy course packs – Meera
- [ ] T-0007 Waiting: 8D response on Russet felt colour variation (SCAR-031) from Desmond Achebe {type: task; people-involved: Desmond Achebe, Tomasz Kowalczyk; waiting-on: Desmond Achebe; projects: PRJ-0001; tags: Supplier Quality; urgency: soon; priority: medium; due-date: 2026-12-18; status: waiting; received-datetime: 2026-10-28 11:05}
  - origin: Email "SCAR-031 – colour variation in Russet felt, lot RF-2207" sent to desmond.achebe@feltcraft.example (28 Oct)
  - description: Three rolls from lot RF-2207 were visibly lighter than the approved colour standard; 140 Fox bodies are quarantined. Feltcraft agreed to send an 8D by 18 Dec.
  - feed-key: mail|SCAR-031 – colour variation in Russet felt, lot RF-2207
  - comment: {author: user}
    If the 8D blames the new dye recipe, ask how their change notification process missed it.
  - comment: {added-datetime: 2026-12-14 08:42; author: email; acknowledged: no; sender: P-0020}
    Desmond Achebe replied: the 8D for SCAR-031 is drafted and he expects to send it by Friday; root cause traced to a dye lot change at the felt mill.
- [ ] T-0009 Book recalibration of the stage load test rig {type: task; people-involved: Declan Moss; projects: PRJ-0002; tags: Calibration & Test; urgency: today; priority: high; due-date: 2026-12-11; received-datetime: 2026-11-12 13:30}
  - origin: Email "Load rig calibration certificate expiring 2 Dec" from Declan Moss (12 Nov)
  - description: The load-cell calibration certificate expired on 2 Dec. Mk4 rev B load tests were run on 3–5 Dec, so those results need an impact assessment before DVR-MK4-002 can be approved.
  - feed-key: mail|Load rig calibration certificate expiring 2 Dec
  - [ ] Get a quote and earliest date from Calderbrook Calibration
  - [ ] Raise an NCR for tests run after expiry and assess the impact
- [ ] T-0011 Approve Mk4 design verification report DVR-MK4-002 {type: document; people-involved: Anya Volkova; projects: PRJ-0002; tags: Design Verification; urgency: this week; priority: high; due-date: 2026-12-18; dependencies: T-0009; received-datetime: 2026-11-20 16:45}
  - origin: Email "DVR-MK4-002 ready for QA review" from Anya Volkova (20 Nov)
  - description: Covers static load, racking and leg-clamp slip tests on the Mk4 deck and frame. Rev B adds the load tests re-run on 3–5 Dec. QA approval is needed before first-article inspection.
  - link: [DVR-MK4-002 rev B](https://pennywhistle.sharepoint.example/sites/Stageworks/Mk4/DVR-MK4-002-revB.pdf)
  - feed-key: mail|DVR-MK4-002 ready for QA review
- [ ] T-0012 Roll out goods-in inspection procedure QP-08 rev F {type: process; people-involved: Kwame Mensah; tags: Supplier Quality, Document Control; urgency: soon; priority: medium; status: in progress; received-datetime: 2026-11-24 10:15}
  - origin: Teams chat "QA team" with Kwame Mensah (24 Nov)
  - description: Rev F moves felt, foam and timber to a risk-based sampling plan and adds a colour check against approved standards (a SCAR-031 action).
  - link: [QP-08 rev F](https://pennywhistle.sharepoint.example/sites/QA/Procedures/QP-08-Goods-In-Inspection-revF.docx)
  - feed-key: teams|19:c40e9a|1758532500211
  - [x] Approve rev F
  - [ ] Train the goods-in team (Kwame plus two temps)
  - [ ] Load the new sampling plan into the Goods-In Inspection App
- [ ] T-0033 Prepare for Q3 2026 management review {type: task; projects: PRJ-0003; urgency: soon; priority: high; due-date: 2026-12-24; due-time: 10:00}
  - origin: Sub-tasks of T-0013, the meeting "Q3 2026 management review"
  - [ ] Compile the KPI pack (complaints, CAPA ageing, supplier OTIF and PPM, audit findings)
  - [ ] Circulate the pack by Mon 21 Dec
- [ ] T-0014 Set up a QA review gate for Academy course materials {type: process; people-involved: Marguerite Duval; tags: Training & Academy, Document Control; urgency: later; priority: medium; received-datetime: 2026-11-27 11:30}
  - origin: Teams chat "Academy QA" with Marguerite Duval (27 Nov)
  - description: The Academy wants a QA sign-off step before new course packs go live on the LMS. Checklist to cover technical accuracy, workshop safety notes (hot glue, craft knives, rigging), accessibility and version control.
  - feed-key: teams|19:a8c3f1|1758796200734
  - comment: {author: user}
    Pilot it on the rod-puppet module, which launches in January.
- [ ] T-0015 Migrate work instructions to QualiTrack eQMS (batch 2) {type: task; people-involved: Ren Hayashida; waiting-on: Ren Hayashida; tags: Document Control; urgency: later; priority: medium; status: waiting; received-datetime: 2026-11-30 14:05}
  - origin: Email "QualiTrack – batch 2 import template" from Ren Hayashida (30 Nov)
  - description: 64 work instructions from the SharePoint library. Waiting on the vendor's corrected import template, which keeps revision history.
  - feed-key: mail|QualiTrack – batch 2 import template
- [ ] T-0017 Feltcraft moving fabric dyeing to a new site from November {type: fyi; people-involved: Desmond Achebe; tags: Supplier Quality; urgency: fyi; priority: low; received-datetime: 2026-12-03 11:48}
  - origin: Email "Change notification – dyehouse relocation" from Desmond Achebe (3 Dec)
  - description: Feltcraft moves dyeing from Bradford to a new site in Leicester from 4 Jan. Under QP-07 a site change means requalifying the approved colour standards.
  - feed-key: mail|Change notification – dyehouse relocation
- [ ] T-0019 Read Brightmark EN 71 test report for Fable Range wave 1 {type: document; people-involved: Helena Sørensen; projects: PRJ-0001; tags: Product Safety; urgency: this week; priority: high; due-date: 2026-12-15; received-datetime: 2026-12-04 17:20}
  - origin: Email "Fable Range wave 1 – EN 71-1/-2/-3 results" from Helena Sørensen (4 Dec)
  - description: 9 of 11 SKUs pass. Owl (ear tufts) and Dragon (felt spines) failed the EN 71-1 small-parts check after tension testing. A QA view on redesign versus retest is needed before the go/no-go review.
  - link: [Test report BTL-26-4471](https://pennywhistle.sharepoint.example/sites/QA/Fable/BTL-26-4471.pdf)
  - feed-key: mail|Fable Range wave 1 – EN 71-1/-2/-3 results
- [ ] T-0021 Review draft "Safe use of portable stages" chapter for the Academy {type: document; people-involved: Nell Ashdown; projects: PRJ-0002; tags: Training & Academy, Product Safety; urgency: soon; priority: medium; due-date: 2026-12-25; received-datetime: 2026-12-07 10:20}
  - origin: Email "Draft: Safe use of portable stages (course workbook ch. 4)" from Nell Ashdown (7 Dec)
  - description: Chapter for the Puppet Theatre Production course, reused in the Mk4 user pack. Check that load ratings, set-up sequence and leg-clamp torque match DVR-MK4-002.
  - link: [Draft chapter 4 v0.3](https://pennywhistle.sharepoint.example/sites/Academy/Drafts/Safe-Use-Portable-Stages-v0.3.docx)
  - feed-key: mail|Draft: Safe use of portable stages (course workbook ch. 4)
  - feed-key: teams|19:b77d02|*
- [ ] T-0022 Waiting: retest quote for Owl and Dragon from Helena Sørensen {type: task; people-involved: Helena Sørensen; waiting-on: Helena Sørensen; projects: PRJ-0001; tags: Product Safety; urgency: soon; priority: medium; status: waiting; received-datetime: 2026-12-07 16:25}
  - origin: Email "Fable Range – retest of Owl and Dragon" sent to helena.sorensen@brightmark.example (7 Dec)
  - description: Asked for price and lead time to retest both SKUs once the fixes are in, ahead of the go/no-go on 23 Dec; no reply seen as of 2026-12-10
  - feed-key: mail|Fable Range – retest of Owl and Dragon
  - comment: {added-datetime: 2026-12-11 17:10; author: email; acknowledged: no; suggests: done; sender: P-0021}
    Helena Sørensen sent the quote: £1,840 to retest Owl and Dragon, with results ten working days after the samples arrive.
- [ ] T-0023 Send Martin Gale the pre-audit document set {type: task; people-involved: Martin Gale; projects: PRJ-0003; tags: Audit & Certification; urgency: this week; priority: medium; due-date: 2026-12-18; received-datetime: 2026-12-08 17:10}
  - origin: Email "Recertification audit – pre-audit information" sent to martin.gale@northgate-cert.example (8 Dec)
  - description: Promised the quality manual (rev 12), process map, internal audit schedule and the Q2 management review minutes by Fri 18 Dec.
  - feed-key: mail|Recertification audit – pre-audit information
- [ ] T-0024 Academy LMS upgrade on 22 Dec changes certificate templates {type: fyi; people-involved: Ravi Chandrasekar; tags: Training & Academy; urgency: fyi; priority: low; received-datetime: 2026-12-09 09:45}
  - origin: Email "LMS upgrade 22 Dec – what's changing" from Ravi Chandrasekar (9 Dec)
  - description: Course completion certificates move to a new layout. Controlled template TF-22 will need a revision once the layout is final.
  - feed-key: mail|LMS upgrade 22 Dec – what's changing
- [ ] T-0025 Acknowledge complaint CC-2026-088: Mk3 stage leg clamp slipping {type: task; people-involved: Lena Brandt; tags: CAPA & Complaints; urgency: today; priority: high; due-date: 2026-12-11; received-datetime: 2026-12-09 15:40}
  - origin: Email "Complaint CC-2026-088 – Little Lantern Theatre, Mk3 leg clamp" from Lena Brandt (9 Dec)
  - description: A rear leg clamp on a Mk3 stage slipped during a school performance; the deck dropped about 40 mm and nobody was hurt. QP-12 requires acknowledgement within two working days, so today.
  - feed-key: mail|Complaint CC-2026-088 – Little Lantern Theatre, Mk3 leg clamp
  - comment: {author: agent}
    10 Dec: Lena forwarded the customer's photos; the clamp is on its way back for inspection.
  - comment: {author: user}
    Check whether other Mk3 units with clamps from the same batch went to schools.
- [ ] T-0026 Monthly calibration register check – October {type: process; people-involved: Gus Whitfield; tags: Calibration & Test; urgency: soon; priority: medium; due-date: 2026-12-25; received-datetime: 2026-12-10 08:00}
  - origin: Added 2026-12-10
  - description: Check every instrument on the register is in date, labelled and traceable.
  - [ ] Torque drivers and tension gauges (Puppet Studio)
  - [ ] Stage load test rig – see T-0009
  - [ ] Tape measures and calipers (Stageworks)
