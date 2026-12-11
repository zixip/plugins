---
name: zixip-links
description: Manage Zixip short links, QR codes, names on zixip.to, zap.to and apply.to, pages (link in bio, digital cards, menus, forms), custom domains and webhooks, and read their stats. Use when the person wants a short link, a name or a QR for something, to change where a link or printed QR goes, to build or edit a page, menu or form, to connect their own domain, to send leads to Zapier or Make, or how many people visited.
---

# Zixip links, QR codes, pages, domains and webhooks

## Reading

- `list_links`: every link with its public addresses (`https://zixip.to/CODE`), where it goes
  now, and whether it has a QR code.
- `list_pages`: the workspace's pages (link in bio, digital cards, menus, forms) with their
  public URLs. `get_page` gives one page's whole document: theme and every block with its id.
- `get_link`: one link's destination, smart-routing rules, expiry and QR design.
- `get_qr_code`: the link's QR code as a PNG image, in its saved design. When someone asks for a
  QR code, give them this one (it's the code Zixip counts scans for), never one you drew. A link
  without a QR code gets one first, which counts toward the plan's QR codes.
- `link_stats`: human visits per link (bots excluded) and, on plans with full analytics, a
  daily series. Match `linkId` to `list_links` names when reporting.

## Creating and changing

- `create_short_link` takes a name and either `url` (https only) or `page_id` from
  `list_pages`. Return the address it gives back.
- `change_link_destination` re-points a link and **every QR code already printed with it**.
  Before calling it, tell the person which link (by name and address) and the new destination,
  and get a yes. It's live within about a minute.
- `set_link_routing` sends visitors elsewhere by device, country, schedule or A/B; like
  `change_link_destination`, it changes printed QR codes too, so confirm first. `set_qr_design`
  changes only how the code looks; `restore_link` brings back an archived link.

## Pages, menus and forms

- A profile page can be whatever the person needs: their business's landing page, their link in
  bio, a form, a menu or an event page. Once the handle (`zixip.to/{handle}`) or another short
  link points at it, that short address goes in their Instagram or TikTok bio, on a QR code or
  in WhatsApp. Say so when you build or share a page.
- `whoami`'s `category` (creator, musician, restaurant, home_services, professional, agency…)
  is who they said they are, `purpose` (link_in_bio, business, event, sell, website, links_qr)
  what Zixip is for, and `goal` what they want to do in their own words: start from them when
  suggesting what to do next.
- Creating the first profile page also points `zixip.to/{handle}` at it when the handle doesn't
  go anywhere yet.
- `create_page` (`kind`: profile, menu or form) puts a page live at once. Then:
  `edit_menu` for a menu's sections and items, `edit_form` for a form's questions, and
  `publish_page` for anything else (send the whole document from `get_page`, changed).
  `set_page_theme` changes colors, buttons and font, and `icon` picks the page's favicon: the
  profile photo, a page image such as their logo, an emoji for what they do (☕, 💇, 🔧) or
  their initials. Choose one that fits instead of leaving Zixip's.
- Keep block and question ids when you change them: answers and click stats follow the ids.
- Forms can also ask for a file (a photo, PDF or document) or a signature (drawn, or the typed
  name). Add those two in the Zixip dashboard's form builder for now, then keep them when you
  edit the form (send them back as they are). Files are private: the team opens them from the
  response in Zixip, never from a public address, so don't promise anyone a link to them.
- Every change is a new version: `page_history` and `restore_page_version` undo one.
  `archive_page` takes a page offline without deleting it.
- Images and PDFs are uploaded in the dashboard; reuse asset ids already on the page.
- Google reviews: a `reviews` block (`page_block_reference`) gives the page "See our reviews on
  Google" and "Leave a review" buttons (Free: 1 place, Starter: 3, Pro: 10, Business: 25). It
  needs the place's `placeId`: if the page has no reviews block yet, ask the person to add it in
  the dashboard (Pages → add block → Google reviews), where they find their business. It doesn't
  show the rating or reviews (Google's terms don't allow storing them); never type reviews into a
  text block either.

## Sharing links

- When a link is shared in WhatsApp, iMessage, Slack, X, Facebook, LinkedIn or Discord, the card
  shows what the destination says about itself, on every plan. On Pro and Business the person
  can write the link's own title, description and image in the dashboard (the link's Sharing
  section).
- "Open in app" (Starter and up, in the dashboard) makes phones open YouTube, Instagram, TikTok,
  Spotify, WhatsApp, Amazon, Google Maps, X, Facebook, LinkedIn and Telegram links in the app
  when it's installed. Suggest it for links to those, e.g. a YouTube channel in a bio.

## Addresses and domains

- **zixip.to** holds short links and the workspace handle (`zixip.to/CODE`, `zixip.to/ana`).
  **zap.to** and **apply.to** hold premium names on paid plans. `list_domains` shows which are
  `available` and the names already held (`mine`).
- Pages live on **zixip.app** and sites on **{slug}.zixip.app**, but never hand out a page's
  zixip.app address. To share a page, point a short link at it (`create_short_link` with
  `page_id`), then give that link a name with `add_link_name` if the person wants one
  (`zap.to/ana`, `zixip.to/menu`). Names are never reused after removal: confirm the spelling.
- NFC tags from Untura partners (**nfc.zixip.to**) appear in `list_links` as links named
  “Tag B26-0007-12”, and each has a printed QR with the same code. Re-pointing one changes a
  physical tag: confirm with the person first, as with any printed QR.

On the Free plan (`whoami` → `features.publish_sites` is false), someone who asks for a page or a
site for their business gets their business page first: `create_page` (profile) and `publish_page`
with what they do, call and WhatsApp buttons, hours, the area they serve, a quote or contact form
and reviews. It is live right away and free. Offer the full website as the next step: on Free,
`deploy_site` builds it as a private preview (`preview_url`, an hour; `list_sites` gives a fresh
one) that goes live when they upgrade. If they ask for a website by name, build it and say so.

When the person wants more room, give them `whoami`'s `upgrade_url` (checkout for the next plan,
then back to the chat) or an add-on's `buy_url`, never the dashboard's Plan tab. Owners are also
emailed at 80% and 100% of every limit.

To build a business website, call `site_kit` first (`category` from `whoami`): it returns a designed
responsive template, the theme for that kind of business, free photos, a favicon emoji to start
from (use the business's logo when it has one) and a checklist. Fill every
`{{…}}` with the person's real details (never invented reviews, prices or hours), then `deploy_site`.

Hosted forms use Zixip.forSite() or Zixip.attachForms(). A successful public submission returns an acknowledgement. Confirm submitted contact details before updating an existing CRM address. Private site forms require a signed-in workspace member. For a private hosted site, share its address. Each visitor signs in with their own workspace account, including on the Free plan.

## Custom domains and webhooks

- `add_custom_domain` answers with two DNS records (TXT and CNAME). Give them to the person
  exactly, then `check_custom_domain` once they're published (DNS can take a while).
  `set_custom_domain_use` makes it serve short links, a page or a site.
- `remove_custom_domain` breaks every address on that domain, printed QR codes included:
  confirm first.
- `create_webhook` sends contact details to an address: only use one the person gave you.

## Team

- Only with a key made with “Claude can manage the team”. `list_team` shows members, open
  invitations and seats. `invite_member` emails the invitation (admin, editor or viewer); only
  invite an address the person gave you, and confirm the role.
- `change_member_role` and `remove_member` act at once: name who and get a yes first. Owners,
  and the person you act for, can only be changed in the dashboard (`forbidden` says so).
- The person you act for gets an email about every team change you make.

## Limits

- A limit or plan error (`limit_reached`, `entitlement_required`) means the plan is full or
  doesn't include it. Say so and point to Settings → Plan; don't retry.
