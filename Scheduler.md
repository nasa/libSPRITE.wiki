All [[tasks|Tasks]] running at the same fixed rate form a rate group. [[Tasks]] run in priority order. The rate group token ensures that all [[tasks|Tasks]] within a rate group run in a fixed predetermined order.

[[images/token_based_scheduler.png]]

Users should always beware to make lower frequency tasks, lower priority. Otherwise, a slow task scheduled at a low frequency could stave higher frequency tasks. By making lower frequency tasks lower priority, you make break their execution across multiple higher rate frames, allowing the higher frequency tasks to get their work down with less chance of overruns.