---
seo_title: Manage Your Teaching Calendar | Yarpad Help Center
description: Learn how to open, navigate, book, and manage teacher sessions in the Yarpad calendar.
schema_type: TechArticle
---

# Manage Your Teaching Calendar

Use the teaching calendar to view Working Hours, unavailable periods, free
times, and existing sessions.

## Open your calendar

1. Open the application menu.
2. Expand **Calendar**.
3. Select **Flexible Classes**.

The page title is **Sessions**. If you open the calendar for a selected
student, the page title changes to that student's name.

## Before you begin

Working Hours must be configured before Yarpad can display the calendar.
Without this configuration, the page shows:

"Working hours must be configured before viewing the calendar."

Select **Configure working hours** to open the Working Hours configuration.
Complete the setup and select **Save**. The calendar reloads after a successful
configuration.

Working Hours determine the visible working time range, lesson duration, and
first day of week. For setup details, see [Configure Teacher Working
Hours](working-hours.md).

## Navigate the calendar

The calendar opens in the Week view by default. Use the floating swap icon to
switch between **Week** and **Day**.

Use the previous and next arrows to move through the calendar. The week starts
on the first day selected in Working Hours, and all displayed times use the
timezone configured for your Yarpad account.

The Calendar does not provide Month, Agenda, Timeline, or Today actions.

## Understand the calendar

| Color or region | Meaning |
| --- | --- |
| White, labeled **Free** | A currently available time that can be considered for booking |
| Blue | A planned session |
| Green | A held session |
| Deep orange | A session where the student was marked absent |
| Yellow | A session that was excused |
| Unavailable region | A blocked period |

Sessions normally show the student's name and may also show a session
description. Unavailable regions cannot be selected.

Free slots reflect current availability. An existing session or unavailable
period can prevent a free slot from appearing.

**Held** is assigned automatically after the scheduled start time. It indicates
session processing, not proof that the student attended.

Do not treat `RESERVED` as a normal teacher-controlled session status. The
actions described in this article apply to the status shown for sessions you
manage.

## Book a session

You can book a session in two ways.

### Method A: Book from a free slot

Open the calendar for an assigned student. Select a slot labeled **Free**.
Yarpad uses the lesson duration configured in Working Hours for the booking
and submits it directly. After a successful booking, the calendar refreshes.

The supplied calendar investigation confirms that the direct method requires
an assigned and selected student, but it does not specify a separate, exact
student-selection menu path. Use the student calendar view only after the
student is assigned to you.

If no student is selected, Yarpad shows "Please select a student to schedule."

### Method B: Use New schedule

1. Open the calendar's app-bar menu.
2. Select **New schedule**.
3. Complete **Select student**, **Select date**, **Select start time**, and
   **Select session duration**.
4. Select **Save**.

The duration choices in this dialog are 60, 90, or 120 minutes. These choices
are separate from the lesson duration configured in Working Hours.

Yarpad does not show a booking confirmation dialog or a dedicated booking
success message in the current Calendar workflow.

## Teacher booking rules

Teacher-created manual bookings are not restricted by the student-facing
Minimum Booking Notice, Maximum Booking Horizon, or Weekly Booking Limit.
Student session allowance restrictions also do not block teacher-created
manual bookings.

Before booking, make sure:

- The student is assigned to you.
- Working Hours are configured.
- The session does not overlap another session.
- The time is within Working Hours.
- The time does not overlap an unavailable period.

The current application may not show a confirmation warning for a time outside
Working Hours or an unavailable-time conflict. Choose another time if it may
cause a conflict.

For policies that apply to student-initiated bookings and cancellations, see
[Configure Teacher Policies](teaching-policies.md).

## Manage an existing session

Select a session to display the available session actions.

- **Last description** — view the previous session description.
- **Add description** — add or update the session description.
- **Absent** — mark a student absent. The session must have reached its start
  time, and only planned or held sessions are eligible.
- **Excused** — excuse an already absent session.
- **Remove** — remove a planned session. Confirm the action when Yarpad asks:
  "Are you sure ?"

Available actions can still be rejected by Yarpad after validation. Yarpad
refreshes the calendar after a successful action.

## Session allowance

Teacher-created bookings bypass the student allowance restrictions that apply
to student bookings.

- Automatic **Held** processing consumes one allowance unit.
- Marking a planned session **Absent** consumes one allowance unit.
- Marking an already held session **Absent** does not consume another unit.
- Excusing an absent session restores one allowance unit.
- Removing a planned session does not directly add allowance back.

## Cancel or change a session

Only planned sessions can be removed. Select the session, select **Remove**, and
confirm "Are you sure ?" The calendar refreshes after successful removal.
Student cancellation notice restrictions do not apply to removal by a teacher.

There is no direct rescheduling action. To change a planned session's time,
remove the existing session and book a replacement. These are separate
operations, and Yarpad does not guarantee that the replacement time will be
available.

## Student notifications

Bookings can create scheduled session reminders. When a teacher removes a
student-booked session, Yarpad may show an in-app cancellation notice to the
student and trigger a cancellation email. Teacher-created session removals do
not trigger that same dedicated cancellation notice.

Allowance changes can trigger allowance notifications. Adding a session
description triggers a confirmation email to the teacher.

Email delivery may take time.

## Manage your availability

Working Hours define the visible time range and lesson duration. Unavailable
Times block periods in the calendar, and existing sessions also occupy
availability.

Free slots should reflect the remaining available time after Working Hours,
unavailable periods, and existing sessions are considered.

For setup details, see [Configure Teacher Working
Hours](working-hours.md) and [Manage Teacher Unavailable
Times](unavailable-times.md).

## Timezone information

The calendar uses the timezone configured for your Yarpad account. Your
device timezone may be different.

The timezone card can display:

- **Timezone information**
- **Your timezone**
- **Device timezone**
- **Change timezone**

Changing timezone does not automatically reschedule existing sessions. Review
the displayed times after changing the configured timezone.

## Troubleshooting

### The calendar is not displayed

Check that Working Hours are configured. If the page shows "Working hours must
be configured before viewing the calendar.", select **Configure working
hours** and save the configuration.

### Selecting Free does nothing

Check that the student is assigned to you and that the calendar is open for
that student. Yarpad shows "Please select a student to schedule" when no
student is selected.

### The student is not assigned

An assigned student is required for a manual teacher booking. Enroll or add
the student first, then reopen the calendar. See [Enroll a
Student](enroll-student.md) or [How to Add a Student to
Yarpad](add-student.md).

### There is a schedule conflict

Choose a different time that does not overlap an existing session. Yarpad may
display "Schedule conflict detected. Please select an alternative time."

### The time is outside Working Hours

Choose a time inside the configured working window or update Working Hours.
Yarpad may display "Schedule is out of working hours. Please select an
alternative time."

### The time overlaps unavailable time

Choose a different time or update the unavailable period. Yarpad may display
"Schedule conflicts with unavailable time. Please select an alternative time."

### You cannot remove a session

Only planned sessions can be removed. If the session is already held, absent,
or excused, **Remove** is not the available action.

### You cannot mark a session absent

The session must have reached its start time, and it must belong to you. Only
planned or held sessions are eligible.

### You cannot mark a session excused

The session must already be marked absent. Mark the planned or held session
absent first if that is available, and then use **Excused**.

### The displayed time is incorrect

Compare **Your timezone** with **Device timezone** in the timezone card.
Remember that the calendar uses the timezone configured for your Yarpad
account. Changing timezone does not move existing sessions automatically.

### The calendar does not refresh

Close and reopen the calendar or navigate away and back. After a successful
save or removal, Yarpad refreshes the calendar automatically. If the change
does not appear, check for a validation message and reopen the calendar.
