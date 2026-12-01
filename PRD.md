# Gift Profile App — Product Requirements Document

Dec 1, 2026 · @Olly · Status: Draft v0.1

## Summary

A mobile app where each person keeps a living gift profile, so the people closest to them always know what to give, whatever the occasion. A gift can be an item, an experience or an indulgence, from a new jacket to yoga classes, a spa day or a holiday. Receivers add needs and wants whenever they think of them, as rough ideas or exact items with links and prices. They can also share a few goals and themes, such as "getting fitter", so givers understand what matters to them now. Givers see that profile, reserve gifts in secret, and get nudged early enough to buy calmly. A private gift guide shows receivers roughly what their family usually spends on them, to help them decide what to ask for. Givers set their own budget for each person and are free to spend more.

The app has two halves. **Wishes** holds what the receiver knows they want. **Recommended** suggests gift ideas for when they don't, based on their goals, interests and life events, with optional social account connections.

Version 1 focuses on partners and close family, on iPhone and Android, with both givers and receivers using the app. The product name is still to be decided.

**Prototype:** a clickable demo of this PRD, with a demo family, runs in any phone or desktop browser at [oliverhardisty.github.io/hackday-project](https://oliverhardisty.github.io/hackday-project/). The code is at [github.com/oliverhardisty/hackday-project](https://github.com/oliverhardisty/hackday-project).

## Problem

People close to us often buy gifts we don't want or need. That isn't for lack of care. The receiver has no easy way to tell them, and the giver panics.

This goes beyond physical presents. Many of the things people most want are treats they rarely buy themselves, such as a massage, a class or a weekend away. These are even harder for givers to guess.

**Root causes**

1. **Ideas are lost.** All year round, people think of things they need or would love. They forget them, or never get round to buying them for themselves.
2. **There's no channel to tell people.** Today, family ask by text or WhatsApp a week or two before an occasion. By then the ideas are gone, and the answer is often "oh, anything".
3. **Givers leave it late and panic.** With poor information and little time, they grab something generic.

**The cost**

- Stress and wasted time for givers
- Wasted money, plus clutter, returns and regifting for receivers

**Why existing wishlist apps don't solve it**

Shared wishlist apps exist, such as Amazon Wishlist, Giftster, GiftList and Elfster. Most are built around per-occasion product lists. Our target family has never tried one. The gap we're aiming at is a year-round gift profile that holds rough needs as well as exact items, so it's useful even when nobody has a link to share.

## Goals, non-goals and success metrics

The app succeeds if gift buying gets less stressful and fewer gifts go to waste.

**Goals**

- Make it effortless to record a need or want the moment it occurs
- Give close family enough information to buy confidently, without asking
- Prompt givers early enough that they never have to panic-buy
- Cut duplicate and unwanted gifts

**Non-goals for v1**

- Selling products directly or handling payments
- Social discovery, public profiles or following strangers
- Workplace collections, group gifting and pooled money

**Success metrics** (starting targets, to be revised after the pilot)

| Metric | What it shows | Starting target |
| --- | --- | --- |
| Ideas added outside occasion season | Profiles are kept up all year | At least 1 per active receiver per month |
| Gifts bought from a profile | Givers use the information | At least 50% of occasion gifts in the pilot group |
| Gifts reserved 7+ days before the occasion | Less last-minute panic | At least 60% of reserved gifts |
| Receiver rating of gifts ("would have chosen myself") | Fewer unwanted gifts | Average 4 out of 5 or higher |
| Giver stress rating after an occasion | Less stressful buying | Lower than a baseline survey taken before launch |

## Users

Everyone is both a receiver and a giver. Version 1 serves a small, close circle: a partner and close family, typically 3 to 10 people.

**Receiver: "I know what I need, but nobody asks at the right time"**

- Thinks of things they need or want throughout the year, often at random moments
- Wants better gifts, but feels awkward listing demands
- Is happy to give either a rough steer or an exact item, depending on the thing

**Giver: "I want to get it right, but I always leave it late"**

- Cares about the person, but doesn't know their current sizes, tastes or needs
- Asks by WhatsApp at the last minute, or guesses
- Wants to be prompted early and shown a shortlist

**Later audiences** (designed for, not built in v1): wider friends, work colleagues, and organisers of Secret Santa or office collections.

## Core user stories

**As a receiver, I want to…**

1. Add a need or want in seconds, whenever it occurs to me, so I don't forget it
2. Post a rough idea ("new rain jacket, size M, neutral colour") when I don't have a specific product in mind
3. Save an exact item from any shop, with its link and price, when I know what I want
4. Record my sizes, likes and "please don't" items once, so givers can buy without asking
5. Remove or update things as my needs change, so my profile stays accurate
6. Not see what has been reserved for me, so surprises are kept
7. See roughly what my family usually spends on me, so I can judge what to ask for
8. Get gift ideas when I don't know what I want, based on my goals, interests and life events, and choose which to add to my wishes

**As a giver, I want to…**

1. See a family member's current profile any time, without having to ask them
2. Reserve an item so nobody else buys the same thing
3. Be reminded well before their birthday or Christmas, with their shortlist attached
4. Buy something on the theme of a rough idea and still have it count, so I can surprise them
5. Keep private notes on what I've bought before, so I don't repeat myself
6. Say or jot down a gift idea the moment someone drops a hint, so I still have it when the occasion comes
7. Set my own budget for each person and see the ideas that fit it, without being held to anyone else's figure
8. See recommendations for someone when their wishes run out, with the reason each idea fits them

## App structure: Wishes and Recommended

The app is split into two halves, for receivers and givers alike. Wishes come first; Recommended fills the gaps when a profile is thin.

| Half | What it answers | What it holds | Who controls it |
| --- | --- | --- | --- |
| Wishes | "I know what I want" | Wishes (rough ideas, exact items, experiences), the gift guide (receiver only), "About me", "Please don't" | The receiver writes it; givers reserve from it |
| Recommended | "I don't know what I want" | Gift ideas matched to goals and themes, life events, "About me" interests and connected social accounts, each with the reason it was suggested | The receiver curates it; givers reserve from it if the receiver shares it |

**How recommendations work**

- Each idea shows why it was suggested, for example "Goal: Getting fitter" or "Strava: running"
- Ideas that match the "Please don't" list, or repeat an existing wish, are never shown
- The receiver can add an idea to their wishes, or mark it "Not for me", which hides it from everyone
- The receiver chooses whether their family can see their recommendations
- Givers can reserve or mark a recommendation as bought; the receiver never sees this
- If the receiver adds an idea a giver has already reserved, the reservation carries over, so the surprise holds

**Social accounts (optional)**

Receivers can connect accounts such as Instagram, Strava, Pinterest or Spotify to add interests. The app reads interests only, never posts, photos or contacts, and nothing is shared with brands. Each account shows what it added and can be disconnected at any time.

In v1, recommendations are generic gift ideas with no brands. Whether partner products may appear in Recommended is an open question.

### Navigation and screens

The bottom bar is **Home · Gift · Add · Wish · Manage**, with a notifications bell at the top right of every screen. The app opens on Home.

| Screen | What it does |
| --- | --- |
| Home | Greeting, a Next up card for the soonest occasion (countdown, status, Find a gift), who's coming up, and a snapshot of your own wishes and recommended ideas |
| Gift | Everyone you buy for, soonest first: countdown, your status, your budget, your latest note and top picks that fit your budget |
| Add | One sheet for anyone: choose who it's for, then type or record a voice note. For yourself it becomes a wish; for someone else it goes to your Notepad about them |
| Wish | Your own wishes, gift guide, About me and Please don't, with a Wishes / Recommended toggle |
| Manage | Family and budgets, About me, gift guide, privacy, gift-hint apps and reminder settings |
| Notifications (bell) | Reminders 4 and 2 weeks before each occasion with the shortlist; Christmas as one combined card |

A person's profile shows their name with a small headshot, three stat tiles (countdown, your budget, your status) and a Wishes / Recommended toggle. Your Notepad about them sits at the top once it has notes, and at the bottom while it's empty.

## V1 functional requirements

The Must items make up the smallest app that solves the problem. Should and Could items follow if time allows.

| Area | Requirement | Priority |
| --- | --- | --- |
| Accounts | Sign up with email, Apple or Google | Must |
| Accounts | Basic details: name, photo, birthday | Must |
| Profile | "About me": sizes, favourite colours, brands, hobbies, favourite treats and places | Must |
| Profile | "Please don't" list: dislikes, allergies, things already owned | Must |
| Profile | Rough idea item: title, notes, optional price band (£ / ££ / £££) | Must |
| Profile | Exact item: shop or booking link with title, image and price filled in automatically | Must |
| Profile | Experience item: a class, treatment, day out or trip, with provider link, location and preferred dates. Givers can give it as a voucher or a booking. | Must |
| Profile | Gift guide: a private figure showing roughly what the family usually spends on the receiver in a year, with a running total of their wishes against it | Must |
| Profile | Gift guide: suggested from the average yearly amount the family spent on the receiver's gifts in previous years, rounded to £10. The receiver can change it. | Must |
| Profile | Gift guide: never shown to givers. It guides what the receiver asks for; it does not limit what givers spend. | Must |
| Profile | Gift guide: wishes without a price are flagged so the receiver can add one | Should |
| Profile | Flag an item as "would really love" | Should |
| Capture | Add from the phone's share menu in any shop app, booking app or browser | Must |
| Capture | Quick add from the home screen in under 10 seconds | Must |
| Capture | Add a photo of something spotted in a shop | Should |
| Capture | Add by voice note | Could |
| Freshness | Ask the receiver "still want this?" for items older than 6 months | Should |
| Circle | Invite family by link or from contacts; both sides must accept | Must |
| Circle | Profiles visible only to accepted connections | Must |
| Giving | Reserve or mark as bought, hidden from the receiver | Must |
| Giving | Mark a rough idea as "covered" so other givers know | Should |
| Giving | Gift history per person, private to the giver | Should |
| Giving | Notepad: private notes per person for each buyer, typed or spoken with voice input, with the latest shown on the Gift tab | Must |
| Giving | Private budget per person, set by each buyer; ideas above it are marked and moved down, never hidden | Must |
| Giving | Gift tab: who's next, the buyer's status and budget, and top picks that fit it | Must |
| Reminders | Occasions: birthdays automatically, Christmas, plus custom dates such as anniversaries | Must |
| Reminders | Nudge givers 4 weeks and 2 weeks before, with the person's shortlist and themes | Must |
| Reminders | Nudge receivers 6 weeks before their own occasion to update their profile | Should |
| Partners | Labelled brand suggestions on rough ideas only (see Brand partnerships) | Could |
| Recommended | Gift ideas matched to the receiver's goals, life events and "About me" interests, each showing why it was suggested | Must |
| Recommended | Never show an idea that matches the "Please don't" list or repeats an existing wish | Must |
| Recommended | Life events on the profile, such as a new job, a new home, a big race or retiring | Must |
| Recommended | Receiver adds an idea to their wishes, or hides it from everyone with "Not for me" | Must |
| Recommended | Receiver chooses whether family can see their recommendations | Must |
| Recommended | Givers reserve or mark a recommendation as bought, hidden from the receiver | Must |
| Recommended | Connect social accounts (such as Instagram, Strava, Pinterest, Spotify) to add interests; read interests only, disconnect any time | Should |
| Navigation | Bottom bar Home, Gift, Add, Wish, Manage; notifications bell at the top right | Must |
| Navigation | Home overview: next occasion, who's coming up, and a snapshot of your own wishes | Must |
| Capture | Add sheet: for yourself or someone else, typed or as a voice note | Must |
| Recommended | "What matters" on a profile: givers add items by typing or voice, each tagged with its source; shared with givers, never the person | Must |
| Recommended | Gift hints from a giver's connected apps (Messages, Calls, WhatsApp, Instagram, Email), each approved or dismissed | Could |
| Reminders | Turn the 4-week and 2-week reminders on or off in Manage | Should |

### Goals and themes (in v1)

Family members can share the goals and themes in their lives, so givers can choose a treat or contribution that fits. In v1, themes live in the Recommended half: givers see them, and they drive the gift ideas recommended for that person.

**The problem it solves**

- Families often don't know what each other is working towards, so gifts miss what matters most right now
- A list of items can't capture direction, such as "looking after myself more this year"
- Givers who want to surprise need a theme to work within, not just a list to copy

**How it works**

- Each person can add a few themes or goals to their profile, such as "getting fitter", "learning to cook" or "saving for our first home"
- Themes are visible to the whole family circle
- Themes guide givers rather than track progress. For example, "wellbeing" points a giver towards a spa day, yoga classes or a retreat.
- A theme can link to related items, experiences or recommended ideas
- Partner suggestions can match a theme, under the same rules as rough ideas

**Deliberately not included:** progress tracking, streaks, accountability or social feeds. The feature exists to inform giving, not to monitor anyone.

### Gift guide, buyer budgets and Notepad (in v1)

Receivers get a private guide to what they can reasonably ask for. Buyers decide for themselves how much to spend. Neither figure is shown to the other side, and neither one limits the other.

**Gift guide (receiver only)**

- Shows roughly what the family usually spends on the receiver's gifts in a year: the average of previous years, rounded to the nearest £10. For example, £380, £420 and £450 over 2023–2025 give £420.
- Shows a running total of the receiver's wishes against it, such as "room for about £255 more". Rough ideas count at a typical price for their band (about £20, £60 or £150).
- If wishes add up to more than usual, the app says that's fine and suggests marking favourites, rather than asking the receiver to cut back.
- The receiver can set their own figure, or go back to the suggested one.
- Givers never see it, and are free to spend more. The history builds up from gifts marked as bought, with their prices; a new user has none yet (see Open questions).

**Buyer budgets (buyer only)**

- Each buyer can set a budget for each person, which only they see.
- Ideas above the budget are marked "Over your budget" and moved down the list, never hidden. Rough ideas are judged by the lower edge of their band (£0, £30 or £100), and ideas with no price are never marked.

**Gift tab**

The Gift tab shows one card per person, soonest occasion first. Each card shows the countdown, the buyer's status (no idea yet, reserved, bought), their budget, and up to three top picks that fit it: free wishes first, favourites first, then recommended ideas. Once the buyer has reserved or bought something for that person, the picks are hidden.

**Notepad (buyer only)**

- Each person's profile has a Notepad where the buyer keeps gift ideas about them: things they mention, places they love, hints they drop.
- Notes can be typed or spoken. Voice input fills in the text as the buyer talks, and they check it before saving; spoken notes are tagged as such.
- Notes are private to the buyer who wrote them. The person and other givers never see them.
- The latest note shows on that person's card on the Gift tab.

### What matters and gift hints (in v1)

On someone's Recommended view, "What matters to \[name\] right now" gathers what's known about them. Every item shows where it came from, and everything givers add shapes that person's recommendations.

| Source | Example | Who sees it |
| --- | --- | --- |
| The person's own goals and themes | Looking after myself · From Mum | Their family circle |
| The person's connected accounts | Garden · Pinterest | Givers |
| A giver, typed or spoken | Learning to paint watercolours · Typed · Olly | Givers only, never the person |
| A hint from a giver's apps | Says her secateurs are useless · Message | Givers only, once the giver approves it |

- Givers add items by typing or speaking. The source (Typed or Voice note) and who added it are recorded automatically; givers can remove their own items.
- Givers choose which apps can suggest hints (Messages, Calls, WhatsApp, Instagram, Email) in Manage. Hints appear on that person's profile as "Spotted in your apps", and each one is added or dismissed by the giver. Nothing is added without approval.
- In the prototype the app connections are mocked. What a real app can access depends on platform permissions (see Open questions).

## Key user flows

*Diagram (core loop · receiver and giver): see the [live PRD](https://claude.ai/artifact/V8LWKDypq3p5UWfU2nwi3y).*

The profile sits between the two sides. Receivers keep it full and fresh all year, and givers draw on it when a nudge arrives.

**Supporting flows**

1. **First-time setup:** sign up, add birthday, fill a 2-minute profile starter (sizes, likes, "please don't"), then invite family.
2. **Join from an invite:** open the invite link, install, accept the connection, then build your own profile.
3. **Christmas mode:** from November, one screen lists everyone you buy for, with their status (no idea yet, reserved, bought).

## Brand partnerships

Brands earn the app money, but they must never push people towards gifts nobody asked for. That would recreate the exact problem the app exists to solve.

**Rules**

1. **Profiles are brand-free.** A receiver's own items, sizes and dislikes are never altered, reordered or padded with sponsored products.
2. **Suggestions appear only on rough ideas.** For example, a giver viewing "rain jacket, size M, neutral" may see a few partner jackets that match.
3. **Suggestions must match the receiver's stated details.** These include size, price band and "please don't" list. If nothing matches, nothing is shown.
4. **Always labelled.** Every partner suggestion is clearly marked as sponsored.
5. **No data sold.** Partners never receive personal profile data. Matching happens inside the app.
6. **Receivers can opt out** of suggestions appearing on their rough ideas.

**Possible models to test later:** paid placement in matched suggestions, affiliate commission on purchases through partner links, and seasonal brand campaigns on Christmas shortlists.

Partners can be experience providers as well as retailers, such as spas, yoga studios, restaurants and travel companies.

## Non-functional requirements

| Area | Requirement |
| --- | --- |
| Privacy | Profiles are private by default and visible only to accepted connections. Comply with UK GDPR: consent, data export and account deletion. Social accounts are optional, read interests only (never posts, photos or contacts) and can be disconnected at any time. |
| Surprise protection | Reservations and giver notes are never visible to the receiver, including through notifications or app previews. Buyer budgets and notepads are private to each buyer. What givers add about someone, including approved app hints, is shared with other givers and never shown to that person, and the gift guide is private to the receiver. |
| Security | Encrypted in transit and at rest. Sign-in through trusted providers. No passwords stored by the app itself. |
| Speed | Saving an idea takes under 10 seconds end to end. Screens load in under 2 seconds on 4G. |
| Link handling | Details are filled in from most UK shop and booking links. If that fails, the user can enter them by hand. |
| Accessibility | Supports system text sizes and screen readers. Colour contrast meets WCAG 2.2 AA. Older relatives should be able to use it easily. |
| Platforms | iPhone and Android from one codebase. |
| Notifications | Never more than one nudge per person per occasion stage. Users control nudges in settings. |

## Out of scope for v1, and what comes later

**Not in v1**

- Friends and colleague circles, and different visibility per circle
- Group gifting started by givers, payments through the app, and office collections
- Secret Santa draws
- Life-event announcements that nudge your circle (life events that feed recommendations are in v1)
- Web version and shareable links for people without the app
- In-app purchasing

**Later releases**

1. **Circles:** friends and colleagues, each seeing a different slice of the profile and price range
2. **Life events:** mark a moment such as a promotion or new baby, and your circle is nudged
3. **Group gifting:** one person starts a pot and others chip in, for families and workplaces, with payments through the app
4. **Organiser tools:** Secret Santa and office collections
5. **Brand partnerships at scale:** matched suggestions, affiliate links and seasonal campaigns

## Risks, assumptions and open questions

The biggest risk is that both sides of a family need the app before it's useful to anyone.

| Risk | Why it matters | Mitigation |
| --- | --- | --- |
| Family members don't install it | One empty profile makes the app pointless | Make inviting part of setup. Onboard each new person with a 2-minute profile starter. |
| Profiles go stale | Givers buy things no longer wanted | "Still want this?" checks, and a prompt 6 weeks before the receiver's own occasion |
| It feels like a list of demands | Receivers feel greedy and don't add things | Lead with rough ideas and "about me", not shopping lists. Use warm, non-transactional wording. |
| Surprise is accidentally spoiled | Loses trust instantly | Treat reservation privacy as a top-priority test case, including notifications |
| Brand suggestions feel pushy | Undermines the core promise | Follow the partnership rules strictly. Offer an opt-out. |
| Busy, crowded market | Hard to be noticed | Position on the year-round gift profile, not as another wishlist |
| The gift guide makes gifts feel priced | Receivers ask for too little, or feel they have been costed | Only the receiver sees it, framed as a guide, not a limit. Givers set their own budgets and can spend more. |
| Recommendations feel generic or off | Givers stop trusting the Recommended half | Show why each idea was suggested. Let receivers hide ideas and curate the list. Wishes always come first. |
| Connecting social accounts feels intrusive | Undermines trust and privacy | Optional, interests only, shown to the receiver before use, and disconnectable at any time. Nothing shared with brands. |
| Gift hints from messages and calls feel like snooping | People feel monitored and stop trusting the app | Each app is opt-in. Hints are suggestions the giver approves one by one, and the person never sees them. |

**Assumptions to test in a pilot**

- People will add needs and wants year-round if saving is quick enough
- Rough ideas are as useful to givers as exact items
- Close family will install an app for this
- Recommendations help givers when a profile has few wishes

**Open questions**

- [ ] Product name and brand
- [ ] Can couples or parents manage a profile for a child?
- [ ] Should givers be able to suggest an idea to a receiver's profile?
- [ ] Which UK retailers and experience providers to approach first as partners
- [ ] How should the gift guide estimate an amount for new users with no gift history?
- [ ] Which social accounts should we support first, and will testers connect them at all?
- [ ] Can partner products appear in Recommended, and under what rules?
- [ ] Is the phone's built-in speech recognition accurate enough for the Notepad, and does any audio leave the device?
- [ ] Which gift-hint sources are technically possible? Phones don't let apps read texts or calls, so hints may need to come from the share menu, forwarded emails or services with an API.

## Build plan

Build in five phases and don't start the next until its gate is passed. That way you never spend months on something nobody uses.

*Diagram (build plan · 5 phases, 4 gates): see the [live PRD](https://claude.ai/artifact/V8LWKDypq3p5UWfU2nwi3y).*

One option is to time the pilot so it runs over a Christmas. That gives the app its most demanding real-world test.
