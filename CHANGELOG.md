# Changelog

## 0.4.1

- Call List, **Add Number**: a number that is already on the list no longer stops the workflow with "could not read … as a phone number".

## 0.4.0

- New **Call List** resource: **Add Number** puts a phone number (with name, note and labels) on a call list, so it shows in the Lists tab on the team's phones; **Get Many** lists the call lists with who each is given to and its progress. A number without a country code gets the workspace's.

## 0.3.0

- Task types now match the CallSync app: Follow Up, Meeting, Call Back, Send Details, Payment, To Do and Other. Follow Up is the default for new steps; a step already in a workflow keeps To Do. Older workflows that send Call or Email keep working.
- Tasks: **Assign To** puts a task in a team member's CallSync app, and **Get Many** can filter by who it is assigned to.

## 0.2.0

- Call, Contact and Task fields now pick from a searchable list, or take an ID (By ID) for expressions.
- Clearer message when an update has no fields, and when a picked ID is not a number.
- README: example workflows.

## 0.1.0

- CallSync Trigger for logged calls, uploaded recordings, ready AI analysis and contact updates, with signed deliveries.
- CallSync node for calls, AI analysis, CRM contacts, tasks and notes.
