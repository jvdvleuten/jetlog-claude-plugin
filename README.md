# Jetlog for Claude

Jetlog is a pilot logbook app. This plugin lets Claude work with your Jetlog logbook: ask for your totals and recent experience, find a flight, look up crew, aircraft and airports, add a flight or simulator session, put the crew from a screenshot on a flight, or correct an entry. It adds one skill that teaches Claude how a pilot logbook works (roles, times, simulator sessions, signatures) and how to use the Jetlog tools carefully.

## Examples

- "How many hours did I fly in the last 90 days?" Claude reads your totals from Jetlog and says which dates it used.
- "Which flights did I do to Barcelona this year?" Claude finds the flights and lists the dates, registrations and block times.
- "Add a flight today from Amsterdam to London on PH-BXA, off blocks 09:10, on blocks 10:25 UTC, I was co-pilot." Claude shows you the new entry first and saves it only after you say yes.

## What it connects to

The plugin connects to one server, Jetlog's own connector. Nothing else is contacted. The plugin holds only that connection and the jetlog-logbook skill, and runs no code of its own.

## Signing in

The first time Claude uses Jetlog, a Jetlog page opens in your browser. Sign in with the Jetlog app or with a one-time code Jetlog mails you, then pick what Claude may do. The plugin stores nothing to sign in with, and Claude never sees how you sign in.

## What data goes where

When you ask a question, Claude calls Jetlog tools and the logbook data it requests (entries, people, aircraft, places, totals, attachment names and short-lived access to files) is sent to Claude, which is part of your conversation. Jetlog sends only what a tool call asks for. Jetlog's privacy policy is on the Jetlog website.

## How changes are confirmed

Claude never changes your logbook on its own. It first proposes a change, which writes nothing, and shows you the before and after of every field in the chat. It applies the change only after you say yes to that exact proposal. A proposal expires after 24 hours. After a change is written, the Jetlog app sends you a notification, and under Connected Apps, Logbook Changes in the app you can see what changed and undo it. If you untick "Propose changes" when you connect, Claude can only read.

## Switching access off

Open Connected Apps in the Jetlog app and choose Revoke on the Claude connection. It stops working immediately. Changes it already made stay listed under Logbook Changes, where you can undo them.

## Support

Contact Jetlog support through the Jetlog app or the Jetlog website.

## License

MIT, see LICENSE.
