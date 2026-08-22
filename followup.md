# Follow-ups — alarm clock for <MachineName>

> Because a session only wakes when a message arrives, this queue lets a cron
> job inject a "wake up" into a specific session via the resident server's
> `prompt_async` API. It is the soul's alarm clock.
>
> One line per pending follow-up. Format:
>
>     - **<ISO timestamp UTC>** | <sessionID> | <task summary>
>
> `followup-check.sh` (cron, every 5 min) pings any entry whose timestamp has
> passed, then REMOVES it from the active queue:
> `## Done` = ping accepted (task handed to the session); `## Failed` = the
> session was deleted before the follow-up fired (never retried). Other failures
> stay pending and retry next cycle. `followup-check.sh --purge` empties the
> Done/Failed archive sections (operational archive, not history).
>
> To schedule a check-in: append a line here with the sessionID of the
> conversation that should be woken, a UTC timestamp, and a self-contained
> summary (the waking agent has fresh eyes — give it everything it needs).

## Done
## Failed