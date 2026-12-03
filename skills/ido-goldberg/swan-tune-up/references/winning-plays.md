# Plays that win

Propose the first play that fits the org and does not run there yet. references/angles-that-work.md lists 30 more specific angles that won, each with the library playbook that writes its messages. For an org that runs only outbound, start with play 12. Each play names its trigger and the settings it uses. Use only the settings in references/narrow-or-stop-early.md. When the team already runs a play, scale it before you add a new one.

"Positive reply" means a reply that Swan labels positive. "Meeting" means a reply that asks for a meeting.

---

## 1. Answer inbound in minutes

**Use it when**
- The org has a demo form, a trial or signup flow, a quote request or a contact form.
- The form lands in the CRM, in a form tool or in a webhook.
- The email sender of the owner or of the rep on duty is connected.

**The moment**
A person submits the form. In Swan, a CRM workflow trigger fires when the CRM workflow enrolls the contact. An integration event trigger can fire when the CRM creates the record. A webhook trigger can receive the form tool's payload.

**Who**
The person who submitted the form. One person per form. Do not add colleagues in the first touch.

**The angle**
The person asked a question a few minutes ago. A reply from a named person, while the question is fresh, gets an answer.

**Message shape**
- Channel: email from the owner. Add LinkedIn only as a second step.
- Steps: two or three emails over one week. The sequence stops at the first reply.
- Length: under 70 words.
- The ask: a short call to scope their request. Name the need from the form. Offer two times or a calendar link.

> Subject: your {request_type} request
>
> Hi {first_name}, thanks for asking about {topic}. The right answer depends on how {company} works today, so I have two short questions. Can we talk on {day_1} or {day_2}?
>
> {sender_name}

**Build it in Swan**
- Trigger: a CRM workflow trigger. Set the enrollment filter in the CRM workflow, for example "form conversions of 1 or more". When the CRM has no workflow trigger in Swan, use an integration event trigger with an `eventFilter` on the object and the fields that changed. With a form tool, use a webhook trigger and filter in the form tool.
- Stop first, from the CRM record: existing customer, partner, open deal, a meeting already booked at the company, personal or student email, competitor.
- Wait a few minutes after the submission before you build. Then the CRM shows any meeting that the form booked.
- Campaign: one Campaign, "Inbound requests".
- Approval: send automatically. A draft that waits loses the moment. Keep approval only while the team reviews the first week of drafts.
- Daily cap: the inbound volume sets the cap. Check the sender's daily email limit.
- Route each person to the owner by territory. When the territory is not known, use a default owner.

**Stop or change it when**
- Many replies say "I only wanted the price". Then put a price range or a pricing link in the first email.
- Many sends go to people outside the market. Then add the missing check to the stop.
- Replies come only from the first email. Then cut the sequence to two emails.

**Seen in**
Several software orgs with demo forms, trials or quote requests, both sales-led and product-led.

---

## 2. Meet them at the event

**Use it when**
- The team attends, sponsors or speaks at an event.
- The team has a list: registrants, attendee app exports, speakers, exhibitors, or people who posted that they will go.
- A sender who attends is connected on LinkedIn or email.

**The moment**
A fixed date. LinkedIn connection requests start one to two weeks before the event. Messages go out in the last days before the event and on the first day. In Swan, build one Campaign per event from the list in chat. For a program of many events, use a schedule trigger that works the event list every weekday.

**Who**
People on the list who fit the market. One person per company for each sender. When several teammates attend, split the companies between them by segment. For speakers, write about their session.

**The angle**
Both people are in the same place on the same days. A short meeting at the venue costs them almost nothing. One fact about their company or their session shows that the message is not a blast.

**Message shape**
- Channel: LinkedIn when the event is more than a week away, because requests need time. Email when the event is in one to three days.
- Steps: on LinkedIn, a connection request, then one message after the accept, then one follow-up. On email, one email and one follow-up on the first day of the event.
- Length: under 60 words on LinkedIn. Under 100 words on email.
- The ask: 15 minutes at the venue, a coffee, or a visit to the stand, with a day and a place.

> Hi {first_name}, good to be connected. {company} {recent_fact}, and that caught my eye. I am at {event} in {city} on {dates}. Can we meet there for a coffee?
>
> {sender_name}

**Build it in Swan**
- Source: a record list with one row per person and the columns sender, segment and status.
- Trigger: none for a one-off event; build the Campaign in chat from the list. For a recurring program, use a schedule trigger with a `cronSchedule` on weekdays that reads the list.
- Campaign: one Campaign per event, named after the event.
- Approval: approve each sequence, or approve the copy once and send automatically.
- Daily cap: the sender's daily connection limit. Spread the requests over the days before the event.
- Stop first: current customer, open deal of another rep, contacted in the last 30 days, do-not-contact list.
- End every unsent step when the event ends, unless a meeting is pending.

**Stop or change it when**
- Few people accept the requests a week before the event. Then move the rest to email.
- Replies say "I will not be there". Then keep them for play 4 and drop the in-person ask.
- The team has no list. Then find people who posted about the event. Do not guess who attends.

**Seen in**
Several orgs that attend trade shows, in several languages and on both channels.

---

## 3. Leads and sellers from a partner

**Use it when**
- A platform partner passes on people who asked for help, or
- The org sells through resellers, brokers or the account teams of a larger vendor.

**The moment**
- Variant A: the partner sends a new batch of requests, as a file or a CRM list.
- Variant B: a partner seller joins a CRM list and accepts a connection request.

**Who**
- Variant A: each person who asked. One person per request.
- Variant B: partner sellers with a selling title. One person each.

**The angle**
- Variant A: the person asked for help, and the partner named the org.
- Variant B: the org helps partner sellers close their own deals. That is their goal.

**Message shape**
- Variant A: email, under 70 words. Name the partner in the first line. Ask for a call with a calendar link. One follow-up.
- Variant B: one LinkedIn message after the accept, under 80 words. Say what the org does for their deals and add one useful asset, such as a guide or a rate sheet. Ask for a short call. One follow-up.

> Variant A. Subject: your {topic} request through {partner}
>
> Hi {first_name}, you asked {partner} about {topic}, and they asked us to help you. We set this up for teams like yours. Is a call this week possible? My calendar: {link}

> Variant B. Good to be connected, {first_name}. Our team works with {partner} account teams on deals in {segment}. Is a short call before your next large opportunity useful?

**Build it in Swan**
- Variant A: build a Campaign in chat for each batch, or use a schedule trigger that reads the partner's CRM list every day. Qualify each requester before the draft. Approve each email in the first weeks.
- Variant B: use a schedule trigger with a `cronSchedule` on weekdays that reads the CRM list. One automation sends connection requests without a note. The message goes out only after the accept.
- Stop first, Variant B: the request did not come from this Campaign, the title does not match the selling titles, or the person already got a message.
- Approval: approve each message and post one digest to Slack, or send automatically after the team approves the copy.
- Daily cap: the sender's daily connection limit.

**Stop or change it when**
- The partner asks you to slow down.
- Many requesters are too small to buy. Then add a size check before the draft.
- Partner sellers ask "who do you already work with?". Then add one proof line to the message.

**Seen in**
Orgs that sell with a platform partner, through brokers or resellers, or with a large vendor.

---

## 4. Follow up the event conversation

**Use it when**
- The team met people at an event, or planned meetings that did not happen.
- The team shares a fact with each person: a thread, an accepted connection, or a post about the same event.

**The moment**
One to ten days after the event. In Swan, build a Campaign in chat from the event Campaign. Keep only people with a reply or an accepted connection. A schedule trigger can work the threads every weekday.

**Who**
People with an earlier touch: a reply, an accepted connection, a missed meeting, or a public post about the same event. One person each.

**The angle**
The shared event is the reason. Name one takeaway from the event. Then ask one question about their side. When the meeting did not happen, offer a video call.

**Message shape**
- Channel: the same LinkedIn thread when it exists. Email when no thread exists.
- Steps: two at most, five to seven days apart.
- Length: under 50 words.
- The ask: a question in the first step. A call in the second step.

> Hi {first_name}, I hoped to see you at {event}. One theme stood out for me: {theme}. How does {company} approach {topic} right now?
>
> Follow-up: Is a short call next week useful to compare approaches?

**Build it in Swan**
- Campaign: one Campaign, "{event} follow-up".
- Source: people in the event Campaign with a reply or an accepted connection. Or people who posted about the event that the sender attended.
- Approval: send automatically only the copy that the team reviewed.
- Stop first: booked a meeting, replied "no", asked to stop, or in another active sequence.
- End the play two weeks after the event.

**Stop or change it when**
- The list grows to people with no earlier touch. Those people get few replies. Keep the list to people with a touch.

**Seen in**
Orgs with a regular conference program.

---

## 5. Restart stalled conversations

**Use it when**
- The CRM has deals or conversations that went quiet after a real exchange.
- A customer has an open topic, or a lost deal had a blocker that the product removed since.
- The sender of the account owner is connected.

**The moment**
The last email from the owner has had no answer for two weeks or more. A new release, new research or a new fact gives a reason. In Swan, use a schedule trigger once a week. Or build a Campaign in chat from a CRM list of stalled deals.

**Who**
The person from the last conversation. Add at most one colleague whom that person named. One or two people per account.

**The angle**
They already know the team. Give them one new and specific thing: an idea for their case, a change that removes their blocker, or an answer to their open question.

**Message shape**
- Channel: email from the owner. LinkedIn as a second channel when they are connected.
- Steps: two or three emails, one week apart.
- Length: under 90 words.
- The first line refers to the last conversation. One idea or one change, not a list.
- The ask: "Is this still on your list?" or a short call.

> Subject: {topic} for {company}
>
> Hi {first_name}, we last spoke in {month} about {need}. Since then we added {change}. It removes the {blocker} that you raised. Is {need} still on your list for this quarter? If yes, a 20-minute call can show it.

**Build it in Swan**
- Trigger: a schedule trigger with a weekly `cronSchedule`. The body picks a small number of accounts per run. Stalled deals come first, then accounts with a new fact.
- Read the CRM deal stage and the last email before the draft. Never invent an earlier conversation.
- Campaign: one Campaign per owner, for example "{owner} re-engagement".
- Approval: approve each sequence. The owner knows the history.
- Stop first: a conversation in the last 14 days, another rep owns the account, the person left the company, or the owner marked the deal "do not contact".

**Stop or change it when**
- The list becomes a blast to all lost deals. Broad win-back gets few replies. Keep the list to people with a real exchange and a new reason.
- The owner rejects many drafts. Then the drafts do not know the history. Add the last email to the context.

**Seen in**
Several orgs, in services and in software, with a CRM that records real conversations.

---

## 6. Ask for their view

**Use it when**
- The team sells to practitioners, or to senior leaders who get many sales messages.
- The product is new or changes fast, or a founder writes the messages.
- A LinkedIn sender is connected.

**The moment**
- A company in the market visits the website, or
- The daily sourcing finds new people with the target title.

In Swan, use a website visitor trigger for the visit variant. Use a schedule trigger for daily sourcing.

**Who**
People who live with the problem every day, or the leader who owns it. One person per company.

**The angle**
People like to give expert input. Ask for their view on what the team builds, not for a sales meeting.

**Message shape**
- Channel: LinkedIn. A connection request with no note, then one message after the accept.
- Steps: one message. One follow-up is optional.
- Length: under 50 words.
- One line says who the sender is. One line says what the team builds. The ask: a short call to hear their opinion.

> Hi {first_name}, I run {role} at {sender_company}. We are building {one_line_product}. People in your role see this problem first. Could I get your opinion in a short call?

**Build it in Swan**
- Visit variant: a website visitor trigger. Use `excludedPaths` for careers and blog pages. Stop first on companies outside the market. Then find one practitioner at the company.
- Sourcing variant: a schedule trigger with a `cronSchedule` on weekdays. Keep a low daily cap, a few people per day.
- Campaign: one Campaign, "Feedback conversations".
- Approval: approve the copy once, then send automatically.
- Stop first: existing customer, open deal, competitor, contacted in the last 90 days.

**Stop or change it when**
- The calls turn into sales talks. Then hand the person to the owner after the call.
- The team cannot take the calls. Do not cancel calls after people say yes. That loses their trust. Pause the play instead.

**Seen in**
Orgs that sell to practitioners or to senior leaders, founder-led or team-led.

---

## 7. Warm up a booked call

**Use it when**
- People book demos or calls, and some do not show up or come unprepared.
- The email sender of the meeting owner is connected.

**The moment**
A meeting is booked. The email goes out one or two days before the meeting. In Swan, use a CRM workflow trigger on "meeting booked". Or use a weekly schedule trigger over the calendar or a sheet of booked calls.

**Who**
The person who booked the call.

**The angle**
The call is about them. Ask for their use case or one sample process. Or send a short video or recording that answers the common questions before the call.

**Message shape**
- Channel: email.
- Steps: one email.
- Length: under 80 words. Give the day and time of the call.
- The ask: send one sample or question before the call, or watch a short video.

> Subject: before our call on {day}
>
> Hi {first_name}, our call is on {day} at {time}. If you send me one {process} from your team before then, I will use it in the demo.
>
> {sender_name}

**Build it in Swan**
- Trigger: a CRM workflow trigger on "meeting booked", or a schedule trigger with a weekly `cronSchedule`.
- Stop first: the meeting no longer exists, was cancelled, or another rep owns it.
- Campaign: one Campaign, "Before the call".
- Approval: send automatically. This is service, not prospecting.
- Measure attendance and prepared calls. Confirmations count as positive replies, so the positive rate looks high.

**Stop or change it when**
- Replies say "I did not book this". Then the booking data is wrong. Fix the source before the next run.

**Seen in**
Orgs whose buyers book demos or paid sessions in advance.

---

## 8. Invite to your own event

**Use it when**
The team hosts an event with a date and a place: a meetup, a breakfast, a co-hosted session or a community event. The team needs the right people in the room.

**The moment**
Two to three weeks before the event. Give a date by which they must say yes.

**Who**
People in the right roles near the place of the event. One or two people per company.

**The angle**
A free seat or a free offer with a clear date. The ask is small: reply "yes", or register.

**Message shape**
- Channel: LinkedIn, a connection request with a short note, then a message with the registration link. Or email.
- Steps: two or three. The last step goes out on the deadline day.
- Length: under 60 words.
- The ask: register, or reply "yes".

> Hi {first_name}, on {date} we host {event} with {co_host} in {city}. The topic is {topic}. Can I save you a seat? Register here: {link}

**Build it in Swan**
- Source: a list that Swan finds in chat, by location, role and seniority.
- Campaign: one Campaign per event.
- Approval: approve each sequence.
- Daily cap: the sender's daily connection limit. Start early, because requests need time.
- End all unsent steps when the event date passes.

**Stop or change it when**
- People register but do not come. Then add a reminder the day before, in the shape of play 7.
- Replies show interest but no meetings. Book the meetings at the event.

**Seen in**
Orgs that host their own events, alone or with a partner.

---

## 9. Your own network first

**Use it when**
A founder or a senior seller has a large first-degree LinkedIn network that matches the buyer. The team has a dated reason: a program start, a trip or an event.

**The moment**
Two to four weeks before the date.

**Who**
First-degree connections whose title matches. One person per company.

**The angle**
They know the sender. A short personal note with a date is easy to answer.

**Message shape**
- Channel: LinkedIn message only. No connection step.
- Steps: one message and one follow-up with one proof line.
- Length: under 40 words.
- The ask: "Shall I send the outline?" or "Will you be there?"

> Hi {first_name}, a quick personal note. In {month} I open {program} for {audience}. I thought of you because of your work at {company}. Shall I send the outline?

**Build it in Swan**
- Source: a list of first-degree connections of the sender. Check the fit by job title.
- Campaign: one Campaign, built in chat.
- Approval: approve the copy once, then send automatically.
- Daily cap: stay inside the sender's daily message limit. Spread the sends over several days to protect the account.

**Stop or change it when**
- Most positive replies only ask for the outline. Then put the next step, a call, in the follow-up.
- Many replies say "not relevant to me". Then make the title filter stricter.

**Seen in**
Founder-led consultancies and early-stage startups with a large network in their market.

---

## 10. Engagers on your own posts

**Use it when**
A founder or a teammate posts on LinkedIn often, and buyers like or comment on the posts. Swan tracks the profile.

**The moment**
A person likes or comments on a tracked post. In Swan, use a LinkedIn engagement trigger on the tracked profiles. Or build a Campaign in chat from the engagers of one strong post.

**Who**
The engager, when the title and the company fit. One person per company.

**The angle**
They chose to read the post. Refer to the topic of the post. Offer one useful asset on the same topic.

**Message shape**
- Channel: email and LinkedIn.
- Steps: two or three, across both channels.
- Length: under 60 words.
- The first line names the post. One line says what the team does. The ask: "Do you want a copy of the example?"

> Hi {first_name}, thanks for your reaction to the post on {topic}. That problem is our daily work for {audience}. We have a two-page example of how one team solved it. Want a copy?

**Build it in Swan**
- Trigger: a LinkedIn engagement trigger on the team's profiles. Set `maxReactions` and `maxComments` to keep the volume under control.
- Stop first: the engager works for the team, a competitor or a customer; the title does not fit; the person is already in a sequence. A second like is not a new reason.
- Campaign: one Campaign, "Post engagers".
- Approval: send automatically with a daily cap, or approve each sequence.

**Stop or change it when**
- Most engagers are peers, vendors or job seekers. Then make the title stop stricter, or keep only comments.

**Seen in**
Orgs whose founders or teammates post often on LinkedIn.

---

## 11. Fresh public signal, small offer

**Use it when**
- The buyer's need starts with a public fact: a new location opens, a brand enters retail, a product line launches, or a person posts about a tool that the product replaces.
- The first offer can be small and free: a sample, a demo link or a short review.

**The moment**
A scheduled search finds a fact from the last 30 days. In Swan, use a schedule trigger that searches the web or LinkedIn posts every day or twice a week.

**Who**
The owner, or the person who runs the function. One person per company.

**The angle**
Refer to the fact in the first line. Then offer one concrete, free first step that fits the new situation.

**Message shape**
- Channel: email for local businesses. LinkedIn when the signal is a post.
- Steps: three, over two weeks. The last step repeats the offer and says that they are busy.
- Length: under 90 words.
- The ask: a small yes, such as "Can I send you a sample?"

> Subject: your {location} opening
>
> Hi {first_name}, congratulations on the new {location} in {city}. The first months are busy, so I keep this short. We make {product} for teams like yours. Would a free sample help you decide?

**Build it in Swan**
- Trigger: a schedule trigger with a daily `cronSchedule`. Each run takes a few regions or queries, not all of them.
- Stop first: the company already exists in Swan, the fact is older than 30 days, or the date on the source page cannot be checked.
- Daily cap: a few companies per run.
- Campaign: one Campaign per signal, for example "New openings".
- Approval: approve the copy once, then send automatically. Or approve each sequence.

**Stop or change it when**
- Replies say "yes, send it" but no meetings follow. Then plan the step after the sample, such as a call one week later.
- The search returns old or unverified facts. Then reply rates fall. Make the date check stricter.

**Seen in**
Orgs that sell to local businesses, agencies, and orgs whose buyers announce changes in public.

---

## 12. Cold outbound that learns

No cold play wins at scale across Swan yet. This is the method most likely to get there. It uses what the winning plays share: a small ask that is easy to answer, about the buyer's own work.

**Use it when**
- The org's outreach is mostly signal-based or list-based outbound.
- The org has no inbound flow or event program to grow first.
- A LinkedIn or email sender is connected.

**The moment**
The org's existing signals or lists choose who and when. The signal never opens the message.

**Who**
Two buyer roles from the org's ICP that own different work. One person per company.

**The angle**
For each role, write two angles. An angle is a problem in the buyer's own words plus one small thing they would want: their view on the problem, a short review, a sample, a short list or a benchmark. The ask is a question they can answer without a meeting.

**Message shape**
- Channel: the channel that gets this org's best replies today.
- Steps: two or three. Each follow-up adds one useful thing.
- Length: two to four short sentences.
- The ask: one clear question. No links, images or proof paragraphs in the first message.
- Before the first send, write the answers to the common replies: "send more info", "who else uses this", "what does it cost", "not now". "Send more info" means: answer what they need to decide whether a call helps, ask one question, offer the call.

> Hi {first_name}, when {situation in their work} happens, how does your team {handle it} today? We help {role}s {result in their words}. Happy to send a short {small_thing} if it helps.

**Build it in Swan**
- Give the outbound agent Swan's playbook for its kind of work first: the outreach and outbound-improvement skills, and the experiment rules.
- One Campaign per role and angle, so Swan's numbers split by test.
- The existing signal or list automation feeds each Campaign, with the angle in its body and a cap per Campaign.
- Plan about 100 people reached per Campaign before the read date. Fewer cannot tell a weak angle from bad luck.
- Approval: approve the copy of each angle once, then send automatically with a daily cap.

**Stop or change it when**
- An angle has no positive reply after about 100 people reached: stop it and write the next angle.
- An angle gets twice the agent's average positive-reply rate over 20 or more people: give it more volume.
- Replies are positive but no meetings follow: fix the prepared answers before you change the angle.
- Score each angle on all replies, not only positive ones. "Wrong person" replies say the role is wrong, not the angle.

**Seen in**
Built from the winning plays above and from Swan's outbound playbook. Track it as a test, not a proven play.

---

## Signals that are not a reason to write

Do not propose these as the first line of a message. Use them to rank accounts or to time a play above.

- Funding rounds.
- Job posts and hiring.
- A champion who moved to a new company.
- Third-party intent data.
- A website visit from a company with no named person, when the message mentions the visit.
- A win-back message to every lost deal.
