# User's Manual

## Reporting progress on behalf of someone else

**Confidence**: `[Observed]`. Evidence: the follow-up and meeting screens and their automated tests.

1. In `/reports/follow-up`, create a [Follow-Up Item](Shared-Domain-Glossary#followupitem), or choose **Update** on an existing one. In `/reports/meet`, choose **+ Add News**.
2. Enter the notes and status. New updates are automatically assigned to the logged-in [User](Shared-Domain-Glossary#user); there is no **On behalf of** selector during creation.
3. Save. The [Follow-Up History](Shared-Domain-Glossary#followuphistory) initially represents the logged-in [User](Shared-Domain-Glossary#user). History and latest updates display **On behalf of {name} on {date/time}**.
4. To change the person later, open **View history → Edit Note** in follow-up or **Note actions → Edit note** in the meeting. History is also available through **More → History** in the meeting. Only here, select the active [User](Shared-Domain-Glossary#user) who will present it in **On behalf of** and save. Leaving the selection unchanged preserves its previous assignment.
5. In the meeting, **Person reporting** groups updates by the represented person. **Type** shows that person's name beside the update.

Any active [User](Shared-Domain-Glossary#user) can edit these updates, regardless of the selected person. Changing **On behalf of** does not change the date or the owners of the [Follow-Up Item](Shared-Domain-Glossary#followupitem). Existing assignments retain their value. The original writer is not separately recorded; `loggedBy` now means the represented person who presents the update.
