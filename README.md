# ShootQ API integration and MCP server: connect ShootQ to ChatGPT, Claude and any AI agent

**ShootQ API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your ShootQ account.** ShootQ has no official MCP server and no ChatGPT or Claude app, and its API only sends new leads in from a contact form (checked 28 Nov 2026). Cotlet.dev connects your own signed-in ShootQ account to any AI agent, so you ask in plain words and the AI helps you chase leads that went quiet, find unsigned contracts, list past due invoices, check double bookings and export booked contacts.

## What you can ask

> List inquiries with no reply from me, sorted by wedding date, with the days since the inquiry and the source. Draft a reply to the three oldest. Send nothing yet.

> Which leads got a proposal more than 7 days ago and did not book? Show the stage and the next workflow step, and draft a follow-up. Send nothing yet.

> List contracts sent in the last 30 days that are not signed, with the client and the wedding date, and draft a reminder for each. Send nothing yet.

> List invoices past due with the amount and days overdue, show which got an automatic reminder, and draft a note for the rest. Send nothing yet.

> Compare the calendar of the next 30 days with my shoots and meetings and list days where two jobs overlap for the same photographer.

## What wedding and portrait photographers who run leads, contracts and invoices in ShootQ ask their AI to do in ShootQ

From wedding and portrait photographers who run leads, contracts and invoices in ShootQ' posts on Reddit, forums, review sites and the ShootQ help center (checked 28 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Inquiry inbox: who still needs an answer | "List inquiries with no reply from me, sorted by wedding date, with the days since the inquiry and the source. Draft a reply to the three oldest. Send nothing yet." | When you ask |
| Leads that went quiet | "Which leads got a proposal more than 7 days ago and did not book? Show the stage and the next workflow step, and draft a follow-up. Send nothing yet." | Weekly |
| Contracts sent and not signed | "List contracts sent in the last 30 days that are not signed, with the client and the wedding date, and draft a reminder for each. Send nothing yet." | Weekly |
| Past due invoices and payment reminders | "List invoices past due with the amount and days overdue, show which got an automatic reminder, and draft a note for the rest. Send nothing yet." | Weekly |
| Double booking check | "Compare the calendar of the next 30 days with my shoots and meetings and list days where two jobs overlap for the same photographer." | When you ask |
| Questionnaires not filled in before the wedding | "List weddings in the next 60 days where the questionnaire is sent and not completed, and draft a reminder for each. Send nothing yet." | Weekly |
| Mini session slots and bookings | "Show the sessions on my booking page, how many spots are taken and who booked this week." | When you ask |
| Contacts out to a sheet or to another CRM | "Export all contacts with a booked job in the last two years into a sheet with the wedding date, the package and the amount paid, and list contacts with missing emails." | Your own endpoint, called from a sheet or n8n |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## ShootQ API

ShootQ documents an API at developers.shootq.com that only submits a lead from a contact form; it reads no jobs, contracts or invoices (checked 28 Nov 2026). With Cotlet.dev you build your own ShootQ API: show your AI agent a job once in your signed-in ShootQ account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/shootq

Endpoints you can build in a few minutes (none of them exists until you build it):

- `quiet-leads`: Leads with a proposal and no booking after N days
- `past-due-invoices`: Invoices past due with the days overdue and the reminder status
- `unsigned-contracts`: Contracts sent and not signed in the last N days
- `booked-contacts`: Contacts with a booked job, with the wedding date, the package and the amount paid
- `reply-drafts`: Prepare a reply to one inquiry after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/quiet-leads`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its ShootQ tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"shootq":{"command":"uvx","args":["shootq-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t shootq-mcp .
docker run -i --rm -e COTLET_API_KEY shootq-mcp
```

Tools: `shootq_guide`, `shootq_status`, `shootq_open`, `shootq_read`, `shootq_click`, `shootq_type`, `shootq_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install shootq-mcp        # or run it once: uvx shootq-mcp connect
shootq-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 shootq_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 shootq_agent.py status    # is ShootQ ready in your Cotlet.dev account
python3 shootq_agent.py guide     # ShootQ screens and sign-in link
python3 shootq_agent.py read      # open ShootQ, read the page, close the browser
python3 shootq_agent.py tools     # list Cotlet.dev tools
python3 shootq_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in ShootQ

These are real jobs ShootQ users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in ShootQ account.

### Inquiries and leads

#### Can ChatGPT or Claude show which ShootQ inquiries still need an answer and draft replies to the oldest?

Yes. With Cotlet, ChatGPT or Claude reads the Lead board in your signed-in ShootQ account, lists the inquiries with no reply by wedding date with the days waiting and the source, and drafts replies to the oldest. Nothing is sent until you say yes.

Ask your agent: "List ShootQ inquiries with no reply from me, sorted by wedding date, with days waiting and source. Draft a reply to the three oldest. Send nothing yet."

As an API endpoint: Yes. Save the inquiry list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get the unanswered inquiries by email.

#### Can ChatGPT or Claude find the ShootQ leads that went quiet after a proposal and draft a follow-up?

Yes. ShootQ lead workflows send automated emails and questionnaires on their own. With Cotlet, an automation in the cloud runs daily, finds leads with a proposal sent over 7 days ago and no booking, checks stage and next workflow step and sends a follow-up. Nothing is sent until you say yes to the rule once. After that it runs alone.

Ask your agent: "Which ShootQ leads got a proposal more than 7 days ago and did not book? Show stage and next workflow step and draft a follow-up. Send nothing yet."

As an API endpoint: Yes. Save the quiet lead list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get it in Slack or your inbox.

### Contracts and invoices

#### Can ChatGPT or Claude list the ShootQ contracts sent but not signed and draft a reminder for each?

Yes. The Documents tab in ShootQ has a filter for unsigned contracts. With Cotlet, your agent reads it, lists the contracts sent in the last 30 days with the client and wedding date, and drafts a reminder for each. Nothing is sent until you say yes.

Ask your agent: "List ShootQ contracts sent in the last 30 days that are not signed, with client and wedding date, and draft a reminder for each. Send nothing yet."

As an API endpoint: Yes. Save the unsigned contract list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get an alert.

#### Can ChatGPT or Claude list past due ShootQ invoices, show which got a reminder and draft a note for the rest?

Yes. ShootQ job workflows can send automatic payment reminders. With Cotlet, an automation in the cloud runs daily, lists past due invoices with amount and days overdue, skips those with an automatic reminder and sends a note for the rest. Nothing is sent until you say yes to the rule once. After that it runs alone.

Ask your agent: "List ShootQ invoices past due with amount and days overdue, show which got an automatic reminder, and draft a note for the rest. Send nothing yet."

As an API endpoint: Yes. Save the past due list as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier to get it in your inbox.

#### Can ChatGPT or Claude send ShootQ contracts and invoices for me?

Yes. With Cotlet, your agent prepares the contract or invoice in your signed-in ShootQ account and shows it to you. Sending reaches your client, so nothing is sent until you say yes. Payments stay blocked, so the agent never pays or takes a payment.

Ask your agent: "Prepare the contract and first invoice for the Hannah and Luis wedding in ShootQ and show me both. Do not send them yet."

### Calendar and questionnaires

#### Can ChatGPT or Claude check my ShootQ calendar for double bookings in the next 30 days?

Yes. With Cotlet, your agent reads the ShootQ Calendar for the next 30 days with your shoots and meetings and lists the days where two jobs overlap for the same photographer. It only reads, so nothing changes in ShootQ.

Ask your agent: "Read my ShootQ calendar for the next 30 days and list days where two jobs overlap for the same photographer."

As an API endpoint: Yes. Save the overlap check as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier to get a warning by email.

#### Can ChatGPT or Claude find the ShootQ weddings where the questionnaire is not filled in yet and draft a reminder?

Yes. The Documents tab in ShootQ can filter unanswered questionnaires. With Cotlet, your agent lists the weddings in the next 60 days where the questionnaire is sent and not completed and drafts a reminder for each. Nothing is sent until you say yes.

Ask your agent: "List ShootQ weddings in the next 60 days where the questionnaire is sent and not completed, and draft a reminder for each. Send nothing yet."

As an API endpoint: Yes. Save the questionnaire check as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

### Sessions and contacts

#### Can ChatGPT or Claude show my ShootQ mini session slots and who booked this week?

Yes. With Cotlet, your agent reads the Booking module in your ShootQ account, lists the sessions on your booking page with the spots taken and who booked this week. It only reads, so nothing changes in ShootQ.

Ask your agent: "Show the sessions on my ShootQ booking page, how many spots are taken for each and who booked this week."

As an API endpoint: Yes. Save the booking read as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get new bookings by email.

#### Can ChatGPT or Claude get my ShootQ contacts out to a sheet or to another CRM?

Partly. ShootQ's help centre describes a CSV import of contacts and shows no export. With Cotlet, your agent reads the contacts with a booked job in the last two years, with wedding date, package and amount paid, and fills a sheet. It also lists contacts with no email.

Ask your agent: "Read ShootQ contacts with a booked job in the last two years into a sheet with wedding date, package and amount paid, and list contacts with no email."

As an API endpoint: Yes. Save the contact read as an endpoint in Cotlet that returns JSON, and send it to Google Sheets or another CRM from n8n, Make or Zapier.

## Questions from ShootQ users

**Does ShootQ have an API?**

ShootQ documents an API at developers.shootq.com that only submits a lead from a contact form; it reads no jobs, contracts or invoices (checked 28 Nov 2026). With Cotlet.dev you build your own ShootQ API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/shootq

**How do I connect ShootQ to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to ShootQ once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no ShootQ API key.

**Is there a way to use Claude with ShootQ?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own ShootQ account.

**Is there a ShootQ MCP server?**

ShootQ has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own ShootQ account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does ShootQ have an MCP server or an API I can use for my studio?**

ShootQ has no official MCP server. Its API only sends new leads in from a form and reads none of your jobs, contracts or invoices (checked 28 Nov 2026). Cotlet.dev works in your ShootQ account in a browser, with no key.

**Can ChatGPT or Claude send ShootQ contracts and invoices for me?**

They can prepare them and show them to you. Sending reaches your client, so it waits for your approval, and payments stay blocked.

## Find it on

- [ShootQ on Cotlet.dev](https://cotlet.dev/integrations/mcp/shootq?utm_source=github&utm_medium=readme&utm_campaign=shootq&utm_content=find)
- [PyPI package shootq-mcp](https://pypi.org/project/shootq-mcp/)
- [Odel](https://odel.app/modules/cotlet/shootq)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/shootq/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Ko-fi MCP](https://github.com/cotlet-connect/kofi-mcp)
- [Paperbell MCP](https://github.com/cotlet-connect/paperbell-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [Kartra MCP](https://github.com/cotlet-connect/kartra-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Maven MCP](https://github.com/cotlet-connect/maven-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [Demio MCP](https://github.com/cotlet-connect/demio-mcp)
- [Zenfolio MCP](https://github.com/cotlet-connect/zenfolio-mcp)
- [Lightfolio MCP](https://github.com/cotlet-connect/lightfolio-mcp)
- [GotPhoto MCP](https://github.com/cotlet-connect/gotphoto-mcp)
- [Client Diary MCP](https://github.com/cotlet-connect/clientdiary-mcp)
- [Session MCP](https://github.com/cotlet-connect/usesession-mcp)
- [Yocale MCP](https://github.com/cotlet-connect/yocale-mcp)
- [Simple Booth MCP](https://github.com/cotlet-connect/simplebooth-mcp)
- [Aisle Planner MCP](https://github.com/cotlet-connect/aisleplanner-mcp)
- [Floranext MCP](https://github.com/cotlet-connect/floranext-mcp)
- [DJ Intelligence MCP](https://github.com/cotlet-connect/djintelligence-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/shootq?utm_source=github&utm_medium=readme&utm_campaign=shootq

Start free: https://cotlet.dev/signup?app=shootq&utm_source=github&utm_medium=readme&utm_campaign=shootq
