---
kind: state
name: notifications
storage: folder
path: state/notifications/
schema:
  type: object
  required: [type, title, body]
  properties:
    type:      { type: string, enum: [weekly_gain, new_moon, full_moon, solstice, anniversary] }
    title:     { type: string }
    body:      { type: string }
    emailSent: { type: boolean }
    readAt:    { type: string, format: date-time }
---

# notifications

One file per notification.
