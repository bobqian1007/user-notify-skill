---
name: user-notify-skill
description: Notify the requester through a configured external contact method when an AI E2E delivery task needs their decision, approval, or missing information to proceed. Use it when an in-chat question could be missed and the workspace's contact guides may provide an authorized way to reach them.
---

# Notify the user when a decision is needed

1. Identify the decision or information that blocks the task. Resolve routine choices from existing instructions and available evidence. Continue independent work while the decision is pending.
2. In the control checkout or linked worktree where the task is running, list the Markdown files in `knowledge/technology/user-notify/`. Each file describes one contact method. Read the guide for the user's preferred method first, or look for a configured route for the requester. If the task's worktree has no guides, check the primary control checkout for them.
3. Follow the selected guide to discover the available tool, verify the requester and destination, and determine where to look for their reply. Send only when the user has explicitly authorized external messaging that covers the recipient, method, and purpose. A contact guide or available connection alone does not grant permission.
4. Write a short message with the task or change reference, what is blocked, and one clear question. Include concrete options, the recommended choice and its consequence when relevant, and where to reply. Include only context the recipient needs and is authorized to receive.
5. After the tool confirms the send, note the method and reply location in the active task. Check the indicated reply route when it is readable. If delivery is uncertain, check its status before sending again or switching methods. If delivery is unavailable or unauthorized, ask in the active task. Resume the dependent work only after receiving an explicit answer from the requester through the indicated reply route or the active task.
