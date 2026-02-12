# Gmail Sender Analysis Report
**Account:** charlietesh@gmail.com
**Generated:** January 14, 2026
**Last Updated:** January 15, 2026

---

## Email Overview

| Category | Count |
|----------|-------|
| Inbox Unread (Primary) | ~24,108 |
| Promotions | 72,834 |
| Updates | 29,836 |
| Social | 9,628 |
| Purchases | 1,138 |
| Forums | 401 |
| **Total Estimated** | ~140,000+ |

---

## Cleanup Results (January 14-15, 2026)

### Summary
| Metric | Before | After | Change |
|--------|--------|-------|--------|
| Inbox Unread | 27,111 | 24,108 | **-3,003** |
| _CleanupArchive_Jan2026 | 0 | ~5,200 | **+5,200** |
| Old Promotions Archived | - | ~40,000+ | **Bulk archived** |

### Phase 1: Filter-Based Archiving
| Filter | Domain | Emails Archived |
|--------|--------|-----------------|
| Redfin | redfin.com | ~700 |
| Reddit | redditmail.com | ~2,000 |
| ADT Security | adt.com | ~650 |
| Temu | temu.com | ~50 |
| Express | express.com | ~100 |

### Phase 2: Bulk Promotional Archiving (Jan 15)
- **Search Query:** `category:promotions older_than:6m in:inbox`
- **Method:** JavaScript batch archiving (50 emails per batch)
- **Batches Completed:** ~800+ batches
- **Emails Archived:** ~40,000+ old promotional emails
- **Status:** Ongoing - still many old promotions remaining

**Recovery:**
- Filter-archived emails: `label:_CleanupArchive_Jan2026`
- Bulk archived emails: Available in "All Mail" (archived without label)

---

## Top Senders Analysis

### High-Volume Senders (50+ emails each)

| Sender | Volume | User Replied? | Recommendation |
|--------|--------|---------------|----------------|
| **Redfin** | Many (50+) | YES (2 emails in 2022) | KEEP - Active engagement |
| **Reddit** | Many (50+) | No | ARCHIVE |
| **Temu** | Many (50+) | No | ARCHIVE |
| **ADT Security** | Many (50+) | No | ARCHIVE |
| **Express** | Many (50+) | No (auto-unsubscribe only) | ARCHIVE |
| **Patreon** | Many (50+) | Not checked | REVIEW |
| **TikTok Shop** | Many (50+) | No | ARCHIVE |
| **SHEIN** | Many (50+) | No | ARCHIVE |
| **LinkedIn** | 32 | No | REVIEW |
| **Sooftly** | 5+ visible | No | ARCHIVE |

### Medium-Volume Senders (Visible in Recent Promotions)

| Sender | Category | Recommendation |
|--------|----------|----------------|
| ASUS United States | Tech/Retail | REVIEW |
| Better-With-Salt | Unknown | ARCHIVE |
| Vivid Seats | Tickets | ARCHIVE |
| UNTUCKit | Clothing | ARCHIVE |
| Underground Printing | Services | ARCHIVE |
| Uber | Services | KEEP (transactional) |
| Tripadvisor | Travel | ARCHIVE |
| Smoko | Retail | ARCHIVE |
| Pizza Hut | Food | ARCHIVE |
| Papa Johns | Food | ARCHIVE |
| Panda Express | Food | ARCHIVE |
| ORLOVE | Unknown | ARCHIVE |
| OpenArt | AI/Tech | REVIEW |
| OnlyFans | Social | REVIEW |
| Once Upon a Tee | Clothing | ARCHIVE |
| Newegg.com | Tech/Retail | REVIEW |
| Micro Center | Tech/Retail | REVIEW |
| Marine Layer | Clothing | ARCHIVE |
| Lenovo US | Tech | REVIEW |
| Hotels.com | Travel | ARCHIVE |
| Hot Topic | Retail | ARCHIVE |
| Hostage Tape | Unknown | ARCHIVE |
| Expedia.com | Travel | ARCHIVE |
| Etsy | Retail | REVIEW |
| Delta Air Lines | Travel | KEEP (transactional) |
| Best Buy | Tech/Retail | REVIEW |
| Allegiant | Travel | ARCHIVE |

---

## Reply Analysis (Engagement Check)

Checked if user ever replied to key senders:

| Sender | Emails Sent To | Engagement Level |
|--------|----------------|------------------|
| Redfin | 2 (proof of funds, 2022) | **ACTIVE** - Used for home purchase |
| Temu | 0 | None |
| ADT Security | 0 | None |
| Reddit | 0 | None |
| Express | 1 (auto-generated unsubscribe) | None (system generated) |

**Key Finding:** Redfin shows actual engagement (home buying), all others are purely promotional with no user interaction.

---

## Categorization Summary

### KEEP (Do Not Archive)
- **Redfin** - User has engaged, may still use for property searches
- **Uber** - Transactional receipts
- **Delta Air Lines** - Transactional/booking confirmations
- **Any sender with @work domains** - Professional contacts

### REVIEW (User Decision Needed)
- **LinkedIn** - Professional networking, user may want some
- **Patreon** - Depends on active subscriptions
- **OpenAI/OpenArt** - Tech tools user may use
- **Newegg/Micro Center/Best Buy** - Tech purchases, may want receipts
- **Etsy** - Purchase history
- **OnlyFans** - User preference

### ARCHIVE (Safe to Bulk Archive)
**Approved by user:**
- Redfin (user changed mind - wants to archive)
- Reddit
- ADT Security
- Temu
- Express

**Additional recommendations:**
- SHEIN, TikTok Shop, Sooftly
- Food delivery promos (Pizza Hut, Papa Johns, Panda Express)
- Clothing brands (UNTUCKit, Marine Layer, Hot Topic, Once Upon a Tee)
- Travel deals (Hotels.com, Expedia, Tripadvisor, Allegiant)
- Ticket services (Vivid Seats)
- Unknown/spam-like (Better-With-Salt, ORLOVE, Hostage Tape)

---

## Research: Email Cleanup Best Practices

Based on research from multiple sources:

### Archive vs. Delete
- **Archive**: Removes from inbox but keeps in "All Mail" - still searchable, still takes space
- **Delete**: Moves to Trash, auto-deletes after 30 days - frees up storage

### "Email Bankruptcy" Strategy
For severely overloaded inboxes (like yours with 27k+ unread):
1. Accept that old emails older than a few months are likely no longer urgent
2. Archive everything old in one sweep
3. Use a safety label (like `_CleanupArchive_Jan2026`) for easy recovery
4. Start fresh with new incoming mail

### Useful Gmail Search Operators
- `is:unread` - All unread emails
- `older_than:1y` - Emails older than 1 year
- `from:sender@example.com` - From specific sender
- `category:promotions` - Promotional emails
- `has:attachment larger:10M` - Large attachments

### Recommended Ongoing Maintenance
1. Set up filters to auto-archive newsletters you never read
2. Weekly inbox cleanup sessions (15 min)
3. Unsubscribe from senders you never open

---

## Next Steps

1. **Archive approved senders**: Redfin, Reddit, ADT, Temu, Express
2. **Review list**: Get user approval for additional senders
3. **Generate unsubscribe list**: Extract unsubscribe links from worst offenders
4. **Create filters**: Auto-archive future emails from archived senders

---

## Sources

- [Gmail Guide 2025 - TechTimes](https://www.techtimes.com/articles/313617/20251231/gmail-guide-2025-how-effortlessly-delete-thousand-emails-your-inbox.htm)
- [How I Finally Deleted 60,000 Emails](https://jduncan.io/blog/2025-11-26-email-bankruptcy/)
- [Archive or Delete - Email is Good](https://email-is-good.com/2025/11/05/archive-or-delete/)
- [How to Clean Up Gmail Storage - Clean.Email](https://clean.email/clean-gmail-inbox/how-to-clean-up-gmail-storage)
- [17 Proven Ways to Organize Your Gmail Inbox - Hiver](https://hiverhq.com/blog/how-to-organize-gmail-inbox)
