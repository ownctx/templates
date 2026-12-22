# Decisions

One short record per decision that is costly to reverse, invisible in the code, and made against a
real alternative. Each record is one paragraph with a "Reconsider when" line; this folder is a standalone
searchable ledger consulted during planning and design (cross-referencing other records by number only).

When a task conflicts with an accepted record, stop and ask whether the task or the record should
change.

List the records and their status:

```sh
grep -H -E '^(# |status: )' {{decisionsFolder}}/[0-9]*.md
```

The form and the supersession steps are in the `{{prefix}}-decisions` skill.
