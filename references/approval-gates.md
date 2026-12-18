# Approval gates

Require a human to approve before:
- sending emails/messages to customers, suppliers or many people;
- payments, refunds, orders, purchases;
- deleting or overwriting data;
- publishing content or changing websites;
- submitting forms to governments, banks or clients;
- any action that can't be undone.

## How to build a gate
1. The automation prepares a draft (email drafts, a "to approve" sheet row, a pull request).
2. A person reviews and clicks approve (a checkbox, a reply, a button).
3. Only then does the final step run, using exactly what was approved.
4. Log who approved what and when.

Low-risk, reversible, internal steps can run without a gate once tested.
