# Incident: 2026-12-02 08:45:00

## Summary

Between 8:45 and 9:15 on December 2nd 2026, all users encountered an error where they were unable to order pizzas at all. 
This event was triggered by a deliberately scheduled chaos attack, to test the development team's ability to resolve incidents in a timely manner.
The symptom of the attack was that the pizza factory no longer delivered pizzas to the server, giving a bad response instead. Thus, the server was unable to provide frontend customers any pizzas.
The event was immediately detected by the previously established Grafana metrics alerts.
The team (me) started working to resolve this immediately, with the ultimate resolution being following a link that was sent in the response to the frontend customers. This link reenabled the factory's functionality. 
Given that this affected our flagship product, and that this affected all users, this incident was marked as a P1 (Critical) incident. 

## Detection

The incident was detected at 8:45, within less than 2 minutes of when the chaos was injected. 
The only alarm that caught it was the one on the 'Pizza Failures' metric, which tracked what percentage of pizzas were failing. 
Jacob Skarda was immediately notified, and was immediately able to respond. 

Only one alarm being triggered is not ideal, and in the future, more well-made alarms will be set up. Particularly, an alarm on what responses are being given by the factory.

## Impact

> [!NOTE]
> Describe how the incident impacted internal and external users during the incident. Include how many support cases were raised.

This is a toy service. No real human uses it, thus no support cases were raised. 
However, this incident impacted 100% of pizza orders, which is the flagship product of this company. Second only to leaking sensitive user information, this was about the most impactful incident that could happen to this company. 

## Timeline
All times are UTC.

- _15:44_ - Chaos was injected, users immediately lose ability to order a pizza.
- _15:45_ - Jacob Skarda was emailed
- _15:47_ - Jacob Skarda begins work to resolve incident.
- _15:48_ - HTTPS request to disable previous chaos test was made, to ensure it was not that test going off.
- _15:50_ - Grafana Dashboard is accessed, to see if logs show anything immediately noteworthy. Nothing is found.
- _15:55_ - JWT Pizza factory account is accessed, to see if there are any on-page controls for it. None were there.
- _16:05_ - API response is investigated, and a link to disable the factory failure is found within it. Link is accessed, factory immediately resumes desired behavior
- _16:06_ - Website frontend is manually tested and behavior appears to be back to normal. Incident is marked as resolved.


## Response

After receiving an email at 8:45, Jacob Skarda was able to respond shortly after at 8:47. 
Jacob was the lead developer for the backend, and strongly suspected that it was an error with the factory rather than with the backend itself. 

## Root cause

The root cause of the incident was the pizza factory refusing to send valid pizzas to our backend's API key. 
This effectively served as a targeted chaos attack, to see how the system would behave when the factory gave bad responses. 

## Resolution

At 16:05 UTC, the API response was inspected and found to contain a link for disabling the factory failure. Jacob accessed the link, and the factory immediately resumed sending valid pizzas to the backend. At 16:06 UTC, the frontend was manually tested and pizza ordering appeared to be working normally. The incident was then marked resolved.

Recovery took longer because the team first checked whether an earlier chaos test was still active, reviewed the Grafana dashboard, and looked for controls in the factory account.

## Prevention

Relying on one centralized Pizza Factory is an unstable design choice. The best way to prevent future incidents like this would be to have fall-back factories to rely on, for when one factory repeatedly gives bad responses.

## Action items

Create an alert to detect when the factory is giving bad responses (along with necessary metrics to support this alert) to better improve the Development team's ability to identify root causes. 
Have a meeting to discuss the value and feasibility of creating backup factories for when the main centralized one fails.
