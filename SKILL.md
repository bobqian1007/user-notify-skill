---
name: user-notify-skill
description: Notify the requester through a configured external contact method when an AI E2E delivery task needs their decision, approval, or missing information to proceed. Use it when an in-chat question could be missed and the workspace's contact guides may provide an authorized way to reach them.
---

# Notify the user when a decision is needed

## Operations

- `check` is for an explicit contact-readiness request. Resolve the route and inspect the available tool, requester, destination, reply location, and authorization for the purpose. Report the status and any missing information, then finish. Checking a route sends no message and does not ask the requester for the underlying decision.
- `run` is the default for a decision request. Follow the workflow below through an authorized send and reply, or ask in the active task. Continue independent work while waiting. Resume dependent work after an explicit answer.

## Resolve the route

In the control checkout or linked worktree, inspect the guides in `knowledge/technology/user-notify/`. Read the preferred route first when known. If the worktree has no guides, check the primary control checkout. Follow the selected guide to discover the available tool, verify the requester and destination, and locate replies. External messaging requires explicit authorization covering recipient, method, and purpose.

## Run the notification workflow

1. Identify the decision or information that blocks the task. Resolve routine choices from existing instructions and available evidence. Continue independent work while the decision is pending.
2. Resolve the route. Use the active task when external delivery is unavailable or unauthorized.
3. Write a short message with the task or change reference, what is blocked, and one clear question. Include concrete options, the recommended choice and its consequence when relevant, and where to reply. Include only context the recipient needs and is authorized to receive.
4. Send the message through the resolved route only when explicit authorization covers the recipient, method, and purpose. Otherwise, present the message in the active task. After the tool confirms the send, note the method and reply location in the active task. Check the indicated reply route when it is readable. If delivery is uncertain, check its status before sending again or switching methods. If delivery is unavailable or unauthorized, ask in the active task. Resume the dependent work only after receiving an explicit answer from the requester through the indicated reply route or the active task.
