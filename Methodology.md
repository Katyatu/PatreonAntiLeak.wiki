  > "In every chain of reasoning, the evidence of the last conclusion can be no greater than that of the weakest link of the chain, whatever may be the strength of the rest." - Thomas Reid's Essays on the Intellectual Powers of Man, 1786

Using the concept of "A chain is only as strong as its weakest link", in order to help preserve exclusive access of digital work to authorized users only, one must eliminate as many weak links (vulnerabilities, workarounds, etc.) as possible. In the case of protecting the distribution of digital work, the centuries old "one way in, one way out, the path protected by guards" method would be the best place to start. Naturally, the first thing that came to mind utilizing this approach is...

A bank!

- **Discord** serves as the bank building with guards keeping an eye on activity, granting the ability to allow vault access to authorized customers, and removing anyone who jeopardizes vault security.
- **MEGA** serves as the vault itself, whose vault keys are rotated automatically under the discretion of the bank manager.
- **PAL** serves as an automated system of rotating vault keys in a publicly unknown frequency.<br/>(ie. invalidating potentially leaked keys and keeping authorized key holders up-to-date with the latest key)

Using this methodology, the ability to simply scrape URLs is rendered 99.9% pointless, as whatever the leaker unfairly publishes would be quickly invalidated per the set key rotation period.

So, by rotating keys in a frequent enough manner...

1. Discord admins have the ability to track down leaker accounts, and ban them for TOS violations while not having to issue a refund.
2. Any human leakers would stop trying to leak as they would be required to sit at their computer 24/7 (even basement dwellers have limits).
3. Any individual bot leakers would repeatedly risk exposing themselves violating TOS, eventually leading to a banned account via Discord admin investigation and no refund. Thus, discouraging any individual from repeated attempts as the cost alone to leak for free would **really** start to add up, on top of all prior efforts being wasted as URLs are regularly invalidated.
   > **Note:**  
   > This point is only valid if your tier pricing and frequency of pursuing leakers is set up in a way where the cost/risk isn't worth the reward in the event of being banned. ie. $1 access for everything = low cost per ban, little deterrence; vs. $5 for basic, $10 for most, $20 for everything = high cost per ban; high deterrence. You'll just have to gauge for yourself what the sweet spot for pricing is; too cheap = higher chance of leaking, too expensive = less customers. In addition, it is advised you have trusted community members publically help you monitor leaker events for further deterrence, ie. have a dedicated wall of shame w/ ban counter.
4. Any public archivers would have to increase their archiving visit frequency by many factors, which would require more server resources than any public achiever owner would want to invest in.

An arbitrary example in order for a public archiver to keep up-to-date, in the time period of a week:

| # of Accounts<br/>to Scrape | PAL Key Rotation<br/>Frequency | Total Scrapes / week | Total Time to Complete<br/>(10 scrapes / second) |                        Verdict                        |
| :-------------------------: | :----------------------------: | :------------------: | :----------------------------------------------: | :---------------------------------------------------: |
|           100,000           |         (unprotected)          |    100,000 / week    |                  10,000 seconds                  |          ~2.8 hours < 168 hours<br/>Feasible          |
|           100,000           |           Every day            |    700,000 / week    |                  70,000 seconds                  |         ~19.4 hours < 168 hours<br/>Feasible          |
|           100,000           |           Every hour           |  16,800,000 / week   |                1,680,000 seconds                 |    ~467 hours &#8816; 168 hours<br/>**Too costly**    |
|           100,000           |        Every 15 minutes        |  67,200,000 / week   |                6,720,000 seconds                 | ~4 weeks &#8816; 1 week<br/>**Not remotely feasible** |

So, unless you are apart of the world's most famous Patreon creators where the incessant scraping is somehow financially worth it, public archiver leaks will always be outdated when PAL is deployed.

  > **Please note that:**  
  > PAL isn't designed to prevent piracy, ie. people who download from your vault and reupload to another distribution network. Conceptually speaking, it's impossible to prevent a 0-cost-infinitely-duplicatable digital good from being unlawfully distributed without having 100% complete control over society. The best you can do is making it as much of a pain in the ass as possible for illicit activity to take place, leaving only the "I'd rather die than pay you." people to roll in the mud while upstanding citizens exchange their money for your goods and services. You'll just have to keep an eye out and file a DMCA Takedown if you catch wind of any file sharing site hosting your work without permission, and then purge the leaker from your Discord.