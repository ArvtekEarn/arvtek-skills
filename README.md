# arvtek-skills

Free Claude skills for people who work in Europe (and one for video editors), packaged as Claude Code plugins. Each one is MIT-licensed,
runs locally with your own Claude, sends nothing to us, and lives in its own repository with tests.

## Add the marketplace (Claude Code)

```
/plugin marketplace add ArvtekEarn/arvtek-skills
```

Then install what you need, for example `/plugin install malt-replies@arvtek-skills`.

| Plugin | For whom | What it does |
|---|---|---|
| [event-enquiry-replies](https://github.com/ArvtekEarn/event-enquiry-replies) | wedding and event venues, photographers, caterers, DJs | checks the date and weekday against your booked dates or .ics, computes the quote, flags known vendor scams, replies in FR/NL/DE/EN/IT/ES |
| [malt-replies](https://github.com/ArvtekEarn/malt-replies) | freelancers on Malt | replies, quotes and follow-ups in the client's language, off-platform and scam flags, fee maths |
| [codeur-offres](https://github.com/ArvtekEarn/codeur-offres) | freelancers on Codeur.com | bid-or-skip triage before you spend a credit, French offer draft, commission maths |
| [workana-propuestas](https://github.com/ArvtekEarn/workana-propuestas) | freelancers on Workana (ES/PT) | bid-or-skip triage before you spend a contact, Spanish or Portuguese proposal, tiered commission maths |
| [prelaunch-check](https://github.com/ArvtekEarn/prelaunch-check) | builders of AI-made web apps | outside-view scan of the live app (leaked keys, open Supabase/Firebase, exposed .env/.git, CORS, headers), then fixes in your repo |
| [eufte-coach](https://github.com/ArvtekEarn/eufte-coach) | EPSO candidates | practice assignments and marking for the EPSO written test on its five criteria, EN/FR/DE |
| [resolve-delivery-qc](https://github.com/ArvtekEarn/resolve-delivery-qc) | video editors on DaVinci Resolve Studio | pre-delivery QC: offline media, black gaps, flash frames, review markers, loudness and true peak of the render; read-only, never deletes |

Other agents: every skill also installs with `npx skills add ArvtekEarn/<name>`.

None of these is affiliated with Malt, Codeur.com, Workana, EPSO, Blackmagic Design or any platform it mentions.
Issues and ideas are welcome in each plugin's repository.
