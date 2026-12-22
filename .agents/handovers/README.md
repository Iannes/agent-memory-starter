# Task checkpoints

Use one mutable checkpoint per active task. Choose a stable task ID, use the linked [handoff skill](../skills/handoff/SKILL.md), and replace superseded state. Keep historical events in memory or Git, not appended checkpoints. Remove or retire completed checkpoints once relevant durable knowledge has been captured. Do not infer permission from a checkpoint.
