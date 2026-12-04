---
layout: post
title: "A Sensible Threshold Is Still a Hypothesis"
date: 2026-12-04 10:00:00 +0100
categories: home-assistant automation monitoring
excerpt: "A forgotten open window led me to build a warning that stays quiet during normal airing and becomes harder to ignore when the cold persists."
---

Home Assistant already reminded me when a window had been open for a while in cold weather. After I once forgot an open window and the room cooled down, I wanted an additional warning that considered the temperature and became harder to miss if nobody closed the window.

The requirement was not to prevent airing. I regularly open windows deliberately, including on cold days. The warning should give me time to do that, then become persistent when an opening has been forgotten.

## Problem

A window contact tells Home Assistant whether a window is open. It does not tell it why. A temperature sensor adds context, but it does not necessarily measure the temperature of the entire room. A sensor close to a door, for example, can cool rapidly in the incoming air.

That made two apparently simple questions difficult: how cold is too cold, and for how long? A warning that reacts immediately might interrupt normal airing. A generous delay might leave a forgotten room cold for too long.

## Possible approaches

### Use only a timer

The existing reminders use elapsed time and outdoor temperature. They are simple and remain useful, so I kept them. But a timer alone does not distinguish a room that is still warm from one where a temperature sensor has stayed cold.

### Measure the temperature drop in each room

A per-room baseline would connect each opening to the sensor in that room. It would also require reliable mapping between contacts and sensors, a trustworthy starting measurement, and a way to handle multiple openings or missing readings. That is a more precise model, but also more state to maintain.

### Combine an open contact with an absolute threshold

The simpler option is to check whether any monitored room is cold while a window or door is open. It does not claim that the cold room is the room with the opening. I chose this as a provisional rule and kept the existing time-based reminders separate.

## Solution

The new Home Assistant automation watches a group of window and door contacts alongside the room temperature sensors. It qualifies when, for **ten continuous minutes**, the group remains open and at least one monitored sensor reports below 19 °C. A non-numeric temperature is not treated as a cold reading. The combined condition owns the timer: if one room warms up while another is already below the threshold, the timer continues.

The following example shows the combined detection rule with illustrative entities. The rest of the warning and escalation logic is separate.

{% raw %}
```yaml
trigger:
  - platform: template
    value_template: >-
      {{ is_state('binary_sensor.windows_and_doors', 'on') and
         ['sensor.room_temperature_1', 'sensor.room_temperature_2']
         | map('states') | map('float', none) | reject('none')
         | select('lt', 19) | list | count > 0 }}
    for: '00:10:00'
```
{% endraw %}

The open contact and the cold sensor do not need to be in the same room. Nor does the same sensor need to remain cold for the entire ten minutes. This snippet is only the detection part, not a complete notification system.

The first cold warning goes to my phone. A second phone is notified when its owner is home. Separate handling covers two windows without a suitable room-temperature sensor: they qualify after ten minutes open when the outdoor temperature is below 10 °C. A bedtime check for those windows is separate again. The original weather-based reminders remain in place.

Qualifying warnings enter a queue, so only one escalation runs at a time. A cold warning follows the contact group; a time-based warning follows its particular window. When one run ends, a waiting source can take over if its contact is still open, starting again at the first stage.

If the relevant contact remains open, the schedule attempts its first escalation after five minutes, the next three minutes later, and then repeats every minute. It uses light signals and spoken announcements. Requested announcement volume rises from 30% to 40%, then 50%, where it is capped. If both people are reported away, including in another named zone, an initial quieter announcement can also alert someone else in the house. An unknown or unavailable person state is not treated as proof that nobody is home.

New speech and light signals are restricted to 07:00–19:00 and require the household day mode. In the living areas, suitable lights are briefly switched off and on only when already lit and presence is detected. The office light can also briefly turn on if it was off and my location is reported nearby. Speaker announcements use Music Assistant and text-to-speech. These are attempts, not guaranteed delivery.

## Choosing the threshold

I compared candidate temperature and time thresholds against recorded window-contact and temperature histories. A short cold interval can overlap with intentional airing. A longer interval reduces some overlaps but can also warn later, or not at all.

One particularly cold airing session illustrated the trade-off. The sensor near a large door dropped quickly in the airflow. Treating its minimum as the temperature of the whole room would have overstated what the measurement proved. In a reconstruction of that session, a five-minute dwell below 19 °C would have warned during airing, while ten minutes would not. That made ten minutes a better initial fit for the behaviour I wanted, not a universally correct setting.

Historical replay only shows how a proposed rule would have responded to recorded states. It cannot tell me whether an opening was forgotten, whether a notification would have been seen, or whether every held sensor value represented a fresh physical measurement.

## Verification

I tested the earlier live implementation during a household airing session. The usual phone reminders arrived, a utility-room opening qualified the escalation, and I heard repeated announcements. After the openings were closed, Home Assistant reported the contact group closed and the escalation was no longer running. The cold trigger also fired during the session.

After that test I simplified the implementation. The updated configuration passed its stable and beta checks, but the household test above exercised the earlier version, not every path in the new one. In particular, the office light signal and the revised queue still need a physical test. One session also cannot establish that the threshold works reliably for normal airing; it remains provisional.

## Why this solution holds up

The design keeps the existing reminders rather than replacing them with a more complicated model. It starts with a measurable condition, limits duplicate escalation, and separates the timer from potentially slow output channels. Daytime restrictions and capped volume make the escalation a household feature rather than an unrestricted alarm.

The main compromise is explicit: a cold room and an open window can be in different places. A naturally cool room can therefore qualify the warning. Conversely, an open room that stays above the threshold will not qualify this temperature rule. The independent time-based reminders still matter.

After a Home Assistant restart or automation reload, the automation waits ten minutes, checks the current conditions and can start escalation again at the first stage without repeating the phone notification. A script-only reload stops a running escalation without this recovery. Unavailable contacts, a full queue, failed service calls or a delayed notification clear can still lose or delay a warning. A light signal can also race with a manual change. This is a practical reminder, not a safety system or a guaranteed delivery mechanism.

Further use will show whether the threshold or timing needs adjustment. If the global rule proves too imprecise, room-specific contact-to-temperature mapping is the next approach to evaluate, not an assumption hidden inside the current one.

## References

1. [Home Assistant: automation triggers](https://www.home-assistant.io/docs/automation/trigger/)
2. [Home Assistant: how automations react to changes](https://www.home-assistant.io/docs/automation/how-automations-react-to-changes/)
3. [Music Assistant: announcements](https://www.music-assistant.io/integration/announcements/)
