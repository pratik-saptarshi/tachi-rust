# Proof or lead evidence standard

Tachi reports findings from analysis. Analysis alone does not show that a
finding is real, so every finding carries an evidence status, and reports
show that status next to the finding. Readers should be able to tell, without
digging, which findings have been demonstrated and which are still leads
worth checking.

## Proven

A finding is proven when a test has been run against it and the run is
recorded. The test has to fail without the fix and pass with it, and it has
to go through the real handler or code path the finding is about. Copying
the logic into a test harness and testing the copy does not prove the
finding, because the copy can drift from the code that ships.

A proven finding records what was run: the test name, the command or CI run
that executed it, and the result. If that record is missing, the finding is
a lead, whatever the author intended.

## Lead

Everything that is not proven is a lead. A lead is a credible report that
has not been demonstrated yet. It may come from reading the code, from a
scanner, or from reasoning about a data flow, and it may well be right.
It still gets reported, because dropping unproven findings would hide real
problems. It just gets reported as a lead.

A lead names the check that would settle it: the test to write, the request
to replay, or the trace to inspect. A lead with no named check is
incomplete and should be sent back for one.

Some findings cannot be tested directly, for example a missing process
control. Those use the schema value `not_applicable` instead of proven, and
the finding says why a test does not apply.

## Challenger step

For deep or audit depth runs, a second agent re-tests proven findings
before the report is relied on. The challenger works from the finding and
the recorded run, tries to make the proof fail, and checks that the test
really covers the path the finding names. A proof the challenger breaks
goes back to lead status until it is fixed and run again.

Routine runs do not need the challenger step. It is reserved for runs whose
results will drive expensive or hard to reverse decisions.

## How reports show the status

Reports, including threats.md and narrative reports, show the status of
each finding alongside its risk level. Proven findings are shown as proven.
Leads are shown as leads and are never written up as confirmed problems,
in the finding text, in summaries, or in counts. A summary may count proven
findings and leads separately. It may not merge them into a single count of
confirmed issues.

The SARIF export carries the same status as the `proof_status` property
when a finding has one set. Findings without a status set export exactly
as before, with no extra property.
