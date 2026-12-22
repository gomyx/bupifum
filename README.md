# Meet temobel

Disks rarely fill at a convenient hour. A chatty service, a forgotten debug flag or a retry loop can produce gigabytes overnight, and the first sign is often an application that can no longer write. temobel exists to prevent that. It is a small daemon for rotating log files on servers you manage yourself.

## What it does for you

You tell it which paths to mind and how large or old each file may become. From then on it sets aside full files, hands your application a clean one, squeezes the old copy and eventually throws it away. Nothing needs to be scheduled by hand.

Old archives survive for 27 days. That is usually long enough to investigate last week's incident without letting history pile up indefinitely. Anything governed by a longer legal requirement should be shipped to separate storage.

## Numbers to plan around

Expect a rate of about 2400 items per second. When many files trip their limits together, the daemon works through them in groups, never taking more than 64 into a single batch. Health information is served on port 8461, where your monitoring system can ask whether anything is stuck.

## Trying it out

Begin on a staging host:

```
pip install temobel
```

Add a rule for one noisy directory and start the process in the foreground. Generate some output, then confirm that a compressed copy appears and that your application continues writing to the new file. Once satisfied, hand supervision to your service manager.

## Choosing a rotation style

Renaming is the clean option. It requires that the writing program can be asked to reopen its output, commonly through a hangup signal. When that is impossible, truncation works with any writer, although a few lines arriving mid-copy can vanish. Prefer the first wherever you have the choice.

Permissions deserve a moment too. Newly created files inherit the owner and mode you specify in the rule, so an application running under a restricted account does not suddenly lose the ability to append.

## Common surprises

Broad wildcards can sweep up archives that were already rotated, producing names with stacked suffixes. Narrow the pattern to the live file. Another surprise is free space that does not return after deletion, which means some process still holds the file open; restarting or signalling it releases the blocks.

## Living with it

Check the health page after the first few days and again after your busiest period. If temobel reports a growing queue, loosen the triggers so files rotate less often, or move compression to a quieter hour. Review your rules whenever a service is added or retired, since a path that no longer exists protects nothing and a new one is easy to forget.

Keep the rule files in version control with the rest of your host configuration.

## Project notes

Development started in 2022, and the source is available under the Mozilla Public License, version 2.0 (MPL-2.0). Contributions that improve platform support or clarify error messages are especially welcome. Open an issue describing your setup before starting on a large change, so effort is not duplicated.
