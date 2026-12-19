# Brief: GlucOS (diabetes coach app, Expo, account required)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
This brief adds what is specific to GlucOS. GlucOS is phone-only.

## Test account
- A throwaway test account will be created for this run and deleted right after it.
  Its login is NOT written in this public repo. If no login was given to you for this
  run, do not invent one for an existing account.
- Never use, guess or reset the password of any real person's account.
- Sign-up: "New here? Create an account" on the welcome screen. A new account must
  confirm its email through a link sent by email, which you cannot open on this
  phone. If you have no login and sign-up stops at "check your email", write that
  down as a finding, then test everything you can reach without an account
  (welcome screen, sign-up form validation, "Forgot password?" screen without
  submitting it for a real address, layout, text size).

## Setup (onboarding) after the first sign-in
- Setup asks: who the app is for, diabetes type, insulin therapy, glucose unit,
  (for mealtime insulin) carb ratio, correction factor and target, sensor, and
  notifications.
- Pick ordinary answers. On the ratio, correction and target steps, choose
  "I'm not sure, set later" when it is offered.
- Sensor step: skip connecting a sensor or health app if you can; the simulator
  and emulator have no real sensor.
- If the system asks for notification, camera, photo, Health or Bluetooth
  permission, note the prompt and allow it once, unless the persona would refuse.

## What to test (in this order, as your persona)
1. Welcome / sign-in screen and setup, until the main screen.
2. Today and Glucose tabs: the glucose dashboard, the timeline, empty states
   (no readings yet), and any chart. Check that numbers, units and labels fit.
3. Logging: the "+" button ("Log food or insulin"). Log a meal by typing a food
   (for example "turkey sandwich and an apple"). Open the meal scanner
   ("Snap a meal, a label, or a barcode") and note what the camera shows on a
   simulator or emulator (a missing camera is expected; a crash or a black screen
   with no message is a bug). Also try logging a glucose reading by hand if the
   app offers it. Do NOT log insulin doses, and do not act on any insulin or dose
   suggestion.
4. Coach tab: send one or two simple questions, for example "What does time in
   range mean?" or "Any tips for a balanced breakfast?". If the app asks for
   consent to share data with the AI coach, read it and accept only if it is
   needed to continue. Note slow, empty or error replies.
5. Insights tab: open it, scroll, open one detail if there is one.
6. Me tab: look at Preferences (glucose unit, appearance), Daily goals, Account.
   Change the appearance or the glucose unit once, leave the screen, come back and
   check it stuck, then change it back.
7. Layout on THIS device: cut or overlapping text, buttons hidden by the keyboard,
   notch, Dynamic Island or home bar, large text sizes, dark mode contrast,
   tab bar labels.

## Do NOT do (destructive or out of scope)
- Do not tap "Delete account and all data", "Sign out", subscription purchase,
  "Manage Subscription", or anything that buys, cancels or changes a subscription.
- Do not change a password, email address or tester code.
- Do not invite people, share links, or send anything to another person.
- Do not pair a Bluetooth sensor or change phone settings outside the app.
- GlucOS gives insights, not medical advice. Report any screen that tells the
  user how much insulin to take, or that reads like a dosing instruction, as a
  finding (quote the text and give the screenshot number).

## Report
Follow AGENT_BRIEF.md's final report. Also say whether you got past sign-in, and
which of the steps above you could not reach and why.
